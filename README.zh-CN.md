# media

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0` 的纯 Lin、零 C 依赖、Sans-IO 多媒体容器解复用/复用与 SIMD 像素滤镜库。

## 特性

- **6 大容器解复用与复用往返**：
  - **MP4 / fMP4 / ISOBMFF**（`ftyp`、`moov`、`trak`、`mdia`、`minf`、`stbl`、`co64`、`stss`、B 帧 `ctts` v0/v1 与负/溢出 CTS 炸弹拦截、`mdat`，分片流媒体 `mvex`/`trex` + `moof`/`mfhd`/`traf`/`tfhd`/`tfdt`/`trun` 读写往返 `MuxFmp4`/`MuxFmp4InitSegment`/`MuxFmp4MediaSegment`，以及 CENC `sinf`/`frma`/`schm`/`schi`/`tenc`/`pssh`/`senc` 元数据解析 `Demuxer.OpenEncrypted`/`ParseMp4CencMetadata`）
  - **WebM / Matroska (EBML)**（VINT `1..=8`、`Segment`、`Tracks`、`Cluster`、`SimpleBlock`）
  - **FLV**（Audio / Video / ScriptData Tag、32 位扩展时间戳、AVC CTS）
  - **MPEG-TS**（188 字节 `0x47` 同步锁、PAT/PMT/PES、连续性计数）
  - **GIF87a / GIF89a**（12 位 LZW 编解码、GCE 延时、Netscape 2.0 循环）
  - **APNG**（`acTL`、`fcTL`、`IDAT`、`fdAT`，CRC-32 校验）
- **BT.601 limited-range 色彩转换与像素滤镜**（按 `@file:When(BuildTarget.ARCH == .X86_64 / != .X86_64)` 拆文件隔离，避免 ARM64 栈压劣化）：
  - `Yuv420pToRgbaInto`、`RgbaToYuv420pInto`、`Nv12ToRgbaInto`
  - `ResizeRgbaBilinearInto`、`CropRgbaInto`、`OverlayRgbaInto`
- **生态编解码桥（`bridge_codec.lin`）**：无缝对接 `image`、`audio`、`mp3`（`EncodeFramePng`、`EncodeFrameJpeg`、`DecodeImageToFrame`、`AudioBufferToWavPacket`、`AudioPacketToAudioBuffer`、`Mp3TrackFromBytes`、`DecodeMp3Packet`、`EncodeFramesToGif`、`EncodeFramesToApng`）。
- **分配前安全预算（`MediaLimits`）**：防溢出维度/步长校验、显式栈嵌套深度上限、VINT 宽度校验、MPEG-TS 适配字段校验与 LZW 字典越界防御。

## 安装

在 `lin.toml` 中添加依赖（需要 Lin `>= 0.22.0-rc.1`）：

```toml
[dependencies]
"lin-community/media" = "0.1.3"
```

## 快速上手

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

## 性能基线（`0.1.2` → `0.1.3`）

实测环境：`Lin 0.22.0-rc.1`（`aarch64-macos`，`lin bench --opt speed --samples 5 --time 300ms .`）。

| 基准测试 | 负载 | `0.1.2` 中位数（吞吐量） | `0.1.3` 中位数（吞吐量） | 提速比 | Allocs/op |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `BenchRgbaToYuv420p1080p` | `1920x1080` RGBA8888 → YUV420p | `25.5 ms`（`309.7 MB/s`） | **`5.5 ms`**（`±0.1%`，**`1.41 GB/s`**） | **4.64×** | `0 B / 0` |
| `BenchResizeRgba1080pTo720p` | `1920x1080` → `1280x720` 双线性缩放 | `31.5 ms`（`111.6 MB/s`） | **`9.6 ms`**（`±1.3%`，**`365.5 MB/s`**） | **3.28×** | `0 B / 0` |
| `BenchYuv420pToRgba1080p` | `1920x1080` YUV420p → RGBA8888 | `16.9 ms`（`466.8 MB/s`） | **`6.9 ms`**（`±0.2%`，**`1.12 GB/s`**） | **2.45×** | `0 B / 0` |
| `BenchMp4Demux1000Packets` | 1000 包合成 MP4 完整解复用 | `377.7 us`（`67.4 MB/s`，`185.6 KB / 2081`） | **`296.1 us`**（`±0.1%`，**`85.9 MB/s`**） | **1.28×** | `152.5 KB / 2034` |

> **优化说明（`0.1.3`）**：非 `x86_64` 目标（`color_simd_other.lin` / `filter_ops_other.lin`）将核心循环提升为独立 `@NoGC` 指针内核，以对齐保护 `*U32` 写入替代 `mem.WriteUnaligned` 逐字节拷贝，采用内联 `simd.F32x4` 字面量 2×2 色度共享 BT.601 色彩转换（偏置折叠 FMA + `Sum()` 色度）及 L1 分块 `Array[simd.F32x4, 128]` 可分离双线性缩放（`mem.Uninit` + 内区 `p0 + 4` 快速寻址）；`mp4_boxes.lin` / `mp4_demux.lin` 增加防 OOM 样本表 `Reserve`、单 FourCC 整型分派与 `BuildMp4Packets` 循环不变量外提，实现全项 **1.28×–4.64×** 提速，所有像素管线维持 **0 堆分配/op** 且非对齐维度/步长对拍满足 `max |Δ| <= 1`、`PSNR >= 48 dB`。

## 已知限制（Known Limitations）

- 不包含 H.264 / H.265 / VP8 / VP9 / AV1 软件编解码器；如需转码请搭配 `ffmpeg`。
- 支持通过 `Demuxer.OpenEncrypted` 与 `ParseMp4CencMetadata` 解析 CENC/DRM 盒元数据（`sinf`/`frma`/`schm`/`schi`/`tenc`/`pssh`/`senc`），不包含 DRM 密钥解密实现（默认明文 `Demuxer.Open` 遇 DRM 流仍返回 `MediaErrorKind.UnsupportedFeature`）。
- 色彩空间转换默认固定 BT.601 limited-range（`RGBA8888`，straight alpha）。
- `x86_64` 使用 `AVX2`（`F32x8`/`U8x32`）/ `SSE4.2` / 标量三档分派；非 `x86_64` 目标（`aarch64`、`wasm32` 等）使用外提 `@NoGC` `F32x4` 2×2 色度共享 BT.601 色彩内核、L1 分块 `F32x4` 可分离双线性缩放与 `U8x16` SIMD 行拷贝。

## 许可证

Apache-2.0
