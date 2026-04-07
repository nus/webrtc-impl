# W3C RTP Transport API 実装仕様

W3C RTP Transport API 仕様（https://w3c.github.io/webrtc-rtptransport/）に定義された API を実装すること。

> **⚠ Draft 仕様**: 本仕様は W3C Draft 段階であり、API が変更される可能性がある。
> **実装開始前に必ず https://w3c.github.io/webrtc-rtptransport/ の最新版を取得し、本ファイルの内容と差分がないか確認すること。**
> 差分がある場合は本ファイルを更新してから実装に入ること。

> **命名規則**: `w3c_api.md` と同様、`RTC` プレフィックスは除去し、`<pkg>` ネームスペース内で定義する。

---

## PeerConnection / RtpSender / RtpReceiver の拡張

W3C RTP Transport API は既存インターフェースを `partial interface` で拡張する。

```
// PeerConnection 拡張 (partial interface)
PeerConnection.rtpTransport  → <pkg>::RtpTransport?  (readonly)

// RtpSender 拡張 (partial interface)
RtpSender.rtpTransport             → <pkg>::RtpTransport?  (readonly)
RtpSender.replacePacketSender()    → Promise<<pkg>::RtpPacketSender>

// RtpReceiver 拡張 (partial interface)
RtpReceiver.replacePacketReceiver() → Promise<<pkg>::RtpPacketReceiver>
```

---

## RtpPacketSender

取得: `RtpSender.replacePacketSender()`

```
// <pkg>::RtpPacketSender
RtpPacketSender.mid                → string?
RtpPacketSender.ssrc               → int
RtpPacketSender.rtxSsrc            → int?
RtpPacketSender.sendRtp(packet)    → <pkg>::RtpSendResult
RtpPacketSender.readPacketizedRtp(maxCount) → <pkg>::RtpPacket[]
RtpPacketSender.onPacketizedRtp    → Stream<void>
RtpPacketSender.allocatedBandwidth → int  // bits per second
```

---

## RtpPacketReceiver

取得: `RtpReceiver.replacePacketReceiver()`

```
// <pkg>::RtpPacketReceiver
RtpPacketReceiver.mid              → string?
RtpPacketReceiver.getSsrcs()       → int[]
RtpPacketReceiver.readReceivedRtp(maxCount) → <pkg>::RtpPacket[]
RtpPacketReceiver.onReceivedRtp    → Stream<void>
```

---

## RtpTransport

```
// <pkg>::RtpTransport
RtpTransport.bandwidthEstimate     → int  // bits per second
RtpTransport.allocatedBandwidth    → int  // bits per second
RtpTransport.customMaxBandwidth    → int  // bits per second (0 = no limit)
```

---

## 関連型

```
// <pkg>::RtpSendResult
RtpSendResult.sent                 → <pkg>::RtpSent?
RtpSendResult.unsent               → <pkg>::RtpUnsentReason?
RtpSendResult.wasSent              → boolean

// <pkg>::RtpSent
RtpSent.time   → double  // seconds
RtpSent.ackId  → int?
RtpSent.size   → int     // bytes

// <pkg>::RtpHeaderExtension
RtpHeaderExtension.uri   → string
RtpHeaderExtension.value → Uint8List
```

---

## 列挙型

```
// <pkg>::RtpUnsentReason: "overuse" | "transportUnavailable"
```
