# 14 · 待 维护者拍板的问题

> 在得到明确答复前：不建仓库、不注册任何名字/包名/域名、不发布、不花付费额度。所有代码工作只在批准后以分支 + draft PR 进行。

## 1. 名称可用性复查（FerroPlayer，2026-12-06 上午 PST，未占用任何东西）
| 渠道 | 查询 | 结果 |
|---|---|---|
| crates.io | `ferroplayer`、`ferro-player`、`ferro_player`；内核 `ferro-engine`、`ferro_engine`、`ferroengine`；子 crate `ferro-engine-{types,io,demux,meta,queue,hls,codec,codec-android,codec-apple,codec-sw,audio,render,clock,testkit}`；工具 `ferro-probe`、`ferro-headless` | 全部 **未被占用**（API 404；2026-12-06 复查，`serde` 对照返回 200 证明查询有效） |
| GitHub 用户/组织名 | `ferroplayer`、`ferro-player` | **未被占用**（API 404） |
| GitHub 仓库搜索 | `ferroplayer` | 1 个：`Kapzmc/FerroPlayer`（"An open sourced music player"，0 星，**空仓库**，size 0，创建于 2026-06-19 PST）；另有 `FerronicPlayer`、`ferrofluid_player` 等不相关 |
| npm | `ferroplayer`、`ferro-player`、`ferro_player` | 全部未被占用（404） |
| Maven Central | 搜索 `ferroplayer`；group `io.ferroplayer`、`com.ferroplayer`、`org.ferroplayer`、`dev.ferroplayer`、`io.github.framely-labs` | 0 结果 / 均不存在 |
| CocoaPods / Swift Package Index / PyPI | `FerroPlayer` | 未见同名包 |
| 域名（RDAP） | `ferroplayer.com / .net / .org / .dev / .app` | RDAP 均返回 404（**很可能未注册**，未做最终确认） |
| 商标（网页粗查） | "FerroPlayer" | 未发现 FerroPlayer 商标记录；发现 ① 佛罗里达州已失效的公司 "FLORIDA FERROPLAYER LLC"（INACT）② 匈牙利公司 "FerroPlay Kft."（ferroplay.com，磁性墙面材料，非软件，名称为 FerroPlay）③ "FERRO" 相关商标多在乐器/服装/化妆品等类别。**未做 USPTO/EUIPO/CNIPA 正式检索** |
结论：FerroPlayer 在开发者渠道基本干净；唯一同名 GitHub 仓库是空仓库。建议在建仓前做一次 USPTO（第 9 类软件、第 42 类）正式检索。

## 2. 决策清单
| # | 问题 | 选项 | 维护者建议 | 影响 |
|---|---|---|---|---|
| Q1 | **许可证** | Apache-2.0 / MIT / MIT OR Apache-2.0 | **Apache-2.0**（明确专利授权，见 12 §1） | M0-02 的 LICENSE 文本 |
| Q2 | 公开 GitHub 仓库 | — | **已决定**：`Framely-Labs/ferroplayer`（公开，Apache-2.0） | — |
| Q3 | 是否预先占名（crates.io、npm、Maven group、域名） | 现在占 / 发布时再占 / 不占 | 建仓同时占 crates.io `ferroplayer` 与 `ferro-engine`（需发布一个占位 0.0.0 版本——属于发布动作）与 GitHub 组织；域名视预算 | 都需你明确同意 |
| Q4 | **最低系统版本** | Android minSdk 26/28/30；iOS 15/16/17 | **minSdk 28、iOS 15** | 06/07 的 API 选择（异步 MediaCodec 需 28） |
| Q5 | **测试设备** | — | 请告知可用的 Android 真机（型号/Android 版本）与 iPhone 型号；建议至少 1 台高通旗舰 + 1 台中端 Android + 1 台 A15+ iPhone | M3/M4/MA/M5 的退出标准需要真机 |
| Q6 | **可选 LGPL FFmpeg 插件** | 允许（独立产物、动态库、默认关闭）/ 不允许 | 1.0 前不做；M8-08 只写设计文档，是否继续再定 | 12 §4 |
| Q7 | **发布渠道**（M7 时） | crates.io、Maven Central（需 Sonatype 账号与 GPG 签名）、SwiftPM（GitHub release + checksum）、CocoaPods | crates.io + Maven Central + SwiftPM；不做 CocoaPods | M7-08；均需你同意 |
| Q8 | Maven group / Kotlin 包名 | `io.github.framely-labs`（无需域名验证）/ `io.ferroplayer`（需拥有 ferroplayer.io 并做 DNS 验证）/ `dev.ferroplayer` | 若买域名用 `io.ferroplayer`，否则 `io.github.framely-labs` 过渡 | 01 §3 包名 |
| Q9 | 测试内容许可 | 我们自己生成的合成语料用 CC0 还是 Apache-2.0 | **CC0**（任何人可用作测试） | 11 §3 |
| Q10 | 贡献方式 | DCO / CLA | **DCO** | CONTRIBUTING |
| Q11 | 音乐场景：Media3 适配是否作为官方 artifact | 官方 `ferroplayer-media3` / 只给示例代码 | 官方 artifact（多数 Android 音乐 app 需要 MediaSession） | MA-16/17 |
| Q12 | 音乐场景：默认 crossfade/ReplayGain | crossfade 默认关；ReplayGain 默认 Auto | 如左 | 16 §4/§5 |
| Q14 | Opus 软解兜底 | 平台优先 + `opus-pure`（BSD-3，较新）/ 平台 only | 先平台 only，`opus-pure` 作为 feature 观察成熟度 | 16 §1 |

## 3. 已默认采用、如有异议请指出
- Rust 核心 + UniFFI；默认不带 FFmpeg；H.264/HEVC/AAC 只用平台解码。
- **不用 CI**（维护者2026-12-06 决定）：仓库没有 `.github/workflows/`；每张卡开 draft PR 前在本地通过 `tools/check.sh`（Linux 构建机）/ `tools/check-apple.sh`（Mac），PR 描述粘贴检查摘要（10 §6）。
- 代码风格：朴素 Rust（17）——无 async、无自定义宏、公开 API 无显式生命周期、函数 ≤ 60 行、unsafe 只在 FFI 模块。
- Linux 构建机上所有构建经 `scripts/capped-run.sh`（MemoryMax 40G、CARGO_BUILD_JOBS=8）。
- 音频、视频共用一个 `Player` 与队列（而非两个独立播放器类）。
