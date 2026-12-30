# player

English | [简体中文](README.zh-CN.md)

Pure-Lin zero-dependency cross-platform media player core with the cross-layer **`VideoCodec` / `AudioCodec` DIP traits**, audio master-clock A/V synchronizer (`<= 40 ms` drift target), fixed-point `YUV420p -> RGBA8888` conversion, 3-band Biquad EQ, VU meter, and LRC lyric sync. 100% pure safe Lin (zero `unsafe`, zero FFI, zero L4 `hwcodec` imports).

## Requirements

- Lin `>= 0.22.0`

## Installation

```toml
[dependencies]
"lin-community/player" = ">=0.1.2"
```

## Features

- **`VideoCodec` / `AudioCodec` DIP Traits & Color Conversion (`src/codec.lin`)**:
  - `trait VideoCodec` (`Name`, `DecodeFrame`, `Flush`) and `trait AudioCodec` (`Name`, `DecodeChunk`, `Flush`) for upward implementation by L2 `video` and future L4 `hwcodec` adapters.
  - Strict safety limits: `MAX_PACKET_BYTES = 16 MiB`, `MAX_FRAME_DIM = 8192`, `MAX_FRAME_PIXELS = 33177600` (8K), `sampleRate in [8000, 192000]`, `channels in [1, 8]`, `MAX_AUDIO_SAMPLES = 1048576`.
  - Deterministic `MockVideoCodec` for headless CI & cross-platform parity verification.
  - Zero-alloc integer fixed-point BT.601 / BT.709 `Yuv420ToRgba8888Into`.
- **Audio Master-Clock A/V Synchronizer (`src/sync.lin`)**:
  - `MasterClock` (`AudioMaster`, `ExternalClock`, `VideoMaster`, clamped playback speed `[0.25, 4.0]`, pause/resume/seek).
  - `AvSynchronizer` emitting `PresentNow`, `WaitUs(I64)`, `DropLateFrame`, and `DuplicateFrame` (`syncThresholdUs = 15 ms`, `maxDriftUs = 40 ms`, `dropThresholdUs = 100 ms`).
- **Audio DSP & LRC Lyric Sync (`src/audio_dsp.lin`)**:
  - Zero-alloc in-place `ApplyGainBalanceInPlace` (with smooth soft clipping), `ThreeBandEq` (120 Hz / 1 kHz / 6 kHz RBJ biquad), `ResampleLinearInto`, and `ComputeVuLevel` (RMS/Peak).
  - Bounded `ParseLrc` (`MAX_LRC_BYTES = 1 MiB`, `MAX_LRC_LINES = 8192`, stack `Array[I64, 16]` timestamp buffer) and `O(log N)` binary-search `LyricAtPtsUs`.
- **Bounded `MediaPlayer` State Machine (`src/player.lin`)**:
  - `Idle`, `Buffering`, `Playing`, `Paused`, `Seeking`, `Ended`, `Error`.
  - Bounded jitter queues (`MAX_VIDEO_QUEUE = 64`, `MAX_AUDIO_QUEUE = 128`), keyframe-aligned `SeekTo` flushing both queues and calling `codec.Flush()`, `PeekAudioChunk` / `PopAudioChunk`, `Playlist` (Sequential / RepeatOne / RepeatAll / deterministic Shuffle), and FNV-1a `PlaybackHash64()`.
- **Streaming Pipeline, PCM Safety & Dynamic Registry (`src/pipeline.lin`, `src/pcm.lin`)**:
  - `trait StreamSource` (`MemoryStreamSource`), `trait Demuxer` (`MemoryDemuxer`), `trait AudioOutputSink` (`HeadlessAudioSink` with pause/drain/underrun tracking), and `MockAudioCodec`.
  - `CodecRegistry`: dynamic video/audio decoder registration and lookup with namespaced (`v:` / `a:`) descriptors (rejects empty/duplicate/unknown names).
  - `PlaybackPipeline`: bounded `Demux -> Decode -> Sync -> AudioOutputSink` loop with strict timestamp validation (`ptsUs >= 0`, `dtsUs >= 0`, `dtsUs <= ptsUs`), zero-drop queue/sink backpressure (including pre-pop audio format validation in `PumpAudioToSink`), EOS transition, and atomic `SeekAndFlush`.
  - Safe PCM converters: `ClampUnitF32`, `F32ToI16Saturating` (`NaN`/`±Inf`/over-range clamping), `I16ToF32Normalized`, `MixStereoToMonoF32`, `UpmixMonoToStereoF32`, and `ConvertChannelsF32`.

## Benchmarks

Measured with official **Lin `0.22.0-rc.1`** (`lin bench --opt speed --samples 5 --time 200ms .`) on `aarch64-macos` (Apple Silicon, `0 unsafe`, `0 FFI`):

| Benchmark | `0.1.1` Baseline | `0.1.2` Optimized | Speedup | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchYuv420ToRgba720p` | `7.2 ms` | **`5.6 ms`** | **`1.29×`** | **`623.9 MB/s`** | `0 B` | `0` |
| `BenchAvSyncStep1000Frames` | `14.3 us` | **`10.7 us`** | **`1.34×`** | - | `0 B` | `0` |
| `BenchAudioGainEq4096Samples` | `93.8 us` | **`73.3 us`** | **`1.28×`** | **`213.1 MB/s`** | `0 B` | `0` |
| `BenchParseLrc200Lines` | `44.5 us` | **`17.7 us`** | **`2.51×`** | **`413.7 MB/s`** | **`5.9 KB`** (was `11.5 KB`) | **`2`** (was `4`) |

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
