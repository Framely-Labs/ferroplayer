# 07 · 渲染与音频输出

## 1. VideoSink trait
```rust
pub trait VideoSink: Send {
    /// 在 release_at_ns（CLOCK_MONOTONIC / mach host time 换算后的 ns）附近显示该帧
    fn present(&mut self, frame: VideoFrame, release_at_ns: i64) -> Result<(), RenderError>;
    fn drop_frame(&mut self, frame: VideoFrame);        // 不显示，释放资源
    fn show_now(&mut self, frame: VideoFrame) -> Result<(), RenderError>;  // 步进/seek 完成/暂停态刷新
    fn flush(&mut self, keep_last_image: bool);
    fn vsync_period_ns(&self) -> Option<i64>;
    fn next_vsync_ns(&self, after_ns: i64) -> Option<i64>;  // 用于对齐
    fn rendered_feedback(&mut self) -> Vec<RenderedFrame>;  // (pts, actual_present_ns)，用于统计
}
```

## 2. Android
### 2.1 输出面
| 视图 | 取 Surface 的方式 | 特点 | 默认 |
|---|---|---|---|
| `SurfaceView` | `SurfaceHolder.Callback.surfaceCreated(holder)` → `holder.surface` | 独立图层、HWC 合成、省电、HDR 直通、DRM 安全输出 | ✅ |
| `TextureView` | `SurfaceTextureListener.onSurfaceTextureAvailable` → `Surface(surfaceTexture)` | 可做动画/变换/截屏，多一次 GPU 合成 | 可选 |
| 裸 `Surface` | 宿主自给 | 供高级用户（如 GLES 外部纹理） | 可选 |

- JNI：`ANativeWindow_fromSurface(env, surface)`（获得 +1 引用）→ `VideoOutput::AndroidSurface`；detach 或 `surfaceDestroyed` 时**同步**通知核心（JNI 调用阻塞直到解码器已 `setOutputSurface` 到占位面或停止），再 `ANativeWindow_release`。这是避免「Surface 已销毁仍渲染」崩溃的关键（ExoPlayer 同样在 `surfaceDestroyed` 中阻塞等待）。
- `SurfaceView` 尺寸：Kotlin 壳根据 `on_video_size_changed`（含 pixel aspect、rotation）设置 `AspectRatioFrameLayout` 式布局；MediaCodec 输出旋转由 `KEY_ROTATION` 交给系统处理（API 23+ 支持）。

### 2.2 帧释放与 vsync 对齐
- 帧率匹配：`ANativeWindow_setFrameRate(window, fps, ANATIVEWINDOW_FRAME_RATE_COMPATIBILITY_FIXED_SOURCE)`（API 30）提示系统切换刷新率（如 24fps 内容→ 120Hz 屏 120/24=5 整除）。
- vsync 源：Kotlin 壳在主线程注册 `Choreographer.postFrameCallback`，或 Rust 端通过 `AChoreographer_postFrameCallback64`（API 29）在一个 looper 线程上获取 `frameTimeNanos`，计算 `vsync_period`（中位数，窗口 10 帧）。API 33+ 用 `AChoreographer_postVsyncCallback` 的 `ExpectedPresentationTimeNanos` 更准 [1]。
- 释放时间计算（与 ExoPlayer `VideoFrameReleaseHelper` 同思路 [2]）：
  ```
  target_ns   = now_ns + (frame_pts_us - clock_now_us) * 1000 / rate
  snapped_ns  = 最近的 vsync 时刻 (>= target_ns - vsync/2)
  release_ns  = snapped_ns - vsync_period * 0.8      // 提前约一个 vsync 提交给 SurfaceFlinger
  ```
- 视频轨无音频时同样适用（clock = SystemClock）。

### 2.3 AAudio 输出
```
builder = AAudio_createStreamBuilder
AAudioStreamBuilder_setDirection(OUTPUT)
AAudioStreamBuilder_setSharingMode(AAUDIO_SHARING_MODE_SHARED)
AAudioStreamBuilder_setPerformanceMode(AAUDIO_PERFORMANCE_MODE_NONE)   // 视频播放不需要 LOW_LATENCY，省电
AAudioStreamBuilder_setFormat(AAUDIO_FORMAT_PCM_FLOAT)
AAudioStreamBuilder_setChannelCount(2)            // 0.1：>2 声道下混到立体声
AAudioStreamBuilder_setSampleRate(0)              // 不指定 → 设备原生采样率，避免系统重采样；我们自己重采样
AAudioStreamBuilder_setUsage(AAUDIO_USAGE_MEDIA)               // API 28
AAudioStreamBuilder_setContentType(AAUDIO_CONTENT_TYPE_MOVIE)  // API 28
AAudioStreamBuilder_setDataCallback(cb) / setErrorCallback(err_cb)
AAudioStreamBuilder_openStream → AAudioStream_setBufferSizeInFrames(burst * 4，≥ 40ms)
```
- 数据回调：从 `PcmRing` 拷贝 `numFrames`，不足补零并计数 `underruns`；返回 `AAUDIO_CALLBACK_RESULT_CONTINUE`。
- 时钟：playback 线程每 ≤ 50ms 调一次 `AAudioStream_getTimestamp(CLOCK_MONOTONIC, &framePos, &timeNs)`（API 26）[3]，得到「第 framePos 帧在 timeNs 呈现」的锚点，交给 AudioClock（08）。返回 `AAUDIO_ERROR_INVALID_STATE`（刚启动时常见）→ 用 `AAudioStream_getFramesRead` + 估计延迟兜底。
- 断开（耳机拔出/蓝牙切换）：error callback 收到 `AAUDIO_ERROR_DISCONNECTED` → **不得在回调里重开**；投递命令到 playback 线程：关闭旧流、按新设备重开、重设重采样器，AudioClock 以「已写入的媒体时间」为基准续接；发 warning `AudioDeviceChanged`。
- 回退：`openStream` 失败或设备在 `quirks.toml` 黑名单 → JNI 创建 `AudioTrack`（`ENCODING_PCM_FLOAT`、`MODE_STREAM`、`PERFORMANCE_MODE_NONE`），写线程推送数据；时钟用 `AudioTrack.getTimestamp(AudioTimestamp)`。
- 音频焦点与 becoming-noisy：由 Kotlin 壳处理（`AudioManager.requestAudioFocus(AudioFocusRequest)`、`ACTION_AUDIO_BECOMING_NOISY` → pause），可通过 `Builder.setHandleAudioFocus(false)` 关闭。

## 3. iOS
### 3.1 AVSampleBufferDisplayLayer（默认路径）
- 每帧：`CMVideoFormatDescriptionCreateForImageBuffer(pixelBuffer)`（按格式缓存）→ `CMSampleBufferCreateReadyWithImageBuffer(pixelBuffer, fmt, timing{pts})`。
- 入队 API：iOS 17+ 用 `layer.sampleBufferRenderer`（`AVSampleBufferVideoRenderer`）的 `enqueue(_:)`；iOS 15–16 用 `layer.enqueue(_:)`（iOS 18 起已标记为 deprecated）[4]。
- **时间控制**：给 layer 设置 `controlTimebase`：`CMTimebaseCreateWithSourceClock(CMClockGetHostTimeClock())`；
  - 播放：`CMTimebaseSetRateAndAnchorTime(tb, rate, mediaTime=clock_now, hostTime=now)`；之后每 ≤ 100ms 比较 timebase 时间与 AudioClock，偏差 > 2ms 则重新锚定（08 §4）。
  - 暂停/步进：rate = 0，`CMTimebaseSetTime(tb, frame_pts)`，入队该帧（附加 `kCMSampleAttachmentKey_DisplayImmediately = true`）。
- 提前量：保持 layer 内排队 ≤ 3 帧（`isReadyForMoreMediaData` 为 false 时停止）；**丢帧在入队前完成**（迟到帧不送给 layer）。
- flush：seek 时 `flush()`（保留最后一帧）；stop/换源时 `flushAndRemoveImage()`。
- 状态：观察 `layer.status == .failed`（读 `layer.error`）→ `OutputSurfaceInvalid`；`requiresFlushToResumeDecoding == true`（iOS 14+，回到前台后）→ flush 并从当前位置重新送帧 [5]。
- HDR：10-bit P010 buffer 附带 `kCVImageBufferTransferFunctionKey`/`ColorPrimaries`/`YCbCrMatrix` attachments（来自 VT 输出，原样保留）；layer 自动做 EDR（1.0 验证）。

### 3.2 Metal 路径（1.0）
`CVMetalTextureCacheCreateTextureFromImage` 取 Y/CbCr 平面 → YUV→RGB 着色器（BT.601/709/2020 矩阵，视频/全范围）→ `CAMetalLayer`，以 `CADisplayLink`（`preferredFrameRateRange`）驱动。仅当用户需要自定义渲染时启用。

### 3.3 AudioUnit RemoteIO
```
AudioComponentDescription{ type: kAudioUnitType_Output, subType: kAudioUnitSubType_RemoteIO, manufacturer: kAudioUnitManufacturer_Apple }
AudioComponentInstanceNew → AudioUnitSetProperty(kAudioUnitProperty_StreamFormat, Input scope, bus 0,
    ASBD{ mSampleRate: AVAudioSession.sampleRate, kAudioFormatLinearPCM, kAudioFormatFlagIsFloat|IsPacked, 2ch, 32bit })
AudioUnitSetProperty(kAudioUnitProperty_SetRenderCallback, Input scope, bus 0, render_cb)
AudioUnitInitialize → AudioOutputUnitStart
```
- render 回调：从 `PcmRing` 拷贝 `inNumberFrames`；记录 `inTimeStamp->mHostTime` 与累计帧数作为锚点（原子写入）。
- 呈现时间 = `mHostTime`（换算 ns）+ `AVAudioSession.outputLatency`（路由变化时重新读取）。**校准**：M4 中用回环测量（11 §5）确认是否还需加 `ioBufferDuration`，结果写进常量表。
- `AVAudioSession`：壳层设 `.playback` + `.moviePlayback` mode；`interruptionNotification`（began → 引擎 pause；ended 且 `shouldResume` → play）；`routeChangeNotification`（`oldDeviceUnavailable` → pause，这与系统播放器行为一致）；`mediaServicesWereResetNotification` → 重建 AudioUnit 与 VT session。

## 4. 音频处理链（两端共用，Rust）
```
AudioDecoder(PCM, 源格式) → Downmix/ChannelMap → Resampler(源率→设备率) → TimeStretch(rate≠1) → Gain(volume, 10ms 斜坡) → PcmRing(f32 交错)
```
- 内部格式：`f32` 交错。i16 输入按 `/32768.0` 转换。
- 下混（0.1）：5.1→2.0 按 ITU-R BS.775 系数：`L = FL + 0.707·C + 0.707·SL`，`R = FR + 0.707·C + 0.707·SR`，LFE 丢弃，结果乘 `1/(1+0.707+0.707)` 防削波。
- 重采样：`rubato`（MIT）`SincFixedIn`（sinc_len 128、Blackman-Harris、oversampling 128）；源率 = 设备率时旁路。重采样器的延迟（`output_delay()`）计入 AudioClock。
- 变速（0.2）：Sonic 算法（WSOLA 类、Apache-2.0，ExoPlayer 内置同算法 [6]）移植为 safe Rust，保持音高；范围 0.5×–2.0×（API 允许 0.25–4.0，超出 0.5–2.0 时静音并以 SystemClock 驱动）。
- 音量：线性增益，改变时 10ms 线性斜坡；mute = 增益 0（保留时钟推进）。
- gapless：按 `encoder_delay/padding` 裁掉首尾样本（MP4 elst / iTunSMPB）。

## 5. 测试钩子
- `NullVideoSink`：记录 `(pts, release_at_ns)`；`RecordingAudioSink`：按 FakeClock 消耗 PCM 并报告「呈现时间」，可注入固定延迟/抖动/欠载。

## 参考
1. NDK Choreographer：https://developer.android.com/ndk/reference/group/choreographer
2. Media3 `VideoFrameReleaseHelper`：https://github.com/androidx/media/blob/release/libraries/exoplayer/src/main/java/androidx/media3/exoplayer/video/VideoFrameReleaseHelper.java
3. AAudio `AAudioStream_getTimestamp`：https://developer.android.com/ndk/reference/group/audio#aaudiostream_gettimestamp
4. `AVSampleBufferDisplayLayer.sampleBufferRenderer`：https://developer.apple.com/documentation/avfoundation/avsamplebufferdisplaylayer/samplebufferrenderer
5. `requiresFlushToResumeDecoding`：https://developer.apple.com/documentation/avfoundation/avsamplebufferdisplaylayer/requiresflushtoresumedecoding
6. Sonic（Bill Cox）：https://github.com/waywardgeek/sonic ；Media3 `SonicAudioProcessor`：https://developer.android.com/reference/androidx/media3/common/audio/SonicAudioProcessor
7. Android AAudio 指南：https://developer.android.com/ndk/guides/audio/aaudio/aaudio
