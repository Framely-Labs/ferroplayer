# FerroPlayer / Ferro Engine 架构评审与头脑风暴（Neon 方案）

- **日期**：2026-12-06
- **作者 / 模型**：Gemini 4 Neon（最高推理强度）
- **审阅基线**：`docs/spec/` 全套规格（`00-overview.md` 至 `17-rust-style-guide.md`，不含私有 `15` 号文档）；局部参考 `optional-reference/ferroplay-neon-design.md`（另一项目 `ferroplay` 的早期设计，凡借鉴处均明确标注并按 FerroPlayer 约束裁剪）
- **固定前提（本文尊重且不推翻）**：Rust 内核（Ferro Engine，不做 C++）、朴素 Rust 风格指南（`17-rust-style-guide.md`：无 async、无自定义宏、公开 API 无显式生命周期、线程 + channel、函数 ≤ 60 行、`unsafe` 仅限 FFI 模块）、无 CI（仅本地闸门 `tools/check.sh` / `tools/check-apple.sh`）、默认零 FFmpeg（H.264/HEVC/AAC 走平台硬解）、音乐与视频同为一等公民、任务卡由本地 35B Qwen 模型逐卡实现。

> **总体评价**：当前 v0.3 规格已经建立了非常扎实的产品边界和工程纪律——理性拒绝了“重写 FFmpeg / 堆砌 async / 盲目上 CI”，明确了帧精确、纯音频低功耗、可观测性、本地闸门与 35B 逐卡交付流程。真正会拖垮落地的不是愿景，而是**隐藏在底层边界里的 10 个硬伤**：它们会在 M2–M5 阶段集中爆发为编译循环、B 帧乱序画面倒跳、单线程阻塞导致的音频欠载、Android `Surface` / `AImageReader` 冲突以及 35B 模型反复返工。下文给出排序后的十大风险、一套可直接照着拆卡的替代架构、逐项对照、五大成熟播放器的架构教训、任务卡重组方案，以及待 Hangyu 拍板的决策清单。

---

## 1. 当前规格的十大风险或弱点

以下 10 项按**对正确性、可编译性、平台稳定性与 35B 可实现性的破坏程度**从高到低排序。

### 1. [P0] `VideoFrameHandle` 与 `GopCache` 破坏依赖倒置，且与 17 号风格指南冲突
- **证据**：`03-media-model.md §4`、`02-architecture.md §1–§2`、`09-seek-step.md §4.3`、`17-rust-style-guide.md §5 & §8`
- **风险与弱点**：
  1. `02-architecture.md §1–§2` 声明 `ferro-engine-types` 无平台依赖且 `#![forbid(unsafe_code)]`，`ferro-engine` 不依赖任何平台 crate；但 `03-media-model.md §4` 的 `VideoFrameHandle` 枚举直接嵌入了 Android `Weak<CodecInner>` 和 Apple 裸指针 `CVPixelBufferRef`（需要 `unsafe CFRelease`）。
  2. `09-seek-step.md §4.3` 的 `GopCache` 位于 `ferro-engine`，却直接持有 `CVPixelBufferRef` 与 `AHardwareBufferRef`；同时 `M5-06` 将 `GopCache` 定义为泛型 `GopCache<CachedImage>`，违背 `17-rust-style-guide.md §5`（禁止命名边界之外的自定义泛型）。
  3. `07-render-audio.md §1` 让 `VideoSink::present(frame, release_at_ns)` 消费 `VideoFrame`，在 Android 上需要调用 `AMediaCodec_releaseOutputBufferAtTime(codec, idx, ns)`，这意味着 `ferro-engine-render` 必须反过来依赖 `ferro-engine-codec-android` 的 `CodecInner`，破坏 `02-architecture.md §2` 的 DAG。而且 `17-rust-style-guide.md §5` 明确禁止 `Any` 向下转型，无法靠 `Box<dyn Any>` 偷渡。
- **具体修复**：
  - 将 `VideoFrameHandle` 改为 `ferro-engine-types` 中一个**命名 trait**（列入 `17 §5` 允许清单），暴露 `present_at(release_at_ns: Option<i64>)`、`discard()`、`is_reusable()`、`clone_for_cache()`、`byte_size()`、`to_cpu_image()`；`VideoFrame` 持有 `Box<dyn VideoFrameHandle>`，`GopCache` 也只存 `Box<dyn VideoFrameHandle>`。
  - 平台裸指针、`CodecGate`、`CVPixelBuffer` retain/release 与 `Drop` 守卫全部封装在垂直平台 crate（`ferro-engine-android` / `ferro-engine-apple`）内，零 `Any`、零跨层泄漏、`ferro-engine-types` 与 `ferro-engine` 保持 100% safe Rust。

### 2. [P0] VideoToolbox B 帧输出顺序假设错误 + `objc2` 35B 风险与双时钟冲突
- **证据**：`06-decode.md §1, §3.2–§3.3`、`07-render-audio.md §3.1`、`08-sync-clock.md §4.1 & §4.4`、`09-seek-step.md §2`、ticket `M4-02`, `M4-06`
- **风险与弱点**：
  1. **事实错误**：`06-decode.md §3.2` 认为传 `kVTDecodeFrame_EnableTemporalProcessing` 会让 `VTDecompressionSession` 按呈现顺序（PTS）回调输出。实际上 `EnableTemporalProcessing` 只是告知解码器将按时间序列持续解码，**VideoToolbox 在含 B 帧的 H.264/HEVC 码流上依然按解码顺序（DTS）触发输出回调**。而 `06 §1`、`08 §4.1`、`09 §2`、`M4-02` 全部假设 `dequeue()` 输出已按 PTS 单调递增——一旦播放真实 B 帧视频，会出现画面来回倒跳、exact seek 误判落点、`AVSampleBufferDisplayLayer` 乱序丢帧。
  2. **Flush 阻塞**：`06-decode.md §3.3` 在 `flush()` 时同步调用 `VTDecompressionSessionWaitForAsynchronousFrames`，在拖动 seek 或高码率 GOP 解码中会造成显著的同步等待阻塞。
  3. **双时钟打架与 `objc2` 摩擦**：`08-sync-clock.md §4.4` 以 2ms 阈值频繁重锚 `CMTimebase`，在蓝牙抖动或已入队 2–3 帧时极易造成 `AVSampleBufferDisplayLayer` 抖动丢帧；同时 `02-architecture.md §1` 用尚处 0.3.x 预稳定期、宏与内存安全签名复杂的 `objc2-*` 直接在 Rust 里写 Apple 媒体栈和 iOS 15/17 分支，对 35B Qwen 模型极易产出无法通过 clippy/借用检查的死循环。
- **具体修复**：
  - 在 `AppleVideoDecoder` 内置有界 `PtsReorderQueue`（纯 Rust 最小堆/有序小队列，深度取 SPS `max_num_reorder_frames` 或保守 4–6 帧，在 IDR/EOS/flush 时排空），向引擎严格保证输出按 PTS 单调递增。
  - `flush()` 改为原子递增 `generation`（回调内立即丢弃并 `CFRelease` 旧代 `CVPixelBuffer`）+ 清空 `PtsReorderQueue`，仅在重建/销毁 session 时调 `WaitForAsynchronousFrames`。
  - `CMTimebase` 重锚阈值放宽到 5ms，且暂停/seek/步进时明确设为 `rate = 0` + `DisplayImmediately`。
  - 借鉴 `ferroplay-neon-design.md §10.6`，在 `ferro-engine-apple` 内部用约 450 行可审计的 ARC Objective-C/C shim（`cc` 编译）封装 `VideoToolbox` / `AVSampleBufferDisplayLayer`（平滑封装 `@available(iOS 17, *)`） / `AudioConverter` / `AudioUnit`，Rust 侧只调清晰稳定的 `extern "C"`，音频实时回调仍保持纯 C/Rust 零 Obj-C。

### 3. [P0] 单 `fp-playback` 线程承担全部音视频解码、DSP 与控制，存在欠载与 ANR 风险
- **证据**：`02-architecture.md §3 & §4.4`、`03-media-model.md §5`、`06-decode.md §3.2`、`07-render-audio.md §2.1 & §2.3`、`16-audio-player.md §2, §10, §12.2`、`01-public-api.md §2.4 T1/T5`
- **风险与弱点**：
  1. `02-architecture.md §3` 把命令处理、状态机、视频喂入/同步/释放、音频解码、双路 crossfade、`rubato` 重采样（128 tap）、10 段 EQ/混响/限幅（`16 §12.2`）、Sonic 变速、AAudio 断开重开（`07 §2.3`）、VT `WaitForAsynchronousFrames`（≤100ms，`06 §3.2`）全塞进同一个 `fp-playback` 线程。
  2. 视频解码器在分辨率切换、Surface 失活重建或硬件错误恢复时常出现明显的同步阻塞；在此期间无人向仅 0.5s 容量的 `PcmRing`（`03 §5`）写入 PCM，直接引发音频卡顿或欠载。
  3. `07-render-audio.md §2.1` 要求 Android `surfaceDestroyed` 在主线程同步阻塞等待 `fp-playback` 确认 detach；若此时 `fp-playback` 正在批量解码 500ms 音频或重开 AAudio，UI 主线程就会掉帧甚至 ANR。
  4. 视频模式（≤10ms 节拍）与纯音乐低功耗模式（100–200ms 节拍、一次解 ≥500ms）挤在同一主循环里，导致状态分支高度耦合，35B 模型极难维护。
- **具体修复**：
  - 将单 `fp-playback` 拆分为职责彻底隔离的 3 个工作线程：`fp-control`（命令、状态机、队列、快照，**永不阻塞于解码或 IO**）、`fp-audio`（音频解码 + 全套 DSP + `PcmRing` 生产 + 音频流生命周期）、`fp-video`（**按需惰性启停**：纯音乐场景零视频线程、零唤醒；视频场景独占解码/同步/VSync/`Surface` 同步 detach）。

### 4. [P0] `AudioClock` 数学模型存在多处缺陷（累积帧基准、DSP 延迟、单调性与曲目时间混用）
- **证据**：`08-sync-clock.md §3 & §6`、`07-render-audio.md §2.3, §3.3 & §4`、`16-audio-player.md §3 & §12.2`、`17-rust-style-guide.md §5`
- **风险与弱点**：
  1. **seek/变速跳变 Bug**：`08-sync-clock.md §3` 的公式 `media_at_anchor_us = base_us + (F_k / sr) * 1e6 * ρ` 直接拿累计硬件呈现帧 `F_k` 乘以速率 `ρ`，未减去本次锚点基准帧 `F_base`。Android 的 `AAudioStream_requestFlush()` 与 `requestPause()` **都不会把 `AAudioStream_getTimestamp` 的 `framePosition` 归零**；首次 seek 或改变 `ρ` 时时钟会直接跳飞。
  2. **缺失 DSP 延迟**：`07-render-audio.md §4` 与 `16-audio-player.md §12.2` 分别引入了 `rubato`（`output_delay()`）、look-ahead limiter（1.5ms）与 Sonic（20–40ms），但 `08 §3` 公式完全未扣除 `dsp_latency_us`，导致音画存在固定偏差，且 gapless `on_item_transition`（`16 §3`）会比真实听到切歌提前触发。
  3. **单调性自相矛盾 + 浮点违规**：`08 §3` 要求 `now_us` 单调不减，而 `16 §3` 要求 gapless 切歌时 `position()` 归零到新曲目时间轴，二者混用同一个时间值必然冲突；同时公式用 `f64` 运算违背 `17 §5`（禁止浮点表示时间戳）。
  4. **暂停无淡出**：`08 §3` 暂停时直接 `AAudioStream_requestPause`，未做 5ms 淡出易产生爆音，且未处理 `requestPause` 的异步状态过渡。
- **具体修复**：
  - 使用 `i128` 整数定点增量公式：`base_media_us + ((F_k - F_base - Z) * 1_000_000 * rate_milli) / (sr * 1000) - dsp_latency_us`；每次 seek/变速/重开流均记录新 `(base_media_us, F_base)`。
  - 区分内部连续单调的 `PlaybackClockUs`（用于 A/V 同步与 `item_boundary` 判定）与对外展示的 `ItemPositionUs`（按当前 `ItemBoundary` 换算）。
  - 增加独立 `AudioTimestampFilter`（速率 ±5% 合理性检验 + 3 次连续跳变才接受 + 坏 HAL 回退）；pause 前在 RT 回调做 5ms 线性淡出。

### 5. [P1] Android 0.1 后退逐帧采用 `AImageReader` + EGL/GLES 合成，存在 BufferQueue 冲突、`AImage` 池耗尽与 35B 失控风险
- **证据**：`09-seek-step.md §4.3`、ticket `M5-08`, `M5-09`, `M5-11`
- **风险与弱点**：
  1. **BufferQueue 单生产者约束**：Android `ANativeWindow` 同一时刻只允许连接一个图形生产者（`MediaCodec` 或 `EGL`）。在运行时对同一宿主 `Surface` 在 `AMediaCodec` 和 `eglCreateWindowSurface` 之间反复切换，任何解绑顺序差错都会报 `EGL_BAD_ALLOC`，且许多中低端 OEM 的 `AMediaCodec_setOutputSurface` 在 `SurfaceView` 与 `AImageReader` 间切换存在驱动级崩溃。
  2. **`AHardwareBuffer` 悬空/覆写 Bug**：`09-seek-step.md §4.3` 在 `GopCache` 中只存 `AHardwareBufferRef` 而未说明 `AImage` 生命周期。按 Android NDK 语义，`AImage_getHardwareBuffer` 借用的是 `AImage` 的缓冲槽位——若调用 `AImage_delete`，槽位立刻归还给 `AImageReader` 并被 `MediaCodec` 覆写；若长期持有 32 个 `AImage` 不删，`maxImages = 35` 在低端机上极易分配失败或阻塞解码器。
  3. **阻塞 0.1 关键路径**：`M5-09` 企图让 35B 模型在单张 `M` 卡（≤300 行）内写出完整 unsafe EGL + GLES3 + `EGL_ANDROID_get_native_client_buffer` + `GL_TEXTURE_EXTERNAL_OES` + crop/rotation 合成器，且 `M5-11` 硬依赖 `M5-09`。同时 iOS 默认 96MB `GopCache` 在 3–4GB RAM 的 iPhone 上存在后台/前台 jetsam 风险。
- **具体修复**：
  - 0.1 将 `M5-08`/`M5-09` 移出主路径（延至 0.2/1.0 可选 `GlesStepSink`），Android 0.1 后退步进走「`PacketQueue` 压缩 GOP 后向保留 + 硬件快速 exact seek（API 34+ `BUFFER_FLAG_DECODE_ONLY` + 高 `operating-rate`）」，保证 100% 帧精确、兼容 HDR 与所有 OEM、且零 EGL 复杂度。
  - 未来若在 0.2/1.0 引入 Android GPU 帧缓存，应采用「EGL 永久持有宿主 Surface、`MediaCodec` 永久输出到 4 槽 `AImageReader`、即时 GPU blit 拷贝到私有 `GL_TEXTURE_2D` 缓存池并立刻 `AImage_delete`」的架构，彻底避免生产者抢占与池耗尽。
  - iOS 0.1 保留 `CVPixelBuffer` `GopCache`，但默认上限收紧为 `min(48 MiB, 16 frames)` 并在收到 `didReceiveMemoryWarning` 时立即清空。

### 6. [P1] FFI 混合拼接缺少安全句柄桥接、`panic = "abort"` 与 `catch_unwind` 自相矛盾、以及 MPL-2.0 口径偏差
- **证据**：`10-bindings-build.md §1–§2`、`17-rust-style-guide.md §8`、`12-licensing-compliance.md §2`、`00-overview.md §1`、`16-audio-player.md §1`、ticket `M3-10`, `M3-12`, `M4-07`, `MA-04`
- **风险与弱点**：
  1. **`panic = "abort"` 使 `catch_unwind` 完全失效**：`10-bindings-build.md §2` 在 `[profile.release]` 配置 `panic = "abort"`，同时 `10 §2` 与 `17 §8` 宣称在 FFI 入口用 `std::panic::catch_unwind` 兜底。在 Rust 中启用 `panic = "abort"` 后，`catch_unwind` 不会捕获任何 panic——哪怕 UniFFI 自己包了 `catch_unwind`，任何意外 panic 都会直接 `SIGABRT` 杀死宿主 App。
  2. **UniFFI 与手写 JNI/C 断层**：规格混用了 UniFFI + 4 处手写原生桥接（`NativeSurface`、`AudioTrackBridge`、`ContentUriSource/FdSource`、`fp_attach_display_layer`），但从未说明 Kotlin/Swift 如何从 UniFFI 生成的 `Player` 对象安全拿到 `playerHandle: jlong` / `void*` 传给手写 JNI/C。强行反射或访问 UniFFI 内部 `Pointer` 字段不仅在版本升级时破碎，还会在 `close()` 并发调用时触发 Use-After-Free。
  3. **合规表述偏差**：`00-overview.md §1` 写“默认零 copyleft”，但默认构建实际包含文件级弱 copyleft（MPL-2.0）的 `uniffi` 及 9 个 `symphonia-*` crate（`12 §2`、`MA-04`）。虽然 MPL-2.0 商用友好且不传染项目主体，但对外文档写成“零 copyleft”会在企业法务 SBOM 审计时被直接挑刺。
- **具体修复**：
  - `[profile.release]` 改为 `panic = "unwind"`，并在全部手写 JNI/C 入口显式 `catch_unwind` 映射为 `FerroError::Internal(9001)`（防止 UB 且不杀宿主 App）。
  - 在 `ferroplayer` 引入全局安全的 `PlayerRegistry`（`u64` 句柄 ID → `Weak<Player>`），UniFFI `Player` 只暴露 `native_handle_id() -> u64`，所有手写 JNI/C 原生函数均通过该 ID 安全 `upgrade()`，根除 UAF 与 UniFFI 内部耦合。
  - 将 `00-overview.md §1` 口径修正为“默认零 GPL/LGPL（仅含经审查、不修改源码的文件级 MPL-2.0 依赖）”，并将 `symphonia` 隔离到单独的 feature/crate 以便未来需要纯 Apache/MIT 裁剪时可一键关闭。

### 7. [P1] 音频/音乐管线三处结构性漏洞：`CodecConfig` 缺音频头、`Crossfader` 位置错误、Gapless 延迟硬编码
- **证据**：`03-media-model.md §2`、`02-architecture.md §4.4`、`16-audio-player.md §1–§4`、`07-render-audio.md §4`、ticket `MA-01`, `MA-02`, `MA-04`, `MA-10`, `MA-11`
- **风险与弱点**：
  1. **`CodecConfig` 无法初始化音乐解码器**：`03-media-model.md §2` 的 `CodecConfig` 仅有 `Avc`、`Hevc`、`Av1`、`AacAsc`、`None`，缺失 FLAC `STREAMINFO`、Vorbis 三段头（ID/Comment/Setup）、ALAC magic cookie、Opus `OpusHead` 与 WAV `PcmSpec`。`MA-04` 的 `SymphoniaAudioDecoder::new(fmt)` 根本拿不到初始化所需元数据。
  2. **跨采样率 Crossfade 变调/崩溃**：`02-architecture.md §4.4` 与 `16-audio-player.md §2` 将 `Crossfader` 置于 `Resampler` 之前。当专辑或队列中 44.1kHz 曲目与 48kHz/96kHz 曲目（或单声道与立体声）相邻交叉淡化时，两路 PCM 采样率不一致无法逐样本相加；即使只做 gapless 拼接，在边界粗暴重建 `rubato` 而不排空 `output_delay()` 尾样本也会产生可闻点击音。
  3. **Gapless 解码器延迟硬编码陷阱**：`16-audio-player.md §3` 对 MP3 写死 `+529` 样本，但 `symphonia` 自身对 LAME/Xing 的处理、Android OEM `AMediaCodec` AAC、Apple `AudioConverter` 对 priming sample 的默认行为互不相同，写死固定常数极易导致双重裁剪或少裁 529 样本，直接打穿 `11-testing.md §9` 的 0 样本误差验收。
- **具体修复**：
  - 补全 `CodecConfig` 音频变体（`FlacStreamInfo`、`VorbisHeaders`、`AlacCookie`、`OpusHead`、`PcmSpec`）。
  - 将 **per-track `Downmix + Resampler(src_rate → device_rate)` 前置到 `Splicer/Crossfader` 之前**，使拼接与混合永远工作在统一的设备输出格式（如 48kHz stereo `f32`）下，同采样率时自动零拷贝旁路，曲目结束时显式排空该轨 `Resampler` 尾延迟。
  - 在 `AudioDecoder` trait 增加 `decoder_delay_samples()` 与 `handles_encoder_delay()`，并在 `MA-04`/`M3-04`/`M4-04` 用正弦脉冲基准测试实测锁定每种解码器的延迟。

### 8. [P1] 阻塞 HTTP 无法取消、错误恢复缺少后向缓冲、以及 HLS 多轨时间轴与 Live 阈值漏洞
- **证据**：`01-public-api.md §2.4 T5`、`05-hls.md §4, §5, §7, §9, §10`、`06-decode.md §1 & §2.1`、`16-audio-player.md §10`、ticket `M2-04`, `M3-05`, `M6-01`, `M6-13`
- **风险与弱点**：
  1. **阻塞 `ureq` 违反 `release() ≤ 500ms` 承诺**：`05-hls.md §10` 采用同步阻塞的 `ureq` 且 `read_timeout_ms = 8000`，未设计取消机制。弱网下调用 `seek()` 或 `release()`（`01 §2.4 T5` 承诺 ≤ 500ms、`17 §6` 要求 `Drop` 时 `join`）会被卡住长达 8 秒。
  2. **解码器恢复无包可重喂**：`06-decode.md §1` 规定 `Recoverable`/`Fatal` 重建后“从当前位置前最近 sync sample 重新喂”，但 `M2-04` 的 `PacketQueue` 是读出即丢弃的普通 FIFO。在流媒体或无 Range 的 HTTP 源上，根本无法回溯重喂上一个关键帧。
  3. **后台 1×1 占位 `AImageReader` 与低功耗矛盾**：`06-decode.md §2.1` 用 1×1 占位 `AImageReader` 保持解码器存活，而 `01 §2` 和 `16 §10` 要求无输出时停止视频解码以省电；长时间锁屏保持硬件解码器空转会消耗电量并占用系统宝贵的 VPU 实例槽位。
  4. **HLS 独立音频轨飘移 & Live 缓冲阈值死锁**：`05-hls.md §5` 按各自媒体播放列表的 `EXTINF` 累加值 `seg_start[i]` 映射 PTS，独立音频 rendition 与视频轨若分段时长或 `EXTINF` 舍入不同，会产生百毫秒级音画漂移；此外 `05 §7` 把 VOD 的 `min_buffer = 15s` 与 ABR 升档门槛 `10s` 直接用于 Live（3×4s 窗口仅 12s 缓冲），导致 Live 长期无法升档。
- **具体修复**：
  - 在 `ferro-engine-io` 实现同步无 async 的 `CancellableHttpSource`（底层 `TcpStream` 设 250ms 读超时循环检查 `AtomicU64` generation + 取消时 `shutdown(Shutdown::Both)`，实现 < 5ms 取消）。
  - 为 `PacketQueue` 增加**压缩 GOP 后向缓冲**（保留读指针后至少 1 个完整 GOP / 默认 10–15s，受字节上限约束），同时支撑错误重建重喂、快速回退 seek 与前台恢复重同步。
  - 区分短时 Surface 切换（< 2s 旋转：停喂保活）与长时 detach/退后台（销毁视频解码器释放 VPU/内存，重绑后按 `AudioClock` 从关键帧追回）。
  - HLS 同一 `discontinuity_sequence` 下音视频共享单一 `DiscontinuityAnchor` 保留原始 PTS 差值；Live 启用按 `target_duration` 缩放的独立 `LoadControl` 与 ABR 门槛。

### 9. [P2] 16 个 Crate 过度碎片化 + 平台横向分散，叠加 0.1 范围膨胀与跨文档矛盾
- **证据**：`00-overview.md §4`、`01-public-api.md §2 & §2.1.1`、`02-architecture.md §1–§2`、`03-media-model.md §5`、`13-roadmap-tickets.md`、`16-audio-player.md §2 & §12`、`17-rust-style-guide.md §5–§6`
- **风险与弱点**：
  1. **16 个 crate 拖累 35B 实现**：`queue`、`clock`、`render` 各只有几百行却拆成独立 crate，反而把高度耦合的 Android/Apple `unsafe` 代码横向拆散在 4–5 个不同位置（`codec-android`、`audio::android`、`render::android`、`ferroplayer/jni_surface.rs`、`AudioTrackBridge.kt`），增加跨 crate 上下文切换与可见性胶水。
  2. **0.1 范围过度膨胀**：0.1 同时要交付双端视频硬解、8 种音乐格式、gapless、crossfade（`MA-11` 与 `00 §4` 归属打架）、10 段 EQ/虚拟环绕/限幅、系统 EQ 广播、5000 首批量扫描器、LRC 解析、睡眠定时、A-B 循环、Android GLES 缓存，甚至公开 API 已挂出 1.0 才做的 `export_clip`（`01 §2.1.1` vs `M8-11`）。
  3. **多处跨文档口径打架**：快照机制 `ArcSwap`（`01 §2.4`/`M2-10`）vs `Arc<Mutex<Snapshot>>`（`17 §6`）；锁库 `parking_lot`（`M2-04`）vs 仅 `std::sync::Mutex`（`17 §5`）；`PcmRing` 容量 0.5s（`03 §5`）vs 2s（`16 §2`）切换机制缺失；`EffectChain` 与 `TimeStretch` 顺序在 `02 §4.4` 与 `16 §12.2` 不一致；`MA-21` 与 `M8-10` 撞文件名 `crates/ferro-engine-meta/src/scan.rs`；`16` 号文档多处将章节号写错为 `01 §7`/`02 §7`，`12`/`13` 误将音乐文档编号写成 `15`。
- **具体修复**：
  - 合并精简为 **11 个生产 crate + 1 个 `testkit`（共 12 个，由原 16 个精简）**，并将平台 `unsafe` 代码垂直收拢到 `ferro-engine-android` 与 `ferro-engine-apple` 两个 crate。
  - 将 0.1 清晰切分为 **0.1-core**（视频 MP4 + 音乐核心播放/gapless/队列/ReplayGain/系统会话/低功耗）与 **0.1.5（`MA-ext`）**（EQ/FX、批量扫描、LRC、睡眠定时/A-B、系统 EQ 广播）；移除 0.1 公开 API 中未实现的 `export_clip`。
  - 统一工程基线：全库锁只用 `std::sync::Mutex`（遵守 `17 §5–§6`，快照临界区仅拷贝 `Arc<PlayerSnapshot>`，零 `parking_lot`/`arc-swap` 额外心智负担）；修复所有撞文件名与跨文档引用。

### 10. [P2] 13 号路线图存在核心骨架缺卡、M3 验证倒置、解析器漏 fuzz 及多张超纲大卡
- **证据**：`13-roadmap-tickets.md §0`, `M0-04`, `M1-03..06`, `M2-11..14`, `M3-02..13`, `M4-04..07`, `MA-23`, `M5-08..11`, `M6-10..13`, `AP-*`, `AI-*`、`17-rust-style-guide.md §7`
- **风险与弱点**：
  1. **关键组件漏卡**：M2 有 `VideoRenderer`（`M2-11`）和 `AudioRenderer`（`M2-12`），但**完全没有 `LoaderThread`（连接 `Demuxer` → `PacketQueue`）和主线程编排卡**；M1 漏掉 `17 §7` 强依赖的 `ByteReader` 卡；`M0-04` 漏列 `scripts/check_rules.py`。
  2. **M3 执行顺序死锁**：`M3-02/03/04/06/07/08` 均要求跑 Android instrumented 测试，但 Gradle 工程、UniFFI 生成与 `cargoBuild` 却排在 `M3-10` 和 `M3-13`，导致前面 6 张卡无法按卡内验收标准本地跑通。
  3. **大卡超纲 & 违规**：`M1-05`（全 `stsd` + Exp-Golomb SPS/VPS 解析）、`M4-04`（3 种格式 `AudioConverter`）、`M4-06`/`M4-07`（iOS 15/17 兼容 + Swift 壳）、`MA-23`（6 种 DSP + 无锁热切）、`M5-08`/`M5-09`（ImageReader + EGL/GLES）、`M6-10`/`M6-12`/`M6-13`（接口留空）远超 35B 模型 ≤300 行单卡极限；绝大多数解析器卡未列出 `17 §7` 强制要求的 fuzz target；`M2-14` 写“先用 `unimplemented`”，与 `17 §4`（`clippy::unimplemented = "deny"`）冲突。
  4. **开源/闭源任务混编**：29 张闭源消费级 App 卡（`AP`/`AI`）混在开源引擎路线图中，与 `14-open-questions.md Q15` 的仓库边界相悖。
- **具体修复**：
  - 补齐缺失骨架卡，将 Android 测试脚手架提前到 `M3-00`，拆解上述全部超纲大卡为 ≤250 行、具备独立 `tools/check.sh` 验收命令的原子卡，为每张解析器卡补齐 20 行 fuzz target，并将 `AP`/`AI` 整体剥离到私有 App 仓库（详案见 §5）。

---

## 2. Neon 提议的架构

本方案严格遵守 `17-rust-style-guide.md`：**无 async 运行时、无自定义宏、公开 API 全部返回拥有所有权的类型（共享用 `Arc`）、只使用有限命名 trait、函数 ≤ 60 行、所有核心 crate `#![forbid(unsafe_code)]`**。架构设计兼顾**视频硬解 + 帧精确**与**音乐播放一等公民 + 极低功耗**，并把每个模块切到适合 35B Qwen 单卡落地的清晰粒度。

### 2.1 Crate 布局与依赖方向

将原 16 个 crate（15 个生产 crate + 1 个 `testkit`）精简重组为 **11 个生产 crate + 1 个 `testkit`（共 12 个）**。借鉴 `ferroplay-neon-design.md §3.2` 的**垂直平台后端**思想（将所有 Android NDK 代码收拢进 `ferro-engine-android`，所有 Apple 媒体栈收拢进 `ferro-engine-apple`），既消除 `codec`/`audio`/`render` 跨 crate 互相窥探平台指针的问题，又把 `unsafe` 严格封锁在仅 3 个 crate 内：

```text
crates/
├─ ferro-engine-types/     # [#![forbid(unsafe_code)]] 时间、ByteReader、完整 CodecConfig、Packet/Frame、错误、11 个命名 trait
├─ ferro-engine-io/        # [#![forbid(unsafe_code)]] FileSource、MemorySource、FdSource(基于 File)、CancellableHttpSource、RangeCache
├─ ferro-engine-demux/     # [#![forbid(unsafe_code)], deny(indexing_slicing, arithmetic_side_effects)]
│                          #   probe、SampleIndex、mp4(mp4-atom+elst+fMP4+iTunSMPB)、audio(mp3/adts/symphonia)、bitstream、ts(0.2)
├─ ferro-engine-meta/      # [#![forbid(unsafe_code)]] lofty 标签/封面、ReplayGain/R128、probe_metadata、parse_lrc、MetadataScanner(0.1.5)
├─ ferro-engine-hls/       # [#![forbid(unsafe_code)], deny(indexing_slicing, arithmetic_side_effects)] (0.2) m3u8、ABR、AES-128、Live
├─ ferro-engine-audio/     # [#![forbid(unsafe_code)]] PcmRing(rtrb)、GaplessTrimmer、ReplayGain、Downmix、Resampler(rubato)、
│                          #   Splicer/Crossfader、Gain/Duck、EffectChain(0.1.5)、Sonic(0.2) —— 纯 Rust DSP，无任何平台 unsafe！
├─ ferro-engine-sw/        # [#![forbid(unsafe_code)]] feature 门控软解与桌面测试：symphonia 音频(MP3/FLAC/Vorbis/ALAC/可选AAC)、rav1d、cpal
├─ ferro-engine/           # [#![forbid(unsafe_code)]] 状态机、Queue、Clock/AudioTimestampFilter、SyncController、LoadControl、
│                          #   PacketQueue(含后向缓冲)、SeekCoordinator、GopCache、DecoderSupervisor、5 线程管线、Snapshot、Stats
├─ ferro-engine-android/   # [allow(unsafe_code)] AMediaCodec(V/A)、AndroidCodecFrame、ANativeWindow/AChoreographer、AAudio+AudioTrack、Caps/Quirks
├─ ferro-engine-apple/     # [allow(unsafe_code)] 薄 ARC Obj-C/C shim(~450 LOC) + Rust 封装：VT+PtsReorderQueue、AVSBDL、AudioConverter、AudioUnit、Caps
├─ ferroplayer/            # 公开 Rust Player API + PlayerRegistry(u64) + #[uniffi::export] + 极薄 ffi/{android_jni,apple_c}.rs
└─ ferro-engine-testkit/   # (dev/test) FakeClock、FakeDemuxer、FakeDecoders、RecordingSinks、Scenario DSL、帧号读回器
```

```mermaid
graph TD
  types["ferro-engine-types (safe)"]
  io["ferro-engine-io (safe)"] --> types
  demux["ferro-engine-demux (safe)"] --> types
  demux --> io
  meta["ferro-engine-meta (safe)"] --> types
  meta --> io
  hls["ferro-engine-hls (safe, 0.2)"] --> demux
  hls --> io
  audio["ferro-engine-audio (safe)"] --> types
  sw["ferro-engine-sw (safe, feature-gated)"] --> types
  sw --> audio
  engine["ferro-engine (safe)"] --> demux
  engine --> meta
  engine --> hls
  engine --> audio
  and["ferro-engine-android (unsafe FFI)"] --> types
  and --> audio
  app["ferro-engine-apple (unsafe FFI)"] --> types
  app --> audio
  api["ferroplayer (Public API + FFI)"] --> engine
  api --> sw
  api -. "cfg(android)" .-> and
  api -. "cfg(apple)" .-> app
  tk["ferro-engine-testkit"] --> engine
```

**关键依赖铁律**：
1. `ferro-engine` **永不依赖** `ferro-engine-android`、`ferro-engine-apple`、`ferro-engine-sw` 或 `uniffi`。
2. `ferro-engine-android` / `ferro-engine-apple` 仅依赖 `types` 与 `audio`（为了共享 `PcmRing` 的 `rtrb::Consumer<f32>` 类型），互不依赖，也不依赖 `ferro-engine`。
3. 整个工作区所有命名边界 trait 固定为 **11 个**（全部定义在 `ferro-engine-types`，满足 `17 §5`）：`ByteSource`、`Demuxer`、`VideoDecoder`、`AudioDecoder`、`VideoFrameHandle`、`VideoSink`、`AudioSink`、`MediaClock`、`AudioEffect`、`PlatformFactory`、`PlayerListener`。

### 2.2 线程模型（所有权、命令与事件流转）

保留 `17 §6` 的纯线程 + `crossbeam_channel` 纪律，但将原单 `fp-playback` 按阻塞域拆开，且让视频线程**惰性创建**（纯音频播放零视频线程）：

| 线程 | 数量 | 优先级 | 唯一所有权 | 阻塞与通信约束 |
|---|---|---|---|---|
| 调用方线程 | 任意 | — | 无（只读 `Arc<Mutex<PlayerSnapshot>>`） | 命令走有界 `crossbeam_channel`（cap 256）；seek/scrub 走独立 `Arc<Mutex<Option<PendingSeek>>>` latest-wins 槽位，不阻塞 |
| `fp-control` | 1 | Normal | `StateMachine`、`Queue`、`PlaybackGen`、`SeekCoordinator`、`LoadControl`、`TrackSelector`、`SleepTimer`、`Stats`、发布 `PlayerSnapshot` | **永不阻塞于 IO、解码器重建或音频重开**；协调各 worker 的 `gen` 切换与状态跃迁 |
| `fp-loader` | 1（0.2 HLS Live +1 `fp-hls-pl`） | Normal | `ByteSource`、`Demuxer`、下一曲预取器、`HlsSource`(0.2) | 写每轨 `PacketQueue`；达 `max_buffer` 时在 `Condvar` 休眠；`PlaybackGen` 变化时 5ms 内取消 HTTP |
| `fp-audio` | 1（有音轨时运行） | Android nice -10 / iOS userInitiated | `AudioDecoder`(A/B)、`AudioStreamSlot`(A/B)、`Splicer/Crossfader`、`EffectChain`、`Sonic`、`Gain`、`PcmRing` Producer、`AudioSink` 生命周期 | 视频态 10–20ms 节拍；纯音频态 **100–200ms 批量唤醒**（一次解 ≥500ms）；负责 AAudio/AudioUnit 断开重开与 60s 暂停关流 |
| `fp-video` | **0（纯音频）/ 1（有视频且已挂输出）** | Android nice -4 / iOS userInteractive | `VideoDecoder`、`PtsReorderQueue`(iOS)、`SyncController`、`VideoSink`/`VsyncPacer`、`GopCache`(iOS) | 与 `fp-audio` 彻底解耦；收到 `DetachSurface(oneshot)` 在 ≤50ms 内同步释放 `Surface` 并回执 |
| `fp-events` | 1 | Normal | `PlayerListener` 列表、节流器 | 有界 channel（cap 256）；`BufferingProgress`(≤4Hz) / `DroppedFrames` 可合并；`StateChanged`/`Error`/`SeekCompleted`/`ItemTransition` 永不丢弃 |
| OS 解码器回调 | 平台托管 | High | MediaCodec async looper / VT GCD queue | `try_send` 推入有界 channel（cap 64）+ 唤醒 `fp-video`，**零阻塞、零分配** |
| OS 音频 RT 线程 | 平台托管 | RT（SCHED_FIFO / Mach RT） | `PcmRing` Consumer（`rtrb`） | **硬实时铁律**：零分配、零锁、零日志、零 JNI/Obj-C；仅读 `rtrb` + 原子 `flush_epoch`/`volume`/时间戳快照 |

```mermaid
flowchart LR
  API["Caller Thread\n(Player API)"] -->|"Command + PendingSeek"| CTRL["fp-control\n(State / Queue / Gen / Snapshot)"]
  CTRL -->|"Load / Seek / Prefetch"| LDR["fp-loader\n(ByteSource + Demuxer)"]
  LDR -->|"Video PacketQueue\n(front + 1-GOP back-buf)"| VID["fp-video (lazy)\n(VDec + Sync + VSync + GopCache)"]
  LDR -->|"Audio PacketQueue\n(front + back-buf)"| AUD["fp-audio\n(ADec A/B + DSP + Splicer)"]
  AUD -->|"rtrb PcmRing (2s)"| RT["OS Audio RT\n(AAudio / AudioUnit)"]
  RT -. "Atomic HW Anchor" .-> CLK["Shared AudioClock\n(i128 fixed-point)"]
  CLK -. "now_playback_us()" .-> VID
  CLK -. "item_boundary check" .-> CTRL
  VID -->|"FrameRendered / EOS / Err"| CTRL
  AUD -->|"Underrun / Boundary / Err"| CTRL
  CTRL -->|"Events"| EVT["fp-events\n(Ordered Listener Dispatch)"]
```

**为什么这比单线程更容易让 35B 模型写对？** 每个线程对应一个 ≤300 行、职责完全内聚的模块（`control_thread.rs`、`loader_thread.rs`、`audio_thread.rs`、`video_thread.rs`、`event_thread.rs`），彼此只靠显式枚举消息和 `PlaybackGen(u64)` 对齐，不需要在一个巨大的 `do_work()` 里同时平衡 2ms 视频 VSync、200ms 音频批处理和 500ms Surface detach！

### 2.3 视频数据流（MP4 路径）

1. **合并读取与零拷贝切片**：`fp-loader` 经 `Mp4Demuxer` 按 chunk 合并读取（单次 `read_at` ≤ 1 MiB）到 `Bytes`，切分出带 `pts`/`dts`/`duration`/`sample_index`/`flags` 的 `Packet`（视频统一为长度前缀 AVCC/HVCC，不提前转 Annex-B），写入 `VideoPacketQueue`。
2. **双段缓冲队列**：`VideoPacketQueue` 内部为 `VecDeque<Packet>` + 三个下标（`tail`、`read`、`head`），同时受 `LoadControl` 的时长上限与字节上限（视频默认 32 MiB）约束。读出后保留 `read` 之前的压缩包至少 1 个完整 GOP（默认 10–15s，且总字节超限时优先淘汰 `tail`）。
3. **解码与重排**：
   - Android：`fp-video` 弹出 `Packet` → `AndroidVideoDecoder` 将长度前缀转为 Annex-B 并写入 `AMediaCodec` input buffer（此后即可 drop `Bytes`）→ async 回调通知输出 index → 包装为 `AndroidCodecFrame`（实现 `VideoFrameHandle`）。
   - Apple：`fp-video` 弹出 `Packet` → `AppleVideoDecoder` 用自定义 `CMBlockBufferCustomBlockSource` 零拷贝引用 `Bytes` 构造 `CMSampleBuffer` 喂给 `VTDecompressionSession` → 回调产出 `CVPixelBuffer` → 经过 **`PtsReorderQueue`** 按呈现顺序（PTS）排序 → 包装为 `AppleVideoFrame`（实现 `VideoFrameHandle`）。
4. **同步与呈递**：`fp-video` 对队首 `VideoFrame` 调 `SyncController::decide(frame.pts, clock.now_playback_us(now_ns), rate)`：
   - `Hold`：计算精准唤醒时刻 `min(due_ns - 2ms, 10ms)` 休眠（可被控制命令或新帧提前唤醒）。
   - `Present`：由 `VsyncPacer` 对齐最近 VSync，调用 `frame.handle.present_at(Some(release_ns))`。
   - `Drop`：调用 `frame.handle.discard()`，累计 `dropped_frames`。
   - `SkipToKeyframe`：直接快进 `VideoPacketQueue` 读指针到下一关键帧（不解码中间帧）。

### 2.4 音频数据流（视频伴音 vs 纯音乐 / 队列 / Gapless）

解决原规格中 `Crossfader` 与 `Resampler` 顺序颠倒以及 `PcmRing` 0.5s/2s 冲突的核心做法是：**两级管线 + 固定容量/动态水位 `PcmRing`**。

```mermaid
flowchart LR
  subgraph S1["Stage 1: Per-Track Slot A / Slot B (Source Format)"]
    QA["AudioPacketQueue A"] --> DA["AudioDecoder A\n(Symphonia / Platform)"] --> GA["GaplessTrimmer A"] --> RGA["ReplayGain A"] --> DMA["Downmix A"] --> RSA["Resampler A\n(src_sr -> dev_sr)"]
    QB["AudioPacketQueue B\n(Prefetch <=10s)"] --> DB["AudioDecoder B"] --> GB["GaplessTrimmer B"] --> RGB["ReplayGain B"] --> DMB["Downmix B"] --> RSB["Resampler B\n(src_sr -> dev_sr)"]
  end
  subgraph S2["Stage 2: Device Output Bus (Fixed dev_sr, Stereo f32)"]
    RSA --> SPL["Splicer / Crossfader\n(Device Format! 0.2 Crossfade)"]
    RSB --> SPL
    SPL --> FX["EffectChain (0.1.5)\n(EQ / BassBoost / Limiter)"]
    FX --> TS["Sonic TimeStretch (0.2)"]
    TS --> GN["MasterGain / Duck / 5ms Fade"]
    GN --> RING["PcmRing (rtrb, Fixed 2.0s Cap)\nVideo Fill=250ms / Music Fill=1.8s"]
    RING --> OUT["AudioSink RT Callback\n(AAudio / AudioUnit)"]
  end
```

1. **统一设备格式下拼接与混音**：Slot A 与 Slot B 各自在 Stage 1 内完成解码、首尾编码延迟裁剪（`GaplessTrimmer`）、曲目/专辑响度增益（`ReplayGain`）、多声道下混（ITU-R BS.775）以及重采样到设备原生采样率（同率同声道时零拷贝旁路）。因此进入 Stage 2 的两路 PCM **永远是相同的设备采样率与双声道 `f32`**，从根上消除 44.1kHz + 48kHz/96kHz 拼接/淡化的变调问题。
2. **Gapless 0 样本拼接与尾延迟排空**：
   - Slot A 收到 EOS 时，先排空 `AudioDecoder A` 残留帧，再向 `Resampler A` 喂入 `delay_frames` 个零并取走精确的 `output_delay()` 尾样本，使总输出样本数严格等于裁剪后的原始样本数。
   - 紧接着 `Splicer` 在不中断、不重开 `AudioSink` 的前提下直接接上已预解码 500ms 的 Slot B，并记录一条 `ItemBoundary { output_frame_pos: written_frames + stage2_latency_frames, item_index: next_idx, item_start_us }`。
   - 当 `AudioClock` 报告的硬件已呈现帧跨过 `output_frame_pos` 时，`fp-control` 发出 `on_item_transition(Reason::Auto)` 并更新 `SessionState`（锁屏与通知栏与耳朵听到的切歌完全同步）。
3. **单 Ring 动态水位兼顾视频低延迟与音乐低功耗**：
   - `PcmRing` 打开 `AudioSink` 时一次性分配 **2.0 秒容量**（48kHz stereo `f32` = 768,000 字节 ≈ 750 KiB，零运行时重分配）。
   - 视频播放时，`fp-audio` 将写入目标水位限制在 **250ms**（兼顾抗抖动与 seek/暂停响应），`AAudio` 用 `PERFORMANCE_MODE_NONE`；纯音频播放时，水位放开到 **1,800ms**，低于 **600ms** 才批量唤醒一次解码 ≥500ms，`AAudio` 用 `PERFORMANCE_MODE_POWER_SAVING`（iOS `preferredIOBufferDuration = 0.1s`），轻松满足 Rust CPU < 2%、唤醒 ≤ 10 次/秒（`00-overview.md §2 G8`）。
   - 暂停超过 `pause_release_output_after_ms`（默认 60s）时，`fp-audio` 自动关闭 `AudioSink` 并释放 Android WakeLock；恢复时重开流并在 < 150ms 内续播。
4. **音频 `CodecConfig` 完整化**：在 `ferro-engine-types` 中扩展 `CodecConfig`，覆盖 `AacAsc`、`FlacStreamInfo`、`VorbisHeaders { id, comment, setup }`、`AlacCookie`、`OpusHead { raw, pre_skip, output_gain_q78 }`、`PcmSpec`，让 `SymphoniaAudioDecoder` 与平台解码器都只靠 `AudioFormat` 即可完成初始化。

### 2.5 时钟与 A/V 同步

借鉴 `GStreamer` 的 `running_time` vs `stream_time` 区分以及 `ferroplay-neon-design.md §8.3` 的时间戳合理性中值滤波（改写为纯 `i128` 定点整数以完全遵守 `17 §5`）：

1. **双视图时间模型**：
   - `PlaybackClockUs`：驱动同步的单调连续微秒时钟（仅在 seek / stop / 换源时重置，在 gapless 跨曲目或 A-B 循环时不回跳）。
   - `ItemPositionUs`：面向公开 API `position()` 的曲目内时间，由 `PlaybackClockUs` 减去当前活跃 `ItemBoundary` 的基准偏移得到。
2. **精确无溢出的 `AudioClock` 数学（全整数 `i128`）**：
   - 每次 start / seek / rate 变更 / 流重开时，记录基准锚点 `(base_media_us, base_hw_frame, underrun_frames = 0, rate_milli)`（如 `1000` 表示 `1.0×`）。
   - 收到硬件时间戳 `(hw_frame, hw_mono_ns)` 后：
     ```rust
     // Spec: i128 intermediate, zero float drift, zero overflow
     let delta_frames = i128::from(hw_frame - base_hw_frame - underrun_frames);
     let media_delta_us = (delta_frames * 1_000_000 * i128::from(rate_milli))
         / (i128::from(device_sample_rate) * 1_000);
     let anchor_media_us = base_media_us + media_delta_us - i128::from(dsp_latency_us);
     // Extrapolate to mono_now_ns:
     let elapsed_ns = i128::from(mono_now_ns - anchor_mono_ns);
     let raw_now_us = anchor_media_us + (elapsed_ns * i128::from(rate_milli)) / 1_000_000;
     ```
   - `dsp_latency_us` 为 Stage 2 中 `EffectChain`（含 limiter look-ahead）+ `Sonic` 当前缓冲延迟之和（`Resampler` 延迟已计入 `ItemBoundary` 与首样本对齐）。
3. **`AudioTimestampFilter`（过滤 OEM 坏 HAL 与蓝牙抖动）**：
   - 维护 8 样本滑动窗，拒绝 `dt_ns <= 0`、`df < 0` 或隐含硬件采样率偏离标称 `device_sample_rate` 超过 ±5% 的样本。
   - 若新锚点与外推值偏差 > 5ms：标记 `suspicious`，连续 3 次同向偏离才接受为真实延迟变化（如切换蓝牙 A2DP / AirPods）；否则丢弃单次毛刺。
   - 正常抖动用整数误差收敛（每次更新最多修正 ±1,000 µs），稳态播放中保证 `PlaybackClockUs` 严格单调不减。
   - 若连续 > 1,000ms 无合法硬件时间戳（或命中 `UnreliableAudioTimestamp` quirk），自动退化为 `frames_written_to_sink - sink_buffer_frames - static_route_latency` 估算。
4. **主时钟切换与视频判定**：
   - 优先级：`AudioClock`（有音轨且已拿到首个有效锚点）> `SystemClock`（无音轨、起播前 200ms 超时、rate 超出 `[0.5, 2.0]`、或音频重开中）；支持注入 `FakeClock` / 外部 `Arc<dyn MediaClock>`（供测试与未来多轨扩展）。
   - `System → Audio` 切换偏差 ≤ 40ms 时在 500ms 内线性收敛；> 40ms 则直接重锚并发 `ClockResync`。
   - 视频帧判定（`SyncController::decide`）：
     - `early_us > 40_000`：`Hold`（不提前过早交给 SurfaceFlinger / AVSBDL）。
     - `-30_000 ≤ early_us ≤ 40_000`：`Present`（`-30..0ms` 立即呈现，`0..40ms` 对齐 VSync）。
     - `-500_000 < early_us < -30_000`：`Drop`（**例外**：seek 后首帧、或距上一渲染帧 > 500ms 绝不丢弃，保证画面不冻死）。
     - `early_us ≤ -500_000` 连续 ≥ 3 帧：`SkipToKeyframe`。

### 2.6 分平台解码器与渲染器抽象

#### Android（`ferro-engine-android`，`minSdk 28`）
- **解码器（`AMediaCodec` async + `quirks.rs`）**：
  - 使用 Kotlin 启动时一次性探测的 `Vec<CodecInfo>` 排序候选，调用 `AMediaCodec_createCodecByName`。
  - 静态编译的 `QUIRKS: &[DeviceQuirk]` 常量表（纯 Rust，无需 `build.rs` 复杂脚本），0.1 覆盖 `RequireCsdAfterFlush`、`DisableSetOutputSurface`、`DisableAdaptivePlayback`、`DisableCodecReuse`、`UnreliableAudioTimestamp`、`ForceAudioTrack`。
  - 支持 `FEATURE_AdaptivePlayback` 时预先配置 `MAX_WIDTH`/`MAX_HEIGHT`，供 0.2 HLS 无缝换档。
  - 经 `OnceLock + libc::dlsym` 按运行期 `android_get_device_api_level()` 优雅启用高版本能力：`AChoreographer_postFrameCallback64`（API 29）、`ANativeWindow_setFrameRate`（API 30）、`AMediaCodec_setOnFrameRenderedCallback`（API 33）、`AMEDIACODEC_BUFFER_FLAG_DECODE_ONLY`（API 34）。
  - 音频：AAC/HE-AAC 与 Opus 走 `AMediaCodec`（实测并声明 `decoder_delay_samples`）；MP3/FLAC/Vorbis/ALAC/WAV 默认走 `ferro-engine-sw`（`symphonia`）以保证跨端一致的 0 样本 gapless。
- **渲染器（`AndroidSurfaceSink` + `VsyncPacer`）**：
  - `ANativeWindow` 由 RAII `NativeWindowGuard` 持有（`acquire`/`release` 配对）。
  - 独立轻量的 `AChoreographer` looper 线程采样最近 10 帧 VSync 周期中位数，按 `release_ns = snapped_vsync - 0.8 * vsync_period` 计算提交给 `AMediaCodec_releaseOutputBufferAtTime`。
- **音频输出（直连 NDK `AAudio` + 薄 JNI `AudioTrack` 兜底）**：
  - **为什么不照搬 `ferroplay-neon-design.md` 的 Google Oboe C++ shim？** `ferroplay` 的 `minSdk` 是 26（需要 OpenSL ES），而 FerroPlayer 已定 `minSdk 28`（避开了 Android 8.0/8.1 的 AAudio 致命坑）。直连 NDK `AAudio` + `AudioTrack` JNI 兜底可保持 Android 侧 **100% 纯 Rust（零 C++ 子模块与 clang++ 编译成本）**，降低 35B 维护负担，并直接控制 `AAUDIO_PERFORMANCE_MODE_POWER_SAVING` 与 `AAUDIO_SESSION_ID_ALLOCATE`（系统 EQ）。
  - `AAudioStream_getTimestamp` 由 `fp-audio` 每 50ms 轮询一次（不进 RT 回调）；`ErrorDisconnected` 在回调里只置原子标志并唤醒 `fp-audio` 重开流；暂停前在 RT 回调执行 5ms 淡出再 `requestPause`。

#### iOS（`ferro-engine-apple`，`iOS 15+`）
- **为什么采用“~450 行薄 ARC Objective-C/C shim + Safe Rust”而非 `objc2-*`？**
  - 借鉴 `ferroplay-neon-design.md §10.6`：苹果的 `VideoToolbox`/`CoreMedia`/`CoreVideo`/`AudioToolbox` 本身就是纯 C API，而 `AVSampleBufferDisplayLayer`（含 iOS 15–16 `enqueue:` vs iOS 17+ `sampleBufferRenderer` 区分）、`CADisplayLink`、`AVAudioSession` 属于 Objective-C 运行时。`objc2-*` 0.3.x 生态尚在快速变动且对 35B Qwen 训练语料覆盖偏薄；一个 ~450 行、开启 `-fobjc-arc`、由 `cc` 编译的 Objective-C/C shim（`fp_apple_vt.m`、`fp_apple_display.m`、`fp_apple_audio.m`）接口极稳、可在 Xcode 中直接单步调试，且 35B 模型写标准 C/Obj-C 准确率远高于 `objc2` 宏体操。
- **视频解码（`AppleVideoDecoder`）**：
  - `VTDecompressionSession` 直接接收长度前缀 `avcC`/`hvcC`/`av1C`（`VTIsHardwareDecodeSupported` 门控 A17 Pro+ 硬解 AV1）；零拷贝 `CMBlockBuffer` 引用 `Bytes`；内置 **`PtsReorderQueue`** 保证 PTS 严格单调输出；`kVTDecodeFrame_DoNotOutputFrame` 加速 decode-only seek；`CanAcceptFormatDescription` 支持无缝 ABR。
- **视频渲染（`AppleLayerSink`）**：
  - `fp_apple_display.m` 内部通过 `@available(iOS 17.0, *)` 统一封装 `AVSampleBufferVideoRenderer` 与旧版 `AVSampleBufferDisplayLayer`。
  - 播放态 `CMTimebase` 绑定 `CMClockGetHostTimeClock()`，仅在偏差 > 5ms 时平滑重锚（避免 2ms 过敏感导致抖动）；暂停/seek/步进态设 `rate = 0` 并附 `kCMSampleAttachmentKey_DisplayImmediately`；`CADisplayLink` 提供 ProMotion 刷新率遥测与 `preferredFrameRateRange` 提示。
- **音频解码与输出（`AudioConverter` + `AudioUnit RemoteIO`）**：
  - `AudioConverter` 负责 AAC/HE-AAC/Opus（及可选 ALAC）；`AudioUnit RemoteIO` 的 `AURenderCallback` 直接指向一个纯 `extern "C"` Rust 函数（**零 Objective-C 消息发送、零 ARC、零分配**），从 `rtrb` 拉取 PCM 并原子记录 `(frames_rendered, mHostTime_ns)`；`AVAudioSession.outputLatency`（加经回环实测校准的 `ioBufferDuration`）由 Swift 壳在启动与路由变化时更新到 `AtomicU64`。

### 2.7 零拷贝缓冲与所有权 / 生命周期

核心思想是让**每个跨线程/跨 FFI 资源都封装为不可复制裸指针的 RAII 类型**，彻底用类型系统消除释放两次与 flush 后错释放：

```rust
// crates/ferro-engine-types/src/frame.rs (100% safe, zero platform types)
pub trait VideoFrameHandle: Send {
    /// None = immediate (pause/seek/step); Some(ns) = CLOCK_MONOTONIC / mach ns
    fn present_at(&mut self, release_at_ns: Option<i64>) -> Result<(), RenderError>;
    /// Explicit drop without rendering (idempotent; also called by Drop)
    fn discard(&mut self);
    fn is_reusable(&self) -> bool;
    fn clone_for_cache(&self) -> Option<Box<dyn VideoFrameHandle>>;
    fn byte_size(&self) -> usize;
    fn to_cpu_image(&self) -> Option<Arc<CpuImage>> { None }
}
```

| 资源 | 所有者 | 跨线程流向 | 零拷贝与释放不变量 |
|---|---|---|---|
| `Packet.data` (`Bytes`) | 引用计数切片 | `fp-loader` → `PacketQueue`（含后向缓冲）→ `fp-video`/`fp-audio` | 合并读入 1 MiB slab 后零拷贝切片；iOS 经 `Box<Bytes>` + `CMBlockBufferCustomBlockSource.FreeBlock` 零拷贝传给 VT；Android 转 Annex-B 写入 MediaCodec input 后释放 |
| Android 输出缓冲 | `AndroidCodecFrame`（实现 `VideoFrameHandle`） | 回调线程 → `fp-video` | 持有 `Arc<CodecGate>` + `(index, gen, released: bool)`。`flush()` 在调 `AMediaCodec_flush` **前**持短锁递增 `gate.gen`；`present_at`/`discard`/`Drop` 检查 `gen == gate.gen && !released` 后最多调一次 `releaseOutputBuffer*`——**严格保证恰好释放一次、旧代绝不释放** |
| Apple 像素缓冲 | `AppleVideoFrame`（实现 `VideoFrameHandle`） | VT 回调 → `PtsReorderQueue` → `fp-video` / `GopCache` | 内部 `CvPixelBufferGuard` 持有 `+1 retain`（`IOSurface` 零拷贝）；`Drop` 时 `CFRelease`；`clone_for_cache()` 调用 `CFRetain` 供 `GopCache` 复用；入队 `AVSBDL` 时由 `CMSampleBuffer` 再次 retain |
| `ANativeWindow` / `AVSBDL` | `VideoSink` | attach 线程 → `fp-video` | `ANativeWindow_acquire/release` 与 Obj-C strong ref 配对；`surfaceDestroyed` / `detach` 经 `DetachSurface(oneshot)` 同步等待 `fp-video` 确认（上限 500ms）后才返回，根除 `BufferQueue abandoned` 崩溃 |
| `PcmRing` | `rtrb::Producer` (`fp-audio`) / `Consumer` (`RT`) | 无锁 SPSC | 打开音频流时一次性分配 2.0s 容量；seek/flush 靠 `AtomicU64` `flush_epoch` 通知 RT 线程丢弃旧代数据并做 5ms 淡入，零重分配 |

### 2.8 Seek 与逐帧步进管线

1. **合并与内存快速路径**（借鉴 `ferroplay-neon-design.md §12.3` 的压缩后向缓冲命中优化，完全契合无 async 的朴素 Rust）：
   - 连续 `seek()` 写入 `PendingSeek` 槽位，旧 `SeekId` 记入 `superseded: Vec<SeekId>`，完成时一并回调 `on_seek_completed`（维持 `01 §2.4 T3`）。
   - `fp-control` 递增 `PlaybackGen` 后，先询问 `PacketQueue`：**目标 `[preceding_kf_pts, target_pts]` 是否已在前/后向缓冲内？**
     - **命中**：直接拨回 `PacketQueue.read_cursor` 到 `preceding_kf_pts` 并打上新 `PlaybackGen`，无需取消网络或重读磁盘（消除 IO 延迟，仅剩纯解码耗时）。
     - **未命中**：通知 `fp-loader` 取消当前 HTTP 请求并执行 `demuxer.seek(target, mode)`。
2. **Exact Seek 精确落点**：
   - Open GOP（HEVC CRA）：若 `SampleIndex` 标识为 CRA 且解码器未声明安全跳过 RASL，自动多退一个 sync sample。
   - 视频侧：`pkt.pts < target_frame_pts` 打上 `DECODE_ONLY`（Android API 34+ 透传 `BUFFER_FLAG_DECODE_ONLY`；Apple 仅在**不填 `GopCache` 时**加 `kVTDecodeFrame_DoNotOutputFrame`）。**正确性兜底永远在输出端**（经过 Apple `PtsReorderQueue` 之后）：丢弃 `frame.pts < target_frame_pts`，首个 `frame.pts == target_frame_pts`（按原始 `Timebase` 整数 `cmp_exact`！）立即 `present_at(None)`。
   - 音频侧：定位到 `target_pts - audio_preroll_us`（Opus 80ms、AAC/MP3 约 2 帧）开始解码，丢弃并按样本裁剪 `pts < target_pts` 的 PCM，再将首样本对齐到 `target_pts`。
3. **正反向逐帧步进与平台诚实分化**：
   - **前进 `step_forward(n)`（双端一致）**：自动暂停；`fp-video` 在暂停态预先解码最多 4 帧保留在 `pending` 队列中；`n == 1` 直接弹出并立即呈现（≤ 1 vsync），`n > 1` 丢弃前 `n - 1` 帧。
   - **后退 `step_backward(n)`**：
     - **iOS（0.1 即启用 `GopCache`）**：`GopCache` 缓存 `Box<dyn VideoFrameHandle>`（`IOSurface` 零拷贝 `CVPixelBuffer`），预算 `min(48 MiB, 16 frames)`（防 jetsam）。首次后退未命中时按 GOP 精确解码并调用 `clone_for_cache()` 填满缓存；后续连续后退 ≤ 1 vsync 命中。
     - **Android（0.1 稳健方案）**：**不切 `AImageReader`、不写 EGL/GLES 合成器**。利用 `PacketQueue` 压缩 GOP 后向缓冲（零 IO）+ `AMediaCodec` 热 `flush` + 高 `operating-rate` + `BUFFER_FLAG_DECODE_ONLY`（API 34+）/ 快速 `discard`，单步耗时为一次 GOP 硬解时间（对齐 `09-seek-step.md §6` 的 1080p 2s GOP exact seek p50 ≤ 300ms 目标），100% 帧精确、全 OEM 稳定、天然兼容 HDR。
     - **Android（0.2/1.0 可选 `GlesStepSink`）**：若需要 < 16ms 连续倒放/微调，提供显式启用的 `GlesVideoSink`（EGL 永久拥有宿主 Surface，解码器输出到 4 槽 `AImageReader` 后即时 GPU blit 拷贝到私有纹理缓存并释放 `AImage`）。
4. **Scrubbing**：保留 `scrub_mode`（拖动间隔 < 100ms 自动降级为 `ClosestKeyframe`，停顿 150ms 自动补一次 `Exact`），且在拖动中静音跳过音频解码。

### 2.9 HLS / ABR（以及 0.1 明确不做的边界）

- **0.1 明确不做**：`ferro-engine-hls`、MPEG-TS 解复用、ABR、Live 边缘追赶、HLS AES-128、ID3 timed metadata、LL-HLS、DASH。0.1 只保留 `CancellableHttpSource` 用于渐进式 HTTP MP4 与 HTTP 纯音频流。
- **0.2 HLS 关键设计修正**：
  1. **线程**：新增 1 个 `fp-hls-pl` 线程专责按 RFC 8216 §6.3.4 定时刷新 Media Playlist，`fp-loader` 专责拉取分片、流式 AES-128 解密与解复用。
  2. **音视频同轴 `DiscontinuityAnchor`**：同一 `discontinuity_sequence` 下，视频 variant 与独立音频 rendition（`EXT-X-MEDIA TYPE=AUDIO`）共享同一个时间戳基准锚点（保留原始 TS 90kHz PTS / fMP4 `tfdt` 相对差值），绝不各自按 `EXTINF` 累加漂移。
  3. **Live 专属 `LoadControl` 与 ABR 曲线**：当 playlist 无 `EXT-X-ENDLIST` 时，自动切换 Live 参数：`target_live_offset = 3 × TD`、`min_buffer = min(1.5 × TD, 6s)`、`max_buffer = 3 × TD`、`buffer_for_playback = 1.5 × TD`；ABR 升档缓冲门槛按 `min(2 × TD, 8s)` 缩放，保证 Live 可正常升档。
  4. **ABR + 能力门控 + 无缝切换**：先用 `PlatformCaps` 过滤超分辨率/不支持 codec 的 variant；段边界切档优先走 `FEATURE_AdaptivePlayback` / `CanAcceptFormatDescription` 原地复用，失败再 drain + 重建（显示面保持上一帧不黑屏）；连续失败的 variant 临时拉黑 60s。

### 2.10 错误恢复矩阵

| 故障场景 | 检测点 | 恢复动作（全自动，不轻易进入 `Error`） | 上报与退场 |
|---|---|---|---|
| 解码器瞬态/可恢复错误 | `onAsyncError` / VT `OSStatus` | `Transient`：原操作重试 3×10ms；`Recoverable` / iOS `-12903`：重建或 `flush` + 从 `PacketQueue` **压缩后向缓冲**回卷到最近 sync sample 重喂 | 发 `Warning::DecoderRecreated` |
| 解码器致命错误 / 卡死（>2s 无输出） | `DecoderSupervisor` | 销毁并重建（关闭 `adaptive-playback`/`low-latency` 降级保守参数），最多 3 次/30s；仍失败则切换下一个候选解码器（备选 HW → 可选 SW） | 全部耗尽 → `Error::DecoderFailed(4003)` |
| 缓冲耗尽（Underrun） | 音频 RT / `fp-video` | RT 回调将末尾 64 样本平滑淡出到 0（防爆音）；`AudioClock` 保持外推最多 150ms；超时仍无数据则转 `Buffering` 直至达到 `buffer_for_playback_after_rebuffer` | 状态变化 `Ready → Buffering → Ready` |
| HTTP 超时 / 5xx / 断网 | `CancellableHttpSource` | Full-jitter 指数退避（0.5s/1s/2s），最多 3 次；宿主通知 `on_network_changed(Online)` 时立刻唤醒退避；seek/stop 5ms 内中断；HLS Live 404/耗尽跳过该段 | VOD 耗尽 → `Error(recoverable=true)`；Live 跳段 → `Warning::SegmentSkipped` |
| Surface 丢失 / 进后台 | Android `surfaceDestroyed` / iOS `didEnterBackground` | **Android**：`surfaceDestroyed` 同步等 `fp-video` detach（≤500ms），2s 内视为旋转停喂保活，超 2s 销毁视频解码器释放 VPU/省电，音频继续；重绑后按 `AudioClock` 从关键帧追回。<br>**iOS**：退后台主动销毁 VT session 并清空 `CVPixelBuffer` 与 `GopCache`（防 jetsam），前台返回无缝重建追帧 | 无报错，视频自动无缝恢复 |
| 音频路由变化 / 打断 / 服务重置 | Android `AAUDIO_ERROR_DISCONNECTED` / iOS `AVAudioSession` 通知 | RT 置位唤醒 `fp-audio`（绝不在回调重开）→ 关闭旧流、按新设备采样率重开流并重配 `Resampler`、`AudioClock` 以当前媒体时间重锚；拔耳机/失去永久焦点自动 pause；短暂打断后按策略恢复；iOS `mediaServicesWereReset` 重建 `AudioUnit` + `VT` | `Warning::AudioDeviceChanged` + `on_output_route_changed` |

### 2.11 Rust / Kotlin / Swift API 与 FFI 路线选择

**明确立场**：0.1 采用 **「混合路线：UniFFI 负责控制/查询/事件面 + `PlayerHandleId(u64)` 全局安全注册表 + 极薄手写 JNI/C 原生句柄层（总计 < 200 行）」**，并开启 `[profile.release] panic = "unwind"`。

**为什么不照搬 `ferroplay-neon-design.md` 放弃 UniFFI？**
1. **API 规模与 35B 实现者现实**：`ferroplay` 是纯视频流播放器，控制面结构较少；而 FerroPlayer 是**视频 + 音乐一等公民**引擎，公开面包含 `MediaMetadata`、`Artwork`、`QueueSnapshot`、`SessionState`、`ReplayGainInfo`、`EffectChainConfig`、`PlaybackStats`、`TrackInfo` 与 18 个回调方法。若全部手写 C99 结构体 + 释放函数 + 手写 JNI 序列化 + 手写 Swift 指针包装，等于凭空制造 2,000+ 行极易内存泄漏和 ABI 错位的胶水代码——在**无 CI + 本地 35B Qwen 逐卡实现**的条件下，风险远大于收益。
2. **契合 17 号风格指南**：`17-rust-style-guide.md §5` 已明确允许 `#[derive(uniffi::Record/Enum/Object)]` 与 `#[uniffi::export]`；所有公开类型天然无显式生命周期、返回拥有所有权的值，与 UniFFI 语义天作之合。
3. **补齐安全断层**：通过 `Player::native_handle_id(&self) -> u64` 查 `LazyLock<Mutex<HashMap<u64, Weak<Player>>>>`，手写原生层只做 3 件极窄的事：
   - Android JNI（`ffi/android_jni.rs`，~120 行）：`attachSurface(id, Surface?)`、`openContentFd(id, fd, len)`、`AudioTrackBridge`。
   - Apple C ABI（`ffi/apple_c.rs`，~60 行）：`fp_attach_display_layer(uint64_t id, void* layer)`。
   - **数据面零 UniFFI / 零 JNI**：像素、压缩包、PCM 100% 留在原生侧；仅低频控制和快照走 UniFFI。
4. **Rust 专属高级回调不进 UniFFI**：`MediaSource::Custom(Arc<dyn ByteSource>)` 与 `VideoOutput::Callback(Arc<dyn FrameCallback>)` 仅暴露给 Rust 侧（测试与桌面工具），避免经 JNA 高频回调拷贝字节。
5. **长期退路清晰**：因为 `ferro-engine` 零依赖 `uniffi`，M7 可无缝评估切换 `uniffi-bindgen-kotlin-jni`（去掉 JNA），且 1.0 后若企业客户要求 100% 零 MPL-2.0 的纯 C ABI，可平行新增 `ferroplayer-capi` crate 而不改动核心一行代码。
6. **Panic 安全**：`[profile.release]` 使用 `panic = "unwind"`，手写 JNI/C 入口外层统一 `std::panic::catch_unwind` 转 `FerroError::Internal(9001)`，确保 Rust 内部 bug 不会 `abort` 崩溃宿主 App。

### 2.12 可测试性（无 CI、本地闸门）

在“无 CI、全靠 `tools/check.sh`（Linux ZERO）+ `tools/check-apple.sh`（Mac）”的约束下，**把 80% 的正确性验证压到可在 Linux 上秒级确定性运行的无头仿真层**是成败关键：

1. **确定性仿真引擎（`ferro-engine-testkit`，Linux < 60s）**：
   - `FakeClock`、`FakeByteSource`（可注入延迟、断网、不支持 Range）、`FakeVideoDecoder`（可配置解码耗时、B 帧乱序输出、`WouldBlock`、三类错误注入，并**断言每个输出缓冲恰好释放一次且 flush 后旧代零释放**）、`FakeAudioDecoder`（可配 `decoder_delay_samples`）、`RecordingVideoSink`、`RecordingAudioSink`（可注入时钟抖动、40ms 蓝牙跳变、欠载、断开）。
   - 覆盖场景：A/V 同步收敛、解码慢 30% 丢帧率、异常音频锚点拒绝、100 次连续 seek 合并、B 帧 + Open GOP + edit list exact seek、gapless 0 样本无缝校验（无损逐样本比对 `ffmpeg`、有损边界点击能量 < -60 dBFS）、跨采样率拼接、队列增删移重算预取、纯音频低唤醒率（≤ 10 次/秒）。
2. **解析器每卡必带 Fuzz（`tools/check.sh --fuzz`）**：
   - 拆分为细粒度目标：`fuzz_mp4_box`、`fuzz_mp4_stsd`、`fuzz_mp4_stbl`、`fuzz_mp4_fragment`、`fuzz_mp3`、`fuzz_adts`、`fuzz_ogg_flac`、`fuzz_meta_tags`、`fuzz_lrc`、`fuzz_hls_m3u8`（0.2）、`fuzz_mpeg_ts`（0.2）。解析器卡 60 秒无崩溃/OOM 才过关；里程碑收尾 `--full` 每目标跑 10 分钟。
3. **Android 双阶段本地测试（解开 M3 先有鸡还是先有蛋）**：
   - **阶段 A（原生 `adb` 测试二进制，M3-01 起即可跑）**：`cargo ndk` 编译 Rust 测试二进制，`adb push` 到 ZERO 模拟器（12G 独立 scope）直接测试 `AMediaCodec` 与 `AAudio`，无需等 Kotlin/Gradle。
   - **阶段 B（Gradle Instrumented APK）**：覆盖 `SurfaceView`/`TextureView` 旋转 detach、AudioFocus、`MediaSession`、`content://` `FdSource` 与 1000 次随机 exact seek 帧号色块 Y 平面读回。
4. **Mac 本地闸门（`tools/check-apple.sh`）**：
   - 先在 macOS 宿主直接跑 `cargo test -p ferro-engine-apple`（验证真实 `VideoToolbox` + `PtsReorderQueue` B 帧码流、`AudioConverter`、`AudioUnit DefaultOutput`），再编译 XCFramework 跑 iOS 模拟器 `XCTest`；真机验收脚本 `scripts/ios-device-test.sh` 负责 USB 直连 iPhone 跑 240fps 同步测量、退后台 `-12903` 恢复与 30 分钟锁屏耗电。
5. **Miri / Sanitizer 与资源护栏**：
   - 里程碑收尾 `tools/check.sh --miri` 检查 `types`、`audio`（`rtrb`/DSP）、`demux`、`engine` 纯 Rust 逻辑；Apple/Linux FFI 在 `--full` 时跑 ASan/TSan；ZERO 上所有命令强制经 `scripts/capped-run.sh`（`40G` 构建 / `12G` 模拟器 + `flock`）。

---

## 3. 对照表

| 当前规格 | Neon 提议 | 理由 |
|---|---|---|
| **Crate 布局**：16 个 crate（15 个生产 + 1 个 `testkit`）；Android/Apple `unsafe` 代码横向分散在 `codec-*`、`audio`、`render`、`ferroplayer`（`02 §1–§2`） | 精简为 **11 个生产 crate + 1 个 `testkit`（共 12 个）**；平台 `unsafe` 垂直收拢进 `ferro-engine-android` 与 `ferro-engine-apple`；`ferro-engine-audio` 成为 100% safe DSP crate | 减少跨 crate 胶水与 35B 上下文负担；根除 `render` 访问 `codec` 内部结构的循环依赖；`unsafe` 审计面最小化 |
| **线程模型**：单 `fp-playback` 线程兼管控制、视频、音频、DSP、重开流与 GLES（`02 §3`） | 拆为 `fp-control` + `fp-loader` + `fp-audio` + **惰性 `fp-video`**（纯音频 0 视频线程）+ `fp-events` | 视频重建/flush 不再饿死音频；`surfaceDestroyed` 不受音频批处理阻塞防 ANR；纯音频真正零视频唤醒 |
| **视频帧句柄**：`VideoFrameHandle` enum 直接含 Android `Weak<CodecInner>` 与 Apple `CVPixelBufferRef`（`03 §4`）；`GopCache` 泛型含平台类型（`09 §4.3`, `M5-06`） | 改为 `ferro-engine-types` 中命名 trait `VideoFrameHandle`（`Box<dyn VideoFrameHandle>`），`GopCache` 同用 trait 对象 | 修复无法按依赖图编译的硬伤；遵守 `17 §5`（禁 `Any`、禁泛滥泛型）；`types`/`engine` 保持 `#![forbid(unsafe_code)]` |
| **FFI 路线与 Panic**：UniFFI + 4 处手写 JNI/C（缺句柄传递契约）+ `panic = "abort"` 与 `catch_unwind` 并存（`10 §1–§2`, `17 §8`） | **保留 UniFFI 控制面** + 新增 `PlayerHandleId(u64)` 安全注册表桥接极薄 JNI/C 原生句柄 + 改 `panic = "unwind"` 与 FFI 边界 `catch_unwind` | 兼顾 35B 实现大量音乐/视频结构体的开发效率与句柄安全性（零 UAF）；让 `catch_unwind` 真正生效、不崩溃宿主 App |
| **Apple 后端实现**：全 Rust `objc2-*` 0.3.x 绑定（`02 §1`） | `ferro-engine-apple` 内置 ~450 行薄 ARC Obj-C/C shim（`cc` 编译）+ Safe Rust 封装；音频 RT 回调仍为纯 `extern "C"` Rust | 避开 `objc2-*` 0.3.x 预稳定变动与 35B 宏写法踩坑；原生 `@available(iOS 17, *)` 优雅兼容 iOS 15–17+ |
| **Apple VT B 帧输出**：假设 `EnableTemporalProcessing` 按 PTS 输出；`flush()` 同步 `WaitForAsynchronousFrames`（`06 §3.2–§3.3`） | `AppleVideoDecoder` 内置 **`PtsReorderQueue`**；`flush()` 用原子 `generation` 丢弃旧帧，仅销毁/重建时等待 | 修复 B 帧视频画面倒跳与 exact seek 错帧的 P0 事实错误；消除 seek/scrub 时 VT 同步等待卡顿 |
| **Android 音频输出**：直连 NDK `AAudio` + 薄 JNI `AudioTrack` 兜底（`07 §2.3`） | **保持不变**（不引入 Google Oboe C++ shim），补充 `quirks.rs` 黑名单与暂停前 5ms RT 淡出 | `minSdk 28` 已避开 Android 8.0/8.1 AAudio 严重问题；保持 Android 侧零 C++ 依赖更利于 35B 维护 |
| **时钟与同步**：`AudioClock` 浮点累积帧公式未减 `F_0` 与 DSP 延迟；单调时钟与曲目位置混用（`08 §3`） | `i128` 定点增量公式 + 扣除 `dsp_latency_us` + `AudioTimestampFilter` + 拆分 `PlaybackClockUs` 与 `ItemPositionUs` | 修复首次 seek/变速时钟跳飞与 gapless 切歌时间错位；遵守 `17 §5` 禁浮点时间戳规则 |
| **音频 DSP 链与 `PcmRing`**：`Crossfader` 在 `Resampler` 前（`02 §4.4`）；`PcmRing` 0.5s vs 2s 冲突（`03 §5`, `16 §2`） | Stage 1 **per-track `Downmix + Resampler` 前置**，Stage 2 统一设备格式下 `Splicer/Crossfader → EffectChain → Sonic → Gain`；固定 2s `PcmRing` + 动态填充水位 | 消除跨采样率拼接/淡化变调与爆音；视频与纯音频混排队列切换零重分配、兼顾低延迟与低功耗 |
| **音频 `CodecConfig` 与 Gapless**：`CodecConfig` 缺 FLAC/Vorbis/ALAC/Opus/WAV 变体（`03 §2`）；MP3 硬编码 `+529`（`16 §3`） | 补全全部音频 `CodecConfig` 变体；`AudioDecoder` trait 显式报告 `decoder_delay_samples()` / `handles_encoder_delay()` 并以冲激测试校准 | 解除 `MA-04` 无法初始化的阻塞；避免 `symphonia`/MediaCodec/`AudioConverter` 间双重或漏裁样本 |
| **后退逐帧与 `GopCache`**：0.1 在 Android 做 `AImageReader` + EGL/GLES 合成且仅存 `AHardwareBufferRef`（`09 §4.3`, `M5-08/09`）；iOS 默认 96MB | 0.1 Android 走**压缩 GOP 后向缓冲 + 快速硬解 exact seek**，GLES 帧缓存延至 0.2/1.0（永久 EGL 持有 Surface + GPU 纹理拷贝）；iOS `GopCache` 收紧至 `min(48MB, 16 frames)` | 消除 BufferQueue 生产者冲突、`AImage` 槽位覆写与 35B 写 unsafe EGL 的高失败率；防 iOS jetsam |
| **HTTP IO 与错误恢复**：阻塞 `ureq` 8s 超时无取消（`05 §10`）；FIFO `PacketQueue` 无后向缓冲（`M2-04`）；1×1 占位面长保活（`06 §2.1`） | `CancellableHttpSource`（250ms 切片 + `shutdown`，零 async）；`PacketQueue` 保留 ≥1 GOP 压缩后向缓冲；短时旋转停喂保活，超 2s/退后台销毁视频解码器 | 满足 `release() ≤ 500ms`；让解码器重建与后台恢复真正“有关键帧可重喂”；落屏/退后台真正省电 |
| **HLS 分期与时间轴**：0.2 交付 HLS，但各轨按 `EXTINF` 独立映射、套用 VOD 15s 缓冲阈值（`05 §5, §7, §9`） | **保持 0.2 交付不变**；同 `discontinuity_sequence` 音视频共享 `DiscontinuityAnchor`；增加按 `target_duration` 缩放的 Live `LoadControl`/ABR 曲线 | 保持 0.1 聚焦；修复独立音频 rendition 音画漂移与 Live 永远达不到升档门槛的缺陷 |
| **内核语言、无 CI、风格指南与许可基线**：Rust + 朴素风格 17 + 本地 `tools/check.sh` + Apache-2.0 推荐 + 零 FFmpeg（`00`, `10`, `12`, `17`） | **保持不变**；统一锁与快照为 `std::sync::Mutex`（去掉 `ArcSwap`/`parking_lot` 分歧）；修正“零 copyleft”为“零 GPL/LGPL（含已审查的文件级 MPL-2.0）” | 尊重 Hangyu 已拍板基线；消除文档自相矛盾与企业 SBOM 合规措辞风险 |
| **0.1 范围与路线图**：162 张卡混含 29 张闭源 AP/AI、漏骨架卡、M3 顺序倒置、多张超纲卡（`13`） | 剥离 AP/AI 到私有 App 仓；拆分 **0.1-core** 与 **0.1.5（`MA-ext`）**；补齐骨架卡、`M3-00` 测试底座与解析器 fuzz；拆解超纲大卡至 ≤250 行 | 让 35B 模型每张卡都能独立编码并通过本地 `tools/check.sh`，同时确保核心音乐功能留在 0.1 一等交付 |

---

## 4. 从 ExoPlayer、AVPlayer、mpv、GStreamer、VLC 学到的教训

| 播放器 | 应当借鉴（Copy） | 应当回避（Avoid） | 在 Neon 方案中的落点 |
|---|---|---|---|
| **ExoPlayer (Media3)** | 1. 播放意图与状态分离（`playWhenReady` + `PlaybackState` + `SuppressionReason`）。<br>2. `LoadControl` 双维度迟滞缓冲（时长 + 字节）防止电台/蜂窝频繁唤醒。<br>3. `VideoFrameReleaseHelper` 的 VSync 吸附 + `releaseOutputBufferAtTime`。<br>4. `AudioTimestampPoller` 对坏 OEM `getTimestamp` 的异常值过滤。<br>5. 数据驱动的设备 quirk 机制与 `SimpleBasePlayer` 会话适配。 | 1. 将控制、视频与重型音频 DSP 全塞在单个 `ExoPlayerImplInternal` 线程（在 Rust 叠加 10 段 EQ/Sonic/硬解重建时会饿死音频）。<br>2. 强制要求全部 API 必须在单一 `Looper` 调用否则抛异常的线程限制。<br>3. 把设备 quirks 硬编码成数千行渲染器里的散落 `if` 分支。 | `PlaybackState`/`play_when_ready`/`SuppressionReason`、`LoadControl`、`VsyncPacer`、`AudioTimestampFilter`、静态声明式 `quirks.rs`、`ferroplayer-media3`；同时保持 `Player` 全线程安全。 |
| **AVPlayer (AVFoundation)** | 1. `CMTime` 整数有理数时间（避免帧序号与 seek 落点的浮点累积误差）。<br>2. `CMTimebase` 的 `(anchor_media_time, anchor_host_time, rate)` 锚点模型。<br>3. `AVSampleBufferDisplayLayer` / `AVSampleBufferVideoRenderer` 零拷贝 `IOSurface` 扫描输出。<br>4. `MPNowPlayingInfoCenter` 只在状态/曲目/速率/seek 变化时锚点更新，不每秒轮询。<br>5. 后台主动回收硬解会话的生命周期纪律。 | 1. 黑盒化内部缓冲、ABR 与同步指标（开发者几乎无法诊断掉帧与 A/V 偏移根因）。<br>2. 把清晰音频与纯音乐也强绑到黑盒 `AVSampleBufferRenderSynchronizer`（导致丧失逐样本 gapless、ReplayGain 与跨端一致 DSP）。<br>3. `AVQueuePlayer` 缺乏灵活队列移动与跨格式无缝衔接能力；KVO 回调线程语义隐晦。 | `MediaTime` 有理数、`AudioClock` 锚点外推、`AppleLayerSink`、`FerroNowPlayingController`、完整 `PlaybackStats`、退后台主动销毁 VT session；Swift API 用 `AsyncStream` 替代 KVO。 |
| **mpv** | 1. **压缩后向缓冲（`demuxer-max-back-bytes`）**：保留读指针后已解复用的关键帧与包，使小幅回退 seek、后退步进和解码器重建无需重走网络/磁盘。<br>2. `hr-seek`（从前置关键帧解码并丢弃 `pts < target` 帧，同时音频提前 preroll 并样本级裁剪）。<br>3. 纯音频模式彻底不初始化视频输出（零 VO 线程、零渲染唤醒）。<br>4. `vo` 与 `ao` 彻底解耦。 | 1. 庞大的全局可变选项袋与错综复杂的隐式耦合状态（35B 模型完全无法驾驭）。<br>2. 默认用 GPU 着色器管线（`vo_gpu`）承接常规播放——在移动端功耗、HWC 叠加层和 HDR/EDR 上不如直出 `Surface`/`AVSBDL`。<br>3. GPL/FFmpeg 深度绑定。 | `PacketQueue` 压缩 GOP 后向缓冲、`SeekCoordinator` 精确解码丢帧 + 音频 preroll 裁剪、惰性 `fp-video`（纯音频零视频线程）、默认直出平台零拷贝渲染面。 |
| **GStreamer** | 1. **`running_time` 与 `stream_time` 清晰分离**：单调递增的管线同步时钟绝不因曲目切换、edit list 或循环而倒退。<br>2. **带内事件（In-band markers）**：`CODEC_CONFIG_CHANGED`、`DISCONTINUITY`、`EOS` 随数据包在队列中顺序流动，确保参数集切换与无缝曲目边界精确落在目标样本，消灭带外标志竞态。<br>3. 上下游以有界队列解耦线程与背压。 | 1. 动态图拓扑、通用 `Pad`/`Caps` 协商与多层递归流锁（`FLUSH_START`/`FLUSH_STOP` 极易产生死锁与惊人样板代码），而移动播放器的管线拓扑是固定已知的。<br>2. GObject 宏复杂度与 LGPL 许可负担。 | `PlaybackClockUs`（同步）与 `ItemPositionUs`（展示）双视图、`PacketFlags` 带内切换标志与 `ItemBoundary` 队列、静态固定拓扑的 5 线程管线。 |
| **VLC (libVLC)** | 1. 经典的 `input` / `decoder` / `aout` / `vout` 职责与线程隔离（IO 不卡解码，`vout` 不饿死 `aout`）。<br>2. 严格有界的已解码帧池（`max_in_flight` 限额），防止硬件 `GraphicBuffer`/`IOSurface` 耗尽引发 OOM/jetsam。<br>3. 宽容的容器解析（畸形/截断样本表降级截断并告警，而非轻易放弃可播文件）。<br>4. 音频滤镜链与硬件输出后端彻底分离。 | 1. 以广播推送流 PCR 同步为中心的复杂输入时钟（对 MP4/HLS 拉流场景过重，反而增加漂移调优难度）。<br>2. 以软解为主、硬解为辅的历史包袱（移动端易触发像素拷贝与耗电飙升）。<br>3. LGPL-2.1 在 iOS 静态链接上的商店合规风险。 | `fp-loader`/`fp-audio`/`fp-video` 隔离、严格在途帧限额（Android ≤ 4 / iOS ≤ 8）、`ferro-engine-audio` 纯 Rust DSP 与平台 `AudioSink` 分离、硬件硬解优先与宽容 `Mp4Demuxer`。 |

---

## 5. 路线图与任务卡调整

审阅 `13-roadmap-tickets.md`（共 162 张卡）后，核心结论是：**单卡 ≤ 3 文件、≤ 300 行、先写测试再交给 35B Qwen、本地 `tools/check.sh` 闸门的工作流设计非常正确**，但当前卡集存在「里程碑边界膨胀、关键骨架漏卡、M3 验证倒置、10+ 张卡体量超纲、解析器普遍漏 fuzz」五大问题。

### 5.1 里程碑重组与发布边界

```mermaid
graph LR
  M0["M0 工具链/闸门"] --> M1["M1 时间/MP4"]
  M1 --> M2["M2 无头引擎(全骨架)"]
  M2 --> M3["M3 Android MP4\n(M3-00 测试底座先行)"]
  M2 --> M4["M4 Apple MP4\n(M4-00 Shim+PtsReorder)"]
  M3 --> MA["MA-core 核心音乐\n(8格式/Gapless/队列/会话/低功耗)"]
  M4 --> MA
  M3 --> M5["M5 精准 Seek & 步进\n(去0.1 GLES阻塞)"]
  M4 --> M5
  MA --> M7["M7 0.1-core 冻结/基准/许可"]
  M5 --> M7
  M7 --> MAEXT["MA-ext (0.1.5)\nEQ/扫描器/LRC/睡眠/路由"]
  M7 --> M6["M6 (0.2) HLS + 变速 + Crossfade"]
  M6 --> M8["M8 (1.0) 字幕/PiP/HDR/Metal/GLES缓存"]
```

1. **剥离闭源 App 卡（`AP-01..21`、`AI-01..08`）**：这 29 张卡属于私有消费级 App 仓库（`14-open-questions.md Q15`），应在引擎 `0.1-core`（M7）冻结后移至私有 App 仓库独立追踪，**不再放在开源 Ferro Engine 规格中**。
2. **保持音乐（`MA`）为 0.1 一等公民，但区分核心播放与 App 扩展**：
   - **`MA-core`（留在 0.1-core，与 M5 并行）**：8 种音频格式（MP3/AAC/M4A/ALAC/FLAC/Vorbis/Opus/WAV）、0 样本 gapless、队列（repeat/shuffle）、ReplayGain/R128、`probe_metadata` 与封面、纯音频低功耗节拍、Android `content://` `FdSource`、`ferroplayer-media3` + `MediaSessionService` + `AudioFocus`、iOS `FerroNowPlayingController` + `AVAudioSession`。
   - **`MA-ext`（紧随 0.1-core 的 0.1.5，可在 M7 后立即交付以支撑 App 启动）**：`MA-21`（`MetadataScanner`）、`MA-23`（10 段 EQ/限幅）、`MA-24`（Android 系统 EQ 广播）、`MA-25`（睡眠定时/A-B 循环）、`MA-26`（LRC 解析）、`MA-27`（`OutputRoute` 事件）。这样 0.1-core 专注打磨播放内核稳定性，不埋没音乐能力，也不拖慢首个公开预览版。
   - **`MA-11`（Crossfader）**：明确迁入 **0.2**（与 `00-overview.md §4` 一致，消除当前归属矛盾）。
3. **解除 M5 阻塞**：将 `M5-08`/`M5-09`（Android `AImageReader` + EGL/GLES 合成）迁至 `M8` 可选扩展；`M5-11`（1000 次精确 seek 验收）不再依赖 `M5-09`，Android 0.1 直接以压缩后向缓冲 + 硬解快速 exact seek 验收。
4. **修正 M3 与 M4 顺序倒置**：把 Android Gradle/cargoBuild/16KB 检查与原生 `adb` 测试脚手架从 `M3-13` 提到 `M3-00`；在 `M4-00` 建立 Apple 薄 Obj-C shim 构建脚手架，保证此后每张平台卡都有立即可跑的本地验证命令。

### 5.2 必须补齐的缺失骨架卡

| 新增卡 ID | 补齐缺口 | 文件 | 本地验收命令 |
|---|---|---|---|
| `M0-04b` | `10 §6`/`17 §12` 强依赖但 `M0-04` 漏列的静态规则脚本 | `scripts/check_rules.py`、`tests/gate_samples/*` | `tools/check.sh --self-test`（拦截 `macro_rules!`、`async`、无原因 `allow`、非白名单 `unsafe`、>500 行文件） |
| `M1-00` | `17 §7` 规定全部解析器必须使用但 M1 缺失的 `ByteReader` | `crates/ferro-engine-types/src/reader.rs` | `tools/check.sh -p ferro-engine-types`（越界返回 `Malformed` 零 panic + `proptest`） |
| `M2-02b` | 将硬件时间戳过滤与 `AudioClock` 数学分离（防超 300 行） | `crates/ferro-engine/src/clock/filter.rs` | `tools/check.sh -p ferro-engine`（表驱动：±3ms 抖动、单次 40ms 拒绝、连续 3 次接受、坏 HAL 回退） |
| `M2-11a` | M2 缺失的 **`LoaderThread`（`fp-loader`）**（`ByteSource` → `Demuxer` → `PacketQueue`） | `crates/ferro-engine/src/loader_thread.rs` | `tools/check.sh -p ferro-engine`（背压休眠、`PlaybackGen` 切换重置、EOS） |
| `M2-14a` | M2 缺失的 **`ControlThread`（`fp-control`）**（编排 `loader`/`audio`/`video`/`events`） | `crates/ferro-engine/src/control_thread.rs` | `tools/check.sh -p ferro-engine`（完整 `load → play → pause → seek → release` 状态机闭环） |
| `M3-00` | Android 原生 `adb` 测试脚本 + Gradle 最小骨架 + 16KB 检查（从 `M3-13` 前置） | `scripts/android-native-test.sh`、`scripts/check-16k.sh`、`bindings/android/settings.gradle.kts` | `tools/check.sh --android`（空测试二进制经 `adb` 在 12G 模拟器 scope 跑通 + LOAD align `0x4000`） |
| `M4-00` | `ferro-engine-apple` 脚手架 + `build.rs` (`cc` `-fobjc-arc`) + 公共 C 桥接头 | `crates/ferro-engine-apple/build.rs`、`objc/fp_apple_common.h`、`src/lib.rs` | `tools/check-apple.sh`（macOS + iOS + sim 三 target 编译通过） |
| `M4-02b` | 解决 VideoToolbox B 帧乱序的纯 Rust **`PtsReorderQueue`** | `crates/ferro-engine-apple/src/reorder.rs` | `tools/check.sh -p ferro-engine-apple`（可在 Linux/Mac 单测：I/P/B 乱序输入 → 严格单调 PTS 输出；IDR/flush 排空） |
| `MA-00` | 补全 `CodecConfig` 音频变体与 `AudioDecoder` 延迟报告方法 | `crates/ferro-engine-types/src/format.rs`、`traits.rs` | `tools/check.sh -p ferro-engine-types` |
| *(修正)* `M8-10` | 修复与 `MA-21` 冲突的文件名 `scan.rs` | 改为 `crates/ferro-engine-meta/src/loudness_scan.rs` | `tools/check.sh -p ferro-engine-meta` |

### 5.3 超纲或含糊大卡拆解表（面向本地 35B Qwen）

下表列出当前 `13-roadmap-tickets.md` 中**实测会超过 300 行、跨过多技术域、或接口描述过于含糊**的 12 组高风险卡及其原子拆解方案。每张子卡均满足 ≤ 250 行、≤ 3 文件（fuzz target 另计），且带有明确本地验收命令：

| 原卡 ID | 为何对 35B 过大/含糊 | 拆分后的原子子卡（文件 + 验收） |
|---|---|---|
| `M1-05` (`stsd` + 编解码配置) | 一卡涵盖 10 种 MP4 box + MPEG-4 可变长 `esds` + H.264/HEVC Exp-Golomb 比特流解析（轻易 500+ 行），且漏 fuzz | • **`M1-05a`**：视频 `stsd`（`avcC`/`hvcC`/`av1C`/`pasp`/`colr`/`mdcv`/`clli`）+ `fuzz_mp4_stsd` → `tools/check.sh -p ferro-engine-demux --fuzz fuzz_mp4_stsd`<br>• **`M1-05b`**：纯 Rust Exp-Golomb 比特读取器 + H.264 SPS / HEVC VPS+SPS 提取 `profile`/`level`/`bit_depth`/`max_num_reorder_frames` + `fuzz_sps` → `tools/check.sh -p ferro-engine-demux --fuzz fuzz_sps`<br>• **`M1-05c`**：音频 `stsd`（`esds` ASC、`dOps` OpusHead、`alac` cookie）+ `fuzz_mp4_audio_stsd` → `tools/check.sh -p ferro-engine-demux --fuzz fuzz_mp4_audio_stsd` |
| `M1-06` (`SampleIndex`) | 8 种样本表（含 `stz2`/`co64`/`sgpd`/`sbgp`）+ `pts_order` 揉在一卡，漏 fuzz | • **`M1-06a`**：`stsc`/`stco`/`co64`/`stsz`/`stz2` 偏移与尺寸展开 + `fuzz_mp4_stbl` → `tools/check.sh -p ferro-engine-demux --fuzz fuzz_mp4_stbl`<br>• **`M1-06b`**：`stts`/`ctts`(v0 溢出兼容/v1 负值)/`stss`/`sgpd`/`sbgp` CRA 标记与 `pts_order` → `tools/check.sh -p ferro-engine-demux`（含 2h@60fps 构造 < 50ms 基准单测） |
| `M2-04` (`PacketQueue` + `LoadControl`) | 需补充压缩 GOP 后向缓冲与 4 种缓冲配置，合写会超 300 行 | • **`M2-04a`**：`PacketQueue`（`tail`/`read`/`head` 压缩后向缓冲、按关键帧淘汰、`rewind_to_keyframe`、`PlaybackGen`）→ `tools/check.sh -p ferro-engine`<br>• **`M2-04b`**：`LoadControl`（Local / VOD / Live / PureAudio 四套迟滞阈值）→ `tools/check.sh -p ferro-engine` |
| `M2-11` / `M2-12` / `M2-14` | 缺失主线程与加载线程；`M2-14` 误用 `unimplemented` 违反 clippy | • 见 §5.2 补齐 `M2-11a` (`LoaderThread`)、`M2-14a` (`ControlThread`)；原 `M2-11` 聚焦 `VideoThread`、`M2-12` 聚焦 `AudioThread` + `ClockSwitcher`、`M2-14b` 聚焦 `ferroplayer` 公开 `Player` + `PlayerRegistry`（未实现队列法显式返回 `Err(FerroError::not_implemented)` 而非 `unimplemented!()`）→ `tools/check.sh --full` |
| `M3-02` + `M3-03` (`AMediaCodec` + `AndroidVideoDecoder`) | unsafe NDK 回调、generation 防双重释放、flush+start、format change、`setOutputSurface` 与 API 33 回执全挤在 2 卡，极易写错内存安全 | • **`M3-02a`**：`CodecGate` 与 `AndroidCodecFrame` RAII 状态机（纯 Rust 逻辑，FakeOps 测“恰好释放一次 / flush 后旧代零释放”）→ Linux `tools/check.sh -p ferro-engine-android --lib`<br>• **`M3-02b`**：`NdkCodec` 薄 async 封装（create/configure/start/callback→channel）→ `scripts/android-native-test.sh codec_smoke`<br>• **`M3-03a`**：`AndroidVideoDecoder`（queue/dequeue/flush+start/format-changed）→ `scripts/android-native-test.sh video_decode`<br>• **`M3-03b`**：`setOutputSurface` + `quirks.rs` 兜底 + `dlsym` API 33 `OnFrameRendered` → `tools/check.sh --android` |
| `M3-06` (`AAudioSink`) | 打开流 + RT 回调 + `getTimestamp` + 断开重开 + `session_id` 塞一卡 | • **`M3-06a`**：`AAudioSink` 打开/启停/RT 回调读 `rtrb`/5ms 暂停淡出 → `scripts/android-native-test.sh aaudio_sine`<br>• **`M3-06b`**：`getTimestamp` 轮询、`ErrorDisconnected` 标志唤醒重开、`AAUDIO_SESSION_ID_ALLOCATE` → `tools/check.sh --android` |
| `M4-02` + `M4-03` (`VT` + `AppleVideoDecoder`) | 未含 `PtsReorderQueue`，且在 Rust 侧硬调 `objc2` 易卡壳 | • **`M4-02a`**：`objc/fp_apple_vt.m`（`CMFormatDescription`、`CMBlockBuffer` 零拷贝、`VTDecompressionSession`、`DoNotOutputFrame`）→ `tools/check-apple.sh`（macOS 单测解 SYN-01 300 帧）<br>• **`M4-02b`**：`PtsReorderQueue`（纯 Rust，见 §5.2）<br>• **`M4-03`**：`AppleVideoDecoder`（整合 `PtsReorderQueue`、原子 generation flush、`CanAcceptFormatDescription`、`-12903` 重建）→ `tools/check-apple.sh`（B 帧语料单调 PTS + 模拟 `-12903` 恢复） |
| `M4-04` (`AudioConverter` 三格式) | AAC、ALAC、Opus 的 MagicCookie/PacketDescription 与 priming 差异大 | • **`M4-04a`**：`AudioConverter` AAC-LC/HE-AAC + 实测 priming 延迟标定 → `tools/check-apple.sh`（与 `ffmpeg` SNR ≥ 90dB）<br>• **`M4-04b`**：`AudioConverter` Opus + ALAC（ALAC 逐样本无损）→ `tools/check-apple.sh` |
| `M4-06` + `M4-07` (`AVSBDL` + C ABI + Swift 壳) | 同时跨 Obj-C iOS 15/17 分支、Rust FFI、UniFFI Swift、`AsyncStream`、`CMTime` 与 UIView | • **`M4-06a`**：`objc/fp_apple_display.m`（`@available(iOS 17, *)` 统一封装 + `CMTimebase` + `CADisplayLink`）→ `tools/check-apple.sh`<br>• **`M4-06b`**：`AppleLayerSink` Rust 封装（含 `requiresFlushToResumeDecoding` 与失败映射 `5001`）→ `tools/check-apple.sh`<br>• **`M4-07a`**：`ffi/apple_c.rs`（`fp_attach_display_layer` 经 `PlayerRegistry`）+ UniFFI Swift 生成 → `tools/check-apple.sh`<br>• **`M4-07b`**：`FerroPlayer.swift`（`CMTime`、`AsyncStream`、MainActor 转发）+ `FerroPlayerView.swift` → `tools/check-apple.sh`（iOS 模拟器 `XCTest`） |
| `MA-01` (`MP3` + `ADTS`) | 两种格式合在一卡且漏 fuzz | • **`MA-01a`**：`Mp3Demuxer` + Xing/Info/LAME 头 + `fuzz_mp3` → `tools/check.sh -p ferro-engine-demux --fuzz fuzz_mp3`<br>• **`MA-01b`**：`AdtsDemuxer` + `fuzz_adts` → `tools/check.sh -p ferro-engine-demux --fuzz fuzz_adts`（另为 `MA-02` 补 `fuzz_ogg_flac`，`MA-13` 补 `fuzz_meta_tags`，`MA-26` 补 `fuzz_lrc`） |
| `MA-23`（全套音频 FX，归入 `MA-ext` 0.1.5） | 6 种 DSP 算法 + 无锁双缓冲 10ms 交叉热切塞在 1 张卡，代码量 600+ 行 | • **`MA-23a`**：`EffectChain` 调度 + 双缓冲 10ms 无爆音切换 + Balance/Mono → `tools/check.sh -p ferro-engine-audio`<br>• **`MA-23b`**：RBJ 双精度 Biquad（10 段图形 EQ + BassBoost + M/S Virtualizer）→ `tools/check.sh -p ferro-engine-audio`（频响误差 ≤ 0.2dB）<br>• **`MA-23c`**：1.5ms look-ahead 峰值 Limiter（+12dB 增益峰值 ≤ 1.0）→ `tools/check.sh -p ferro-engine-audio` |
| `M6-01` / `M6-10` / `M6-13`（0.2 HLS，接口偏粗） | `M6-01` 缺取消机制；`M6-10` 同时覆盖拉片/解密/demux/seek/`LoadControl`；`M6-13` 接口为空（`—`） | • **`M6-01a`**：`CancellableHttpSource`（250ms 切片 + `shutdown` 取消 + Range）→ `tools/check.sh -p ferro-engine-io`（断言取消 < 50ms）<br>• **`M6-01b`**：全抖动退避重试 + 重定向限制 + `on_network_changed` 唤醒 → `tools/check.sh -p ferro-engine-io`<br>• **`M6-10a`**：`SegmentLoader`（拉取 → `Aes128Decryptor` → `TsDemuxer`/`Mp4Demuxer` → `PacketQueue`）→ `tools/check.sh -p ferro-engine-hls`<br>• **`M6-10b`**：VOD seek 定位（含非独立段回退 `i-1`）+ `LoadControl` 集成 → `tools/check.sh -p ferro-engine-hls`<br>• **`M6-13a`**：`RenditionSync`（`EXT-X-MEDIA AUDIO` 独立拉取 + 共享 `DiscontinuityAnchor` 显式接口）→ `tools/check.sh -p ferro-engine-hls`<br>• **`M6-13b`**：纯音频 HLS variant + ID3 `TimedMetadata` 事件投递 → `tools/check.sh -p ferro-engine-hls` |

**35B 执行纪律补充（建议写入 `13-roadmap-tickets.md §0`）**：
- 每张解析器卡在合入前必须通过 `tools/check.sh --card <id> -p <crate> --fuzz <target>`（60s）。
- 凡涉及多语言（Rust + Kotlin/Swift/Obj-C）的卡一律按语言拆成两张相邻小卡，避免 35B 在单次生成里跨语言丢失符号签名。

---

## 6. 需要 Hangyu 拍板的决策

> **已拍板、本文不重新打开的决定**：内核用 Rust 不做 C++（`00 §1.1`）、不使用任何 CI 只用本地闸门 `tools/check.sh` / `tools/check-apple.sh`（`00 §1.2`）、强制朴素 Rust 风格指南（`17`）、默认不带 FFmpeg 且 H.264/HEVC/AAC 走平台硬解（`00 §1`）、ZERO 构建经 `scripts/capped-run.sh` 限资源（`10 §5`）、音视频共用统一 `Player` 与队列（`14 §3`）。

以下 **12 项**需要 Hangyu 逐一拍板（完整吸收 `14-open-questions.md` 中仍悬而未决的 Q1–Q19，并补入本架构引入的新决策）：

1. **FFI 长期路线与句柄桥接方案（架构新增）**
   - **问题**：采用「UniFFI 控制面 + `PlayerHandleId(u64)` 安全注册表 + 极薄手写 JNI/C 原生句柄（< 200 行）」，还是从 Day 1 彻底放弃 UniFFI 改全手写 C99 ABI + JNI？
   - **选项**：A. 混合方案（UniFFI 控制面 + `PlayerRegistry` 桥接原生句柄，M7 评估切换 `uniffi-bindgen-kotlin-jni` 去掉 JNA）；B. 全手写 C99 ABI（`cbindgen`）+ 手写 `jni` crate（零 JNA、零 UniFFI MPL-2.0）。
   - **推荐**：**A（混合方案）**。FerroPlayer 含完整音乐元数据/队列/会话 API，全手写 C+JNI+Swift 胶水在无 CI + 35B 模式下维护风险过高；且 `ferro-engine` 不依赖 `uniffi`，未来随时可平行加纯 C ABI crate。

2. **项目许可证与 MPL-2.0 依赖口径（整合 14-Q1 + 架构新增）**
   - **问题**：FerroPlayer 自身许可证选什么？是否接受默认构建包含文件级 MPL-2.0 依赖（`uniffi` + `symphonia` 音频解码）并修正 `00 §1` 的对外表述？
   - **选项**：A. **Apache-2.0 单许可** + 接受不修改源码的 MPL-2.0 依赖（将文档口径改为“默认零 GPL/LGPL”）；B. `Apache-2.0 OR MIT` 双许可 + 同上；C. 严格“零任何 copyleft（含 MPL-2.0）”，放弃 UniFFI 与 Symphonia 并自写 MP3/FLAC/Vorbis/ALAC 解码器。
   - **推荐**：**A（Apache-2.0 单许可，或 B 视 Rust 社区亲和度偏好）+ 修正文档口径为“默认零 GPL/LGPL”**。Apache-2.0 自带明示专利条款与终止机制，对播放引擎极重要；自写 4 套音频解码器会拖慢 0.1 数月且得不偿失，把 `symphonia` 隔离到单一 `ferro-engine-sw` feature 即可满足审计。

3. **Release 构建 `panic` 策略（架构新增）**
   - **问题**：消除 `10 §2`（`panic = "abort"`）与 `17 §8`（FFI 入口 `catch_unwind`）的矛盾。
   - **选项**：A. `[profile.release]` 改用 `panic = "unwind"` + 全部 FFI 入口 `catch_unwind` 转 `FerroError::Internal(9001)`；B. 保持 `panic = "abort"`（二进制略小），删去无效的 `catch_unwind` 要求，接受任何 Rust panic 直接闪退宿主 App。
   - **推荐**：**A（`panic = "unwind"` + FFI `catch_unwind`）**。作为被第三方 App 集成的播放 SDK，解析畸形流或遇到罕见边界时返回可捕获错误，远比直接 `SIGABRT` 杀掉宿主进程可信；unwind 表带来的体积变化可在 M7 与 `11 §6` 的 4MB 包体预算一同实测验证。

4. **Crate 精简重组与预先占名（整合 14-Q3 + 架构新增）**
   - **问题**：是否采用 Neon 提议的 **11 个生产 crate + 1 个 `testkit`（共 12 个）**（垂直合并 `ferro-engine-android` / `ferro-engine-apple`），以及是否在建仓时同步占名（`crates.io`、`GitHub` 组织、域名）？
   - **选项**：A. 采用 12-crate 精简布局；B. 维持原 16-crate 布局。占名选项：1）建仓时即占 `ferroplayer`、`ferro-engine` 及子 crate 名与 GitHub 组织；2）发 0.1 前再占。
   - **推荐**：**A（12-crate）+ 建仓时占 GitHub 组织与核心 crate 名（需提前确认 crates.io 占位策略与域名预算）**。12-crate 直接解决 `VideoFrameHandle` 循环依赖并显著降低 35B 跨 crate 维护成本。

5. **Apple 后端实现方式：薄 ARC Obj-C/C Shim vs `objc2-*`（架构新增）**
   - **问题**：`ferro-engine-apple` 内部调用 `VideoToolbox` / `AVSampleBufferDisplayLayer` / `AudioUnit` / `CADisplayLink` 的实现方式。
   - **选项**：A. 约 450 行可审计的 ARC Objective-C/C shim（`cc` 编译）+ Safe Rust 封装，音频 RT 回调保持纯 C/Rust；B. 全 Rust `objc2-*` 0.3.x crate。
   - **推荐**：**A（薄 ARC Obj-C/C shim）**。Obj-C shim 原生支持 `@available(iOS 17, *)`、无 `objc2` 宏与版本漂移坑、35B 生成质量高、Xcode 排障直观，且完全不违背“核心不用 C++”的初衷。

6. **0.1 交付边界：Core 聚焦 vs App 扩展 + 音乐产物与默认值（整合 14-Q11, Q12 + 架构新增）**
   - **问题**：① 是否将 0.1 分为 **0.1-core**（视频 MP4 + 核心音乐 8 格式/gapless/队列/ReplayGain/系统会话/低功耗）与 **0.1.5（`MA-ext`）**（EQ/FX、批量扫描、LRC、睡眠定时/A-B、系统 EQ 广播），并把 `export_clip` 移出 0.1 API？② 是否确认 `ferroplayer-media3` 为官方 artifact，以及 `crossfade` 默认关闭、`ReplayGain` 默认 `Auto`？
   - **选项**：A. 切分为 0.1-core + 0.1.5（`MA-ext`），确认官方 `ferroplayer-media3` 与默认值；B. 将全部 27 张 `MA` 卡一次性打包进 0.1。
   - **推荐**：**A**。先让 0.1-core 干净收敛、尽早拿到真机 A/V 同步与功耗数据，随后 0.1.5 无缝交付音乐 App 所需的 EQ/扫描/LRC，既不埋没音乐一等公民定位又大幅降低 0.1 延期风险。

7. **Android 0.1 后退逐帧策略（架构新增）**
   - **问题**：Android 0.1 是否放弃 `AImageReader` + EGL/GLES 动态切面合成（`M5-08`/`M5-09`），改用压缩 GOP 后向缓冲 + 硬解快速 exact seek？
   - **选项**：A. 0.1 采用压缩后向缓冲 + 快速硬解 exact seek（零 EGL 风险，100% 精确，单步为单次 GOP 硬解耗时），把独立 `GlesVideoSink` 帧缓存留到 0.2/1.0；B. 坚持在 0.1 内完成 `M5-08`/`M5-09`。
   - **推荐**：**A**。原 `M5-08`/`M5-09` 存在 Android BufferQueue 冲突与 `AImage` 槽位覆写隐患，且超出 35B 单卡能力，移出 0.1 关键路径是最理性的工程止损。

8. **最低系统版本（整合 14-Q4）**
   - **问题**：确认 Android 最低 API 与 iOS 最低版本。
   - **选项**：A. Android `minSdk 28` + iOS `15`（原规格）；B. Android `minSdk 28` + iOS `17`（全量使用 `AVSampleBufferVideoRenderer`，省去 iOS 15–16 废弃 API 兼容分支）。
   - **推荐**：Android 锁定 **`minSdk 28`** 无争议；iOS 若重视老机型覆盖选 **A（iOS 15，靠 Obj-C shim `@available(iOS 17, *)` 干净隔离差异）**，若追求更精简的 Swift 并发与渲染面选 **B（iOS 17）**。

9. **开源仓库归属、Maven Group、发布渠道、贡献协议与语料许可（整合 14-Q2, Q7, Q8, Q9, Q10）**
   - **问题**：建仓组织、Kotlin 包名/Maven 坐标、发布渠道、DCO vs CLA、自建合成测试语料许可。
   - **选项**：
     - 仓库归属：新建 `ferroplayer` GitHub 组织 vs `framekatana/ferroplayer` vs 公司组织；
     - 包名/Maven：`io.ferroplayer`（需购买域名并做 DNS 验证）vs `io.github.framekatana`；
     - 发布渠道：crates.io + Maven Central + SwiftPM（不做 CocoaPods）；
     - 贡献协议：DCO vs CLA；测试语料：CC0 vs Apache-2.0。
   - **推荐**：**新建 `ferroplayer` 组织**（正式建仓前完成 USPTO 第 9/42 类商标正式检索）、**`io.ferroplayer`**（买下域名，未买前暂用 `io.github.framekatana`）、**crates.io + Maven Central + SwiftPM**、**DCO**、合成语料 **CC0**。

10. **真机测试矩阵与 ZERO GPU 跑卡窗口（整合 14-Q5, Q13）**
    - **问题**：确认可用于 M3/M4/MA/M5 退出的真机清单，以及与 Zero 约定的 Qwen 夜间批处理时段。
    - **选项**：至少提供 1 台高通旗舰 Android + 1 台中端/联发科或 API 28–30 Android + 1 台常规 iPhone +（若测硬件 AV1）1 台 A17 Pro+ iPhone；ZERO 固定夜间窗口（如 00:00–08:00 PST）批量跑卡 + 白天小批量。
    - **推荐**：**在 M3 启动前锁定真机清单与固定夜间窗口**，避免 M3/M4 退出标准悬空或与 ZERO 上其他 GPU 任务抢资源。

11. **可选编解码扩展：Opus 软解与远期 LGPL FFmpeg 插件（整合 14-Q6, Q14）**
    - **问题**：① Opus 是否在 0.1 仅走平台解码并把 `opus-pure` 留作观察 feature？② 是否允许 1.0 后在独立仓库提供动态链接的 LGPL FFmpeg 插件？
    - **选项**：Opus（A. 0.1 平台 only + `opus-pure` 可选 feature；B. 0.1 默认启用 `opus-pure`）；FFmpeg 插件（A. 1.0 前仅 `M8-08` 设计文档，未来若做必为独立仓库动态库且绝不静态链接进 iOS；B. 永久不做）。
    - **推荐**：**两者均选 A**。先用平台 Opus 降低 0.1 风险，同时用 `M8-08` 保留合法合规的 LGPL 插件接口边界。

12. **引擎开源与私有消费级 App 边界（整合 14-Q15–Q19）**
    - **问题**：确认开源引擎与闭源消费级 App 的物理仓库边界、独立消费品牌、商店开发者组织账号归属以及 iOS 版导入式起步策略。
    - **选项**：A. 引擎 Apache-2.0 开源（本仓库仅含 Ferro Engine 路线图）+ App 闭源放独立私有仓库（迁出 `AP`/`AI` 29 张卡）、另起消费品牌、使用组织开发者账号、iOS 版先以本地导入起步；B. 引擎与 App 同仓开源。
    - **推荐**：**A**（与 `14-open-questions.md` 建议一致）。尽早把 `AP`/`AI` 任务卡迁出开源引擎规格，可保证开源仓库定位纯粹、外部贡献者心智清晰，同时不泄露私有产品规划。
