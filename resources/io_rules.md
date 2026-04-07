# I/O 分離ルール

> **これはこのスキルの最重要ルールである。違反してはならない。**

---

## 各プロトコルモジュールの設計原則

各モジュール（ICE, DTLS, SCTP, SRTP, RTP）は **純粋なステートマシン** として実装する。

```
入力                                    モジュール                出力
────────────────────────────────────────────────────────────────────────
受信パケット (bytes, src_ip, src_port) ──▶ process_input()  ──▶ 送信すべきパケット (OutputPacket[])
タイマーイベント                       ──▶ handle_timeout() ──▶ 送信すべきパケット (OutputPacket[])
上位レイヤーデータ                     ──▶ send_data()      ──▶ 送信すべきパケット (OutputPacket[])
```

> **重要（UDPアドレス透過）**: `TransportController` から各モジュールへパケットを渡す際は、
> バイト列と**送信元 IP アドレス・ポート番号**を必ず一緒に渡すこと。
> ICE モジュールが STUN Binding Response の宛先を計算するために必要。
> 送信元 IP は**文字列型**として渡し、ソケット API が返す OS 固有のアドレス型（言語によって異なる）は
> `TransportController` の境界より外に出してはならない。
>
> 出力パケットも同様に宛先 IP・Port を構造体として保持し文字列型で返すこと:
> ```
> // 擬似コード（言語非依存）
> struct OutputPacket:
>     data:        bytes
>     remote_ip:   string   // ソケット API 固有の型は使わない
>     remote_port: int
>
> function process_input(packet: bytes, remote_ip: string, remote_port: int)
>     → (output_packets: OutputPacket[], next_timeout: Timeout?) | Error
> ```

- モジュール内部でソケットの `read()` / `write()` / `recv()` / `send()` を **呼び出してはならない**
- 言語のネットワークソケット API（UDP/TCP 層）をモジュール内部で **import / use してはならない**。具体的な禁止モジュール名は `language_bindings.md §2` を参照すること
- タイマーも同様: モジュール内部で `sleep()` / `setTimeout()` などを呼び出さず、タイムアウト時刻を返し呼び出し側がスケジュールする
- 乱数生成は許可（OS 標準の CSPRNG API を使用可）
- 暗号プリミティブは OS 標準の API を使用可（SKILL.md §0.3 で確認済みのもの）

---

## TransportController の責務

```
─────────────────────────────────────────────────────────────
                    TransportController
─────────────────────────────────────────────────────────────
  UDP Socket (言語標準 async)
    │
    ├─ 受信 ──▶ ICE.process_input(bytes, src_ip: string, src_port: int)
    │   src_ip/port を文字列で渡す ─── ソケット API 固有型は TransportController 内に閉じ込める
    │              └─▶ DTLS.process_input()
    │                     ├─▶ SRTP.process_input()
    │                     │       └─▶ RTP/RTCP 上位へ渡す
    │                     └─▶ SCTP.process_input()
    │                             └─▶ DataChannel 上位へ渡す
    │
    └─ 送信 ◀── OutputPacket(data, remote_ip: string, remote_port: int) を UDP に書き込む
                 ※ OS 固有のアドレス型への変換は TransportController 内でのみ行う
```

- `TransportController` は確定した言語の標準非同期システム（`language_bindings.md §1` 参照）を用いてイベントループを実装する
- 各モジュールの `process_input()` 戻り値の `OutputPacket` リストを UDP ソケットに書き込む
- タイマー管理: 各モジュールから返された次回タイムアウト時刻を管理し、期限到来時に `handle_timeout()` を呼び出す

---

## 禁止事項（違反チェックリスト）

実装後、`language_bindings.md §2` に記載された確定言語向けの grep コマンドを実行し、プロトコルモジュール内に直接ネットワーク I/O 呼び出しがないことを確認すること。出力が空であれば合格。
