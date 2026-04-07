# Language Bindings — WebRTC Library Implementation

本ファイルは `SKILL.md` から切り出した、言語別の実装詳細を集約したリファレンスである。
スキル発動時に実装言語が確定したら、エージェントは該当する言語セクションを参照すること。

> **本ファイルに掲載されていない言語でも実装可能。**
> 掲載言語は Rust / Go / Python / C / JavaScript (Node.js) の 5 つだが、
> `SKILL.md §0.1` の条件（OS または言語標準ライブラリのみで §0.3 の暗号プリミティブを呼び出せること）
> を満たす言語であれば何でも選択できる。
>
> **未掲載言語を選択した場合のエージェントの対応:**
> 1. 下記の各セクション（§1〜§5）に倣い、選択言語の対応内容を自ら判断して適用する
> 2. 判断した内容（非同期パターン・禁止 API・型対応）を `README.md` に記録する
> 3. 暗号プリミティブの確認は `SKILL.md §0.3` のプリミティブ一覧をもとに、
>    選択言語の標準ライブラリ / OS API で利用可能かを検証するスクリプトを自前で作成して実行する

---

## 目次

1. [言語別の非同期システムとソケット API](#1-言語別の非同期システムとソケット-api)
2. [言語別の I/O 禁止確認コマンド](#2-言語別の-io-禁止確認コマンド)
3. [言語別の暗号プリミティブ確認コマンド](#3-言語別の暗号プリミティブ確認コマンド)
4. [言語別のプロジェクトファイル構成](#4-言語別のプロジェクトファイル構成)
5. [言語別の型・インターフェース対応表](#5-言語別の型インターフェース対応表)

---

## 1. 言語別の非同期システムとソケット API

> **TransportController のみ** が下記のソケット API を使用してよい。他のモジュールは使用禁止。

| 言語 | 非同期システム | TransportController で使用するソケット API |
|------|-------------|----------------------------------------|
| Rust | `std::future::Future` + `async/await`。executor は `std::thread` + `std::sync::mpsc` で自前実装。OS の `epoll`/`kqueue` syscall を `std::os::unix::io` 経由でポーリングする | `std::net::UdpSocket`（ノンブロッキング設定後、`epoll`/`kqueue` で監視）|
| Go | `goroutine` + `channel` | `net.UDPConn`（`net.ListenPacket` で取得）|
| Python | `asyncio`（Python 3.11 以上）| `asyncio.DatagramProtocol` / `loop.create_datagram_endpoint()` |
| C | `epoll`（Linux）/ `kqueue`（macOS）+ コールバック | `<sys/socket.h>` の `recvfrom` / `sendto` |
| JavaScript (Node.js) | `EventEmitter` + `Promise` | `dgram.Socket`（`dgram.createSocket('udp4')`）|

---

## 2. 言語別の I/O 禁止確認コマンド

実装完了後に以下の grep を実行し、プロトコルモジュール内に直接ネットワーク I/O 呼び出しがないことを確認すること。
結果に出力がなければ合格（I/O 分離が守られている）。

### Rust

```bash
grep -rn "TcpStream\|UdpSocket\|TcpListener\|tokio::net\|async_std::net\|std::net" \
  stun/ ice/ dtls/ srtp/ rtp/ sctp/ sdp/
```

### Go

```bash
grep -rn "net\.Dial\|net\.Listen\|net\.UDPConn\|net\.TCPConn\|net\.ResolveUDP" \
  stun/ ice/ dtls/ srtp/ rtp/ sctp/ sdp/
```

### Python

```bash
grep -rn "socket\.socket\|asyncio\.create_datagram_endpoint\|asyncio\.open_connection\|asyncio\.start_server" \
  stun/ ice/ dtls/ srtp/ rtp/ sctp/ sdp/
```

### C

```bash
grep -rn "socket(\|bind(\|connect(\|recvfrom(\|sendto(\|accept(" \
  stun/ ice/ dtls/ srtp/ rtp/ sctp/ sdp/
```

### JavaScript (Node.js)

```bash
grep -rn "require('dgram')\|require(\"dgram\")\|net\.createServer\|net\.connect" \
  stun/ ice/ dtls/ srtp/ rtp/ sctp/ sdp/
```

---

## 3. 言語別の暗号プリミティブ確認コマンド

`SKILL.md §0.3` に示したプリミティブ一覧に対して、以下のコマンドで確認すること。

### Go

```bash
# Go 標準ライブラリの暗号パッケージ一覧確認
go list crypto/...
# 出力に以下が含まれることを確認:
#   crypto/aes      → AES-128-CM (#1), AES-128-GCM / AES-256-GCM (#3)
#   crypto/hmac     → HMAC (#2)
#   crypto/sha1     → SHA-1 (#9)
#   crypto/sha256   → SHA-256 (#6)
#   crypto/elliptic → P-256 (#4)
#   crypto/ecdsa    → ECDSA (#5)
#   crypto/rand     → CSPRNG (#8)
#   crypto/tls      → TLS PRF 参照 (#7) ← DTLS は自前実装

# X25519 の確認 (Go 1.20+ は標準に含まれる)
go list golang.org/x/crypto/... 2>/dev/null | grep curve25519 || \
  echo "X25519: 標準外 — P-256 (crypto/elliptic) で代替すること"
```

> **AES-CM (Counter Mode)** は Go の `crypto/aes` で CTR モードとして実装可能（`cipher.NewCTR`）。
> AES-GCM は `cipher.NewGCM` で利用可能。

### Python (3.11+)

```bash
python3 - <<'EOF'
import ssl, hashlib, hmac, secrets

# OS の OpenSSL バージョン確認
print("OpenSSL version:", ssl.OPENSSL_VERSION)

# 利用可能な AES 系暗号スイート確認
ctx = ssl.create_default_context()
aes_ciphers = [c["name"] for c in ctx.get_ciphers()
               if "AES" in c["name"] or "GCM" in c["name"]]
print("AES ciphers available:", aes_ciphers[:5])

# ハッシュ確認
print("SHA-1 available:", "sha1" in hashlib.algorithms_guaranteed)
print("SHA-256 available:", "sha256" in hashlib.algorithms_guaranteed)
print("HMAC module available:", True)
print("CSPRNG (secrets) available:", True)
EOF
```

> **注意**: Python 標準ライブラリには AES の直接 API が存在しない。
> - AES-CM / AES-GCM は `ctypes` 経由で OS の `libssl`（`EVP_EncryptUpdate`）または `CommonCrypto`（`CCCrypt(kCCEncrypt, kCCAlgorithmAES, kCCModeCTR, ...)`）を呼び出すこと。
> - ECDH / ECDSA も同様に OS API 経由で実装する。
> - これらが提供できない場合はユーザーに報告すること。

### C (macOS / Linux)

```bash
# macOS: CommonCrypto の確認
ls /usr/include/CommonCrypto/CommonCrypto.h 2>/dev/null \
  && echo "CommonCrypto: available" \
  || echo "CommonCrypto: NOT found"

# macOS: 利用可能な API の確認
grep -l "CCCrypt\|CCHmac\|CCKeyDerivation" /usr/include/CommonCrypto/*.h 2>/dev/null

# Linux: カーネル暗号 API (AF_ALG) の確認
python3 -c "
import socket
try:
    s = socket.socket(socket.AF_ALG, socket.SOCK_SEQPACKET)
    s.close()
    print('AF_ALG: available')
except:
    print('AF_ALG: NOT available')
"

# Linux: システム提供の OpenSSL で暗号スイート確認
openssl list -cipher-algorithms 2>/dev/null | grep -E "AES-128|AES-256|CHACHA20"
openssl list -digest-algorithms 2>/dev/null | grep -E "SHA1|SHA256"
openssl ecparam -list_curves 2>/dev/null | grep -E "prime256v1|X25519"
```

### Rust

```bash
# macOS: CommonCrypto ヘッダー確認
ls /usr/include/CommonCrypto/CommonCrypto.h 2>/dev/null \
  && echo "CommonCrypto: available (FFI 経由で呼び出し可能)" \
  || echo "CommonCrypto: NOT found"

# Linux: AF_ALG 確認
ls /proc/crypto 2>/dev/null && echo "AF_ALG: available" || echo "AF_ALG: check kernel config"

# Linux: getrandom syscall 確認 (CSPRNG)
python3 -c "import os; os.getrandom(32); print('getrandom: available')" 2>/dev/null \
  || echo "getrandom: NOT available"
```

> Rust の `std` には暗号プリミティブが存在しない。
> - macOS: `extern "C"` + `#[link(name = "System")]` で CommonCrypto を FFI 呼び出しする。
> - Linux: `syscall(SYS_getrandom, ...)` または `AF_ALG` ソケット経由で暗号演算を行う。
> 詳細は `resources/architecture.md` の暗号実装ノートを参照。

---

## 4. 言語別のプロジェクトファイル構成

言語確定後、以下に従ってプロジェクトファイルを生成すること。
`<package-name>` はユーザーが §0.1 で指定したパッケージ名 / モジュール名に置き換える。

### Rust

```
<package-name>/
├── Cargo.toml            # ワークスペース定義 (name = "<package-name>")
├── stun/Cargo.toml
├── ice/Cargo.toml
├── dtls/Cargo.toml
├── srtp/Cargo.toml
├── rtp/Cargo.toml
├── sctp/Cargo.toml
├── sdp/Cargo.toml
├── transport/Cargo.toml
└── peer_connection/Cargo.toml
```

外部依存: **なし**（`[dependencies]` は空）。
テスト実行: 単体テスト / E2E テストコマンドは §5 の「E2E テスト実行コマンド」表を参照。

### Go

```
<package-name>/
├── go.mod                # module <package-name>
├── stun/
├── ice/
├── dtls/
├── srtp/
├── rtp/
├── sctp/
├── sdp/
├── transport/
└── peer_connection/
```

外部依存: **なし**（`require` ブロックは空）。

### Python

```
<package-name>/
├── pyproject.toml        # [project] name = "<package-name>", dependencies = []
├── src/<package-name>/
│   ├── stun/
│   ├── ice/
│   ├── dtls/
│   ├── srtp/
│   ├── rtp/
│   ├── sctp/
│   ├── sdp/
│   ├── transport/
│   └── peer_connection/
└── test/
```

外部依存: **なし**。

### C

```
<package-name>/
├── Makefile
├── include/<package-name>/   # 各モジュールのヘッダー
├── src/
│   ├── stun/
│   ├── ice/
│   ├── dtls/
│   ├── srtp/
│   ├── rtp/
│   ├── sctp/
│   ├── sdp/
│   ├── transport/
│   └── peer_connection/
└── test/
```

外部依存: **なし**（OS システムコール / OS 暗号 API のみ）。


---

## 5. 言語別の型・インターフェース対応表

SKILL.md §8.2 / §8.3 の擬似コードを各言語でどう表現するかの対応表。

### 基本型

| 擬似コード概念 | Rust | Go | Python | C |
|-------------|------|----|--------|---|
| 入力バイト列 (`bytes` in) | `&[u8]` | `[]byte` | `bytes` | `const uint8_t*, size_t len` |
| 出力バイト列 (`bytes` out) | `Vec<u8>` | `[]byte` | `bytes` | `uint8_t*, size_t* out_len` |
| バイト列の配列 (`bytes[]`) | `Vec<Vec<u8>>` | `[][]byte` | `list[bytes]` | `uint8_t**, size_t* counts` |
| 成功/失敗 (`T \| Error`) | `Result<T, E>` | `(T, error)` | `T`（raise 例外）または `(T, Exception \| None)` | 戻り値コード + 出力引数ポインタ |
| 省略可能な値 (`T?`) | `Option<T>` | `*T` または `(T, bool)` | `T \| None` | `T*`（NULL = 不在）|

### インターフェース / トレイト

| 擬似コード概念 | Rust | Go | Python | C |
|-------------|------|----|--------|---|
| `interface ProtocolStateMachine` | `trait ProtocolStateMachine` | `type ProtocolStateMachine interface` | `class ProtocolStateMachine(Protocol)` | `struct StateMachineVTable { ... }` |
| メソッド定義 | `fn process_input(...) -> ...` | `ProcessInput(...) (...)` | `def process_input(...)` | 関数ポインタ `int (*process_input)(...)` |

### E2E テスト実行コマンド

| 言語 | ユニットテスト | E2E テスト |
|------|------------|-----------|
| Rust | `cargo test --workspace` | `cargo test --test e2e -- --test-threads=1` |
| Go | `go test ./...` | `go test ./test/e2e/...` |
| Python | `python -m pytest` | `python -m pytest test/e2e/` |
| C | `make test` | `make test-e2e` |
