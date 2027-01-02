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
"lin-community/media" = "0.1.5"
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

## Performance Baselines (`0.1.5`)

Measured on `Lin 0.22.0` (`aarch64-macos`, `lin bench --opt speed --time 100ms --samples 3 --compare pre_opt .`).

| Benchmark | Workload | `0.1.5` Median | `vs pre_opt` | Throughput | Allocs/op |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `BenchRgbaToYuv420p1080p` | `1920x1080` RGBA8888 → YUV420p | **`6.5 ms`** (`±8.3%`) | `-16.2%` | **`1.19 GB/s`** | `0 B / 0` |
| `BenchYuv420pToRgba1080p` | `1920x1080` YUV420p → RGBA8888 | **`7.8 ms`** (`±7.2%`) | `-20.1%` | **`1008.3 MB/s`** | `0 B / 0` |
| `BenchResizeRgba1080pTo720p` | `1920x1080` → `1280x720` bilinear resize | **`11.7 ms`** (`±5.5%`) | `-19.7%` | **`300.1 MB/s`** | `0 B / 0` |
| `BenchMp4Demux1000Packets` | 1000-packet synthetic MP4 demux | **`353.1 us`** (`±32.7%`) | `-3.3%` | **`72.0 MB/s`** | `152.5 KB / 2034` |

> **Implementation note (`0.1.5`)**: On non-`x86_64` targets (`color_simd_other.lin` / `color_simd_other_nv12.lin` / `filter_ops_other.lin`), hoisted `@NoGC` pointer kernels use alignment-guarded `*U32` stores, inline `simd.F32x4` struct-literal 2×2 chroma-sharing BT.601 color conversion (bias-folded FMA + `Sum()` chroma), and L1-tiled `Array[simd.F32x4, 128]` separable bilinear resize (`mem.Uninit` + fast interior `p0 + 4` addressing); `mp4_boxes.lin` / `mp4_demux.lin` / `mp4_fmp4.lin` / `mp4_fmp4_mux.lin` maintain OOM-safe sample-table `Reserve`, single-tag FourCC dispatch, and hoisted `BuildMp4Packets` invariants while preserving `0 B / 0` allocations on all pixel pipelines and `max |Δ| <= 1`, `PSNR >= 48 dB` across non-aligned dimensions and strides.

## Known Limitations

- Does not include software encoders or decoders for H.264 / H.265 / VP8 / VP9 / AV1; pair with `ffmpeg` for compressed video transcoding.
- CENC / Widevine / FairPlay DRM box metadata (`sinf`/`frma`/`schm`/`schi`/`tenc`/`pssh`/`senc`) is parsed via `Demuxer.OpenEncrypted` and `ParseMp4CencMetadata`; cryptographic decryption itself is intentionally out of scope (clear `Demuxer.Open` rejects DRM streams with `MediaErrorKind.UnsupportedFeature`).
- Color conversions default to BT.601 limited-range (`RGBA8888`, straight alpha).
- `x86_64` uses 3-tier `AVX2` (`F32x8`/`U8x32`) / `SSE4.2` / scalar dispatch; non-`x86_64` targets (`aarch64`, `wasm32`, etc.) use hoisted `@NoGC` `F32x4` 2×2 chroma-sharing BT.601 color kernels, L1-tiled `F32x4` separable bilinear resize, and `U8x16` SIMD row copy.

## License

Apache-2.0
