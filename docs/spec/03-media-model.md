# 03 · 媒体模型：时间、Packet/Frame/Track/Format、缓冲所有权

## 1. 时间类型
```rust
/// 有理数时间单位：1 tick = num/den 秒。den > 0；num > 0。
#[derive(Copy, Clone, Debug, PartialEq, Eq, Hash)]
pub struct Timebase { pub num: u32, pub den: u32 }
impl Timebase {
    pub const MICROS: Timebase = Timebase { num: 1, den: 1_000_000 };
    pub const NANOS:  Timebase = Timebase { num: 1, den: 1_000_000_000 };
    pub const MPEG_TS: Timebase = Timebase { num: 1, den: 90_000 };
    pub fn from_timescale(ts: u32) -> Timebase;          // MP4 mdhd.timescale
}

/// 某一 timebase 下的时间点/时长。ticks 有符号（ctts/elst 可为负）。
#[derive(Copy, Clone, Debug)]
pub struct MediaTime { pub ticks: i64, pub tb: Timebase }
impl MediaTime {
    pub const Linux 构建机: MediaTime;
    pub fn from_micros(us: i64) -> MediaTime;
    pub fn rescale(self, to: Timebase, rounding: Rounding) -> MediaTime; // i128 中间值，绝不溢出
    pub fn to_micros(self) -> i64;      // Rounding::NearestTiesAway
    pub fn to_nanos(self) -> i64;
    pub fn checked_add(self, d: MediaTime) -> Option<MediaTime>;     // 不同 tb 时先 rescale 到 lcm 或 MICROS
    pub fn cmp_exact(&self, other: &MediaTime) -> Ordering;          // 交叉相乘（i128）精确比较
}
pub enum Rounding { Down, Up, NearestTiesAway, NearestTiesEven }
pub struct TimeRange { pub start: MediaTime, pub end: MediaTime }   // 半开区间 [start, end)
pub struct Rational { pub num: i64, pub den: i64 }                  // 帧率、像素宽高比
```
规则：
- **R1** 帧身份（"这是第几帧"/"是否命中 seek 目标"）**必须**用原轨道 timebase 的整数 ticks 精确比较（`cmp_exact`），禁止用 `f64` 秒。
- **R2** 调度与时钟用 `i64` 微秒（Android release 时用纳秒）。
- **R3** `rescale` 使用 `i128` 中间值：`ticks * from.num * to.den / (from.den * to.num)`，舍入方式显式传入。
- **R4** 对外 Kotlin 用 µs `Long`，Swift 用 `CMTime(value, timescale)`；Swift 转换无损（`timescale = den/num` 当 num==1，否则 rescale 到 `den`）。
- 参考：FFmpeg 的 `av_rescale_q_rnd` 语义 https://ffmpeg.org/doxygen/trunk/group__lavu__math.html （仅借鉴语义，不链接）。

## 2. 格式
```rust
pub enum CodecId { H264, Hevc, Av1, Vp9, Aac, Mp3, Opus, Ac3, Eac3, Flac, Pcm, WebVtt, Cea608, Unknown(u32 /*fourcc*/) }

pub struct VideoFormat {
    pub codec: CodecId,
    pub profile: Option<u32>, pub level: Option<u32>,
    pub width: u32, pub height: u32,               // 编码尺寸（裁剪后）
    pub pixel_aspect: Rational,                    // pasp
    pub rotation_deg: u16,                         // tkhd matrix：0/90/180/270
    pub frame_rate: Option<Rational>,              // 由 stts 推断，VFR 时为 None
    pub bit_depth: u8,                             // 8 / 10
    pub color: ColorInfo,                          // primaries/transfer/matrix/full_range（colr nclx / VUI）
    pub hdr: Option<HdrStaticMetadata>,            // mdcv + clli
    pub codec_config: CodecConfig,                 // 见下
}
pub enum CodecConfig {
    Avc { avcc: Bytes, sps: Vec<Bytes>, pps: Vec<Bytes>, nal_length_size: u8 },
    Hevc { hvcc: Bytes, vps: Vec<Bytes>, sps: Vec<Bytes>, pps: Vec<Bytes>, nal_length_size: u8 },
    Av1 { av1c: Bytes },
    AacAsc { asc: Bytes },                         // AudioSpecificConfig（esds）
    None,
}
pub struct AudioFormat {
    pub codec: CodecId, pub sample_rate: u32, pub channels: u16,
    pub channel_layout: Option<u64>, pub codec_config: CodecConfig,
    pub encoder_delay: u32, pub encoder_padding: u32,  // gapless（elst / iTunSMPB）
}
pub struct TrackInfo {
    pub id: TrackId, pub kind: TrackKind /* Video|Audio|Text */, pub format: TrackFormat,
    pub language: Option<String>, pub label: Option<String>,
    pub timebase: Timebase, pub duration: Option<MediaTime>,
    pub bitrate: Option<u32>, pub is_default: bool,
    pub supported: Support,                        // Supported | Unsupported(reason)：由能力探测填
}
```

## 3. Packet（压缩数据）
```rust
pub struct Packet {
    pub track: TrackId,
    pub data: Bytes,                // bytes::Bytes：引用计数、零拷贝切片（来自 mdat 读缓冲或分片缓冲）
    pub pts: MediaTime,             // 呈现时间（已应用 edit list 与 TimelineMapper）
    pub dts: MediaTime,
    pub duration: MediaTime,
    pub flags: PacketFlags,         // KEYFRAME | DECODE_ONLY | DISCONTINUITY | EOS | CODEC_CONFIG_CHANGED
    pub sample_index: Option<u64>,  // MP4 中的全局样本序号（呈现顺序帧号由 SampleIndex 计算）
    pub config: Option<Arc<CodecConfig>>,  // 中途参数集变化（HLS 换码率）时携带
}
```
- **视频负载格式约定**：demuxer 输出**长度前缀（AVCC/HVCC）**；Android 适配层转换为 Annex-B（MediaCodec 要求起始码），Apple 直接使用长度前缀（`CMSampleBuffer` 要求 AVCC）。TS 来源的 Annex-B 在 demux 阶段统一转为长度前缀，并抽出 SPS/PPS/VPS 生成 `CodecConfig`。
- `DECODE_ONLY` 由 SeekCoordinator 设置，见 09。

## 4. Frame（解码后数据）
```rust
pub struct VideoFrame {
    pub pts: MediaTime, pub duration: MediaTime,
    pub frame_index: Option<u64>,
    pub decode_only: bool,
    pub handle: VideoFrameHandle,
}
pub enum VideoFrameHandle {
    /// MediaCodec 输出缓冲 index；释放必须通过 owner 的 render/drop，Drop 时若未处理 → 自动 drop（不渲染）
    AndroidCodecBuffer { codec: Weak<CodecInner>, index: usize, generation: u32 },
    /// IOSurface 背书的 CVPixelBuffer，持有 +1 retain；Drop 时 CFRelease
    ApplePixelBuffer(CVPixelBufferRef),
    /// 软解/测试：CPU 平面
    Cpu(Arc<CpuImage>),
}
pub struct AudioFrame { pub pts: MediaTime, pub format: PcmFormat, pub samples: PcmBuffer /* 交错 f32 或 i16 */ }
pub struct PcmFormat { pub sample_rate: u32, pub channels: u16, pub sample_type: SampleType /* F32|I16 */ }
```

## 5. 缓冲所有权规则
| 对象 | 所有者 | 跨线程方式 | 释放规则 |
|---|---|---|---|
| `Packet.data` (`Bytes`) | 引用计数 | `Send`；loader → playback | 最后一个引用释放；MediaCodec `queue_input` 时拷贝进 input buffer 后即可释放 |
| MediaCodec output index | `CodecInner`（`generation` 标识 flush 世代） | 回调线程 → playback（SPSC） | 必须恰好调用一次 `AMediaCodec_releaseOutputBuffer(AtTime)`；`flush()` 后旧 `generation` 的 index 作废，Drop 时**不得**再 release |
| `CVPixelBuffer` | `VideoFrameHandle::ApplePixelBuffer` | `Send`（CF 对象线程安全） | Drop 时 `CFRelease`；入队 AVSBDL 时由 `CMSampleBuffer` 再 retain |
| GopCache 帧 | `GopCache` | playback 线程独占 | 超预算 LRU 淘汰；Android 上缓存只能是 **ImageReader/HardwareBuffer** 形式（见 09 §4） |
| PCM | `PcmRing`（rtrb SPSC） | playback 写、音频回调读 | 环形缓冲，容量 = 输出采样率 × 0.5s |
| 平台句柄（ANativeWindow、AVSBDL） | `VideoSink` | 创建于 attach 线程，使用于 playback | `ANativeWindow_acquire/release` 配对；layer 句柄 `retain/release` 配对 |

- 所有句柄类型都实现 `Drop`，且有对应单元测试检查「flush 后旧 index 不被释放」「release 恰好一次」（用 FakeCodec 计数）。
