# 01 · 公开 API（Rust / Kotlin / Swift）

> 原则：**一个语义，三种语言**。Rust `ferroplayer` crate 是唯一真相来源；Kotlin/Swift 由 UniFFI 生成后再包一层符合平台习惯的薄壳（`FerroPlayer.kt` / `FerroPlayer.swift`）。每帧级数据（Surface、像素、PCM）**不经过** UniFFI。

## 1. 生命周期与状态机

```mermaid
stateDiagram-v2
  [*] --> Idle: Player::new
  Idle --> Loading: load(source)
  Loading --> Ready: 首帧可显示 + 缓冲达到 buffer_for_playback
  Loading --> Error: 致命错误
  Ready --> Buffering: 缓冲耗尽
  Buffering --> Ready: 缓冲恢复
  Ready --> Ended: 所有轨道 EOS 且已呈现
  Ended --> Ready: seek
  Ready --> Ready: play/pause/seek/step（play_when_ready 改变）
  Error --> Loading: retry()
  Idle --> Released: release()
  Ready --> Released: release()
  Buffering --> Released: release()
  Ended --> Released: release()
  Error --> Released: release()
  Released --> [*]
```

- `PlaybackState`：`Idle | Loading | Ready | Buffering | Ended | Error | Released`。
- 播放意图与状态分离（借鉴 ExoPlayer 的 `playWhenReady`）：`play()` 只把 `play_when_ready = true`；真正在播 ⇔ `state == Ready && play_when_ready && !suppressed`，对外暴露为 `is_playing`。
- `load()` 合并了「设置源 + prepare」（AVPlayer 风格，减少误用）；替换源时自动清空旧会话。
- `release()` 幂等；之后任何调用返回 `Error::Released`（Kotlin 抛 `IllegalStateException`，Swift 抛 `FerroError.released`）。

## 2. Rust 核心 API

```rust
// crate: ferroplayer（公开 API；内部驱动 Ferro Engine，即 crate ferro-engine）
pub struct Player { /* Arc<Inner>; Send + Sync */ }

impl Player {
    pub fn new(config: PlayerConfig) -> Result<Arc<Player>, FerroError>;

    // ---- 源与生命周期 ----
    pub fn load(&self, source: MediaSource, start: Option<MediaTime>) -> Result<(), FerroError>;
    pub fn retry(&self) -> Result<(), FerroError>;          // 仅 Error 态
    pub fn stop(&self);                                     // 回到 Idle，保留配置与 sink
    pub fn release(&self);                                  // 幂等

    // ---- 播放控制 ----
    pub fn play(&self);
    pub fn pause(&self);
    pub fn seek(&self, position: MediaTime, mode: SeekMode) -> SeekId;
    pub fn step_forward(&self, frames: u32) -> SeekId;       // 仅暂停态有效，否则先 pause
    pub fn step_backward(&self, frames: u32) -> SeekId;
    pub fn set_rate(&self, rate: f32) -> Result<(), FerroError>;   // 0.25..=4.0；0.2 前只允许 1.0
    pub fn set_volume(&self, volume: f32);                  // 0.0..=1.0，线性增益
    pub fn set_muted(&self, muted: bool);
    pub fn set_repeat_mode(&self, mode: RepeatMode);        // Off | One | All

    // ---- 输出面 ----
    pub fn attach_video_output(&self, output: VideoOutput) -> Result<(), FerroError>;
    pub fn detach_video_output(&self);                       // 无输出时视频解码暂停，音频继续

    // ---- 查询（无锁快照，任意线程可调用）----
    pub fn state(&self) -> PlaybackState;
    pub fn is_playing(&self) -> bool;
    pub fn position(&self) -> MediaTime;                    // 当前呈现位置（按主时钟）
    pub fn buffered_position(&self) -> MediaTime;
    pub fn duration(&self) -> Option<MediaTime>;            // Live 为 None
    pub fn seekable_range(&self) -> Option<TimeRange>;      // Live 为 DVR 窗口
    pub fn current_frame_index(&self) -> Option<u64>;       // 仅 MP4 精确；HLS 为 None
    pub fn frame_rate_hint(&self) -> Option<Rational>;
    pub fn video_size(&self) -> Option<VideoSize>;          // 含 pixel aspect ratio 与 rotation
    pub fn tracks(&self) -> Vec<TrackInfo>;
    pub fn selected_tracks(&self) -> TrackSelection;
    pub fn stats(&self) -> PlaybackStats;
    pub fn last_error(&self) -> Option<FerroError>;

    // ---- 轨道选择 ----
    pub fn select_track(&self, id: TrackId) -> Result<(), FerroError>;
    pub fn set_track_constraints(&self, c: TrackConstraints);  // 最大分辨率/码率、语言偏好

    // ---- 队列（音频与视频通用，见 §7）----
    pub fn set_queue(&self, items: Vec<MediaItem>, start_index: usize, start: Option<MediaTime>) -> Result<(), FerroError>;
    pub fn add_items(&self, index: Option<usize>, items: Vec<MediaItem>);   // None = 末尾
    pub fn remove_items(&self, from: usize, to_exclusive: usize);
    pub fn move_item(&self, from: usize, to: usize);
    pub fn next(&self); pub fn previous(&self);
    pub fn seek_to_item(&self, index: usize, position: Option<MediaTime>);
    pub fn set_shuffle(&self, enabled: bool, seed: Option<u64>);
    pub fn queue(&self) -> QueueSnapshot;                   // items、current_index、shuffle order
    pub fn current_metadata(&self) -> Option<MediaMetadata>;
    pub fn session_state(&self) -> SessionState;            // 供 Media3/NowPlaying 适配层
    pub fn set_crossfade(&self, c: CrossfadeConfig);
    pub fn set_loudness(&self, c: LoudnessConfig);
    pub fn set_effects(&self, chain: EffectChainConfig);    // EQ / bass boost / virtualizer / reverb / limiter，见 16 §12.2
    pub fn set_sleep_timer(&self, t: SleepTimer);           // After{ms, fade_out_ms} | EndOfTrack | AfterTracks(n) | Off
    pub fn set_ab_loop(&self, range: Option<TimeRange>);
    pub fn audio_session_id(&self) -> Option<i32>;          // Android：供系统 EQ（ACTION_OPEN_AUDIO_EFFECT_CONTROL_SESSION）

    // ---- 事件 ----
    pub fn add_listener(&self, l: Arc<dyn PlayerListener>) -> ListenerId;
    pub fn remove_listener(&self, id: ListenerId);
}
```

### 2.1 配置与源
```rust
pub struct PlayerConfig {
    pub buffer: BufferConfig,           // 见 05 §7
    pub sync: SyncConfig,               // 见 08 §5
    pub seek: SeekConfig,               // gop_cache_frames 等，见 09
    pub decoder: DecoderPreference,     // HardwareOnly | PreferHardware(默认) | PreferSoftware
    pub network: NetworkConfig,         // connect_timeout_ms=8000, read_timeout_ms=8000, max_retries=3, user_agent, headers
    pub audio: AudioConfig,             // 输出采样率偏好、AudioSessionPolicy（iOS）、usage/content_type（Android）
    pub log_level: LogLevel,
}
pub struct MediaItem { pub id: String, pub source: MediaSource, pub metadata_override: Option<MediaMetadata>,
                       pub clip: Option<TimeRange> }                 // 元数据结构见 16 §7
pub enum MediaSource {
    Url { url: String, headers: Vec<(String, String)>, mime_hint: Option<String> },
    File { path: String },
    Hls { url: String, headers: Vec<(String, String)> },   // 显式 HLS；Url 也会按 .m3u8/MIME 自动识别
    Custom { reader: Arc<dyn ByteSource> },                // 高级：自定义 IO
}
pub enum SeekMode { Exact, PreviousKeyframe, NextKeyframe, ClosestKeyframe }
pub enum VideoOutput {
    #[cfg(target_os = "android")] AndroidSurface(AndroidSurfaceHandle),  // 由 JNI 层从 android.view.Surface 构造
    #[cfg(target_vendor = "apple")] AppleDisplayLayer(AppleLayerHandle), // AVSampleBufferDisplayLayer 的 retained 指针
    Null,                                                                // 测试/仅音频
    Callback(Arc<dyn FrameCallback>),                                    // 测试与截帧（CPU 帧，慢）
}
```

### 2.1.1 与 Player 无关的工具 API
```rust
pub fn probe_metadata(source: MediaSource) -> Result<MediaMetadata, FerroError>;
pub fn scan(req: ScanRequest, l: Arc<dyn ScanListener>) -> ScanHandle;          // 媒体库批量扫描，16 §12.1
pub fn parse_lrc(text: &str) -> Vec<LyricLine>;
pub fn export_clip(source: MediaSource, range: TimeRange, dest: String) -> Result<ExportInfo, FerroError>; // 无损剪切（铃声）
```

### 2.2 事件
```rust
pub trait PlayerListener: Send + Sync {
    fn on_state_changed(&self, state: PlaybackState) {}
    fn on_is_playing_changed(&self, playing: bool) {}
    fn on_ready(&self, info: MediaInfo) {}                    // 时长、轨道、是否可 seek
    fn on_first_frame_rendered(&self, at: MediaTime) {}       // 每次 load/seek 后首帧
    fn on_seek_completed(&self, id: SeekId, landed: MediaTime, frame_index: Option<u64>) {}
    fn on_position_discontinuity(&self, reason: DiscontinuityReason, old: MediaTime, new: MediaTime) {}
    fn on_tracks_changed(&self, tracks: Vec<TrackInfo>, selected: TrackSelection) {}
    fn on_video_size_changed(&self, size: VideoSize) {}
    fn on_variant_switched(&self, from: Option<VariantInfo>, to: VariantInfo, reason: SwitchReason) {}
    fn on_buffering_progress(&self, buffered_until: MediaTime) {}   // 节流：≤ 4 Hz
    fn on_dropped_frames(&self, count: u32, elapsed_ms: u32) {}     // 节流：每 2s 或 ≥ 10 帧汇总
    fn on_warning(&self, w: FerroWarning) {}                  // 可恢复问题（解码器重建、重试网络等）
    fn on_error(&self, e: FerroError) {}                      // 致命，状态已转 Error
    fn on_ended(&self) {}                                     // 队列整体结束（repeat=Off）
    fn on_item_transition(&self, index: usize, reason: TransitionReason) {}  // Auto | Seek | QueueChanged | Repeat
    fn on_queue_changed(&self, q: QueueSnapshot) {}
    fn on_metadata(&self, index: usize, m: MediaMetadata) {} // 解析到元数据/封面时
    fn on_timed_metadata(&self, m: TimedMetadata) {}         // HLS ID3 / ICY（1.0）
    fn on_playback_suppressed(&self, reason: Option<SuppressionReason>) {} // Focus | Interruption | RouteLost
    fn on_sleep_timer_fired(&self) {}
    fn on_output_route_changed(&self, route: OutputRoute) {}  // Speaker | Wired | Bluetooth{name} | Usb | Cast；App 据此切换 EQ 预设
}
```
- 事件**只在一个专用 event 线程**上按序投递（Rust 侧）；Kotlin 壳默认切到 `Looper.getMainLooper()`，Swift 壳默认切到 `MainActor`，两者都可配置。
- 同一事件不会重入：listener 里调用 `player.seek()` 是安全的（命令入队，事件稍后再发）。

### 2.3 错误模型
```rust
pub struct FerroError {
    pub code: ErrorCode,          // 稳定数值，跨语言一致
    pub category: ErrorCategory,  // Source | Network | Parse | Decode | Render | Audio | State | Internal
    pub message: String,          // 英文、面向开发者
    pub recoverable: bool,        // true 表示 retry() 有意义
    pub platform_code: Option<i64>,   // 如 MediaCodec CodecException.errorCode、OSStatus
    pub position: Option<MediaTime>,
}
```

| 范围 | code | 名称 | 典型来源 | recoverable |
|---|---|---|---|---|
| 1xxx 源/IO | 1001 | `SourceNotFound` | 文件不存在、HTTP 404 | 否 |
| | 1002 | `SourcePermissionDenied` | 权限、HTTP 401/403 | 否 |
| | 1003 | `SourceUnsupportedScheme` | 未知 URL scheme | 否 |
| 2xxx 网络 | 2001 | `NetworkTimeout` | connect/read 超时，重试耗尽 | 是 |
| | 2002 | `NetworkConnectionFailed` | DNS/TCP/TLS 失败 | 是 |
| | 2003 | `NetworkHttpStatus` | 其它 4xx/5xx（附 status） | 视状态 |
| | 2004 | `NetworkRangeNotSupported` | 需要 Range 但服务器不支持（仍可顺序播放） | 降级为 warning |
| 3xxx 解析 | 3001 | `ContainerUnsupported` | 非 MP4/TS/HLS | 否 |
| | 3002 | `ContainerMalformed` | box/PES 结构损坏 | 否 |
| | 3003 | `PlaylistMalformed` | m3u8 解析失败 | 否 |
| | 3004 | `KeyLoadFailed` | AES-128 key 获取失败 | 是 |
| | 3005 | `DecryptionFailed` | 解密后数据不合法 | 否 |
| 4xxx 解码 | 4001 | `CodecUnsupported` | 设备没有该 codec/profile/level | 否 |
| | 4002 | `DecoderInitFailed` | `AMediaCodec_configure` / `VTDecompressionSessionCreate` 失败 | 是 |
| | 4003 | `DecoderFailed` | 运行中失败且自动重建已达上限（3 次/30s） | 是 |
| | 4004 | `DecoderResourcesExhausted` | 硬件实例不足（`ERROR_INSUFFICIENT_RESOURCE`） | 是 |
| 5xxx 渲染 | 5001 | `OutputSurfaceInvalid` | Surface 被销毁仍在使用 | 是 |
| 6xxx 音频 | 6001 | `AudioOutputInitFailed` | AAudio/AudioUnit 打开失败 | 是 |
| | 6002 | `AudioSessionInterrupted` | iOS 中断未恢复 | 是 |
| 7xxx 状态 | 7001 | `Released` | release 后调用 | 否 |
| | 7002 | `InvalidArgument` | rate 越界等 | 否 |
| | 7003 | `NotSeekable` | Live 无 DVR 时 seek | 否 |
| 9xxx 内部 | 9001 | `Internal` | bug；附 message | 否 |

Warning（`FerroWarning`，不改变状态）：`DecoderRecreated`、`NetworkRetry{attempt}`、`AudioDeviceChanged`、`SegmentSkipped`、`FellBehindLiveWindow`、`SoftwareDecoderSelected`。

### 2.4 线程保证
| 保证 | 说明 |
|---|---|
| T1 | `Player` 是 `Send + Sync`；所有方法可在任意线程调用，**绝不阻塞超过 1ms**（命令入队到 playback 线程）。 |
| T2 | 查询方法返回最近一次发布的快照（seqlock/ArcSwap），不加全局锁。 |
| T3 | 命令按调用顺序执行；`seek` 合并：未开始执行的旧 seek 被新 seek 取代，被取代的 `SeekId` 仍会收到 `on_seek_completed`（landed=新位置）——不丢回调。 |
| T4 | 事件单线程、有序、不重入；listener 回调中不得长时间阻塞（> 16ms 会记 warning）。 |
| T5 | `release()` 返回前保证所有平台资源（MediaCodec、VT session、AAudio stream、AudioUnit）已释放，最多阻塞 500ms。 |
| T6 | 音频实时回调线程不分配内存、不加锁、不调用 listener。 |

## 3. Kotlin API（`io.ferroplayer`，包名待批）
```kotlin
class FerroPlayer private constructor(...) : AutoCloseable {
  class Builder(context: Context) {
    fun setBufferConfig(c: BufferConfig): Builder
    fun setDecoderPreference(p: DecoderPreference): Builder
    fun setAudioAttributes(usage: Int, contentType: Int): Builder   // AudioAttributes.USAGE_MEDIA 等
    fun setListenerLooper(looper: Looper): Builder                  // 默认 main
    fun build(): FerroPlayer
  }
  fun load(source: MediaSource, startPositionMs: Long? = null)
  fun play(); fun pause(); fun stop(); fun retry(); override fun close() /* = release */
  fun seekTo(positionUs: Long, mode: SeekMode = SeekMode.EXACT): Long      // 返回 seekId
  fun stepForward(frames: Int = 1): Long
  fun stepBackward(frames: Int = 1): Long
  var playbackRate: Float
  var volume: Float
  var isMuted: Boolean
  fun setVideoSurface(surface: Surface?)              // JNI: ANativeWindow_fromSurface
  fun setVideoSurfaceView(view: SurfaceView?)         // 自动跟随 SurfaceHolder.Callback
  fun setVideoTextureView(view: TextureView?)
  val playbackState: PlaybackState; val isPlaying: Boolean
  val currentPositionUs: Long; val bufferedPositionUs: Long; val durationUs: Long? 
  val currentFrameIndex: Long?
  val tracks: List<TrackInfo>
  fun selectTrack(id: TrackId)
  fun stats(): PlaybackStats
  // 队列与音乐
  fun setMediaItems(items: List<MediaItem>, startIndex: Int = 0, startPositionUs: Long? = null)
  fun addMediaItems(index: Int?, items: List<MediaItem>); fun removeMediaItems(from: Int, toExclusive: Int)
  fun moveMediaItem(from: Int, to: Int); fun next(); fun previous(); fun seekToItem(index: Int, positionUs: Long? = null)
  var repeatMode: RepeatMode; var shuffleEnabled: Boolean
  var crossfade: CrossfadeConfig; var loudness: LoudnessConfig
  val currentMetadata: MediaMetadata?
  fun addListener(l: FerroPlayer.Listener); fun removeListener(l: FerroPlayer.Listener)
  interface Listener { /* 与 Rust PlayerListener 一一对应，默认空实现 */ }
}
class FerroException(val code: Int, val category: ErrorCategory, message: String,
                     val recoverable: Boolean, val platformCode: Long?) : Exception(message)
```
- 时间单位：Kotlin 侧统一 **微秒 `Long`**（与 ExoPlayer 内部一致，避免毫秒精度不足以表达帧位置）；另提供 `...Ms` 便捷扩展。
- `PlayerView`（可选 artifact `ferroplayer-ui`）：`SurfaceView` 子类 + 宽高比适配，不含控制条。
- 生命周期：建议在 `onStop` 调 `pause()`；`onDestroy` 调 `close()`。Surface 销毁时引擎自动 `detach_video_output`，音频继续。

## 4. Swift API（`FerroPlayer` 模块）
```swift
public final class FerroPlayer: @unchecked Sendable {
  public init(configuration: FerroPlayer.Configuration = .init()) throws
  public func load(_ source: MediaSource, startAt: CMTime? = nil) throws
  public func play(); public func pause(); public func stop(); public func retry() throws
  public func release()
  @discardableResult public func seek(to time: CMTime, mode: SeekMode = .exact) -> SeekID
  @discardableResult public func stepForward(by frames: Int = 1) -> SeekID
  @discardableResult public func stepBackward(by frames: Int = 1) -> SeekID
  public var rate: Float { get set }
  public var volume: Float { get set }
  public var isMuted: Bool { get set }
  public func attach(to layer: AVSampleBufferDisplayLayer)
  public func detachVideoOutput()
  public var state: PlaybackState { get }
  public var isPlaying: Bool { get }
  public var currentTime: CMTime { get }       // 用 CMTime 保留有理数精度
  public var duration: CMTime? { get }
  public var currentFrameIndex: Int64? { get }
  public var tracks: [TrackInfo] { get }
  public func select(track: TrackID) throws
  public var stats: PlaybackStats { get }
  // 队列与音乐
  public func setQueue(_ items: [MediaItem], startIndex: Int = 0, startAt: CMTime? = nil) throws
  public func insert(_ items: [MediaItem], at index: Int?); public func removeItems(_ range: Range<Int>)
  public func moveItem(from: Int, to: Int); public func next(); public func previous()
  public var repeatMode: RepeatMode { get set }; public var isShuffleEnabled: Bool { get set }
  public var crossfade: CrossfadeConfig { get set }; public var loudness: LoudnessConfig { get set }
  public var currentMetadata: MediaMetadata? { get }
  public var events: AsyncStream<PlayerEvent> { get }        // 首选
  public func addListener(_ l: FerroPlayerListener) -> ListenerToken  // 兼容回调风格
}
public struct FerroError: Error { public let code: Int; public let category: ErrorCategory
  public let message: String; public let recoverable: Bool; public let platformCode: Int64? }
public final class FerroPlayerView: UIView { public var player: FerroPlayer? }  // layerClass = AVSampleBufferDisplayLayer
```
- Swift 侧时间用 `CMTime`（`value/timescale` 与内部 `MediaTime` 无损互转）。
- `AVAudioSession` 管理：默认 `.playback` category，`Configuration.audioSessionPolicy = .managed | .manual`；`.managed` 时壳层处理 `interruptionNotification` 与 `routeChangeNotification` 并通知核心。

## 4.5 音频相关配置
`PlayerConfig` 另含：`audio_focus: AudioFocusPolicy { handle: bool (默认 true), duck_gain: f32 (0.2), pause_on_noisy: bool (true) }`、`crossfade: CrossfadeConfig`、`loudness: LoudnessConfig`、`gapless_prefetch_ms: u32 (10_000)`、`wake_mode: None|Local|Network`（Android）、`audio_session: Music | Movie | Mixable | DuckOthers`（iOS 映射见 16 §8.2）、`pause_release_output_after_ms: u32 (60_000)`。
Kotlin 额外 artifact：`ferroplayer-media3`（`FerroMedia3Player : SimpleBasePlayer`，配合 `MediaSessionService`）；Swift 额外类型：`FerroNowPlayingController(player:)`（注册 MPRemoteCommandCenter、维护 MPNowPlayingInfoCenter）。

## 5. 与 ExoPlayer / AVPlayer 映射
| FerroPlayer | ExoPlayer (Media3) | AVPlayer | 说明 |
|---|---|---|---|
| `Player::new(config)` | `ExoPlayer.Builder(ctx).build()` | `AVPlayer()` | |
| `load(source, start)` | `setMediaItem(item, startMs)` + `prepare()` | `replaceCurrentItem(with: AVPlayerItem(url:))` | 合并为一步 |
| `play()` / `pause()` | `play()` / `pause()`（设 `playWhenReady`） | `play()` / `pause()`（设 `rate`） | |
| `state()` | `getPlaybackState()`：IDLE/BUFFERING/READY/ENDED | `currentItem.status` + `timeControlStatus` | 我们多 Loading/Error/Released |
| `is_playing()` | `isPlaying()` | `timeControlStatus == .playing` | |
| `seek(t, Exact)` | `setSeekParameters(EXACT)` + `seekTo` | `seek(to:toleranceBefore:.zero,toleranceAfter:.zero)` | |
| `seek(t, PreviousKeyframe)` | `SeekParameters.PREVIOUS_SYNC` | `toleranceBefore: .positiveInfinity, toleranceAfter: .zero` | 近似 |
| `seek(t, NextKeyframe)` | `SeekParameters.NEXT_SYNC` | —（无直接对应） | |
| `seek(t, ClosestKeyframe)` | `SeekParameters.CLOSEST_SYNC` | 默认容差 seek | |
| `step_forward(n)` | 无（需 `seekTo(pos+frameDur)` 近似） | `AVPlayerItem.step(byCount: n)` | 我们是帧精确 |
| `step_backward(n)` | 无 | `step(byCount: -n)`（依赖 `canStepBackward`） | 我们保证可用（MP4） |
| `set_rate(r)` | `setPlaybackSpeed(r)` | `rate = r` / `defaultRate` | |
| `set_volume(v)` | `setVolume(v)` | `volume = v` | |
| `attach_video_output` | `setVideoSurface` / `setVideoSurfaceView` | `AVPlayerLayer(player:)` | |
| `tracks()` / `select_track` | `getCurrentTracks()` / `TrackSelectionParameters` | `AVMediaSelectionGroup` / `select(_:in:)` | |
| `set_track_constraints` | `setMaxVideoSize`/`setMaxVideoBitrate` | `preferredPeakBitRate` / `preferredMaximumResolution` | |
| `PlayerListener` | `Player.Listener` | KVO + `NotificationCenter`（`AVPlayerItemDidPlayToEndTime` 等） | |
| `FerroError.code` | `PlaybackException.errorCode`（ERROR_CODE_*） | `AVError` / `NSError` | 我们给出跨平台稳定码 |
| `stats()` | `AnalyticsListener` / `DecoderCounters` | `AVPlayerItemAccessLog` / `ErrorLog` | |
| `current_frame_index()` | 无 | 无 | FerroPlayer 特有 |
| `set_queue(items, i, t)` | `setMediaItems(items, i, t)` | `AVQueuePlayer(items:)` | |
| `add_items` / `remove_items` / `move_item` | `addMediaItems` / `removeMediaItems` / `moveMediaItem` | `insert(_:after:)` / `remove(_:)` | AVQueuePlayer 无 move |
| `next()` / `previous()` | `seekToNext()` / `seekToPrevious()` | `advanceToNextItem()` / — | |
| `set_repeat_mode(All)` / `set_shuffle` | `setRepeatMode(REPEAT_MODE_ALL)` / `setShuffleModeEnabled` | 无（需自实现） | |
| `on_item_transition` | `onMediaItemTransition` | `AVPlayerItemDidPlayToEndTime` + `currentItem` KVO | |
| `MediaMetadata` | `MediaMetadata` | `AVMetadataItem` / `commonMetadata` | |
| gapless | 内置（MP3 LAME、iTunSMPB） | `AVQueuePlayer` 部分支持 | 我们保证逐样本 |
| crossfade | 无 | 无 | FerroPlayer 特有 |
| ReplayGain | 无（需自实现 AudioProcessor） | 无 | FerroPlayer 特有 |
| `ferroplayer-media3` | `MediaSession` + `MediaSessionService` | `MPNowPlayingInfoCenter` + `MPRemoteCommandCenter` | 系统会话 |

参考：Media3 `SeekParameters` 文档 https://developer.android.com/reference/androidx/media3/exoplayer/SeekParameters ；`AVPlayerItem.step(byCount:)` https://developer.apple.com/documentation/avfoundation/avplayeritem/step(bycount:) ；`AVPlayer.seek(to:toleranceBefore:toleranceAfter:)` https://developer.apple.com/documentation/avfoundation/avplayer/seek(to:tolerancebefore:toleranceafter:)

## 6. API 稳定性
- 0.x：允许破坏性变更，每次在 CHANGELOG 标注。
- 1.0 起：Rust 遵循 semver；Kotlin/Swift 公开符号用 `binary-compatibility-validator`（Kotlin）与 `swift-api-digester`（Swift）在本地闸门 `tools/check.sh --full` 中检查（不用 CI，10 §6）。
- 错误码数值一经发布永不复用。
