# E2E テスト仕様

---

## テスト対象

| 対象 | バージョン | テスト方法 |
|------|-----------|-----------| 
| Google Chrome | Chrome for Testing Stable | WebDriver (W3C WebDriver Protocol, `chromedriver`) |
| Mozilla Firefox | 最新安定版 | WebDriver (GeckoDriver) |
| Pion (Go 製 WebRTC ライブラリ) | 最新安定版 | コマンドラインで直接実行 |

> **重要 — Chrome for Testing を使うこと**: システムにインストールされた Chrome と chromedriver はバージョンが
> 一致しない場合があり `SessionNotCreatedException` が発生する。
> **必ず Chrome for Testing API から Chrome と ChromeDriver を同時取得して使用すること**。
> これにより Chrome/ChromeDriver のバージョンが常に一致し、バージョン不一致エラーを完全に回避できる。
>
> ```
> # 最新 Stable の Chrome + ChromeDriver DL 情報を取得
> GET https://googlechromelabs.github.io/chrome-for-testing/last-known-good-versions-with-downloads.json
> # → channels.Stable.downloads.chrome[platform].url
> # → channels.Stable.downloads.chromedriver[platform].url
> # プラットフォーム識別子: mac-arm64 / mac-x64 / linux64 / win64
> ```
>
> テスト起動時に以下のヘルパー（`test/e2e/chrome_for_testing.*`）を実装し呼び出すこと:
> 1. API から最新 Stable バージョン・DL URL を取得
> 2. テスト用キャッシュディレクトリ（例: `.local/chrome_for_testing/<version>/`）にキャッシュ（初回のみ DL）
> 3. WebDriver セッション作成時に「指定 Chrome バイナリパスオプション」（Chrome 向け WebDriver 標準のキャパビリティフィールド）に DL した Chrome バイナリのパスを指定
>
> 外部テストフレームワーク (Playwright, Cypress 等) は使用しない。

---

## テストシナリオ

**シナリオ 1: データチャネル相互接続テスト**

```
実装 (Offerer) ←→ Chrome / Firefox / Pion (Answerer)
検証:
  - ICE 接続確立 (connected state)
  - DTLS ハンドシェイク完了
  - RTCDataChannel open イベント
  - 双方向テキストメッセージ送受信 (1KB) — エコー内容の一致検証
  - 双方向バイナリメッセージ送受信 (64KB) — エコー内容のバイト単位一致検証
  - チャネルクローズ
```

> **エコーデータの内容一致検証**: 「メッセージが返ってきたかどうか」だけでなく、**返ってきたデータの内容がバイト単位で送信データと一致するか**を検証すること。サイズ・内容の不一致は SCTP フラグメント再組立バグで容易に発生する（例: 64KB 送信 → 1160 バイトずつバラバラに受信）。

> **ICE 接続確立に必要な STUN 属性（必須）**: Chrome (および主要ブラウザ) は RFC 8489 (旧 RFC 5389) の
> STUN Binding Response において以下の属性が**すべて存在かつ正しくなければ**、
> ICE Connectivity Check を成功と見なさない。属性が欠けると ICE が永遠に pending になる。
>
> | 属性 | 内容 | 必須 |
> |---|---|---|
> | `XOR-MAPPED-ADDRESS` | 送信元 IP:Port を STUN Magic Cookie と XOR した値 | 必須 |
> | `MESSAGE-INTEGRITY` | HMAC-SHA1（**ローカル ICE パスワード**でキー付け） | 必須 |
> | `FINGERPRINT` | **CRC-32** (ITU V.42, 多項式 `0xEDB88320`) XOR `0x5354554e` — **CRC-32c (Castagnoli) ではない** | 必須 |

**シナリオ 2: メディア受信テスト（Chrome のオーディオ → 実装が recvonly で受信）**

> **推奨**: メディアの E2E テストは **受信 (recvonly) から先に** 実装する。
> 送信側は Chrome の `getUserMedia()` + fake device を使えば確実に RTP が送出されるため、
> 実装側は SRTP 復号と onTrack 発火のみを検証すればよい。

```
実装 (Offerer, recvonly) ←→ Chrome (Answerer, sendonly)
手順:
  1. 実装が addTransceiver('audio', direction: 'recvonly') で Offer を生成
  2. Chrome が getUserMedia({ audio: true }) でトラックを追加し Answer を返す
  3. ICE / DTLS / SRTP セッション確立
  4. Chrome が Opus RTP パケットを送信
検証:
  - ICE 接続確立 (connected state)
  - Chrome の outbound-rtp stats で rtpPacketsSent > 0
  - 実装側で onTrack イベント発火 (SSRC が正しく抽出される)
  - SRTP 復号が成功する (認証タグの検証通過)
```

> **Chrome 起動フラグ**: `--use-fake-device-for-media-stream` と `--use-fake-ui-for-media-stream` を指定すること。
> これにより `getUserMedia({ audio: true })` がダミーオーディオデバイスを返す。

**シナリオ 2b: メディア送信テスト（実装がメディア送信をサポートする場合）**

```
実装 (Sender) ←→ Chrome / Firefox / Pion (Receiver)
検証:
  - SRTP セッション確立
  - RTP パケット受信確認 (SSRC, シーケンス番号)
  - RTCP SR/RR 確認
```

**シナリオ 3: ICE Trickle テスト**

```
検証:
  - addIceCandidate() の段階的追加
  - ICE Restart (restartIce())
```

---

## シグナリングサーバー

E2E テスト用のシグナリングには、**言語標準ライブラリ** で実装したシンプルな WebSocket サーバーを使用すること（外部 WebSocket ライブラリは不可）。HTTP Upgrade を `net` / `socket` 標準ライブラリで自前実装する。

```
test/e2e/
├── chrome_for_testing.*   # Chrome for Testing 自動 DL ヘルパー
├── signaling_server/      # 軽量 WebSocket シグナリングサーバー
├── browser_client/        # ブラウザ側 JS クライアント (HTML + vanilla JS)
│   └── index.html
├── pion_client/           # Pion (Go) クライアント
│   └── main.go
├── media_echo_server/     # H.264 / VP9 RTP エコーバックサーバー（シナリオ 4 用）
│   └── main.*
└── e2e_test.*             # テストランナー (WebDriver 制御)
```

---

## メディアエコーバックプログラム仕様（`media_echo_server`）

> **目的**: 実装したライブラリ（`<pkg>::PeerConnection`）を使って受信した H.264 / VP9 の **RTP ペイロードをそのまま送り返す**エコーバックサーバーを実装し、ブラウザ / Pion との相互接続を E2E 検証する。

### 動作概要

```
                   シグナリング (WebSocket)
Browser / Pion ─────────────────────────────→ media_echo_server
     │                                               │
     │  SRTP (H.264 or VP9 RTP stream)               │
     │ ──────────────────────────────────────────→   │ ontrack で RTP 受信
     │                                               │
     │  SRTP (同一ペイロードをエコーバック)             │
     │ ←──────────────────────────────────────────  │ RtpSender.sendRtp()
```

### SDP ネゴシエーション要件

エコーバックサーバーは Answerer として動作し、以下の SDP 条件を満たすこと:

| 項目 | 要件 |
|------|------|
| ビデオコーデック | H.264 (`packetization-mode=1`) および VP9 を両方ネゴシエートすること |
| H.264 プロファイル | `profile-level-id=42e01f`（Baseline Level 3.1）を必須とし、他プロファイルも accept すること |
| トランシーバー方向 | `sendrecv`（送受信両方）|
| RTCP Feedback | `nack`, `nack pli`, `goog-remb` を SDP に含める（ブラウザとの互換性のため） |
| BUNDLE | `a=group:BUNDLE 0` で audio/video をバンドルすること |
| SSRC | エコーバック送信時は **送信専用の独立した SSRC** を使用する（受信 SSRC をそのまま使用してはならない） |

### RTP エコーバックロジック

`<pkg>::PeerConnection` の `ontrack` コールバックで受信した RTP パケットを処理し、以下のルールでエコーバックすること:

```
// 【擬似コード — 言語非依存】

on_track(receiver: <pkg>::RtpReceiver):
    sender = peer_connection.addTrack(receiver.track, ...)
    // または addTransceiver で事前に用意した sender を使用

    // RTP パケット受信時
    receiver.onrtp = (rtp_packet: RtpPacket):
        echo_packet = rtp_packet.clone()
        // ① SSRC を送信者専用の SSRC に書き換える
        echo_packet.ssrc = sender_ssrc   // 送信開始前に CSPRNG で生成した固定値
        // ② シーケンス番号・タイムスタンプはそのまま転送 (ミラーエコー)
        // ③ ペイロードタイプは変更しない
        sender.sendRtp(echo_packet)
```

> **SSRC の衝突回避**: 受信パケットの SSRC をそのまま送信に使うと、ループ検出により Chrome が RTP ストリームを破棄することがある。必ず別の SSRC を割り当てること。

### 実装制約

- エコーバックには **トランスコードを行わない** — ペイロードバイト列はそのまま転送する
- `<pkg>::RtpReceiver` から生の RTP バイト列（または構造体）を取得する API を実装ライブラリが提供している必要がある（`w3c_api.md` の `RtpReceiver` を参照）
- 外部ライブラリ・外部コーデックは使用しない（言語標準ライブラリのみ）

---

**シナリオ 4: H.264 / VP9 RTP エコーバックテスト**

```
テスト構成:
  Browser (Chrome) または Pion  ←→  media_echo_server (実装ライブラリ使用)

手順:
  1. media_echo_server を起動しシグナリングサーバーに登録する
  2. ブラウザ / Pion がダミー映像ソースで Offer を送信する
     (映像ソースの詳細は「ダミー映像ソース仕様」セクションを参照)
  3. media_echo_server が Answer を返し ICE / DTLS / SRTP セッションを確立する
  4. ブラウザ / Pion が H.264 または VP9 の RTP ストリームを送信する
  5. media_echo_server が受信した RTP パケットをエコーバックする

検証項目:
  - [ ] SRTP セッション確立 (H.264 および VP9 それぞれ)
  - [ ] エコーバック RTP パケットの受信確認 (SSRC が変わっていること)
  - [ ] シーケンス番号・タイムスタンプがエコー元と一致すること
  - [ ] ペイロードタイプが変わっていないこと
  - [ ] 100 パケット連続受信・送信できること (パケットロスなし)
  - [ ] RTCP RR (Receiver Report) を受信できること
  - [ ] close() で正常終了すること
```

---

## ダミー映像ソース仕様

E2E テストでは **カメラデバイスを使用しない**。テスト環境がカメラを持つかどうかに依存しないよう、以下のダミー映像ソースを必ず使用すること。

### ブラウザ側（Chrome）

ChromeDriver 起動時に以下のフラグを **必ず** 指定すること。これにより `getUserMedia()` が実際のカメラではなくテストパターン映像を返す:

```
--use-fake-device-for-media-stream   # getUserMedia() をダミーデバイスにリダイレクト
--use-fake-ui-for-media-stream       # カメラ許可ダイアログを自動許可
```

ブラウザ側 JS は通常どおり `getUserMedia({ video: true })` を呼び出すだけでよい。`canvas.captureStream()` は **使用しない**。

### Pion 側

Pion クライアントは外部ツール（FFmpeg / GStreamer 等）を使わず、**Go 標準ライブラリのみ**でダミー RTP パケットを生成すること。

```go
// 【擬似コード — Pion / Go】
// TrackLocalStaticRTP を使い、最小限の合法な RTP パケットを一定間隔で送信する。
// H.264: SPS + PPS + IDR スライス (全画素が黒の単色フレーム) を NAL unit として送信
// VP9:   VP9 フレームヘッダーのみで構成した空フレームを送信
//
// ペイロード生成に外部コーデックライブラリは不要 ―
// テストの目的はエコーバック検証 (RTP ヘッダーの一致確認) であり、
// デコード可能な映像品質は不要。

// H.264 ダミーパケット生成例 (SPS + PPS を含む IDR)
const dummyH264SPS = []byte{0x67, 0x42, 0xc0, 0x1f, ...}  // 最小 SPS NALU
const dummyH264PPS = []byte{0x68, 0xce, 0x38, 0x80}        // 最小 PPS NALU
const dummyH264IDR = []byte{0x65, 0x88, 0x84, 0x00, 0x10}  // 最小 IDR スライス

// 33ms ごと (30fps) に送信
ticker := time.NewTicker(33 * time.Millisecond)
for range ticker.C {
    track.WriteRTP(&rtp.Packet{ ... payload: dummyH264IDR })
}
```

> **実装上の注意**: ダミーパケットはブラウザでデコードできる必要はない。テスト目的は SSRC・シーケンス番号・タイムスタンプ・ペイロードタイプがエコーバック後も保持されることの確認であり、映像の品質は問わない。

> **重要 — シグナリングサーバーのポート**: テストランナーは HTTP/WebSocket サーバーを
> **ポート 0（OS 自動割り当て）** でバインドすること。固定ポートはポート競合を引き起こす。
> `browser_client/index.html` の WebSocket 接続先は **URL クエリパラメーター**で動的に受け取ること。
>
> ```html
> <!-- browser_client/index.html — 推奨パターン -->
> <script>
>   const params = new URLSearchParams(location.search);
>   const port = params.get('port') || '8080';
>   const ws = new WebSocket(`ws://127.0.0.1:${port}`);
> </script>
> ```
>
> テストランナーは `driver.get('http://127.0.0.1:<port>/?port=<port>')` のように
> クエリパラメーターで実際のポートを渡すこと。

---

## E2E テスト実装上の注意事項

### Chrome for Testing のキャッシュディレクトリ名

ダウンロード後の展開ディレクトリ名はプラットフォーム固有（例: `chrome-mac-arm64`、`chrome-linux64`、`chromedriver-mac-arm64`）。キャッシュ存在チェックで汎用名 (`chrome/`) を使うと、バージョンが変わるたびに再ダウンロードされる。プラットフォーム固有のディレクトリ名でチェックすること。

### Answerer テストではサブプロセスの起動順に注意

シグナリングサーバーはメッセージをキューイングしない（接続中のクライアントにのみリレーする）。Answerer テストでは以下の順序を守ること:

1. **Answerer サブプロセスを先に起動** し、シグナリングサーバーに接続させる
2. 数秒待ってから **Chrome (offerer) をナビゲート** する

この順序を逆にすると、Chrome が送った offer が誰にも届かず、テストが永遠にタイムアウトする。

---

## テスト実行手順

1. テストランナーが Chrome for Testing ヘルパーを呼び出し Chrome + ChromeDriver を自動 DL（初回のみ）
2. テストランナーがシグナリングサーバーをポート 0 で自動起動し、割り当てポートを取得する
3. WebDriver を Chrome for Testing の ChromeDriver で起動し、「指定 Chrome バイナリパスオプション」に DL した Chrome を指定
4. 言語に対応するテストコマンドを `language_bindings.md §5` の「E2E テスト実行コマンド」表から確認し実行する
