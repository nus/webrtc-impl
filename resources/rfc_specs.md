# プロトコル階層と対応 RFC

## プロトコルスタック図

```
┌─────────────────────────────────────────────────────┐
│             W3C WebRTC API Layer                    │  <pkg>::PeerConnection, <pkg>::DataChannel,
│     (公開 API — §0.2 パッケージ名のネームスペース)    │  <pkg>::RtpSender, <pkg>::RtpReceiver, etc.
├─────────────────────────────────────────────────────┤
│              PeerConnection Controller              │  シグナリング統合・ネゴシエーション
├──────────────────────┬──────────────────────────────┤
│    SCTP / DCEP       │   SRTP / SRTCP               │  データチャネル    │  メディア
│  (RFC 8832, 4960)    │  (RFC 3711, 7714)            │
├──────────────────────┴──────────────────────────────┤
│                    DTLS 1.2 / 1.3                   │  RFC 6347 / 9147
│              (DTLS-SRTP: RFC 5764)                  │
├─────────────────────────────────────────────────────┤
│                ICE / STUN / TURN                    │  RFC 8445, 5389, 5766, 8656
│              (Trickle ICE: RFC 8840)                │
├─────────────────────────────────────────────────────┤
│            TransportController (UDP I/O)            │  言語標準 async runtime による UDP 送受信
└─────────────────────────────────────────────────────┘
```

---

## ICE モジュール

| 仕様 | RFC / 文書 | 必須度 |
|------|-----------|--------|
| Interactive Connectivity Establishment (ICE) | [RFC 8445](https://www.rfc-editor.org/rfc/rfc8445) | 必須 |
| STUN | [RFC 8489](https://www.rfc-editor.org/rfc/rfc8489) | 必須 (RFC 5389 を廃止) |
| STUN Usage for Consent Freshness | [RFC 7675](https://www.rfc-editor.org/rfc/rfc7675) | 必須 |
| TURN | [RFC 8656](https://www.rfc-editor.org/rfc/rfc8656) | 必須 (RFC 5766 を廃止) |
| TURN for IPv6 | [RFC 6156](https://www.rfc-editor.org/rfc/rfc6156) | 必須 |
| TURN over TCP | [RFC 6062](https://www.rfc-editor.org/rfc/rfc6062) | 必須 |
| Trickle ICE (プロトコル) | [RFC 8838](https://www.rfc-editor.org/rfc/rfc8838) | 必須 |
| Trickle ICE (SDP) | [RFC 8840](https://www.rfc-editor.org/rfc/rfc8840) | 必須 |
| ICE TCP | [RFC 6544](https://www.rfc-editor.org/rfc/rfc6544) | 任意 |
| STUN Extension for Third Party Authorization | [RFC 7635](https://www.rfc-editor.org/rfc/rfc7635) | 任意 |
| WebRTC ICE Candidate Type & TCP Extensions | [RFC 8839](https://www.rfc-editor.org/rfc/rfc8839) | 必須 |

---

## DTLS モジュール

| 仕様 | RFC / 文書 | 必須度 |
|------|-----------|--------|
| DTLS 1.2 | [RFC 6347](https://www.rfc-editor.org/rfc/rfc6347) | 必須 |
| DTLS 1.3 | [RFC 9147](https://www.rfc-editor.org/rfc/rfc9147) | 推奨 |
| DTLS-SRTP (Key Material Export) | [RFC 5764](https://www.rfc-editor.org/rfc/rfc5764) | 必須 |
| DTLS Extension for TLS 1.3 | [RFC 8842](https://www.rfc-editor.org/rfc/rfc8842) | 推奨 |
| TLS ALPN (for WebRTC) | [RFC 7301](https://www.rfc-editor.org/rfc/rfc7301) | 必須 |
| TLS 1.3 (base) | [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) | 参照 |
| Cryptographic Algorithms for WebRTC | [RFC 7742](https://www.rfc-editor.org/rfc/rfc7742) | 必須 |
| Extended Master Secret for TLS | [RFC 7627](https://www.rfc-editor.org/rfc/rfc7627) | 必須 |

---

## SCTP モジュール（データチャネル用）

| 仕様 | RFC / 文書 | 必須度 |
|------|-----------|--------|
| Stream Control Transmission Protocol (SCTP) | [RFC 9260](https://www.rfc-editor.org/rfc/rfc9260) | 必須 (RFC 4960 を廃止) |
| SCTP over DTLS (WebRTC Data Channel) | [RFC 8261](https://www.rfc-editor.org/rfc/rfc8261) | 必須 |
| Data Channel Establishment Protocol (DCEP) | [RFC 8832](https://www.rfc-editor.org/rfc/rfc8832) | 必須 |
| WebRTC Data Channels | [RFC 8831](https://www.rfc-editor.org/rfc/rfc8831) | 必須 |
| SCTP Partial Reliability Extension | [RFC 3758](https://www.rfc-editor.org/rfc/rfc3758) | 必須 |
| SCTP Stream Reconfiguration | [RFC 6525](https://www.rfc-editor.org/rfc/rfc6525) | 必須 |

---

## SRTP / RTP モジュール

| 仕様 | RFC / 文書 | 必須度 |
|------|-----------|--------|
| Secure Real-time Transport Protocol (SRTP) | [RFC 3711](https://www.rfc-editor.org/rfc/rfc3711) | 必須 |
| RTP | [RFC 3550](https://www.rfc-editor.org/rfc/rfc3550) | 必須 |
| RTP Profile for Audio/Video (AVP) | [RFC 3551](https://www.rfc-editor.org/rfc/rfc3551) | 必須 |
| Extended Secure RTP Profile (SAVPF) | [RFC 5124](https://www.rfc-editor.org/rfc/rfc5124) | 必須 |
| RTP for WebRTC | [RFC 7742](https://www.rfc-editor.org/rfc/rfc7742) | 必須 |
| SRTCP | [RFC 3711](https://www.rfc-editor.org/rfc/rfc3711) §3.4 | 必須 |
| RTCP Extended Report (XR) | [RFC 3611](https://www.rfc-editor.org/rfc/rfc3611) | 推奨 |
| RTCP Feedback (NACK, PLI, FIR) | [RFC 4585](https://www.rfc-editor.org/rfc/rfc4585) | 必須 |
| RTP Retransmission | [RFC 4588](https://www.rfc-editor.org/rfc/rfc4588) | 推奨 |
| Transport-Wide Congestion Control | [draft-holmer-rmcat-transport-wide-cc-extensions-01](https://datatracker.ietf.org/doc/html/draft-holmer-rmcat-transport-wide-cc-extensions-01) | 推奨 |
| Transport-Wide Congestion Control | [draft-holmer-rmcat-transport-wide-cc-extensions-01](https://datatracker.ietf.org/doc/html/draft-holmer-rmcat-transport-wide-cc-extensions-01) | 推奨 |
| Bandwidth Estimation (REMB) | [draft-alvestrand-rmcat-remb] | 任意 (transport-cc 有効時は Chrome に無視される) |
| RTP Header Extension | [RFC 8285](https://www.rfc-editor.org/rfc/rfc8285) | 必須 (RFC 5285 を廃止) |
| Reduced-Size RTCP | [RFC 5506](https://www.rfc-editor.org/rfc/rfc5506) | 必須 |
| WebRTC Audio Codec Requirements | [RFC 7874](https://www.rfc-editor.org/rfc/rfc7874) | 必須 |
| RTP Circuit Breaker | [RFC 8083](https://www.rfc-editor.org/rfc/rfc8083) | 推奨 |
| Audio Level in RTP Header Extension | [RFC 6464](https://www.rfc-editor.org/rfc/rfc6464) | 推奨 |
| Video Orientation in RTP Header Extension | [RFC-ietf-avtext-video-orientation] | 推奨 |
| AES-128-CM-HMAC-SHA1-80 / HMAC-SHA1-32 | RFC 3711 §4.1 | 必須 |
| SRTP with AES-GCM | [RFC 7714](https://www.rfc-editor.org/rfc/rfc7714) | 推奨 |

---

## コーデック RTP ペイロード形式

各コーデックを使用する場合に対応する RTP ペイロード形式。packetizer / depacketizer は対応する RFC の必須セクションを網羅すること (特に Single NAL / STAP / FU の 3 種はブラウザ送信で実際に使われるので受信側で全て実装する)。

| 仕様 | RFC / 文書 | 必須度 |
|------|-----------|--------|
| H.264 RTP Payload Format | [RFC 6184](https://www.rfc-editor.org/rfc/rfc6184) | 必須 (H.264 を扱う場合) |
| VP8 RTP Payload Format | [RFC 7741](https://www.rfc-editor.org/rfc/rfc7741) | 必須 (VP8 を扱う場合) |
| Opus RTP Payload Format | [RFC 7587](https://www.rfc-editor.org/rfc/rfc7587) | 必須 (Opus を扱う場合) |

**H.264 (RFC 6184) 実装上のポイント**:

- `packetization-mode=1` で Single NAL (§5.4) / STAP-A (§5.7.1) / FU-A (§5.8) の 3 種を送受信できる必要がある
- **STAP-A を受信で無視してはならない**: Chrome 等は SPS (NAL type 7) と PPS (NAL type 8) を STAP-A で 1 RTP にまとめて送る。depacketizer が Single NAL と FU-A しか対応していないと SPS/PPS が抽出されず decoder が初期化できない
- RTP marker bit: NAL が複数 RTP に跨る場合、marker は最後の NAL の最後の RTP にのみ付く (フレーム末尾を示す)
- profile-level-id: `42e01f` (Constrained Baseline 3.1) が Chrome/Firefox との互換性最大。offer / answer の fmtp 両方に記載する

---

## SDP / シグナリングモジュール

| 仕様 | RFC / 文書 | 必須度 |
|------|-----------|--------|
| SDP | [RFC 8866](https://www.rfc-editor.org/rfc/rfc8866) | 必須 |
| Offer/Answer with SDP | [RFC 3264](https://www.rfc-editor.org/rfc/rfc3264) | 必須 |
| SDP for WebRTC (JSEP) | [RFC 8829](https://www.rfc-editor.org/rfc/rfc8829) | 必須 |
| ICE attributes in SDP | [RFC 8839](https://www.rfc-editor.org/rfc/rfc8839) | 必須 |
| DTLS attributes in SDP | [RFC 8122](https://www.rfc-editor.org/rfc/rfc8122) | 必須 |
| RTP/RTCP Multiplexing | [RFC 5761](https://www.rfc-editor.org/rfc/rfc5761) | 必須 |
| BUNDLE Grouping | [RFC 9143](https://www.rfc-editor.org/rfc/rfc9143) | 必須 |
| RTCP Feedback Attributes in SDP | [RFC 4585](https://www.rfc-editor.org/rfc/rfc4585) §4 | 必須 |
| Unified Plan SDP | [RFC 8829](https://www.rfc-editor.org/rfc/rfc8829) | 必須 |
| simulcast SDP attribute | [RFC 8853](https://www.rfc-editor.org/rfc/rfc8853) | 推奨 |
| RID (Restriction Identifier) | [RFC 8851](https://www.rfc-editor.org/rfc/rfc8851) | 推奨 |
