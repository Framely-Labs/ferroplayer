# 12 · 许可与合规

> 非法律意见。正式发布（0.1 tag、Maven/SwiftPM/crates.io）前建议律师复核。

## 1. 项目许可证（**待 维护者批准**）
| | Apache-2.0（推荐） | MIT |
|---|---|---|
| 专利 | 第 3 条明确授予贡献者专利许可；对使用者发起专利诉讼者授权自动终止 [1] | 无明示专利条款 |
| 义务 | 分发时附 LICENSE + NOTICE；修改的文件需注明 | 保留版权声明 |
| 同类项目 | ExoPlayer/Media3、alhazen-core | 大量小库 |
| 备注 | 与 GPLv2-only 不兼容（我们不使用 GPL） | — |
推荐 **Apache-2.0 单许可**。贡献方式：DCO（`Signed-off-by`）而非 CLA，降低门槛；若将来需要商业双许可再议。

## 2. 依赖许可策略（`deny.toml`）
```toml
[licenses]
allow = ["Apache-2.0", "MIT", "BSD-2-Clause", "BSD-3-Clause", "ISC", "Zlib", "Unicode-3.0", "Unicode-DFS-2016", "CC0-1.0"]
confidence-threshold = 0.93
exceptions = [
  { name = "uniffi", allow = ["MPL-2.0"] },             # 以及 uniffi_* 系列
  { name = "symphonia-codec-aac", allow = ["MPL-2.0"] },# 仅 feature "sw-aac"
  { name = "symphonia-core", allow = ["MPL-2.0"] },
  # 音乐播放（15）：symphonia-bundle-mp3、-bundle-flac、-codec-vorbis、-codec-alac、-format-ogg、-format-riff、-metadata 同为 MPL-2.0
  { name = "symphonia-bundle-mp3", allow = ["MPL-2.0"] }, { name = "symphonia-bundle-flac", allow = ["MPL-2.0"] },
  { name = "symphonia-codec-vorbis", allow = ["MPL-2.0"] }, { name = "symphonia-codec-alac", allow = ["MPL-2.0"] },
  { name = "symphonia-format-ogg", allow = ["MPL-2.0"] }, { name = "symphonia-format-riff", allow = ["MPL-2.0"] },
  { name = "symphonia-metadata", allow = ["MPL-2.0"] }, { name = "symphonia-utils-xiph", allow = ["MPL-2.0"] },
  { name = "webpki-roots", allow = ["CDLA-Permissive-2.0"] },
]
[bans]
multiple-versions = "warn"
deny = [ { name = "ffmpeg-sys-next" }, { name = "ffmpeg-next" }, { name = "rsmpeg" }, { name = "gstreamer" } ]  # 默认构建禁止
[sources]
unknown-registry = "deny"
unknown-git = "deny"
[advisories]
yanked = "deny"
```
- GPL / LGPL / AGPL / SSPL 任何形式都不在 allow 列表。
- MPL-2.0：文件级 copyleft——**不得修改**这些 crate 的源文件后私有分发；我们只依赖、不 vendor 修改。
- 本地闸门 `tools/check.sh` 每张卡都跑 `cargo deny check licenses bans advisories sources`（不用 CI，10 §6）；`bans` 另禁 tokio/async-std/smol（17 §5）。
- Kotlin/Gradle 依赖：仅 AndroidX（Apache-2.0）、JNA（Apache-2.0 / LGPL-2.1 双许可——**按 Apache-2.0 使用**，在 NOTICE 中说明）[2]。M7 若切 JNI 版 UniFFI 可去掉 JNA。
- Swift：无第三方依赖（MediaPlayer/AVFAudio 为系统框架）。
- `ferroplayer-media3`（可选 artifact）依赖 AndroidX Media3 `media3-common`、`media3-session`（Apache-2.0）；核心 AAR 不依赖。
- 元数据：`lofty`（MIT OR Apache-2.0）；响度扫描：`ebur128`（MIT）；均在 allow 列表内。

## 3. NOTICE 与署名
- 仓库根 `NOTICE`：FerroPlayer 版权行 + 第三方组件清单（名称、许可、URL），由 `cargo about generate` 生成 `THIRD_PARTY_LICENSES.html` 并随 AAR/XCFramework 打包。
- 测试语料中的 CC BY 素材（BBB/Sintel/ToS）在 `testdata/ATTRIBUTION.md` 署名；不随 SDK 分发。
- 借鉴 ExoPlayer（Apache-2.0）的算法时：只借鉴思路与公开常量；若移植具体代码（如 Sonic Java 实现），保留原版权头并在 NOTICE 列出。

## 4. FFmpeg 与其他 copyleft 组件
| 风险 | 规则 |
|---|---|
| `--enable-gpl`（libx264、libx265、libxvid、vidstab 等）或 `--enable-nonfree`（fdk-aac 等） | 会使整体成为 GPL 或不可分发 [3]。**永不**出现在任何 FerroPlayer 产物中 |
| LGPL FFmpeg | 默认不使用。若 维护者批准**可选插件** `ferro-engine-ffmpeg`：独立仓库/独立产物；Android 以独立 `.so` 动态加载；iOS 以 **dynamic framework** 放入 app bundle（不静态链接）；configure 必须 `--disable-gpl --disable-nonfree`，插件构建脚本读取 `avcodec_configuration()` / `avcodec_license()` 校验为 LGPL；附源码获取方式 [4] |
| iOS 上静态链接 LGPL | LGPL-2.1 §6 要求用户可重新链接，iOS/App Store 场景下存在争议，VLC 曾因此被下架 [4][5]。**不做** |
| libVLC / VLCKit（LGPL-2.1） | 不依赖 |
| GStreamer（LGPL） | 不依赖 |
| 测试工具 | Linux 构建机上用于生成语料的 ffmpeg 可以是 GPL 构建；它只在本地运行、不分发，不影响我们的许可 |

## 5. 编解码专利
| 编解码 | 专利池 / 情况 | FerroPlayer 策略 |
|---|---|---|
| H.264/AVC | Via LA AVC/H.264 池；对解码器（含软件）按单位收费，有年度免费额度 [6] | 只调用平台解码器（MediaCodec/VT）；**不分发** H.264 解码实现 |
| HEVC/H.265 | Access Advance（HEVC Advance）与 Via LA（VCL Advance）等多池；软件解码器同样收费（如 HEVC Advance Region 1 约 $1.00/份，含折扣）[7] | 同上，仅平台解码 |
| AAC | Via LA AAC 池；AAC-LC 基础专利多数已过期，HE-AAC/PS 部分仍可能有效 | 平台解码为主；`symphonia` AAC-LC 仅可选 feature，README 标注「不授予专利权」 |
| AV1 | AOMedia 免版税专利许可；第三方（Sisvel）主张存在 | 平台解码优先；`rav1d` 可选 |
| MP3 | Fraunhofer/Technicolor 许可计划已于 2017 年终止，主要专利已到期 [11] | symphonia 软件解码（默认） |
| FLAC / Vorbis / Opus / ALAC | 免版税（Xiph；Opus 为 IETF RFC 6716，相关专利以免版税条款授权；ALAC 由 Apple 以 Apache-2.0 开源） | symphonia（FLAC/Vorbis/ALAC）；Opus 用平台解码，`opus-pure`（BSD-3-Clause）可选 |
| VP9 | Google 免版税 | 仅平台解码（1.0 视需求） |
| AC-3 / E-AC-3 | AC-3 专利已过期；E-AC-3 仍可能有效 | 仅平台解码透传 |
- README 与 NOTICE 明确：**本项目不授予任何第三方编解码专利许可；使用者对其分发负责**。平台解码器的专利许可由设备厂商/Apple 负责（这是我们默认不内置软件 H.264/HEVC 的核心原因）。

## 6. 应用商店规则
| 商店 | 规则 | 影响 |
|---|---|---|
| App Store | Guideline 2.5.2：app 不得下载、安装或执行改变功能的代码 [8] | 插件必须随 app 打包，不能运行时下载 |
| App Store | 第三方 SDK 隐私清单与签名要求（`PrivacyInfo.xcprivacy`）[9] | XCFramework 附隐私清单；发布时签名 |
| App Store | GPL 与 App Store 使用条款冲突（历史争议） | 我们不含 GPL |
| Google Play | 目标 Android 15+ 的 app 需支持 16KB 页大小 [10] | 链接参数 + `tools/check.sh --android` 对齐检查 |
| Google Play | 前台服务须声明 `foregroundServiceType="mediaPlayback"` 与 `FOREGROUND_SERVICE_MEDIA_PLAYBACK` 权限（目标 API 34+）；Play Console 需申报前台服务用途 | 在 `ferroplayer-media3` 文档与 demo 中示范 |
| App Store | 后台音频需 `UIBackgroundModes: audio`，且 app 必须真的在播放音频（审核会检查） | demo 与文档示范 |
| Google Play | 目标 API 级别年度要求 | SDK 以 `compileSdk` 最新、`minSdk 28` 发布 |

## 7. 商标
- 名称 **FerroPlayer**：2026-12-06 粗查未见商标注册（详见 14）；正式发布前建议 USPTO / EUIPO / CNIPA 检索，必要时注册。
- 不使用 "ExoPlayer"、"AVPlayer"、"Android"、"iOS" 等字样作为产品名的一部分；描述性提及可以。

## 参考
1. Apache License 2.0：https://www.apache.org/licenses/LICENSE-2.0
2. JNA 许可：https://github.com/java-native-access/jna/blob/master/LICENSE
3. FFmpeg License and Legal：https://ffmpeg.org/legal.html
4. KiteFFmpeg 许可指南（LGPL §6、App Store 静态链接争议）：https://yuroyami.github.io/KiteFFmpeg/licensing/
5. vlc-devel（VLCKit 动态链接与 App Store）：https://mailman.videolan.org/pipermail/vlc-devel/2020-May/134099.html
6. Via LA AVC/H.264：https://www.via-la.com/licensing-programs/avc-h-264/
7. Access Advance HEVC 费率：https://accessadvance.com/hevc-advance-patent-pool-detailed-royalty-rates/
8. App Review Guidelines：https://developer.apple.com/app-store/review/guidelines/
9. Third-party SDK requirements：https://developer.apple.com/support/third-party-SDK-requirements/
10. Android 16 KB page sizes：https://developer.android.com/guide/practices/page-sizes
11. Fraunhofer IIS MP3：https://www.iis.fraunhofer.de/en/ff/amm/consumer-electronics/mp3.html
