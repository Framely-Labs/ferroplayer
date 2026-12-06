# 05 · HLS：VOD / Live、TS + fMP4、AES-128、ABR、带宽估计、缓冲策略

依据：RFC 8216 [1] 及其后续修订草案 rfc8216bis [2]；Apple HLS Authoring Spec [3]。Playlist 解析使用 `m3u8-rs` 6.x（MIT）[4]，不支持的标签由我们在其 `unknown_tags` 上补解析。

## 1. 支持范围
| 功能 | 0.2 | 1.0 | 不支持 |
|---|---|---|---|
| Master playlist：`EXT-X-STREAM-INF`（BANDWIDTH、AVERAGE-BANDWIDTH、CODECS、RESOLUTION、FRAME-RATE）、`EXT-X-MEDIA`（AUDIO/SUBTITLES 组） | ✅ | | |
| Media playlist：`EXTINF`、`EXT-X-TARGETDURATION`、`EXT-X-MEDIA-SEQUENCE`、`EXT-X-DISCONTINUITY-SEQUENCE`、`EXT-X-ENDLIST`、`EXT-X-PLAYLIST-TYPE`、`EXT-X-BYTERANGE`、`EXT-X-MAP`、`EXT-X-DISCONTINUITY`、`EXT-X-PROGRAM-DATE-TIME`、`EXT-X-INDEPENDENT-SEGMENTS`、`EXT-X-START` | ✅ | | |
| `EXT-X-KEY METHOD=AES-128`（整段 CBC，PKCS7） | ✅ | | |
| `METHOD=SAMPLE-AES`、`SAMPLE-AES-CTR`（FairPlay/Widevine） | | | ❌（DRM 非目标） |
| 分片格式：MPEG-TS（H.264/HEVC + AAC ADTS）、fMP4/CMAF | ✅ | | |
| 独立音频 rendition（`EXT-X-MEDIA TYPE=AUDIO`） | ✅ | | |
| WebVTT 字幕 rendition | | ✅ | |
| `EXT-X-GAP`、`EXT-X-SKIP`(delta)、`EXT-X-SERVER-CONTROL` | | ✅ | |
| LL-HLS（`EXT-X-PART`、`PRELOAD-HINT`、blocking reload） | | | 1.0 后评估 |
| `EXT-X-I-FRAME-STREAM-INF`（缩略图/快速 seek） | | ✅ | |

## 2. 组件
```rust
pub struct HlsSource { master: Option<MasterPlaylist>, tracker: PlaylistTracker, loader: SegmentLoader,
                       abr: AbrController, bw: BandwidthMeter, timeline: TimelineMapper }
pub struct PlaylistTracker;   // 每个已选 media playlist 一个刷新计时器
pub struct SegmentLoader;     // 下载、解密、交给 demuxer，记录 (bytes, elapsed) 给 BandwidthMeter
pub trait AbrController { fn select(&mut self, ctx: &AbrContext) -> VariantId; }
pub trait BandwidthMeter { fn on_transfer(&mut self, bytes: u64, elapsed_us: u64); fn estimate_bps(&self) -> Option<u64>; }
```

## 3. VOD
- `EXT-X-ENDLIST` 存在或 `PLAYLIST-TYPE=VOD`：时长 = ΣEXTINF；seekable 全程。
- 段定位：前缀和数组 `seg_start[i]`；`seek(t)` → 二分得到段 `i`；若 `EXT-X-INDEPENDENT-SEGMENTS` 未声明且段首非关键帧（TS 首个视频 PES 无 IDR），自动从 `i-1` 开始下载并 decode-only 到 t。
- `EXTINF` 与实际媒体时长不一致时，以**媒体 PTS** 为准修正 `seg_start`（第一次下载该段后更新）。

## 4. Live
- **起播位置**：若有 `EXT-X-START:TIME-OFFSET` 用之；否则按 RFC 8216 §6.3.3，从距末尾 **至少 3 个 target duration** 的段开始 [1]。
- **刷新**：上次加载后 playlist 有变化 → 下一次在 `target_duration` 后刷新；无变化 → `target_duration / 2` 后重试（RFC 8216 §6.3.4）。连续 `3 × target_duration` 无新段 → warning；`max(6 × target_duration, 30s)` 无新段 → `NetworkTimeout`。
- **段对齐**：用 `EXT-X-MEDIA-SEQUENCE` 对齐新旧 playlist；切换 variant 时用 `EXT-X-PROGRAM-DATE-TIME`（有则）或媒体序号对齐。
- **落后窗口**：当前读取位置的段已从 playlist 移除 → warning `FellBehindLiveWindow`，跳到新的起播位置并发 `on_position_discontinuity(Reason::LiveWindowReset)`。
- **DVR**：`seekable_range = [第一个段 start, 末尾 - 3 × target_duration]`；`duration()` 返回 None。
- **Live 边缘漂移控制**：目标延迟 `target_live_offset = 3 × target_duration`；实际延迟 > 目标 + 2 × target_duration 持续 10s → 以 1.03× 速率追赶（需要 0.2 的变速能力，未启用变速时直接跳段）；< 目标 − 1 × target_duration → 0.97×。

## 5. 时间轴（TimelineMapper）
- TS PTS 是 33 位 90kHz：解包时做回绕展开（与上一 PTS 差值 < −2^32 视为回绕，加 2^33）。
- 每个 discontinuity 序号维护一个偏移 `offset[d]`：新段首个 PTS 映射到 `seg_start[i]`，`pts_out = pts_in + offset[d]`；遇到 `EXT-X-DISCONTINUITY` 重算，并给第一个 Packet 打 `DISCONTINUITY` 标志（解码器按需重建，见 06 §5）。
- fMP4 段用 `tfdt` 作为媒体时间；同一 discontinuity 内 `tfdt` 必须单调。

## 6. AES-128
- 密钥 URI 下载（同 headers），缓存（同 URI 不重复下载）；`IV` 属性缺失时用媒体序号的 128 位大端表示（RFC 8216 §5.2）。
- 实现：`aes` + `cbc` crate（RustCrypto，MIT/Apache），流式解密：每 16 字节块解密，最后一块去 PKCS7 填充；填充非法 → `DecryptionFailed`。
- 密钥失败重试 3 次（指数退避 0.5/1/2s），仍失败 → `KeyLoadFailed`（recoverable）。

## 7. 缓冲策略（LoadControl，HLS 与渐进式共用）
| 参数 | 默认 | 含义 |
|---|---|---|
| `min_buffer_ms` | 15,000 | 低于此值 loader 一定继续加载 |
| `max_buffer_ms` | 50,000 | 高于此值 loader 停止 |
| `buffer_for_playback_ms` | 2,500 | 起播/seek 后达到即可开始播放 |
| `buffer_for_playback_after_rebuffer_ms` | 5,000 | 卡顿恢复门槛（防止反复卡） |
| `target_buffer_bytes` | 视频轨 32MB / 音频 2MB | 字节上限，先到为准 |
| 本地文件 | min 1,000 / max 5,000 / playback 500 | 本地源自动套用 |

对照：ExoPlayer 当前 `DefaultLoadControl` 默认值为 min/max 50,000ms、`bufferForPlayback` 1,000ms、`afterRebuffer` 2,000ms（2026-12 release 分支源码）[5]。我们 `min_buffer_ms` 取 15s 以降低移动端流量与内存，起播门槛取更保守的 2.5s/5s 以减少反复卡顿；两者都可配置，并在 M7 性能对比中复核。

## 8. 带宽估计（BandwidthMeter）
- 每个分片（及 ≥ 64KB 的 key/playlist 请求）记录样本 `(bytes, elapsed_us)`，`elapsed` 从**首字节到达**算起（排除 TTFB，TTFB 单独统计）。
- 估计器：**加权滑动百分位**（与 ExoPlayer `SlidingPercentile` 同思路 [6]）：窗口按权重 `sqrt(bytes)` 累计到上限 2000，取加权 **50 百分位**的吞吐量。
- 冷启动：无样本时用 `initial_bitrate_estimate`（默认 1,000,000 bps；可由宿主传入上次会话的估计值）。
- 网络类型变化（宿主可通知 `on_network_changed`）时清空窗口。

## 9. ABR 算法（默认 `ThroughputBufferAbr`）
输入：`est_bps`、当前缓冲 `buf_ms`、variants 按 BANDWIDTH 升序、播放速率、屏幕尺寸约束。
```
usable = est_bps * 0.7                  // bandwidth_fraction（ExoPlayer AdaptiveTrackSelection 默认 0.7）[7]
ideal  = 满足 variant.bandwidth * rate ≤ usable 且 分辨率 ≤ 约束 的最高 variant（都不满足取最低）
if ideal > current:
    仅当 buf_ms ≥ 10_000 (min_duration_for_quality_increase) 才升档；否则保持
if ideal < current:
    若 buf_ms ≥ 25_000 (max_duration_for_quality_decrease) 则暂不降档（缓冲足够撑过去）
    否则立即降档
紧急：buf_ms < 2_000 且最近一段下载耗时 > 段时长 → 直接降到最低档
```
- 切换粒度：只在**段边界**切换；升档时新 variant 从「当前读取位置之后的下一段」开始，已缓冲的低质量段保留（不丢弃，0.2 简化）。
- 防振荡：两次切换间隔 ≥ 5s（除紧急降档）。
- `BANDWIDTH` 用峰值；有 `AVERAGE-BANDWIDTH` 时用平均值做比较。
- 不支持的 CODECS（能力探测失败）的 variant 直接剔除。

## 10. 网络与重试
- HTTP：`ureq` 3.x + `rustls`（含 Mozilla 根证书 `webpki-roots`，或 Android/iOS 平台验证器 `rustls-platform-verifier`——**优先后者**，以尊重系统信任库和企业 CA）。
- 重试：连接错误/5xx/超时 → 退避 0.5s、1s、2s（加 ±20% 抖动），3 次后：VOD 段→ 错误；Live 段 → 跳过该段（warning `SegmentSkipped`）。404 的 Live 段直接跳过。
- 重定向最多 5 次；最终 URL 作为相对 URI 的基准。
- Cookie/鉴权：只透传宿主给的 headers；不存储 cookie（1.0 前）。

## 参考
1. RFC 8216：https://www.rfc-editor.org/rfc/rfc8216
2. draft-pantos-hls-rfc8216bis：https://datatracker.ietf.org/doc/draft-pantos-hls-rfc8216bis/
3. Apple HLS Authoring Specification：https://developer.apple.com/documentation/http-live-streaming/hls-authoring-specification-for-apple-devices
4. m3u8-rs：https://crates.io/crates/m3u8-rs
5. Media3 `DefaultLoadControl`：https://developer.android.com/reference/androidx/media3/exoplayer/DefaultLoadControl
6. Media3 `DefaultBandwidthMeter`：https://developer.android.com/reference/androidx/media3/exoplayer/upstream/DefaultBandwidthMeter
7. Media3 `AdaptiveTrackSelection`：https://developer.android.com/reference/androidx/media3/exoplayer/trackselection/AdaptiveTrackSelection
