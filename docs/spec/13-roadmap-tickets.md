# 13 · 路线图与任务卡（Rust v0.3；引擎 M0 → M8 + 音乐 MA）

> v0.3：内核回到 Rust（决策见 00 §1.1），按 17 的朴素 Rust 风格写；不用 CI，所有卡在本地通过 `tools/check.sh` 后开 draft PR（10 §6）。

## 0. 如何使用任务卡（给本地 Qwen4-35B）
**一次只做一张卡。** 每张卡改动 ≤ 3 个文件（脚手架/测试夹具除外）、预计 ≤ 300 行（S ≤ 120、M ≤ 300）。

流程：
1. 维护者从本文件取卡，补全「上下文包」：相关 trait/类型定义（从 spec 与已有代码摘录，≤ 24k tokens）+ 卡中列出的测试（**测试先写好并提交到分支**）。
2. 调用本地模型（二选一，不用付费模型）：
   - Linux 构建机：本地 LLM CLI（GPU 时段与该机器上的其他 GPU 任务协调）；
   - Mac：本机 OpenAI 兼容的 llama-server 端点（本地开源 Qwen 模型）。
3. 闸门（**不用 CI**，全部本地）：`scripts/capped-run.sh tools/check.sh --card <id> -p <crate> [--fuzz <目标>] [--android]`（Linux 构建机）；Apple 相关卡在 Mac 上再跑 `tools/check-apple.sh --card <id>`。脚本依次执行 `cargo fmt --check` → `cargo clippy -p <crate> --all-targets -- -D warnings`（17 的 lint 集）→ `cargo deny check` → `cargo build` → `cargo test -p <crate>` → 卡片标注时的 `cargo +nightly miri test` / ASan → 解析器卡的 `cargo fuzz run <目标> -- -max_total_time=60`。失败则把输出（截断到 4k tokens）回喂，**最多 3 轮**；仍失败 → 维护者拆卡或手动修。
4. 维护者审 diff（对照验收标准、17 风格、unsafe 与 SAFETY 注释、许可）→ 分支 `card/<id>` → **draft PR**，PR 描述**必须粘贴 `out/check-summary.md`**（检查摘要，只写机器类型，不写主机名/IP）；只有 维护者同意才合并。
5. 平台卡（instrumented/XCTest）在 Linux 构建机的模拟器或 Mac 上运行，结果贴进 PR 描述。

提示词模板（存于 `docs/agents/prompt-template.md`）：
```
你是 FerroPlayer 项目中 Ferro Engine 内核（crate `ferro-engine*`）的 Rust 工程师，写「朴素、好读」的 Rust。严格遵守下面附的《FerroPlayer Rust 风格指南》（17-rust-style-guide.md 摘要 + 与本卡相关章节全文）。
只修改下列文件：{files}。
实现接口：{interface}
必须让这些测试通过（测试已写好，不要修改测试）：{tests}
硬性规则：
- 不用 async/await；不写 macro_rules! 或过程宏（只用 std 的 derive、format!/println! 一类宏，以及卡片列出的库自带 derive，如 uniffi、thiserror）。
- 公开 API 不写显式生命周期参数：返回拥有所有权的类型（String、Vec、Bytes），共享用 Arc。
- 泛型只用于 17 §5 列出的命名 trait 边界（Decoder、AudioSink、VideoSink、ByteSource、Clock 等）；不写 trait 对象体操、不写 GAT/HRTB。
- 并发只用 std::thread + crossbeam-channel/std::sync::mpsc + Mutex/Atomic；一次只持一把锁。
- 函数 ≤ 60 行、参数 ≤ 5、嵌套 ≤ 4；不用 unwrap()/expect()（测试除外），错误用 FerroError/DecodeError + `?`。
- unsafe 只允许在卡片注明的 FFI 模块里，每个 unsafe 块上方写 `// SAFETY:` 说明。
- 不新增依赖（除非卡片列出）；不向 stdout 打印。
风格指南：{style_guide}
上下文：{context}
只输出完整文件内容，每个文件以 ```rust path=<file> 开头（Kotlin 用 ```kotlin，Swift 用 ```swift）。
```

## 1. 依赖顺序（简图）
```mermaid
graph LR
  M0 --> M1 --> M2 --> M3
  M2 --> M4
  M3 --> MA
  M4 --> MA
  M3 --> M5
  M4 --> M5
  M5 --> M7
  MA --> M7
  M7 --> M6
  M6 --> M8
  M7 --> M8
```
MA 与 M5 可并行（音频与视频帧精确互不依赖）。0.1 = M0–M5 + MA + M7（M7-06 变速除外）；0.2 = M6（HLS）+ M7-06 + MA-11 crossfade 默认开放。

## 2. 卡片字段
每张卡 ≤ 3 个文件、≤ 300 行；解析器卡另交付一个 `fuzz/fuzz_targets/<名字>.rs`（约 20 行，不计入 3 个文件）。
`ID · 标题` / **目标** / **文件**（≤3）/ **接口** / **必须通过的测试** / **验收** / **规模** / **依赖**


## 2.5 统计
| 里程碑 | 名称 | 卡数 | 退出标准 | 运行环境 |
|---|---|---|---|---|
| M0 | 立项与工具链（需 维护者批准名字、许可证、建仓后才执行） | 9 | `tools/check.sh`（Linux 构建机）与 `tools/check-apple.sh`（Mac）全绿；`cargo deny` 生效；风格配置（rustfmt/clippy）生效；空 `ferroplayer` crate 可交叉编译到 Android 三 ABI 与 iOS/sim；语料生成脚本能在 Linux 构建机产出 SYN-01 | Linux 构建机+ Mac |
| M1 | 时间类型与 MP4 解复用 | 13 | 20+ 语料文件样本表与 ffprobe 逐包一致；fuzz 1 小时无崩溃；`ferro-probe` 可用 | Linux 构建机|
| M2 | 无头引擎（时钟、同步、状态机、队列骨架） | 16 | 仿真中稳态 A/V 偏差 p95 ≤ 5ms；状态机转换 100% 覆盖；`ferro-headless` 输出 JSON 时间线 | Linux 构建机|
| M3 | Android 播放 MP4（MediaCodec + Surface + AAudio + Kotlin） | 14 | 模拟器 + ≥1 台真机：1080p H.264/HEVC 10 分钟 A/V 偏差 p95 ≤ 20ms、丢帧 < 0.5%；创建/释放 100 次无泄漏 | Linux 构建机（编译、模拟器）+ 真机 |
| M4 | iOS 播放 MP4（VideoToolbox + AVSampleBufferDisplayLayer + AudioUnit + Swift） | 10 | 模拟器 + iPhone 真机达到 M3 同等指标；来电/路由切换可恢复 | Mac |
| MA | 音乐播放（纯音频、gapless、队列、响度、后台会话） | 27 | 15 全部 0.1 范围：8 种格式播放；gapless 逐样本（无损）/无点击（有损）；队列语义表全绿；Android MediaSession + 前台通知、iOS Now Playing + 远程命令真机通过；纯音频锁屏 30 分钟功耗达标 | Linux 构建机+ Mac + 真机（可与 M5 并行） |
| M5 | 精确 seek 与逐帧步进 | 11 | 帧号测试片 1000 次随机 Exact seek + 步进 100% 正确（两平台）；Exact seek 1080p p50 ≤ 300ms（真机） | Linux 构建机+ Mac + 真机 |
| M6 | HLS（VOD → Live、TS + fMP4、AES-128、ABR、纯音频 HLS） | 14 | Apple 示例流与自建流播放/seek 通过；限速下 ABR 无卡死；Live 30 分钟不漂移；纯音频 HLS（AAC/fMP4）+ ID3 timed metadata | Linux 构建机（测试服务器）+ 真机 |
| M7 | API 定型、文档、性能对比、0.1 发布准备 | 8 | API 冻结 0.1；性能对比报告；NOTICE/第三方许可打包；**发布动作需 维护者同意** | 全部 |
| M8 | 1.0 扩展 | 11 | 按需求逐项立卡；以下为初始清单 | 全部 |
| **合计** | | **133** | | |


## M0 · 立项与工具链（需 维护者批准名字、许可证、建仓后才执行）
**退出标准**：`tools/check.sh`（Linux 构建机）与 `tools/check-apple.sh`（Mac）全绿；`cargo deny` 生效；风格配置（rustfmt/clippy）生效；空 `ferroplayer` crate 可交叉编译到 Android 三 ABI 与 iOS/sim；语料生成脚本能在 Linux 构建机产出 SYN-01　**环境**：Linux 构建机+ Mac

### M0-01 · Workspace 骨架脚本
- **目标**：用一个脚本生成全部 crate 骨架，避免手工建几十个文件
- **文件**：`scripts/new-crate.sh`、`Cargo.toml`（workspace）、`rust-toolchain.toml`
- **接口**：`new-crate.sh <name> [--forbid-unsafe]` 生成 `crates/<name>/{Cargo.toml,src/lib.rs}`，lib.rs 含 `#![forbid(unsafe_code)]`（可选）
- **必须通过的测试**：`cargo metadata` 列出 02 §1 的全部 crate；`cargo build --workspace` 通过
- **验收**：脚本幂等（重复运行不改动已有文件）
- **规模**：S　**依赖**：—

### M0-02 · 许可与依赖策略
- **目标**：落地 12 §2 的 cargo-deny 策略
- **文件**：`deny.toml`、`LICENSE`（待批准文本，人工放置）、`NOTICE`
- **接口**：—
- **必须通过的测试**：`cargo deny check` 通过；人为加入一个 GPL 依赖时失败（在 PR 描述中贴截图/日志）
- **验收**：allow/exception 与 12 §2 完全一致
- **规模**：S　**依赖**：M0-01

### M0-03 · Linux 构建机资源护栏脚本
- **目标**：实现 10 §5 的 `capped-run.sh`（systemd-run MemoryMax + flock）
- **文件**：`scripts/capped-run.sh`
- **接口**：见 10 §5
- **必须通过的测试**：`FP_MEM_MAX=1G scripts/capped-run.sh python3 -c 'b=bytearray(2<<30)'` 被杀且宿主无影响；同时启动两个构建，第二个等待锁
- **验收**：默认 40G/1600% CPU/8 jobs
- **规模**：S　**依赖**：—

### M0-04 · 本地闸门脚本 tools/check.sh
- **目标**：实现 10 §6 的本地闸门（不用任何 CI）：fmt、clippy、deny、build、test、miri（可选）、fuzz 60s、Android/Apple 构建检查，并生成 `out/check-summary.md`
- **文件**：`tools/check.sh`、`tools/check-apple.sh`、`docs/pull_request_template.md`
- **接口**：`tools/check.sh [--card <id>] [-p <crate>...] [--fuzz <target>...] [--miri] [--android] [--full]`；Linux 上自动经 `scripts/capped-run.sh` 运行；`tools/check-apple.sh [--card <id>] [--full]`（Mac）
- **必须通过的测试**：`tools/check.sh --self-test`：在 `tests/gate_samples/` 中逐个制造 fmt 差异、clippy 警告、GPL 依赖、失败测试，每步都能报红并在摘要中标出；正常仓库全绿；摘要只写机器类型（Linux build box / Mac），不含主机名、IP、用户名
- **验收**：仓库内没有 `.github/workflows/`；PR 模板要求粘贴摘要
- **规模**：M　**依赖**：M0-01,M0-02,M0-03,M0-09

### M0-05 · 合成视频语料生成器
- **目标**：生成带帧号色块条 + 白闪/嘀声的测试片（11 §3 SYN-01..20）
- **文件**：`testdata/scripts/gen_syn.py`、`testdata/scripts/syn_matrix.toml`
- **接口**：`gen_syn.py --matrix syn_matrix.toml --out <dir>`：Python(numpy+Pillow) 生成 rawvideo 管道给 ffmpeg；每帧编码 24-bit 帧号
- **必须通过的测试**：生成 SYN-01（H.264 1080p30 GOP2s 10s）；用 `ffprobe` 校验帧数=300；解码第 N 帧读色块 == N（脚本自检）
- **验收**：产物 SHA-256 写入 `corpus.lock`
- **规模**：M　**依赖**：—

### M0-06 · 语料清单与获取
- **目标**：`corpus.toml`（来源/许可/哈希）+ 下载校验脚本
- **文件**：`testdata/corpus.toml`、`testdata/scripts/fetch.py`
- **接口**：`fetch.py --only <id>`：下载或生成、校验 SHA-256、写缓存目录 `$FP_CORPUS`
- **必须通过的测试**：缺失哈希/不匹配时失败；CC BY 条目必须有 attribution 字段
- **验收**：许可字段覆盖 11 §3 所有行
- **规模**：S　**依赖**：M0-05

### M0-07 · 交叉编译冒烟
- **目标**：Android（cargo-ndk 三 ABI）与 Apple（ios/sim/darwin）构建脚本
- **文件**：`scripts/build-android.sh`、`scripts/build-apple.sh`
- **接口**：见 10 §3/§4
- **必须通过的测试**：空 crate 产出 3 个 `.so`（`llvm-readelf -l` LOAD 对齐 = 0x4000）与 XCFramework
- **验收**：Linux 构建机上经 `capped-run.sh` 执行
- **规模**：S　**依赖**：M0-01,M0-03

### M0-08 · 本地模型协作说明
- **目标**：给 Qwen 的 `AGENTS.md`：17 的硬性规则摘要（≤ 2k tokens）、禁止项、如何跑 `tools/check.sh`、任务卡格式
- **文件**：`AGENTS.md`、`docs/agents/rust-style-short.md`、`docs/agents/prompt-template.md`
- **接口**：—
- **必须通过的测试**：人工审阅：摘要覆盖 17 §1–§8 全部硬性规则
- **验收**：包含 §0 的提示词模板
- **规模**：S　**依赖**：M0-09

### M0-09 · 风格配置：rustfmt、clippy、workspace lints
- **目标**：落地 17 §2–§4 的 `rustfmt.toml`、`clippy.toml` 与 `[workspace.lints]`
- **文件**：`rustfmt.toml`、`clippy.toml`、`Cargo.toml`（`[workspace.lints]` 段）
- **接口**：—
- **必须通过的测试**：`cargo fmt --check`、`cargo clippy --workspace --all-targets -- -D warnings` 在空 workspace 通过；`tests/gate_samples/` 中故意违规的样例（自定义 `macro_rules!`、`async fn`、80 行函数、公开 API 显式生命周期、无 SAFETY 注释的 unsafe）各报至少 1 个错误
- **验收**：配置内容与 17 完全一致
- **规模**：S　**依赖**：M0-01


## M1 · 时间类型与 MP4 解复用
**退出标准**：20+ 语料文件样本表与 ffprobe 逐包一致；fuzz 1 小时无崩溃；`ferro-probe` 可用　**环境**：Linux 构建机

### M1-01 · Timebase / MediaTime
- **目标**：实现 03 §1 时间类型与 i128 rescale
- **文件**：`crates/ferro-engine-types/src/time.rs`、`lib.rs`
- **接口**：`Timebase`、`MediaTime{rescale,to_micros,to_nanos,checked_add,cmp_exact}`、`Rounding`、`TimeRange`、`Rational`
- **必须通过的测试**：≥ 25 个单测：往返、四种舍入、i64 边界不溢出、`cmp_exact(1/3 s, 333333µs)` = Greater
- **验收**：`#![forbid(unsafe_code)]`；`proptest`：rescale(a→b→a) 误差 ≤ 1 tick
- **规模**：S　**依赖**：M0-01

### M1-02 · 格式与 Packet 类型
- **目标**：03 §2–§4 的纯数据结构
- **文件**：`crates/ferro-engine-types/src/format.rs`、`packet.rs`
- **接口**：`CodecId`、`VideoFormat`、`AudioFormat`、`CodecConfig`、`TrackInfo`、`Packet`、`PacketFlags`（bitflags）
- **必须通过的测试**：构造/克隆/Debug 单测；`Packet` 是 `Send`（静态断言）
- **验收**：字段与 03 完全一致
- **规模**：S　**依赖**：M1-01

### M1-03 · ByteSource 与本地源
- **目标**：IO 抽象：随机读 + 大小
- **文件**：`crates/ferro-engine-io/src/lib.rs`、`file.rs`、`memory.rs`
- **接口**：`trait ByteSource: Send { fn read_at(&mut self, off: u64, buf: &mut [u8]) -> io::Result<usize>; fn len(&self) -> Option<u64>; fn supports_random_access(&self) -> bool; }`
- **必须通过的测试**：读越界返回 0；并发读（两个句柄）一致
- **验收**：无 unsafe
- **规模**：S　**依赖**：M1-01

### M1-04 · 顶层 box 遍历与 moov 定位
- **目标**：04 §2：largesize、size=0、moov 在尾部
- **文件**：`crates/ferro-engine-demux/src/mp4/walk.rs`
- **接口**：`fn find_top_level(src, &[FourCC]) -> Result<Vec<BoxLoc>>`；`BoxLoc{fourcc, offset, header_len, size}`
- **必须通过的测试**：faststart 与非 faststart 两种语料；截断文件返回 `ContainerMalformed` 含 box 路径
- **验收**：只读 box 头，不读 mdat 内容
- **规模**：S　**依赖**：M1-03

### M1-05 · stsd 与编解码配置
- **目标**：解析 avcC/hvcC/av1C/esds/dOps/pasp/colr/mdcv/clli → 格式结构
- **文件**：`crates/ferro-engine-demux/src/mp4/stsd.rs`
- **接口**：`fn parse_stsd(trak: &mp4_atom::Trak) -> Result<TrackFormat>`；SPS 中读 profile/level/bit_depth
- **必须通过的测试**：H.264 High/HEVC Main10/AAC-LC/Opus 样例；未知 fourcc → `Unsupported`
- **验收**：HEVC 的 VPS/SPS/PPS 全部提取
- **规模**：M　**依赖**：M1-02,M1-04

### M1-06 · SampleIndex 构建
- **目标**：stts/ctts(v0/v1)/stss/stsc/stco/co64/stsz/stz2 → `SampleIndex`
- **文件**：`crates/ferro-engine-demux/src/mp4/sample_index.rs`
- **接口**：04 §3 `SampleIndex`、`SampleEntry`；`fn build(stbl) -> Result<SampleIndex>`
- **必须通过的测试**：手写最小 stbl 单测 10 个（含 ctts v0 溢出重解释、缺 stss）；语料对比由 M1-12 覆盖
- **验收**：2h@60fps 构建 < 50ms（release，Linux 构建机）
- **规模**：M　**依赖**：M1-05

### M1-07 · Edit list 映射
- **目标**：04 §4 的 elst 规则
- **文件**：`crates/ferro-engine-demux/src/mp4/edit.rs`
- **接口**：`EditMapping::from_elst(..)`；`fn presentation_pts(&self, dts, cts) -> (MediaTime, bool /*decode_only*/)`
- **必须通过的测试**：ffmpeg B 帧文件首帧 pts = 0；空编辑偏移；不支持形态 → warning 并忽略
- **验收**：与 ffprobe（默认应用 editlist）首帧 pts 一致
- **规模**：S　**依赖**：M1-06

### M1-08 · Mp4Demuxer.next_packet
- **目标**：按 dts 跨轨交错、chunk 合并读取
- **文件**：`crates/ferro-engine-demux/src/mp4/demuxer.rs`
- **接口**：`impl Demuxer for Mp4Demuxer`（open/tracks/next_packet）
- **必须通过的测试**：2 轨语料：输出 dts 单调（跨轨按 µs）；字节内容与 ffmpeg `-c copy -f data` 逐包一致
- **验收**：单次 read_at ≤ 1MB
- **规模**：M　**依赖**：M1-07

### M1-09 · Seek 与帧序号
- **目标**：四种 SeekMode 定位 + pts_order/frame_index
- **文件**：`crates/ferro-engine-demux/src/mp4/seek.rs`
- **接口**：`fn seek(&mut self, t, mode) -> Result<SeekPoint>`；`fn frame_index_at(pts)`、`fn pts_of_frame(i)`
- **必须通过的测试**：表驱动：GOP 2s 语料 50 个目标 × 4 模式；open GOP CRA 回退
- **验收**：全部与期望一致
- **规模**：S　**依赖**：M1-08

### M1-10 · fMP4 片段解析
- **目标**：trex/tfhd/tfdt/trun/sidx + `push_fragment`
- **文件**：`crates/ferro-engine-demux/src/mp4/fragment.rs`
- **接口**：`fn push_fragment(&mut self, bytes: Bytes) -> Result<()>`；`default-base-is-moof`
- **必须通过的测试**：ffmpeg `-movflags frag_keyframe+empty_moov` 语料逐包与 ffprobe 一致；sidx 定位
- **验收**：无 sidx 时渐进索引
- **规模**：M　**依赖**：M1-08

### M1-11 · ferro-probe CLI
- **目标**：`--tracks`、`--packets --json`、`--keyframes`
- **文件**：`tools/ferro-probe/src/main.rs`
- **接口**：clap 参数；JSON schema 与 ffprobe packets 字段同名（pts/dts/size/flags）
- **必须通过的测试**：snapshot 测试（insta）
- **验收**：退出码：0 成功 / 2 不支持 / 3 损坏
- **规模**：S　**依赖**：M1-09

### M1-12 · 语料一致性测试
- **目标**：ferro-probe 与 ffprobe 自动对比
- **文件**：`crates/ferro-engine-demux/tests/corpus_ffprobe.rs`
- **接口**：读取 `$FP_CORPUS`，对每个 MP4 比对
- **必须通过的测试**：全部 SYN + EXO MP4 语料通过；无语料时 skip（不 fail）
- **验收**：本地语料缓存 `$FP_CORPUS` 命中，不重复下载
- **规模**：S　**依赖**：M1-11,M0-06

### M1-13 · MP4 fuzz 目标
- **目标**：`fuzz_mp4_open`、`fuzz_mp4_fragment`
- **文件**：`fuzz/fuzz_targets/mp4_open.rs`、`mp4_fragment.rs`、`fuzz/Cargo.toml`
- **接口**：libFuzzer 入口：`MemorySource` + open + 读完全部 packet
- **必须通过的测试**：Linux 构建机上 1 小时无 crash/OOM（`-rss_limit_mb=2048`）
- **验收**：种子语料来自 SYN 前 64KB
- **规模**：S　**依赖**：M1-10


## M2 · 无头引擎（时钟、同步、状态机、队列骨架）
**退出标准**：仿真中稳态 A/V 偏差 p95 ≤ 5ms；状态机转换 100% 覆盖；`ferro-headless` 输出 JSON 时间线　**环境**：Linux 构建机

### M2-01 · MediaClock 与 System/Fake 时钟
- **目标**：08 §1
- **文件**：`crates/ferro-engine-clock/src/lib.rs`、`system.rs`、`fake.rs`
- **接口**：`trait MediaClock`；`SystemClock{start,pause,set_rate,reset}`；`FakeClock{advance_ns}`
- **必须通过的测试**：暂停冻结、速率 0.5/2.0、reset 后单调
- **验收**：无 unsafe
- **规模**：S　**依赖**：M1-01

### M2-02 · AudioClock
- **目标**：08 §3：锚点外推、平滑、跳变拒绝、欠载补偿
- **文件**：`crates/ferro-engine-clock/src/audio.rs`
- **接口**：`AudioClock::on_anchor(frame_pos, mono_ns)`、`on_underrun(frames)`、`reset(base)`、`impl MediaClock`
- **必须通过的测试**：锚点抖动 ±3ms → 输出抖动 ≤ 1ms；单次 40ms 跳变被拒绝、连续 3 次接受；输出单调
- **验收**：参数来自 `SyncConfig`
- **规模**：M　**依赖**：M2-01

### M2-03 · SyncController.decide
- **目标**：08 §4.1 判定表
- **文件**：`crates/ferro-engine-clock/src/sync.rs`
- **接口**：`fn decide(&mut self, frame_pts_us, clock_now_us, rate) -> SyncAction /* Hold | Present | Drop | SkipToKeyframe */`
- **必须通过的测试**：表驱动 ≥ 20 例（边界 −30ms/+50ms/−500ms×3）
- **验收**：纯函数 + 小状态（连续迟到计数）
- **规模**：S　**依赖**：M2-01

### M2-04 · PacketQueue 与 LoadControl
- **目标**：05 §7 双阈值缓冲
- **文件**：`crates/ferro-engine/src/queue.rs`、`load_control.rs`
- **接口**：`PacketQueue{push(blocking with timeout),pop,clear,buffered_us,buffered_bytes}`；`LoadControl::should_continue_loading / should_start_playback`
- **必须通过的测试**：阈值边界；clear 唤醒阻塞的 push
- **验收**：使用 parking_lot/crossbeam，无 unsafe
- **规模**：S　**依赖**：M1-02

### M2-05 · Decoder trait 与 FakeDecoder
- **目标**：06 §1 trait + 可配置延迟/重排/错误注入的假解码器
- **文件**：`crates/ferro-engine-codec/src/lib.rs`、`crates/ferro-engine-testkit/src/fake_decoder.rs`
- **接口**：`VideoDecoder`、`AudioDecoder`、`DecodeError`、`DecoderCounters`；`FakeVideoDecoder::new(FakeSpec{latency_frames, reorder, fail_at})`
- **必须通过的测试**：B 帧重排输出按 pts；flush 后旧 generation 不输出；错误注入
- **验收**：trait 签名与 06 一致
- **规模**：M　**依赖**：M1-02

### M2-06 · Sink trait 与 Null/Recording sinks
- **目标**：07 §1 + 测试 sink
- **文件**：`crates/ferro-engine-render/src/lib.rs`、`crates/ferro-engine-audio/src/sink.rs`、`crates/ferro-engine-testkit/src/sinks.rs`
- **接口**：`VideoSink`、`AudioSink{start,pause,flush,write(&[f32]) -> usize,latency_ns,anchor()}`；`NullVideoSink`、`RecordingAudioSink`
- **必须通过的测试**：Recording sink 按 FakeClock 消耗并给出锚点
- **验收**：—
- **规模**：S　**依赖**：M2-01

### M2-07 · PcmRing、增益斜坡、下混
- **目标**：07 §4 的 Gain/Downmix + rtrb 环
- **文件**：`crates/ferro-engine-audio/src/ring.rs`、`dsp.rs`
- **接口**：`PcmRing::new(frames, ch)`；`Gain::set(target)`（10ms 斜坡）；`downmix_5_1_to_stereo`
- **必须通过的测试**：斜坡无阶跃（相邻样本差 ≤ 阈值）；下混系数；ring 并发 SPSC 压测
- **验收**：实时读路径无分配（`assert_no_alloc` 测试）
- **规模**：S　**依赖**：M2-06

### M2-08 · Resampler 包装
- **目标**：rubato 封装 + 延迟报告
- **文件**：`crates/ferro-engine-audio/src/resample.rs`
- **接口**：`Resampler::new(src_rate, dst_rate, ch)`；`process(&[f32]) -> &[f32]`；`delay_frames()`
- **必须通过的测试**：44.1k→48k 1kHz 正弦 THD+N < −90dB；同率旁路
- **验收**：—
- **规模**：S　**依赖**：M2-07

### M2-09 · 状态机
- **目标**：01 §1 纯转换函数
- **文件**：`crates/ferro-engine/src/state.rs`
- **接口**：`fn transition(state, event) -> (PlaybackState, Vec<Effect>)`
- **必须通过的测试**：转换表 100% 覆盖（`cargo llvm-cov`）；非法转换返回原状态 + `Effect::LogWarn`
- **验收**：无 IO、无线程
- **规模**：S　**依赖**：M1-02

### M2-10 · 命令通道、seek 合并、快照发布
- **目标**：01 §2.4 T1–T3
- **文件**：`crates/ferro-engine/src/command.rs`、`snapshot.rs`
- **接口**：`CommandTx/Rx`；`fn coalesce_seeks(&mut VecDeque<Command>)`；`Snapshot` via `arc-swap`
- **必须通过的测试**：连续 100 个 seek 只执行最后一个且全部 SeekId 收到完成；查询不阻塞
- **验收**：—
- **规模**：S　**依赖**：M2-09

### M2-11 · PlaybackLoop：视频路径
- **目标**：do_work 中喂解码器、取输出、SyncController、present/drop
- **文件**：`crates/ferro-engine/src/playback_video.rs`
- **接口**：`VideoRenderer::do_work(&mut self, now_ns, clock) -> NextWake`
- **必须通过的测试**：FakeDecoder 慢 30% → 丢帧率 20–26%；正常速度 0 丢帧
- **验收**：每次 do_work ≤ 1ms（仿真计时）
- **规模**：M　**依赖**：M2-03,M2-05,M2-06

### M2-12 · PlaybackLoop：音频路径与时钟
- **目标**：解码 → 处理链 → ring；锚点 → AudioClock；主时钟切换
- **文件**：`crates/ferro-engine/src/playback_audio.rs`
- **接口**：`AudioRenderer::do_work(..)`；`ClockSwitcher`（08 §4.3）
- **必须通过的测试**：仿真 A/V 偏差 p95 ≤ 5ms；起播音频延迟 300ms 时先 System 后平滑切 Audio
- **验收**：—
- **规模**：M　**依赖**：M2-02,M2-07,M2-11

### M2-13 · EventBus 与事件线程
- **目标**：01 §2.2 有序投递 + 节流
- **文件**：`crates/ferro-engine/src/events.rs`
- **接口**：`EventBus::emit(Event)`；listener 线程；`on_buffering_progress` ≤ 4Hz、`on_dropped_frames` 汇总
- **必须通过的测试**：顺序性；listener 内调用 player 不死锁；慢 listener 记 warning
- **验收**：—
- **规模**：S　**依赖**：M2-10

### M2-14 · Rust 公开 Player API 与 PlatformFactory
- **目标**：01 §2 + 02 §5 注入
- **文件**：`crates/ferroplayer/src/player.rs`、`crates/ferro-engine/src/factory.rs`
- **接口**：01 §2 全部方法（队列方法可先 `unimplemented` 返回 `Internal`，MA 中补齐）；`PlatformFactory` trait
- **必须通过的测试**：testkit 工厂下：load→Ready→play→Ended 全流程；release 幂等
- **验收**：线程保证 T1/T5 测试
- **规模**：M　**依赖**：M2-12,M2-13

### M2-15 · 软 AAC 与 ferro-headless
- **目标**：symphonia AAC-LC + 无界面播放工具
- **文件**：`crates/ferro-engine-codec-sw/src/aac.rs`、`tools/ferro-headless/src/main.rs`
- **接口**：`SwAacDecoder: AudioDecoder`；`ferro-headless <file> --json timeline.json [--seek t:mode]...`
- **必须通过的测试**：SYN-01 播放完成；timeline 包含每帧 present 时间与 A/V 偏差
- **验收**：feature `sw-aac`
- **规模**：M　**依赖**：M2-14

### M2-16 · 仿真场景集
- **目标**：11 §2 的 10 个以上场景
- **文件**：`crates/ferro-engine-testkit/tests/scenarios.rs`
- **接口**：场景 DSL：`Scenario::new().decoder(slow(1.3)).network(stall(2s at 5s)).audio_latency_jump(40ms at 8s)`
- **必须通过的测试**：全部场景断言通过，运行 < 2min
- **验收**：确定性（固定种子，重复运行结果相同）
- **规模**：M　**依赖**：M2-15


## M3 · Android 播放 MP4（MediaCodec + Surface + AAudio + Kotlin）
**退出标准**：模拟器 + ≥1 台真机：1080p H.264/HEVC 10 分钟 A/V 偏差 p95 ≤ 20ms、丢帧 < 0.5%；创建/释放 100 次无泄漏　**环境**：Linux 构建机（编译、模拟器）+ 真机

### M3-01 · Annex-B 与 csd 构建（纯 Rust）
- **目标**：AVCC→Annex-B、csd-0/csd-1 生成
- **文件**：`crates/ferro-engine-codec/src/bitstream.rs`
- **接口**：`fn avcc_to_annexb(src: &[u8], nal_len: u8, out: &mut Vec<u8>)`；`fn csd_for(cfg: &CodecConfig) -> Vec<Vec<u8>>`
- **必须通过的测试**：H.264/HEVC 样例往返；畸形长度返回错误
- **验收**：Linux 上可测
- **规模**：S　**依赖**：M1-05

### M3-02 · AMediaCodec 封装
- **目标**：创建/配置/启动/异步回调 → SPSC
- **文件**：`crates/ferro-engine-codec-android/src/codec.rs`
- **接口**：`NdkCodec::create_by_name`、`configure(fmt, Option<NativeWindow>)`、`start`、回调 `CodecEvent{Input(idx)|Output(idx,info)|Format|Error{code,action}}` 带 generation
- **必须通过的测试**：instrumented：创建 `c2.android.avc.decoder`，喂 SYN-01 前 30 帧得到 30 个输出
- **验收**：回调中无阻塞、无分配（预分配队列）
- **规模**：M　**依赖**：M3-01

### M3-03 · AndroidVideoDecoder
- **目标**：实现 `VideoDecoder`：queue/dequeue/flush(+start)/set_output
- **文件**：`crates/ferro-engine-codec-android/src/video.rs`
- **接口**：06 §2
- **必须通过的测试**：instrumented：flush 后旧 index 不 release；setOutputSurface 切换
- **验收**：—
- **规模**：M　**依赖**：M3-02

### M3-04 · AndroidAudioDecoder
- **目标**：AAC → PCM（MediaCodec）
- **文件**：`crates/ferro-engine-codec-android/src/audio.rs`
- **接口**：`impl AudioDecoder`
- **必须通过的测试**：解码 10s AAC 与 symphonia 输出 SNR ≥ 90dB
- **验收**：—
- **规模**：S　**依赖**：M3-02

### M3-05 · 错误映射与重建策略
- **目标**：actionCode → DecodeError；3 次/30s 重建
- **文件**：`crates/ferro-engine/src/decoder_supervisor.rs`
- **接口**：`DecoderSupervisor::on_error(..) -> SupervisorAction`
- **必须通过的测试**：FakeDecoder 错误注入：Transient 重试、Recoverable flush、Fatal 重建、超限报 4003
- **验收**：Linux 可测
- **规模**：S　**依赖**：M2-05

### M3-06 · AAudio sink
- **目标**：07 §2.3：打开、回调、getTimestamp、断开重开
- **文件**：`crates/ferro-engine-audio/src/android_aaudio.rs`
- **接口**：`AAudioSink: AudioSink`；`performance_mode` 参数（NONE/POWER_SAVING）
- **必须通过的测试**：instrumented：播放 5s 正弦；拔插耳机（模拟器音频设备切换）后继续
- **验收**：回调无锁无分配
- **规模**：M　**依赖**：M2-06

### M3-07 · AudioTrack 兜底 sink
- **目标**：JNI AudioTrack(PCM_FLOAT) + getTimestamp
- **文件**：`crates/ferro-engine-audio/src/android_audiotrack.rs`、`bindings/android/ferroplayer/src/main/kotlin/io/ferroplayer/internal/AudioTrackBridge.kt`
- **接口**：`AudioTrackSink: AudioSink`
- **必须通过的测试**：instrumented：强制使用时播放 5s 正弦且锚点有效
- **验收**：—
- **规模**：M　**依赖**：M3-06

### M3-08 · Surface VideoSink
- **目标**：ANativeWindow 持有、release-at-time、vsync、setFrameRate
- **文件**：`crates/ferro-engine-render/src/android.rs`
- **接口**：`AndroidSurfaceSink: VideoSink`；`VsyncTracker`（AChoreographer）
- **必须通过的测试**：instrumented：24fps 内容在 60Hz 上 release 间隔为 3:2 节奏
- **验收**：detach 同步完成
- **规模**：M　**依赖**：M2-06,M3-03

### M3-09 · 能力探测
- **目标**：Kotlin 收集 MediaCodecList → `List<CodecInfo>`（UniFFI Record）一次性传入；Rust 排序候选（不用 JSON）
- **文件**：`bindings/android/ferroplayer/src/main/kotlin/io/ferroplayer/internal/CodecCaps.kt`、`crates/ferro-engine-codec-android/src/caps.rs`
- **接口**：06 §5 `CodecInfo` 记录；`fn candidates(fmt: &VideoFormat, pref: DecoderPreference, caps: &[CodecInfo]) -> Vec<CodecCandidate>`
- **必须通过的测试**：Rust 单测（构造 `CodecInfo` 夹具）；instrumented 读取真实列表
- **验收**：API 28 名字前缀判断
- **规模**：S　**依赖**：M3-03

### M3-10 · UniFFI 导出与 Kotlin 生成
- **目标**：`#[uniffi::export]` 标注 + `uniffi.toml` + Gradle 生成任务
- **文件**：`crates/ferroplayer/src/ffi.rs`、`crates/ferroplayer/uniffi.toml`、`bindings/android/ferroplayer/build.gradle.kts`
- **接口**：10 §1
- **必须通过的测试**：Gradle 构建产出 AAR；JVM 单测（Robolectric 不需要）调用 `Player.new` 失败路径
- **验收**：package `io.ferroplayer.ffi`
- **规模**：M　**依赖**：M2-14

### M3-11 · Kotlin 壳 FerroPlayer
- **目标**：01 §3 API、Builder、listener Looper 转发
- **文件**：`bindings/android/ferroplayer/src/main/kotlin/io/ferroplayer/FerroPlayer.kt`、`Listener.kt`、`Types.kt`
- **接口**：01 §3
- **必须通过的测试**：instrumented：load/play/pause/seek/close；listener 在 main looper
- **验收**：时间单位 µs
- **规模**：M　**依赖**：M3-10

### M3-12 · JNI Surface 绑定与 PlayerView
- **目标**：NativeSurface attach/detach、SurfaceView/TextureView 助手
- **文件**：`crates/ferroplayer/src/jni_surface.rs`、`bindings/android/ferroplayer/src/main/kotlin/io/ferroplayer/internal/NativeSurface.kt`、`bindings/android/ferroplayer-ui/src/main/kotlin/io/ferroplayer/ui/PlayerView.kt`
- **接口**：07 §2.1
- **必须通过的测试**：instrumented：旋转屏幕（Surface 重建）不崩溃、画面恢复
- **验收**：surfaceDestroyed 阻塞直到核心确认
- **规模**：M　**依赖**：M3-08,M3-11

### M3-13 · Gradle cargo 任务与 16KB 检查
- **目标**：`cargoBuild` 任务 + 对齐检查脚本
- **文件**：`bindings/android/build-logic/CargoPlugin.kt`、`scripts/check-16k.sh`
- **接口**：10 §3
- **必须通过的测试**：AAR 内 .so LOAD 段 align = 0x4000
- **验收**：经 capped-run.sh
- **规模**：S　**依赖**：M3-10

### M3-14 · Android demo 与冒烟测试
- **目标**：demo app + instrumented 冒烟（模拟器 API 28/34/36）
- **文件**：`samples/android-demo/src/main/kotlin/.../MainActivity.kt`、`bindings/android/ferroplayer/src/androidTest/kotlin/SmokeTest.kt`
- **接口**：—
- **必须通过的测试**：播放 5s、seek、旋转、后台/前台、release；在 Linux 构建机模拟器全绿
- **验收**：模拟器 scope 12G
- **规模**：M　**依赖**：M3-12


## M4 · iOS 播放 MP4（VideoToolbox + AVSampleBufferDisplayLayer + AudioUnit + Swift）
**退出标准**：模拟器 + iPhone 真机达到 M3 同等指标；来电/路由切换可恢复　**环境**：Mac

### M4-01 · CMFormatDescription 与 CMSampleBuffer
- **目标**：从 CodecConfig/Packet 构建（零拷贝 BlockBuffer）
- **文件**：`crates/ferro-engine-codec-apple/src/cm.rs`
- **接口**：`fn format_description(cfg) -> CFRetained<CMVideoFormatDescription>`；`fn sample_buffer(pkt, fmt) -> CFRetained<CMSampleBuffer>`
- **必须通过的测试**：macOS 单测：尺寸/编解码类型正确；BlockBuffer 释放时 Bytes 引用计数归还
- **验收**：—
- **规模**：M　**依赖**：M1-05

### M4-02 · VT 解码会话
- **目标**：创建、DecodeFrame（异步+时序）、输出回调 → SPSC
- **文件**：`crates/ferro-engine-codec-apple/src/vt.rs`
- **接口**：06 §3.1–3.2
- **必须通过的测试**：macOS：SYN-01 解码 300 帧、pts 顺序递增
- **验收**：回调无阻塞
- **规模**：M　**依赖**：M4-01

### M4-03 · AppleVideoDecoder
- **目标**：实现 VideoDecoder：flush、CanAcceptFormatDescription、-12903 处理
- **文件**：`crates/ferro-engine-codec-apple/src/video.rs`
- **接口**：06 §3.3
- **必须通过的测试**：macOS：flush 后无旧输出；参数集变化重建
- **验收**：—
- **规模**：M　**依赖**：M4-02

### M4-04 · AudioConverter AAC 解码
- **目标**：AAC/ALAC/Opus → Float32
- **文件**：`crates/ferro-engine-codec-apple/src/audio.rs`
- **接口**：`AppleAudioDecoder: AudioDecoder`（`kAudioFormatMPEG4AAC`、`kAudioFormatAppleLossless`、`kAudioFormatOpus`）
- **必须通过的测试**：与 symphonia/参考解码 SNR ≥ 90dB
- **验收**：—
- **规模**：M　**依赖**：M4-01

### M4-05 · AudioUnit RemoteIO sink
- **目标**：07 §3.3
- **文件**：`crates/ferro-engine-audio/src/apple_audiounit.rs`
- **接口**：`AudioUnitSink: AudioSink`
- **必须通过的测试**：macOS（DefaultOutput 子类型）/iOS 模拟器播放 5s 正弦；锚点有效
- **验收**：回调无锁无分配
- **规模**：M　**依赖**：M2-06

### M4-06 · AVSampleBufferDisplayLayer sink
- **目标**：07 §3.1：入队（17+ / 旧 API）、controlTimebase、flush、status
- **文件**：`crates/ferro-engine-render/src/apple.rs`
- **接口**：`AppleLayerSink: VideoSink`
- **必须通过的测试**：iOS 模拟器：播放、暂停步进显示、flush；layer failed → 5001
- **验收**：—
- **规模**：M　**依赖**：M4-03

### M4-07 · C ABI + Swift 壳
- **目标**：`fp_attach_display_layer`、UniFFI Swift、`FerroPlayer.swift`（AsyncStream、CMTime）
- **文件**：`crates/ferroplayer/src/apple_ffi.rs`、`bindings/apple/Sources/FerroPlayer/FerroPlayer.swift`、`FerroPlayerView.swift`
- **接口**：01 §4
- **必须通过的测试**：XCTest：load/play/seek/release；事件在 MainActor
- **验收**：—
- **规模**：M　**依赖**：M3-10,M4-06

### M4-08 · AVAudioSession 管理
- **目标**：category/mode/打断/路由/媒体服务重置
- **文件**：`bindings/apple/Sources/FerroPlayer/AudioSessionController.swift`
- **接口**：16 §8.2 表 + 07 §3.3
- **必须通过的测试**：XCTest（模拟通知）：interruption began/ended(shouldResume)；oldDeviceUnavailable → pause
- **验收**：`.managed`/`.manual`
- **规模**：S　**依赖**：M4-07

### M4-09 · XCFramework 与 SwiftPM
- **目标**：10 §4 构建脚本 + Package.swift
- **文件**：`scripts/build-apple.sh`、`bindings/apple/Package.swift`
- **接口**：—
- **必须通过的测试**：`swift build` 与示例工程链接成功；XCFramework 含 3 个 slice
- **验收**：PrivacyInfo.xcprivacy 打包
- **规模**：S　**依赖**：M4-07

### M4-10 · iOS demo 与真机脚本
- **目标**：demo app + XCTest 冒烟 + 真机运行脚本
- **文件**：`samples/ios-demo/FerroDemo/ContentView.swift`、`bindings/apple/Tests/FerroPlayerTests/SmokeTests.swift`、`scripts/ios-device-test.sh`
- **接口**：—
- **必须通过的测试**：模拟器全绿；真机播放 10 分钟报告
- **验收**：签名由 维护者的开发者账号在 Mac 本地完成
- **规模**：M　**依赖**：M4-09


## MA · 音乐播放（纯音频、gapless、队列、响度、后台会话）
**退出标准**：15 全部 0.1 范围：8 种格式播放；gapless 逐样本（无损）/无点击（有损）；队列语义表全绿；Android MediaSession + 前台通知、iOS Now Playing + 远程命令真机通过；纯音频锁屏 30 分钟功耗达标　**环境**：Linux 构建机+ Mac + 真机（可与 M5 并行）

### MA-01 · 音频 demuxer：MP3/ADTS
- **目标**：基于 symphonia 的 MP3 帧解析 + Xing/Info/LAME 头（delay/padding）+ ADTS
- **文件**：`crates/ferro-engine-demux/src/audio/mp3.rs`、`adts.rs`
- **接口**：`Mp3Demuxer: Demuxer`（输出 `AudioFormat.encoder_delay/padding`）
- **必须通过的测试**：LAME CBR/VBR 语料：样本总数与 ffmpeg 一致；ID3v2 跳过
- **验收**：—
- **规模**：M　**依赖**：M1-08

### MA-02 · 音频 demuxer：FLAC/Ogg/WAV
- **目标**：symphonia formats 适配到 `Demuxer` trait（Ogg 内 Vorbis/Opus/FLAC，OpusHead pre_skip）
- **文件**：`crates/ferro-engine-demux/src/audio/symphonia_adapter.rs`
- **接口**：`SymphoniaDemuxer::open(src, hint)`
- **必须通过的测试**：各格式样本数与 ffmpeg 一致；Opus pre_skip 正确
- **验收**：—
- **规模**：M　**依赖**：M1-08

### MA-03 · 格式探测
- **目标**：按魔数（`ID3`/`fLaC`/`OggS`/`RIFF`/`ftyp`/ADTS sync/TS 0x47）选择 demuxer
- **文件**：`crates/ferro-engine-demux/src/probe.rs`
- **接口**：`fn probe(src) -> Result<ContainerKind>`
- **必须通过的测试**：每种格式 + 错误扩展名的文件均正确识别
- **验收**：只读前 64KB
- **规模**：S　**依赖**：MA-01,MA-02

### MA-04 · 软件音频解码器
- **目标**：symphonia MP3/FLAC/Vorbis/ALAC → `AudioDecoder`
- **文件**：`crates/ferro-engine-codec-sw/src/symphonia_audio.rs`
- **接口**：`SymphoniaAudioDecoder::new(fmt)`
- **必须通过的测试**：与 ffmpeg 参考：无损逐样本相同；MP3 SNR ≥ 90dB
- **验收**：feature `sw-audio`（默认开启）
- **规模**：M　**依赖**：M2-05

### MA-05 · 平台 Opus 解码
- **目标**：Android MediaCodec `audio/opus`（csd-0=OpusHead，csd-1/2=pre-skip/seek-preroll ns）
- **文件**：`crates/ferro-engine-codec-android/src/opus.rs`
- **接口**：复用 `AndroidAudioDecoder` + Opus csd 构建
- **必须通过的测试**：instrumented：Opus 10s 与 libopus 参考 SNR ≥ 60dB
- **验收**：iOS 由 M4-04 覆盖
- **规模**：S　**依赖**：M3-04

### MA-06 · GaplessTrimmer
- **目标**：按 delay/padding/pre_skip/elst/iTunSMPB 裁剪首尾样本
- **文件**：`crates/ferro-engine-audio/src/gapless.rs`
- **接口**：`GaplessTrimmer::new(GaplessInfo{delay, padding, total})`；`process(frame) -> Option<AudioFrame>`
- **必须通过的测试**：表驱动：MP3(+529)、AAC(2112)、Opus(312) 例；总输出样本 = 原始长度
- **验收**：Linux 可测
- **规模**：S　**依赖**：MA-01

### MA-07 · iTunSMPB 与 elst 音频规则
- **目标**：MP4 音频 gapless 信息提取
- **文件**：`crates/ferro-engine-demux/src/mp4/gapless.rs`
- **接口**：`fn gapless_info(moov, trak) -> Option<GaplessInfo>`
- **必须通过的测试**：iTunes/afconvert/ffmpeg 三种 M4A 样例
- **验收**：冲突时优先 iTunSMPB
- **规模**：S　**依赖**：M1-07

### MA-08 · Queue 与 ShuffleOrder（纯逻辑）
- **目标**：16 §6 队列语义
- **文件**：`crates/ferro-engine-queue/src/lib.rs`、`shuffle.rs`
- **接口**：`Queue{set,add,remove,move_item,next_index,previous_action(pos),on_item_ended}`；`ShuffleOrder::new(len, seed, first)`
- **必须通过的测试**：≥ 40 个表驱动用例（repeat×shuffle×增删移）；固定种子可复现
- **验收**：与 Media3 语义对齐（previous 3s 规则）
- **规模**：M　**依赖**：M1-01

### MA-09 · 引擎队列集成与预取
- **目标**：Player 队列 API、gapless 预取、修改预取项的处理
- **文件**：`crates/ferro-engine/src/queue_driver.rs`、`crates/ferroplayer/src/player.rs`
- **接口**：01 §2 队列方法、`on_item_transition/on_queue_changed`
- **必须通过的测试**：仿真：3 曲队列 Auto 过渡事件在「听到」时刻 ±10ms 发出；移除下一曲后预取重算
- **验收**：—
- **规模**：M　**依赖**：MA-08,M2-14

### MA-10 · 无缝拼接器
- **目标**：同一 PcmRing 中拼接下一曲；不同采样率经 Resampler；AudioClock item_boundary
- **文件**：`crates/ferro-engine/src/audio_splicer.rs`
- **接口**：`Splicer::append_next(decoder)`、`boundary_frames()`
- **必须通过的测试**：11 §9 gapless 测试（RecordingAudioSink）：无损逐样本
- **验收**：不重开输出流
- **规模**：M　**依赖**：MA-06,MA-09

### MA-11 · Crossfader
- **目标**：16 §4 曲线、同专辑跳过、短曲处理
- **文件**：`crates/ferro-engine-audio/src/crossfade.rs`
- **接口**：`Crossfader::mix(a: &[f32], b: &[f32], t0, t1, curve, out)`
- **必须通过的测试**：包络误差 ≤ 0.5dB；软限幅；同专辑 → 不 crossfade
- **验收**：0.2 范围（可先合入，默认关闭）
- **规模**：S　**依赖**：MA-10

### MA-12 · ReplayGain 与 R128
- **目标**：标签解析 + 增益计算 + 防削波
- **文件**：`crates/ferro-engine-audio/src/loudness.rs`、`crates/ferro-engine-meta/src/replaygain.rs`
- **接口**：`ReplayGainInfo::from_tags(..)`；`fn linear_gain(info, cfg, album_mode) -> f32`；Opus output_gain
- **必须通过的测试**：表驱动：Track/Album/Auto、preamp、peak 限制、R128 换算 +5dB
- **验收**：—
- **规模**：S　**依赖**：MA-13

### MA-13 · 元数据与封面
- **目标**：lofty 读取 → `MediaMetadata`/`Artwork`，`probe_metadata`
- **文件**：`crates/ferro-engine-meta/src/lib.rs`、`artwork.rs`
- **接口**：16 §7
- **必须通过的测试**：各标签格式样例字段一致；2MB 以上封面只给 ArtworkRef；损坏标签不 panic（fuzz 1 小时）
- **验收**：读取上限 1MB（封面除外）
- **规模**：M　**依赖**：M1-03

### MA-14 · 纯音频低功耗节拍
- **目标**：无视频时 100–200ms 节拍、2s ring、暂停 60s 关流
- **文件**：`crates/ferro-engine/src/power.rs`
- **接口**：`PowerPolicy::next_wake(..)`；`should_release_output(paused_for)`
- **必须通过的测试**：仿真：纯音频唤醒 ≤ 10/s；暂停 61s 关流、恢复 < 150ms
- **验收**：—
- **规模**：S　**依赖**：M2-12

### MA-15 · Kotlin 队列/元数据 API
- **目标**：01 §3 队列与音乐部分、MediaItem/MediaMetadata（含 Bitmap 解码辅助）
- **文件**：`bindings/android/ferroplayer/src/main/kotlin/io/ferroplayer/Queue.kt`、`Metadata.kt`
- **接口**：01 §3
- **必须通过的测试**：instrumented：队列操作 + 元数据回调
- **验收**：—
- **规模**：S　**依赖**：M3-11,MA-09

### MA-16 · Media3 SimpleBasePlayer 适配
- **目标**：`FerroMedia3Player : SimpleBasePlayer`：State/Playlist/MediaMetadata/命令映射
- **文件**：`bindings/android/ferroplayer-media3/src/main/kotlin/io/ferroplayer/media3/FerroMedia3Player.kt`
- **接口**：`getState()` 由 `SessionState` 构造；`handleSetPlayWhenReady/handleSeek/handleSetMediaItems/...`
- **必须通过的测试**：instrumented：`MediaController` 连接后 play/pause/next/seek 生效；状态一致
- **验收**：依赖 media3-common/session（Apache-2.0）
- **规模**：M　**依赖**：MA-15

### MA-17 · MediaSessionService 示例与前台通知
- **目标**：demo 中 `PlaybackService : MediaSessionService`、manifest（mediaPlayback 类型、权限）
- **文件**：`samples/android-demo/src/main/kotlin/.../PlaybackService.kt`、`samples/android-demo/src/main/AndroidManifest.xml`
- **接口**：16 §8.1
- **必须通过的测试**：instrumented/手动：锁屏 10 分钟持续播放、通知控制、蓝牙 AVRCP 下一曲
- **验收**：API 34+ 前台服务类型正确
- **规模**：S　**依赖**：MA-16

### MA-18 · Android 音频焦点与路由
- **目标**：AudioFocusRequest、duck、BECOMING_NOISY、AudioDeviceCallback、WakeLock/WifiLock
- **文件**：`bindings/android/ferroplayer/src/main/kotlin/io/ferroplayer/internal/AudioFocusController.kt`、`WakeController.kt`
- **接口**：16 §9 表
- **必须通过的测试**：instrumented：焦点测试 app 抢焦点 → pause/resume；NOISY 广播 → pause
- **验收**：可配置关闭
- **规模**：M　**依赖**：MA-15

### MA-19 · Swift 队列/元数据 API 与 Now Playing
- **目标**：队列 API、`FerroNowPlayingController`（MPNowPlayingInfoCenter + MPRemoteCommandCenter）
- **文件**：`bindings/apple/Sources/FerroPlayer/Queue.swift`、`NowPlayingController.swift`
- **接口**：01 §4、16 §8.2
- **必须通过的测试**：XCTest：nowPlayingInfo 字段与 SessionState 一致；远程命令 handler 调用引擎
- **验收**：不每秒更新进度
- **规模**：M　**依赖**：M4-07,MA-09

### MA-20 · 音乐 demo 与真机验收
- **目标**：Android/iOS demo 的「音乐」页（队列、封面、gapless 专辑、crossfade 开关）+ 功耗测试脚本
- **文件**：`samples/android-demo/src/main/kotlin/.../MusicScreen.kt`、`samples/ios-demo/FerroDemo/MusicView.swift`、`scripts/power-audio.sh`
- **接口**：—
- **必须通过的测试**：11 §9 全表在真机上执行并出报告
- **验收**：报告存 `docs/reports/MA.md`
- **规模**：M　**依赖**：MA-17,MA-18,MA-19

### MA-21 · MetadataScanner
- **目标**：16 §12.1 批量扫描：并行度、超时、取消、缩略图
- **文件**：`crates/ferro-engine-meta/src/scan.rs`、`crates/ferroplayer/src/ffi_scan.rs`
- **接口**：`scan(ScanRequest, Arc<dyn ScanListener>) -> ScanHandle`
- **必须通过的测试**：5,000 个夹具文件扫描（Linux 构建机）≤ 30s、取消 100ms 内生效；损坏文件只报 error 不中断
- **验收**：不做全文件解码；读取 ≤ 1MB/文件
- **规模**：M　**依赖**：MA-13

### MA-22 · FdSource 与 content:// 支持
- **目标**：Kotlin `ContentResolver.openFileDescriptor` → JNI fd → Rust `pread` ByteSource
- **文件**：`crates/ferro-engine-io/src/fd.rs`、`bindings/android/ferroplayer/src/main/kotlin/io/ferroplayer/internal/ContentUriSource.kt`
- **接口**：`FdSource::from_raw_fd(fd, len)`；Kotlin `MediaSource.contentUri(uri)`
- **必须通过的测试**：instrumented：MediaStore URI 播放与 seek；fd 在 release 时关闭（无泄漏）
- **验收**：—
- **规模**：S　**依赖**：M3-11

### MA-23 · EffectChain 与 10 段 EQ / 低音增强 / 限幅
- **目标**：16 §12.2 内置效果与原子替换
- **文件**：`crates/ferro-engine-audio/src/fx/mod.rs`、`fx/biquad.rs`、`fx/limiter.rs`
- **接口**：`AudioEffect` trait、`EffectChainConfig{eq_bands,bass_boost,virtualizer,balance,mono,limiter}`；`Player::set_effects`
- **必须通过的测试**：每段频响与 RBJ 理论值误差 ≤ 0.2dB；+12dB 时限幅后峰值 ≤ 1.0；切换无爆音（差分能量）
- **验收**：双缓冲参数，无锁
- **规模**：M　**依赖**：M2-07

### MA-24 · 系统 EQ 会话（Android）
- **目标**：AAudio session id 分配 + `ACTION_OPEN/CLOSE_AUDIO_EFFECT_CONTROL_SESSION` 广播
- **文件**：`crates/ferro-engine-audio/src/android_aaudio.rs`、`bindings/android/ferroplayer/src/main/kotlin/io/ferroplayer/internal/SystemEqBridge.kt`
- **接口**：`Player::audio_session_id()`
- **必须通过的测试**：instrumented：广播 extras 正确；Wavelet（手动）可挂载
- **验收**：可配置关闭
- **规模**：S　**依赖**：M3-06

### MA-25 · 睡眠定时与 A-B 循环
- **目标**：16 §12.3
- **文件**：`crates/ferro-engine/src/sleep_timer.rs`、`ab_loop.rs`
- **接口**：`set_sleep_timer(SleepTimer)`、`set_ab_loop(Option<TimeRange>)`；事件 `on_sleep_timer_fired`
- **必须通过的测试**：仿真：After/EndOfTrack/AfterTracks 三种 + 淡出曲线；A-B 循环样本级
- **验收**：—
- **规模**：S　**依赖**：MA-09

### MA-26 · LRC 解析与内嵌歌词
- **目标**：`parse_lrc`（多时间标签、offset、毫秒精度）+ USLT/LYRICS/©lyr
- **文件**：`crates/ferro-engine-meta/src/lyrics.rs`
- **接口**：`parse_lrc(&str) -> Vec<LyricLine>`
- **必须通过的测试**：表驱动 20 例（含增强 LRC 与非法行）
- **验收**：纯函数
- **规模**：S　**依赖**：MA-13

### MA-27 · 输出路由事件
- **目标**：`on_output_route_changed`（Speaker/Wired/Bluetooth/Usb）两端实现
- **文件**：`crates/ferro-engine/src/route.rs`、`bindings/android/ferroplayer/src/main/kotlin/io/ferroplayer/internal/RouteMonitor.kt`、`bindings/apple/Sources/FerroPlayer/RouteMonitor.swift`
- **接口**：`OutputRoute` 枚举
- **必须通过的测试**：instrumented/XCTest：模拟设备变化触发事件
- **验收**：App 用于按设备切 EQ
- **规模**：S　**依赖**：MA-18,M4-08


## M5 · 精确 seek 与逐帧步进
**退出标准**：帧号测试片 1000 次随机 Exact seek + 步进 100% 正确（两平台）；Exact seek 1080p p50 ≤ 300ms（真机）　**环境**：Linux 构建机+ Mac + 真机

### M5-01 · SeekCoordinator
- **目标**：合并、superseded 回调、状态与事件
- **文件**：`crates/ferro-engine/src/seek.rs`
- **接口**：`SeekCoordinator::request(t, mode) -> SeekId`；`on_frame(pts) -> SeekProgress`
- **必须通过的测试**：连续 seek 合并；所有 SeekId 完成回调
- **验收**：—
- **规模**：S　**依赖**：M2-10

### M5-02 · Exact 目标帧计算与 decode-only 标记
- **目标**：09 §2 第 3/6 步
- **文件**：`crates/ferro-engine/src/seek_exact.rs`
- **接口**：`fn target_frame_pts(index, t) -> MediaTime`；`fn mark_decode_only(pkt, target)`
- **必须通过的测试**：含 B 帧/open GOP/edit list 语料的表驱动
- **验收**：Linux 可测
- **规模**：S　**依赖**：M5-01,M1-09

### M5-03 · 输出端过滤与音频裁剪
- **目标**：按输出 pts 丢弃、跨越 target 的 AudioFrame 裁剪
- **文件**：`crates/ferro-engine/src/seek_filter.rs`
- **接口**：`OutputFilter::accept(frame) -> bool`；`trim_audio(frame, target)`
- **必须通过的测试**：B 帧重排时 FakeDecoder 下落点正确；音频样本级
- **验收**：—
- **规模**：S　**依赖**：M5-02

### M5-04 · 平台 decode-only 优化
- **目标**：Android API 34 `BUFFER_FLAG_DECODE_ONLY`、VT `DoNotOutputFrame`
- **文件**：`crates/ferro-engine-codec-android/src/video.rs`、`crates/ferro-engine-codec-apple/src/video.rs`
- **接口**：`Packet.flags & DECODE_ONLY` 透传
- **必须通过的测试**：instrumented/XCTest：开启后 seek 延迟下降且落点不变
- **验收**：API < 34 不使用
- **规模**：S　**依赖**：M5-03,M3-03,M4-03

### M5-05 · step_forward
- **目标**：暂停态预热 pending + 显示下一帧
- **文件**：`crates/ferro-engine/src/step.rs`
- **接口**：`fn step_forward(n)`
- **必须通过的测试**：仿真：+1×50 帧号严格递增 1；延迟 ≤ 1 vsync（命中）
- **验收**：—
- **规模**：S　**依赖**：M5-03

### M5-06 · GopCache（数据结构）
- **目标**：预算、LRU/距离淘汰、generation
- **文件**：`crates/ferro-engine/src/gop_cache.rs`
- **接口**：09 §4.3 `GopCache`（泛型 `CachedImage`）
- **必须通过的测试**：预算边界；淘汰最远帧；generation 变化清空
- **验收**：Linux 可测
- **规模**：S　**依赖**：M1-01

### M5-07 · step_backward（通用 + iOS 缓存）
- **目标**：exact seek 回退 + 填充 GopCache；iOS 缓存 CVPixelBuffer
- **文件**：`crates/ferro-engine/src/step.rs`、`crates/ferro-engine-codec-apple/src/cache_image.rs`
- **接口**：`fn step_backward(n)`
- **必须通过的测试**：仿真：−1×50 正确；iOS 命中缓存时 ≤ 1 vsync
- **验收**：—
- **规模**：M　**依赖**：M5-05,M5-06

### M5-08 · Android 步进模式：ImageReader 输出切换
- **目标**：步进时 MediaCodec 输出切到 AImageReader，缓存 AHardwareBuffer
- **文件**：`crates/ferro-engine-render/src/android_step.rs`
- **接口**：`StepModeOutput::enter/leave`；`acquire_latest() -> AHardwareBufferRef`
- **必须通过的测试**：instrumented：进入/离开步进模式不崩溃、帧号正确
- **验收**：失败时回退为每次 exact seek
- **规模**：M　**依赖**：M5-07,M3-08

### M5-09 · Android GLES 合成器
- **目标**：AHardwareBuffer → EGLImage → `GL_TEXTURE_EXTERNAL_OES` → 宿主 Surface
- **文件**：`crates/ferro-engine-render/src/android_gles.rs`
- **接口**：`GlesBlitter::new(window)`；`draw(buffer, crop, rotation)`
- **必须通过的测试**：instrumented：缓存帧显示后读回帧号正确
- **验收**：仅步进模式使用
- **规模**：M　**依赖**：M5-08

### M5-10 · scrub_mode
- **目标**：连续 seek 自动 Closest，末次补 Exact
- **文件**：`crates/ferro-engine/src/scrub.rs`
- **接口**：09 §3
- **必须通过的测试**：仿真：拖动 50 次后落点 Exact
- **验收**：默认关闭
- **规模**：S　**依赖**：M5-01

### M5-11 · 帧号读回与 1000 次 seek 测试
- **目标**：11 §4.2 测试工具（桌面/Android/iOS）
- **文件**：`crates/ferro-engine-testkit/src/frame_id.rs`、`bindings/android/ferroplayer/src/androidTest/kotlin/SeekAccuracyTest.kt`、`bindings/apple/Tests/FerroPlayerTests/SeekAccuracyTests.swift`
- **接口**：`fn decode_frame_id(y_plane, stride) -> Option<u32>`
- **必须通过的测试**：三端 1000 次全部正确
- **验收**：固定随机种子
- **规模**：M　**依赖**：M5-04,M5-09


## M6 · HLS（VOD → Live、TS + fMP4、AES-128、ABR、纯音频 HLS）
**退出标准**：Apple 示例流与自建流播放/seek 通过；限速下 ABR 无卡死；Live 30 分钟不漂移；纯音频 HLS（AAC/fMP4）+ ID3 timed metadata　**环境**：Linux 构建机（测试服务器）+ 真机

### M6-01 · HttpSource
- **目标**：ureq + rustls-platform-verifier、Range、重试退避
- **文件**：`crates/ferro-engine-io/src/http.rs`
- **接口**：`HttpSource::open(url, headers, NetworkConfig)`；`impl ByteSource`
- **必须通过的测试**：本地 tiny_http：Range、重定向、5xx 重试、超时
- **验收**：不存储 cookie
- **规模**：M　**依赖**：M1-03

### M6-02 · Playlist 模型与解析
- **目标**：m3u8-rs + 补充标签（MAP、BYTERANGE、KEY、PDT、START、GAP）
- **文件**：`crates/ferro-engine-hls/src/playlist.rs`
- **接口**：`fn parse(bytes, base_url) -> Result<Playlist>`；`MasterPlaylist`、`MediaPlaylist`
- **必须通过的测试**：Apple 示例 playlist 夹具；畸形 → 3003
- **验收**：—
- **规模**：M　**依赖**：M1-01

### M6-03 · URI 解析与段时间轴
- **目标**：相对 URI、前缀和、BYTERANGE 续接
- **文件**：`crates/ferro-engine-hls/src/timeline.rs`
- **接口**：`SegmentTimeline{seg_start, find(t)}`
- **必须通过的测试**：表驱动
- **验收**：—
- **规模**：S　**依赖**：M6-02

### M6-04 · TS 包与 PES
- **目标**：PAT/PMT/PES 组装
- **文件**：`crates/ferro-engine-demux/src/ts/packet.rs`、`pes.rs`
- **接口**：`TsDemuxer::push(bytes) -> Vec<Pes>`
- **必须通过的测试**：ffmpeg mpegts 语料 PES 数/长度与 ffprobe 一致
- **验收**：—
- **规模**：M　**依赖**：M1-02

### M6-05 · TS 基本流解析
- **目标**：H.264/HEVC Annex-B → AVCC + 参数集；ADTS AAC；ID3 timed metadata
- **文件**：`crates/ferro-engine-demux/src/ts/es.rs`
- **接口**：`fn es_to_packets(pes) -> Vec<Packet>`
- **必须通过的测试**：包内容与 ffmpeg `-c copy` 一致；ID3 帧解析
- **验收**：—
- **规模**：M　**依赖**：M6-04,M3-01

### M6-06 · TimelineMapper
- **目标**：PTS 回绕、discontinuity 偏移
- **文件**：`crates/ferro-engine-hls/src/mapper.rs`
- **接口**：05 §5
- **必须通过的测试**：回绕/拼接表驱动
- **验收**：—
- **规模**：S　**依赖**：M6-03

### M6-07 · AES-128
- **目标**：密钥获取缓存、IV 推导、CBC 流式解密
- **文件**：`crates/ferro-engine-hls/src/aes.rs`
- **接口**：`Aes128Decryptor::new(key, iv)`；`update/finish`
- **必须通过的测试**：OpenSSL 加密的夹具往返；坏填充 → 3005
- **验收**：RustCrypto `aes`/`cbc`
- **规模**：S　**依赖**：M6-02

### M6-08 · BandwidthMeter
- **目标**：加权滑动百分位
- **文件**：`crates/ferro-engine-hls/src/bandwidth.rs`
- **接口**：05 §8
- **必须通过的测试**：合成样本序列估计值表驱动
- **验收**：—
- **规模**：S　**依赖**：—

### M6-09 · ABR 控制器
- **目标**：05 §9 算法
- **文件**：`crates/ferro-engine-hls/src/abr.rs`
- **接口**：`ThroughputBufferAbr::select(&AbrContext) -> VariantId`
- **必须通过的测试**：带宽/缓冲曲线 → 期望 variant 序列
- **验收**：—
- **规模**：S　**依赖**：M6-08

### M6-10 · SegmentLoader（VOD）
- **目标**：下载、解密、交给 demuxer、LoadControl 集成
- **文件**：`crates/ferro-engine-hls/src/loader.rs`
- **接口**：`SegmentLoader::run(..)`
- **必须通过的测试**：本地 HLS VOD 播放完成、seek 到每段边界
- **验收**：—
- **规模**：M　**依赖**：M6-05,M6-07,M6-09

### M6-11 · Live PlaylistTracker
- **目标**：刷新、起播 3×TD、落后窗口、DVR
- **文件**：`crates/ferro-engine-hls/src/live.rs`
- **接口**：05 §4
- **必须通过的测试**：滚动 playlist 模拟：起播点、刷新间隔、窗口重置事件
- **验收**：—
- **规模**：M　**依赖**：M6-10

### M6-12 · Variant 切换与解码器重配置
- **目标**：段边界切换、CanAccept/seamless/重建
- **文件**：`crates/ferro-engine/src/variant_switch.rs`
- **接口**：`on_variant_change(new_fmt)`
- **必须通过的测试**：不同分辨率 variant 切换无黑屏 > 1 帧
- **验收**：—
- **规模**：M　**依赖**：M6-10

### M6-13 · 独立音频 rendition 与纯音频 HLS
- **目标**：EXT-X-MEDIA AUDIO 组、音频-only variant、ID3 → `on_timed_metadata`
- **文件**：`crates/ferro-engine-hls/src/rendition.rs`
- **接口**：—
- **必须通过的测试**：多语言音轨切换；纯音频 AAC HLS 播放 + 元数据事件
- **验收**：—
- **规模**：M　**依赖**：M6-10

### M6-14 · HLS 测试服务器与网络整形
- **目标**：Linux 构建机上的 nginx/python 服务 + Live 滚动脚本 + netem 配置
- **文件**：`testdata/scripts/hls_server.py`、`testdata/scripts/netem.sh`
- **接口**：—
- **必须通过的测试**：11 §4.3 全部用例
- **验收**：`tc` 需要 sudo 时由 维护者执行或改用用户态限速代理
- **规模**：M　**依赖**：M6-11


## M7 · API 定型、文档、性能对比、0.1 发布准备
**退出标准**：API 冻结 0.1；性能对比报告；NOTICE/第三方许可打包；**发布动作需 维护者同意**　**环境**：全部

### M7-01 · API 审查与 rustdoc
- **目标**：所有公开项文档 + 示例
- **文件**：`crates/ferroplayer/src/*.rs`（仅注释）
- **接口**：—
- **必须通过的测试**：`cargo doc` 无警告；`#![deny(missing_docs)]`
- **验收**：—
- **规模**：M　**依赖**：MA-27,M5-11

### M7-02 · Kotlin/Swift 指南
- **目标**：快速开始、后台音乐、帧步进（HLS 指南在 M6 完成后补）
- **文件**：`docs/guides/android.md`、`docs/guides/ios.md`、`docs/guides/music.md`
- **接口**：—
- **必须通过的测试**：人工审阅
- **验收**：—
- **规模**：S　**依赖**：M7-01

### M7-03 · PlaybackStats 完整化
- **目标**：sync/seek/decoder/network/audio 统计
- **文件**：`crates/ferro-engine/src/stats.rs`
- **接口**：01 §2 `PlaybackStats`
- **必须通过的测试**：字段单测；demo 中可视化
- **验收**：—
- **规模**：S　**依赖**：M2-14

### M7-04 · 对照基准 app
- **目标**：ExoPlayer 与 AVPlayer 基准 app + 脚本
- **文件**：`samples/bench-exoplayer/...`、`samples/bench-avplayer/...`、`scripts/bench.py`
- **接口**：11 §6
- **必须通过的测试**：产出对比表
- **验收**：—
- **规模**：M　**依赖**：M7-03

### M7-05 · 评估 UniFFI JNI bindgen
- **目标**：对比 JNA vs `uniffi-bindgen-kotlin-jni` 调用开销与稳定性
- **文件**：`docs/reports/uniffi-jni-eval.md`
- **接口**：—
- **必须通过的测试**：基准：`position()` 1e6 次耗时
- **验收**：决定是否切换
- **规模**：S　**依赖**：M3-10

### M7-06 · 变速：Sonic 移植
- **目标**：07 §4 TimeStretch（0.2）
- **文件**：`crates/ferro-engine-audio/src/sonic.rs`
- **接口**：`Sonic::new(rate, ch)`；`process`
- **必须通过的测试**：0.5×/2× 音高保持（基频误差 < 1%）；与 Media3 Sonic 输出对比
- **验收**：保留原版权头
- **规模**：M　**依赖**：M2-12

### M7-07 · NOTICE 与第三方许可打包
- **目标**：cargo-about + Gradle/SwiftPM 打包
- **文件**：`about.toml`、`scripts/gen-notice.sh`
- **接口**：—
- **必须通过的测试**：生成的 HTML 列出全部依赖与许可
- **验收**：—
- **规模**：S　**依赖**：M0-02

### M7-08 · 发布检查清单
- **目标**：版本号、CHANGELOG、签名、隐私清单、商标复核；**不执行发布**
- **文件**：`docs/RELEASING.md`
- **接口**：—
- **必须通过的测试**：人工审阅
- **验收**：发布需 维护者明确同意
- **规模**：S　**依赖**：M7-07


## M8 · 1.0 扩展
**退出标准**：按需求逐项立卡；以下为初始清单　**环境**：全部

### M8-01 · WebVTT 字幕
- **目标**：HLS SUBTITLES rendition + 侧载 .vtt → cue 事件
- **文件**：`crates/ferro-engine-hls/src/webvtt.rs`
- **接口**：`on_cues(Vec<Cue>)`
- **必须通过的测试**：W3C WebVTT 夹具
- **验收**：—
- **规模**：M　**依赖**：M6-13

### M8-02 · CEA-608/708 透传
- **目标**：从 H.264 SEI 提取 → 事件
- **文件**：`crates/ferro-engine-codec/src/sei.rs`
- **接口**：—
- **必须通过的测试**：夹具
- **验收**：—
- **规模**：M　**依赖**：M6-05

### M8-03 · iOS 画中画
- **目标**：`AVPictureInPictureController.ContentSource(sampleBufferDisplayLayer:playbackDelegate:)`（iOS 15）
- **文件**：`bindings/apple/Sources/FerroPlayer/PictureInPicture.swift`
- **接口**：—
- **必须通过的测试**：真机 PiP 播放/暂停/seek
- **验收**：—
- **规模**：M　**依赖**：M4-07

### M8-04 · HDR 透传验证
- **目标**：HDR10/HLG 元数据到 Surface/CVPixelBuffer
- **文件**：`crates/ferro-engine-render/src/hdr.rs`
- **接口**：—
- **必须通过的测试**：真机 HDR 显示
- **验收**：—
- **规模**：M　**依赖**：M4-06

### M8-05 · Metal 渲染路径
- **目标**：07 §3.2
- **文件**：`crates/ferro-engine-render/src/apple_metal.rs`
- **接口**：—
- **必须通过的测试**：帧号读回一致
- **验收**：—
- **规模**：M　**依赖**：M4-06

### M8-06 · Android tunneling（可选）
- **目标**：电视类设备
- **文件**：`crates/ferro-engine-codec-android/src/tunnel.rs`
- **接口**：—
- **必须通过的测试**：支持设备上播放
- **验收**：—
- **规模**：M　**依赖**：M3-03

### M8-07 · I-frame playlist 缩略图
- **目标**：`EXT-X-I-FRAME-STREAM-INF` → 缩略图 API
- **文件**：`crates/ferro-engine-hls/src/iframe.rs`
- **接口**：`thumbnail_at(t)`
- **必须通过的测试**：夹具
- **验收**：—
- **规模**：M　**依赖**：M6-10

### M8-08 · 可选 LGPL FFmpeg 插件（如获批）
- **目标**：仅设计文档；不进默认构建
- **文件**：`docs/spec/ffmpeg-plugin.md`
- **接口**：—
- **必须通过的测试**：人工审阅
- **验收**：需 维护者批准
- **规模**：S　**依赖**：—

### M8-09 · LL-HLS 评估
- **目标**：EXT-X-PART/PRELOAD-HINT spike
- **文件**：`docs/reports/llhls-spike.md`
- **接口**：—
- **必须通过的测试**：人工审阅
- **验收**：—
- **规模**：S　**依赖**：M6-11

### M8-11 · 无损剪切 export_clip
- **目标**：16 §12.5：MP3 帧边界、M4A 重封装、FLAC、WAV
- **文件**：`crates/ferro-engine-meta/src/export.rs`
- **接口**：`export_clip(source, range, dest) -> Result<ExportInfo>`
- **必须通过的测试**：剪切结果可被 ffprobe 正确识别；时长误差 ≤ 1 帧
- **验收**：不转码
- **规模**：M　**依赖**：M1-10,MA-01

### M8-10 · 响度扫描器与压缩音频 offload
- **目标**：`ebur128` 扫描缓存；Android AudioTrack offload 评估
- **文件**：`crates/ferro-engine-meta/src/scan.rs`、`docs/reports/offload-eval.md`
- **接口**：`LoudnessAnalyzer::analyze(source) -> Lufs`
- **必须通过的测试**：与 `ffmpeg ebur128` 误差 ≤ 0.1 LU
- **验收**：—
- **规模**：M　**依赖**：MA-12
