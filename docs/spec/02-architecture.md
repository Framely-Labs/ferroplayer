# 02 · 架构：crate 布局、依赖图、线程模型、数据流

## 1. 仓库布局
```
ferroplayer/
├─ Cargo.toml                    # workspace；[workspace.dependencies] 统一版本
├─ rustfmt.toml, clippy.toml     # 17 §2–§3 朴素 Rust 风格（Cargo.toml [workspace.lints] 见 17 §4）
├─ deny.toml                     # cargo-deny 许可证/漏洞/来源策略（见 12）
├─ rust-toolchain.toml           # 固定 stable 版本（如 1.9x），含 android/ios targets
├─ crates/
│  ├─ ferro-engine-types/         # 时间、格式、Packet/Frame、错误；no_std 友好，无平台依赖
│  ├─ ferro-engine-io/            # ByteSource trait、FileSource、HttpSource(ureq+rustls)、RangeCache
│  ├─ ferro-engine-demux/         # Demuxer trait、SampleIndex；mod mp4（mp4-atom）、mod ts（自写）、mod audio（mp3/flac/ogg/wav/adts，基于 symphonia formats）
│  ├─ ferro-engine-meta/          # 元数据与封面（lofty）、ReplayGain 标签解析、probe_metadata、MetadataScanner、LRC 解析、无损剪切 export_clip
│  ├─ ferro-engine-queue/         # Queue、ShuffleOrder、repeat 语义、预取决策（纯逻辑）
│  ├─ ferro-engine-hls/           # m3u8 解析（m3u8-rs）、PlaylistTracker、SegmentLoader、ABR、BandwidthMeter、AES-128
│  ├─ ferro-engine-codec/         # Decoder trait、DecoderFactory、CodecCaps、bitstream 工具（AVCC↔Annex-B、SPS/VPS 解析）
│  ├─ ferro-engine-codec-android/ # AMediaCodec（ndk crate）、JNI 能力探测
│  ├─ ferro-engine-codec-apple/   # VTDecompressionSession、AudioConverter（objc2-*）
│  ├─ ferro-engine-codec-sw/      # feature 门控：AAC-LC（symphonia）、AV1（rav1d）、PCM；桌面测试用
│  ├─ ferro-engine-audio/         # AudioSink trait、PcmRing(rtrb)、Resampler(rubato)、TimeStretch(Sonic 移植)、Mixer(音量)、GaplessTrimmer、Crossfader、ReplayGain、Duck、fx（EQ/BassBoost/Virtualizer/Reverb/Limiter）、SleepTimer
│  │                             #   mod android(AAudio + AudioTrack via JNI)、mod apple(AudioUnit RemoteIO)、mod null、mod cpal(桌面)
│  ├─ ferro-engine-render/        # VideoSink trait；mod android(Surface release-at-time + AChoreographer)、mod apple(AVSBDL)、mod null
│  ├─ ferro-engine-clock/         # MediaClock trait、AudioClock、SystemClock、FakeClock、SyncController
│  ├─ ferro-engine/        # PlaybackLoop、状态机、LoadControl、SeekCoordinator、GopCache、TrackSelector、EventBus
│  ├─ ferroplayer/               # 公开 Rust API + #[uniffi::export]；cdylib/staticlib
│  └─ ferro-engine-testkit/       # FakeDemuxer/FakeDecoder/RecordingSink、确定性模拟时间、测试流描述
├─ bindings/
│  ├─ android/                   # Gradle：ferroplayer-android（AAR）、ferroplayer-ui（PlayerView）、ferroplayer-media3（SimpleBasePlayer 适配 + MediaSessionService 示例）；JNI glue 在 jni/ 下（Rust）
│  └─ apple/                     # Package.swift；Sources/FerroPlayer（Swift 壳、FerroNowPlayingController）+ FerroPlayerFFI（binaryTarget）
├─ tools/                        # check.sh / check-apple.sh：本地闸门（不用 CI，10 §6）
│  ├─ ferro-probe/               # CLI：轨道/样本表/关键帧/HLS 变体
│  └─ ferro-headless/            # 无界面播放 → JSON 时间线（测试用）
├─ samples/android-demo/, samples/ios-demo/
├─ testdata/scripts/             # 生成测试素材的 ffmpeg 脚本（素材不入库）
└─ docs/spec/                    # 本规格
```

命名：项目/产品名 **FerroPlayer**；播放引擎内核叫 **Ferro Engine**（维护者2026-12-06 定名）。公开 API crate 仍叫 `ferroplayer`（Kotlin/Swift 的 `FerroPlayer`/`Player`），内核 crate 为 `ferro-engine`，内核子 crate 统一前缀 `ferro-engine-*`，工具为 `ferro-probe`、`ferro-headless`。2026-12-06 查询 crates.io：`ferroplayer`、`ferro-engine`、全部 `ferro-engine-*` 子 crate 名、`ferro-probe`、`ferro-headless` 均**未被占用**（API 404）；发布或占名需 维护者同意。

## 2. 依赖图
```mermaid
graph TD
  types[ferro-engine-types]
  io[ferro-engine-io] --> types
  demux[ferro-engine-demux] --> types
  demux --> io
  hls[ferro-engine-hls] --> demux
  hls --> io
  codec[ferro-engine-codec] --> types
  cand[codec-android] --> codec
  capp[codec-apple] --> codec
  csw[codec-sw] --> codec
  clock[ferro-engine-clock] --> types
  audio[ferro-engine-audio] --> types
  audio --> clock
  render[ferro-engine-render] --> types
  render --> clock
  engine[ferro-engine] --> demux
  engine --> hls
  engine --> codec
  engine --> audio
  engine --> render
  engine --> clock
  meta[ferro-engine-meta] --> types
  queue[ferro-engine-queue] --> types
  engine --> meta
  engine --> queue
  api[ferroplayer] --> engine
  api -.cfg android.-> cand
  api -.cfg apple.-> capp
  api -.feature sw.-> csw
  testkit[ferro-engine-testkit] --> engine
```
规则：
- `engine` 只依赖 trait（`Decoder`、`AudioSink`、`VideoSink`、`MediaClock`、`ByteSource`），**不依赖任何平台 crate**；平台实现由 `ferroplayer` 在构建时按 `cfg` 注入 `PlatformFactory`。这样 engine 全部逻辑可在 Linux 上用 testkit 测。
- 平台 crate 之间无依赖；`unsafe` 只允许出现在 `codec-android`、`codec-apple`、`audio::{android,apple}`、`render::{android,apple}`、`ferroplayer`（FFI 导出）。其余 crate `#![forbid(unsafe_code)]`。

## 3. 线程模型
| 线程 | 数量 | 职责 | 优先级 / 约束 |
|---|---|---|---|
| `fp-api`（调用方） | 任意 | 调 `Player` 方法 → 命令入 `crossbeam_channel`（无界，但 seek 合并） | 不阻塞 |
| `fp-playback` | 1 | 主循环 `do_work()`：处理命令、状态机、从 packet 队列喂解码器、取解码输出、调度视频帧、写音频 PCM ring、发布快照 | Android `THREAD_PRIORITY_AUDIO` 级别（-16）不必要，用 `-4`（DISPLAY）；iOS QoS `userInteractive` |
| `fp-loader` | 1（MP4）/ 2（HLS：playlist + segment） | IO、HTTP、解密、demux → `PacketQueue`（每轨一个） | 普通优先级 |
| 解码器回调线程 | 平台提供 | MediaCodec async 回调 / VT 输出回调：只把 index/CVPixelBuffer 推入 SPSC 队列并 `unpark` playback | 回调里禁止阻塞 |
| 音频实时线程 | 平台提供 | AAudio data callback / AudioUnit render callback：从 `PcmRing` 读取、应用音量、更新 `frames_written` 原子计数 | 不分配、不加锁、不打日志 |
| `fp-events` | 1 | 从 EventBus 读事件，调用 listener | 有序 |

**主循环节拍**：`do_work()` 每次运行后计算下次唤醒 `min(next_video_due - 2ms, 10ms)`；有新命令/解码输出时被 `Thread::unpark` 提前唤醒（借鉴 Media3 1.10 的动态调度思路 [1]）。暂停态 & 缓冲满时睡 ≤ 100ms。

## 4. 数据流

### 4.1 MP4 播放
```mermaid
sequenceDiagram
  participant L as fp-loader
  participant Q as PacketQueue(每轨)
  participant P as fp-playback
  participant D as Decoder(MediaCodec/VT)
  participant V as VideoSink
  participant A as AudioSink(ring)
  participant HW as 音频硬件
  L->>L: ByteSource.read_at() → Mp4Demuxer.next_packet()
  L->>Q: push(Packet)（达到 max_buffer 时阻塞等待）
  P->>Q: pop()（解码器有空 input 时）
  P->>D: queue_input(Packet)
  D-->>P: on_output(VideoFrame / AudioFrame)
  P->>P: SyncController.decide(frame, clock.now())
  alt 视频按时
    P->>V: present(frame, release_at_ns)
  else 迟到
    P->>V: drop(frame)
  end
  P->>A: write(pcm)
  HW->>A: 回调 pull(pcm) → frames_presented 更新 AudioClock
```

### 4.2 HLS
```mermaid
graph LR
  PL[PlaylistTracker\n定时刷新 media playlist] --> SL[SegmentLoader\nHTTP GET + AES-128 解密]
  BW[BandwidthMeter] --> ABR[AbrController]
  SL --> BW
  ABR --> SL
  SL --> DM{分片格式}
  DM -->|TS| TSD[TsDemuxer]
  DM -->|fMP4| FMD[Mp4Demuxer fragment 模式\n+ EXT-X-MAP init]
  TSD --> TL[TimelineMapper\ndiscontinuity / PTS 回绕]
  FMD --> TL
  TL --> Q[PacketQueue]
```

### 4.3 Seek
```mermaid
sequenceDiagram
  participant U as 调用方
  participant P as fp-playback
  participant L as fp-loader
  participant D as Decoder
  U->>P: seek(t, Exact) → SeekId
  P->>P: 合并未执行的 seek；状态保持，is_playing 暂为 false
  P->>L: SeekRequest{t, mode}（loader 清空队列，定位到 ≤t 的 sync sample）
  P->>D: flush()
  P->>P: GopCache 命中？是 → 直接 present 缓存帧
  L->>P: packets from keyframe
  P->>D: decode；pts < t 的输出标记 decode-only 丢弃（可写入 GopCache）
  D-->>P: 第一个 pts ≥ t 的帧
  P->>U: on_seek_completed(id, landed, frame_index)
```

## 5. 关键内部接口（engine 视角）
```rust
pub trait PlatformFactory: Send + Sync {
    fn create_video_decoder(&self, fmt: &VideoFormat, pref: DecoderPreference) -> Result<Box<dyn VideoDecoder>, FerroError>;
    fn create_audio_decoder(&self, fmt: &AudioFormat) -> Result<Box<dyn AudioDecoder>, FerroError>;
    fn create_audio_sink(&self, cfg: &AudioSinkConfig) -> Result<Box<dyn AudioSink>, FerroError>;
    fn create_video_sink(&self, out: VideoOutput) -> Result<Box<dyn VideoSink>, FerroError>;
    fn monotonic_now_ns(&self) -> i64;          // Android CLOCK_MONOTONIC；Apple mach_absolute_time 换算
    fn capabilities(&self) -> &PlatformCaps;
}
```
引擎内部组件：`PlaybackLoop`、`StateMachine`、`LoadControl`、`TrackRenderer<V/A>`、`SyncController`、`SeekCoordinator`、`GopCache`、`TrackSelector`、`EventBus`、`StatsCollector`。各自详见 05/06/08/09。

### 4.4 纯音频 / 队列
```mermaid
graph LR
  Q[Queue\ncurrent + next] --> LA[loader: 当前曲目]
  Q --> LB[loader: 预取下一曲\n剩余 ≤10s 时]
  LA --> DA[AudioDecoder A]
  LB --> DB[AudioDecoder B]
  DA --> GT[GaplessTrimmer]
  DB --> GT2[GaplessTrimmer]
  GT --> RG[ReplayGain]
  GT2 --> RG2[ReplayGain]
  RG --> XF[Crossfader / 拼接器]
  RG2 --> XF
  XF --> RS[Resampler → EffectChain(EQ…) → TimeStretch → Gain/Duck]
  RS --> RING[PcmRing 2s] --> OUT[AAudio / AudioUnit]
  OUT --> CLK[AudioClock\nitem_boundary → on_item_transition]
```
- 纯音频时 playback 线程节拍 100–200ms（见 16 §10）。
- 系统会话适配（`ferroplayer-media3`、`FerroNowPlayingController`）只读取 `SessionState` 快照与事件，**不**直接访问引擎内部。

## 6. 内存与背压
- PacketQueue：每轨双阈值（字节 + 时长），默认见 05 §7；loader 在超过 `max_buffer` 时 park。
- 解码输出：视频在 playback 线程最多持有 `max_pending_video_frames = 4`（Android 是 output buffer index，iOS 是 CVPixelBuffer 引用）；GopCache 另算（09）。
- 总内存目标：1080p MP4 播放常驻 ≤ 60MB（不含系统解码器内部缓冲）；4K ≤ 120MB。

## 参考
1. Media3 1.10 release notes（dynamic scheduling）：https://github.com/androidx/media/blob/release/RELEASENOTES.md
