# 11 · 测试计划

## 1. 测试金字塔
| 层 | 数量级 | 运行处 | 时长目标 |
|---|---|---|---|
| L1 单元测试（纯 Rust，`#[test]`） | 500+ | Linux 构建机（`tools/check.sh`） | < 60s |
| L2 属性 + fuzz（`proptest`、`cargo-fuzz`） | 每个解析器一个 fuzz 目标 | 每张解析器卡 60s（`tools/check.sh --fuzz`）/ 里程碑收尾 `--full` 每目标 10 分钟 | 冒烟 10min |
| L3 确定性仿真（testkit：Fake* + FakeClock） | 100+ 场景 | Linux 构建机（`tools/check.sh`） | < 2min |
| L4 语料一致性（ferro-probe vs ffprobe；ferro-headless 时间线） | 40+ 文件 | Linux 构建机（`tools/check.sh`） | < 5min |
| L5 平台集成（Android instrumented、iOS XCTest） | 30+ | 模拟器（Linux 构建机/Mac）| < 15min |
| L6 真机验收（同步、seek 精度、性能、能耗） | 每里程碑 | 真机（Mac 插线 iPhone；Android 真机待定） | 手动/脚本 |

## 2. 关键单元/仿真用例（示例）
- `MediaTime`：rescale 往返、i128 不溢出（ticks = i64::MAX/2，tb 1/90000 → 1/1e9）、`cmp_exact` 与浮点比较不同的边界。
- MP4：负 ctts（v1）、v0 ctts 溢出重解释、`elst` 空编辑 + 正常编辑、`co64`、`stz2`、缺 `stss`、fMP4 `default-base-is-moof`、`trun` 首样本 flags。
- TS：PES 跨包、PTS 回绕（0x1FFFFFFFF → 0x0）、PAT/PMT 版本变化、ADTS 多帧。
- m3u8：相对 URI 解析、BYTERANGE 连续省略 offset、IV 缺失时按序号生成。
- ABR：给定带宽序列与缓冲曲线，断言 variant 序列（表驱动）。
- 同步：FakeDecoder 慢 30% → 丢帧率 ≈ 23% 且 A/V 偏差 p95 ≤ 30ms；音频锚点单次跳 40ms → 被拒绝；连续 3 次 → 接受。
- 状态机：转换表 100% 覆盖（`cargo llvm-cov` 报告 engine crate 行覆盖 ≥ 85%）。
- 资源：FakeCodec 计数验证「每个 output index 恰好 release 一次」「flush 后旧 generation 不 release」。

## 3. 测试媒体语料（Corpus）
**原则：仓库只存生成脚本和小于 200KB 的样例；大文件按需下载/生成并校验 SHA-256。** 清单文件 `testdata/corpus.toml` 记录来源、许可、用途、哈希。

| ID | 内容 | 来源 / 生成方式 | 许可 | 用途 |
|---|---|---|---|---|
| SYN-01..20 | 合成视频：`testsrc2` + 帧号烧录 + 1kHz/每秒白闪嘀声 | 在 Linux 构建机上用 ffmpeg CLI 生成（libx264/libx265/SVT-AV1 编码），脚本入库 | 我们自己的内容（Apache-2.0/CC0，待定）；生成工具的许可不传染输出 | 帧精确、同步、编解码矩阵 |
| SYN 变体 | H.264 Baseline/Main/High、HEVC Main/Main10、AV1；B 帧 0/3；GOP 1s/2s/10s；open GOP（x265 `open-gop=1`）；VFR；23.976/25/29.97/50/59.94/60；1080p/4K；edit list；faststart 有/无；fMP4 | 同上 | 同上 | 解复用与解码一致性 |
| SYN-HLS-* | 由 SYN 生成 HLS：TS 与 fMP4 分片、4 档码率、AES-128、discontinuity（拼接不同编码参数）、Live 模拟（脚本滚动更新 playlist） | ffmpeg `-f hls` + 自写 playlist 滚动脚本 | 同上 | HLS |
| BBB / Sintel / ToS | Big Buck Bunny、Sintel、Tears of Steel | Blender Foundation 官方 | CC BY 3.0（须署名）[1] | 真实内容性能/观感 |
| EXO-* | Media3 测试资源（`libraries/test_data`） | androidx/media | Apache-2.0 [2] | 解析器边界用例 |
| APPLE-HLS | Apple 示例 HLS 流（bipbop 等） | developer.apple.com/streaming/examples | Apple 条款；**只在线引用，不下载入库** [3] | HLS 兼容性 |
| CONF-H264/H265 | ITU-T H.264.1 / H.265.1 一致性码流（部分） | ITU-T | ITU 条款，**不再分发**，测试时下载 | 解码器边界（仅桌面/真机验证平台解码器） |
| PHONE-* | iPhone/Android 录像（负 ctts、旋转矩阵、HDR HLG/Dolby Vision 8.4） | 维护者自拍素材（需同意，不入公开库） | 私有 | 真实设备文件 |

## 4. 一致性与精确度测试
### 4.1 解复用一致性
`ferro-probe --packets --json f.mp4` 与 `ffprobe -v error -show_packets -select_streams v:0 -of json f.mp4` 对比 `pts, dts, size, flags K`（rescale 到同一 timebase）：**逐包完全一致**；edit list 差异按 ffprobe 的 `-ignore_editlist 0` 语义对齐。

### 4.2 Seek 精度
- 测试片每帧左上角 4×16 色块条编码 24-bit 帧号（黑/白，块 32×32 px），中间烧录十进制数字（便于人工核对）。
- 读回：测试模式 `VideoOutput::Callback`（桌面）、Android `AImageReader`（`AIMAGE_FORMAT_YUV_420_888`，读 Y 平面色块）、iOS 读 `CVPixelBuffer` Y 平面。
- 用例：1000 次随机 Exact seek（固定随机种子）、50 次 +1 步进、50 次 −1 步进、20 次 ±10；四种 SeekMode 的落点与 SampleIndex 计算的期望一致。**通过标准：100%**。

### 4.3 HLS
- VOD：各分片格式完整播放、seek 到每个段边界 ±1 帧。
- Live：模拟服务器在 Linux 构建机上滚动 playlist（target duration 4s，窗口 6 段），播放 30 分钟：无卡死、边缘延迟 = 12s ± 4s。
- 网络：`tc netem`（Linux）注入 300ms RTT、1% 丢包、带宽阶梯 8→2→0.5→8 Mbps，断言 ABR 降/升档序列与卡顿次数（≤ 1 次/阶梯）。

## 5. A/V 同步测量方法
1. **内部测量（每次自动）**：对每个显示的视频帧，`video_present_ns`（Android API 33+ `OnFrameRendered.systemNano`；API < 33 用 release_ns；iOS 用 timebase 换算的显示时刻）与同一媒体时间点的音频呈现时间 `audio_present_ns(pts)`（由 AudioClock 锚点反推）之差 = A/V 偏差；输出直方图（p50/p95/max）到 `stats().sync`。
2. **外部测量（每里程碑一次，真机）**：播放 SYN 同步片（每秒一次全屏白闪 + 同一时刻 1kHz 20ms 嘀声），用 iPhone 240fps 慢动作录像同时拍屏幕并录音（或光电二极管 + 麦克风接到 USB 声卡），脚本 `tools/avsync-analyze.py` 检测每次闪光帧与嘀声起点，得出偏差（分辨率 ≈ 4ms）。同条件下测 ExoPlayer/AVPlayer 作为对照。
3. **蓝牙**：同上，报告包含蓝牙路由延迟补偿是否正确（目标 |偏差| ≤ 60ms）。
- 通过标准：08 §7。

## 6. 性能基准（对比 ExoPlayer / AVPlayer）
| 指标 | 方法 | 0.2 目标（相对对照） |
|---|---|---|
| 首帧时间 TTFF（本地 MP4 / LAN HLS） | `load()` → `on_first_frame_rendered`；ExoPlayer `onRenderedFirstFrame`；AVPlayer `isReadyForDisplay` KVO | ≤ 对照 × 1.2 |
| Exact seek 延迟 | 09 §5 | ≤ 对照（AVPlayer 零容差 seek）× 1.0 |
| 丢帧率（1080p60、4K30，10 分钟） | `stats().dropped` vs ExoPlayer `DecoderCounters.droppedBufferCount` | ≤ 对照 + 0.2pp |
| CPU（`top`/Instruments） | 播放 5 分钟平均 | ≤ 对照 × 1.2 |
| 常驻内存 | `dumpsys meminfo` / Xcode Memory | ≤ 对照 × 1.2（Rust 侧 ≤ 60MB@1080p） |
| 能耗 | Android `dumpsys batterystats`（30 分钟）/ iOS Instruments Energy Log | ≤ 对照 × 1.1 |
| 包体增量 | AAR so（arm64）/ XCFramework slice | ≤ 4MB / ≤ 4MB（strip 后） |
- 方法：每项 5 次取中位数；设备充满电、飞行模式 + Wi-Fi、屏幕亮度固定 50%、冷却 5 分钟；HLS 服务器在 Linux 构建机上（nginx 或 `python -m http.server`），同一 LAN。
- 对照 app：`samples/bench-exoplayer`（Media3 1.10.x）、`samples/bench-avplayer`。

## 7. 设备矩阵
| 平台 | 设备 | 跑什么 | 在哪 |
|---|---|---|---|
| Android 模拟器 | x86_64 API 28、30、34、35、36（Google APIs 镜像） | L5 功能、生命周期、API 兼容 | **Linux 构建机**（`scripts/capped-run.sh`，模拟器 12G 上限，`-gpu swiftshader_indirect`） |
| Android 真机 | 待 维护者提供（建议：1 台高通旗舰 API 35+、1 台联发科/中端 API 30–33、1 台 API 28–29 老机） | L6 硬解、同步、性能、能耗 | 插在 Linux 构建机或 Mac（`adb`） |
| iOS 模拟器 | iOS 15（最低）、iOS 18、iOS 26（最新 Xcode 附带） | L5 功能（注意：模拟器 VideoToolbox 走 Mac 硬件，性能数据无效） | Mac |
| iPhone 真机 | 待提供（建议：一台 A15+、一台最新机型） | L6 全部 | Mac（插线） |
| macOS | Apple Silicon Mac | 桌面集成测试（VT 路径） | Mac |
| Linux | Linux 构建机| L1–L4 | Linux 构建机|
注意：Android 模拟器的 MediaCodec 多为 goldfish/软件实现，**硬解相关结论只以真机为准**。

## 8. 回归门槛
- 每个 PR：L1–L4 全绿；`cargo deny` 通过；改动 sync/seek/decode 的 PR 必须附 L3 仿真报告。
- 每个里程碑：L5 + L6 报告（同步直方图、seek 精度、性能表）存入 `docs/reports/Mx.md`。

## 9. 音频（音乐播放）测试
| 类别 | 用例 | 通过标准 |
|---|---|---|
| 解码正确性 | 每种格式（MP3 CBR/VBR、AAC-LC/HE-AAC、ALAC、FLAC 16/24-bit、Vorbis、Opus、WAV PCM/float/extensible）解码结果与参考解码（`ffmpeg -f f32le`）比较 | PCM SNR ≥ 90dB（有损格式与参考解码器比较）；无损格式**逐样本相同** |
| Gapless | 用连续正弦（或一段音乐）切成 3 段分别编码为 MP3(LAME)/AAC(iTunSMPB)/Opus/FLAC/Vorbis；队列播放，RecordingAudioSink 抓取输出 PCM 与原始拼接信号比较 | 无损：逐样本一致；有损：拼接点 ±5ms 窗口内无 > −60dBFS 的点击（差分能量检测），总长度误差 0 样本 |
| Crossfade | 3s EqualPower，两路 0dBFS 正弦 | 混合包络与理论曲线误差 ≤ 0.5dB；无削波 |
| ReplayGain | 带 Track/Album/R128 标签的文件；`prevent_clipping` | 输出 RMS 与期望增益误差 ≤ 0.1dB；峰值 ≤ 1.0 |
| 队列 | 增删移、repeat Off/One/All、shuffle（固定种子）、`previous` 3s 规则、修改「已预取下一曲」 | 表驱动，转换序列与期望一致 |
| 元数据 | ID3v2.3/2.4（UTF-16、多 APIC）、Vorbis comments + METADATA_BLOCK_PICTURE、MP4 ilst、损坏标签 | 字段一致；损坏标签不影响播放 |
| 音频 seek | MP3 VBR Exact seek 1000 次（与 ffmpeg 解码的样本位置比对） | 样本级误差 0（Exact）；Xing 粗定位 ≤ 1% 时长 |
| 后台与会话（Android） | instrumented：`MediaController` 连接 `MediaSessionService`，发送 play/pause/next/seek；通知存在；前台服务类型正确 | 状态与命令一致；锁屏 10 分钟持续播放 |
| 后台与会话（iOS） | 真机：锁屏控制、控制中心进度拖动、AirPods 双击（next）、CarPlay（可选） | 命令生效；Now Playing 进度与实际 ±1s |
| 焦点/打断/路由 | Android：另一个 app 请求焦点、来电模拟（`adb shell` 无法模拟来电时用 `AudioManager` 测试 app）、拔耳机（`adb shell am broadcast -a android.media.AUDIO_BECOMING_NOISY` 仅测接收逻辑）、蓝牙连接/断开；iOS：Siri/来电/闹钟打断、拔耳机 | 行为符合 16 §9 表；蓝牙切换后 A/V 偏差（视频）≤ 60ms |
| 低功耗 | 纯音频 MP3 320k / AAC 256k / FLAC 锁屏 30 分钟：`dumpsys batterystats`、`simpleperf` 唤醒计数；iOS Instruments Energy | Rust 侧 CPU < 2%、唤醒 ≤ 10/s；耗电 ≤ Media3 / AVPlayer × 1.1 |

**音频语料**（加入 `corpus.toml`）：SYN-AUD-*（ffmpeg 生成：正弦扫频、分段连续信号，编码器许可不影响生成的测试内容，因为编码工具只在本地运行、不分发）；公共领域/CC 音乐：Free Music Archive 中 CC BY / CC0 曲目、Musopen（公有领域录音）[5]；带各类标签的测试文件由脚本写入（`mutagen`/`lofty` 写标签）。

## 参考
1. Blender open movies 许可（CC BY）：https://studio.blender.org/films/ ；Big Buck Bunny：https://peach.blender.org/about/
2. Media3 test_data：https://github.com/androidx/media/tree/release/libraries/test_data
3. Apple HLS examples：https://developer.apple.com/streaming/examples/
4. cargo-fuzz：https://rust-fuzz.github.io/book/cargo-fuzz.html
5. Musopen（公有领域古典录音）：https://musopen.org/ ；Free Music Archive：https://freemusicarchive.org/
