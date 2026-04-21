# コーディングガイドライン・実装手順

---

## モジュール構成

実装は以下のディレクトリ / パッケージ構成で分割すること。ルートには言語に応じた適切なプロジェクトファイルを置く。

```
webrtc/
├── transport/          # TransportController: UDP I/O のみ (言語標準 async)
│   └── ...
├── stun/               # STUN パーサー・ビルダー (RFC 8489)
│   └── ...
├── ice/                # ICE ステートマシン (RFC 8445, 8840)
│   └── ...
├── dtls/               # DTLS ステートマシン (RFC 6347 / 9147)
│   └── ...
├── srtp/               # SRTP/SRTCP 暗号化・復号 (RFC 3711, 7714)
│   └── ...
├── rtp/                # RTP/RTCP パーサー・ビルダー (RFC 3550, 3551)
│   └── ...
├── sctp/               # SCTP ステートマシン (RFC 9260, 8261)
│   └── ...
├── sdp/                # SDP パーサー・ビルダー (RFC 8866, 8829)
│   └── ...
└── peer_connection/    # PeerConnection 実装 (W3C API, §0.2 パッケージのネームスペース内)
    └── ...
```

---

## 非同期システムの使用方針

### 標準非同期システムの使用方針

実装言語は SKILL.md §0 の手順で確定する。確定後は `language_bindings.md §1` を参照し、その言語の標準非同期システムとソケット API を `TransportController` のみで使用すること。

> **制約**: `language_bindings.md §1` に示すソケット API は `TransportController` 以外のモジュールで使用してはならない（`io_rules.md` 参照）。

### タイマー管理パターン

各プロトコルモジュールはタイマー値を返す。`TransportController` がスケジュールする:

```
// 【擬似コード — 言語非依存】

// タイムアウト情報
record Timeout:
    at:    Instant      // タイムアウトが発生する絶対時刻
    token: TimerToken   // どのタイマーか識別するトークン

// 各モジュールが提供する関数
function process_input(pkt: bytes)
    -> (output_packets: bytes[], next_timeout: Timeout?)

function handle_timeout(token: TimerToken)
    -> (output_packets: bytes[], next_timeout: Timeout?)
```

---

## 実装手順

エージェントはこの手順に従ってプロジェクトを実装すること。

### Step 1: プロジェクト構造の作成

1. **SKILL.md §0 の言語選択手順を完了させること**（未完了の場合はここで停止してユーザーに確認する）
2. `language_bindings.md §4` を参照し、確定した言語に対応するプロジェクトファイル構成でディレクトリを作成する
3. 上記のモジュール構成に従って各モジュールのディレクトリを作成する
4. 依存関係: **言語標準ライブラリのみ**（外部ライブラリ / パッケージは不可）

### Step 2: 低レイヤーから順に実装

以下の順序で実装する（各ステップ後にユニットテストを追加する）:

```
1. stun/     ← STUN メッセージパーサー・ビルダー
2. ice/      ← ICE ステートマシン (STUN を依存)
3. dtls/     ← DTLS ハンドシェイクステートマシン (OS crypto API 使用)
4. srtp/     ← SRTP/SRTCP 暗号化・復号
5. rtp/      ← RTP/RTCP パーサー・ビルダー
6. sctp/     ← SCTP ステートマシン
7. sdp/      ← SDP パーサー・ビルダー
8. transport/← TransportController (UDP I/O)
9. peer_connection/ ← PeerConnection W3C API (<pkg>::PeerConnection)
```

### Step 3: 統合テスト（ループバック）

同一プロセス内で2つの `<pkg>::PeerConnection` を作成し、シグナリングをメモリ上でやり取りして接続確立・データ送受信を検証する。

### Step 4: E2E テスト

`test/e2e/` ディレクトリに各ブラウザ・実装との相互接続テストを配置する。詳細は **`e2e_testing.md`** を参照。

---

## コーディング規約

### 全般

- 各モジュールの公開 API には必ずドキュメントコメントを記述する
- RFC のセクション番号を参照する場合は `RFC 8445 §6.1.1` の形式でコメントを記述する
- エラー処理: パニック / 例外を外部 API から漏らさない。戻り値の型で明示する
- ユニットテスト: 各モジュールに RFC の MUST 要件をカバーするテストケースを含める
- **デフォルト引数にリテラルのコレクションを使わない**: 属性リスト等を持つモデルクラスのコンストラクターに
  「コンパイル時定数の空コレクション」をデフォルト値として渡してはならない。
  後から要素を追加しようとした際に実行時エラーになる言語がある。
  代わりに「省略可能引数 + null のとき新しい空コレクションを生成する」パターンを使うこと:
  ```
  // 擬似コード（言語非依存）
  // NG: attributes = CONST_EMPTY_LIST
  // OK: attributes?: List  →  this.attributes = attributes ?? new List()
  ```

### パケット処理の設計原則

パーサーとビルダーは以下のセマンティクスを持つこと。実装言語の型システムで最も自然な形に変換する（`language_bindings.md §5` 参照）。

```
// 【擬似コード — 言語非依存】

// パーサー: 入力バイト列から構造体を生成する。入力を変更しない。
// 成功時は解析済み構造体、失敗時はエラーを返す。
function parse(raw: bytes) -> Message | ParseError

// ビルダー: 構造体をバイト列に変換する。失敗しない（infallible）。
function build(self) -> bytes
```

### ステートマシンの抽象インターフェース

全プロトコルモジュール（ICE, DTLS, SCTP, SRTP, RTP）は以下の抽象インターフェースを満たすこと。
これらのインターフェースも §0.2 で決定したパッケージ名のネームスペース内で定義する（例: `<pkg>::IceStateMachine`）。
言語ごとの具体的な型・構文への変換は `language_bindings.md §5` を参照する。

```
// 【擬似コード — 言語非依存】
// インターフェース名例: <pkg>::IceStateMachine, <pkg>::DtlsStateMachine, etc.

interface <pkg>::ProtocolStateMachine:

    // 受信パケットを処理し、送信すべきパケット列とタイムアウト情報を返す。
    // エラー時は処理失敗を示す値を返す。
    function process_input(packet: bytes)
        -> (output_packets: bytes[], next_timeout: Timeout?) | Error

    // タイムアウト発生時に TransportController から呼び出される。
    function handle_timeout(token: TimerToken)
        -> (output_packets: bytes[], next_timeout: Timeout?) | Error

    // 現在のステートマシン状態を返す。
    function state() -> State
```

---

## 暗号・セキュリティ要件

### DTLS 実装の制約

- 暗号プリミティブの自前実装は **禁止**。OS が提供する暗号 API（SKILL.md §0.3 で事前確認済みのもの）を使用すること
- 多くの言語標準ライブラリは DTLS を直接サポートしないため、以下のアプローチを取る:
  - DTLS 1.2 のハンドシェイク・レコード層ステートマシンを RFC 6347 に基づいて実装する
  - 暗号演算は SKILL.md §0.3 の確認結果に従い OS の暗号 API に委譲する
- 使用する OS 暗号 API の具体的な呼び出し方法は `language_bindings.md §3` を参照すること

### SRTP キー管理

- DTLS ハンドシェイク完了後、RFC 5764 の `use_srtp` extension で合意した鍵素材を RFC 5705 (Keying Material Exporters) で導出する
- 鍵素材はメモリ上でのみ保持し、ログに出力しない

---

## Chrome 相互接続の実装上の注意事項（Interop Pitfalls）

> **重要**: 以下は実際の Chrome E2E テストで発見された落とし穴である。
> RFC を正しく読んでいても陥りやすい問題をまとめている。

### CRC-32 と CRC-32c は異なるアルゴリズムである

| 用途 | アルゴリズム | 多項式 (reflected) | 根拠 |
|------|------------|-------------------|------|
| **STUN FINGERPRINT** | CRC-32 (ITU V.42 / ISO 3309) | `0xEDB88320` | RFC 8489 §14.7 (旧 RFC 5389 §15.5) — "CRC-32 [ITU.V42.2002]" |
| **SCTP チェックサム** | CRC-32c (Castagnoli) | `0x82F63B78` | RFC 9260 Appendix A (旧 RFC 4960 Appendix B) |

- RFC 8489 §14.7 は "CRC-32" と記述しており CRC-32**c** ではない。名前が似ているため混同しやすい
- **STUN FINGERPRINT に CRC-32c を使うと Chrome がパケットをサイレント破棄する**（エラー応答なし）
- 実装時は **別クラス / 別関数** として分離し、混同を防ぐこと

### DTLS サーバー側ハンドシェイクの完全実装が必要

Chrome の SDP に `a=setup:active` がある場合、Chrome が DTLS クライアントとなり、自側は DTLS **サーバー** になる。サーバー側は以下を実装する必要がある:

1. **HelloVerifyRequest** — DTLS cookie 検証（DoS 対策）
2. **ServerHello** — `extended_master_secret` 拡張 (RFC 7627) を必ず含めること。Chrome はこの拡張がない ServerHello を拒否する
3. **Certificate** — 自己署名 X.509 DER 証明書
4. **ServerKeyExchange** — ECDHE パラメータ + ECDSA 署名。署名対象は `client_random || server_random || ec_params`
5. **ServerHelloDone** — 空ボディ
6. クライアント Flight 受信後: **ChangeCipherSpec + Finished** を送信

Chrome の ClientHello は TLS 拡張が多く MTU を超えるため、**DTLS ハンドシェイクフラグメント再組立** (RFC 6347 §4.2.3) が必須。

### Extended Master Secret (RFC 7627) は Chrome が必須要求

- ServerHello に `extended_master_secret` 拡張 (type `0x0017`, 空データ) を含めないと Chrome が `unexpected_message` alert を返す
- master secret の計算方法も変わる:
  - 標準: `PRF(premaster, "master secret", client_random || server_random)`
  - 拡張: `PRF(premaster, "extended master secret", session_hash)` — `session_hash` は ClientKeyExchange までのハンドシェイクメッセージの SHA-256 ハッシュ

### DTLS ClientHello に必要な TLS 拡張

ECDHE-ECDSA 暗号スイートを使う場合、ClientHello には以下の拡張がすべて必要。不足すると Chrome が `handshake_failure` alert を返す:

| 拡張 | Type | 内容 |
|------|------|------|
| `extended_master_secret` | 0x0017 | 空データ |
| `supported_groups` | 0x000A | secp256r1 (0x0017) を含む |
| `signature_algorithms` | 0x000D | ecdsa_secp256r1_sha256 (0x0403) を含む |
| `use_srtp` | 0x000E | SRTP_AES128_CM_HMAC_SHA1_80 (0x0001) |

### ECDSA 署名: ServerKeyExchange と CertificateVerify で方式が異なる

OS 暗号 API の ECDSA 署名には「Message 方式」（内部で SHA-256）と「Digest 方式」（ハッシュ済みデータをそのまま署名）がある。DTLS ハンドシェイクでは両方を使い分ける必要がある:

| メッセージ | 署名対象 | 方式 |
|-----------|---------|------|
| **ServerKeyExchange** | 生データ (`client_random \|\| server_random \|\| ec_params`) | Message 方式（内部で SHA-256） |
| **CertificateVerify** | SHA-256 済みトランスクリプトハッシュ | Digest 方式（追加ハッシュなし） |

同一の `sign()` 関数で両方を処理すると片方が壊れる。`sign(message)` と `signDigest(hash)` の 2 関数を用意すること。

### Extended Master Secret の session_hash には ClientKeyExchange を含める

RFC 7627 §4: `session_hash = Hash(handshake_messages up to and including ClientKeyExchange)`

クライアント側で master secret を計算するタイミングに注意:
- **誤**: ServerHelloDone 受信時に計算（CKE がまだトランスクリプトにない）
- **正**: Certificate + ClientKeyExchange をトランスクリプトに追加した **後** に計算

### DTLS/SCTP ロールマッピング

WebRTC では **DTLS クライアント = SCTP クライアント** (RFC 8841 §5):

- DTLS client (Chrome `a=setup:active`) → SCTP INIT を送信する側
- DTLS server (自側) → SCTP INIT を**待つ**側。自発的に `connect()` / INIT を送信しない

### SCTP CRC-32c チェックサムは Chrome が検証する

- RFC 8261 §5 は「SCTP over DTLS ではチェックサム = 0」と規定しているが、Chrome の usrsctp 実装は CRC-32c を検証する
- チェックサムが 0 のパケットは Chrome がサイレント破棄する
- 実装では **CRC-32c を正しく計算して設定する** こと（チェックサムフィールドを 0 にしてから全体の CRC-32c を計算し、リトルエンディアンで格納）

### PeerConnection の出力パケット送信漏れ

ステートマシンのメソッド (`processInput`, `connect`, `openDataChannel`, `sendData`) は `Result<ProcessResult>` を返すが、**戻り値の `outputPackets` を実際に送信しないと何も起きない**:

- `_sctp.connect()` → SCTP INIT パケットを含む → `transport.sendSctp()` で送信が必要
- `_sctp.openDataChannel()` → DCEP OPEN DATA チャンクを含む → 送信が必要
- `_sctp.sendData()` → DATA チャンクを含む → 送信が必要
- `onConnected` コールバック内で SCTP を開始する場合、DTLS CCS+Finished より先に SCTP INIT が送信されないよう **遅延実行** (microtask / Timer.run) が必要

### SCTP DATA チャンク TSN の一意性

SCTP メッセージをフラグメント分割する場合、**各フラグメントに固有の TSN** を割り当てること。全フラグメントに同一 TSN を使用すると SACK 処理が破綻する。

### DCEP OPEN の pending 状態管理

`openDataChannel()` で DCEP OPEN を送信した際、ストリーム ID と OPEN メッセージを `_pendingOpen` マップに保存しておくこと。Chrome から DCEP ACK が返ってきた際にこのマップを参照して対応するローカルチャネルを特定し `open` 状態に遷移させる。

### SRTP KDF ラベルの XOR 位置 (RFC 3711 §4.3.1)

SRTP セッション鍵導出の `key_id = label || r` は 7 バイト（1 バイト label + 6 バイト r）であり、14 バイトの master_salt の **右寄せ** で XOR される。label が入るのは salt のバイトインデックス **7**（0-indexed）である:

```
master_salt: [s0, s1, s2, s3, s4, s5, s6, s7, s8, s9, s10, s11, s12, s13]
key_id:                                     [label,  0,   0,   0,   0,   0,   0 ]
                                              ↑ byte 7
```

- **誤り**: `salt[7] ^= (label >> 8); salt[8] ^= (label & 0xFF);` — label が 1 バイトの場合、byte 8 に入ってしまう
- **正解**: `salt[7] ^= label;` — label は常にバイト 7 に XOR する

このバグは SRTP の自己ラウンドトリップテストでは発見できない（暗号化と復号が同じ誤ったオフセットを使うため）。Chrome との E2E テストでのみ発覚する。

### SRTP IV の ROC と SEQ は別のバイト位置に配置する (RFC 3711 §4.1.1)

`IV = (k_s * 2^16) XOR (SSRC * 2^64) XOR (i * 2^16)` の 128 ビット IV で、ROC と SEQ を以下の位置に配置すること:

```
byte:  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15
salt:  [──────── salt (14 bytes) ────────────]  0   0
SSRC:                 [SSRC 4B ]
ROC:                                [ROC  4B ]
SEQ:                                          [SEQ ]
```

`index = ROC*65536+SEQ` を 32 ビット整数として bytes 8-11 にまとめて入れてはならない。ROC (32-bit) を bytes 8-11、SEQ (16-bit) を bytes 12-13 に分離して配置する。自己テストでは発見不可能。Pion 等の参照実装で復号比較して検証すること。

### AES-CM のカウンターはビッグエンディアンで実装する (RFC 3711 §4.1.1)

OS の AES-CTR API はカウンターのエンディアンがデフォルトでリトルエンディアンの場合がある（例: macOS CommonCrypto）。**AES-ECB でブロック単位に暗号化し、手動でビッグエンディアンカウンターをインクリメント**する方が確実:

```
// 擬似コード
for block in 0..N:
    keystream[block] = AES_ECB(key, counter_block)
    counter_block[15]++  // big-endian increment (carry to 14, 13, ...)
ciphertext = plaintext XOR keystream
```

### SRTP 暗号実装の検証用テストベクトル

以下のテストベクトルで暗号実装の正しさを検証すること。全て通過しない場合、Chrome 等との相互接続は不可能。

**1. AES-CM KDF (RFC 3711 Appendix B.3)**

```
master_key:  e1f97a0d3e018be0d64fa32c06de4139
master_salt: 0ec675ad498afeebb6960b3aabe6 (14 bytes)

KDF label=0x00 (cipher key):
  IV = 0ec675ad498afeebb6960b3aabe60000
  session_key = c61e7a93744f39ee10734afe3ff7a087
```

KDF の IV 構築: `salt[7] ^= label`, 末尾 2 バイトは `0x0000`。label=0 は XOR なし。

**2. SRTP パケット暗号化 IV**

```
session_enc_salt: fde65bcd987230a5fd01a1105f25 (14 bytes)
SSRC:  0xefd852e9
SEQ:   0x230c (= 8972)
ROC:   0

正しい IV: fde65bcd77aa624cfd01a1105f25230c0000 (16 bytes)
```

計算手順:
1. `iv[0:14] = enc_salt`
2. `iv[4:8] ^= SSRC` (big-endian)
3. `iv[8:12] ^= ROC` (big-endian)
4. `iv[12:14] ^= SEQ` (big-endian)
5. `iv[14:16] = 0x0000`

**3. SRTP フルパケット暗号化**

```
master_key:       cbb4dbee739b8770cd9e2bc656c807ff
master_salt:      be1ce0813afccf2904b688a13b47

導出セッション鍵:
  enc_key:  e37055f56e5a681ed4277434b7a4e2ce
  auth_key: 01ba9dcfc97bc080f1648441aca0e512a7faa7a4
  enc_salt: fde65bcd987230a5fd01a1105f25

平文 RTP (44 bytes):
  80ef230c6fd0c36defd852e9
  e5785b33ae099c44a0f4e9d7d67d7ce56c154bdefcf0bb2f24ec7fe864e6e099

暗号文 SRTP (54 bytes):
  80ef230c6fd0c36defd852e9
  25d21cccc4071aab25794de509e7415c907c74eef60cd482539e6112718469c5
  bb3801440e93fd560be2

auth_tag = HMAC-SHA1(auth_key, header + encrypted_payload + ROC)[0:10]
ROC = 0x00000000
```

自己ラウンドトリップテストだけでは IV 位置やカウンターエンディアンのバグを検出できない。必ず Pion 等の参照実装との相互復号検証を行うこと。

### その他の暗号・ハッシュ検証用テストベクトル

**CRC-32 (STUN FINGERPRINT)**

```
入力: "123456789" (ASCII 9 bytes)
CRC-32 (ITU V.42, polynomial 0xEDB88320): 0xCBF43926
STUN FINGERPRINT = CRC-32 XOR 0x5354554E: 0x98A01C68
```

**CRC-32c (SCTP チェックサム)**

```
入力: "123456789" (ASCII 9 bytes)
CRC-32c (Castagnoli, polynomial 0x82F63B78): 0xE3069283
```

CRC-32 と CRC-32c は多項式が異なる別アルゴリズム。混同すると Chrome がパケットを無言で破棄する。

**HMAC-SHA1 (STUN MESSAGE-INTEGRITY, RFC 2202 Test Case 2)**

```
key:    "Jefe" (4 bytes)
data:   "what do ya want for nothing?" (28 bytes)
HMAC-SHA1: effcdf6ae5eb2fa2d27416d5f184df9c259a7c79
```

**SHA-256 (DTLS ハンドシェイクハッシュ, NIST FIPS 180-4)**

```
入力: "abc" (3 bytes)
SHA-256: ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
```

**AES-128-GCM (DTLS record 暗号化, NIST SP 800-38D Test Case 3)**

```
key:        feffe9928665731c6d6a8f9467308308
iv:         cafebabefacedbaddecaf888
plaintext:  d9313225f88406e5a55909c5aff5269a86a7a9531534f7da2e4c303d8a318a72
            1c3c0c95956809532fcf0e2449a6b525b16aedf5aa0de657ba637b391aafd255
aad:        (empty)
ciphertext: 42831ec2217774244b7221b784d0d49ce3aa212f2c02a4e035c17e2329aca12e
            21d514b25466931c7d8f6a5aac84aa051ba30b396a0aac973d58e091473f5985
auth_tag:   4d5c2af327cd64a62cf35abd2ba6fab4
```

### SRTP 送受信で異なる鍵を使う (RFC 5764 §4.2)

SRTP key material は `client_write` と `server_write` の 2 セットを含む:

```
key_material[0:16]   = client_write_SRTP_master_key
key_material[16:32]  = server_write_SRTP_master_key
key_material[32:46]  = client_write_SRTP_master_salt
key_material[46:60]  = server_write_SRTP_master_salt
```

**暗号化（送信）にはローカル側の鍵**、**復号（受信）にはリモート側の鍵** を使う。DTLS サーバーなら:
- 送信: server_write 鍵で暗号化
- 受信: client_write 鍵で復号

1 セットの鍵だけで暗号化・復号を行うと、自己ラウンドトリップは通るが Chrome からのパケットの認証が失敗する。

### DTLS Finished の verify_data 計算時のトランスクリプト (RFC 5246 §7.4.9)

Finished メッセージの `verify_data` は、**その Finished 自身を含まない** ハンドシェイクメッセージのハッシュから計算する:

```
verify_data = PRF(master_secret, finished_label, Hash(handshake_messages))
```

ここで `handshake_messages` は Finished メッセージ **より前** の全ハンドシェイクメッセージ。受信した Finished をトランスクリプトに追加 **してから** ハッシュを計算すると verify_data が不正になる。

1. ハッシュを計算（Finished 未追加）
2. verify_data を検証
3. 検証後にトランスクリプトに追加（次の Finished 計算のため）

### DTLS ClientHello 再送時のサーバーランダム再生成防止

Chrome は DTLS パケットロスを検知すると ClientHello を再送する。サーバー側で再送された ClientHello を処理する際に `_serverRandom` を再生成すると、Chrome がすでに受信した最初の ServerHello のランダムと不一致になり、SRTP 鍵の導出結果が食い違う。

- サーバーが ServerFlight を送信済みの場合、再送された ClientHello に対しては **前回の ServerFlight をそのまま再送** し、状態をリセットしないこと

### TransportController の SRTP/SCTP ルーティング

SCTP は DTLS レコード層の application data として到着する（`_onDtlsApplicationData` 経由）。RTP/RTCP は SRTP 層で復号される（バイト 0 が `128..191` の範囲）。

- **誤り**: SRTP 復号後のデータを SCTP に転送する
- **正解**: SRTP パスは `onRtp` / `onRtcp` コールバックでアプリケーションに渡す。SCTP は DTLS application data パスで受信する

### ICE ロールは Offer/Answer に従う (RFC 8445 §5.1)

- **Offerer = controlling agent** — USE-CANDIDATE 付き Binding Request を送信する側
- **Answerer = controlled agent** — USE-CANDIDATE を受理する側

ロールは `setLocalDescription` 時に offer/answer タイプから決定する。ハードコードしてはならない。

### ICE controlled agent の USE-CANDIDATE 処理

Controlled agent が USE-CANDIDATE 付き Binding Request を受信した場合、対応するペアの状態に応じて処理が異なる:

- ペアが `succeeded` → 即座に selected pair として選択し connected に遷移
- ペアが `waiting` / `failed` → triggered check を送信してから、応答受信後に select

**既知ペアに USE-CANDIDATE が来ても何もしない実装だと、ICE が永遠に `checking` のまま停止する。**

### ICE Answerer フローでは gathering 完了時にチェック開始が必要

Offerer と Answerer で `setLocalDescription` / `setRemoteDescription` の呼び出し順が異なる:

```
Offerer:  setLocalDescription(offer)  → gathering → setRemoteDescription(answer) → チェック開始
Answerer: setRemoteDescription(offer) → リモートパラメータ設定 → setLocalDescription(answer) → gathering
```

Answerer の場合、gathering 完了時にリモートパラメータが**既に設定済み**なので、gathering 完了のコールバック内でチェック開始処理を呼ぶ必要がある。

### SDP Answer 生成の RFC 3264 ルール

Answer SDP は Offer の内容に基づいて生成する。以下のルールに従うこと:

| 項目 | ルール |
|------|--------|
| コーデック | Offer の rtpmap 一覧と自側対応コーデックの共通部分を取る |
| PT 番号 | Offer が指定した payload type 番号を**そのまま使う**（自側で振り直さない） |
| direction | `sendonly` ↔ `recvonly` 反転、`sendrecv` → `sendrecv`、`inactive` → `inactive` |
| 非対応 m= line | `port=0` で拒否 |
| BUNDLE group | Offer の `a=group:BUNDLE` と `a=mid` をそのまま引用 |

### SDP パーサーは重複キーを保持すること

`a=rtpmap`、`a=rtcp-fb`、`a=fmtp` は同一 m= section 内に複数存在する。`Map<key, value>` で管理すると後勝ちで情報が消える。順序付きリスト `List<(key, value)>` またはマルチマップを併用すること。

### SCTP DATA チャンクのフラグメント再組立が必須

Chrome は MTU を超えるメッセージ（例: 64KB バイナリ）をフラグメント分割して送信する。DATA チャンクの `B` (Begin) / `E` (End) フラグで管理すること:

- `B+E` 両方セット → 完全なメッセージ。即座に配信
- `B` のみ → フラグメント開始。バッファに蓄積開始
- フラグなし → 中間フラグメント。バッファに追加
- `E` のみ → フラグメント終了。バッファを結合してから配信

フラグメント再組立なしだと、64KB のバイナリが ~1160 バイトずつバラバラにアプリケーションに届く。

### SCTP T3-rtx 再送は全未 ACK チャンクを対象にする

T3-rtx タイムアウト時にトリガーとなった TSN だけでなく、retransmit queue 内の**全未 ACK チャンク**を再送すること。1 チャンクだけ再送するとフラグメント化されたメッセージの途中チャンクが永久に届かない。

### SRTP 自己ラウンドトリップテストの限界

SRTP の encrypt → decrypt ラウンドトリップテストは以下のバグを検出**できない**（暗号化と復号が同じ誤りを共有するため）:
- KDF ラベルの XOR 位置ミス
- 送受信鍵の分離漏れ

Chrome との E2E テストでのみ発覚する。SRTP の単体テストだけで安心してはならない。

### Chrome の VP8 エンコーダーは RTCP なしでは送信開始しない

Chrome は video RTP の送信を開始する前に、受信側からの RTCP Receiver Report (RR) を待つ。audio (Opus) は即時送信される。

対策: 最初の RTP パケット受信時に RTCP RR を返送する。また、RTCP SR を受信した際にも RR を返送すること。

### Chrome headless で `--disable-gpu` を使うと VP8 エンコーダが起動しない

Chrome for Testing を headless モードで使用する場合、`--disable-gpu` フラグがあると VP8 ソフトウェアエンコーダ (libvpx) が割り当てられない:

- `RTCPeerConnection.getStats()` の outbound-rtp で `encoderImplementation` が空、`framesEncoded = 0` のまま
- audio (Opus) は影響を受けず正常に送信される

**対策**: video E2E テストでは `--disable-gpu` を使用しない。

### BUNDLE demux: signaled SSRC か MID ヘッダ拡張のどちらかが必須 (RFC 8843)

Chrome は BUNDLE で多重化された受信 RTP を m-line に紐付けるため、以下のいずれかに依存する:

1. **SDP の `a=ssrc:NNN cname:X`** — 事前に SSRC が宣言されていればそれで紐付ける
2. **`mid` RTP ヘッダ拡張** (`urn:ietf:params:rtp-hdrext:sdes:mid`) — SDP に SSRC が無くても RTP パケット毎に MID で紐付ける

**どちらも欠けていると**、`RTCPeerConnection.getStats()` の inbound-rtp で `packetsReceived > 0` にすらならない（`transport.packetsReceived` のみ増える）。つまり Chrome は RTP を受信してもどの m-line に配るか決められず、transport 層で捨てる。症状: `inbound-rtp` エントリそのものが生成されない。

最低限の実装: **offerer 側の SDP に `a=ssrc:NNN cname:X` と `a=ssrc:NNN msid:...` を必ず出す**。送信する側 (sendonly / sendrecv) のみ。answerer 側の `buildAnswerFromOffer` だけでなく offerer の `buildMediaSdp` でも忘れずに。MID 拡張を追加するのはより頑健 (SSRC 衝突時のフォールバックになる) だが、単一セッションでは SSRC 署名だけで十分動く。

### Offerer が answer 受信時に sender の payload type を更新する

SDP offer/answer では PT 番号を offerer が提案し answerer が `formats` の先頭で採用を示す。offerer は answer を `setRemoteDescription` した時に **自分の送信 RTP の PT を answer の PT に合わせる**必要がある。デフォルト PT のまま RTP を送ると、answerer 側で PT が登録 codec と一致せず:

- `inbound-rtp.packetsReceived > 0`
- しかし `framesReceived = 0`, `framesDecoded = 0`
- codec 統計は生成されるが `framesAssembledFromMultiplePackets = 0`

「SSRC demux は動くが frame assembly が進まない」という症状が出たら PT 不整合を疑う。

実装上は answerer 側で PT を更新するロジック (`_assignMidToSenders` 等) を `createAnswer` だけでなく `setRemoteDescription(answer)` の両方から呼ぶ。MID 拡張が negotiate されない (midExtId == 0) 場合でも PT の更新は必要なので、MID が無いときに early-return しないこと。

### H.264 受信は STAP-A 解凍を必ず実装すること (RFC 6184 §5.7.1)

Chrome 等の WebRTC H.264 送信側は、SPS と PPS を **STAP-A (NAL type 24)** で 1 RTP パケットにまとめて送ることが多い:

```
[STAP-A NAL HDR (type=24)] [16-bit size][SPS] [16-bit size][PPS] [16-bit size][IDR先頭 or 他]...
```

受信側 depacketizer が STAP-A をスキップすると、SPS/PPS が抽出されず decoder の session/format description が構築できない。Single NAL (type 1-23) と FU-A (type 28) しか対応していない depacketizer は WebRTC 相互接続では動作不能。

対策: NAL type 24 を受信したら先頭 1 バイトをスキップし、`[size:u16_be][NAL...]` の繰り返しを個別の NAL として NAL キューに積む。複数 NAL 入りパケットでも marker bit は最後の RTP パケット末尾にしか付かないため、marker を受け取るまで NAL を蓄積してから Annex B にフラット化する。

### Chrome の RTP padding パケットをメディアとして処理してはならない

Chrome は帯域推定のプローブ用に、メディアと同じ SSRC・PT で payload が空の RTP パケットを送信する（padding bit が設定されている）。RTP パーサーが padding を除去すると payload 長が 0 になる。

- reflect や転送時に空 payload のパケットを送り返すと、無効なコーデックフレームとなり Chrome 側で一切デコードされない
- **対策**: payload が空のパケットは reflect/転送しない

### SRTCP IV のバイトレイアウト (RFC 3711 §4.3.1)

SRTCP の IV は SRTP (RTP) の IV とレイアウトが異なる:

```
SRTP (RTP):
  byte 4-7:  salt XOR SSRC
  byte 8-11: salt XOR ROC
  byte 12-13: salt XOR SEQ

SRTCP:
  byte 4-7:  salt XOR SSRC
  byte 8-11: salt XOR SRTCP_index (32 bits)
```

SRTCP index はバイト 8-11 にフル 32 ビットで配置する。16 ビットのみ（バイト 10-11）に配置すると、index < 256 の間は偶然動作するが長時間運用で壊れる。

### Transport-CC フィードバックはシーケンス全範囲をカバーする

Transport-CC (draft-holmer-rmcat-transport-wide-cc-extensions) の `packet status count` は受信パケット数ではなく、`base_seq` から `max_seq` までの全範囲:

- 未受信パケットは status symbol `00` (not received) で表現
- ステータスチャンクは 2-bit status vector (type=1, S=1, 7 symbols/chunk) が mixed 状態に対応しやすい
- reference time は 64ms 量子化されるため、最初のデルタで sub-64ms 端数を含める（量子化後の reference time からデルタ計算を開始）。これをしないとフィードバック間のタイミングに最大 ±64ms の誤差が生じる

### SDP Answer の SSRC は kind ベースで対応付ける

SDP answer の各 m-line に `a=ssrc` を配置する際、transceiver の配列インデックスではなく **kind (audio/video)** で対応付ける。direction が異なる transceiver が混在するとインデックスがずれ、audio m-line に video SSRC が入る等の不具合が起きる。

### RTCP は compound パケットで送信しなければならない (RFC 3550 §6.1)

RTCP パケット（RR, REMB, PLI, Transport-CC 等）を個別の SRTCP パケットとして送信すると、Chrome がサイレントに破棄する。症状:

- Chrome の candidate-pair stats で `bytesReceived` は増加する（バイトは届いている）
- しかし `RTCPeerConnection.getStats()` に `remote-inbound-rtp` が生成されない
- PLI が届かずキーフレームが要求できない
- Transport-CC フィードバックが処理されず BWE が低下する

RFC 3550 §6.1 は RTCP を **compound パケット** として送信することを要求する。最低構成:

```
[RR (Receiver Report)]
[SDES (CNAME item を含む)]
[任意: REMB, PLI, Transport-CC 等]
```

これらを連結した1つのバイト列として SRTCP 暗号化する。個別の SRTCP パケットとして送信してよいのは、SDP で `a=rtcp-rsize` (RFC 5506) をネゴシエーションした場合のみ。

SRTP (RTP) の暗号化は正常に動作するため、この問題は SRTCP 固有である。暗号化の自己テスト（encrypt→decrypt ラウンドトリップ）でも検出できない。

---

### ICE: NAT 越えには両側の STUN 設定が必要 (RFC 8445 §2.1)

ホスト候補（host candidate）はプライベート IP のみを含む。インターネット越しの接続では、一方だけが STUN で srflx 候補を取得しても、もう一方の NAT にバインディングがなく到達できない。**両ピアに STUN サーバーを設定**し、双方が srflx 候補を収集する必要がある。

| ピア A | ピア B | 結果 |
|--------|--------|------|
| host のみ | host のみ | ✗ 接続不可（プライベート IP 同士） |
| srflx あり | host のみ | ✗ B の NAT にバインディングなし |
| srflx あり | srflx あり | ○ 双方の公開 IP:port が到達可能 |

両方が対称 NAT（Symmetric NAT）の場合は STUN でも不十分で TURN（リレーサーバー）が必要。

### ICE: STUN サーバーの DNS 解決

STUN サーバー URL がホスト名で指定された場合（例: `stun:stun.l.google.com:19302`）、ICE gathering 開始前に DNS 解決が必要。URL をそのまま UDP 送信先として使用しないこと。

### RTP エコー / リフレクトは受信 SSRC と異なる SSRC で送信する

受信した RTP パケットをそのまま送り返す場合、**送信側に別の SSRC を割り当てる**こと。受信と同じ SSRC で送信すると、Chrome のループ検出が発動しストリームが破棄される。

### RTP リフレクトにおける VP8 キーフレーム同期 (RFC 7741)

ビデオの RTP リフレクトを開始する際、最初のキーフレームを検出してからパケットの送信を開始すること。途中のデルタフレームから送信を開始すると、デコーダがフレームを復元できず映像が表示されない。

VP8 のキーフレーム判定:
1. VP8 payload descriptor の S ビット (bit 4) = 1、PartID (bit 0-3) = 0（最初のパーティション開始）
2. X / I / L / T 拡張ヘッダがあればスキップ
3. VP8 payload header の先頭バイトの bit 0 = 0 でキーフレーム

### 新規トラックの最初のパケット受信時に PLI を送信する (RFC 4585 §6.3.1)

リモートからの RTP を初めて受信しトラックを生成した際、video であれば即座に PLI (Picture Loss Indication) を送信してキーフレームを要求すること。PLI なしではデコーダが次の定期キーフレームまで待機し、映像表示が大幅に遅延する。

### バイナリプロトコルパーサーのファズテスト

STUN / SCTP / DTLS / RTP 等のバイナリパーサーは、不正な入力で `RangeError` やバッファオーバーリードを起こしやすい。実装後にファズテストを実施すること:

- 長さフィールドがデータ境界を超えるケース
- チャンク長がゼロまたは極端に大きい値
- データが途中で切れた truncated パケット

### Transport-CC: mediaSsrc には相手の video sender SSRC を設定する

RFC (draft-holmer-rmcat-transport-wide-cc-extensions-01) は `media SSRC` を 0 と規定するが、**Chrome の実装は mediaSsrc でフィードバックを送信ストリームに紐付ける**。mediaSsrc=0 だと Chrome はフィードバックを処理するが acknowledged bitrate=0 になり BWE が機能しない。

- `senderSsrc`: SDP answer で宣言した自分の SSRC を使う。未知の SSRC だと Chrome がフィードバックを無視する
- `mediaSsrc`: 相手（Chrome）の video sender SSRC（受信 RTP の SSRC）を設定する
- REMB の `senderSsrc` も compound RTCP の SR/RR と同じ SSRC に統一する

### Transport-CC: RTCP パディングは P=1 + 末尾にパディング長バイト

Transport-CC フィードバックパケットを 4 バイト境界にパディングする際、RTCP ヘッダの P ビットを 1 に設定し、パケット末尾にパディングバイト数（自身を含む）を書き込む。P=0 のままパディングバイトを含めると、Chrome がペイロード領域のサイズを誤算する可能性がある。Pion の実装もこの方式。

### Transport-CC: 到着タイムスタンプはモノトニッククロックを使う

到着タイムスタンプは CLOCK_MONOTONIC 相当のタイマーで記録する。壁時計（wall clock）は NTP 調整やクロックジャンプの影響を受け、GoogCC が遅延増加を誤検出する原因になる。タイムスタンプは UDP ソケットの read コールバック冒頭で、SRTP 復号等の処理前に記録すること。

### Transport-CC が有効なら Chrome は REMB を無視する

SDP で transport-cc がネゴシエーションされると、Chrome の GoogCC は REMB を完全に無視し、transport-cc フィードバックのみで帯域推定を行う。REMB で高帯域を報告しても効果がない。transport-cc フィードバックが正しく処理されない場合、BWE は初期値から指数的に減衰する（約 0.64 倍/2秒）。

### Compound RTCP の SSRC は全チャンクで一貫させる

Compound RTCP パケット内の SR (Sender Report) と SDES の SSRC が異なると、Chrome が受信側のステータスを正しく紐付けられない。同一 compound パケット内の全チャンクで同じ SSRC を使用すること。

---

## デバッグ方針

### バグ発生時は関連 RFC を参照して原因を探る

実装上のバグに遭遇した場合、コードのロジックだけを追うのではなく、**関連する RFC の該当セクションを読み直す**こと。

- 症状から関係するプロトコル層を特定し、そのプロトコルの RFC を確認する
- RFC の MUST / SHOULD / MUST NOT 要件に違反していないかチェックする
- RFC の Security Considerations や Interoperability Notes に手がかりがあることが多い
- 1 つの RFC だけでなく、参照先の RFC（例: RFC 3550 → RFC 5506, RFC 5764 → RFC 5705）も辿る

このプロジェクトで発見された主な RFC 起因バグの例:

| 症状 | 原因 | 参照 RFC |
|------|------|----------|
| Chrome が SRTCP をサイレント破棄 | Compound RTCP 未送信 | RFC 3550 §6.1 |
| SRTCP 復号失敗 | SRTCP IV のバイト配置誤り | RFC 3711 §4.1.1 |
| STUN FINGERPRINT 不一致 | CRC-32c を使用（正しくは CRC-32） | RFC 8489 §14.7 |
| DTLS ハンドシェイク拒否 | `extended_master_secret` 拡張の欠落 | RFC 7627 |
| Chrome が RTP を受信するが映像デコードしない | MID RTP ヘッダー拡張の欠落 | RFC 8843, RFC 8285 |
| ICE が checking のまま失敗 | 片側のみ STUN 設定、相手側に srflx 候補なし | RFC 8445 §2.1 |
| BWE が急激に低下（初期値から指数減衰） | Transport-CC の mediaSsrc=0 または senderSsrc が未知の SSRC | draft-holmer-rmcat-transport-wide-cc |
| RTP エコーバックで映像が表示されない | 受信 SSRC と同じ SSRC で送信（ループ検出） | — |
| SCTP パーサーが RangeError | チャンク長がデータ境界を超過（バウンドチェック不足） | RFC 9260 |

`rfc_reference.md` と `rfc_specs.md` に関連 RFC の一覧と要約がある。バグの症状に合致するプロトコル層の RFC から調査を始めること。

---

## RFC テストベクトルによる暗号・プロトコル検証

暗号・通信プロトコルの実装では **自己 round-trip テスト (encrypt→decrypt) だけでは不十分**。同じバグが encrypt/decrypt 双方に存在すると round-trip は成功するが、外部実装 (Chrome 等) との相互接続で失敗する。RFC のテストベクトル (既知の入出力ペア) で中間値を 1 バイトずつ照合すること。

### 原則

1. **暗号アルゴリズム実装後、必ず RFC テストベクトルで照合** — 鍵導出、IV 計算、暗号化出力のすべてを検証
2. **中間値 (IV, 導出鍵, keystream) も検証** — 最終結果だけでなく途中計算が正しいことを確認
3. **SRTP と SRTCP は別々にテスト** — ビット幅やバイト配置が異なるため、片方の正常動作はもう片方を保証しない

### 利用可能な RFC テストベクトル一覧

| RFC | セクション | 対象 | テスト内容 |
|-----|-----------|------|-----------|
| RFC 3711 | Appendix B.2 | AES-CM | keystream 生成 (既知 IV → 既知出力) |
| RFC 3711 | Appendix B.3 | SRTP KDF | master key/salt → session key/salt/auth key 導出 |
| RFC 5869 | Appendix A.1-A.3 | HKDF-SHA-256 | IKM/salt/info → PRK → OKM (3 テストケース) |
| RFC 5869 | Appendix A.4-A.7 | HKDF-SHA-1 | SHA-1 バリアント (4 テストケース) |
| RFC 2202 | Section 3 | HMAC-SHA-1 | 7 テストケース (短鍵〜80 バイト鍵) |
| RFC 5769 | Section 2.1-2.4 | STUN | 完全なパケットバイト列 + MESSAGE-INTEGRITY + FINGERPRINT |
| RFC 3720 | Appendix B.4 | CRC-32c | 5 テストケース (Castagnoli, SCTP 用) |
| NIST SP 800-38D | Test Case 3 | AES-GCM | encrypt/decrypt + authentication tag |

### SRTCP IV 配置の検証例

SRTP と SRTCP では packet index のビット幅が異なり (SRTP: 48-bit ROC+SEQ, SRTCP: 31-bit index)、IV 中のバイト配置もずれる。RFC 3711 §4.1.1 に従い、中間値を個別に検証する:

```
# SRTP IV: index = ROC(32bit) || SEQ(16bit) を << 16 して配置
#   byte[8-11]  = ROC XOR salt[8-11]
#   byte[12-13] = SEQ XOR salt[12-13]

# SRTCP IV: index(31bit) を << 16 して配置
#   byte[10-13] = index XOR salt[10-13]   ← byte[8-11] ではない
```

この差異は自己 round-trip では検出できない。RFC 3711 B.3 の master key/salt から導出した session salt を使い、既知 SSRC・index に対する IV を 16 バイトすべて照合すること。

### 推奨: テストベクトル追加の優先度

| 優先度 | 対象 | RFC | 理由 |
|--------|------|-----|------|
| **高** | SRTP/SRTCP IV + 暗号化出力 | RFC 3711 B.2 | SRTP/SRTCP 間のバイト配置差異を検出 |
| **高** | STUN 完全パケット | RFC 5769 §2.1-2.4 | MESSAGE-INTEGRITY + FINGERPRINT の E2E 検証 |
| **高** | HKDF 全テストケース | RFC 5869 A.1-A.3 | DTLS 鍵導出の正確性 |
| 中 | HMAC-SHA-1 全ケース | RFC 2202 §3 | ケース 3-7 (大きい鍵) の網羅 |
| 中 | CRC-32c 追加ベクトル | RFC 3720 B.4 | SCTP チェックサム (5 ケース) |
| 低 | AES-GCM 追加ケース | NIST SP 800-38D | 複数テストケースで網羅 |
