# 16 · 音频播放（音乐播放器场景，一等公民）

> 2026-12-06 维护者追加范围：FerroPlayer 同时是**音乐播放器引擎**。本文件定义纯音频路径、gapless/crossfade、队列、响度、后台播放、系统媒体会话与锁屏控制、焦点与路由、元数据与封面、低功耗。API 见 01 §7，架构见 02 §7，测试见 11 §9，任务卡见 13 的 **MA** 里程碑。

## 1. 格式与解码策略
| 格式（容器/编码） | 解复用 | 解码（默认） | 兜底 | 许可 / 专利 |
|---|---|---|---|---|
| MP3（`.mp3`，MPEG-1/2 Layer III） | symphonia `bundle-mp3` 的帧解析 + 自写 Xing/Info/VBRI/LAME 头解析 | **symphonia MP3**（Excellent，支持 gapless）[1] | 平台 MediaCodec/AudioConverter | MPL-2.0；MP3 专利已于 2017 年前后全部到期 [2] |
| AAC / M4A（`.m4a`、`.mp4`、`.aac` ADTS） | 自有 MP4 demuxer（04）；ADTS 自写 | **平台**：Android MediaCodec `audio/mp4a-latm`；Apple `AudioConverter`（含 HE-AAC v1/v2、xHE-AAC 视系统） | symphonia AAC-LC（feature `sw-aac`） | 平台承担专利；软件 AAC 仅 LC |
| ALAC（`.m4a`） | 自有 MP4 demuxer | symphonia ALAC | Apple 平台 AudioConverter | Apple ALAC 以 Apache-2.0 开源、免版税 |
| FLAC（`.flac`、Ogg FLAC） | symphonia FLAC / Ogg | **symphonia FLAC**（Excellent，gapless） | 平台 | 免版税 |
| Ogg Vorbis（`.ogg`） | symphonia Ogg | **symphonia Vorbis**（Excellent，gapless） | Android MediaCodec | 免版税 |
| Opus（`.opus`、Ogg/WebM） | symphonia Ogg（解析 `OpusHead`/`OpusTags`） | **平台**：Android MediaCodec `audio/opus`；Apple `AudioConverter` + `kAudioFormatOpus` | `opus-pure`（BSD-3-Clause，纯 Rust，2026-11 v0.2.6，较新需评估）[3] | 免版税（Xiph/IETF RFC 6716） |
| WAV（`.wav`，PCM 8/16/24/32、float、`WAVE_FORMAT_EXTENSIBLE`） | symphonia RIFF | 直通 PCM | — | 无 |
| AIFF / CAF | symphonia（1.0） | 直通 / ALAC | — | 无 |
- 说明：symphonia 0.6 的 Opus 解码器尚未实现（README 状态为 "-"）[1]，因此 Opus 默认走平台解码。
- 内部统一 PCM：`f32` 交错，保留源采样率直到 Resampler（07 §4）。高解析度（24-bit/96k、192k）完整解码后再按设备采样率重采样；Android 14+ 可选 bit-perfect 输出（`AudioMixerAttributes`，1.0 评估）。
- 选择规则：`DecoderPreference::PreferHardware` 对纯音频的含义是「平台优先」；FLAC/Vorbis/MP3/WAV 即使在 PreferHardware 下也默认用 symphonia（平台解码对这些格式没有功耗优势，而 symphonia 的 gapless 与 seek 行为两端一致）。可配置。

## 2. 纯音频播放路径
```
ByteSource → AudioDemuxer(mp3/flac/ogg/wav/mp4/adts) → Packet → AudioDecoder(symphonia | 平台)
  → GaplessTrimmer → ReplayGain → Crossfader(两路混合) → Resampler → TimeStretch → Gain/Duck → PcmRing → AAudio / AudioUnit
```
- 无视频轨时：不创建 VideoDecoder/VideoSink；主时钟 = AudioClock；playback 线程节拍放宽到 **每 100–200ms 唤醒一次**（视频为 ≤10ms），一次批量解码填满 ring。
- `PcmRing` 容量（纯音频）：2s（视频场景 0.5s），减少唤醒次数。

## 3. Gapless
- **目标**：同一张专辑连续曲目之间 **0 个多余样本、0 个丢失样本**（与源无缝拼接后的 PCM 比对，逐样本一致，重采样旁路时）。
- **编码器延迟/填充来源**：
  | 格式 | 来源 |
  |---|---|
  | MP3 | LAME/Xing `Info` 头的 encoder delay（12 bit）与 padding（12 bit），再加解码器固有延迟 529 样本 |
  | AAC/M4A | `elst` media_time（priming，一般 2112 样本）+ `iTunSMPB` 注释（delay/padding/原始长度）；两者冲突时优先 `iTunSMPB` |
  | Opus | `OpusHead.pre_skip`；末尾按最后一页 granule position 截断（RFC 7845）|
  | Vorbis / FLAC / WAV | 由 granule / 总样本数天然精确 |
- **预取**：当前曲目剩余 ≤ `gapless_prefetch_ms = 10_000` 时，loader 开始打开下一曲（demux + 解码器创建 + 解码首个 500ms 到暂存缓冲）。
- **拼接**：当前曲目 EOS 后，下一曲 PCM 直接接在同一个 `PcmRing` 中，**不重开音频输出流**；采样率或声道数不同则 Resampler/Downmix 先转成设备格式，仍不重开流。
- 时钟：AudioClock 在拼接点记录 `item_boundary(frame_pos, next_item_index)`；当设备呈现帧越过该边界时发 `on_item_transition(Reason::Auto)`，`position()` 切换到新曲目时间轴（即事件和 UI 在「真正听到」时切换，而非解码时）。
- 视频曲目之间不保证 gapless（解码器需重建），音频部分尽力无缝。

## 4. Crossfade
- `CrossfadeConfig { duration_ms: 0..=12_000 (默认 0 = 关闭), curve: EqualPower | Linear, skip_for_same_album: bool (默认 true), on_manual_skip: bool (默认 false) }`。
- 实现：在曲目 A 结束前 `duration` 开始解码曲目 B（第二个 AudioDecoder 实例），`Crossfader` 混合：EqualPower 增益 `gA = cos(π/2 · t)`, `gB = sin(π/2 · t)`，`t∈[0,1]`；Linear `gA = 1−t, gB = t`。混合后做软限幅（|x|>1 时 tanh 软削波）。
- A 的「结束」以 trim 后的有效末尾为准；若 A 的剩余不足 `duration`（短曲），crossfade 时长取 `min(duration, len(A)/2, len(B)/2)`。
- 同专辑（album + album_artist 相同且曲号连续）且 `skip_for_same_album` → 使用 gapless 而不交叉淡化。
- 资源：crossfade 期间两路解码，仅音频；视频曲目不做 crossfade。

## 5. 响度与 ReplayGain
- `LoudnessConfig { mode: Off | Track | Album | Auto (默认 Auto), preamp_db: f32 (默认 0.0), prevent_clipping: bool (默认 true), default_gain_db: f32 (无标签时，默认 0.0) }`。`Auto` = 队列中相邻曲目同专辑时用 Album 增益，否则 Track。
- 标签来源：
  | 来源 | 字段 |
  |---|---|
  | Vorbis comments（FLAC/Ogg） | `REPLAYGAIN_TRACK_GAIN`、`REPLAYGAIN_TRACK_PEAK`、`REPLAYGAIN_ALBUM_GAIN`、`REPLAYGAIN_ALBUM_PEAK` |
  | ID3v2 | `TXXX:REPLAYGAIN_*`（大小写不敏感）；`RVA2`（1.0） |
  | MP4 | `----:com.apple.iTunes:replaygain_track_gain` 等 freeform atom |
  | Opus | `R128_TRACK_GAIN`/`R128_ALBUM_GAIN`（Q7.8 dB，参考 −23 LUFS）+ `OpusHead.output_gain`（必须应用）[4] |
- 计算：`gain_db = tag_gain + preamp`（R128 换算到 ReplayGain 2.0 参考 −18 LUFS：`rg = r128 + 5.0`）；`linear = 10^(gain_db/20)`；`prevent_clipping` 时 `linear = min(linear, 1/peak)`。
- 无标签：0.1 用 `default_gain_db`；1.0 提供可选 `LoudnessAnalyzer`（`ebur128` crate，MIT）后台扫描并缓存结果（宿主提供缓存存储回调）。
- 增益变化在曲目边界生效；crossfade 期间两路各自应用。

## 6. 队列（Playlist / Queue）
- 引擎持有 `Queue { items: Vec<MediaItem>, current: usize, repeat: Off|One|All, shuffle: Option<ShuffleOrder> }`；视频与音频共用（视频场景即「播放列表」）。
- `ShuffleOrder`：Fisher–Yates，种子可设定（测试确定性）；开启 shuffle 时当前曲目置于顺序首位；插入的曲目随机插入未播部分。
- 语义（与 Media3 一致，便于 MediaSession 映射）：`next()` 在最后一项且 `repeat=Off` 时无动作；`previous()` 若当前位置 > 3s 则回到本曲开头，否则上一曲（阈值 `max_seek_to_previous_ms = 3000`，与 Media3 默认一致 [5]）。
- 队列修改是命令（入队到 playback 线程），保证与 gapless 预取不竞态：若被移除/移动的是「已预取的下一曲」，丢弃预取重新计算。

## 7. 元数据与封面
- 解析库：`lofty`（MIT OR Apache-2.0，2026-12 v0.26）[6] 统一读取 ID3v1/ID3v2.2–2.4、APEv2、Vorbis comments（含 `METADATA_BLOCK_PICTURE`）、FLAC `PICTURE` block、MP4 `ilst`（`©nam ©ART ©alb aART trkn disk ©day ©gen covr ©lyr cpil` 与 freeform `----`）、RIFF INFO。HLS 内嵌 ID3（TS 中的 timed metadata）在 TS demuxer 中解析为 `TimedMetadata` 事件。
- `MediaMetadata { title, artist, album, album_artist, track_number, track_total, disc_number, disc_total, year, genre, composer, compilation, duration, lyrics (unsynced), artwork: Option<Artwork>, replay_gain: ReplayGainInfo, extras: Vec<(String,String)> }`。
- `Artwork { mime: String, width: u32, height: u32, data: Bytes /* 原始 JPEG/PNG */ }`：优先 front cover（ID3 APIC type 3 / FLAC picture type 3 / MP4 covr 第一张）；大于 `max_artwork_bytes = 2MB` 时不加载原图，只给出 `ArtworkRef` 由宿主按需取。缩放由平台层做（Android `Bitmap`，iOS `UIImage`）。
- 宿主可通过 `MediaItem.metadata_override` 覆盖（流媒体服务通常自带元数据）。
- 「仅读元数据」API：`ferroplayer::probe_metadata(source) -> MediaMetadata`（不创建 Player，供媒体库扫描；带超时与最大读取字节 1MB，封面除外）。

## 8. 后台播放与系统会话
### 8.1 Android
- 提供可选 artifact **`ferroplayer-media3`**：`FerroMedia3Player : androidx.media3.common.SimpleBasePlayer`，把 FerroPlayer 的状态/队列/元数据映射为 Media3 `Player` 接口 [7]。这样可直接使用：
  - `androidx.media3.session.MediaSession` / `MediaSessionService` / `MediaLibraryService`（Android Auto、Wear、蓝牙 AVRCP 控制、`MediaController`）；
  - Media3 默认通知 `DefaultMediaNotificationProvider`（锁屏/通知栏播放控制、封面）。
- 前台服务：宿主声明 `<service android:foregroundServiceType="mediaPlayback">` 与权限 `FOREGROUND_SERVICE`、`FOREGROUND_SERVICE_MEDIA_PLAYBACK`（Android 14 / API 34 起必须声明类型与对应权限）[8]；Android 13+ 通知需要 `POST_NOTIFICATIONS` 运行时权限。`MediaSessionService` 在播放开始时自动 `startForeground`。
- 唤醒锁：`WakeMode.Local`（`PowerManager.PARTIAL_WAKE_LOCK`，播放中持有）/ `WakeMode.Network`（另加 `WifiManager.WifiLock`，流媒体）/ `None`；暂停 > 0s 即释放。
- 依赖说明：`ferroplayer-media3` 依赖 AndroidX Media3 `media3-common`/`media3-session`（Apache-2.0）；核心 AAR 不依赖 Media3。
### 8.2 iOS
- 后台：宿主 `Info.plist` 加 `UIBackgroundModes = [audio]`；AVAudioSession category `.playback`。
- `AVAudioSession` 策略（`AudioSessionPolicy.managed` 时由 Swift 壳设置）：
  | 场景 | category / mode / options | routeSharingPolicy |
  |---|---|---|
  | 音乐 | `.playback` / `.default` / `[]` | `.longFormAudio`（AirPlay 2 长音频路由）[9] |
  | 视频 | `.playback` / `.moviePlayback` / `[]` | `.default` |
  | 混音（不打断其他 app） | `.playback` / `.default` / `.mixWithOthers` | `.default` |
  | 压低他人 | `.playback` / `.default` / `.duckOthers` | `.default` |
- Now Playing：`MPNowPlayingInfoCenter.default().nowPlayingInfo`（`MPMediaItemPropertyTitle/Artist/AlbumTitle/PlaybackDuration/Artwork`、`MPNowPlayingInfoPropertyElapsedPlaybackTime/PlaybackRate/PlaybackQueueIndex/PlaybackQueueCount`）；仅在状态、曲目、速率、seek 变化时更新（系统按速率自行外推进度，**不要**每秒更新）。iOS 13+ 设置 `playbackState`。
- 远程命令：`MPRemoteCommandCenter.shared()` 的 `playCommand`、`pauseCommand`、`togglePlayPauseCommand`、`nextTrackCommand`、`previousTrackCommand`、`changePlaybackPositionCommand`、`skipForwardCommand`/`skipBackwardCommand`（`preferredIntervals = [15]`，与 next/previous 二选一）、`changePlaybackRateCommand`、`changeRepeatModeCommand`、`changeShuffleModeCommand` [10]。由 `FerroNowPlayingController`（Swift，可选启用）统一注册/注销。
### 8.3 一致的会话事件
核心向壳层暴露 `SessionState { playing, item_index, metadata, position, rate, can_next, can_previous, can_seek }` 快照与变更事件；Android Media3 适配器与 iOS Now Playing 控制器都只消费它，不各自推断。

## 9. 焦点、打断与路由
| 事件 | Android | iOS | 引擎动作 |
|---|---|---|---|
| 永久失去焦点 / 其他 app 开始播放 | `AUDIOFOCUS_LOSS` | `interruption .began`（无恢复） | pause，`suppressed = Focus` |
| 短暂失去（来电、导航） | `AUDIOFOCUS_LOSS_TRANSIENT` | `interruption .began` | pause；收到 `GAIN` / `.ended + .shouldResume` 后自动 resume |
| 可压低 | `AUDIOFOCUS_LOSS_TRANSIENT_CAN_DUCK` | （系统自动 duck） | 增益降到 `duck_gain = 0.2`（200ms 斜坡）；API 26+ 若 `setWillPauseWhenDucked(false)` 系统自动 duck，则不重复 |
| 耳机拔出 / 蓝牙断开 | `ACTION_AUDIO_BECOMING_NOISY` | `routeChange` reason `.oldDeviceUnavailable` | pause（不自动恢复） |
| 新设备接入（蓝牙连上） | `AudioDeviceCallback.onAudioDevicesAdded` | `routeChange .newDeviceAvailable` | 不改变播放状态；AAudio/AudioUnit 若断开则重开流（07 §2.3），重新读取延迟（蓝牙 A2DP 典型 150–250ms）并校正 AudioClock |
| 媒体服务重置 | `AudioManager` 服务死亡（罕见） | `mediaServicesWereResetNotification` | 重建音频输出、解码器，从当前位置恢复 |
- 焦点处理默认开启（`handle_audio_focus = true`），`AudioFocusRequest` 用 `AudioAttributes(USAGE_MEDIA, CONTENT_TYPE_MUSIC | MOVIE)`。
- 播放被 `suppressed` 时 `is_playing = false` 但 `play_when_ready` 保持 true（与 Media3 `playbackSuppressionReason` 对齐）。

## 10. 低功耗
| 措施 | 说明 |
|---|---|
| 批量解码 | 纯音频：playback 线程每 100–200ms 醒一次，一次解码 ≥ 500ms 音频 |
| 大缓冲 | `PcmRing` 2s；AAudio `setBufferSizeInFrames` 取 `getBufferCapacityInFrames` 的较大值（≥ 200ms）；iOS `setPreferredIOBufferDuration(0.1)`（音乐模式） |
| AAudio 模式 | 纯音频用 `AAUDIO_PERFORMANCE_MODE_POWER_SAVING`（允许系统走 deep-buffer 路径）[11] |
| 屏幕关闭 | 无 VideoSink 时视频轨（若有）停止解码（只播音频） |
| 网络 | 流媒体音频一次下载更大块（`min_buffer_ms` 纯音频 60s），减少射频唤醒 |
| 暂停 | 暂停 > 60s（可配）关闭音频输出流、释放唤醒锁；恢复时重开（< 150ms） |
| 1.0 | Android 压缩音频 offload（`AudioTrack` offload，API 29+，Media3 已支持）评估；iOS 无对应 API（系统自动） |
- 指标（11 §9）：纯音频 MP3/AAC 播放时，Rust 侧 CPU 平均 < 2%（单大核）、唤醒 ≤ 10 次/秒；30 分钟锁屏播放耗电不高于 Media3/AVPlayer 同条件 × 1.1。

## 11. 音频 seek
- MP3 CBR：按码率计算偏移；VBR：Xing TOC（100 点）粗定位，`SeekMode::Exact` 时从粗定位点向后逐帧扫描到目标帧（并在后台建立帧索引，之后 seek 精确且快）。
- FLAC：`SEEKTABLE` + 帧头二分；Ogg：granule 二分查找（symphonia 已实现）；WAV：直接算偏移；M4A：样本表。
- 所有格式 Exact seek 后按样本裁剪 PCM（样本级精确）。

## 参考
1. Symphonia README（格式/编解码状态表，MPL-2.0）：https://github.com/pdeljanov/Symphonia
2. Fraunhofer IIS：MP3 许可计划终止（2017）：https://www.iis.fraunhofer.de/en/ff/amm/consumer-electronics/mp3.html
3. opus-pure：https://crates.io/crates/opus-pure
4. RFC 7845（Ogg Opus，pre-skip、output gain、R128 标签）：https://www.rfc-editor.org/rfc/rfc7845
5. Media3 `Player.seekToPrevious` 语义：https://developer.android.com/reference/androidx/media3/common/Player#seekToPrevious()
6. lofty：https://crates.io/crates/lofty
7. Media3 `SimpleBasePlayer`：https://developer.android.com/reference/androidx/media3/common/SimpleBasePlayer ；后台播放指南 https://developer.android.com/media/media3/session/background-playback
8. 前台服务类型（mediaPlayback，Android 14 要求）：https://developer.android.com/develop/background-work/services/fgs/service-types#media
9. `AVAudioSession.RouteSharingPolicy.longFormAudio`：https://developer.apple.com/documentation/avfaudio/avaudiosession/routesharingpolicy-swift.enum/longformaudio
10. `MPRemoteCommandCenter`：https://developer.apple.com/documentation/mediaplayer/mpremotecommandcenter ；`MPNowPlayingInfoCenter`：https://developer.apple.com/documentation/mediaplayer/mpnowplayinginfocenter
11. AAudio performance modes：https://developer.android.com/ndk/guides/audio/aaudio/aaudio#performance-mode

## 12. 宿主 App 所需的引擎能力
本地音乐/视频播放器类宿主 App需要下列引擎能力。原则：**引擎提供机制，App 提供策略与 UI**；引擎不含广告、账号、数据库。

### 12.1 媒体库扫描与元数据
- 引擎提供 `MetadataScanner`（Rust，经 UniFFI 暴露）：
  ```rust
  pub struct ScanRequest { pub items: Vec<ScanItem /* uri/path + size + mtime */>, pub want_artwork: ArtworkMode /* None|Thumbnail{max_px}|Full */,
                           pub max_parallel: u8 /* 默认 2，低端机 1 */, pub per_file_timeout_ms: u32 /* 2000 */ }
  pub trait ScanListener: Send + Sync { fn on_item(&self, r: ScanResult); fn on_progress(&self, done: u32, total: u32); fn on_done(&self); }
  pub fn scan(req: ScanRequest, l: Arc<dyn ScanListener>) -> ScanHandle;   // ScanHandle::cancel()
  pub struct ScanResult { pub key: String, pub metadata: Option<MediaMetadata>, pub duration: Option<MediaTime>,
                          pub audio: Option<AudioFormat>, pub has_video: bool, pub gapless: Option<GaplessInfo>,
                          pub replay_gain: ReplayGainInfo, pub thumbnail: Option<Artwork>, pub error: Option<FerroError> }
  ```
  - 增量：App 传入 `(size, mtime)`，引擎不保存状态；App 自己比较数据库决定要扫哪些。
  - 只读头部与标签（≤ 1MB/文件，封面另计）；时长来自容器（MP4 mvhd、FLAC STREAMINFO、Xing、Ogg 末页 granule），**不做全文件解码**。
  - 目标：中端机冷扫描 5,000 首 ≤ 60s（`max_parallel=2`），扫描期间前台播放不卡顿（扫描线程 nice 10 / QoS utility）。
  - 内置歌词：`USLT`（ID3）、`LYRICS`（Vorbis）、`©lyr`（MP4）；同目录 `.lrc` 由 App 读取，引擎提供 `parse_lrc(text) -> Vec<LyricLine{time, text}>`（纯函数）。
- 平台文件发现由 App/壳层完成：Android 用 `MediaStore.Audio/Video`（`READ_MEDIA_AUDIO`/`READ_MEDIA_VIDEO`，API 33+；旧版 `READ_EXTERNAL_STORAGE`）+ `content://` URI；iOS 用 `UIDocumentPickerViewController`/Files 与 App 沙盒（iOS 无法播放 Apple Music DRM 曲目，`MPMediaLibrary` 只能播放用户已同步的非 DRM 文件，作为 1.0 后可选项）。
- 引擎的 `ByteSource` 需支持 Android `content://`：Kotlin 壳以 `ContentResolver.openFileDescriptor(uri, "r")` 取得 fd，经 JNI 传给 Rust `FdSource`（`pread`）。

### 12.2 音效 / EQ 钩子
- 处理链在 Resampler 之后、Gain 之前插入 `EffectChain`：
  ```rust
  pub trait AudioEffect: Send { fn configure(&mut self, sample_rate: u32, channels: u16); fn process(&mut self, buf: &mut [f32]); fn reset(&mut self); fn latency_frames(&self) -> u32 { 0 } }
  pub fn set_effects(&self, chain: EffectChainConfig);   // 原子替换，10ms 交叉淡化，避免爆音
  ```
- 内置效果（纯 Rust，`ferro-engine-audio::fx`）：
  | 效果 | 参数 | 实现 |
  |---|---|---|
  | 图形 EQ | 5/10 段（31Hz–16kHz 倍频程）±12dB；预设（Flat/Rock/Pop/Jazz/Classical/Bass/Vocal…，与竞品同类） | RBJ biquad peaking，Q=1.41，双精度状态 |
  | 参数 EQ（1.0） | 最多 16 段：频率/增益/Q/类型 | RBJ biquad |
  | Bass boost | 0–100% → low-shelf 100Hz +0…+12dB | low-shelf biquad |
  | Virtualizer / 立体声扩展 | 0–100% | M/S 宽度调节 |
  | Reverb（0.2） | 预设 small/medium/large room | Freeverb 类（公有领域算法） |
  | Balance / Mono | −1…1 / bool | 矩阵 |
  | Limiter | 自动（EQ 正增益时启用） | look-ahead 1.5ms 峰值限幅，防止 EQ 削波 |
- 每个输出路由（扬声器/有线/蓝牙）可有独立 EQ 预设：引擎在 `AudioDeviceChanged` 事件中给出 `OutputRoute`，App 决定切换哪套配置。
- 实时安全：效果在 playback 线程（写 ring 之前）处理，不在音频回调里，因此允许较复杂 DSP；参数更新用无锁双缓冲。
- **系统 EQ 兼容（Android）**：AAudio 流用 `AAudioStreamBuilder_setSessionId(AAUDIO_SESSION_ID_ALLOCATE)`（API 28）取得 session id，Kotlin 壳广播 `AudioEffect.ACTION_OPEN_AUDIO_EFFECT_CONTROL_SESSION`（含 `EXTRA_AUDIO_SESSION`、`EXTRA_PACKAGE_NAME`、`EXTRA_CONTENT_TYPE=CONTENT_TYPE_MUSIC`），使 Wavelet 等系统级 EQ 能挂载；停止时广播 `ACTION_CLOSE_AUDIO_EFFECT_CONTROL_SESSION` [12]。
- 频谱可视化钩子（1.0）：`set_visualizer(fft_size, fps)` → 回调 `on_spectrum(&[f32])`（playback 线程计算，≤ 30fps）。

### 12.3 睡眠定时、A-B 循环、速度
- `set_sleep_timer(SleepTimer::After{duration_ms, fade_out_ms: 10_000} | EndOfTrack | AfterTracks(n) | Off)`：到点前 `fade_out_ms` 线性淡出 → pause（不是 stop，便于恢复）→ 事件 `on_sleep_timer_fired`。计时用单调时钟，屏幕关闭与 Doze 下有效（播放时持有 WakeLock）。
- `set_ab_loop(Option<(MediaTime, MediaTime)>)`：样本级精确循环（音频）/帧级（视频）。
- 速度/音高：0.2 起 `set_rate`（保持音高）；`set_pitch(semitones)`（1.0，Sonic 支持音高独立调整）。

### 12.4 Widget / 通知 / 车机
- 全部通过系统会话实现：Android Widget（Glance 或 RemoteViews）读取 `MediaController`（连接 App 的 `MediaSessionService`），无需引擎特殊支持；Android Auto / 车机经 `MediaLibraryService` 浏览树（App 提供）+ 引擎会话；iOS 锁屏/控制中心/CarPlay（需 CarPlay audio entitlement）经 Now Playing + 远程命令。
- 引擎保证 `SessionState` 中的封面、标题、进度、`can_next/can_previous` 在曲目切换「被听到」时刻更新（16 §3），避免通知栏比声音提前切歌。

### 12.5 铃声截取（App 功能，引擎提供无损剪切）
- `export_clip(source, range, dest) -> Result<ExportInfo>`：**不重新编码**的无损剪切：MP3 按帧边界、M4A/AAC 重封装为 M4A（`stts/stsz` 重写）、FLAC 按帧、WAV 直接拷贝；精度为一帧（MP3 26ms、AAC 23ms）。设为铃声由 App 调 `RingtoneManager.setActualDefaultRingtoneUri`（需 `WRITE_SETTINGS` 用户授权）。
- 不提供转码（避免引入编码器及其专利/许可问题）。

## 参考（续）
12. Android `AudioEffect.ACTION_OPEN_AUDIO_EFFECT_CONTROL_SESSION`：https://developer.android.com/reference/android/media/audiofx/AudioEffect#ACTION_OPEN_AUDIO_EFFECT_CONTROL_SESSION
