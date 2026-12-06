# 08 · 时钟与同步

## 1. MediaClock trait
```rust
pub trait MediaClock: Send + Sync {
    fn now_media_us(&self, mono_now_ns: i64) -> i64;   // 当前呈现中的媒体时间
    fn rate(&self) -> f64;
    fn is_running(&self) -> bool;
}
pub enum ClockSource { Audio, System }
```
实现：`AudioClock`、`SystemClock`、`FakeClock`（测试）。`SyncController` 持有当前主时钟并负责切换。

## 2. 主时钟选择
| 情况 | 主时钟 |
|---|---|
| 有可播放音轨且音频输出已启动并拿到 ≥1 个有效时间戳 | **AudioClock** |
| 无音轨、音频被禁用、rate 超出时域伸缩范围、音频设备切换中 | **SystemClock** |
| 起播：音频首个时间戳 200ms 内未到 | 先 SystemClock，拿到后平滑切换（§4.3） |

## 3. AudioClock 数学
记号：`W` = 已写入 ring 的帧对应的媒体时间（随写入推进）；锚点 `(F_k, T_k)` = 硬件报告「第 F_k 帧在单调时间 T_k 呈现」；`sr` = 设备采样率；`base` = 设备帧 0 对应的媒体时间（seek/flush 时重置）；`ρ` = 播放速率（时域伸缩后，设备帧与媒体时间比例为 ρ）。

```
media_at_anchor_us = base_us + (F_k / sr) * 1e6 * ρ
raw_now_us(t)      = media_at_anchor_us + (t - T_k)/1000 * ρ          // 外推
```
- **锚点采样**：Android 每 ≤ 50ms 调 `AAudioStream_getTimestamp`；iOS 每次 render 回调写入 `(累计帧, mHostTime + outputLatency)`。
- **锚点有效性**：新锚点 `(F, T)` 与外推值偏差 `|Δ| > 5ms`（且不是 flush 后第一个）→ 计入 `suspicious`；连续 3 个可疑 → 接受新锚点（真实跳变，如设备延迟变化），否则丢弃单个异常值（ExoPlayer `AudioTimestampPoller` 也有类似校验 [1]）。
- **平滑**：输出 `now_us = raw_now_us + e`，误差项 `e` 每次锚点更新后按 `e ← e·(1-α)`，`α = 0.1`，且单次修正 `|Δe| ≤ 1ms`。保证报告的媒体时间**单调不减**（播放中）。
- **停顿/欠载**：数据回调欠载时设备帧仍在推进但媒体没有推进 → 欠载期间写入的零帧计数 `Z`，`base_us -= Z/sr*1e6*ρ`。
- **暂停**：pause 时冻结 `now_us`（记录 `paused_at_us`），恢复后以新锚点续接；AAudio 只调 `AAudioStream_requestPause`，**不调** `requestFlush`（保留已缓冲 PCM，恢复无缝）；seek 时才 flush。

## 4. 视频同步
### 4.1 判定（每个待显示视频帧）
```
early_us = (frame.pts_us - clock.now_media_us(now)) / ρ - render_lead_us
```
`render_lead_us`：Android = 0（release_ns 已对齐 vsync），iOS = 0（timebase 驱动）；用于平台补偿的配置项。

| 条件（阈值可配，默认值） | 动作 |
|---|---|
| `early_us > 50_000`（50ms） | 保留在 pending，稍后再判 |
| `-30_000 ≤ early_us ≤ 50_000` | **present**（Android 计算 release_ns；iOS 入队 layer） |
| `-500_000 < early_us < -30_000` | **drop**，`dropped += 1` |
| `early_us ≤ -500_000` 连续 ≥ 3 帧 或 解码器输入落后 > 1s | **catch-up**：丢弃队列中直到下一个 sync sample 的所有 packet（不解码），`skipped += n` |
| 无新帧到期 | 无动作（显示面保持上一帧 = 「重复帧」） |

`-30ms` 取自 ExoPlayer 的迟到阈值量级（`MediaCodecVideoRenderer` 对 early < −30ms 的帧丢弃 [2]）；`-500ms` 对应其「严重落后则跳到关键帧」策略。

### 4.2 帧率不匹配
24/25/30fps 内容在 60/90/120Hz 屏：仅靠 vsync 吸附（07 §2.2）即可得到正确的 3:2 等节奏；Android 30+ 通过 `ANativeWindow_setFrameRate` 请求匹配刷新率。

### 4.3 主时钟切换
System → Audio：记录切换瞬间两者差 `d = audio_now - system_now`；若 `|d| ≤ 40ms` 在 500ms 内线性收敛到 AudioClock；若更大，直接切换并发 `on_position_discontinuity(Reason::ClockResync)`（视频按 4.1 自然追帧/等待）。

### 4.4 iOS timebase 重锚
`delta = CMTimebaseGetTime(tb) - audio_now`；`|delta| > 2ms` → `CMTimebaseSetRateAndAnchorTime(tb, ρ, audio_now, host_now)`；`|delta| > 100ms` 视为跳变，先 flush layer 中未显示帧再重锚。

## 5. SyncConfig 默认值
```rust
pub struct SyncConfig {
    pub early_hold_us: i64,      // 50_000
    pub late_drop_us: i64,       // 30_000
    pub late_skip_us: i64,       // 500_000
    pub skip_consecutive: u32,   // 3
    pub anchor_jump_us: i64,     // 5_000
    pub smoothing_alpha: f64,    // 0.1
    pub max_correction_us: i64,  // 1_000
    pub audio_start_timeout_ms: u32, // 200
    pub ios_reanchor_us: i64,    // 2_000
}
```

## 6. 播放速率
- `set_rate(ρ)`：0.1 只允许 1.0（其他返回 `InvalidArgument`）；0.2 起 0.25–4.0。
- 0.5 ≤ ρ ≤ 2.0：音频经 Sonic 时域伸缩，AudioClock 中 ρ 生效；视频阈值按 ρ 缩放（公式中已除以 ρ）。
- ρ 超出：音频静音（停止写 ring），切 SystemClock(ρ)。
- Android：`AMediaFormat` 更新 `operating-rate = fps × ρ`（`AMediaCodec_setParameters`，API 26），避免高倍速时解码器降频。
- 切换速率时 AudioClock 先以当前 media 时间为新 `base` 重置锚点，避免跳变。

## 7. 目标与测量
| 指标 | 目标 | 测量 |
|---|---|---|
| 稳态 A/V 偏差 | p95 ≤ 20ms，max ≤ 45ms | 渲染回执（Android API 33+ `OnFrameRendered`；iOS timebase + 帧 pts）与音频锚点比较，见 11 §5 |
| 起播首帧到有声 | ≤ 100ms 差 | 事件时间戳 |
| seek 后收敛 | 500ms 内回到稳态 | 同上 |
| 参考 | ITU-R BT.1359：可察觉范围约 +45ms（声音超前）/ −125ms（声音滞后）[3] | |

## 参考
1. Media3 `AudioTimestampPoller`：https://github.com/androidx/media/blob/release/libraries/exoplayer/src/main/java/androidx/media3/exoplayer/audio/AudioTimestampPoller.java
2. Media3 `MediaCodecVideoRenderer`：https://github.com/androidx/media/blob/release/libraries/exoplayer/src/main/java/androidx/media3/exoplayer/video/MediaCodecVideoRenderer.java
3. ITU-R BT.1359-1：https://www.itu.int/rec/R-REC-BT.1359
