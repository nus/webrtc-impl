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

### プラットフォーム別バックエンドの選択

同じ codec 名 (`h264` / `vp8` / ...) に対して OS 毎に異なる実装を用意することがある (HW Accelerator vs SW)。`registerH264Codec()` 相当の登録関数は現在の OS を判定し、**1 つのキーに対して最適な backend を 1 つだけ登録する**こと (テスト対象が膨らむのと挙動ブレを避けるため):

| 条件 | 推奨 backend |
|------|-------------|
| Apple (macOS / iOS) | OS 提供の HW Accelerator (VideoToolbox 等) |
| その他 | OSS SW codec (OpenH264, libvpx 等) |

呼び出し側は単に `codec: 'h264'` を指定するだけで、どの backend が選ばれたかを意識しない。明示的に別の backend へ切り替えたい利用者は、登録関数を呼び出した後に自身で `registerVideoEncoder('h264', otherFactory)` で上書きする。

### HW Accelerator 統合時のコールバックスレッド問題

OS が提供する HW Accelerator (例: VideoToolbox の `VTCompressionSession`) は、出力をコールバックで通知するものが多く、多くの場合 **codec 内部の worker スレッド** から呼ばれる。コールバックに渡されるサンプルバッファ (CMSampleBuffer 等) は **コールバック復帰と同時に内部 release される** ため、呼び出された側は復帰前に参照を保持 (retain) しておかないと、内容を読む時にはメモリが無効になっている。

実装言語のコールバック機構が以下のいずれかに該当する場合、**同期的に retain するコードを同スレッド上で走らせられない**:

- コールバックを呼べるのは特定スレッド (e.g. ランタイムが管理する main/event thread) に限られ、他スレッドからの呼び出しは UB / クラッシュ
- どのスレッドからでも呼べるが、ディスパッチが非同期 (コールバック復帰後に言語側コードが走る)

この場合、小さな **C/C++ shim ライブラリを同梱する**のが実用的。shim が codec のコールバックを受け、

1. サンプルバッファを retain
2. 必要なメタデータを抽出 (Annex B 変換・size・timestamp・keyframe flag 等)
3. mutex 付きキューに push

言語側は encode / decode 実行直後に codec の `CompleteFrames` / `WaitForAsynchronousFrames` 相当で全出力完了を待ち、shim のキューから同期的に `drain_one` で pull する。

擬似コード:

```
// --- shim (C) ---
static void codec_output_cb(void* refcon, ..., SampleBuffer sb) {
  // worker thread で呼ばれる
  Entry* e = extract(sb);      // 復帰後に sb が無効になる前に抽出
  lock(queue); enqueue(e); unlock(queue);
}

// --- 言語側 ---
encode_frame(frame);
codec_complete_frames();       // 同期 API 的に振る舞う
while ((entry = drain_one())) {
  emit_chunk(entry);
  free_entry(entry);
}
```

並列性は下がるが実装が単純で、Annex B 抽出のような言語側で行いにくい処理 (CoreMedia API 呼び出し等) も shim 内で完結できる。

### ビットストリーム形式変換: Annex B ↔ AVCC

H.264 のビットストリーム表現には 2 形式ある:

```
AVCC:    [4-byte BE length][NAL data][4-byte BE length][NAL data]...
Annex B: [0x00 0x00 0x00 0x01][NAL data][0x00 0x00 0x00 0x01][NAL data]...
```

RTP (RFC 6184) は Annex B を前提、OS 系 H.264 codec API (VideoToolbox など) は多くが AVCC を前提とする。codec 側と RTP 側の境界で変換が必要:

- **encoder 出力**: AVCC の length prefix を `00 00 00 01` start code に書き換えれば Annex B になる。keyframe の場合 SPS/PPS は codec が用意する形式記述子 (format description / extradata) から別途取り出して先頭に start code 付きで prepend する (compressed buffer 本体には含まれない)
- **decoder 入力**: Annex B から NAL を切り出し、SPS (NAL type 7) と PPS (NAL type 8) は format description の構築に使う (`CMVideoFormatDescriptionCreateFromH264ParameterSets` 相当)。残りの NAL (slice 等) を AVCC の length prefix 付きでまとめて decoder に投入
