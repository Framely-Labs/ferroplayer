# 10 · 绑定与构建：UniFFI、AAR、XCFramework/SwiftPM、本地闸门 tools/check.sh（不用 CI）、Linux 构建机内存限制

## 1. 绑定分层
```
Kotlin app ──► ferroplayer-android (Kotlin 壳: FerroPlayer.kt, PlayerView, 能力探测, AudioFocus)
                 ├─► uniffi 生成的 Kotlin (控制面: load/play/seek/listener...)  ──► libferroplayer.so
                 └─► 手写 JNI (io.ferroplayer.internal.NativeSurface: attach/detach Surface) ──► 同一个 .so
Swift app  ──► FerroPlayer (Swift 壳: FerroPlayer.swift, FerroPlayerView, AVAudioSession)
                 ├─► uniffi 生成的 Swift + FerroPlayerFFI.modulemap  ──► FerroPlayerFFI.xcframework (staticlib)
                 └─► C ABI: fp_attach_display_layer(player, void* layer)                ──► 同上
```
- **UniFFI 版本**：固定 0.33.x（2026-11-25 发布）[1]，用 proc-macro（`#[uniffi::export]`、`#[derive(uniffi::Record/Enum/Object)]`）而非 UDL；`uniffi-bindgen generate --library` 模式。
- Kotlin 生成代码默认依赖 JNA；0.33 新增实验性 `uniffi-bindgen-kotlin-jni`（性能更好）[1]——0.1 用默认 JNA 版，M7 评估切换（卡 M7-05）。
- 0.33 破坏性变化：模块名默认取 **library 名**，需在 `uniffi.toml` 显式设 `bindings.kotlin.package_name = "io.ferroplayer.ffi"`、Swift `module_name = "FerroPlayerFFI"`。
- 回调（listener）用 `#[uniffi::export(with_foreign)] trait PlayerListener`；Rust 侧在 `fp-events` 线程调用。
- 热路径不走 UniFFI：Surface 用 `jni` crate 0.21+ 手写 `Java_io_ferroplayer_internal_NativeSurface_attach(env, cls, playerHandle: jlong, surface: jobject)`；Apple 用 `extern "C"` 函数，Swift 通过 `Unmanaged.passUnretained(layer).toOpaque()` 传指针。
- 能力探测（06 §5）在 `Builder.build()` 中以 `Vec<CodecInfo>`（UniFFI Record 列表）一次性传入，不用 JSON（核心里不需要 JSON 解析）。

## 2. Cargo
```toml
# Cargo.toml (workspace)
[workspace]
members = ["crates/*", "tools/*"]
resolver = "3"
[workspace.package]
edition = "2024"
license = "Apache-2.0"          # 待批准，见 14
rust-version = "1.88"
[profile.release]
lto = "thin"
codegen-units = 16
opt-level = 3
strip = "debuginfo"
panic = "abort"                 # FFI 库：panic 不得跨 FFI 展开；UniFFI 导出函数内部 catch_unwind
[profile.dev]
debug = "line-tables-only"      # 显著降低链接内存
```
- `crates/ferroplayer/Cargo.toml`：`crate-type = ["cdylib", "staticlib", "lib"]`。
- `.cargo/config.toml`：Android 链接参数 `-C link-arg=-Wl,-z,max-page-size=16384`（16KB 页大小，Google Play 要求 [2]）；Linux 本地用 `-C link-arg=-fuse-ld=lld`（或 mold）。

## 3. Android 构建（在 Linux 构建机）
| 项 | 值 |
|---|---|
| NDK | r28+（默认 16KB 对齐）；`ANDROID_NDK_HOME` 指向 |
| 工具 | `cargo-ndk` 4.x |
| 命令 | `cargo ndk -t arm64-v8a -t armeabi-v7a -t x86_64 -P 28 -o bindings/android/ferroplayer/src/main/jniLibs build -p ferroplayer --release` |
| 绑定生成 | `cargo run -p uniffi-bindgen -- generate --library target/aarch64-linux-android/release/libferroplayer.so --language kotlin --out-dir bindings/android/ferroplayer/src/main/kotlin` |
| Gradle | AGP 8.x、Kotlin 2.x、`compileSdk 36`、`minSdk 28`；Gradle task `cargoBuild` 在 `preBuild` 前执行（可用 `-PskipCargo` 跳过） |
| 产物 | `ferroplayer-android-<ver>.aar`、`ferroplayer-ui-<ver>.aar`；`./gradlew publishToMavenLocal`（**Maven Central 发布需批准**） |
| Maven 坐标（提议） | `io.github.framely-labs:ferroplayer-android` 或独立域名 group（见 14） |
| 模拟器 | `x86_64` 系统镜像 API 28/30/34/35/36；`emulator -no-window -gpu swiftshader_indirect`（无界面，Linux 构建机上跑） |

## 4. Apple 构建（在 Mac）
```
cargo build -p ferroplayer --release --target aarch64-apple-ios
cargo build -p ferroplayer --release --target aarch64-apple-ios-sim
cargo build -p ferroplayer --release --target aarch64-apple-darwin          # macOS 测试
uniffi-bindgen generate --library target/aarch64-apple-ios/release/libferroplayer.a --language swift --out-dir bindings/apple/Sources/FerroPlayerFFIBindings
xcodebuild -create-xcframework \
  -library target/aarch64-apple-ios/release/libferroplayer.a     -headers bindings/apple/include \
  -library target/aarch64-apple-ios-sim/release/libferroplayer.a -headers bindings/apple/include \
  -library target/aarch64-apple-darwin/release/libferroplayer.a  -headers bindings/apple/include \
  -output artifacts/FerroPlayerFFI.xcframework
```
- `Package.swift`：`.binaryTarget(name: "FerroPlayerFFI", path: "artifacts/FerroPlayerFFI.xcframework")`（本地）；发布时 `url:` + `checksum:`（`swift package compute-checksum`）。`platforms: [.iOS(.v15), .macOS(.v12)]`。
- 链接 framework：`VideoToolbox, CoreMedia, CoreVideo, AudioToolbox, AVFoundation`。
- 附 `PrivacyInfo.xcprivacy`（无追踪、无数据收集；声明使用的 Required Reason API，如有）[3]。

## 5. Linux 构建机资源限制（必须）
Linux 构建机的内存与 GPU 任务共享，曾出现大型并行编译吃光内存的情况。所有在 Linux 构建机上的构建/测试命令**必须**经由仓库脚本 `scripts/capped-run.sh`：
```bash
#!/usr/bin/env bash
# scripts/capped-run.sh <cmd...>
export CARGO_BUILD_JOBS="${CARGO_BUILD_JOBS:-8}"
export CARGO_INCREMENTAL=1
export GRADLE_OPTS="-Dorg.gradle.workers.max=4 -Dorg.gradle.jvmargs=-Xmx6g"
exec systemd-run --user --scope --quiet \
  -p MemoryMax="${FP_MEM_MAX:-40G}" -p MemorySwapMax=0 \
  -p CPUQuota="${FP_CPU_QUOTA:-1600%}" \
  --unit="ferroplayer-$(date +%s)" "$@"
```
- 超过 `MemoryMax` 时只杀这一组进程，不触发系统 OOM。
- 模拟器单独一个 scope：`FP_MEM_MAX=12G`。
- 同时最多 1 个构建 scope + 1 个模拟器 scope（脚本用 `flock /tmp/ferroplayer-build.lock`）。
- 本地 LLM 推理占用 GPU 与内存；长时间 GPU 任务前需与该机器上的其他 GPU 任务协调。编译是 CPU 任务，但不与大型编码测试同时跑。

## 6. 本地闸门：`tools/check.sh`（不用任何 CI）
维护者2026-12-06 决定：**项目不使用 CI**——仓库里没有 `.github/workflows/`，不接任何托管或自建 runner、不用付费构建机或云 GPU。所有检查由仓库内的本地脚本完成：Linux 构建机（Linux、Android、模拟器；自动经 `scripts/capped-run.sh` 限内存与并发）和 Mac（Apple 构建、模拟器、真机）。**每张 Qwen 任务卡在开 draft PR 之前必须在本地通过 `tools/check.sh`，PR 描述里必须粘贴脚本生成的检查摘要 `out/check-summary.md`。**

```text
tools/check.sh [--card <id>] [-p <crate>...] [--fuzz <目标>...] [--miri] [--android] [--full] [--self-test]
tools/check-apple.sh [--card <id>] [--full]          # 只在 Mac 上运行
```
`tools/check.sh` 在 Linux 上检测到不在受限 scope 内时，会用 `scripts/capped-run.sh` 重新执行自己；按顺序执行，任一步失败即停止并在摘要中标红：

| 步骤 | 内容 | 默认 | 何时必跑 |
|---|---|---|---|
| 1 fmt | `cargo fmt --all --check`；ktlint、swift-format lint（改动的 Kotlin/Swift 文件） | ✅ | 每张卡 |
| 2 clippy | `cargo clippy -p <crate> --all-targets -- -D warnings`（17 §3–§4 的 lint 集；`--full` 时 `--workspace`） | ✅ | 每张卡 |
| 3 rules | `scripts/check_rules.py`：无自定义宏、无 async、unsafe 只在 FFI 模块且带 `// SAFETY:`、allow 带原因、文件 ≤ 500 行、公开 API 无显式生命周期（17 §5、§8） | ✅ | 每张卡 |
| 4 deny | `cargo deny check licenses bans advisories sources`（12 §2；bans 含 tokio/async-std/smol） | ✅ | 每张卡 |
| 5 build+test | `cargo build -p <crate>`、`cargo test -p <crate>`（`--full` 时 `--workspace`，含 testkit 仿真与语料对比） | ✅ | 每张卡 |
| 6 fuzz | 每个 `--fuzz` 目标 `cargo +nightly fuzz run <目标> -- -max_total_time=60`；`--full` 时全部目标各 10 分钟 | `--fuzz` | 解析器卡 |
| 7 miri / asan | `cargo +nightly miri test -p <纯 Rust crate>`；FFI crate 桌面可测部分 `RUSTFLAGS=-Zsanitizer=address` | `--miri` / `--full` | 卡片标注时、里程碑收尾 |
| 8 android | `cargo ndk` 三 ABI + `./gradlew :ferroplayer-android:assembleRelease`（workers 2）+ 16KB 对齐检查（`llvm-readelf -l` LOAD 段 0x4000）+ 模拟器 instrumented 冒烟（独立模拟器 scope） | `--android` | 改动 Android 绑定或 `*-android` crate 的卡 |

`tools/check-apple.sh`（Mac）：步骤 1–5（Apple 相关 crate）+ 三个 Apple target 构建 + XCFramework + `swift build` + `xcodebuild test`（iOS 模拟器）；`--full` 时 Xcode 的 Address/Thread Sanitizer 各跑一次。

摘要格式（脚本生成，原样贴进 PR 描述）：
```markdown
### tools/check.sh summary
- card: M1-04 · commit: 1a2b3c4 · host: Linux build box · 2026-12-06 14:05 PST
| step | result | time |
|---|---|---|
| fmt | ✅ | 1s |
| clippy (ferro-engine-demux) | ✅ | 38s |
| rules | ✅ | 2s |
| deny | ✅ | 4s |
| build+test (ferro-engine-demux: 41 passed) | ✅ | 52s |
| fuzz fuzz_mp4_box 60s | ✅ | 61s |
```
- 摘要只写机器类型（"Linux build box" / "Mac"），不写主机名、IP 或用户名。
- 全量检查（`tools/check.sh --full --android --miri` 与 `tools/check-apple.sh --full`）在每个里程碑结束和每次发版前手动跑；若要定时跑，需 维护者同意并与 该机器上的其他 GPU 任务协调时段。
- 真机测试（11 §6）由本地脚本在 Mac / 真机上跑，结果写进 PR 描述；贴 PR 评论属于对外动作，按规则获批或由 维护者操作。

## 7. 版本与产物命名
- 版本：`0.1.0-alpha.N` → `0.1.0`；Rust crate、AAR、SwiftPM tag 同号。
- 产物：`ferroplayer-android-0.1.0.aar`、`FerroPlayerFFI-0.1.0.xcframework.zip`、`ferro-probe-0.1.0-<target>.tar.gz`。

## 参考
1. UniFFI CHANGELOG：https://github.com/mozilla/uniffi-rs/blob/main/CHANGELOG.md
2. Android 16 KB page sizes：https://developer.android.com/guide/practices/page-sizes
3. Apple privacy manifest files：https://developer.apple.com/documentation/bundleresources/privacy-manifest-files
4. cargo-deny / cargo-fuzz：https://embarkstudios.github.io/cargo-deny/ ；https://rust-fuzz.github.io/book/cargo-fuzz.html
5. cargo-ndk：https://github.com/bbqsrc/cargo-ndk
