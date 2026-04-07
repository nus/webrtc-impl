# W3C WebRTC API 実装仕様

W3C WebRTC 仕様（https://www.w3.org/TR/webrtc/）に定義された API を実装すること。

> **命名規則**: すべてのインターフェース・型は §0.2 で決定したパッケージ名のネームスペース内で定義する。
> W3C 仕様上の `RTC` プレフィックスは除去し、言語の標準命名規則に従う。
>
> **実装開始前に、以下のような具体例をユーザーに提示して命名規則の確認を取ること:**
>
> 例: `RTCPeerConnection.createOffer()` の場合
>
> | 言語 | 表現 |
> |------|------|
> | Dart, C#, Swift | `<Pkg>.PeerConnection` / `createOffer()` |
> | Rust | `<pkg>::PeerConnection` / `create_offer()` |
> | Python | `<pkg>.PeerConnection` / `create_offer()` |
> | C | `<pkg>_peer_connection` / `<pkg>_peer_connection_create_offer()` |
>
> 以下の擬似コードでは `<pkg>::` 表記を使用する。

---

## PeerConnection

```
new <pkg>::PeerConnection(configuration?)

// SDP ネゴシエーション
createOffer(options?)        → Promise<<pkg>::SessionDescriptionInit>
createAnswer(options?)       → Promise<<pkg>::SessionDescriptionInit>
setLocalDescription(desc?)   → Promise<void>
setRemoteDescription(desc)   → Promise<void>

// ICE
addIceCandidate(candidate)   → Promise<void>
getConfiguration()           → <pkg>::Configuration
setConfiguration(config)     → void
restartIce()                 → void

// トラック / トランシーバー
addTrack(track, ...streams)  → <pkg>::RtpSender
removeTrack(sender)          → void
addTransceiver(trackOrKind, init?) → <pkg>::RtpTransceiver
getTransceivers()            → <pkg>::RtpTransceiver[]
getSenders()                 → <pkg>::RtpSender[]
getReceivers()               → <pkg>::RtpReceiver[]

// データチャネル
createDataChannel(label, options?) → <pkg>::DataChannel

// 統計
getStats(selector?)          → Promise<<pkg>::StatsReport>

// 状態プロパティ (readonly)
localDescription             → <pkg>::SessionDescription?
remoteDescription            → <pkg>::SessionDescription?
currentLocalDescription      → <pkg>::SessionDescription?
currentRemoteDescription     → <pkg>::SessionDescription?
pendingLocalDescription      → <pkg>::SessionDescription?
pendingRemoteDescription     → <pkg>::SessionDescription?
signalingState               → <pkg>::SignalingState
iceGatheringState            → <pkg>::IceGatheringState
iceConnectionState           → <pkg>::IceConnectionState
connectionState              → <pkg>::PeerConnectionState
canTrickleIceCandidates      → boolean?

// イベント
onnegotiationneeded
onicecandidate               (<pkg>::PeerConnectionIceEvent)
onicecandidateerror          (<pkg>::PeerConnectionIceErrorEvent)
onsignalingstatechange
oniceconnectionstatechange
onicegatheringstatechange
onconnectionstatechange
ontrack                      (<pkg>::TrackEvent)
ondatachannel                (<pkg>::DataChannelEvent)

// クローズ
close()                      → void
```

---

## RtpSender / RtpReceiver / RtpTransceiver

```
// <pkg>::RtpSender
RtpSender.track           → MediaStreamTrack?
RtpSender.transport       → <pkg>::DtlsTransport?
RtpSender.getParameters() → <pkg>::RtpSendParameters
RtpSender.setParameters(params) → Promise<void>
RtpSender.getStats()      → Promise<<pkg>::StatsReport>
RtpSender.replaceTrack(track?) → Promise<void>

// <pkg>::RtpReceiver
RtpReceiver.track         → MediaStreamTrack
RtpReceiver.transport     → <pkg>::DtlsTransport?
RtpReceiver.getParameters()       → <pkg>::RtpReceiveParameters
RtpReceiver.getContributingSources() → <pkg>::RtpContributingSource[]
RtpReceiver.getSynchronizationSources() → <pkg>::RtpSynchronizationSource[]
RtpReceiver.getStats()    → Promise<<pkg>::StatsReport>

// <pkg>::RtpTransceiver
RtpTransceiver.mid        → string?
RtpTransceiver.sender     → <pkg>::RtpSender
RtpTransceiver.receiver   → <pkg>::RtpReceiver
RtpTransceiver.direction  → <pkg>::RtpTransceiverDirection
RtpTransceiver.currentDirection → <pkg>::RtpTransceiverDirection?
RtpTransceiver.setDirection(direction) → void
RtpTransceiver.stop()     → void
```

---

## DataChannel

```
// コンストラクタは <pkg>::PeerConnection.createDataChannel() 経由
// 型: <pkg>::DataChannel
label          → string
ordered        → boolean
maxPacketLifeTime → unsigned short?
maxRetransmits    → unsigned short?
protocol       → string
negotiated     → boolean
id             → unsigned short?
readyState     → <pkg>::DataChannelState
bufferedAmount → unsigned long
bufferedAmountLowThreshold → unsigned long (get/set)
binaryType     → string (get/set)

send(data: string | Blob | ArrayBuffer | ArrayBufferView) → void
close() → void

onopen
onmessage      (MessageEvent)
onbufferedamountlow
onerror        (<pkg>::ErrorEvent)
onclosing
onclose
```

---

## IceCandidate

```
// 型: <pkg>::IceCandidate
new <pkg>::IceCandidate(init?)
candidate      → string
sdpMid         → string?
sdpMLineIndex  → unsigned short?
foundation     → string?
component      → <pkg>::IceComponent?
priority       → unsigned long?
address        → string?
protocol       → <pkg>::IceProtocol?
port           → unsigned short?
type           → <pkg>::IceCandidateType?
tcpType        → <pkg>::IceTcpCandidateType?
relatedAddress → string?
relatedPort    → unsigned short?
usernameFragment → string?
toJSON()       → <pkg>::IceCandidateInit
```

---

## SessionDescription

```
// 型: <pkg>::SessionDescription
new <pkg>::SessionDescription(init)
type    → <pkg>::SdpType   ("offer" | "pranswer" | "answer" | "rollback")
sdp     → string
toJSON() → object
```

---

## DtlsTransport / IceTransport

```
// <pkg>::DtlsTransport
DtlsTransport.iceTransport → <pkg>::IceTransport
DtlsTransport.state        → <pkg>::DtlsTransportState
DtlsTransport.getRemoteCertificates() → ArrayBuffer[]
DtlsTransport.onstatechange
DtlsTransport.onerror

// <pkg>::IceTransport
IceTransport.role          → <pkg>::IceRole
IceTransport.component     → <pkg>::IceComponent
IceTransport.state         → <pkg>::IceTransportState
IceTransport.gatheringState → <pkg>::IceGatheringState
IceTransport.getLocalCandidates()  → <pkg>::IceCandidate[]
IceTransport.getRemoteCandidates() → <pkg>::IceCandidate[]
IceTransport.getSelectedCandidatePair() → <pkg>::IceCandidatePair?
IceTransport.getLocalParameters()  → <pkg>::IceParameters?
IceTransport.getRemoteParameters() → <pkg>::IceParameters?
IceTransport.onstatechange
IceTransport.ongatheringstatechange
IceTransport.onselectedcandidatepairchange
```

---

## StatsReport / Stats

```
// <pkg>::StatsReport は Map<string, <pkg>::Stats> に準拠
// 実装必須な stats type:
// - "codec"
// - "inbound-rtp"
// - "outbound-rtp"
// - "remote-inbound-rtp"
// - "remote-outbound-rtp"
// - "media-source"
// - "peer-connection"
// - "data-channel"
// - "transport"
// - "candidate-pair"
// - "local-candidate"
// - "remote-candidate"
```

---

## Deprecated / 実装不要 API

以下は **実装してはならない**:

| API (W3C 名 / 本実装での名) | 理由 |
|-----|------|
| `RTCPeerConnection.getLocalStreams()` / `PeerConnection.getLocalStreams()` | Deprecated (Plan B) |
| `RTCPeerConnection.getRemoteStreams()` / `PeerConnection.getRemoteStreams()` | Deprecated (Plan B) |
| `RTCPeerConnection.addStream()` / `PeerConnection.addStream()` | Deprecated |
| `RTCPeerConnection.removeStream()` / `PeerConnection.removeStream()` | Deprecated |
| `RTCPeerConnection.createDTMFSender()` / `PeerConnection.createDTMFSender()` | 別途 `DtmfSender` に移行済 |
| `RTCPeerConnection.onaddstream` / `PeerConnection.onaddstream` | Deprecated |
| `RTCPeerConnection.onremovestream` / `PeerConnection.onremovestream` | Deprecated |
| `RTCSessionDescription` (`SessionDescription`) のコンストラクタへの引数なし呼び出し | Deprecated |
| Plan B SDP セマンティクス | Deprecated (Unified Plan のみ実装) |
