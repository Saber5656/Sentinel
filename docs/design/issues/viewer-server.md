> **親**: #2 / **Wave**: 3 / **依存（先行必須）**: #10, #12, #11
> **必読**: 実装前に Epic #1 の「共通アーキテクチャ基準書」を必ず読むこと。本設計書は基準書に従属する。

---

# Issue F 設計書 — Viewer: localhost-only HTTP server and session API

| 項目 | 内容 |
|---|---|
| 親 Issue | #2（Viewer） |
| 依存 | Issue B（diffparse）、Issue C（session）、Issue E（guardrails/*） |
| 実装 Wave | Wave3（Issue D と並列） |
| 所有 | `internal/viewer/{server,router,middleware,auth,api}.go`、`internal/cli/serve.go` |
| 基準書対応 | §4.6（HTTP 契約・本 Issue の固定仕様）、ADR-8、§5、§6 |

## 背景 / 目的

Sentinel の Viewer は、capture 済み session をブラウザで確認するための localhost 専用 HTTP サーバである（要件 §6.2）。
diff 内容は未公開コードや秘密情報を含み得る外部入力であり、Viewer はプロダクト全体の**セキュリティ境界の中核**となる（要件 §6.6、基準書 §6 enforcement matrix の「viewer」行）。

本 Issue は次を実装する。

- `127.0.0.1` 専用 bind とランダムトークン認証（ADR-8）による、同一マシン他ユーザー・他プロセス・悪意ある Web ページからの diff 読み取り防止
- 基準書 §4.6 の HTTP 契約どおりの session API（一覧・メタデータ・遅延パース diff・raw）
- DNS rebinding / CSRF / open redirect / path traversal / secret 漏えいへの多層防御 middleware

フロントエンド（`static/` の中身）は Issue G/H の所有であり、本 Issue は配信機構のみを提供する。

## スコープ（やること）

1. サーバ起動フロー: bind 検証 → ポート試行（4687〜4699）→ token 生成 → auth URL 表示 → `--open` でのブラウザ起動 → graceful shutdown
2. Go 1.22+ の `http.ServeMux` メソッド付きパターンによるルーティング（基準書 §4.6 の表と同一）
3. middleware チェーン（Host 検証 → Cookie 認証 → POST CSRF 検証 → 固定セキュリティヘッダ → アクセスログ）
4. `GET /auth` handler（constant-time 照合、Cookie 化、`next` の open redirect 対策つき 303）
5. `go:embed` による static 配信（明示読み出し・拡張子ホワイトリスト・列挙なし）
6. API handler 4 本: `GET /api/sessions`、`GET /api/sessions/{id}`、`GET /api/sessions/{id}/diff?file=<idx>`、`GET /api/sessions/{id}/raw`
7. secret gate（ADR-4）: 未承認の secrets-blocked session の diff/raw を 403 で拒否
8. プロセス内 parse キャッシュ（上限 5 エントリ、LRU、mtime + SHA-256 で無効化）
9. エラー envelope `{"error":{"code":"...","message":"..."}}` の統一
10. `sentinel serve` サブコマンド（`--port` / `--bind` / `--allow-nonlocal-bind` / `--session` / `--open`）

## スコープ外（やらないこと・他 Issue の所有物）

| 対象 | 所有 |
|---|---|
| `static/` 配下のファイル内容（index.html、app.css、js/*）。本 Issue はプレースホルダ index.html のみ置く | Issue G / H |
| diff JSON の `parts`（intraline segment）。本 Issue では常に省略する | Issue H |
| `POST /api/sessions/{id}/review` の handler と op payload 定義（router へは Issue K が追加登録する） | Issue K |
| unified diff parser 本体 | Issue B |
| session schema / store / legacy 読み込みの実装 | Issue C |
| guardrails 各関数（`ValidateSessionID`、`ValidateBindAddr` 等）の実装 | Issue E |
| noise / risk ラベルの意味論 | Issue J |

## 依存関係

| 依存先 | 利用する API（基準書 §4） |
|---|---|
| Issue B `internal/diffparse` | `Parse(r, Options)`、`Diff` / `FileDiff` / `Hunk` / `Line` |
| Issue C `internal/session` | `Load` / `List` / `LoadLegacy` / `ListLegacy` / `ResolveRoot`、`Session` / `Summary` |
| Issue E `internal/guardrails/paths` | `ValidateSessionID` |
| Issue E `internal/guardrails/privacy` | `ValidateBindAddr` |

`internal/gitio`（Issue D）には依存しない。repo root の発見は `serve.go` 内の自前探索（後述）で行い、Wave3 での D との並列実装を可能にする。

## 所有するファイル・パッケージ（新規作成する全ファイルの一覧）

| ファイル | 内容 |
|---|---|
| `internal/viewer/server.go` | `Options` / `Server` 構造体、`Run`、token 生成、listen ループ、`openBrowser`、`//go:embed static` |
| `internal/viewer/router.go` | `routes()`（ServeMux 登録）、`handleIndex`、`handleStatic`、Content-Type 表 |
| `internal/viewer/middleware.go` | middleware チェーン（Host / 認証 / CSRF / ヘッダ / ログ）、`statusWriter` |
| `internal/viewer/auth.go` | `handleAuth`、`validNext` |
| `internal/viewer/api.go` | API handler 4 本、`loadSession`、`secretGate`、`writeErr`、parse キャッシュ、応答 JSON 型 |
| `internal/viewer/static/index.html` | プレースホルダ（`<title>Sentinel</title>` のみの最小 HTML。Issue G が置き換える） |
| `internal/cli/serve.go` | `sentinel serve` のフラグ解析、repo root 探索、`viewer.Run` 呼び出し |
| `internal/viewer/{server,router,middleware,auth,api}_test.go` | テスト計画のケースを実装 |
| `internal/cli/serve_test.go` | フラグ・exit code のテスト |

## 設計

### データ構造 / API（Go シグネチャ。基準書 §4 との対応を明記）

```go
package viewer // internal/viewer

// Options は sentinel serve から渡す起動パラメータ。
type Options struct {
    BindHost      string    // 既定 "127.0.0.1"
    Port          int       // 0 = 4687..4699 を順に試行。指定時はそのポートのみ
    AllowNonLocal bool      // --allow-nonlocal-bind
    OpenBrowser   bool      // --open
    SessionID     string    // --session。auth URL の next に /s/<id> を付ける
    Stdout        io.Writer // URL 表示先
    Stderr        io.Writer // ログ・警告表示先
}

// Run は listen から graceful shutdown まで面倒を見る。ctx cancel で停止し nil を返す。
func Run(ctx context.Context, repoRoot string, o Options) error

// Server は 1 プロセス 1 個。全 handler のレシーバ。
type Server struct {
    sentinelDir string              // session.ResolveRoot(repoRoot)
    repoRoot    string              // legacy（.sentineldiff）読み込み用
    token       string              // hex 64 文字。ログ出力禁止
    port        int                 // 実際に bind したポート
    extraHosts  []string            // --allow-nonlocal-bind 時に Host ヘッダとして許可する追加ホスト名。通常は空
    origins     map[string]struct{} // CSRF 用 self origin 完全一致集合
    mux         *http.ServeMux
    cache       *parseCache
    logger      *log.Logger         // log.New(o.Stderr, "", 0)
}

func (s *Server) Handler() http.Handler // middleware チェーン適用済み handler（テストの入口）
```

ルーティング表（基準書 §4.6 の表と 1:1。パターンは Go 1.22+ ServeMux 形式）:

| ServeMux パターン | handler | 認可 |
|---|---|---|
| `GET /auth` | `handleAuth` | token クエリのみ（Cookie 不要） |
| `GET /{$}` | `handleIndex`（embed index.html） | Cookie |
| `GET /s/{id}` | `handleIndex`（同上。**id を応答へ埋め込まない**） | Cookie |
| `GET /static/` | `handleStatic` | Cookie |
| `GET /api/sessions` | `handleSessions` | Cookie |
| `GET /api/sessions/{id}` | `handleSession` | Cookie |
| `GET /api/sessions/{id}/diff` | `handleDiff` | Cookie + secret gate |
| `GET /api/sessions/{id}/raw` | `handleRaw` | Cookie + secret gate |
| （`POST /api/sessions/{id}/review`） | Issue K が `routes()` 末尾のマーカーコメント位置に追加登録 | Cookie + CSRF |

- パターンに一致するパスへのメソッド不一致（例: `OPTIONS /api/sessions`）は ServeMux が自動で 405 を返す（本文は Go 標準の text。セキュリティヘッダは middleware が付与済み）。
- どのパターンにも一致しないパスは ServeMux 標準の 404 text。API 配下である必要はない。

`GET /api/sessions/{id}/diff` の応答 JSON は基準書 §4.6 のコードブロックが**固定仕様**。Go 側の型:

```go
type diffResp struct {
    File  session.FileMeta `json:"file"`
    Hunks []hunkJSON       `json:"hunks"`
}
type hunkJSON struct {
    Header         string     `json:"header"`
    SectionHeading string     `json:"sectionHeading"`
    Lines          []lineJSON `json:"lines"`
}
type lineJSON struct {
    K  string `json:"k"`            // " " / "+" / "-" / "\"（1 文字）
    C  string `json:"c"`            // Line.Content（マーカー除去済み・改行なし）
    On int    `json:"on"`           // Line.OldNo（0 = 該当なし）
    Nn int    `json:"nn"`           // Line.NewNo
    // parts は Issue H が追加する任意フィールド。本 Issue では構造体に定義しない
}
```

| JSON フィールド | 由来（diffparse / session） |
|---|---|
| `file` | `sess.Files[idx]`（FileMeta をそのまま） |
| `hunks[].header` | `fmt.Sprintf("@@ -%d,%d +%d,%d @@", h.OldStart, h.OldCount, h.NewStart, h.NewCount)` |
| `hunks[].sectionHeading` | `h.SectionHeading` |
| `lines[].k` | `string([]byte{byte(l.Kind)})` |
| `lines[].c` / `on` / `nn` | `l.Content` / `l.OldNo` / `l.NewNo` |

`GET /api/sessions` の応答は camelCase を保証するため viewer 側で変換して返す（§4.2 の `session.Summary` には JSON タグが規定されていないため。未決事項 4 参照）:

```go
type summaryJSON struct {
    ID             string    `json:"id"`
    CreatedAt      time.Time `json:"createdAt"`
    SourceKind     string    `json:"sourceKind"`
    Branch         string    `json:"branch,omitempty"`
    Files          int       `json:"files"`
    Additions      int       `json:"additions"`
    Deletions      int       `json:"deletions"`
    SizeClass      string    `json:"sizeClass"`
    SecretsBlocked bool      `json:"secretsBlocked"`
    Legacy         bool      `json:"legacy,omitempty"`
}
```

`GET /api/sessions/{id}` の応答は `*session.Session` をそのまま `encoding/json` で出力する（§3.2 のタグが正）。`parentSessionId` はタグ `parentSessionId,omitempty` により自動で含まれる。secret findings は `Masked` 済み文字列のみで生値を含まない（§3.2 SecretFinding の契約）ため、メタデータ応答は secret gate の対象外とする。

parse キャッシュ（api.go 内）:

```go
const cacheMax = 5

type cacheEntry struct {
    diff     *diffparse.Diff
    rawSHA   string    // session.RawPatch.SHA256（hex）
    mtime    time.Time // parse 時点の session.json（legacy は <id>.json）の ModTime
    lastUsed time.Time // LRU 用
}
type parseCache struct {
    mu sync.Mutex
    m  map[string]*cacheEntry // key = session id
}
```

- 初回の diff アクセス時にパースして保持する（warn/large サイズも同様。起動時の先読みはしない）。
- 無効化条件: `rawSHA` が現在の `sess.RawPatch.SHA256` と不一致、または session JSON ファイルの mtime が記録時と不一致。
- 6 エントリ目の追加時、`lastUsed` が最古のエントリを 1 つ削除する（単純タイムスタンプ LRU）。
- Mutex はパース中も保持する（単一ユーザー前提の MVP では許容。並列 parse 最適化はしない）。

### 処理フロー（ステップ列挙）

起動フロー（`viewer.Run`）:

1. `o.BindHost` が空なら `"127.0.0.1"` にする。
2. `privacy.ValidateBindAddr(host, o.AllowNonLocal)` を呼ぶ。エラーならそのまま返す（Listen より前。R6）。
3. host が `127.0.0.1` / `::1` / `localhost` のいずれでもない場合（= `--allow-nonlocal-bind` 通過時）、
   `extraHosts` を次の規則で決める（詳細は `resolveExtraHosts` 参照実装）。stderr に
   `WARNING: binding non-local address <host>; anyone who can reach this address can read your diffs` を表示する。
   - host がワイルドカードでない具体アドレス（例 `192.168.1.5`）なら `extraHosts = [strings.ToLower(host)]`。
   - host がワイルドカード（`0.0.0.0`、`::`、`[::]`）なら、実際に LAN 上のブラウザが送ってくる `Host` ヘッダは
     bind アドレスの文字列そのもの（`"0.0.0.0"`）ではなく、サーバマシンの具体的なネットワークインターフェースIPになる。
     そのため `net.InterfaceAddrs()` でループバック以外の全インターフェースIPを列挙し、`extraHosts` に加える。
4. token 生成: `crypto/rand` 32 バイト → `hex.EncodeToString` で 64 文字。
5. listen: `o.Port != 0` ならそのポートのみ `net.Listen("tcp", net.JoinHostPort(host, port))`。失敗は即エラー。`o.Port == 0` なら 4687 から 4699 まで順に試行し、最初に成功した listener を使う。全滅なら `no free port in 4687-4699; stop other sentinel processes or pass --port` エラー。
6. `Server` を構築（`origins` は下記参照実装のとおり実ポートで確定）し、`routes()` → `Handler()` を `http.Server{Handler: h, ReadHeaderTimeout: 5 * time.Second}` に載せ、goroutine で `srv.Serve(ln)`。
7. auth URL を `net/url` で組み立てる（文字列連結で query を作らない）: `http://<host:port>/auth?token=<t>`。`o.SessionID != ""` なら `next=/s/<id>` を追加。URL 1 行を **stdout** に表示する。
8. `o.OpenBrowser` なら `openBrowser`（darwin=`open`、linux=`xdg-open`、他 OS は「URL を手動で開け」と stderr 表示のみ。固定 argv の `exec.Command`。失敗しても serve は継続）。
9. `ctx.Done()` を待つ。cancel されたら `context.WithTimeout(context.Background(), 3*time.Second)` で `srv.Shutdown`、タイムアウトしたら `srv.Close()`。正常終了として nil を返す。`srv.Serve` が `http.ErrServerClosed` 以外で先に落ちたらそのエラーを返す。

シグナル処理は `internal/cli/serve.go` 側で `signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)` により ctx 化して `Run` へ渡す（SIGINT/SIGTERM で graceful shutdown、exit 0）。

リクエスト処理フロー（全ルート共通。順序固定）:

1. アクセスログ計測開始（最外周）。
2. 全応答共通のセキュリティヘッダを設定（どの分岐で return してもヘッダが付くよう、検査より先に設定する）。
3. (a) Host 検証 → 不一致は 421。
4. (b) Cookie 認証（`/auth` のみ免除）→ 失敗は 401。
5. (c) POST のみ Origin 完全一致 + `X-Sentinel-Csrf: 1` → 違反は 403。
6. ServeMux でルーティング → 各 handler。
7. ログ 1 行を stderr へ: `method path status duration`（`r.URL.Path` のみ。**RawQuery は token を含み得るため絶対に出さない**）。

`handleDiff` のフロー:

1. `id := r.PathValue("id")` → `loadSession(id)`（検証 → 読み込み。後述の参照実装）。エラーは envelope で返す。
2. `secretGate(sess)` → 403 なら返す。
3. `file` クエリを `strconv.Atoi`。欠落・非整数・負数・`idx >= len(sess.Files)` は 400 `bad-request`（`file index out of range`）。
4. キャッシュ経由でパース取得: mtime/SHA 一致なら再利用、不一致なら `diffparse.Parse(bytes.NewReader(raw), diffparse.Options{})`（ゼロ値 = 上限 200 MiB / 1 MiB 行。§4.1）。parse エラーは 500 `internal`。
5. `idx >= len(diff.Files)` なら 500 `internal`（`session metadata and raw.patch disagree; re-capture the session`）。capture（Issue D）が同じ parser で Files を導出するため、通常は一致する。
6. `diffResp` を構築し `application/json; charset=utf-8` で返す。`parts` は出力しない（Issue H が追加）。

`handleSessions`: `summaries, skipped, err := session.List(sentinelDir)` と
`legacySummaries, legacySkipped, legacyErr := session.ListLegacy(repoRoot)`（基準書 §4.2 の
3 値シグネチャ `([]Summary, int, error)`）を呼ぶ。`err`/`legacyErr` が非 nil の側は空スライス扱いにして
stderr にログ（一覧の可用性を優先）。`skipped`/`legacySkipped`（読めず skip した件数）も 0 より大きければ
同じログ行に含める（値自体は API 応答には出さない。診断目的のみ）。結合して `CreatedAt` 降順に
`sort.Slice` → `[]summaryJSON` で返す。session が 0 件でも `[]`（HTTP 200）。

`handleSession`: `loadSession(id)` → `*session.Session` をそのまま JSON で返す（200）。
legacy session（`sess.Legacy == true`）で `sess.Files` が空の場合は、応答前に parse キャッシュ経由で
`diffparse.Parse(bytes.NewReader(raw), diffparse.Options{})` を実行し、`diff.Files` から
`[]session.FileMeta{Path, ChangeKind, Additions, Deletions}`（`OldPath`/`NoiseLabels`/`RiskLabels` は
付与せず zero 値のまま）を導出して `sess.Files` に代入してから返す（in-memory のみ。legacy ファイルへの
書き戻しはしない。R2 に抵触しない）。parse に失敗した場合は `Files` を空のまま返し、`internal` エラー
にはしない（メタ表示自体は継続する）。

`handleRaw`: `loadSession(id)` → `secretGate` → `Content-Type: text/plain; charset=utf-8` で raw バイト列を無加工出力。

### エラー処理（エラー種別 × メッセージ × exit code/HTTP status）

HTTP エラーは全 API・middleware で共通 envelope `{"error":{"code":"...","message":"..."}}` に統一する。

| code | HTTP status | 発生箇所 | message（英語・固定文言） |
|---|---|---|---|
| `misdirected` | 421 | Host 検証 | `request Host is not a local address` |
| `unauthorized` | 401 | Cookie 認証 | `missing or invalid auth cookie; open the URL printed by sentinel serve` |
| `forbidden` | 403 | CSRF 検証 | `cross-origin request rejected (Origin mismatch or missing X-Sentinel-Csrf header)` |
| `secrets-blocked` | 403 | secret gate | `secret findings block this view; run 'sentinel diff --allow-secrets --session <id>' to acknowledge, then reload` |
| `bad-session-id` | 400 | `loadSession` | `invalid session id format`（入力値をエコーしない） |
| `bad-request` | 400 | `handleDiff` | `missing or out-of-range 'file' index` |
| `not-found` | 404 | `loadSession` / static | `session not found: <id>`（検証通過後の id のみエコー可）/ `no such asset` |
| `internal` | 500 | parse 失敗・embed 欠落・メタ不整合 | 事象を短く記述。**diff 内容・パス以外の内部情報を含めない** |

補足規則:

- `internal`（500）は基準書 §4.6 の code 一覧にない本 Issue の追加（未決事項 1）。
- `/auth` の失敗（401）だけは envelope ではなく `text/plain` の再取得手順テキストを返す（ブラウザで人間が直接見るため）。token 値は本文・ログに出さない。
- 405 / ルート不一致 404 は ServeMux 標準の text 応答を許容する（envelope 不要。ヘッダは付与済み）。
- CLI 側 exit code: フラグ不正・`--session` の id 形式不正 = 2（usage）、bind 検証失敗・ポート全滅・runtime エラー = 1、シグナルによる graceful shutdown = 0。

### セキュリティ要件（共通 R 参照 + この Issue 固有）

| 要件 | 実装 |
|---|---|
| R5 | `net/http` は server 用途のみ。`http.Client` / 外部送信コードを一切書かない |
| R6 | `privacy.ValidateBindAddr` を通過しない `net.Listen` を書かない |
| R7 | 全 API で FS アクセス前に `paths.ValidateSessionID`（legacy は `legacyIDRe`）。static は embed.FS + 拡張子表のみ |
| R8 | サーバは HTML を組み立てない（embed した静的ファイルの無加工配信のみ）。`/s/{id}` の id を応答へ埋め込まない |
| R9 | secret gate（ADR-4）。findings は Masked のみ。token / Cookie / diff 内容 / ファイル内容をログへ出さない |
| R10 | diff は遅延パース + キャッシュ。warn/large でも初回アクセスまでパースしない |
| ADR-8 | token は `crypto/rand` 32 バイト。照合は常に `crypto/subtle.ConstantTimeCompare` |
| 固有: DNS rebinding | Host ヘッダ許可リスト（421）。悪意あるサイトが自ドメインを 127.0.0.1 へ解決させても Host が一致せず遮断される |
| 固有: CSRF | POST は Origin 完全一致 + カスタムヘッダ `X-Sentinel-Csrf: 1` の二重要求。CORS ヘッダを返さないため、他 origin の JS はカスタムヘッダ付き要求を送れない |
| 固有: open redirect | `/auth` の `next` は `^/[a-zA-Z0-9/_-]*$` かつ `//` 開始禁止。不合格は無視して `/` へ |
| 固有: Cookie | `HttpOnly; SameSite=Strict; Path=/`。`Secure` は付けない（http://127.0.0.1 のため）。`Max-Age` なし（セッション Cookie） |

以下、**コピーして使える参照実装**。実装エージェントはこのコードを起点にし、独自の別方式へ置き換えてはならない。

#### middleware.go（完全実装）

```go
package viewer

import (
	"crypto/subtle"
	"net"
	"net/http"
	"strings"
	"time"
)

const (
	cookieName = "sentinel_auth"
	csrfHeader = "X-Sentinel-Csrf"
)

// statusWriter はアクセスログ用に status code を捕捉する。
type statusWriter struct {
	http.ResponseWriter
	status int
}

func (w *statusWriter) WriteHeader(code int) {
	w.status = code
	w.ResponseWriter.WriteHeader(code)
}

// setSecurityHeaders は全応答へ固定ヘッダを付与する（基準書 §4.6-5）。
// CORS 系ヘッダ（Access-Control-*）はいかなる場合も設定しない（§4.6-6）。
func setSecurityHeaders(h http.Header) {
	h.Set("Content-Security-Policy",
		"default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self'; connect-src 'self'")
	h.Set("X-Content-Type-Options", "nosniff")
	h.Set("Referrer-Policy", "no-referrer")
	h.Set("Cache-Control", "no-store")
}

// hostAllowed は Host ヘッダを検証する（DNS rebinding 対策）。
// 攻撃者が evil.example.com の DNS を 127.0.0.1 に向けても、
// ブラウザが送る Host: evil.example.com が許可リストと一致しないため 421 で遮断する。
func (s *Server) hostAllowed(hostHeader string) bool {
	if hostHeader == "" {
		return false
	}
	host := hostHeader
	// "127.0.0.1:4687" / "[::1]:4687" はポートを除去。ポート無し（"localhost"）も許容。
	if h, _, err := net.SplitHostPort(hostHeader); err == nil {
		host = h
	}
	host = strings.ToLower(host)
	switch host {
	case "127.0.0.1", "localhost", "::1", "[::1]":
		return true
	}
	// --allow-nonlocal-bind で明示 bind した際に解決された追加ホストのみ許可（通常 extraHosts は空）。
	for _, eh := range s.extraHosts {
		if host == eh {
			return true
		}
	}
	return false
}

// resolveExtraHosts computes the set of Host header values to accept in
// addition to the fixed loopback allow-list, given the concrete address
// the server was asked to bind to.
//
// If bindHost is not a wildcard, only that literal address is added:
// a client reaching the server through it will send exactly that Host.
//
// If bindHost is a wildcard ("0.0.0.0", "::", or "[::]"), the server
// listens on every local interface, but no real client ever sends
// "Host: 0.0.0.0" — a LAN browser's Host header names the concrete
// interface IP it connected to (e.g. "192.168.1.5:4687"). Without this
// branch, hostAllowed would reject every legitimate request in the
// documented --allow-nonlocal-bind + wildcard-bind scenario, making
// that mode unusable. net.InterfaceAddrs enumerates the machine's own
// addresses so those concrete IPs can be allow-listed instead of the
// wildcard string itself.
func resolveExtraHosts(bindHost string) []string {
	host := strings.ToLower(bindHost)
	switch host {
	case "0.0.0.0", "::", "[::]":
		addrs, err := net.InterfaceAddrs()
		if err != nil {
			return nil
		}
		var hosts []string
		for _, a := range addrs {
			ipNet, ok := a.(*net.IPNet)
			if !ok || ipNet.IP.IsLoopback() {
				continue
			}
			hosts = append(hosts, ipNet.IP.String())
		}
		return hosts
	default:
		return []string{host}
	}
}

// tokenEqual は constant-time 比較。比較対象の値を呼び出し側含めログへ出してはならない。
func (s *Server) tokenEqual(v string) bool {
	return subtle.ConstantTimeCompare([]byte(v), []byte(s.token)) == 1
}

// Handler は mux に middleware チェーンを適用した最終 handler を返す。
// 検査順序は基準書 §4.6 のとおり固定: Host → 認証 → CSRF → ルーティング。
// セキュリティヘッダはどの分岐で応答してもよいように最初に設定する。
func (s *Server) Handler() http.Handler {
	inner := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		setSecurityHeaders(w.Header()) // (d) 全応答共通

		// (a) Host 検証（DNS rebinding 対策）
		if !s.hostAllowed(r.Host) {
			writeErr(w, http.StatusMisdirectedRequest, "misdirected",
				"request Host is not a local address")
			return
		}

		// (b) 認証: /auth 以外の全ルートで Cookie を照合
		if r.URL.Path != "/auth" {
			c, err := r.Cookie(cookieName)
			if err != nil || !s.tokenEqual(c.Value) {
				writeErr(w, http.StatusUnauthorized, "unauthorized",
					"missing or invalid auth cookie; open the URL printed by sentinel serve")
				return
			}
		}

		// (c) CSRF: POST は Origin 完全一致 + カスタムヘッダ必須
		if r.Method == http.MethodPost {
			_, originOK := s.origins[r.Header.Get("Origin")]
			if !originOK || r.Header.Get(csrfHeader) != "1" {
				writeErr(w, http.StatusForbidden, "forbidden",
					"cross-origin request rejected (Origin mismatch or missing X-Sentinel-Csrf header)")
				return
			}
		}

		s.mux.ServeHTTP(w, r)
	})

	// 最外周: アクセスログ。r.URL.Path のみ記録する。
	// RawQuery は /auth の token を含むため、ログへ出すことを禁止する。
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		sw := &statusWriter{ResponseWriter: w, status: http.StatusOK}
		start := time.Now()
		inner.ServeHTTP(sw, r)
		s.logger.Printf("%s %s %d %s",
			r.Method, r.URL.Path, sw.status, time.Since(start).Round(time.Millisecond))
	})
}
```

`origins` の初期化（`Run` 内。listen 後、実ポート確定時）:

```go
s.origins = make(map[string]struct{})
p := strconv.Itoa(s.port)
for _, h := range []string{"127.0.0.1", "localhost", "[::1]"} {
	s.origins["http://"+h+":"+p] = struct{}{}
}
for _, h := range s.extraHosts {
	s.origins["http://"+net.JoinHostPort(h, p)] = struct{}{}
}
```

`s.extraHosts` 自体は起動フローの手順3で `resolveExtraHosts(host)` を呼んで設定する
（`s.extraHosts = resolveExtraHosts(host)`）。

#### auth.go（完全実装）

```go
package viewer

import (
	"fmt"
	"net/http"
	"regexp"
	"strings"
)

// nextRe: サイト内絶対パスのみ。英数字と / _ - に限定（"." を含まないため ".." も表現不能）。
var nextRe = regexp.MustCompile(`^/[a-zA-Z0-9/_-]*$`)

// validNext は open redirect を防ぐ。
// "//evil-com" のような protocol-relative URL はブラウザが外部ホストと解釈するため、
// 正規表現とは別に "//" 開始を明示的に拒否する。
func validNext(next string) bool {
	if next == "" || strings.HasPrefix(next, "//") {
		return false
	}
	return nextRe.MatchString(next)
}

// handleAuth は GET /auth?token=<t>[&next=<path>] を処理する（基準書 §4.6 1 行目）。
func (s *Server) handleAuth(w http.ResponseWriter, r *http.Request) {
	t := r.URL.Query().Get("token")
	if t == "" || !s.tokenEqual(t) {
		// 失敗時は人間向けの再取得手順のみ。token 値・正解長などのヒントを返さない。
		w.Header().Set("Content-Type", "text/plain; charset=utf-8")
		w.WriteHeader(http.StatusUnauthorized)
		fmt.Fprintln(w, "unauthorized: auth token is missing or invalid.")
		fmt.Fprintln(w, "Go back to the terminal running `sentinel serve` and open the printed URL,")
		fmt.Fprintln(w, "or restart `sentinel serve` to get a fresh URL.")
		return
	}
	http.SetCookie(w, &http.Cookie{
		Name:     cookieName,
		Value:    s.token,
		Path:     "/",
		HttpOnly: true,
		SameSite: http.SameSiteStrictMode,
		// Secure は付けない（http://127.0.0.1）。Max-Age なし = ブラウザセッション限り。
	})
	dest := "/"
	if n := r.URL.Query().Get("next"); validNext(n) {
		dest = n
	}
	http.Redirect(w, r, dest, http.StatusSeeOther) // 303
}
```

#### api.go の検証・gate・envelope（完全実装）

```go
package viewer

// writeErr は統一エラー envelope を書く。msg に生の diff 内容・token・非公開情報を入れない。
func writeErr(w http.ResponseWriter, status int, code, msg string) {
	w.Header().Set("Content-Type", "application/json; charset=utf-8")
	w.WriteHeader(status)
	_ = json.NewEncoder(w).Encode(map[string]map[string]string{
		"error": {"code": code, "message": msg},
	})
}

type apiError struct {
	Status int
	Code   string
	Msg    string
}

// legacyIDRe: 旧 .sentineldiff の id 用の保守的な許可形式。
// 先頭は英数字、以降は英数字と . _ - のみ、最長 64 文字。パス区切りと NUL は表現不能。
var legacyIDRe = regexp.MustCompile(`^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$`)

type loaded struct {
	sess     *session.Session
	raw      []byte
	jsonPath string // session.json（legacy は <id>.json）。キャッシュの mtime 判定に使う
}

// パスデコード責務: Go 1.22+ の http.ServeMux は {id} のようなパス変数をパーセントデコード済みの
// 文字列として r.PathValue("id") へ渡す。loadSession・ValidateSessionID・legacyIDRe・SafeJoin は
// いずれもこのデコード済み文字列をそのまま受け取り、呼び出し側で再度 url.QueryUnescape 等の
// 追加デコードを行ってはならない（二重デコードは "%252e%252e" のような二重エンコード攻撃と
// 無害な "%2e" の一回デコード結果を区別できなくする事故の温床になる）。本 Issue のどの handler も
// r.URL.Path やクエリ値に対して手動でデコードし直さない。

// loadSession は「検証 → 読み込み」の唯一の入口。
// いかなる FS アクセスよりも先に id 形式を検証する（R7・基準書 §6 viewer 行）。
// id は ServeMux から渡された時点で既にパーセントデコード済み（上記参照）。
func (s *Server) loadSession(id string) (*loaded, *apiError) {
	if err := paths.ValidateSessionID(id); err == nil {
		if sess, raw, err := session.Load(s.sentinelDir, id); err == nil {
			return &loaded{sess, raw,
				filepath.Join(s.sentinelDir, "sessions", id, "session.json")}, nil
		}
		// v1 形式だが .sentinel に無い → 同形式の legacy を試してから 404
		if sess, raw, err := session.LoadLegacy(s.repoRoot, id); err == nil {
			return &loaded{sess, raw, legacyJSONPath(s.repoRoot, id)}, nil
		}
		return nil, &apiError{http.StatusNotFound, "not-found", "session not found: " + id}
	}
	// v1 形式でない id は legacy 形式のみ許可
	if legacyIDRe.MatchString(id) && !strings.Contains(id, "..") {
		if sess, raw, err := session.LoadLegacy(s.repoRoot, id); err == nil {
			return &loaded{sess, raw, legacyJSONPath(s.repoRoot, id)}, nil
		}
		return nil, &apiError{http.StatusNotFound, "not-found", "session not found: " + id}
	}
	return nil, &apiError{http.StatusBadRequest, "bad-session-id", "invalid session id format"}
}

func legacyJSONPath(repoRoot, id string) string {
	return filepath.Join(repoRoot, ".sentineldiff", "sessions", id+".json")
}

// secretGate は ADR-4 の enforcement。承認（SecretsAckAt）が無い限り内容系応答を拒否する。
// メタデータ応答（/api/sessions/{id}）には適用しない: findings は Masked 済みで、
// ユーザーが「何がブロックされたか」を見るために必要なため。
func secretGate(sess *session.Session) *apiError {
	if sess.Guardrails.SecretsBlocked && sess.Guardrails.SecretsAckAt == nil {
		return &apiError{http.StatusForbidden, "secrets-blocked",
			"secret findings block this view; run 'sentinel diff --allow-secrets --session " +
				sess.ID + "' to acknowledge, then reload"}
	}
	return nil
}
```

#### router.go の static / index 配信（完全実装）

```go
package viewer

// server.go 側:
//   //go:embed static
//   var staticFS embed.FS
// embed.FS は読み取り専用のビルド時スナップショットで、実 FS へ到達できない。
// http.FileServer(http.Dir(...)) は禁止（基準書 §5 禁止事項）。

// contentTypes: 配信を許可する拡張子の閉じた表。表に無い拡張子は存在しても 404。
var contentTypes = map[string]string{
	".html": "text/html; charset=utf-8",
	".css":  "text/css; charset=utf-8",
	".js":   "text/javascript; charset=utf-8",
	".svg":  "image/svg+xml",
	".json": "application/json; charset=utf-8",
}

// handleStatic は GET /static/ 配下を embed.FS から明示的に読む。ディレクトリ列挙はしない。
func (s *Server) handleStatic(w http.ResponseWriter, r *http.Request) {
	name := strings.TrimPrefix(path.Clean(r.URL.Path), "/") // "static/js/main.js" 形式
	ct, ok := contentTypes[path.Ext(name)]
	if !ok {
		writeErr(w, http.StatusNotFound, "not-found", "no such asset")
		return
	}
	b, err := staticFS.ReadFile(name) // ディレクトリ・不存在はここで err
	if err != nil {
		writeErr(w, http.StatusNotFound, "not-found", "no such asset")
		return
	}
	w.Header().Set("Content-Type", ct)
	_, _ = w.Write(b)
}

// handleIndex は GET /{$} と GET /s/{id} の両方で index.html を無加工配信する。
// {id} を応答へ埋め込むことを禁止する（XSS 経路を作らない。R8）。SPA 側がパスから id を読む。
func (s *Server) handleIndex(w http.ResponseWriter, _ *http.Request) {
	b, err := staticFS.ReadFile("static/index.html")
	if err != nil {
		writeErr(w, http.StatusInternalServerError, "internal", "embedded index.html is missing")
		return
	}
	w.Header().Set("Content-Type", "text/html; charset=utf-8")
	_, _ = w.Write(b)
}
```

#### server.go の token・listen・shutdown・browser（完全実装・抜粋）

```go
const (
	portMin = 4687
	portMax = 4699
)

func newToken() (string, error) {
	b := make([]byte, 32)
	if _, err := rand.Read(b); err != nil { // crypto/rand。math/rand 禁止
		return "", fmt.Errorf("generate auth token: %w", err)
	}
	return hex.EncodeToString(b), nil
}

func listen(host string, port int) (net.Listener, int, error) {
	if port != 0 {
		ln, err := net.Listen("tcp", net.JoinHostPort(host, strconv.Itoa(port)))
		if err != nil {
			return nil, 0, fmt.Errorf("port %d is unavailable: %w", port, err)
		}
		return ln, port, nil
	}
	for p := portMin; p <= portMax; p++ {
		if ln, err := net.Listen("tcp", net.JoinHostPort(host, strconv.Itoa(p))); err == nil {
			return ln, p, nil
		}
	}
	return nil, 0, fmt.Errorf(
		"no free port in %d-%d; stop other sentinel processes or pass --port", portMin, portMax)
}

// openBrowser は固定 argv で OS のオープナを起動する。シェル経由は禁止（§5）。
func openBrowser(stderr io.Writer, u string) {
	var cmd *exec.Cmd
	switch runtime.GOOS {
	case "darwin":
		cmd = exec.Command("open", u) // #nosec G204 -- バイナリ名固定。u は自前生成 URL
	case "linux":
		cmd = exec.Command("xdg-open", u) // #nosec G204 -- 同上
	default:
		fmt.Fprintf(stderr, "open this URL in your browser: %s\n", u)
		return
	}
	if err := cmd.Start(); err != nil {
		fmt.Fprintf(stderr, "could not open browser (%v); open the URL manually\n", err)
	}
}
```

shutdown（`Run` 末尾）:

```go
errCh := make(chan error, 1)
go func() { errCh <- srv.Serve(ln) }()
select {
case <-ctx.Done(): // SIGINT / SIGTERM（serve.go の NotifyContext 経由）
	sc, cancel := context.WithTimeout(context.Background(), 3*time.Second)
	defer cancel()
	if err := srv.Shutdown(sc); err != nil {
		_ = srv.Close()
	}
	return nil
case err := <-errCh:
	if errors.Is(err, http.ErrServerClosed) {
		return nil
	}
	return err
}
```

#### internal/cli/serve.go（仕様）

```go
// フラグ（stdlib flag。基準書 §4.7 の serve 行と一致）
--port <n>               // 既定 0 = 4687..4699 自動。指定時はそのポートのみ試行
--bind <addr>            // 既定 "127.0.0.1"
--allow-nonlocal-bind    // 既定 false。--bind が非 local のとき必須
--session <id>           // 起動後に /s/<id> へ誘導する auth URL を表示
--open                   // ブラウザを開く
```

処理: (1) flag 解析（失敗 = exit 2）→ (2) `--session` があれば `paths.ValidateSessionID` または `legacyIDRe` で検証（両方不合格 = stderr にエラー、exit 2）→ (3) repo root 探索 → (4) `signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)` → (5) `viewer.Run(ctx, root, opts)`（エラー = exit 1、nil = exit 0）。

repo root 探索（gitio 非依存。カレントディレクトリから親へ走査）:

```go
func findRepoRoot(start string) string {
	dir := start
	for {
		if fi, err := os.Stat(filepath.Join(dir, ".sentinel")); err == nil && fi.IsDir() {
			return dir
		}
		if _, err := os.Stat(filepath.Join(dir, ".git")); err == nil { // worktree の .git ファイルも可
			return dir
		}
		parent := filepath.Dir(dir)
		if parent == dir {
			return start // 見つからなければ開始位置（session 0 件で起動する）
		}
		dir = parent
	}
}
```

## 実装手順（番号付き）

1. `internal/viewer/server.go`: `Options` / `Server` / `newToken` / `listen` / `openBrowser` / `Run` と `//go:embed static`、プレースホルダ `static/index.html` を作成。テスト: token が 64 hex であること、`listen` がポート占有時に次ポートへ進むこと（`net.Listen` で 1 つ塞いで検証）、全ポート占有で明確なエラー、`Run` が ctx cancel 後 3 秒以内に nil を返すこと。
2. `internal/viewer/api.go` の下層部品: `writeErr` / `apiError` / `legacyIDRe` / `loadSession` / `secretGate` / `parseCache`。テスト: 不正 id が FS アクセス前に 400 相当を返すこと（存在しない `sentinelDir` を渡しても panic しない）、gate の 4 状態（blocked×ack の組合せ）、キャッシュの mtime/SHA 無効化と 5 件超過時の最古削除。
3. `internal/viewer/middleware.go`: 上記参照実装のとおり。テスト: Host / 認証 / CSRF / ヘッダ / ログ書式（テスト用 `bytes.Buffer` logger で `token` 文字列が出力に現れないことを含む）。
4. `internal/viewer/auth.go`: 参照実装のとおり。テスト: 正 token 303 + Set-Cookie 属性（HttpOnly / SameSite=Strict / Path=/）、誤 token 401、`next` の許可・拒否一覧。
5. `internal/viewer/router.go`: `routes()` + `handleIndex` + `handleStatic`。Issue K 追加位置に `// Issue K: POST /api/sessions/{id}/review をここに登録する` コメントを置く。テスト: ルーティング表全行、405、static の 404 / Content-Type。
6. `internal/viewer/api.go` の handler 4 本を実装。テスト: `t.TempDir()` 上に `session.Save` で fixture（通常 / secrets-blocked / parent 付き）を作り、一覧降順・メタ 200・diff JSON 形状（golden ファイル `testdata/diff_resp.json`）・raw の Content-Type・gate 403 を検証。
7. `internal/cli/serve.go`: フラグ・root 探索・`viewer.Run` 接続。テスト: 不正フラグ exit 2、`--session` 不正 exit 2、`--bind 0.0.0.0` 単独でエラー（`ValidateBindAddr` 経由、exit 1）。
8. 結合テスト（`server_test.go`）: `Handler()` を `httptest.NewServer` 相当で全経路通し（auth → cookie → 一覧 → メタ → diff → raw）。

## テスト計画（必須テストケース表）

すべて `net/http/httptest` を使用し、実ネットワークへ出ない（基準書 §7）。`S` = `Server.Handler()`。

| # | テスト名 | 入力 | 期待結果 |
|---|---|---|---|
| 1 | auth_no_cookie | Cookie なしで `GET /api/sessions` | 401、code `unauthorized` |
| 2 | auth_wrong_token_cookie | `sentinel_auth=deadbeef...`（誤値）で `GET /` | 401 |
| 3 | auth_flow_ok | `GET /auth?token=<正>` → 応答 Cookie で `GET /` | 303（Location `/`、Set-Cookie に HttpOnly・SameSite=Strict・Path=/）→ 200 |
| 4 | auth_bad_token | `GET /auth?token=xxxx` | 401、text/plain、本文に再取得手順、token 値を含まない |
| 5 | host_evil | `Host: evil.com`（正 Cookie 付き） | 421、code `misdirected` |
| 6 | host_evil_suffix | `Host: 127.0.0.1.evil.com` | 421 |
| 7 | host_local_with_port | `Host: 127.0.0.1:<port>` / `localhost` / `[::1]:<port>` | それぞれ 200 |
| 8 | traversal_id_encoded | `GET /api/sessions/..%2f..%2fetc%2fpasswd` | 400、code `bad-session-id`。session 用 FS への Stat/Open が発生しない（存在しない root を指す Server で panic なく 400） |
| 9 | traversal_id_plain | `GET /api/sessions/../raw` | ServeMux の正規化により handler 不到達（301/404）。200 にならず FS 不到達であることを検証 |
| 10 | bad_id_format | `GET /api/sessions/АБВ`・`GET /api/sessions/a b` | 400、message に入力値をエコーしない |
| 11 | id_not_found | 正形式だが存在しない id | 404、code `not-found` |
| 12 | legacy_id_ok | `.sentineldiff/sessions/<id>.json` fixture の id | 200、`legacy: true` |
| 13 | secrets_meta_ok | secrets-blocked fixture へ `GET /api/sessions/{id}` | 200、`guardrails.secretFindings[].masked` を含む |
| 14 | secrets_diff_blocked | 同 fixture へ `GET .../diff?file=0` | 403、code `secrets-blocked`、message に `--allow-secrets` コマンド |
| 15 | secrets_raw_blocked | 同 fixture へ `GET .../raw` | 403 |
| 16 | secrets_acked_ok | `SecretsAckAt` 設定済み fixture の diff/raw | 200 |
| 17 | csrf_no_origin | `POST /api/sessions/<id>/review`（Origin なし、正 Cookie） | 403、code `forbidden` |
| 18 | csrf_evil_origin | 同上 + `Origin: http://evil.com` + `X-Sentinel-Csrf: 1` | 403 |
| 19 | csrf_no_header | 同上 + 正 Origin、`X-Sentinel-Csrf` なし | 403 |
| 20 | options_no_cors | `OPTIONS /api/sessions`（正 Cookie） | 405、応答に `Access-Control-` で始まるヘッダが 1 つも無い |
| 21 | headers_everywhere | 200 / 401 / 404 / 421 の各応答 | すべてに CSP・`X-Content-Type-Options: nosniff`・`Cache-Control: no-store`・`Referrer-Policy: no-referrer` |
| 22 | open_redirect_protocol_relative | `GET /auth?token=<正>&next=//evil-com` | 303、Location は `/`（next 無視） |
| 23 | open_redirect_absolute | `next=http://evil.com`・`next=javascript:alert(1)` | 303、Location は `/` |
| 24 | next_valid | `next=/s/20260702T000000Z-abc123` | 303、Location がその値 |
| 25 | static_ok | `GET /static/index.html`（fixture embed） | 200、`text/html; charset=utf-8` |
| 26 | static_not_found | `GET /static/nope.js`・`GET /static/../server.go` | 404、code `not-found` |
| 27 | static_bad_ext | 拡張子表外（例 `GET /static/vendor/highlight.LICENSE`） | 404 |
| 28 | sessions_list_merged_desc | v1 2 件 + legacy 1 件の fixture | 200、`createdAt` 降順 3 件、キーが camelCase |
| 29 | sessions_list_empty | `.sentinel` 不在の repo | 200、`[]` |
| 30 | diff_shape_golden | 通常 fixture へ `GET .../diff?file=0` | `testdata/diff_resp.json`（§4.6 形式。`k`/`c`/`on`/`nn`、`parts` なし）と一致 |
| 31 | diff_idx_out_of_range | `file=99`・`file=-1`・`file=abc`・file 欠落 | いずれも 400、code `bad-request` |
| 32 | raw_ok | 通常 fixture へ `GET .../raw` | 200、`text/plain; charset=utf-8`、バイト列が raw.patch と一致 |
| 33 | method_mismatch | `POST /api/sessions`（正 Cookie + 正 CSRF） | 405 |
| 34 | cache_invalidate | diff 取得 → raw.patch と session.json を書き換え → 再取得 | 2 回目は新内容（mtime/SHA 無効化が機能） |
| 35 | cache_lru | 6 session の diff を順にアクセス | キャッシュ長 5、最初の id が追い出される |
| 36 | log_no_secrets | 全テスト実行後のログ buffer | token 値・Cookie 値・diff 本文が一切現れない。書式 `method path status duration` |
| 37 | port_fallback | 4687 を占有して `listen("127.0.0.1", 0 相当)` | 4688 で成功 |
| 38 | port_exhausted | 4687-4699 全占有 | `no free port in 4687-4699` を含むエラー |
| 39 | graceful_shutdown | `Run` 起動 → リクエスト成功 → ctx cancel | 3 秒以内に nil で return、以後接続拒否 |
| 40 | bind_nonlocal_rejected | `Options{BindHost: "0.0.0.0"}`（AllowNonLocal=false） | `Run` がエラー（Listen 前）。exit 1 経路 |
| 41 | resolve_extra_hosts_concrete | `resolveExtraHosts("192.168.1.5")` | `["192.168.1.5"]` |
| 42 | resolve_extra_hosts_wildcard | `resolveExtraHosts("0.0.0.0")`（テスト実行環境に非ループバックIFがある前提） | ループバックを含まない、環境の非ループバックIPを1件以上含む slice |
| 43 | host_wildcard_bind_lan_request | `extraHosts` をテスト用に固定IP（例 `192.168.1.5`）へ差し替えた `Server` に対し `Host: 192.168.1.5:<port>`（正 Cookie 付き） | 200（ワイルドカード bind 下でも実際の LAN リクエストが 421 で弾かれないことを確認） |

## 受け入れ基準（Definition of Done）

- [ ] 基準書 §4.6 の表・middleware 順序・diff JSON 形式と完全一致（フィールド名・status・ヘッダ値の逐語一致）
- [ ] テスト計画 40 ケースすべて実装・パス（攻撃ケース 5〜10, 17〜23, 26 を含む）
- [ ] CI ゲート全通過: `gofmt` 差分ゼロ / `go vet` / `golangci-lint run`（gosec 含む）/ `go test -race -cover ./...` / `govulncheck`（基準書 §7）
- [ ] `internal/viewer` の line coverage 80% 以上
- [ ] **新規依存ゼロ**（go.mod 変更なし。stdlib のみ）
- [ ] token・Cookie・diff 内容・RawQuery がログへ出ない（テスト 36 で機械検証）
- [ ] `sentinel serve` が起動 URL を stdout 1 行で表示し、Ctrl-C で exit 0 終了する（手動確認）
- [ ] Issue G/K が着手可能: `routes()` の K 用マーカー、`static/` プレースホルダ、§4.6 応答形状の golden ファイルが存在する

## 検証コマンド

```sh
gofmt -l . && go vet ./...
golangci-lint run ./internal/viewer/... ./internal/cli/...
go test -race -cover ./internal/viewer/... ./internal/cli/...
govulncheck ./...

# 手動スモーク（repo 内で session を 1 件 capture 済みの状態で）
go run ./cmd/sentinel serve
curl -si http://127.0.0.1:4687/api/sessions                       # 401 を確認
curl -si -H 'Host: evil.com' http://127.0.0.1:4687/               # 421 を確認
curl -si "http://127.0.0.1:4687/auth?token=<表示された値>"        # 303 + Set-Cookie を確認
```

## 禁止事項（共通リスト + Issue 固有）

基準書 §5 の共通禁止事項（依存追加 / `sh -c` / `bufio.Scanner` / `math/rand` / innerHTML / `http.FileServer(http.Dir(...))` / 0644 書き込み / 未検証 git 引数 / ローカル絶対パス出力 / ローカル時刻 / fmt.Sprintf での HTML・URL 組み立て）に加え、本 Issue 固有:

1. `net/http` の Client 使用禁止（外部送信コードを書かない。R5/ADR-10）
2. token・Cookie 値・`RawQuery`・diff/ファイル内容のログ出力禁止
3. CORS 系ヘッダ（`Access-Control-*`）の設定禁止
4. `ValidateSessionID` / `legacyIDRe` を通過していない id での FS アクセス禁止
5. `/s/{id}` の id や任意のユーザー入力を HTML 応答へ埋め込むこと禁止（サーバは静的バイト列のみ配信）
6. Cookie から `HttpOnly` / `SameSite=Strict` を外すこと、`==` による token 比較禁止（constant-time のみ）
7. `privacy.ValidateBindAddr` を経ない `net.Listen` 禁止（R6）
8. §4.6 の応答 JSON・エラー envelope の形状変更禁止（G/H/K が依存する）
9. `parts` フィールドの独自実装禁止（Issue H の所有。オフセットを JSON に出すことも禁止）

## 未決事項（A/B 選択肢つき。人間承認待ち）

1. **500 用エラー code `internal` の追加**: 基準書 §4.6 の code 一覧に 500 系がない。A: 本設計どおり `internal` を追加採用（推奨）/ B: 500 でも `bad-request` を流用（意味が崩れるため非推奨）。
2. **【解決済み】`--allow-nonlocal-bind` 時の Host 許可リスト拡張**: 基準書 §4.6-2 は許可リストを localhost 系に固定しているが、非 local bind 時にそのままだと全リクエストが 421 になり機能しない。**確定**: `resolveExtraHosts` により、具体アドレス bind は当該アドレスをそのまま、ワイルドカード bind（`0.0.0.0`/`::`）は `net.InterfaceAddrs()` で列挙した非ループバックIPをそれぞれ許可リストへ追加する（レビューで、ワイルドカードbind時に実際のLANリクエストのHostヘッダがbind文字列そのものと一致せず421になる欠陥を修正）。
3. **legacy id 検証の置き場所**: 基準書に legacy id の形式定義がない。A: 本設計の `legacyIDRe` を viewer 内に置く（推奨。将来 Issue E の `paths` へ昇格）/ B: Issue E に `ValidateLegacySessionID` を追加依頼して待つ。なお `nextRe` が `.` を許さないため、`.` を含む legacy id は `--session` 指定時の `next` に載らず `/` へ着地する（一覧から開けるため実害なし）。
4. **`session.Summary` の JSON タグ**: §4.2 に JSON タグの規定がない。A: viewer 側 `summaryJSON` で変換（本設計。推奨）/ B: Issue C に camelCase タグ追加を依頼し、直接 marshal に切り替える。

## 参考

- 基準書: §4.6（本 Issue の固定 HTTP 契約）、ADR-4 / ADR-8 / ADR-9 / ADR-10、§1（ポート・id 形式・exit code）、§4.1 / §4.2 / §4.4（依存 API）、§5（R5〜R10・禁止事項）、§6（viewer 行）、§7（テスト・CI）、§8（Wave3）
- 要件: `docs/requirements/product-requirements-ja.md` §6.2（レビュー Viewer）、§6.6（local-first / security）、§7（MVP 範囲）
- 関連 Issue: B（diffparse）、C（session）、E（guardrails）、G/H（frontend・intraline）、K（review POST）
