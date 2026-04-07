# アーキテクチャ図 — WebRTC Library

## モジュール依存グラフ

```mermaid
graph TD
    A["peer_connection<br/>(RTCPeerConnection W3C API)"]

    B["sdp<br/>(RFC 8866 / 8829)"]
    C["transport<br/>(TransportController<br/>UDP I/O · async)"]

    D["ice<br/>(RFC 8445 / 8840)"]
    E["dtls<br/>(RFC 6347 / 9147)"]
    F["srtp<br/>(RFC 3711 / 7714)"]
    G["rtp<br/>(RFC 3550 / 3551)"]
    H["sctp<br/>(RFC 9260 / 8261)"]
    I["stun<br/>(RFC 8489)"]

    A --> B
    A --> C
    C --> D
    C --> E
    C --> F
    C --> G
    C --> H
    D --> I

    style C fill:#d4400a,color:#fff
    style A fill:#1a6eb5,color:#fff
```

> **赤**: ネットワーク I/O を持つ唯一のモジュール（`TransportController`）
> **青**: W3C API 公開レイヤー

---

## データフロー — 受信パス

```mermaid
sequenceDiagram
    participant UDP as UDP Socket<br/>(OS)
    participant TC as TransportController
    participant ICE as ICE StateMachine
    participant DTLS as DTLS StateMachine
    participant SRTP as SRTP Decrypt
    participant RTP as RTP Parser
    participant PC as PeerConnection

    UDP->>TC: recv(bytes)
    TC->>ICE: process_input(bytes)
    ICE-->>TC: (output_pkts[], next_timeout?)
    TC->>UDP: send(output_pkts)
    ICE-->>TC: demux_payload(bytes)
    TC->>DTLS: process_input(bytes)
    DTLS-->>TC: (output_pkts[], next_timeout?)
    TC->>UDP: send(output_pkts)
    DTLS-->>TC: plaintext(bytes)
    TC->>SRTP: decrypt(bytes)
    SRTP-->>TC: rtp_payload(bytes)
    TC->>RTP: parse(bytes)
    RTP-->>TC: RtpPacket
    TC->>PC: on_rtp(RtpPacket)
```

---

## データフロー — 送信パス

```mermaid
sequenceDiagram
    participant App as Application
    participant PC as PeerConnection
    participant TC as TransportController
    participant SRTP as SRTP Encrypt
    participant DTLS as DTLS StateMachine
    participant ICE as ICE StateMachine
    participant UDP as UDP Socket<br/>(OS)

    App->>PC: sender.send(rtp_packet)
    PC->>TC: send_rtp(rtp_packet)
    TC->>SRTP: encrypt(rtp_bytes)
    SRTP-->>TC: encrypted_bytes
    TC->>DTLS: wrap(encrypted_bytes)
    DTLS-->>TC: dtls_record_bytes[]
    TC->>ICE: send(dtls_record_bytes)
    ICE-->>TC: udp_payload_bytes[]
    TC->>UDP: send(udp_payload_bytes)
```

---

## ICE ステートマシン

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Gathering: setLocalDescription()
    Gathering --> Complete: all candidates gathered
    Gathering --> Checking: remote candidates added (Trickle)
    Complete --> Checking: setRemoteDescription()
    Checking --> Connected: candidate pair nominated
    Checking --> Failed: all pairs failed
    Connected --> Disconnected: consent check failed
    Disconnected --> Checking: ICE restart
    Connected --> Closed: close()
    Failed --> Closed: close()
```

---

## DTLS ハンドシェイク ステートマシン (RFC 6347)

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Connecting: ICE Connected
    Connecting --> Handshaking: ClientHello sent / received
    Handshaking --> Connected: Finished exchanged
    Handshaking --> Failed: fatal alert / timeout
    Connected --> Closed: close_notify
    Failed --> Closed: reset
```

---

## RTCPeerConnection ステート遷移 (W3C)

```mermaid
stateDiagram-v2
    direction LR
    [*] --> new
    new --> connecting: setLocalDescription + setRemoteDescription
    connecting --> connected: ICE + DTLS 完了
    connecting --> disconnected: ICE 切断
    connected --> disconnected: ICE 切断
    disconnected --> connecting: ICE restart
    connecting --> failed: ICE/DTLS 失敗
    connected --> closed: close()
    disconnected --> closed: close()
    failed --> closed: close()
```

---

## シグナリング状態機械 (RTCSignalingState)

```mermaid
stateDiagram-v2
    [*] --> stable
    stable --> have_local_offer: setLocalDescription(offer)
    stable --> have_remote_offer: setRemoteDescription(offer)
    have_local_offer --> stable: setRemoteDescription(answer)
    have_local_offer --> have_local_pranswer: setRemoteDescription(pranswer)
    have_local_pranswer --> stable: setRemoteDescription(answer)
    have_remote_offer --> stable: setLocalDescription(answer)
    have_remote_offer --> have_remote_pranswer: setLocalDescription(pranswer)
    have_remote_pranswer --> stable: setLocalDescription(answer)
    stable --> closed: close()
```
