# W3C WebRTC API リファレンス — 実装ガイド

W3C WebRTC 仕様: https://www.w3.org/TR/webrtc/ (Recommendation)  
統計仕様: https://www.w3.org/TR/webrtc-stats/ **(CR Draft — 実装前に最新版を要確認)**

---

## RTCConfiguration

```
dictionary RTCConfiguration {
  sequence<RTCIceServer>   iceServers;
  RTCIceTransportPolicy    iceTransportPolicy;    // "all" | "relay"
  RTCBundlePolicy          bundlePolicy;          // "balanced" | "max-compat" | "max-bundle"
  RTCRtcpMuxPolicy         rtcpMuxPolicy;         // "require"
  sequence<RTCCertificate> certificates;
  [EnforceRange]
  octet                    iceCandidatePoolSize = 0;
};

dictionary RTCIceServer {
  required (DOMString or sequence<DOMString>) urls;
  DOMString                username;
  DOMString                credential;
};
```

---

## RTCPeerConnection — メソッド詳細

### createOffer / createAnswer

```
createOffer(optional RTCOfferOptions options = {})  → Promise<RTCSessionDescriptionInit>
createAnswer(optional RTCAnswerOptions options = {}) → Promise<RTCSessionDescriptionInit>

dictionary RTCOfferOptions : RTCOfferAnswerOptions {
  boolean iceRestart = false;
  boolean offerToReceiveAudio;   // ※ Legacy, 使用非推奨 (transceiver 経由が正)
  boolean offerToReceiveVideo;   // ※ Legacy
};
```

> **実装注意**: `createOffer` は Unified Plan で動作する SDP を生成すること。Plan B SDP は生成してはならない。

### setLocalDescription / setRemoteDescription

```
setLocalDescription(optional RTCLocalSessionDescriptionInit description = {}) → Promise<void>
setRemoteDescription(RTCSessionDescriptionInit description) → Promise<void>

dictionary RTCSessionDescriptionInit {
  required RTCSdpType type;
  DOMString sdp = "";
};

// RTCSdpType = "offer" | "pranswer" | "answer" | "rollback"
```

### addIceCandidate

```
addIceCandidate(optional RTCIceCandidateInit candidate = {}) → Promise<void>

dictionary RTCIceCandidateInit {
  DOMString candidate = "";
  DOMString? sdpMid;
  unsigned short? sdpMLineIndex;
  DOMString? usernameFragment;
};
```

空の `candidate` を渡した場合は ICE gathering 完了を示す（Trickle ICE end-of-candidates）。

---

## RTCRtpCapabilities / Parameters

```
dictionary RTCRtpCodecCapability {
  required DOMString        mimeType;       // 例: "video/VP8"
  required unsigned long    clockRate;
  unsigned short            channels;       // audio only
  DOMString                 sdpFmtpLine;
};

dictionary RTCRtpHeaderExtensionCapability {
  DOMString uri;
};

dictionary RTCRtpCodecParameters {
  required octet            payloadType;
  required DOMString        mimeType;
  required unsigned long    clockRate;
  unsigned short            channels;
  DOMString                 sdpFmtpLine;
};
```

### 必須コーデック (RFC 7742 / 7874)

| メディア種別 | コーデック | MIME Type |
|------------|---------|-----------|
| 音声 | Opus | audio/opus |
| 音声 | G.711 μ-law | audio/PCMU |
| 音声 | G.711 A-law | audio/PCMA |
| 映像 | VP8 | video/VP8 |
| 映像 | H.264 Constrained Baseline | video/H264 |

> **注意**: コーデックの *エンコード/デコード* は本ライブラリのスコープ外。RTP パケットのペイロードをそのまま渡すこと。コーデックネゴシエーション（SDP fmtp パラメータ）は実装すること。

---

## RTCDataChannel — 詳細

### createDataChannel オプション

```
dictionary RTCDataChannelInit {
  boolean         ordered = true;
  unsigned short  maxPacketLifeTime;
  unsigned short  maxRetransmits;
  DOMString       protocol = "";
  boolean         negotiated = false;
  unsigned short  id;
};
```

`maxPacketLifeTime` と `maxRetransmits` は排他。両方指定した場合は `TypeError`。

### readyState 遷移

```
connecting → open → closing → closed
               ↑                ↓
               └────────────────┘ (再オープン不可)
```

### binaryType

`"arraybuffer"` のみ実装必須。`"blob"` はオプション（ブラウザ外実装では通常不要）。

---

## RTCStatsReport — 実装必須の Stats Types

### "peer-connection" stats

```
{
  type: "peer-connection",
  id: string,
  timestamp: DOMHighResTimeStamp,
  dataChannelsOpened: unsigned long,
  dataChannelsClosed:  unsigned long,
}
```

### "transport" stats

```
{
  type: "transport",
  id: string,
  timestamp: DOMHighResTimeStamp,
  bytesSent:            unsigned long long,
  bytesReceived:        unsigned long long,
  packetsSent:          unsigned long,
  packetsReceived:      unsigned long,
  dtlsState:            RTCDtlsTransportState,
  selectedCandidatePairId: string,
  localCertificateId:   string,
  remoteCertificateId:  string,
  tlsVersion:           string,  // 例: "DTLS_1_2"
  dtlsCipher:           string,
  srtpCipher:           string,
}
```

### "candidate-pair" stats

```
{
  type: "candidate-pair",
  id: string,
  timestamp: DOMHighResTimeStamp,
  transportId:          string,
  localCandidateId:     string,
  remoteCandidateId:    string,
  state:                RTCStatsIceCandidatePairState,
  nominated:            boolean,
  bytesSent:            unsigned long long,
  bytesReceived:        unsigned long long,
  totalRoundTripTime:   double,
  currentRoundTripTime: double,
  availableOutgoingBitrate: double,
  availableIncomingBitrate: double,
  requestsReceived:     unsigned long long,
  requestsSent:         unsigned long,
  responsesReceived:    unsigned long long,
  responsesSent:        unsigned long,
}
```

### "inbound-rtp" stats (最小セット)

```
{
  type: "inbound-rtp",
  id: string,
  timestamp: DOMHighResTimeStamp,
  kind:              "audio" | "video",
  ssrc:              unsigned long,
  packetsReceived:   unsigned long,
  bytesReceived:     unsigned long long,
  packetsLost:       long,
  jitter:            double,
  fractionLost:      double,
  lastPacketReceivedTimestamp: DOMHighResTimeStamp,
}
```

### "outbound-rtp" stats (最小セット)

```
{
  type: "outbound-rtp",
  id: string,
  timestamp: DOMHighResTimeStamp,
  kind:              "audio" | "video",
  ssrc:              unsigned long,
  packetsSent:       unsigned long,
  bytesSent:         unsigned long long,
}
```

---

## エラー型

```
RTCError extends DOMException {
  errorDetail: RTCErrorDetailType
  // "data-channel-failure" | "dtls-failure" | "fingerprint-failure" |
  // "sctp-failure" | "sdp-syntax-error" | "hardware-encoder-not-available" |
  // "hardware-encoder-error"

  // dtls-failure の場合
  receivedAlert?: unsigned long
  sentAlert?:     unsigned long

  // sdp-syntax-error の場合
  sdpLineNumber?: long
}
```

---

## イベント型

```
RTCPeerConnectionIceEvent {
  candidate: RTCIceCandidate?   // null = end-of-candidates
}

RTCPeerConnectionIceErrorEvent {
  address?:     DOMString
  port?:        unsigned short
  url:          DOMString
  errorCode:    unsigned short
  errorText:    DOMString
}

RTCTrackEvent {
  receiver:   RTCRtpReceiver
  track:      MediaStreamTrack
  streams:    sequence<MediaStream>
  transceiver: RTCRtpTransceiver
}

RTCDataChannelEvent {
  channel:    RTCDataChannel
}
```
