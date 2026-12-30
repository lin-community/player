# player

[English](README.md) | 简体中文

纯 Lin 零依赖跨端音视频播放器核，定义跨层依赖倒置 **`VideoCodec` / `AudioCodec` Trait**，内置音频主时钟音画同步器（目标漂移 `<= 40 ms`）、定点 `YUV420p -> RGBA8888` 转换、三段 Biquad EQ、VU 电平表与 LRC 歌词同步。100% 纯安全 Lin（零 `unsafe`、零 FFI、零 L4 `hwcodec` 导入）。

## 环境要求

- Lin `>= 0.22.0`

## 安装

```toml
[dependencies]
"lin-community/player" = ">=0.1.2"
```

## 核心能力

- **`VideoCodec` / `AudioCodec` DIP Trait 与色彩转换（`src/codec.lin`）**：
  - `trait VideoCodec`（`Name`/`DecodeFrame`/`Flush`）与 `trait AudioCodec`，供 L2 `video` 与 L4 `hwcodec` 向上实现。
  - 硬安全上限：`MAX_PACKET_BYTES = 16 MiB`、`MAX_FRAME_DIM = 8192`、`MAX_FRAME_PIXELS = 33177600`（8K）、采样率 `[8000, 192000]`、声道 `[1, 8]`、`MAX_AUDIO_SAMPLES = 1048576`。
  - 内置确定性 `MockVideoCodec` 与零分配定点 BT.601 / BT.709 `Yuv420ToRgba8888Into`。
- **音频主时钟音画同步器（`src/sync.lin`）**：
  - `MasterClock`（倍速夹紧 `[0.25, 4.0]`、暂停/恢复/Seek 重置）与 `AvSynchronizer`（`PresentNow`/`WaitUs`/`DropLateFrame`/`DuplicateFrame`，默认 15 ms 同步窗 / 40 ms 最大漂移 / 100 ms 丢帧阈值）。
- **音频 DSP 与 LRC 歌词同步（`src/audio_dsp.lin`）**：
  - 原地零分配音量/平衡/软削波、三段 Biquad EQ（120 Hz / 1 kHz / 6 kHz）、线性重采样、RMS/Peak VU 电平表。
  - 有界 `ParseLrc`（栈上 `Array[I64, 16]` 时间戳缓冲）与 `O(log N)` 二分定位 `LyricAtPtsUs`。
- **有界 `MediaPlayer` 状态机（`src/player.lin`）**：
  - 有界抖动队列（`MAX_VIDEO_QUEUE = 64`、`MAX_AUDIO_QUEUE = 128`）、关键帧 `SeekTo`、`PeekAudioChunk`/`PopAudioChunk`、播放列表（顺序/单曲循环/列表循环/确定性随机）与 FNV-1a `PlaybackHash64()`。
- **流式解复用管线、PCM 安全转换与动态注册表（`src/pipeline.lin`、`src/pcm.lin`）**：
  - `trait StreamSource`（`MemoryStreamSource`）、`trait Demuxer`（`MemoryDemuxer`）、`trait AudioOutputSink`（`HeadlessAudioSink` 暂停/排空/欠载计数）及 `MockAudioCodec`。
  - `CodecRegistry`：动态注册与派发音视频解码回调，使用 `v:` / `a:` 命名空间区分描述键（拒绝空名、重名与未知编解码器）。
  - `PlaybackPipeline`：串联 `Demux -> Decode -> Sync -> AudioOutputSink`，强制时间戳校验（`ptsUs >= 0`、`dtsUs >= 0`、`dtsUs <= ptsUs`）、零丢包背压（`PumpAudioToSink` 出队前校验音频格式，队列满与 Sink 满前均不吞包）、EOS 状态收敛与原子 `SeekAndFlush`。
  - 安全 PCM 转换工具：`ClampUnitF32`、`F32ToI16Saturating`（`NaN`/`±Inf`/越界饱和钳位）、`I16ToF32Normalized`、单双声道互转 `ConvertChannelsF32`。

## 基准测试

实测环境：`aarch64-macos`（Apple Silicon）、官方 **Lin `0.22.0-rc.1`**、`lin bench --opt speed --samples 5 --time 200ms .`（`0 unsafe`、`0 FFI`）：

| 基准项 | `0.1.1` 基线 | `0.1.2` 优化后 | 提速 | 吞吐率 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchYuv420ToRgba720p` | `7.2 ms` | **`5.6 ms`** | **`1.29×`** | **`623.9 MB/s`** | `0 B` | `0` |
| `BenchAvSyncStep1000Frames` | `14.3 us` | **`10.7 us`** | **`1.34×`** | - | `0 B` | `0` |
| `BenchAudioGainEq4096Samples` | `93.8 us` | **`73.3 us`** | **`1.28×`** | **`213.1 MB/s`** | `0 B` | `0` |
| `BenchParseLrc200Lines` | `44.5 us` | **`17.7 us`** | **`2.51×`** | **`413.7 MB/s`** | **`5.9 KB`**（原 `11.5 KB`） | **`2`**（原 `4`） |

## 许可证

采用 Apache License 2.0 许可协议，详见 [LICENSE](LICENSE)。
