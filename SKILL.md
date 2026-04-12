---
name: webrtc-impl
description: >
  WebRTC ライブラリを RFC に準拠して実装するためのスキル。
  W3C WebRTC API 準拠の公開インターフェース (PeerConnection など) を §0.2 で定めた
  パッケージ名のネームスペース内で定義し、RTC プレフィックスを除いた名前で提供する。
  ICE / DTLS / SCTP / SRTP をプロトコル階層ごとに独立したライブラリとして実装する。
  各モジュールは純粋なステートマシンとして I/O を持たず、
  最上位の TransportController が実際の UDP 送受信を担当する。
  デバッグ時にも使用すること：WebRTC の E2E テスト失敗・ブラウザ相互運用問題・
  プロトコルエラーの調査では、まず resources/ 内の関連 RFC 仕様
  (rfc_specs.md, coding_guide.md の Chrome 相互接続注意事項) を読み、
  RFC 準拠の観点から原因を特定すること。
---

# WebRTC Library Implementation Skill

## 概要

このスキルは、WebRTC ライブラリを以下の原則に従って実装するためのガイドラインである。

- **RFC 準拠**: 各プロトコルは規定する RFC を忠実に実装する（→ `resources/rfc_specs.md`）
- **階層分離**: プロトコルごとに独立したモジュール / パッケージとして分割する（→ `resources/coding_guide.md`）
- **W3C API**: 公開 API は W3C WebRTC 仕様に準拠し、Deprecated な API は実装しない（→ `resources/w3c_api.md`）
- **パッケージネームスペース**: 公開インターフェース・型はすべて §0.2 で決定したパッケージ名のネームスペース内で定義する。W3C 仕様の `RTC` プレフィックスは除去し、`PeerConnection`・`DataChannel` 等の短縮名を使用する。言語がパッケージ / ネームスペースを持たない場合はパッケージ名をアンダースコア区切りでプレフィックスとして付与する（例: `mywebrtc_PeerConnection`）
- **I/O 分離**: 各プロトコルモジュールは直接ネットワーク I/O を行わない（→ `resources/io_rules.md`）
- **言語標準 async / callback**: 実装言語が提供する標準非同期システムを使用する
- **標準ライブラリのみ**: OS または言語標準で提供されるライブラリのみ使用する（外部クレートは不可）

---

## 0. スキル発動時の必須手順（言語選択）

> **このセクションはスキルを発動した直後に必ず実行すること。実装作業を開始する前に完了させること。**

このスキルはプログラミング言語を固定しない。スキル発動時に以下の手順で実装言語を確定させる。

### 0.1 ユーザーへの確認

実装を開始する前に、**ユーザーに必ず以下の情報を一つずつ順番に確認すること**。
一度に複数の質問をまとめて行ってはならない。一つの質問をし、回答を得てから次の質問を行うこと。
すべての回答が揃うまで実装を開始してはならない。

1. **実装言語** (必須 — 省略不可)
   言語の指定は自由。OS または言語標準ライブラリのみで
   WebRTC に必要な暗号プリミティブ（§0.3 参照）を呼び出せる言語を選ぶこと。

2. **パッケージ名 / モジュール名** (必須 — 省略不可)
   ライブラリのルート名を指定すること。指定した名前がプロジェクトファイルおよび
   各モジュールのネームスペース / パスのプレフィックスに使用される。
   (例: `mywebrtc`, `librtc`, `rtc-core` など)

3. **ターゲットプラットフォーム** (任意、デフォルト: Linux x86_64 / macOS arm64)

4. **実装スコープ** (任意、デフォルト: データチャネル + メディア送受信)
   - データチャネルのみ
   - データチャネル + メディア送受信

5. **命名規則の確認** (必須 — 省略不可)
   言語とパッケージ名が決まったら、`resources/w3c_api.md` の命名規則テーブルを参照し、
   確定した言語に対応する `RTCPeerConnection.createOffer()` の変換例を提示して
   ユーザーの承認を得ること。テーブルにない言語はパスカルケースをデフォルトとする。

すべての項目（1〜5）についての確認が終わったら、**確認結果を一覧としてまとめ、「この内容で実装を開始してもよろしいですか？」と最終確認を行うこと**。
ユーザーから承認を得るまで、次のステップ（§0.2）に進んだり実装を開始したりしてはならない。

### 0.2 言語確定後の作業

ユーザーの回答を受けて以下を行うこと:

1. **非同期パターン** を `resources/language_bindings.md §1` から確定言語の行を参照し、実装全体に適用する
2. **I/O 禁止確認コマンド** を `resources/language_bindings.md §2` から確定言語のコマンドを選択し、実装後の検証に使用する
3. `resources/language_bindings.md §4` に従って確定言語の **プロジェクトファイル** を生成する。このときユーザーが指定した **パッケージ名** をルート名・ネームスペース・パスプレフィックスに使用する
4. 決定した言語・パッケージ名・プラットフォーム・スコープを、プロジェクトルートの `README.md` に記録する
5. **§0.3 の暗号ライブラリ確認を実施する** — 全プリミティブが ✅ になるまで実装コードを書き始めてはならない

> **注意**: ユーザーが言語を指定しない場合は、**デフォルト言語を仮定せず**、実装を開始してはならない。言語が確定するまで §0.1 の確認を繰り返すこと。

### 0.3 暗号ライブラリの事前確認（必須）

> **言語とプラットフォームが確定したら、実装コードを一行も書く前に必ずこのセクションを実施すること。**

WebRTC が要求する全暗号プリミティブが、OS または言語標準ライブラリだけで提供されるかを確認する。
1つでも欠けている場合は実装を中断し、ユーザーに報告して対応を仰ぐこと。

#### 要求される暗号プリミティブ一覧

| # | プリミティブ | 用途 | 根拠 RFC | 必須度 |
|---|------------|------|---------|--------|
| 1 | **AES-128-CM** (AES Counter Mode) | SRTP 暗号化 | RFC 3711 §4.1 | MUST |
| 2 | **HMAC-SHA1-80** / **HMAC-SHA1-32** | SRTP メッセージ認証 | RFC 3711 §4.2 | MUST |
| 3 | **AES-128-GCM** / **AES-256-GCM** | DTLS 対称暗号 / SRTP AES-GCM | RFC 7742 §3, RFC 7714 | MUST |
| 4 | **ECDH (P-256)** または **X25519** | DTLS 鍵交換 | RFC 7742 §3 | MUST |
| 5 | **ECDSA** または **RSA (2048bit以上)** | DTLS 自己署名証明書 | RFC 8827 §6.5 | MUST |
| 6 | **SHA-256** | DTLS フィンガープリント | RFC 8122 §5 | MUST |
| 7 | **HKDF** または **TLS PRF** | DTLS-SRTP 鍵導出 (RFC 5764 §4.2) | RFC 5764 §4.2, RFC 5705 | MUST |
| 8 | **CSPRNG** (暗号論的擬似乱数) | nonce / IV / ufrag 生成 | RFC 8827 §6.1 | MUST |
| 9 | **SHA-1** | SRTP HMAC 計算 | RFC 3711 §4.2 | MUST |
| 10 | **CHACHA20-POLY1305** | DTLS 1.3 推奨暗号 | RFC 9147 | SHOULD |
| 11 | **CRC-32 (ITU V.42)** | STUN FINGERPRINT | RFC 5389 §15.5 | MUST |
| 12 | **CRC-32c (Castagnoli)** | SCTP チェックサム | RFC 4960 Appendix B | MUST |

#### 確認コマンド

確定した言語向けの確認コマンドは `resources/language_bindings.md §3` を参照すること。
確認コマンドを実行し、プリミティブごとに利用可否を確認する。

#### 確認結果の記録と判断

確認後、以下を `README.md` の "暗号ライブラリ確認結果" セクションに記録すること:

```
## 暗号ライブラリ確認結果

| プリミティブ | 利用可能 | 実装方法 |
|------------|---------|---------| 
| AES-128-CM | ✅ / ❌ | (例: OS 暗号 API の AES-CTR 機能経由) |
| HMAC-SHA1  | ✅ / ❌ | ... |
| AES-GCM    | ✅ / ❌ | ... |
| ECDH P-256 | ✅ / ❌ | ... |
| ECDSA      | ✅ / ❌ | ... |
| SHA-256    | ✅ / ❌ | ... |
| HKDF / PRF | ✅ / ❌ | ... |
| CSPRNG     | ✅ / ❌ | ... |
| CRC-32     | ✅ / ❌ | (例: テーブル駆動の純粋実装) |
| CRC-32c    | ✅ / ❌ | (例: テーブル駆動の純粋実装) |
```

> **CRC-32 と CRC-32c の混同に注意**: STUN FINGERPRINT は CRC-32 (ITU V.42, polynomial `0xEDB88320`) を使用する。
> SCTP チェックサムは CRC-32c (Castagnoli, polynomial `0x82F63B78`) を使用する。
> 名前が酷似しているが**異なるアルゴリズム**であり、混同すると Chrome がパケットをサイレント破棄する。
> 詳細は `resources/coding_guide.md` の「Chrome 相互接続の実装上の注意事項」を参照。

> **❌ が1つでもある場合**: 実装を停止し、ユーザーに以下を報告すること:
> - 不足しているプリミティブ名と用途
> - OS / 言語バージョン
> - 代替手段の有無（例: 別の OS API、別の言語バージョン）
> ユーザーの承認なしに外部ライブラリを追加してはならない。

---

## Draft 仕様の取り扱い

リソースファイルのうち Draft 段階の W3C 仕様に基づくものは、API が変更される可能性がある。
**該当するリソースファイルの実装に着手する前に、必ず仕様の最新版を Web から取得し、リソースファイルの内容と差分がないか確認すること。**
差分がある場合はリソースファイルを更新してから実装に入ること。

各リソースファイルの先頭に Draft 注記がある場合、そのファイルが対象である。

---

## リソースファイル一覧

詳細な仕様は以下のファイルを参照すること。実装フェーズに応じて必要なファイルのみ読み込むこと。

| ファイル | 内容 | 読むタイミング |
|---------|------|--------------|
| `resources/rfc_specs.md` | プロトコル階層図・各モジュールの RFC 対応表（ICE / DTLS / SCTP / SRTP / SDP） | 各プロトコルの実装開始前 |
| `resources/io_rules.md` | I/O 分離ルール・TransportController 設計（最重要ルール） | 実装開始前に必読 |
| `resources/w3c_api.md` | W3C WebRTC API 全インターフェース定義・Deprecated API 一覧 | PeerConnection 実装前 |
| `resources/w3c_media_capture.md` | W3C Media Capture and Streams API（MediaStream / MediaStreamTrack / MediaDevices）**[CR Draft]** | メディアキャプチャ実装前（**最新仕様を要確認**） |
| `resources/w3c_webcodecs.md` | W3C WebCodecs API（VideoEncoder / VideoDecoder / AudioEncoder / AudioDecoder）**[WD]** | コーデック実装前（**最新仕様を要確認**） |
| `resources/w3c_rtp_transport.md` | W3C RTP Transport API（RtpPacketSender / RtpPacketReceiver / RtpTransport）**[Draft]** | RTP Transport 実装前（**最新仕様を要確認**） |
| `resources/coding_guide.md` | モジュール構成・実装手順・コーディング規約・セキュリティ要件・**Chrome 相互接続の注意事項** | 実装開始前 |
| `resources/e2e_testing.md` | E2E テスト仕様（Chrome for Testing・シナリオ・シグナリングサーバー） | E2E テスト実装前 |
| `resources/language_bindings.md` | 言語別の非同期システム・I/O 禁止確認コマンド・暗号 API・プロジェクトファイル例 | §0.2 実施時 |
| `resources/architecture.md` | モジュール依存グラフ（Mermaid） | 設計確認時 |
| `resources/api_reference.md` | W3C API のステート遷移図 | 実装・デバッグ時 |
| `resources/rfc_reference.md` | 本スキルで参照する RFC の完全一覧 | 参照用 |
