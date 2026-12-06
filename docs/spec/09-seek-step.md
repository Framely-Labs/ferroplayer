# 09 · Seek 与逐帧步进

## 1. SeekMode 语义
| 模式 | 落点 | 用途 |
|---|---|---|
| `Exact` | `pts == target` 的帧；若 target 落在两帧之间，取 **pts ≤ target 的最后一帧**（即该时刻正在显示的帧） | 剪辑、标注、逐帧分析 |
| `PreviousKeyframe` | pts ≤ target 的最后一个 sync sample | 快速 seek |
| `NextKeyframe` | pts ≥ target 的第一个 sync sample（无则最后一个） | 快进 |
| `ClosestKeyframe` | 上两者中离 target 近者（相等取前一个） | 拖动预览 |
target 先 clamp 到 `[0, duration)`（Live：seekable_range）。

## 2. Exact seek 算法
```
fn exact_seek(target):
  1. 合并：若 SeekCoordinator 已有未完成 seek，将其 SeekId 记入 superseded 列表
  2. 若 GopCache.lookup(target) 命中 → show_now(cached)，设置时钟 = cached.pts，
     从缓存帧之后继续正常解码（解码器状态无需重置，若缓存属于当前解码器 generation 且解码器位置连续）→ 完成
  3. kf = demuxer.seek(target, PreviousKeyframe)       // 返回 keyframe pts/dts/offset
     open GOP：若 kf 是 CRA 且解码器不能安全跳过 RASL → kf = 前一个 sync
  4. loader 清空 PacketQueue，从 kf 开始读取（音频从 ≤ kf.pts 的样本开始）
  5. video_decoder.flush(); audio_decoder.flush(); audio_sink.flush(); video_sink.flush(keep_last_image=true)
  6. 对每个视频 packet：pkt.pts < target_frame_pts 时置 DECODE_ONLY
        - Android API ≥ 34：queueInputBuffer 带 AMEDIACODEC_BUFFER_FLAG_DECODE_ONLY
        - Apple：DecodeFrame 带 kVTDecodeFrame_DoNotOutputFrame（若需要填 GopCache 则不加）
        - 否则输出端丢弃（render=false / CFRelease）
     其中 target_frame_pts = SampleIndex 中 pts ≤ target 的最后一个样本的 pts（MP4 可预先精确求出）
  7. 第一个 pts == target_frame_pts 的输出帧：show_now()；clock.reset(base = target_frame_pts)
  8. 音频：丢弃 pts+duration ≤ target 的 AudioFrame；跨越 target 的帧按样本裁剪前段
  9. 若 play_when_ready：等待 buffer_for_playback 后开始；发 on_seek_completed(id, landed, frame_index)
     同时为 superseded 列表中的 id 发同样的回调
```
- HLS：先用 `seg_start` 找段（05 §3），段内同上；`target_frame_pts` 在段下载并解析后才确定。
- 防止输出顺序问题：`Exact` 判断基于**输出帧的 pts**（解码器按呈现顺序输出），不是输入顺序。
- B 帧/重排：`DECODE_ONLY` 只能按输入包的 pts 标记；含 B 帧时，pts < target 的 B 帧可能在 target 帧之后才输出——仍按输出 pts 判定丢弃，正确性不依赖输入标记（输入标记只是优化）。

## 3. 拖动（scrubbing）
- `seek` 合并（01 §2.4 T3）。
- 建议用法：拖动中 `ClosestKeyframe`，松手 `Exact`。可选 `PlayerConfig.seek.scrub_mode = true`：引擎在连续 seek 间隔 < 100ms 时自动用 ClosestKeyframe，最后一次（150ms 无新 seek）补一次 Exact。

## 4. 逐帧步进
### 4.1 前进 `step_forward(n)`
- 前置：若在播放 → 先 `pause()`。
- 解码器保持预热：暂停态时 playback 线程继续把后续帧解码到 pending（最多 `max_pending_video_frames=4`），不释放。
- 步进 1 帧：从 pending 取下一帧 `show_now()`；时钟设为其 pts；音频不出声（暂停态）。n > 1：前 n−1 帧作为 decode-only 丢弃。
- 延迟目标：pending 命中时 ≤ 1 个 vsync；未命中 ≤ 50ms（1080p）。

### 4.2 后退 `step_backward(n)`
- 目标 = 当前帧 `frame_index − n` 对应的 pts（SampleIndex.pts_order 精确求出；HLS 用 `pts − n × frame_duration` 近似并按 Exact 规则落帧）。
- 先查 **GopCache**，命中直接显示；未命中 → `exact_seek(target)`，并在解码 GOP 时**把经过的帧写入 GopCache**，使接下来连续后退命中缓存。

### 4.3 GopCache
```rust
pub struct GopCache { budget_bytes: usize, entries: BTreeMap<i64 /*pts ticks*/, CachedFrame>, generation: u32 }
pub struct CachedFrame { pts: MediaTime, frame_index: Option<u64>, bytes: usize, image: CachedImage }
pub enum CachedImage { Apple(CVPixelBufferRef), AndroidHwBuffer(AHardwareBufferRef), Cpu(Arc<CpuImage>) }
```
- 默认预算：`gop_cache_bytes = 96MB`（约 1080p NV12 × 32 帧，或 4K × 8 帧）；可配置为 0 关闭。
- 仅在**暂停态**、且最近一次操作是步进/exact seek 时填充（正常播放不填，零开销）。
- **Android 限制**：MediaCodec 直出 Surface 的帧无法回收再显示。步进模式下引擎把视频解码器切换到 **ImageReader 输出**（`AImageReader_newWithUsage`，`AIMAGE_FORMAT_PRIVATE`，usage `GPU_SAMPLED_IMAGE`，maxImages = 缓存帧数 + 3），缓存 `AHardwareBuffer`；显示时通过一个内部 GLES 合成器（`EGL_ANDROID_get_native_client_buffer` + `GL_TEXTURE_EXTERNAL_OES`）画到宿主 Surface。离开步进模式（play）时切回直出。该切换使用 `setOutputSurface`（API 23），失败则重建解码器。
  - 0.1 可降级：若 GLES 合成未完成，Android 后退步进走「每次 exact seek」（正确但慢，≤ 1 个 GOP 解码时间），GopCache 只在 iOS 启用。这是 M5 的已知取舍，在 13 中拆成独立卡。
- iOS：直接缓存 `CVPixelBuffer`（IOSurface），显示时入队 layer。
- 淘汰：超预算时淘汰离当前位置最远的帧；flush/换源时清空；generation 变化清空。

### 4.4 帧序号
- `current_frame_index()`：MP4 用 SampleIndex（呈现顺序，edit list 剔除的不计）；HLS 返回 None（1.0 可用 `EXT-X-PROGRAM-DATE-TIME` 推算）。
- `seek_to_frame(index)`（Rust 便捷 API）= `seek(pts_of_frame(index), Exact)`。

## 5. 统计
```rust
pub struct SeekStats { pub count: u64, pub exact_count: u64, pub last_latency_ms: u32,
  pub p50_latency_ms: u32, pub p95_latency_ms: u32, pub decode_only_frames_last: u32,
  pub gop_cache_hits: u64, pub gop_cache_misses: u64, pub gop_cache_bytes: usize }
```
包含在 `PlaybackStats.seek` 中；seek 延迟 = 调用 `seek()` 到 `on_first_frame_rendered`。

## 6. 正确性验收（详见 11 §4）
- 帧号测试片：1000 次随机 Exact seek → 读回帧号 == 期望，100%。
- 步进：从随机位置 +1 ×50、−1 ×50、±10 ×20，每步帧号严格 ±n。
- 含 B 帧、open GOP（HEVC CRA）、edit list、VFR 文件均需通过。
- 延迟目标（真机 1080p H.264，GOP 2s）：Exact seek p50 ≤ 300ms、p95 ≤ 600ms；GopCache 命中的后退步进 ≤ 1 vsync。
