# 06 · 解码：Decoder trait、MediaCodec、VideoToolbox、能力探测、软解策略

## 1. Trait
```rust
pub trait VideoDecoder: Send {
    fn name(&self) -> &str;                         // 如 "c2.qti.avc.decoder"、"VideoToolbox(hw)"
    fn is_hardware(&self) -> bool;
    /// 非阻塞：解码器无空闲输入时返回 Err(WouldBlock) 并保留 packet 由调用方重试
    fn queue(&mut self, pkt: &Packet) -> Result<(), DecodeError>;
    fn signal_eos(&mut self) -> Result<(), DecodeError>;
    /// 非阻塞：取一个已解码帧（按输出顺序 = 呈现顺序）
    fn dequeue(&mut self) -> Result<Option<VideoFrame>, DecodeError>;
    fn flush(&mut self) -> Result<(), DecodeError>; // 丢弃全部输入/输出，generation += 1
    fn reconfigure(&mut self, fmt: &VideoFormat) -> Result<ReconfigureOutcome, DecodeError>; // Seamless | NeedsRecreate
    fn set_output(&mut self, out: Option<&VideoOutputTarget>) -> Result<(), DecodeError>;
    fn counters(&self) -> DecoderCounters;          // queued, decoded, dropped, skipped, errors
}
pub trait AudioDecoder: Send { /* 同形；dequeue 返回 AudioFrame（PCM） */ }
pub enum DecodeError { WouldBlock, Transient(PlatformCode), Recoverable(PlatformCode), Fatal(PlatformCode), Unsupported }
pub struct DecoderCounters { pub queued: u64, pub rendered: u64, pub dropped: u64, pub skipped_decode_only: u64, pub errors: u32, pub recreations: u32 }
```
引擎对 `DecodeError` 的统一处理：
| 错误 | 处理 |
|---|---|
| `WouldBlock` | 稍后重试（正常背压） |
| `Transient` | 重试同一操作，最多 3 次，间隔 10ms |
| `Recoverable` | `flush()` → 从当前位置前最近 sync sample 重新喂；warning `DecoderRecreated` |
| `Fatal` | 销毁并重建解码器（最多 **3 次/30s**），从前一个 sync 重新解码；超限 → `DecoderFailed (4003)` |
| `Unsupported` | 尝试下一个候选解码器（§6），全失败 → `CodecUnsupported (4001)` |

## 2. Android：AMediaCodec（NDK，ndk crate 绑定）
### 2.1 创建与配置
1. 候选列表来自能力探测（§5）：按 `[硬件优先 → 软件]` 排序；用 `AMediaCodec_createCodecByName(name)` 创建（**不要**只用 `createDecoderByType`，以便控制候选顺序与回退）。
2. `AMediaFormat`：`mime`（`video/avc`、`video/hevc`、`video/av01`、`audio/mp4a-latm`）、`width`、`height`、`csd-0`/`csd-1`（AVC：SPS/PPS Annex-B；HEVC：VPS+SPS+PPS 合并为 `csd-0`）、`max-input-size`（= 最大样本 × 1.2，至少 1MB@1080p）、`priority=0`（实时）、`operating-rate`（帧率 × 播放速率，可选）、`low-latency=0`。
3. `AMediaCodec_setAsyncNotifyCallback`（**API 28**）注册四个回调：`onAsyncInputAvailable / onAsyncOutputAvailable / onAsyncFormatChanged / onAsyncError` [1]。回调中仅把 `(generation, index, info)` 推入 SPSC 队列并 unpark playback 线程。
4. `AMediaCodec_configure(codec, fmt, window, null, 0)`：视频有 Surface 时直接绑定 `ANativeWindow`；无 Surface 时（detach 或测试）绑定一个 1×1 的占位 `AImageReader` window，以便保持解码器存活。
5. `AMediaCodec_start`。

### 2.2 输入
- 从队列取 input index → `AMediaCodec_getInputBuffer` → 写入 Annex-B 数据（长度前缀 → `00 00 00 01`）→ `AMediaCodec_queueInputBuffer(idx, 0, size, pts_us, flags)`。
- flags：EOS 用 `AMEDIACODEC_BUFFER_FLAG_END_OF_STREAM`；参数集变化时先 queue 一个 `BUFFER_FLAG_CODEC_CONFIG` 包（若 `reconfigure` 判定为 Seamless）。
- **decode-only**：Android 14（API 34）起 `AMEDIACODEC_BUFFER_FLAG_DECODE_ONLY = 32` 可让解码器跳过输出 [2]；API < 34 时由引擎在输出端按 pts 丢弃（render=false）。

### 2.3 输出
- `onAsyncOutputAvailable(idx, info)`：`info.presentationTimeUs`、`flags`。引擎决定：
  - 渲染：`AMediaCodec_releaseOutputBufferAtTime(codec, idx, release_ns)`（API 21）——`release_ns` 为 `CLOCK_MONOTONIC` 纳秒，系统会在该时间之后的第一个 vsync 显示 [1]；
  - 丢弃：`AMediaCodec_releaseOutputBuffer(codec, idx, false)`。
- 释放时间不得早于 now−20ms、不得晚于 now+1s（超出则系统可能直接丢帧）；我们只在 `release_ns − now ≤ 50ms` 时提交（其余保留在 pending 队列，最多 4 帧）。
- `onAsyncFormatChanged`：读取 `width/height/crop-*/color-*`，更新 `video_size` 并发事件。
- 渲染回执：`AMediaCodec_setOnFrameRenderedCallback`（**API 33**）返回 `(mediaTimeUs, systemNano)`，用于统计实际呈现时间与 A/V 偏差；API < 33 用 `release_ns` 近似。

### 2.4 Flush / reset / surface 切换
- `flush()`：`AMediaCodec_flush` → generation += 1 → **async 模式下 flush 后必须再调用 `AMediaCodec_start`** 才会重新回调 input（MediaCodec 文档要求）[3]。旧 generation 的回调项丢弃且不 release。
- Surface 切换：`AMediaCodec_setOutputSurface`（API 23）无需重建；失败则重建。
- 错误：`onAsyncError(error, actionCode, detail)`：`AMediaCodecActionCode_isTransient(actionCode)` → `Transient`；`isRecoverable` → `Recoverable`（API 28）；否则 `Fatal`。`AMEDIA_ERROR_INSUFFICIENT_RESOURCE`（若可识别）→ `DecoderResourcesExhausted` 4004。
- 已知设备坑（参考 ExoPlayer `MediaCodecVideoRenderer`/`MediaCodecUtil` 的设备列表 [4]）：维护 `quirks.toml`（设备 MODEL/codec 名 → 规避项），0.1 只收录：flush 后需重建的解码器、`setOutputSurface` 不可靠的解码器。

### 2.5 音频解码
- AAC：同样走 AMediaCodec（`audio/mp4a-latm`，`csd-0 = AudioSpecificConfig`），输出 PCM 16-bit（`pcm-encoding` 可请求 float，API 24+）。
- 不使用 tunneled/offload（1.0 后评估）。

## 3. Apple：VideoToolbox
### 3.1 创建
1. `CMVideoFormatDescriptionCreateFromH264ParameterSets` / `CMVideoFormatDescriptionCreateFromHEVCParameterSets`（`nal_length_size`=4），AV1 用 `CMVideoFormatDescriptionCreate` + `av1C` extension（仅硬件支持的设备）。
2. `decoderSpecification`：`kVTVideoDecoderSpecification_EnableHardwareAcceleratedVideoDecoder = true`（macOS 有效；iOS 默认硬件）；`HardwareOnly` 偏好时加 `RequireHardwareAcceleratedVideoDecoder = true`。
3. `destinationImageBufferAttributes`：`kCVPixelBufferPixelFormatTypeKey = 420YpCbCr8BiPlanarVideoRange`（8-bit）或 `420YpCbCr10BiPlanarVideoRange`（10-bit）、`kCVPixelBufferIOSurfacePropertiesKey = {}`、`kCVPixelBufferMetalCompatibilityKey = true`。
4. `VTDecompressionSessionCreate(..., outputCallback)`；`kVTDecompressionPropertyKey_RealTime = true`（播放时）。
5. 硬件能力：`VTIsHardwareDecodeSupported(kCMVideoCodecType_HEVC)`（iOS 11+）[5]。

### 3.2 解码
- 每个 Packet → `CMBlockBufferCreateWithMemoryBlock`（引用 `Bytes`，用自定义 `CMBlockBufferCustomBlockSource` 在释放时 drop，零拷贝）→ `CMSampleBufferCreateReady`（`CMSampleTimingInfo{duration, pts, dts}`）。
- `VTDecompressionSessionDecodeFrame(session, sbuf, flags, refcon=generation, &infoOut)`；flags：`kVTDecodeFrame_EnableAsynchronousDecompression | kVTDecodeFrame_EnableTemporalProcessing`（后者让 VT 按呈现顺序输出）。decode-only 帧加 `kVTDecodeFrame_DoNotOutputFrame`（seek 跳帧时省掉输出）[6]。
- 输出回调 `(refcon, status, infoFlags, imageBuffer, pts, duration)`：`status != noErr` 或 `infoFlags & kVTDecodeInfo_FrameDropped` → 计数；否则 `CVPixelBufferRetain` 后推入 SPSC。
- 背压：VT 没有 input slot 概念，引擎限制 in-flight ≤ 8 帧（计数器在回调中递减）。
- EOS：`VTDecompressionSessionFinishDelayedFrames` + `VTDecompressionSessionWaitForAsynchronousFrames`（在 playback 线程，最多等 100ms）。

### 3.3 Flush / 失效
- flush：`WaitForAsynchronousFrames` 后 generation += 1，丢弃旧 refcon 的输出。
- 参数集变化：`VTDecompressionSessionCanAcceptFormatDescription(session, newFmt)` → true 则继续，否则重建（HLS 换档常见）。
- **App 进入后台**：iOS 会使硬件 session 失效，解码返回 `kVTInvalidSessionErr (-12903)`；处理：标记 `Recoverable`，前台恢复时重建 session，从当前位置前的 sync 重新解码（AVPlayer 同样行为）。`kVTVideoDecoderMalfunctionErr (-12911)` → `Fatal` 重建。
- 音频：`AudioConverterNew`（AAC → LPCM Float32 交错），`AudioConverterFillComplexBuffer` 拉取式喂数据；`AudioConverterReset` 用于 flush。

## 4. 软件解码（ferro-engine-codec-sw，feature 门控）
| 编解码 | crate | 许可 | 用途 |
|---|---|---|---|
| AAC-LC | `symphonia-codec-aac` 0.6 | MPL-2.0 | 桌面测试；移动端兜底（HE-AAC 不支持）[7] |
| AV1 | `rav1d` | BSD-2-Clause | 无 AV1 硬解设备的兜底（性能限 1080p30） |
| PCM | 自写 | — | 测试 |
| H.264/HEVC | **无** | — | 专利原因，见 12 |

## 5. 能力探测
- Android：Rust 无法直接调用 `MediaCodecList`（NDK 的 `AMediaCodecInfo`/`AMediaCodecStore` 在较新 API 才有），因此由 Kotlin 壳在 `FerroPlayer.Builder.build()` 时一次性读取 `MediaCodecList(REGULAR_CODECS)`：每个解码器的 `name`、`isHardwareAccelerated`（API 29）/`isSoftwareOnly`、`supportedTypes`、`CodecCapabilities.profileLevels`、`VideoCapabilities.areSizeAndRateSupported(w,h,fps)`、`getSupportedPerformancePoints()`（API 29）填成 `CodecInfo` 记录列表（UniFFI Record），一次性传给 Ferro Engine（不用 JSON，核心里不需要 JSON 解析器），缓存在进程内。
  - API 28 无 `isHardwareAccelerated`：用名字前缀判断（`OMX.google.`、`c2.android.` 视为软件）。
- Apple：`VTIsHardwareDecodeSupported` + 尝试创建 session（缓存结果）；HEVC 10-bit、AV1 按设备区分。
- 结果用于：轨道 `supported` 标记、HLS variant 剔除、`DecoderPreference` 排序。

## 6. 选择与回退策略
```
candidates = caps.decoders_for(fmt)                  // 支持该 mime + profile/level + 尺寸/帧率
order by: (hardware first unless PreferSoftware), (exact profile/level match), (vendor 名优先于 c2.android)
for c in candidates:
    try create+configure+start; 若前 500ms 内首帧输出失败 → 记录并尝试下一个
HardwareOnly 且无硬件候选 → CodecUnsupported
选中软件解码器 → warning SoftwareDecoderSelected
```
运行中硬解致命失败 3 次 → 切下一个候选（通常是软件）继续，并发 warning。

## 参考
1. NDK `NdkMediaCodec.h`（`setAsyncNotifyCallback` API 28、`releaseOutputBufferAtTime` API 21、`setOnFrameRenderedCallback` API 33）：https://android.googlesource.com/platform/frameworks/av/+/refs/heads/main/media/ndk/include/media/NdkMediaCodec.h ；文档 https://developer.android.com/ndk/reference/group/media
2. `MediaCodec.BUFFER_FLAG_DECODE_ONLY`（API 34；NDK 头文件注释 "introduced in API 34"）：https://developer.android.com/reference/android/media/MediaCodec#BUFFER_FLAG_DECODE_ONLY
3. MediaCodec 异步模式与 flush：https://developer.android.com/reference/android/media/MediaCodec#asynchronous-processing-using-buffers
4. Media3 `MediaCodecVideoRenderer`（设备 quirks 参考）：https://github.com/androidx/media/blob/release/libraries/exoplayer/src/main/java/androidx/media3/exoplayer/video/MediaCodecVideoRenderer.java
5. `VTIsHardwareDecodeSupported`：https://developer.apple.com/documentation/videotoolbox/vtishardwaredecodesupported(_:)
6. `VTDecodeFrameFlags`：https://developer.apple.com/documentation/videotoolbox/vtdecodeframeflags
7. Symphonia：https://github.com/pdeljanov/Symphonia
