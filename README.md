# FerroPlayer

FerroPlayer is an open-source, cross-platform (Android and iOS) video and music player engine.
Its core, **Ferro Engine**, is written in Rust and uses each platform's hardware decoders
(MediaCodec on Android, VideoToolbox on iOS). Kotlin and Swift apps use it through thin native
bindings and a small public API: `FerroPlayer` (`Player` in Kotlin and Swift).

Goals:

- MP4/fMP4 first, then HLS (VOD and live, TS and fMP4, AES-128, ABR)
- A/V sync, accurate seeking, and frame-by-frame stepping in both directions
- Music playback: gapless, queue/shuffle/repeat, ReplayGain, background playback, and system media sessions
- Memory-safe parsing of untrusted media in safe Rust, with a fuzz target for every parser
- No copyleft code in default builds (no FFmpeg; H.264/HEVC/AAC go to the system decoders)

## Status

**Pre-alpha: spec phase.** There is no code yet. The design spec is being reviewed in a pull
request and will live in [`docs/spec/`](docs/spec/) once merged. Milestones and issues track
the planned work.

Development uses local checks only (`tools/check.sh`). This project does not use CI services.

## License

[Apache License 2.0](LICENSE). Copyright 2026 Framely Labs.
