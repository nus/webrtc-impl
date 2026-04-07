# W3C WebCodecs 実装仕様

W3C WebCodecs 仕様（https://www.w3.org/TR/webcodecs/）に定義された API を実装すること。

> **⚠ Draft 仕様**: 本仕様は W3C Working Draft 段階であり、API が変更される可能性がある。
> **実装開始前に必ず https://www.w3.org/TR/webcodecs/ の最新版を取得し、本ファイルの内容と差分がないか確認すること。**
> 差分がある場合は本ファイルを更新してから実装に入ること。

> **命名規則**: `w3c_api.md` と同様、`<pkg>` ネームスペース内で定義する。

---

## VideoEncoder

```
// <pkg>::VideoEncoder
new <pkg>::VideoEncoder({output, error})
VideoEncoder.state                     → <pkg>::CodecState
VideoEncoder.configure(config)         → void
VideoEncoder.encode(frame, options?)   → void
VideoEncoder.flush()                   → Promise<void>
VideoEncoder.reset()                   → void
VideoEncoder.close()                   → void
static VideoEncoder.isConfigSupported(config) → Promise<<pkg>::VideoEncoderSupport>
```

### VideoEncoderConfig

```
VideoEncoderConfig.codec       → string
VideoEncoderConfig.width       → int
VideoEncoderConfig.height      → int
VideoEncoderConfig.bitrate     → int?
VideoEncoderConfig.framerate   → double?
VideoEncoderConfig.latencyMode → string? ("quality" | "realtime")
```

### VideoEncoderEncodeOptions

```
VideoEncoderEncodeOptions.keyFrame → boolean (default: false)
```

---

## VideoDecoder

```
// <pkg>::VideoDecoder
new <pkg>::VideoDecoder({output, error})
VideoDecoder.state                     → <pkg>::CodecState
VideoDecoder.configure(config)         → void
VideoDecoder.decode(chunk)             → void
VideoDecoder.flush()                   → Promise<void>
VideoDecoder.reset()                   → void
VideoDecoder.close()                   → void
static VideoDecoder.isConfigSupported(config) → Promise<<pkg>::VideoDecoderSupport>
```

### VideoDecoderConfig

```
VideoDecoderConfig.codec       → string
VideoDecoderConfig.codedWidth  → int?
VideoDecoderConfig.codedHeight → int?
VideoDecoderConfig.description → Uint8List?
```

---

## AudioEncoder

```
// <pkg>::AudioEncoder
new <pkg>::AudioEncoder({output, error})
AudioEncoder.state                     → <pkg>::CodecState
AudioEncoder.configure(config)         → void
AudioEncoder.encode(data)              → void
AudioEncoder.flush()                   → Promise<void>
AudioEncoder.reset()                   → void
AudioEncoder.close()                   → void
static AudioEncoder.isConfigSupported(config) → Promise<<pkg>::AudioEncoderSupport>
```

### AudioEncoderConfig

```
AudioEncoderConfig.codec            → string
AudioEncoderConfig.sampleRate       → int
AudioEncoderConfig.numberOfChannels → int
AudioEncoderConfig.bitrate          → int?
```

---

## AudioDecoder

```
// <pkg>::AudioDecoder
new <pkg>::AudioDecoder({output, error})
AudioDecoder.state                     → <pkg>::CodecState
AudioDecoder.configure(config)         → void
AudioDecoder.decode(chunk)             → void
AudioDecoder.flush()                   → Promise<void>
AudioDecoder.reset()                   → void
AudioDecoder.close()                   → void
static AudioDecoder.isConfigSupported(config) → Promise<<pkg>::AudioDecoderSupport>
```

### AudioDecoderConfig

```
AudioDecoderConfig.codec            → string
AudioDecoderConfig.sampleRate       → int
AudioDecoderConfig.numberOfChannels → int
AudioDecoderConfig.description      → Uint8List?
```

---

## Raw フレーム / サンプル型

```
// <pkg>::VideoFrame
VideoFrame.format       → <pkg>::VideoPixelFormat ("i420" | "nv12" | "rgba" | "bgra")
VideoFrame.codedWidth   → int
VideoFrame.codedHeight  → int
VideoFrame.timestamp    → int  (microseconds)
VideoFrame.duration     → int? (microseconds)
VideoFrame.data         → Uint8List
VideoFrame.copyTo()     → Uint8List
VideoFrame.close()      → void

// <pkg>::AudioData
AudioData.format           → <pkg>::AudioSampleFormat ("u8" | "s16" | "s32" | "f32")
AudioData.sampleRate       → int
AudioData.numberOfChannels → int
AudioData.numberOfFrames   → int
AudioData.timestamp        → int  (microseconds)
AudioData.duration         → int? (microseconds)
AudioData.data             → Uint8List
AudioData.copyTo()         → Uint8List
AudioData.close()          → void
```

---

## エンコード済みデータ型

```
// <pkg>::EncodedVideoChunk
EncodedVideoChunk.type       → <pkg>::EncodedVideoChunkType ("key" | "delta")
EncodedVideoChunk.timestamp  → int  (microseconds)
EncodedVideoChunk.duration   → int? (microseconds)
EncodedVideoChunk.data       → Uint8List

// <pkg>::EncodedVideoChunkMetadata
EncodedVideoChunkMetadata.decoderConfig → <pkg>::VideoDecoderConfig?

// <pkg>::EncodedAudioChunk
EncodedAudioChunk.type       → <pkg>::EncodedAudioChunkType ("key" | "delta")
EncodedAudioChunk.timestamp  → int  (microseconds)
EncodedAudioChunk.duration   → int? (microseconds)
EncodedAudioChunk.data       → Uint8List

// <pkg>::EncodedAudioChunkMetadata
EncodedAudioChunkMetadata.decoderConfig → <pkg>::AudioDecoderConfig?
```

---

## 列挙型

```
// <pkg>::CodecState: "unconfigured" | "configured" | "closed"
// <pkg>::EncodedVideoChunkType: "key" | "delta"
// <pkg>::EncodedAudioChunkType: "key" | "delta"
// <pkg>::VideoPixelFormat: "i420" | "nv12" | "rgba" | "bgra"
// <pkg>::AudioSampleFormat: "u8" | "s16" | "s32" | "f32"
```

---

## バックエンド分離

VideoEncoder/Decoder, AudioEncoder/Decoder は内部的に `VideoEncoderBackend` / `VideoDecoderBackend` / `AudioEncoderBackend` / `AudioDecoderBackend` インターフェースに委譲する。コーデック実装は `CodecRegistry` に登録する設計とし、W3C API 層はコーデック固有の実装に依存しない。

```
// Backend interfaces (内部 — 公開 API ではない)
abstract interface class VideoEncoderBackend {
  configure(config) / encode(frame, {keyFrame}) / flush() / reset() / close()
  set onOutput / set onError
}
abstract interface class VideoDecoderBackend { ... }
abstract interface class AudioEncoderBackend { ... }
abstract interface class AudioDecoderBackend { ... }
```
