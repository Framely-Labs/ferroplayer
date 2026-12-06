# 17 · 朴素 Rust 风格指南（可读性优先）

> v0.3（2026-12-06 PST）。内核回到 Rust（见 00 §1.1）。维护者当初改用 C++ 的原因是**Rust 代码难读**，所以这份指南的目标是：写出来的 Rust 让只懂 Java/Kotlin/Swift/C++ 的人也能直接读懂。规则能自动检查的都放进 `tools/check.sh`（10 §6）；不能自动查的写进评审清单（§12）。本文件的摘要（`docs/agents/rust-style-short.md`，≤ 2k tokens）附在每张任务卡的提示词里（13 §0）。

## 1. 原则
1. **读起来像伪代码**：直白的 `struct` + `impl` + `match` + `for` 循环；一个函数只做一件事。
2. **不炫技**：没有 async、没有自定义宏、没有类型体操。用几行重复换掉一个抽象，通常值得。
3. **所有权简单**：公开 API 收发拥有所有权的值；需要共享时用 `Arc`；需要可变共享时用 `Arc<Mutex<_>>` 或者消息。
4. **错误显式**：可失败的函数返回 `Result<T, FerroError>`（解码路径 `DecodeError`），用 `?` 传递；库代码不 panic。
5. **安全**：`unsafe` 只在 FFI 模块里出现，每处都写 `// SAFETY:`。解析器全部是 safe Rust，并有 fuzz 目标。

## 2. rustfmt.toml（只用 stable 选项）
```toml
edition = "2024"
max_width = 100
newline_style = "Unix"
use_field_init_shorthand = true
use_try_shorthand = true
reorder_imports = true
reorder_modules = true
```
- 不用 nightly 专属选项（如 `imports_granularity`），保证 stable 工具链上的 `cargo fmt --check` 就能跑。

## 3. clippy.toml
```toml
msrv = "1.88"
too-many-lines-threshold = 60          # 函数 ≤ 60 行
too-many-arguments-threshold = 5       # 参数 ≤ 5，多了用配置结构体
cognitive-complexity-threshold = 20
excessive-nesting-threshold = 4        # 嵌套 ≤ 4 层
type-complexity-threshold = 150
allow-unwrap-in-tests = true
allow-expect-in-tests = true
allow-print-in-tests = true
disallowed-methods = [
  { path = "std::thread::spawn", reason = "用 std::thread::Builder::new().name(..).spawn(..)，线程必须有名字" },
  { path = "std::process::exit", reason = "库代码不得退出进程" },
]
disallowed-types = [
  { path = "std::sync::RwLock", reason = "只用 Mutex 或消息；RwLock 容易写出读者饿死与死锁" },
  { path = "std::cell::RefCell", reason = "运行时借用检查难读；改成显式所有权或 Mutex" },
]
```

## 4. Workspace lints（`Cargo.toml`）
```toml
[workspace.lints.rust]
unsafe_code = "deny"                   # FFI crate 在自己的 lib.rs 里 #![allow(unsafe_code)]，见 §8
unsafe_op_in_unsafe_fn = "deny"
missing_docs = "warn"                  # 公开项必须有 /// 文档
elided_lifetimes_in_paths = "warn"
unused_must_use = "deny"

[workspace.lints.clippy]
all = { level = "deny", priority = -1 }
# 可读性
too_many_lines = "deny"
too_many_arguments = "deny"
cognitive_complexity = "deny"
excessive_nesting = "deny"
type_complexity = "deny"
needless_lifetimes = "deny"
extra_unused_lifetimes = "deny"
redundant_closure_for_method_calls = "warn"
manual_let_else = "warn"
match_same_arms = "warn"
if_not_else = "warn"
similar_names = "warn"
# 不 panic
unwrap_used = "deny"
expect_used = "deny"
panic = "deny"
todo = "deny"
unimplemented = "deny"
indexing_slicing = "warn"              # 解析器 crate 提升为 deny（见 §7）
# 数值
cast_possible_truncation = "deny"
cast_sign_loss = "deny"
cast_possible_wrap = "deny"
# unsafe
undocumented_unsafe_blocks = "deny"
multiple_unsafe_ops_per_block = "deny"
# 输出
print_stdout = "deny"
print_stderr = "deny"
dbg_macro = "deny"
```
- 每个 crate 的 `Cargo.toml` 写 `[lints] workspace = true`。
- `#[allow(...)]` 必须写在最小作用域上，并带 `// 原因：…` 注释；`tools/check.sh` 里的 `check_rules.py` 拒绝没有原因的 allow，并拒绝 crate 级的 `#![allow(clippy::...)]`。

## 5. 语言子集
| 主题 | 允许 | 不允许 |
|---|---|---|
| 并发模型 | `std::thread`（用 `Builder` 命名）、`crossbeam-channel`、`std::sync::mpsc`、`Mutex`、`Atomic*`、`rtrb`（实时音频环） | `async`/`.await`、tokio/async-std/smol（cargo-deny `bans` 禁止）、`RwLock`、`RefCell` |
| 宏 | std 宏（`format!`、`write!`、`vec!`、`assert!` 等）、`log` 的 `debug!/info!/warn!/error!`；依赖库提供的 derive（`#[derive(Debug, Clone, PartialEq)]`、`thiserror::Error`、`uniffi::Record/Enum/Object`、`#[uniffi::export]`） | 自己写 `macro_rules!`、自己写过程宏 crate（`check_rules.py` 检查 `macro_rules!` 与 `proc-macro = true`） |
| 生命周期 | 函数内部的借用（编译器自动推断）；私有辅助函数参数 `&[u8]`、`&str` | 公开 API 上的显式生命周期参数（`pub fn f<'a>`、`pub struct S<'a>`）；返回借用的公开结构体。改为返回 `Vec<u8>`、`String`、`bytes::Bytes` 或 `Arc<T>` |
| 泛型与 trait | 命名边界 trait：`ByteSource`、`Demuxer`、`VideoDecoder`、`AudioDecoder`、`VideoSink`、`AudioSink`、`MediaClock`、`PlatformFactory`、`PlayerListener`、`AudioEffect`。平台实现在运行时选择 → `Box<dyn Trait>` / `Arc<dyn Trait>`；只有热路径确有必要时才写 `fn f<S: AudioSink>(...)` | 其他自定义泛型抽象；关联类型链、GAT、HRTB（`for<'a>`）、`impl Trait` 出现在公开返回值、trait 继承超过一层、为外部类型批量实现 trait（blanket impl）、`Any` 向下转型 |
| 错误 | `Result<T, FerroError>` / `Result<T, DecodeError>`；`thiserror` derive；`?` | `unwrap()`/`expect()`（测试除外）、`panic!`、`anyhow`（库代码）、`Box<dyn Error>` 作为公开错误类型 |
| 迭代 | `for` 循环；简单的 `iter().map().collect()`（≤ 3 个适配器） | 超过 3 个适配器的长链（拆成 `for` 循环或具名中间变量） |
| 数值 | `u64`/`i64` 微秒、纳秒、ticks；`checked_*`、`try_from` | `as` 截断转换（clippy 拦截）；浮点表示时间戳 |
| 模块 | 一个文件一个主题，≤ 500 行（`check_rules.py` 检查） | `mod.rs` 中堆实现；通配导入 `use foo::*`（测试的 `use super::*` 除外） |

## 6. 并发与线程
- 每个长期线程是一个具名结构体（如 `PlaybackThread`），持有 `JoinHandle`，`Drop` 时发停止消息并 `join`。线程名 ≤ 15 字符（`fp-playback`、`fp-loader`、`fp-events`）。
- 线程间只通过 `crossbeam_channel` 消息（命令、事件）通信；共享状态快照用 `Arc<Mutex<Snapshot>>`，临界区只做拷贝。
- **一次只持一把锁**；持锁时不调用回调、不发阻塞消息、不做 IO。
- 实时音频回调（AAudio data callback、AudioUnit render）里：不分配、不加锁、不打日志，只从 `rtrb` 环读样本。
- 每个线程归属在结构体的 `///` 注释里写清楚（"只在 fp-playback 线程调用"）。

## 7. 解析不可信数据
- 解析器（MP4、TS、m3u8、ID3/标签、LRC、ADTS、Ogg）只通过一个有界读取器 `ByteReader`（`ferro-engine-types`）读字节：`read_u8/u16_be/u32_be/u64_be/read_bytes(n)/sub(n)/skip(n)`，越界返回 `Err(FerroError::Malformed)`，不 panic。
- 解析器 crate 在 `lib.rs` 加 `#![deny(clippy::indexing_slicing, clippy::arithmetic_side_effects)]`：不直接下标、不裸算术，用 `checked_add/checked_mul`。
- 数量与长度先和上限比较再分配：单个 box ≤ 2^32、样本表条目 ≤ 2^24、m3u8 行 ≤ 64KB / 段数 ≤ 100k、ID3 帧 ≤ 16MB、封面 ≤ 10MB、LRC 行 ≤ 20k。
- **每张解析器卡交付一个 cargo-fuzz 目标**（`fuzz/fuzz_targets/<名字>.rs`，约 20 行，不计入卡的 3 文件上限），`tools/check.sh --fuzz <名字>` 跑 60 秒无崩溃才算完成。

## 8. unsafe 与 FFI
- 只有这些 crate/模块可以 `#![allow(unsafe_code)]`：`ferro-engine-codec-android`、`ferro-engine-codec-apple`、`ferro-engine-audio::{android, apple}`、`ferro-engine-render::{android, apple}`、`ferroplayer`（UniFFI 与手写 JNI/C 入口）。`check_rules.py` 拒绝其他位置出现 `unsafe`。
- 每个 `unsafe` 块上方写 `// SAFETY:`，说明：指针来源、有效期、谁拥有、线程要求。一个 unsafe 块只做一个不安全操作（clippy 强制）。
- 平台句柄包成 RAII 结构体（`Drop` 里释放），裸指针不出模块；对外只暴露 safe 方法。
- 所有 FFI 入口函数内部 `std::panic::catch_unwind`；`panic = "abort"` 仍保留为最后防线。
- `tools/check.sh --miri` 在纯 Rust crate 上跑 `cargo +nightly miri test`（只做为里程碑收尾的附加检查）；FFI crate 的桌面可测部分在 `--full` 时用 nightly `-Zsanitizer=address` 跑一次。

## 9. 命名
- 类型 `UpperCamelCase`，函数/变量/模块 `snake_case`，常量 `SCREAMING_SNAKE_CASE`（Rust 惯例，编译器警告）。
- 时间单位写进名字：`position_us`、`deadline_ns`、`timeout_ms`；ticks 带 timebase：`pts_ticks` + `timebase`。
- 布尔用 `is_/has_/should_` 开头；不用缩写，除行业通用词（`pts`、`dts`、`nal`、`sps`、`abr`、`hls`）。

## 10. 注释与文档
- 代码注释用英文。每个公开项写 `///`：做什么、单位、在哪个线程调用、错误情况；有不变量的地方写 `// Invariant:`。
- 引用规格时写编号：`// Spec: 04 §4 (edit list)`、`// ISO/IEC 14496-12 §8.6.6`。
- 不写"显而易见"的注释；注释解释**为什么**，代码说明**做什么**。

## 11. 测试
- 单元测试在同文件 `#[cfg(test)] mod tests`；跨模块测试在 `crates/<name>/tests/`。测试名是英文句子：`fn rejects_box_larger_than_parent()`。
- 一个测试只验证一个行为；用表驱动（`for (input, expected) in cases`）替代复制粘贴。
- 测试里允许 `unwrap()`/`expect()`；不允许 `sleep` 等真实时间——用 `FakeClock`。
- 任务卡列出的测试先由 维护者写好并提交，模型不得修改（13 §0）。

## 12. 本地闸门与评审（不用 CI）
| 规则 | 工具（都在 `tools/check.sh` 里） | 失败条件 |
|---|---|---|
| 格式 | `cargo fmt --check` | 任何差异 |
| lint（§3–§5） | `cargo clippy --workspace --all-targets -- -D warnings` | 任何警告 |
| 依赖与许可 | `cargo deny check licenses bans advisories sources`（禁 tokio/async-std/smol、GPL/LGPL/AGPL） | 违反 |
| 自定义宏、async、unsafe 位置、allow 理由、文件 ≤ 500 行、公开 API 显式生命周期 | `scripts/check_rules.py`（基于 `syn` 的小工具或源码扫描） | 违反 |
| 测试 | `cargo test -p <crate>`（`--full` 时 `--workspace`） | 失败 |
| fuzz | `cargo fuzz run <目标> -- -max_total_time=60` | 崩溃/超时/OOM |
| 评审清单（不能自动化） | PR 模板勾选：线程归属注释、`Arc` 使用理由、错误信息带数值、规格引用；并粘贴 `out/check-summary.md` | 评审者拒绝 |

## 13. 示例：一个符合本指南的函数
```rust
/// Reads one ISO-BMFF box header from `reader`.
///
/// Handles 64-bit `largesize` and `size == 0` ("extends to end of parent").
/// Errors: `FerroError::Malformed` if the header is truncated or the box is
/// larger than the remaining parent bytes.
/// Spec: 04 §2; ISO/IEC 14496-12 §4.2.
pub fn read_box_header(reader: &mut ByteReader) -> Result<BoxHeader, FerroError> {
    let start = reader.position();
    let size32 = reader.read_u32_be()?;
    let fourcc = FourCc(reader.read_u32_be()?);

    let size = match size32 {
        0 => reader.remaining_from(start),
        1 => reader.read_u64_be()?,
        n => u64::from(n),
    };

    let header_len = reader.position() - start;
    if size < header_len {
        return Err(FerroError::malformed(format!("box {fourcc}: size {size} < header {header_len}")));
    }
    if size > reader.remaining_from(start) {
        return Err(FerroError::malformed(format!("box {fourcc}: size {size} exceeds parent")));
    }
    Ok(BoxHeader { fourcc, size, header_len })
}
```

## 参考
1. Clippy lint 列表与配置项：https://rust-lang.github.io/rust-clippy/master/index.html ；https://doc.rust-lang.org/clippy/lint_configuration.html
2. Cargo `[lints]` 表：https://doc.rust-lang.org/cargo/reference/manifest.html#the-lints-section
3. rustfmt 配置（stable 选项）：https://rust-lang.github.io/rustfmt/
4. cargo-deny：https://embarkstudios.github.io/cargo-deny/
5. cargo-fuzz：https://rust-fuzz.github.io/book/cargo-fuzz.html ；Miri：https://github.com/rust-lang/miri
6. Rust API Guidelines：https://rust-lang.github.io/api-guidelines/
