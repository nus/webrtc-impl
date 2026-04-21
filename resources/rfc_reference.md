# RFC Reference — WebRTC Library Implementation

本ファイルは `SKILL.md` が参照する RFC の完全一覧である。
実装時は各 RFC の **MUST** / **SHOULD** / **MAY** 要件を厳密に適用すること。

---

## ICE / STUN / TURN

| RFC | タイトル | 重要セクション |
|-----|---------|--------------|
| [RFC 8445](https://www.rfc-editor.org/rfc/rfc8445) | Interactive Connectivity Establishment (ICE) | §5 (Gathering), §6 (Connectivity Checks), §7 (Nomination) |
| [RFC 8489](https://www.rfc-editor.org/rfc/rfc8489) | STUN (RFC 5389 を廃止) | §5 (Message Format), §14 (Attributes), §15 (Fingerprint) |
| [RFC 5389](https://www.rfc-editor.org/rfc/rfc5389) | STUN (旧版 — RFC 8489 で廃止、互換参照のみ) | — |
| [RFC 5245](https://www.rfc-editor.org/rfc/rfc5245) | ICE (旧版 — RFC 8445 で廃止、互換参照のみ) | — |
| [RFC 7675](https://www.rfc-editor.org/rfc/rfc7675) | STUN Usage for Consent Freshness | §4 (Consent Checks) |
| [RFC 8656](https://www.rfc-editor.org/rfc/rfc8656) | TURN (RFC 5766 を廃止) | 全体 |
| [RFC 5766](https://www.rfc-editor.org/rfc/rfc5766) | TURN (旧版 — RFC 8656 で廃止、互換参照のみ) | — |
| [RFC 6156](https://www.rfc-editor.org/rfc/rfc6156) | TURN Extension for IPv6 (**必須**) | §4 |
| [RFC 6062](https://www.rfc-editor.org/rfc/rfc6062) | TURN over TCP (**必須**) | §4 |
| [RFC 8838](https://www.rfc-editor.org/rfc/rfc8838) | Trickle ICE (プロトコル) | §4 (Procedures) |
| [RFC 8840](https://www.rfc-editor.org/rfc/rfc8840) | Trickle ICE (SDP) | §4 (Incremental Provisioning) |
| [RFC 8839](https://www.rfc-editor.org/rfc/rfc8839) | SDP for ICE | §5 (ice-ufrag, ice-pwd), §6 (Candidate Attribute) |
| [RFC 6544](https://www.rfc-editor.org/rfc/rfc6544) | ICE TCP | §4 |
| [RFC 7635](https://www.rfc-editor.org/rfc/rfc7635) | STUN Third Party Authorization | §4 |

---

## DTLS

| RFC | タイトル | 重要セクション |
|-----|---------|--------------|
| [RFC 6347](https://www.rfc-editor.org/rfc/rfc6347) | DTLS 1.2 | §4 (Record Layer), §4.2 (Handshake), §4.3 (Retransmission) |
| [RFC 9147](https://www.rfc-editor.org/rfc/rfc9147) | DTLS 1.3 | §4 (Record), §5 (Handshake) |
| [RFC 5764](https://www.rfc-editor.org/rfc/rfc5764) | DTLS-SRTP | §4 (use_srtp Extension), §4.2 (Key Derivation) |
| [RFC 8122](https://www.rfc-editor.org/rfc/rfc8122) | SDP Attributes for DTLS | §5 (fingerprint), §6 (setup) |
| [RFC 8842](https://www.rfc-editor.org/rfc/rfc8842) | DTLS in WebRTC | §4 |
| [RFC 7301](https://www.rfc-editor.org/rfc/rfc7301) | TLS ALPN | §3 (ProtocolNameList) |
| [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) | TLS 1.3 (DTLS 1.3 参照元) | §2 (Overview), §4 (Handshake) |
| [RFC 5705](https://www.rfc-editor.org/rfc/rfc5705) | TLS Keying Material Exporters | §3 (RFC 5764 から参照) |

---

## SCTP / データチャネル

| RFC | タイトル | 重要セクション |
|-----|---------|--------------|
| [RFC 9260](https://www.rfc-editor.org/rfc/rfc9260) | SCTP (RFC 4960 を廃止) | §3 (Packet Format), §4 (Association), §6 (Data Transfer), §8 (Fault Management) |
| [RFC 4960](https://www.rfc-editor.org/rfc/rfc4960) | SCTP (旧版 — RFC 9260 で廃止、互換参照のみ) | — |
| [RFC 8261](https://www.rfc-editor.org/rfc/rfc8261) | SCTP over DTLS | §4 (Encapsulation), §5 (MTU) |
| [RFC 8831](https://www.rfc-editor.org/rfc/rfc8831) | WebRTC Data Channels | §6 (Protocol), §8 (Security) |
| [RFC 8832](https://www.rfc-editor.org/rfc/rfc8832) | Data Channel Establishment Protocol (DCEP) | §5 (DATA_CHANNEL_OPEN), §6 (DATA_CHANNEL_ACK) |
| [RFC 3758](https://www.rfc-editor.org/rfc/rfc3758) | SCTP Partial Reliability | §3 (PR-SCTP Policy) |
| [RFC 6525](https://www.rfc-editor.org/rfc/rfc6525) | SCTP Stream Reconfiguration | §4 (Re-configuration Request) |
| [RFC 5061](https://www.rfc-editor.org/rfc/rfc5061) | SCTP Dynamic Address Reconfiguration | §4 |

---

## SRTP / RTP / RTCP

| RFC | タイトル | 重要セクション |
|-----|---------|--------------|
| [RFC 3711](https://www.rfc-editor.org/rfc/rfc3711) | SRTP | §3 (Packet Format), §4 (Encryption), §4.3 (Message Authentication) |
| [RFC 7714](https://www.rfc-editor.org/rfc/rfc7714) | AES-GCM for SRTP | §8 (Cipher Suites) |
| [RFC 3550](https://www.rfc-editor.org/rfc/rfc3550) | RTP | §5 (Packet Format), §6 (RTCP) |
| [RFC 3551](https://www.rfc-editor.org/rfc/rfc3551) | RTP Profile (AVP) | §4 (Payload Types) |
| [RFC 5124](https://www.rfc-editor.org/rfc/rfc5124) | Extended Secure RTP Profile (SAVPF) | §4 |
| [RFC 4585](https://www.rfc-editor.org/rfc/rfc4585) | RTCP-Based Feedback (RTP/AVPF) | §6 (FB Messages), §6.2 (NACK), §6.3 (PLI) |
| [RFC 4588](https://www.rfc-editor.org/rfc/rfc4588) | RTP Retransmission | §4 |
| [RFC 3611](https://www.rfc-editor.org/rfc/rfc3611) | RTCP Extended Report (XR) | §4 |
| [RFC 8285](https://www.rfc-editor.org/rfc/rfc8285) | RTP Header Extension (RFC 5285 を廃止) | §4 (One-Byte), §5 (Two-Byte) |
| [RFC 5285](https://www.rfc-editor.org/rfc/rfc5285) | RTP Header Extension (旧版 — RFC 8285 で廃止) | — |
| [RFC 5506](https://www.rfc-editor.org/rfc/rfc5506) | Reduced-Size RTCP (非 compound RTCP) | §2 |
| [RFC 7874](https://www.rfc-editor.org/rfc/rfc7874) | WebRTC Audio Codec and Processing Requirements | §3 (Codec), §4 (Processing) |
| [RFC 6464](https://www.rfc-editor.org/rfc/rfc6464) | Audio Level in RTP Header Extension | §3 |
| [RFC 5761](https://www.rfc-editor.org/rfc/rfc5761) | RTP/RTCP Multiplexing | §4 |
| [RFC 7742](https://www.rfc-editor.org/rfc/rfc7742) | WebRTC Video Processing | §4 |
| [RFC 6184](https://www.rfc-editor.org/rfc/rfc6184) | RTP Payload Format for H.264 | §5.4 (Single NAL), §5.7.1 (STAP-A), §5.8 (FU-A) |
| [RFC 7741](https://www.rfc-editor.org/rfc/rfc7741) | RTP Payload Format for VP8 | §4 (Payload Descriptor), §4.5 (Reference Picture) |
| [RFC 7587](https://www.rfc-editor.org/rfc/rfc7587) | RTP Payload Format for Opus | §4 (Frame Packing) |

---

## SDP / シグナリング

| RFC | タイトル | 重要セクション |
|-----|---------|--------------|
| [RFC 8866](https://www.rfc-editor.org/rfc/rfc8866) | SDP (最新版) | §5 (Session Description), §6 (Attributes) |
| [RFC 4566](https://www.rfc-editor.org/rfc/rfc4566) | SDP (旧版 — RFC 8866 で廃止、互換参照のみ) | — |
| [RFC 3264](https://www.rfc-editor.org/rfc/rfc3264) | Offer/Answer with SDP | §5 (Initial Offer/Answer) |
| [RFC 8829](https://www.rfc-editor.org/rfc/rfc8829) | JSEP (JavaScript Session Establishment Protocol) | §3 (State Machine), §4 (Interfaces), §5 (SDP Processing) |
| [RFC 9143](https://www.rfc-editor.org/rfc/rfc9143) | BUNDLE Grouping | §7 (SDP Attributes), §9 (Multiplexing) |
| [RFC 8853](https://www.rfc-editor.org/rfc/rfc8853) | Simulcast in SDP | §5 (rid, simulcast) |
| [RFC 8851](https://www.rfc-editor.org/rfc/rfc8851) | RID (Restriction Identifier) | §4 |
| [RFC 8854](https://www.rfc-editor.org/rfc/rfc8854) | WebRTC Forward Error Correction | §4 |

---

## WebRTC フレームワーク（必須）

| RFC | タイトル | 重要セクション |
|-----|---------|--------------|
| [RFC 8825](https://www.rfc-editor.org/rfc/rfc8825) | Overview: WebRTC Protocols | 全体 (実装の全体像・必須 RFC の総覧) |
| [RFC 8835](https://www.rfc-editor.org/rfc/rfc8835) | Transports for WebRTC | §3 (ICE 要件), §4 (DTLS 要件), §5 (データチャネル要件) |
| [RFC 8834](https://www.rfc-editor.org/rfc/rfc8834) | Media Transport and Use of RTP in WebRTC | §4 (RTP Usage) |
| [RFC 8836](https://www.rfc-editor.org/rfc/rfc8836) | Congestion Control for WebRTC | §4 (Requirements) |
| [RFC 8083](https://www.rfc-editor.org/rfc/rfc8083) | RTP Circuit Breaker | §4 (輻輳時の送信停止) |

## セキュリティ

| RFC | タイトル | 重要セクション |
|-----|---------|--------------|
| [RFC 8827](https://www.rfc-editor.org/rfc/rfc8827) | WebRTC Security Architecture | §3 (Threat Model), §4 (Security) |
| [RFC 8826](https://www.rfc-editor.org/rfc/rfc8826) | Security Considerations for WebRTC | 全体 |

### WebRTC セキュリティ上の必須制約

以下は RFC 8827 / RFC 8835 が定める normative な制約:

- **SDES 鍵管理は使用禁止** (RFC 8827 §4.1, RFC 8835 §4) — DTLS-SRTP のみ使用すること
- **ICE-lite はブラウザ端末で使用禁止** (RFC 8835 §3.1) — Full ICE を実装すること
- **Perfect Forward Secrecy (PFS) 必須** (RFC 8827 §4.3) — ECDHE 暗号スイートで充足
- **必須暗号スイート**: `TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256` (RFC 8827 §4.3)
- **ホスト候補の秘匿**: IP アドレスプライバシーのためホスト候補を抑制する機能を持つべき (RFC 8826 §4.6, SHOULD)
- **輻輳制御アルゴリズムを 1 つ以上実装** (RFC 8836 §4, MUST)
