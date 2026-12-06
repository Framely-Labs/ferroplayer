# 00 · FerroPlayer 总览

> 状态：草案 v0.3（2026-12-06 PST）。规格先于代码；本目录日后原样放进仓库 `docs/spec/`。
> 项目名 **FerroPlayer** 已由 维护者选定；许可证（推荐 Apache-2.0）、仓库创建与归属**尚未批准**，见 [14-open-questions.md](14-open-questions.md)。

## 1. 愿景
FerroPlayer 是一个 **Rust 内核（Ferro Engine）、平台硬解、许可宽松** 的移动端**视频与音频（音乐）**播放引擎，通过薄绑定提供 Kotlin（Android）与 Swift（iOS）API，目标是成为 ExoPlayer / AVPlayer 之外可信的第三选择：

- **两端一致**：同一份同步、seek、缓冲、ABR 逻辑，行为可预期、可测试。
- **帧精确是一等公民**：精确 seek、正反向逐帧步进、帧序号 API。
- **默认零 copyleft**：不带 FFmpeg、不带 GPL/LGPL 代码；H.264/HEVC/AAC 解码全部交给系统解码器。
- **可观测**：自带 A/V 偏差、丢帧、解码器、缓冲、带宽统计，方便诊断。
- **内存安全**：所有解析不可信输入的代码（MP4、TS、m3u8、HTTP）都是 safe Rust。


## 1.1 决策记录：内核语言与命名（2026-12-06 PST）
| 时间（PST） | 决定 | 理由 |
|---|---|---|
| Phase-1 计划、规格 v0.1 | 推荐 **Rust** 内核 + UniFFI | 解析不可信输入的内存安全；UniFFI 自动生成 Kotlin/Swift 绑定 |
| 2026-12-06 10:53 | 维护者改为 **C++20**（规格 v0.2） | 他觉得 Rust 代码难读，可读性优先 |
| 2026-12-06 11:24 | 维护者决定**回到 Rust**，不做任何 C++（规格 v0.3，即本版） | 内存安全；目标是替代 ExoPlayer，安全与可靠性是门槛 |
| 2026-12-06 11:27 | 引擎内核定名 **Ferro Engine** | 项目/产品仍叫 FerroPlayer；公开 API 仍是 FerroPlayer（Kotlin/Swift 的 `Player`）；内核 crate `ferro-engine`，子 crate `ferro-engine-*`（02 §1） |

- **怎么解决「Rust 难读」**：新增 17《朴素 Rust 风格指南》——无 async、无自定义宏、公开 API 无显式生命周期（返回拥有所有权的类型，共享用 `Arc`）、泛型只用于少数命名 trait 边界、线程 + channel、函数 ≤ 60 行、unsafe 只在 FFI 模块并带 `// SAFETY:`；全部由 clippy/rustfmt 配置和 `tools/check.sh` 强制，并附在每张任务卡的提示词里。
- **从 C++ 那一版保留的、与语言无关的改进**：不用 CI、改用本地闸门（§1.2）；能力探测改为结构化记录列表、不用 JSON（06 §5）；每个解析器卡必须交付一个 fuzz 目标（17 §7）；本节非目标与音乐范围的一致性修正。

## 1.2 决策记录：不使用 CI（2026-12-06 PST）
- 维护者决定项目**不用任何 CI**：仓库里没有 `.github/workflows/`，不接托管或自建 runner。
- 替代：仓库内本地闸门 `tools/check.sh`（Linux 构建机：`cargo fmt --check`、`cargo clippy -D warnings`（17 的 lint 集）、规则脚本、`cargo deny`、`cargo build/test`、解析器卡 60 秒 `cargo fuzz`、按需 miri/ASan、Android 构建检查；经 `capped-run.sh` 限内存与并发）和 `tools/check-apple.sh`（Mac：Apple 构建与模拟器测试）。
- 每张任务卡开 draft PR 前必须本地通过，PR 描述粘贴 `out/check-summary.md`（10 §6、13 §0）。
## 2. 目标（Goals）
| # | 目标 | 度量 |
|---|---|---|
| G1 | Android（API 28+）与 iOS（15+）硬解播放 MP4/fMP4 | 1080p60 H.264/HEVC 真机丢帧 < 0.5% |
| G2 | 音画同步 | 稳态 A/V 偏差 p95 ≤ 20ms，max ≤ 45ms（不含 seek 后 500ms 内） |
| G3 | 精确 seek 与逐帧 | 帧号测试片 1000 次随机 exact seek + 步进 100% 正确 |
| G4 | HLS VOD + Live | TS 与 fMP4 分片、AES-128、ABR；Live 30 分钟边缘延迟漂移 < 1 个 target duration |
| G5 | 干净的公开 API | Rust/Kotlin/Swift 三份 API 语义一致，事件与错误码统一 |
| G7 | 音乐播放一等公民 | MP3/AAC/M4A/ALAC/FLAC/Opus/Vorbis/WAV；gapless 逐样本无缝；队列/随机/循环；ReplayGain；后台播放 + 系统媒体会话（Media3 MediaSession / iOS Now Playing + 远程命令） |
| G8 | 低功耗 | 纯音频播放 Rust 侧 CPU < 2%、唤醒 ≤ 10 次/秒；锁屏 30 分钟耗电 ≤ 系统播放器 × 1.1 |
| G6 | 性能不输系统播放器 | 首帧时间、seek 延迟、CPU、内存与 ExoPlayer/AVPlayer 同设备对比在 ±20% 以内（0.2 目标） |

## 3. 非目标（Non-goals，至少到 1.0）
- DRM（Widevine/FairPlay）——1.0 之后视需求评估。
- DASH、Smooth Streaming、RTSP/RTMP/WebRTC 低延迟直播。
- 内置 FFmpeg、软件 H.264/HEVC 解码（只有可选插件，见 06/12）。
- UI 控件库（只提供最小 PlayerView / PlayerLayerView 显示面；通知栏/锁屏控件由系统会话提供）。
- 媒体库管理（扫描数据库、歌单持久化、歌词滚动 UI）——引擎只提供 `probe_metadata`、批量 `MetadataScanner`、LRC 解析与队列（MA-21、MA-26），库与 UI 由宿主 app 实现。
- 高级音效（卷积混响、AutoEQ 数据库、空间音频）——引擎只内置 10 段 EQ / 低音增强 / 限幅（MA-23）与 `AudioEffect` 扩展接口。
- 编辑、转码、滤镜管线。
- 桌面平台的正式支持（Linux/macOS 只用于开发与测试）。
- 广告插入（SSAI/CSAI）、Cast、AirPlay 2 路由控制（1.0 后）。

## 4. 版本范围
| 版本 | 对应里程碑 | 范围 |
|---|---|---|
| **0.1**（首个公开预览） | M0–M5 + MA + M7 的 API 冻结部分 | **音频**：MP3/AAC/M4A/ALAC/FLAC/Ogg Vorbis/Opus/WAV 纯音频播放、gapless、队列（repeat/shuffle）、ReplayGain、元数据与封面、后台播放、Android `ferroplayer-media3` 会话适配 + 前台服务通知、iOS Now Playing + MPRemoteCommandCenter、焦点/打断/路由处理；**视频**：MP4/fMP4 本地与 HTTP 渐进式播放；Android MediaCodec + Surface + AAudio；iOS VideoToolbox + AVSampleBufferDisplayLayer + AudioUnit；四种 SeekMode；逐帧前进/后退；音量；事件/错误；Kotlin/Swift 绑定；AAR + XCFramework/SwiftPM（本地产物） |
| **0.2** | M6 + M7 | HLS VOD/Live（TS、fMP4、AES-128、discontinuity、ABR）；播放速率 0.5×–2.0×（Sonic 时域伸缩）；crossfade；HLS 纯音频流（AAC/fMP4 音频 variant、ID3 timed metadata）；性能对比报告；文档站 |
| **1.0** | M8 + 稳定化 | API 稳定承诺（semver）；字幕（WebVTT、CEA-608/708 透传）；PiP（iOS）；HDR10/HLG 透传；Metal 渲染路径；Android tunneling（可选）；可选 LGPL FFmpeg 插件（如获批）；fuzz 覆盖率与安全审查 |

## 5. 平台与最低版本（提议，待批）
| 平台 | 最低 | 原因 |
|---|---|---|
| Android | **minSdk 28**（Android 9） | `AMediaCodec_setAsyncNotifyCallback` 需 API 28；AAudio 在 8.x 有已知问题 [1] |
| iOS | **iOS 15** | Swift Concurrency 完整可用；VideoToolbox HEVC/硬解能力稳定 |
| ABI | arm64-v8a、armeabi-v7a、x86_64（模拟器）；iOS arm64、arm64-sim | |
| 开发/测试 | Linux x86_64（Linux 构建机）、macOS arm64（Mac） | |

## 6. 文档索引
| 文件 | 内容 |
|---|---|
| 01-public-api.md | Rust/Kotlin/Swift 公开 API、错误码、线程保证、与 ExoPlayer/AVPlayer 映射 |
| 02-architecture.md | crate 布局（`ferroplayer` 公开 API + Ferro Engine `ferro-engine-*`）、依赖图、线程模型、数据流 |
| 03-media-model.md | 时间类型、Packet/Frame/Track/Format、缓冲所有权 |
| 04-demux-mp4.md | MP4/fMP4 解复用 |
| 05-hls.md | HLS：VOD/Live、TS/fMP4、AES-128、ABR、带宽估计、缓冲策略 |
| 06-decode.md | Decoder trait、MediaCodec、VideoToolbox、能力探测、软解策略 |
| 07-render-audio.md | Surface/AAudio、AVSampleBufferDisplayLayer/AudioUnit、重采样 |
| 08-sync-clock.md | 主时钟、漂移校正、丢帧/重复阈值、变速 |
| 09-seek-step.md | 精确 seek、GOP 缓存逐帧、统计 |
| 10-bindings-build.md | UniFFI、AAR/XCFramework/SwiftPM、本地闸门 `tools/check.sh`（不用 CI）、Linux 构建机内存限制 |
| 11-testing.md | 测试金字塔、测试素材与许可、fuzz、A/V 测量、性能基准、设备矩阵 |
| 12-licensing-compliance.md | 许可证、cargo-deny、NOTICE、专利、商店规则 |
| 13-roadmap-tickets.md | Ferro Engine 任务卡：M0–M8 + 音乐里程碑 MA，共 133 张（每张 ≤ 3 文件、≤ 300 行，可交给本地 LLM 逐张实现；每张本地通过 `tools/check.sh`） |
| 14-open-questions.md | 需 维护者拍板的事项 |
| 17-rust-style-guide.md | 朴素 Rust 风格指南：rustfmt/clippy 配置、语言子集（无 async/自定义宏/公开生命周期）、线程、解析安全、unsafe 规则、本地闸门 |
| 16-audio-player.md | 音乐播放：格式、gapless、crossfade、ReplayGain、队列、元数据、后台/会话、焦点与路由、低功耗 |

## 7. 规范用语
- **必须 / MUST**、**应当 / SHOULD**、**可以 / MAY** 按 RFC 2119 理解。
- 代码标识符一律英文；时间单位在名字里写明（`_us`、`_ns`、`_ms`）。

## 8. 术语表（Glossary）
| 术语 | 含义 |
|---|---|
| PTS / DTS | Presentation / Decode Time Stamp，显示时间 / 解码时间 |
| CTS offset | MP4 `ctts` 给出的 PTS−DTS 偏移，可为负（version 1） |
| Timebase / timescale | 有理数时间单位 `num/den` 秒；MP4 `mdhd.timescale` 即 `1/timescale` |
| Sync sample / keyframe | 可独立解码的帧（H.264 IDR、HEVC IRAP）；MP4 `stss`，fMP4 `sample_depends_on==2` 或 `sample_is_non_sync_sample==0` |
| GOP | Group of Pictures，两个 sync sample 之间的一组帧 |
| Open GOP | GOP 内的帧引用前一个 GOP（HEVC CRA + RASL），从此处随机访问需丢弃 RASL |
| Edit list | MP4 `elst`，媒体时间到呈现时间的映射（常用于跳过 B 帧引入的 priming） |
| Access Unit (AU) | 一帧的完整压缩数据（可含多个 NAL） |
| Annex-B / AVCC | H.264/HEVC 的两种 NAL 封装：起始码 `00 00 01` / 长度前缀 |
| Master clock | 主时钟；FerroPlayer 中默认是音频硬件呈现时钟 |
| Early / late | 视频帧相对主时钟的提前量 / 迟到量 |
| Decode-only frame | 解码但不显示的帧（exact seek 时目标之前的帧） |
| Exact seek | 精确到目标 PTS 的 seek（从前一个 sync sample 解码到目标） |
| Frame step | 暂停态下前进/后退一帧 |
| ABR | Adaptive Bitrate，自适应码率 |
| Variant / Rendition | HLS 中的不同码率流 / 备选媒体（音轨、字幕） |
| Target duration | HLS `#EXT-X-TARGETDURATION`，分片最大时长（秒） |
| Discontinuity | HLS `#EXT-X-DISCONTINUITY`，时间戳/编码参数不连续处 |
| Underrun / rebuffer | 缓冲耗尽导致卡顿 |
| Gapless | 曲目之间无多余/缺失样本的无缝衔接（需裁掉编码器延迟与填充） |
| Crossfade | 前一曲淡出与后一曲淡入重叠混合 |
| ReplayGain / R128 | 基于标签的响度归一化（ReplayGain 2.0 参考 −18 LUFS；EBU R128 参考 −23 LUFS） |
| Media session | 系统级媒体会话：Android Media3 `MediaSession`，iOS Now Playing + Remote Command |
| Audio focus | Android 的音频焦点机制；iOS 对应为 AVAudioSession 打断 |
| Card / ticket | 13 号文档中的实现单元，一次交给本地模型完成一张 |

## 参考
1. Oboe 文档关于 AAudio 版本问题（Oboe 对 8.0/8.1 的规避）：https://github.com/google/oboe/blob/main/docs/AndroidAudioHistory.md
