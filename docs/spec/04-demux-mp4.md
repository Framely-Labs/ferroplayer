# 04 · MP4 / fMP4 解复用

依据：ISO/IEC 14496-12（ISOBMFF）、14496-14（MP4）、14496-15（AVC/HEVC 封装）。底层 box 编解码使用 `mp4-atom`（MIT OR Apache-2.0，2026-11 仍在更新）[1]；样本表与时间轴逻辑自写。

## 1. 接口
```rust
pub trait Demuxer: Send {
    fn open(&mut self, src: &mut dyn ByteSource) -> Result<MediaInfo, FerroError>;  // 解析到可播放为止
    fn tracks(&self) -> &[TrackInfo];
    fn next_packet(&mut self, src: &mut dyn ByteSource) -> Result<Option<Packet>, FerroError>; // 跨轨按 dts 交错
    fn seek(&mut self, target: MediaTime, mode: SeekMode) -> Result<SeekPoint, FerroError>;
    fn sample_index(&self, track: TrackId) -> Option<&SampleIndex>;   // fMP4 未全部读入时为部分索引
}
pub struct SeekPoint { pub keyframe_pts: MediaTime, pub keyframe_dts: MediaTime, pub byte_offset: u64 }
```

## 2. 打开流程（渐进式 MP4）
1. 顺序读顶层 box 头（`size`、`type`；`size==1` 读 64-bit largesize；`size==0` 表示到文件尾）。
2. 遇到 `ftyp` 记录 brand；`moov` 全量读入内存（上限 64MB，超出报 `ContainerMalformed`）。
3. `moov` 在尾部（未 faststart）：HTTP 源用 Range 请求跳到 `mdat` 之后；不支持 Range 时报 warning `NetworkRangeNotSupported` 并顺序读完（上限 256MB）。
4. 有 `mvex` → fMP4 模式（§5）。
5. 对每个 `trak` 构建 `SampleIndex`（§3），填 `TrackInfo`。

需支持的 box：`ftyp moov mvhd trak tkhd edts elst mdia mdhd hdlr minf stbl stsd(avc1/avc3/hvc1/hev1/av01/mp4a/Opus/ac-3/ec-3/wvtt) avcC hvcC av1C esds dOps pasp colr mdcv clli btrt stts ctts stss stsc stsz stz2 stco co64 sgpd sbgp mvex trex mehd moof mfhd traf tfhd tfdt trun sidx mdat free skip udta meta`。未知 box 一律跳过（宽容解析）。

## 3. SampleIndex
```rust
pub struct SampleIndex {
    pub timebase: Timebase,
    pub entries: Vec<SampleEntry>,          // 解码顺序
    pub sync: Vec<u32>,                     // sync sample 在 entries 中的下标（升序）
    pub pts_order: Vec<u32>,                // 呈现顺序 → entries 下标（用于 frame_index）
    pub edit: EditMapping,
}
#[repr(C)] pub struct SampleEntry { pub offset: u64, pub size: u32, pub dts: i64, pub cts_offset: i32, pub duration: u32, pub flags: u8 }
```
- 内存：每样本 32 字节；2 小时 60fps 视频 432,000 样本 ≈ 13.8MB，可接受。
- 构建：`stts` 展开 dts；`ctts` 给 cts_offset（version 0 无符号、version 1 有符号；version 0 值 > i32::MAX 时按有符号重解释——兼容常见错误文件）；`stsc + stco/co64 + stsz` 展开 offset/size；`stss` 缺失 ⇒ 所有样本都是 sync；HEVC 用 `sgpd/sbgp` 的 `sync`/`rap ` 组识别 CRA（open GOP）。
- **frame_index** = 样本在 `pts_order` 中的位置（呈现顺序），edit list 剔除的样本不计数。

## 4. Edit list（elst）
- 只支持最常见形态：**最多 1 个空编辑 + 1 个正常编辑**；`media_rate` 必须 1.0。其它形态 → warning 并忽略 elst。
- 正常编辑 `media_time = M`、`segment_duration = S`（movie timescale）：呈现时间 `pts = (dts + cts_offset) - M`；`pts < 0` 的样本标记 `DECODE_ONLY`（用于 B 帧 priming，音频则在 PCM 中裁掉对应样本，实现 gapless）。
- 空编辑（`media_time = -1`）：整体 pts 加上 `S`（rescale 到 track timebase）。
- `duration = min(Σ stts, S)`。
- 测试必须覆盖：ffmpeg 生成的 B 帧文件（典型 `elst media_time = 2*frame_duration`）、iPhone 录像（`elst` + 负 ctts version 1）。

## 5. fMP4
- `trex` 提供默认值；每个 `moof/traf`：`tfhd`（base_data_offset、default-base-is-moof、默认 duration/size/flags）→ `tfdt.baseMediaDecodeTime` → `trun`（逐样本 duration/size/flags/cts_offset，`data_offset` 相对 moof 或 base）。
- 样本 sync 判断：`sample_flags` 中 `sample_depends_on == 2` 或 `sample_is_non_sync_sample == 0`。
- `sidx` 存在时用于 seek 的分片定位（无需扫描）；否则渐进扫描 `moof` 头建立部分索引。
- HLS fMP4：init 段（`#EXT-X-MAP`）只含 `moov`，媒体段 `moof+mdat`；`Mp4Demuxer::push_fragment(bytes)` API 供 HLS 调用。

## 6. 输出与交错
- `next_packet` 选择所有轨道中 **dts（rescale 到 µs）最小** 的下一个样本，保证解码器喂入不饿死。
- 读取策略：同一 chunk 内的连续样本合并为一次 `read_at`（最大 1MB），切成 `Bytes` 切片。
- 视频输出长度前缀格式；若 `nal_length_size != 4` 也原样传递并在 `CodecConfig` 标明。

## 7. Seek
- `seek(target, mode)`：在 `sync` 中二分查找 pts ≤ target 的最后一个（Previous）/ ≥ target 的第一个（Next）/ 两者中距离较近（Closest）/ Exact 同 Previous。
- open GOP（HEVC CRA）：Exact 模式若命中 CRA，额外后退一个 sync（保证 RASL 可解码）或者丢弃 RASL（按 `DecoderCaps.handles_rasl_skip`）。
- 多轨：以视频轨的关键帧时间为准，音频轨定位到 ≤ keyframe_pts 的样本（音频样本都是 sync）。

## 8. 错误与宽容
| 情况 | 处理 |
|---|---|
| box size 越界 | `ContainerMalformed`（box 路径写进 message，如 `moov/trak[1]/mdia/minf/stbl/stsz`） |
| `stsz` 与 `stts` 样本数不一致 | 取较小值，warning |
| chunk offset 超出文件大小 | 截断样本表到最后一个合法样本，warning |
| 未知 codec fourcc | 轨道 `supported = Unsupported`，其他轨照常播放 |
| 空 `mdat`/0 样本轨 | 忽略该轨 |

## 9. 测试
见 11 §3：对每个语料文件，`ferro-probe --packets --json` 输出必须与 `ffprobe -show_packets -of json` 在 `pts/dts/size/flags(K)` 上逐包一致（时间以 track timebase ticks 比较）。fuzz 目标 `fuzz_mp4_open`、`fuzz_mp4_fragment`。

## 参考
1. mp4-atom：https://crates.io/crates/mp4-atom
2. Apple QuickTime File Format（elst/ctts 行为参考）：https://developer.apple.com/documentation/quicktime-file-format
3. ExoPlayer `Mp4Extractor` / `FragmentedMp4Extractor`（Apache-2.0，行为参考）：https://github.com/androidx/media/tree/release/libraries/extractor/src/main/java/androidx/media3/extractor/mp4
