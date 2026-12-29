# media

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-C, Sans-IO multimedia container demuxer/muxer and SIMD pixel pipeline for [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`.

## Features

- **6 container formats (demux + mux round-trip)**:
  - **MP4 / fMP4 / ISOBMFF** (`ftyp`, `moov`, `trak`, `mdia`, `minf`, `stbl`, `co64`, `stss`, B-frame `ctts` v0/v1 with overflow/negative CTS bomb rejection, `mdat`, fragmented `mvex`/`trex` + `moof`/`mfhd`/`traf`/`tfhd`/`tfdt`/`trun` via `MuxFmp4`/`MuxFmp4InitSegment`/`MuxFmp4MediaSegment`, and CENC `sinf`/`frma`/`schm`/`schi`/`tenc`/`pssh`/`senc` metadata parsing via `Demuxer.OpenEncrypted` / `ParseMp4CencMetadata`)
  - **WebM / Matroska (EBML)** (VINT `1..=8`, `Segment`, `Tracks`, `Cluster`, `SimpleBlock`)
  - **FLV** (Audio / Video / ScriptData tags, 32-bit extended timestamps, AVC CTS)
  - **MPEG-TS** (188-byte sync `0x47`, 3-packet lock, PAT/PMT/PES, continuity counter)
  - **GIF87a / GIF89a** (12-bit LZW decoder/encoder, GCE delays, Netscape 2.0 loop)
  - **APNG** (`acTL`, `fcTL`, `IDAT`, `fdAT`, CRC-32 verified chunks)
- **BT.601 limited-range color conversion & pixel filters** (architecture-isolated SIMD via `@file:When(BuildTarget.ARCH == .X86_64 / != .X86_64)`):
  - `Yuv420pToRgbaInto`, `RgbaToYuv420pInto`, `Nv12ToRgbaInto`
  - `ResizeRgbaBilinearInto`, `CropRgbaInto`, `OverlayRgbaInto`
- **Codec bridges (`bridge_codec.lin`)**: seamless integration with `image`, `audio`, and `mp3` (`EncodeFramePng`, `EncodeFrameJpeg`, `DecodeImageToFrame`, `AudioBufferToWavPacket`, `AudioPacketToAudioBuffer`, `Mp3TrackFromBytes`, `DecodeMp3Packet`, `EncodeFramesToGif`, `EncodeFramesToApng`).
- **Pre-allocation security limits (`MediaLimits`)**: overflow-safe dimension/stride checks, explicit-stack box depth limits, VINT validation, TS adaptation field checks, and LZW dictionary bounds.

## Installation

Add `media` to `lin.toml` (requires Lin `>= 0.22.0`):

```toml
[dependencies]
"lin-community/media" = "0.1.2"
```

## Quick Start

```lin
import media

fun RoundTrip() -> Unit ! media.MediaError {
	var mux = try media.Muxer.New(.Mp4)
	let vid = try mux.AddTrack(media.MediaTrack{
		id: 1
		kind: .Video
		codecTag: "avc1"
		timebaseNum: 1
		timebaseDen: 90000
		width: 1280
		height: 720
	})
	try mux.WritePacket(media.MediaPacket{
		trackId: vid
		pts: 0
		dts: 0
		duration: 3000
		keyframe: true
		data: [0x00u8, 0x00u8, 0x00u8, 0x01u8]
	})
	let bytes = try mux.Finish()

	var dmx = try media.Demuxer.Open(bytes.AsSlice())
	_ = dmx.Format()
	_ = dmx.PacketCount()
	.Ok(.())
}
```

## Performance Baselines (`0.1.0` → `0.1.1`)

Measured on `Lin 0.21.3` (`aarch64-macos`, `samples=5, warmup=50ms, time=200ms`, serial queue).

| Benchmark | Workload | `0.1.0` Median (Throughput) | `0.1.1` Median (Throughput) | Speedup | Allocs/op |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `BenchYuv420pToRgba1080p` | `1920x1080` YUV420p → RGBA8888 | `27.4 ms` (`288.7 MB/s`) | `9.0 ms` (`±4.3%`, `883.3 MB/s`) | **3.04×** | `0 B / 0` |
| `BenchRgbaToYuv420p1080p` | `1920x1080` RGBA8888 → YUV420p | `25.9 ms` (`305.5 MB/s`) | `5.9 ms` (`±1.2%`, `1.30 GB/s`) | **4.39×** | `0 B / 0` |
| `BenchResizeRgba1080pTo720p` | `1920x1080` → `1280x720` bilinear resize | `40.7 ms` (`86.3 MB/s`) | `10.7 ms` (`±1.5%`, `329.2 MB/s`) | **3.80×** | `0 B / 0` |
| `BenchMp4Demux1000Packets` | 1000-packet synthetic MP4 demux | `2.0 ms` (`12.9 MB/s`) | `1.8 ms` (`±3.5%`, `13.9 MB/s`) | **1.11×** | `241.7 KB / 2082` |

> **Optimization note (`0.1.1`)**: On non-`x86_64` targets (`color_simd_other.lin` / `filter_ops_other.lin`), replacing per-pixel `F32x4.New` pack/unpack with BT.601 fixed-point 2×2 chroma-sharing integer kernels (`YUV420p`/`NV12 → RGBA` Q8 signed `c`, single-pass `RGBA → YUV420p` Q16/Q18) and `32.32` incremental fixed-point + 10-bit dual-channel `I64` SWAR bilinear resize yields **3.04×–4.39×** speedups with **0 heap allocations/op** (`max |Δ| <= 1`, `PSNR >= 48 dB` vs BT.601 float reference across non-aligned dimensions and 1080p edge cases).

## Known Limitations

- Does not include software encoders or decoders for H.264 / H.265 / VP8 / VP9 / AV1; pair with `ffmpeg` for compressed video transcoding.
- CENC / Widevine / FairPlay DRM box metadata (`sinf`/`frma`/`schm`/`schi`/`tenc`/`pssh`/`senc`) is parsed via `Demuxer.OpenEncrypted` and `ParseMp4CencMetadata`; cryptographic decryption itself is intentionally out of scope (clear `Demuxer.Open` rejects DRM streams with `MediaErrorKind.UnsupportedFeature`).
- Color conversions default to BT.601 limited-range (`RGBA8888`, straight alpha).
- `x86_64` uses 3-tier `AVX2` (`F32x8`/`U8x32`) / `SSE4.2` / scalar dispatch; non-`x86_64` targets (`aarch64`, `wasm32`, etc.) use fixed-point 2×2 chroma-sharing integer color kernels, `32.32` + 10-bit `I64` SWAR bilinear resize, and `U8x16` SIMD row copy.

## License

Apache-2.0
