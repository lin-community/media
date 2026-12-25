# media

Pure-Lin, zero-C, Sans-IO multimedia container demuxer/muxer and SIMD pixel pipeline for [Lin](https://github.com/linlang-dev/lin) `>= 0.21.3`.

## Features

- **6 container formats (demux + mux round-trip)**:
  - **MP4 / ISOBMFF** (`ftyp`, `moov`, `trak`, `mdia`, `minf`, `stbl`, `co64`, `stss`, `ctts`, `mdat`)
  - **WebM / Matroska (EBML)** (VINT `1..=8`, `Segment`, `Tracks`, `Cluster`, `SimpleBlock`)
  - **FLV** (Audio / Video / ScriptData tags, 32-bit extended timestamps, AVC CTS)
  - **MPEG-TS** (188-byte sync `0x47`, 3-packet lock, PAT/PMT/PES, continuity counter)
  - **GIF87a / GIF89a** (12-bit LZW decoder/encoder, GCE delays, Netscape 2.0 loop)
  - **APNG** (`acTL`, `fcTL`, `IDAT`, `fdAT`, CRC-32 verified chunks)
- **BT.601 limited-range color conversion & pixel filters** (architecture-isolated SIMD via `@file:When(BuildTarget.ARCH == .X86_64 / != .X86_64)`):
  - `Yuv420pToRgbaInto`, `RgbaToYuv420pInto`, `Nv12ToRgbaInto`
  - `ResizeRgbaBilinearInto`, `CropRgbaInto`, `OverlayRgbaInto`
- **Codec bridges (`bridge_codec.lin`)**: seamless integration with `image`, `audio`, and `mp3` (`EncodeFramePng`, `EncodeFrameJpeg`, `DecodeImageToFrame`, `AudioBufferToWavPacket`, `Mp3TrackFromBytes`, `EncodeFramesToGif`, `EncodeFramesToApng`).
- **Pre-allocation security limits (`MediaLimits`)**: overflow-safe dimension/stride checks, explicit-stack box depth limits, VINT validation, TS adaptation field checks, and LZW dictionary bounds.

## Installation

Add `media` to `lin.toml` (requires Lin `>= 0.21.3`):

```toml
[dependencies]
media = { pkg = "lin-community/media", version = ">=0.1.0" }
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

## Performance Baselines

Measured on `Lin 0.21.3` (`aarch64-macos`, `samples=5, warmup=50ms, time=200ms`, idle serial queue).

| Benchmark | Workload | Median | Throughput | Allocs/op |
| :--- | :--- | :---: | :---: | :---: |
| `BenchYuv420pToRgba1080p` | `1920x1080` YUV420p → RGBA8888 | `27.4 ms` (`±18.5%`) | `288.7 MB/s` | `0 B / 0` |
| `BenchRgbaToYuv420p1080p` | `1920x1080` RGBA8888 → YUV420p | `25.9 ms` (`±11.7%`) | `305.5 MB/s` | `0 B / 0` |
| `BenchResizeRgba1080pTo720p` | `1920x1080` → `1280x720` bilinear resize | `40.7 ms` (`±3.9%`) | `86.3 MB/s` | `0 B / 0` |
| `BenchMp4Demux1000Packets` | 1000-packet synthetic MP4 demux | `2.0 ms` (`±0.9%`) | `12.9 MB/s` | `241.7 KB / 2082` |

> **Bottleneck note**: All 3 pixel kernels run with **0 heap allocations/op** (`0 B / 0`). On `aarch64-macos`, scalar byte-to-`F32` lane pack/unpack in pure Lin `0.21.3` limits 1080p throughput below the x86_64 AVX2 soft targets; `BenchMp4Demux1000Packets` hits the `<= 2.0 ms` target.

## Known Limitations

- Does not include software encoders or decoders for H.264 / H.265 / VP8 / VP9 / AV1; pair with `ffmpeg` for compressed video transcoding.
- CENC / Widevine / FairPlay DRM decryption is unsupported (`MediaErrorKind.UnsupportedFeature`).
- Color conversions default to BT.601 limited-range (`RGBA8888`, straight alpha).
- `x86_64` uses 3-tier `AVX2` (`F32x8`/`U8x32`) / `SSE4.2` / scalar dispatch; ARM64 and WASM32 use `F32x4`/`U8x16` with scalar fallback on other targets.

## License

Apache-2.0
