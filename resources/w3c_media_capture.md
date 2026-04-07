# W3C Media Capture and Streams 実装仕様

W3C Media Capture and Streams 仕様（https://www.w3.org/TR/mediacapture-streams/）に定義された API を実装すること。

> **⚠ Draft 仕様**: 本仕様は W3C Candidate Recommendation Draft 段階であり、API が変更される可能性がある。
> **実装開始前に必ず https://www.w3.org/TR/mediacapture-streams/ の最新版を取得し、本ファイルの内容と差分がないか確認すること。**
> 差分がある場合は本ファイルを更新してから実装に入ること。

> **命名規則**: `w3c_api.md` と同様、`RTC` プレフィックスは除去し、`<pkg>` ネームスペース内で定義する。

---

## MediaStreamTrack

```
// <pkg>::MediaStreamTrack (abstract)
MediaStreamTrack.id            → string
MediaStreamTrack.kind          → string ("audio" | "video")
MediaStreamTrack.label         → string
MediaStreamTrack.enabled       → boolean (get/set)
MediaStreamTrack.readyState    → <pkg>::MediaStreamTrackState ("live" | "ended")
MediaStreamTrack.clone()       → <pkg>::MediaStreamTrack
MediaStreamTrack.stop()        → void
MediaStreamTrack.onVideoFrame  → Stream<VideoFrame>  // video tracks only
MediaStreamTrack.onAudioData   → Stream<AudioData>   // audio tracks only
```

---

## MediaStream

```
// <pkg>::MediaStream
new <pkg>::MediaStream(id?)
MediaStream.id                 → string
MediaStream.getAudioTracks()   → <pkg>::MediaStreamTrack[]
MediaStream.getVideoTracks()   → <pkg>::MediaStreamTrack[]
MediaStream.getTracks()        → <pkg>::MediaStreamTrack[]
MediaStream.addTrack(track)    → void
MediaStream.removeTrack(track) → void
MediaStream.getTrackById(id)   → <pkg>::MediaStreamTrack?
```

---

## MediaDevices

```
// <pkg>::MediaDevices (static / singleton)
MediaDevices.getUserMedia(constraints) → Promise<<pkg>::MediaStream>
MediaDevices.enumerateDevices()        → Promise<<pkg>::MediaDeviceInfo[]>
```

> **バックエンド分離**: `MediaDevices` はプラットフォーム固有のキャプチャ実装を `MediaDevicesBackend` インターフェース経由で注入する設計とする。ライブラリ本体は I/O を行わない。

---

## 関連型

```
// <pkg>::MediaStreamConstraints
MediaStreamConstraints.audio   → boolean | <pkg>::MediaTrackConstraints
MediaStreamConstraints.video   → boolean | <pkg>::MediaTrackConstraints

// <pkg>::MediaTrackConstraints
MediaTrackConstraints.width        → int?
MediaTrackConstraints.height       → int?
MediaTrackConstraints.frameRate    → double?
MediaTrackConstraints.sampleRate   → int?
MediaTrackConstraints.channelCount → int?
MediaTrackConstraints.deviceId     → string?

// <pkg>::MediaDeviceInfo
MediaDeviceInfo.deviceId → string
MediaDeviceInfo.kind     → string ("audioinput" | "videoinput" | "audiooutput")
MediaDeviceInfo.label    → string
```

---

## 列挙型

```
// <pkg>::MediaStreamTrackState: "live" | "ended"
```
