> **親**: #8 / **Wave**: 1 / **依存（先行必須）**: #9
> **必読**: 実装前に Epic #1 の「共通アーキテクチャ基準書」を必ず読むこと。本設計書は基準書に従属する。

---

# Issue E: Hardening: guardrails packages (escape, paths, privacy, secrets, perf)

## 背景 / 目的

Sentinel は AI エージェントが生成した diff をローカルに保存し、localhost の Viewer で人間がレビューする local-first ツールである。
diff の内容・ファイルパス・repo メタデータはすべて「信頼できない外部入力」として扱う必要がある。
`internal/guardrails/*` は、この信頼できない入力が HTML・ファイルシステム・ネットワーク境界を越える**すべての場所**で呼ばれる、Sentinel 全体のセキュリティ基盤である。

本 Issue が提供する 5 パッケージは次の役割を持つ。

| パッケージ | 役割 | 対応する共通要件 |
|---|---|---|
| `escape` | HTML エスケープ・Markdown fence 生成・repo パス秘匿 | R8, R3/R4 |
| `paths` | session ID 検証・安全なパス結合 | R7 |
| `privacy` | 外部送信ポリシー・bind アドレス検証 | R5, R6 |
| `secrets` | patch 内の secret らしき文字列の検出・マスク | R9 |
| `perf` | diff サイズの分類（normal/warn/large） | R10 |

これらは基準書 §2 の定義により**純粋層**である。他の `internal` パッケージへ依存せず、I/O・ネットワークアクセスを一切行わない。
純粋であることにより、あらゆる呼び出し元（`session`, `gitio`, `viewer`, `export`, `cli` 等）から安全に import でき、
テストがファイルシステムやネットワークに依存しないため CI で高速かつ決定的に実行できる。

この設計書は「仕様＋ほぼ完全な参照実装」で構成する。guardrails は全境界の安全性の土台であり、実装エージェントが独自解釈で挙動を変えてよい余地は無い。

## スコープ（やること）

- `internal/guardrails/escape` パッケージの実装: `HTML`, `MarkdownFence`, `RedactRepoPath`
- `internal/guardrails/paths` パッケージの実装: `ValidateSessionID`, `SafeJoin`
- `internal/guardrails/privacy` パッケージの実装: `Policy`, `Default`, `ValidateBindAddr`
- `internal/guardrails/secrets` パッケージの実装: `Finding`, `ScanPatch`, `Mask`、8種の secret ルール
- `internal/guardrails/perf` パッケージの実装: `SizeClass`, 閾値定数, `Classify`
- 各パッケージの table-driven テスト（`_test.go`）、`testdata/` golden ファイル（必要な場合）
- `FuzzValidateSessionID`（`paths`）、`FuzzSafeJoin`（`paths`）の seed corpus
- `secrets.ScanPatch` の 10MiB 合成 patch ベンチマークテスト（2 秒未満を保証）
- 各パッケージの GoDoc コメント（`go doc` で読める説明）

## スコープ外（やらないこと・他 Issue の所有物）

| 項目 | 所有 Issue | 備考 |
|---|---|---|
| これらパッケージの実際の呼び出し（capture パイプライン組み込み） | D | 本 Issue はライブラリ提供のみ |
| viewer の HTTP middleware（bind・Host 検証・CSRF・CSP ヘッダ設定） | F | `privacy.ValidateBindAddr` を**使う側** |
| session 保存の 0600/0700・原子的 rename | C | `paths.SafeJoin` を**使う側** |
| `config.json` の `secrets.disabledRules`（ルール無効化機能） | C | 本 Issue はルール自体の実装のみ。無効化の適用は呼び出し側の責務 |
| `--allow-secrets` フラグの CLI 処理・exit code 3 の実際の返却 | D（CLI 全般は A が骨格提供） | 本 Issue は `Finding` を返すのみで block 判定・exit code 制御は行わない |
| export 時の `RedactRepoPath` / `MarkdownFence` の呼び出し | #7 | 本 Issue は関数提供のみ |
| `ValidateRef`（git ref 検証） | D | 別関数。本 Issue の対象外 |
| diff parser・session schema | B, C | 依存されるだけで本 Issue からは参照しない |

## 依存関係

- 依存元: Issue A（scaffolding: `go.mod`, ディレクトリ構成, CI, lint 設定）のみ
- 本 Issue に依存する Issue: C（session）, D（gitio/diff capture）, F（viewer）, J（noise、間接）, #7（export）
- 純粋層の依存規則（基準書 §2）: `guardrails/*` は他の `internal` パッケージへ依存禁止。5 パッケージ間の相互依存も無し（各パッケージは独立して import 可能）。

## 所有するファイル・パッケージ（新規作成する全ファイルの一覧）

```text
internal/guardrails/escape/
  escape.go
  escape_test.go
internal/guardrails/paths/
  paths.go
  paths_test.go
  fuzz_test.go
internal/guardrails/privacy/
  privacy.go
  privacy_test.go
internal/guardrails/secrets/
  secrets.go
  secrets_test.go
  bench_test.go
internal/guardrails/perf/
  perf.go
  perf_test.go
```

各パッケージは単一の `.go` 実装ファイル + 対応するテストファイルで構成する。ファイルを分割する必要はない（各パッケージの実装は 150 行未満に収まる）。

## 設計

### データ構造 / API（Go シグネチャ。基準書 §4 との対応を明記）

以下は基準書 §4.4 で固定された公開 API と完全に一致する。シグネチャ・型名・フィールド名を変更してはならない。

```go
// internal/guardrails/escape
func HTML(s string) string
func MarkdownFence(content string) string
func RedactRepoPath(p, repoRoot string) string

// internal/guardrails/paths
func ValidateSessionID(id string) error
func SafeJoin(root string, elem ...string) (string, error)

// internal/guardrails/privacy
type Policy struct{ AllowExternal bool }
func Default() Policy
func ValidateBindAddr(host string, allowNonLocal bool) error

// internal/guardrails/secrets
type Finding struct{ RuleID, Path string; Line int; Masked string }
func ScanPatch(raw []byte) []Finding
func Mask(s string) string

// internal/guardrails/perf
type SizeClass string
const (
    WarnBytes  = 1 << 20;  LargeBytes = 10 << 20; MaxBytes = 200 << 20
    WarnFiles  = 100;      LargeFiles = 1000
    WarnLines  = 10_000;   LargeLines = 100_000
)
func Classify(sizeBytes int64, files, changedLines int) SizeClass
```

---

### 4.4.1 パッケージ `escape`

#### 挙動仕様表

| 関数 | 入力 | 出力 | 備考 |
|---|---|---|---|
| `HTML(s)` | 任意の文字列 | `html.EscapeString(s)` の結果 | `<`,`>`,`&`,`'`,`"` をエンティティ化 |
| `MarkdownFence(content)` | Markdown コードブロックに埋め込む本文 | fence 文字列（例 `` ``` `` または `` ```` ``） | content 中の最長連続バッククォート長 + 1、ただし最低 3 |
| `RedactRepoPath(p, repoRoot)` | 絶対パス `p`、repo ルート `repoRoot` | `p` の repo 相対パス、または `p` が `repoRoot` 配下でなければ `"<external>"` | ホームディレクトリ等のローカル絶対パスを一切出力しない |

**なぜ `HTML` に薄い wrapper を挟むか**: `html.EscapeString` を呼び出し箇所ごとに直接 import して使うと、「この文字列は本当にエスケープ境界を通ったか」を grep 一発で確認できなくなる。
`escape.HTML(...)` という単一の呼び出し規約に統一することで、`grep -rn "escape.HTML("` で全エスケープ箇所を監査できる。
これは基準書 R8（untrusted テキストのエスケープ）の**構造的な検証可能性**を担保するための意図的な設計であり、単なる薄い委譲ではない。
将来 `html.EscapeString` の代替が必要になった場合も、変更箇所はこのパッケージ 1 箇所に閉じる。

#### 参照実装

これが最終形の実装であり、そのままファイルに書き写せる完全なコードである。

```go
// Package escape provides HTML escaping, Markdown fence generation, and
// repo-path redaction for untrusted text that crosses a display or export
// boundary. Every function in this package is pure: no I/O, no network,
// no dependency on other internal packages.
package escape

import (
	"html"
	"path/filepath"
	"strings"
)

// HTML escapes s for safe inclusion in HTML text content or attribute
// values. It is a thin wrapper around html.EscapeString.
//
// This wrapper exists so every HTML-escape call site in the codebase can
// be found with a single grep for "escape.HTML(" — see the design note in
// docs/requirements and Issue E's design document for the rationale.
// Call this at every boundary where diff content, file paths, or agent
// output is rendered into an HTML response (see AGENTS.md R8).
func HTML(s string) string {
	return html.EscapeString(s)
}

// MarkdownFence returns a fence string (backticks) safe to wrap around
// content when embedding it in a Markdown code block. It returns one
// more backtick than the longest run of consecutive backticks found in
// content, with a minimum of three backticks. This guarantees the fence
// cannot be confused with, or terminated early by, backticks already
// present in content.
func MarkdownFence(content string) string {
	longest := 0
	current := 0
	for _, r := range content {
		if r == '`' {
			current++
			if current > longest {
				longest = current
			}
		} else {
			current = 0
		}
	}
	n := longest + 1
	if n < 3 {
		n = 3
	}
	return strings.Repeat("`", n)
}

// RedactRepoPath converts an absolute filesystem path p into a path
// relative to repoRoot, suitable for display or export outside the local
// machine. If p does not resolve to a location inside repoRoot, it
// returns the literal string "<external>" instead of leaking any part of
// the original absolute path (which may contain the user's home
// directory name or other local identifying information).
//
// RedactRepoPath never returns an absolute path. Callers must not fall
// back to printing p on error; the zero-value-safe behavior is always
// "<external>".
//
// RedactRepoPath does not resolve symlinks (no filepath.EvalSymlinks
// call): this is a deliberate, confirmed design choice. Resolving
// symlinks would require filesystem access, which conflicts with this
// package's pure, I/O-free contract (architecture baseline section 2).
// A symlink-based escape from repoRoot is out of this function's defense
// scope; creating such a symlink already requires local filesystem
// write access.
func RedactRepoPath(p, repoRoot string) string {
	if p == "" || repoRoot == "" {
		return "<external>"
	}

	absRoot, err := filepath.Abs(repoRoot)
	if err != nil {
		return "<external>"
	}
	absPath, err := filepath.Abs(p)
	if err != nil {
		return "<external>"
	}

	rel, err := filepath.Rel(absRoot, absPath)
	if err != nil {
		return "<external>"
	}
	if !filepath.IsLocal(rel) {
		return "<external>"
	}
	return filepath.ToSlash(rel)
}
```

`filepath.ToSlash` を最後に適用する理由: export される Markdown や Viewer API は OS に依存しない `/` 区切りで表示するため（Windows でのビルドも将来想定し、パス区切りの環境依存を境界で吸収する）。

### 4.4.2 パッケージ `paths`

#### 挙動仕様表

| 関数 | 入力 | 出力 | 判定基準 |
|---|---|---|---|
| `ValidateSessionID(id)` | 文字列 | `nil` または `error` | 正規表現 `^[0-9]{8}T[0-9]{6}Z-[0-9a-f]{6}$` に完全一致するときのみ `nil`。長さは常に 23 固定 |
| `SafeJoin(root, elem...)` | ルートディレクトリのパス（通常は絶対パス）と、結合したい要素の可変長引数 | `root` と `elem` を結合・正規化したパス（`root` が絶対パスなら結果も絶対パス）、または `error` | 各 `elem` に NUL・`\`（バックスラッシュ）を含めば拒否。結合結果が `root` から脱出すれば拒否 |

#### 参照実装

```go
// Package paths validates untrusted identifiers and path fragments before
// they touch the filesystem. It is a pure package: no I/O, no dependency
// on other internal packages. Every function here must be called at the
// first point an external identifier (a session ID from a URL, a file
// path fragment from an API request) is about to be used to build a
// filesystem path — see AGENTS.md R7.
package paths

import (
	"errors"
	"fmt"
	"path/filepath"
	"regexp"
	"strings"
)

// sessionIDPattern matches exactly the session ID format defined in the
// architecture baseline: an 8-digit UTC date, "T", a 6-digit UTC time,
// "Z", a hyphen, and 6 lowercase hex characters. Total length is always
// 23 bytes. This is anchored on both ends so partial matches (a longer
// string that merely contains a valid ID as a substring) are rejected.
var sessionIDPattern = regexp.MustCompile(`^[0-9]{8}T[0-9]{6}Z-[0-9a-f]{6}$`)

const sessionIDLength = 23

// ErrInvalidSessionID is returned by ValidateSessionID when id does not
// match the required format.
var ErrInvalidSessionID = errors.New("invalid session id")

// ValidateSessionID reports whether id is a well-formed Sentinel session
// identifier. It performs a full-string match against the fixed pattern
// YYYYMMDDTHHMMSSZ-xxxxxx (23 bytes total); no other format is accepted,
// regardless of how closely it resembles a valid ID.
//
// Callers must call this before using id in any filesystem path, log
// line destined for a filesystem, or SQL-like query. A non-nil error
// means id must not be used for anything beyond an error message.
func ValidateSessionID(id string) error {
	if len(id) != sessionIDLength {
		return fmt.Errorf("%w: %q", ErrInvalidSessionID, id)
	}
	if !sessionIDPattern.MatchString(id) {
		return fmt.Errorf("%w: %q", ErrInvalidSessionID, id)
	}
	return nil
}

// ErrUnsafePathElement is returned by SafeJoin when an element contains a
// forbidden byte (NUL or backslash) or when the joined path would escape
// root.
var ErrUnsafePathElement = errors.New("unsafe path element")

// SafeJoin joins root with elem... and returns the resulting absolute
// path, guaranteeing the result cannot escape root via "..", an absolute
// path element, NUL-byte injection, or backslash path separators (which
// are meaningful on Windows but are never intentionally part of a
// Sentinel-generated path fragment on any OS).
//
// SafeJoin assumes elem values are already URL-decoded. It does not
// perform any percent-decoding itself, and a percent-encoded traversal
// sequence such as "..%2f" is treated as a literal filename fragment, not
// as "../". Decoding an incoming request path (net/url.PathUnescape or
// equivalent) is the caller's responsibility and must happen before the
// value reaches SafeJoin — this split is deliberate: the HTTP boundary
// (Issue F) owns URL decoding, and this package stays independent of
// HTTP semantics so it can also validate non-URL-derived path fragments
// (e.g. config file values) without assuming URL encoding conventions.
//
// Algorithm:
//  1. Reject any element containing a NUL byte or a backslash.
//  2. Reject any element that is itself an absolute path (e.g.
//     "/etc/passwd" on POSIX, or a Windows volume-rooted path). This
//     check MUST happen before filepath.Join: Join silently normalizes
//     an absolute-looking element into a path segment under root (on
//     POSIX, filepath.Join("/a/b", "/etc/passwd") == "/a/b/etc/passwd",
//     NOT "/etc/passwd") — the request never actually escapes root, but
//     it also silently changes what the caller asked for instead of
//     rejecting it, which hides a malformed/malicious request behind a
//     misleadingly successful call. Sentinel's contract (and the
//     required test table) is to reject absolute path elements
//     outright, not to quietly reinterpret them as relative.
//  3. Join root with all elements using filepath.Join.
//  4. Clean the joined path (filepath.Join already cleans, this step is
//     conceptually part of step 3 but called out for clarity).
//  5. Compute the joined path's location relative to root using
//     filepath.Rel.
//  6. Reject if filepath.IsLocal(rel) is false — this single stdlib call
//     (Go 1.20+) is the correct primitive for "does this relative path
//     stay inside its base without escaping via '..', without being
//     absolute, and without being empty." Do not hand-roll a check with
//     strings.HasPrefix(joined, root) — that check is defeated by sibling
//     directories sharing a name prefix (e.g. root "/a/b" wrongly
//     accepting "/a/bc") and does not catch every ".." escape shape.
//
// SafeJoin returns filepath.Clean(filepath.Join(root, elem...)); the
// result is an absolute path whenever root itself is absolute (the
// expected usage: root is always an absolute directory such as the
// value returned by session.ResolveRoot). SafeJoin does not itself
// require root to be absolute — callers are responsible for passing an
// absolute root — and it does not verify the resulting path exists;
// existence checks are the caller's responsibility.
func SafeJoin(root string, elem ...string) (string, error) {
	for _, e := range elem {
		if strings.IndexByte(e, 0) >= 0 {
			return "", fmt.Errorf("%w: contains NUL byte", ErrUnsafePathElement)
		}
		if strings.ContainsRune(e, '\\') {
			return "", fmt.Errorf("%w: contains backslash", ErrUnsafePathElement)
		}
		if filepath.IsAbs(e) {
			return "", fmt.Errorf("%w: absolute path element %q", ErrUnsafePathElement, e)
		}
	}

	joinArgs := append([]string{root}, elem...)
	joined := filepath.Join(joinArgs...)
	joined = filepath.Clean(joined)

	rel, err := filepath.Rel(root, joined)
	if err != nil {
		return "", fmt.Errorf("%w: %v", ErrUnsafePathElement, err)
	}
	if !filepath.IsLocal(rel) {
		return "", fmt.Errorf("%w: escapes root", ErrUnsafePathElement)
	}

	return joined, nil
}
```

`filepath.IsLocal` についての注記（設計判断であり実装者が再検討する余地は無い）: これは Go 1.20 で追加された標準ライブラリ関数で、
「パスが `.` からの相対で、ルートを抜けず（`..` を含まず）、volume 名を持たず（絶対パスでなく）、空でない」ことを判定する。
Sentinel が求める「root からの脱出防止」の意味論と完全に一致するため、これが唯一の正解であり、`strings.HasPrefix` による自前チェックや
`filepath.Abs` + 文字列比較による判定を実装してはならない（前者は `/a/b` root に対し `/a/bc` を誤って許可する典型的な脆弱性パターンを生む）。

go.mod は `go 1.24` を指定する（基準書 §1）ため `filepath.IsLocal` は問題なく利用できる。

### 4.4.3 パッケージ `privacy`

#### 挙動仕様表

| 関数/型 | 入力 | 出力 | 判定基準 |
|---|---|---|---|
| `Policy{AllowExternal bool}` | — | — | ゼロ値（`Policy{}`）は `AllowExternal: false`。すなわち何も指定しなければ全外部送信禁止 |
| `Default()` | — | `Policy{AllowExternal: false}` | 常に禁止側がデフォルト |
| `ValidateBindAddr(host, allowNonLocal)` | bind するホスト文字列、非ローカル許可フラグ | `nil` または `error` | `host` が `"127.0.0.1"` / `"::1"` / `"localhost"` のいずれかと完全一致すれば常に許可。それ以外は `allowNonLocal == true` のときのみ許可 |

#### テレメトリについての仕様（コードではなく運用規約として明記する）

Sentinel には**テレメトリが存在しない**ことが仕様である。これは「フラグで off にできる」ではなく「送信するコードそのものが無い」ことを意味する。

| 遵守事項 | 内容 |
|---|---|
| コードで送信しない | `internal/guardrails/privacy` を含む Sentinel のどのパッケージも、利用状況・diff 内容・エラーレポートをネットワーク送信するコードを持たない |
| 依存を入れない | テレメトリ SDK（Sentry, Segment, PostHog 等）を `go.mod` に追加しない。基準書 ADR-2「ランタイム third-party 依存ゼロ」がこれを既に禁止している |
| AGENTS.md で禁止 | Issue A が作成する `AGENTS.md` に「テレメトリコードの追加を禁止する」旨を明記する（本 Issue はその文言の提案のみ行い、実際の追記は Issue A の責務） |
| `net/http` Client 使用 | 基準書 R5 により、server 用途（Viewer が受信する側）以外での `net/http.Client` の使用は禁止。本パッケージはそもそも `net/http` を import しない |

`privacy.Policy.AllowExternal` は「将来、AI 要約などの外部送信機能を追加する場合の唯一のゲート」として schema 上に予約されているフィールドであり、
MVP では**常に `false`**（基準書 ADR-10、要件書 §6.6）。本 Issue のスコープに外部送信機能の実装は含まれない。

#### 参照実装

```go
// Package privacy defines the local-first network policy primitives used
// throughout Sentinel: an opt-in gate for any future external network
// feature, and validation for the address the Viewer HTTP server binds
// to. Sentinel ships with no telemetry and no external network calls in
// its MVP; this package exists to make any future opt-in explicit and
// auditable, and to keep the Viewer bound to localhost by construction.
//
// This package is pure: no I/O, no network calls, no dependency on other
// internal packages. It does not itself open a listener or send any
// request — it only validates inputs that callers (internal/viewer,
// internal/cli) pass to their own I/O calls.
package privacy

import "fmt"

// Policy gates any feature that would send data outside the local
// machine. The zero value, Policy{}, has AllowExternal == false, so a
// Policy that is never explicitly configured denies all external
// communication. There is no MVP feature that sets AllowExternal to
// true; it exists as the schema-level gate a future feature must check.
type Policy struct {
	AllowExternal bool
}

// Default returns the policy Sentinel uses when no explicit
// configuration is present: all external communication denied.
func Default() Policy {
	return Policy{AllowExternal: false}
}

// localBindHosts is the fixed allow-list of loopback host values that
// are always permitted regardless of allowNonLocal. Matching is exact
// string equality — no prefix, suffix, or case-insensitive matching, and
// no attempt to resolve "localhost" via DNS (a resolver could be
// hijacked; the literal string is what matters here).
var localBindHosts = map[string]bool{
	"127.0.0.1": true,
	"::1":       true,
	"localhost": true,
}

// ErrNonLocalBindNotAllowed is returned by ValidateBindAddr when host is
// not a loopback address and allowNonLocal is false.
var ErrNonLocalBindNotAllowed = fmt.Errorf("bind address is not localhost; pass --allow-nonlocal-bind to permit this")

// ValidateBindAddr reports whether host is an acceptable address for the
// Viewer HTTP server to bind to.
//
//   - If host is exactly "127.0.0.1", "::1", or "localhost", it is always
//     allowed, regardless of allowNonLocal.
//   - For any other value of host, it is allowed only if allowNonLocal is
//     true.
//
// SECURITY WARNING for callers: setting allowNonLocal to true exposes
// the Viewer — and therefore the diff content it serves, which may
// include proprietary source or secrets that slipped past the secrets
// scanner — to every device on the local network segment. This is
// entirely the operator's responsibility. Any caller that allows
// allowNonLocal must ensure the Viewer's token authentication (see
// architecture baseline §4.6 / Issue F) remains mandatory; it must never
// be disabled together with a non-local bind. This function does not
// enforce that pairing itself — enforcing that the auth token stays on
// is the responsibility of internal/viewer (Issue F). This function only
// validates the address string.
func ValidateBindAddr(host string, allowNonLocal bool) error {
	if localBindHosts[host] {
		return nil
	}
	if allowNonLocal {
		return nil
	}
	return fmt.Errorf("%w: %q", ErrNonLocalBindNotAllowed, host)
}
```

#### LAN 露出に関する明示的な警告（設計書として必ず読者に伝える事項）

`--allow-nonlocal-bind`（基準書 §4.7 CLI 契約で定義済みのフラグ）を使い `ValidateBindAddr` の `allowNonLocal=true` 経路を通す運用は、
Sentinel の local-first の原則から意図的に外れる例外運用である。この経路を使うことは**自己責任**であり、設計書として次を明記する。

- LAN 上の他端末から Viewer にアクセス可能になる。diff 内容・repo パス・secret スキャンで検出しきれなかった機微情報が同一ネットワークの他者に閲覧され得る。
- 基準書 ADR-8（ランダムトークン認証）は non-local bind でも**必須のまま**である。トークン認証を無効化した状態での non-local bind は本パッケージが想定する運用範囲外であり、Issue F はこれを許可してはならない。
- 本パッケージはアドレス文字列の形式検証のみを行い、上記の運用上の安全性（認証併用の強制）を実行時に保証するものではない。実行時の強制は Issue F の責務である。

### 4.4.4 パッケージ `secrets`

#### secret ルール表（基準書 §4.4 固定。本 Issue はこれをそのまま実装する。追加・変更は不可）

| RuleID | 検出 | 備考 |
|---|---|---|
| `private-key` | 行に `-----BEGIN ` と ` PRIVATE KEY-----` を含む | |
| `github-token` | `\b(ghp\|gho\|ghu\|ghs\|ghr)_[A-Za-z0-9]{36,}\b` または `\bgithub_pat_[A-Za-z0-9_]{22,}\b` | |
| `aws-access-key` | `\b(AKIA\|ASIA)[0-9A-Z]{16}\b` | |
| `anthropic-key` | `\bsk-ant-[A-Za-z0-9-]{20,}\b` | openai-key より先に評価し、同一マッチ範囲は openai-key を抑止 |
| `openai-key` | `\bsk-[A-Za-z0-9_-]{20,}\b` | RE2 に lookahead は無い。上記の順序制御で対応 |
| `slack-token` | `\bxox[baprs]-[A-Za-z0-9-]{10,}\b` | |
| `jwt` | `\beyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\b` | |
| `env-file` | 対象ファイル basename が `.env` または `.env.*` かつ行が `^[A-Z0-9_]{2,}=.{8,}` | 値が `changeme|example|dummy|xxx|<` で始まる、または `$` で始まるなら除外。大文字小文字は区別しない（`CHANGEME` 等も除外対象。確定済み） |

#### anthropic-key / openai-key 抑止アルゴリズムの説明

`sk-ant-...` は `sk-...` というより広いパターンにも部分一致してしまう（`sk-ant-XXXX` の先頭 `sk-` 部分が `openai-key` の正規表現の要求する 20 文字以上の条件を満たす場合、
`sk-ant-` 直後から続く文字列が `openai-key` としてもマッチし得る）。RE2（Go の `regexp` パッケージが使うエンジン）には後読み・否定先読みが無いため、
「`sk-ant-` の直後には `openai-key` をマッチさせない」という条件を正規表現自体に埋め込めない。
そのため、次の**評価順序とマッチ範囲重複排除**で対応する。

1. `anthropic-key` ルールを**先に**行全体に対して実行し、マッチしたバイト範囲（開始位置・終了位置）を記録する。
2. `openai-key` ルールを同じ行に対して実行する。得られた各マッチについて、その範囲が手順 1 で記録した anthropic-key のマッチ範囲と重なっていれば、その openai-key マッチは**破棄**する（finding を生成しない）。重ならないマッチ（同一行に無関係な `sk-...` がもう一つある場合等）はそのまま採用する。
3. この重複排除はルールの評価順序（`anthropic-key` が `rules` スライスで `openai-key` より前に位置する）に依存するため、ルール定義の順序を変更してはならない。

#### ファイル追跡アルゴリズム

`ScanPatch` は raw patch を行単位で先頭から走査する。`+++ b/<path>` の形式の行（unified diff のファイルヘッダ、new-file 側）を見つけるたびに「現在のファイル」を更新する。
それ以降の行（次の `+++ b/` 行が来るまで）の secret 検出結果には、この「現在のファイル」の値を `Finding.Path` として使う。
パスのクオート形式（git が特殊文字を含むパスを `"a/b c.txt"` のようにダブルクオートで囲む形式、diffparse Issue B が扱う C-quote デコード）は、
本パッケージでは**デコードしない**。ヘッダ行の `+++ b/` 以降の文字列をそのまま `Finding.Path` の値として保持してよい（デコードは表示層の責務であり、secret 検出の正確性には影響しない）。

`.env` ルールの適用条件は「現在のファイルの basename が `.env` または `.env.*` に一致する場合のみ」。basename の判定は `path.Base`（スラッシュ区切りを前提。raw patch のパスは常に `/` 区切り）を使う。

#### `Mask` の仕様

`Mask(s)` は `s` の**先頭 4 ルーン**（バイトではなく Unicode コードポイント単位。マルチバイト文字を含む値でも安全に切り詰めるため）を取り、
`"<先頭4ルーン>…(<総ルーン数> chars)"` の形式で返す。例えば `Mask("sk-ant-abcdefg")`（14 文字）は `"sk-a…(14 chars)"` になる。
4 ルーン未満の入力では、あるだけのルーンを使う（4 文字に満たない場合はパニックさせない）。

#### `Finding` の順序

`ScanPatch` が返す `[]Finding` は `(Path, Line)` の昇順でソート済みでなければならない（同一 Path 内では Line 昇順、Path 間は文字列比較の昇順）。これは Viewer や export での表示順序を決定的にするための要件である。

#### 参照実装

```go
// Package secrets scans unified diff patches for text that looks like a
// credential, API key, or other secret so Sentinel can warn before that
// content is stored, displayed, or exported. This is a heuristic scanner,
// not a guarantee: it exists to catch common accidental leaks, not to
// replace a dedicated secret-scanning service.
//
// This package is pure: no I/O, no network calls, no dependency on other
// internal packages. ScanPatch operates entirely on the []byte passed to
// it.
package secrets

import (
	"bufio"
	"bytes"
	"fmt"
	"path"
	"regexp"
	"sort"
	"strings"
)

// rule pairs a stable identifier with the compiled pattern used to
// detect it. Rules are evaluated in slice order; this order is
// significant for the anthropic-key / openai-key suppression logic
// below and must not be changed casually.
type rule struct {
	id string
	re *regexp.Regexp
}

// Rule identifiers, exported as constants so callers (e.g. config
// handling for secrets.disabledRules in a later Issue) can refer to them
// without string literals scattered across the codebase.
const (
	RulePrivateKey    = "private-key"
	RuleGitHubToken   = "github-token"
	RuleAWSAccessKey  = "aws-access-key"
	RuleAnthropicKey  = "anthropic-key"
	RuleOpenAIKey     = "openai-key"
	RuleSlackToken    = "slack-token"
	RuleJWT           = "jwt"
	RuleEnvFile       = "env-file"
)

// privateKeyMarkers are checked with plain substring search rather than
// a regexp: the pattern is a fixed literal pair, not a variable format,
// so substring search is both simpler and faster.
const (
	privateKeyBeginMarker = "-----BEGIN "
	privateKeyEndMarker   = " PRIVATE KEY-----"
)

var (
	githubTokenRe  = regexp.MustCompile(`\b(ghp|gho|ghu|ghs|ghr)_[A-Za-z0-9]{36,}\b|\bgithub_pat_[A-Za-z0-9_]{22,}\b`)
	awsAccessKeyRe = regexp.MustCompile(`\b(AKIA|ASIA)[0-9A-Z]{16}\b`)
	anthropicKeyRe = regexp.MustCompile(`\bsk-ant-[A-Za-z0-9-]{20,}\b`)
	openaiKeyRe    = regexp.MustCompile(`\bsk-[A-Za-z0-9_-]{20,}\b`)
	slackTokenRe   = regexp.MustCompile(`\bxox[baprs]-[A-Za-z0-9-]{10,}\b`)
	jwtRe          = regexp.MustCompile(`\beyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\b`)
	envFileLineRe  = regexp.MustCompile(`^[A-Z0-9_]{2,}=.{8,}`)
)

// rules holds every non-private-key, non-env-file regex rule in
// evaluation order. anthropic-key MUST precede openai-key: RE2 (Go's
// regexp engine) has no lookahead/lookbehind, so "don't match openai-key
// right after an anthropic-key match" cannot be expressed inside the
// regex itself. Instead ScanPatch evaluates anthropic-key first on each
// line, records its match byte-ranges, then discards any openai-key
// match whose range overlaps one of those ranges. Reordering this slice
// breaks that suppression.
var rules = []rule{
	{id: RuleGitHubToken, re: githubTokenRe},
	{id: RuleAWSAccessKey, re: awsAccessKeyRe},
	{id: RuleAnthropicKey, re: anthropicKeyRe},
	{id: RuleOpenAIKey, re: openaiKeyRe},
	{id: RuleSlackToken, re: slackTokenRe},
	{id: RuleJWT, re: jwtRe},
}

// envExcludedValuePrefixes lists value prefixes that mean a .env-style
// assignment is a placeholder, not a real secret, and should not be
// reported.
var envExcludedValuePrefixes = []string{
	"changeme",
	"example",
	"dummy",
	"xxx",
	"<",
	"$",
}

// Finding is one detected secret-like occurrence. It never carries the
// raw matched text — only Masked, produced by Mask — so a Finding can be
// logged, stored, or displayed without itself becoming a leak.
type Finding struct {
	RuleID string
	Path   string
	Line   int
	Masked string
}

// ScanPatch scans the raw bytes of a unified diff patch line by line and
// returns every secret-like match found, sorted by (Path, Line)
// ascending. It tracks the "current file" from "+++ b/<path>" header
// lines; findings on subsequent lines are attributed to that file until
// the next "+++ b/" header is seen. Quoted paths (git's C-style quoting
// for paths containing special characters) are kept as-is — this
// package does not decode quoting; that is a display-layer concern.
//
// ScanPatch never returns the raw matched text; every Finding.Masked
// value has already been passed through Mask.
func ScanPatch(raw []byte) []Finding {
	var findings []Finding
	currentPath := ""

	scanner := bufio.NewReader(bytes.NewReader(raw))
	lineNo := 0
	for {
		// ReadString returns a non-nil err on EOF (and on any read
		// error, though bytes.Reader never produces one other than
		// EOF). Even on error, lineBytes may hold a final line that
		// had no trailing '\n' — that data must still be processed
		// before the loop exits, which is why both branches below
		// process the line first and only then check err to decide
		// whether to break.
		lineBytes, err := scanner.ReadString('\n')
		if len(lineBytes) == 0 && err != nil {
			break
		}
		lineNo++
		line := strings.TrimRight(lineBytes, "\r\n")

		if p, ok := parseNewFileHeader(line); ok {
			currentPath = p
			if err != nil {
				break
			}
			continue
		}

		findings = append(findings, scanLine(line, currentPath, lineNo)...)

		if err != nil {
			break
		}
	}

	sort.Slice(findings, func(i, j int) bool {
		if findings[i].Path != findings[j].Path {
			return findings[i].Path < findings[j].Path
		}
		return findings[i].Line < findings[j].Line
	})
	return findings
}

// parseNewFileHeader reports whether line is a unified diff "+++ b/..."
// or "+++ /dev/null" header and, if so, returns the path portion exactly
// as it appears after "+++ b/" (no unquoting). "+++ /dev/null" occurs
// when the new side of the file is absent (the file was deleted), and
// in that case the correct current path comes from the paired
// "--- a/..." header instead, which this function also recognizes so
// ScanPatch can keep attributing findings to a deleted ".env" file
// instead of losing currentPath at deletion.
func parseNewFileHeader(line string) (string, bool) {
	const newPrefix = "+++ b/"
	if strings.HasPrefix(line, newPrefix) {
		return strings.TrimPrefix(line, newPrefix), true
	}
	const oldPrefix = "--- a/"
	if strings.HasPrefix(line, oldPrefix) {
		return strings.TrimPrefix(line, oldPrefix), true
	}
	return "", false
}

// stripDiffMarker removes a leading unified-diff marker character
// (' ', '+', or '-') from a hunk body line before it is matched against
// content-based rules such as envFileLineRe. Header lines (parsed by
// parseNewFileHeader before scanLine is reached) never pass through
// here, so the marker is always exactly one of those three characters
// or absent (e.g. the "\ No newline at end of file" marker line, which
// is left untouched and will simply fail to match any rule).
func stripDiffMarker(line string) string {
	if line == "" {
		return line
	}
	switch line[0] {
	case ' ', '+', '-':
		return line[1:]
	default:
		return line
	}
}

// scanLine runs every applicable rule against a single patch line and
// returns the findings produced, already masked.
func scanLine(line, currentPath string, lineNo int) []Finding {
	var out []Finding

	if strings.Contains(line, privateKeyBeginMarker) && strings.Contains(line, privateKeyEndMarker) {
		out = append(out, Finding{
			RuleID: RulePrivateKey,
			Path:   currentPath,
			Line:   lineNo,
			Masked: Mask(line),
		})
	}

	var anthropicRanges [][2]int
	for _, rl := range rules {
		matches := rl.re.FindAllStringIndex(line, -1)
		for _, m := range matches {
			if rl.id == RuleOpenAIKey && overlapsAny(m, anthropicRanges) {
				continue
			}
			out = append(out, Finding{
				RuleID: rl.id,
				Path:   currentPath,
				Line:   lineNo,
				Masked: Mask(line[m[0]:m[1]]),
			})
			if rl.id == RuleAnthropicKey {
				anthropicRanges = append(anthropicRanges, [2]int{m[0], m[1]})
			}
		}
	}

	if isEnvFile(currentPath) {
		// envFileLineRe expects a bare "KEY=value" line. Hunk body lines
		// carry a leading '+'/'-'/' ' diff marker that must be stripped
		// first, or added/removed .env assignments never match.
		body := stripDiffMarker(line)
		if envFileLineRe.MatchString(body) && !isExcludedEnvValue(body) {
			out = append(out, Finding{
				RuleID: RuleEnvFile,
				Path:   currentPath,
				Line:   lineNo,
				Masked: Mask(body),
			})
		}
	}

	return out
}

// overlapsAny reports whether byte range m overlaps any range in ranges.
func overlapsAny(m [2]int, ranges [][2]int) bool {
	for _, r := range ranges {
		if m[0] < r[1] && r[0] < m[1] {
			return true
		}
	}
	return false
}

// isEnvFile reports whether p's basename is exactly ".env" or matches
// the ".env.<suffix>" shape (e.g. ".env.local", ".env.production").
func isEnvFile(p string) bool {
	base := path.Base(p)
	if base == ".env" {
		return true
	}
	return strings.HasPrefix(base, ".env.")
}

// isExcludedEnvValue reports whether an env-file assignment line's value
// portion (after the first "=") looks like a placeholder rather than a
// real secret.
func isExcludedEnvValue(line string) bool {
	eq := strings.IndexByte(line, '=')
	if eq < 0 {
		return false
	}
	value := line[eq+1:]
	lowered := strings.ToLower(value)
	for _, prefix := range envExcludedValuePrefixes {
		if strings.HasPrefix(lowered, prefix) {
			return true
		}
	}
	return false
}

// Mask redacts s to a short, safe-to-display summary: the first four
// runes (not bytes — this stays correct for multi-byte input) followed
// by "…(" + the total rune count + " chars)". If s has fewer than four
// runes, all of them are used.
//
// Mask never returns any substring of s beyond its first four runes; the
// remainder is represented only as a count. This is the sole mechanism
// by which secret-like text may be referenced in a Finding, log line, or
// UI element.
func Mask(s string) string {
	runes := []rune(s)
	n := len(runes)
	head := n
	if head > 4 {
		head = 4
	}
	return fmt.Sprintf("%s…(%d chars)", string(runes[:head]), n)
}
```

### 4.4.5 パッケージ `perf`

#### 挙動仕様表

| 定数 | 値 | 意味 |
|---|---|---|
| `WarnBytes` | `1 << 20`（1 MiB） | このバイト数を超えると warn 相当 |
| `LargeBytes` | `10 << 20`（10 MiB） | このバイト数を超えると large 相当 |
| `MaxBytes` | `200 << 20`（200 MiB） | diffparse の `Options.MaxBytes` デフォルトと同値（基準書 §4.1）。`perf` パッケージ自体はこれを超過エラーにはしない（それは diffparse の責務）が、同一の上限値をここでも公開し、呼び出し側が一貫した値を参照できるようにする |
| `WarnFiles` | `100` | 変更ファイル数がこれを超えると warn 相当 |
| `LargeFiles` | `1000` | 変更ファイル数がこれを超えると large 相当 |
| `WarnLines` | `10_000` | 変更行数（追加+削除）がこれを超えると warn 相当 |
| `LargeLines` | `100_000` | 変更行数がこれを超えると large 相当 |

`Classify(sizeBytes, files, changedLines)` の判定規則: 3 つの軸（バイト数・ファイル数・変更行数）のうち**いずれか 1 つでも** large 閾値を超えていれば `"large"`。
large でなくても、いずれか 1 つでも warn 閾値を超えていれば `"warn"`。どの軸も warn 閾値を超えていなければ `"normal"`。
「超える」は厳密に `>`（境界値ちょうどは超過とみなさない）。

#### 参照実装

```go
// Package perf classifies the size of a captured diff so callers (the
// capture pipeline in Issue D, the Viewer in Issue F) can decide whether
// to warn the user or default to a collapsed, lazily-loaded display
// (architecture baseline R10). This package only classifies; it does not
// enforce any limit itself.
//
// This package is pure: no I/O, no dependency on other internal
// packages.
package perf

// SizeClass describes how large a captured diff is, on a three-step
// scale.
type SizeClass string

const (
	Normal SizeClass = "normal"
	Warn   SizeClass = "warn"
	Large  SizeClass = "large"
)

// Threshold constants. Values are fixed by the architecture baseline and
// must not be changed without updating that document first.
const (
	WarnBytes  int64 = 1 << 20
	LargeBytes int64 = 10 << 20
	MaxBytes   int64 = 200 << 20

	WarnFiles  = 100
	LargeFiles = 1000

	WarnLines  = 10_000
	LargeLines = 100_000
)

// Classify returns the SizeClass for a diff described by its total byte
// size, file count, and total changed line count (additions +
// deletions). Any single axis that exceeds the "large" threshold
// promotes the whole result to Large, even if the other two axes are
// small. Failing that, any single axis exceeding the "warn" threshold
// promotes the result to Warn. Otherwise the result is Normal.
//
// Comparisons are strict ("greater than"): a value exactly equal to a
// threshold does not, by itself, trigger that class.
func Classify(sizeBytes int64, files, changedLines int) SizeClass {
	if sizeBytes > LargeBytes || files > LargeFiles || changedLines > LargeLines {
		return Large
	}
	if sizeBytes > WarnBytes || files > WarnFiles || changedLines > WarnLines {
		return Warn
	}
	return Normal
}
```

---

### 処理フロー（ステップ列挙）

本 Issue が提供するのはライブラリであり、それ自体が呼び出される「フロー」を持たない。ここでは代表的な呼び出しシーケンスを示し、各関数がどの順序で使われることを想定しているかを明確にする（実装は呼び出し側の Issue が行う。本節は本 Issue の実装が満たすべき契約の確認のためのもの）。

1. **capture 時**（Issue D が呼ぶ）: `perf.Classify` → `secrets.ScanPatch` → （findings があれば block 判定は Issue D の責務）→ `session.Save`（Issue C）。
2. **session ロード時**（Issue C が呼ぶ）: `paths.ValidateSessionID` → schemaVersion 検査 → SHA-256 照合。本 Issue のパッケージからは `ValidateSessionID` のみが関与する。
3. **Viewer リクエスト時**（Issue F が呼ぶ）: `privacy.ValidateBindAddr`（起動時 1 回）→ 各リクエストで `paths.ValidateSessionID` → secret gate 判定（`GuardrailsMeta.SecretsBlocked` 参照、`secrets` パッケージの再呼び出しは不要）。
4. **export 時**（#7 が呼ぶ）: secret gate → `escape.RedactRepoPath` → `escape.MarkdownFence`。

本 Issue の実装はこれらの呼び出しパターンを前提に、副作用の無い純関数として動作すること。

### エラー処理（エラー種別 × メッセージ × exit code/HTTP status）

本パッケージはいずれも exit code や HTTP status を直接扱わない（それは呼び出し側 CLI/Viewer の責務）。ここでは各パッケージが返す `error` の種別と、呼び出し側が対応付けるべき想定コードを明示する。

| パッケージ | エラー変数/種別 | 発生条件 | 想定される呼び出し側の扱い |
|---|---|---|---|
| `paths` | `ErrInvalidSessionID` | `ValidateSessionID` が形式不一致を検出 | CLI: usage エラー（exit code 2）。Viewer: 400 相当（実際のマッピングは Issue F が定義） |
| `paths` | `ErrUnsafePathElement` | `SafeJoin` が NUL/バックスラッシュ含有、または root 脱出を検出 | 呼び出し元の内部エラーとして扱う。ユーザー入力に起因する場合は Issue F/D 側で 400 相当に変換 |
| `privacy` | `ErrNonLocalBindNotAllowed` | `ValidateBindAddr` が非ローカルアドレスかつ `allowNonLocal=false` を検出 | CLI: usage エラー（exit code 2）。`sentinel serve` 起動を中断するメッセージに使う |
| `escape` | エラーを返さない | `RedactRepoPath` は失敗時に `"<external>"` を返すのみで、error を返さない設計（呼び出し側での握り潰し忘れを防ぐため） | — |
| `secrets` | エラーを返さない | `ScanPatch` は `[]Finding`（空スライス可）を返すのみ。secret 検出そのものは「異常」ではなく「情報」であり、block 判定は Issue D/呼び出し側の責務 | 呼び出し側が `len(findings) > 0` を見て block・exit code 3（基準書 §1）を決定する |
| `perf` | エラーを返さない | `Classify` は常に `SizeClass` を返す（分類に失敗するケースが存在しない） | — |

いずれのエラーも `fmt.Errorf("%w: ...")` で sentinel error 変数を wrap しているため、呼び出し側は `errors.Is` で判定できる。

### セキュリティ要件（共通 R 参照 + この Issue 固有）

| 要件 | 適用箇所 | 実装での担保方法 |
|---|---|---|
| R7（パス・ID 検証） | `paths.ValidateSessionID`, `paths.SafeJoin` | 本 Issue の中核。すべての境界がこれらを最初に呼ぶ前提で設計する |
| R8（untrusted テキストのエスケープ） | `escape.HTML` | `html.EscapeString` を単一の呼び出し規約に集約し grep 可能にする |
| R9（secret block） | `secrets.ScanPatch`, `secrets.Mask` | findings に生値を絶対に含めない。`Mask` を経由しない文字列を `Finding.Masked` に代入するコードを書かない |
| R5（no telemetry / 外部は opt-in） | `privacy.Policy`, `privacy.Default` | ゼロ値安全設計。`net/http.Client` を import しない |
| R6（localhost bind） | `privacy.ValidateBindAddr` | 許可リストの完全一致判定のみ。DNS 解決や prefix match を行わない |
| Issue 固有: RE2 の lookahead 制約対応 | `secrets` の anthropic/openai 順序制御 | 上述のアルゴリズム。ルール順序の変更を禁止する GoDoc コメントで明示 |
| Issue 固有: 純粋層違反の防止 | 5 パッケージ全体 | どの `.go` ファイルも `internal/` 配下の他パッケージを import しない。CI の lint（Issue A 提供）でこれを検証することが望ましいが、本 Issue の実装自体が import 文レベルで守る |

## 実装手順（番号付き。ファイル単位で「何を作り、何をテストするか」）

1. **`internal/guardrails/escape/escape.go`** を作成し、`HTML`, `MarkdownFence`, `RedactRepoPath` を上記参照実装のとおり実装する。
   `internal/guardrails/escape/escape_test.go` で、下記テスト計画の escape 表に列挙する全ケースを table-driven test として実装する。
2. **`internal/guardrails/paths/paths.go`** を作成し、`ValidateSessionID`, `SafeJoin` を実装する。
   `internal/guardrails/paths/paths_test.go` で、下記テスト計画の paths 攻撃ケース 25 件以上を含む table-driven test を実装する。
   `internal/guardrails/paths/fuzz_test.go` で `FuzzValidateSessionID` と `FuzzSafeJoin` を実装し、下記の seed corpus を `f.Add(...)` で登録する。
3. **`internal/guardrails/privacy/privacy.go`** を作成し、`Policy`, `Default`, `ValidateBindAddr` を実装する。
   `internal/guardrails/privacy/privacy_test.go` で bind 許可・拒否ケースを実装する。
4. **`internal/guardrails/secrets/secrets.go`** を作成し、8 ルール・`ScanPatch`・`Mask` を上記参照実装のとおり実装する。
   `internal/guardrails/secrets/secrets_test.go` で各ルールの正例・負例、anthropic/openai 抑止、ファイル追跡、`.env` 限定ロジックを table-driven test として実装する。
   `internal/guardrails/secrets/bench_test.go` で `BenchmarkScanPatch10MiB` を実装し、10 MiB 合成 patch に対する実行時間を計測するテストを用意する（下記「性能基準」節参照）。
5. **`internal/guardrails/perf/perf.go`** を作成し、定数と `Classify` を実装する。
   `internal/guardrails/perf/perf_test.go` で境界値テスト（閾値ちょうど・閾値±1）を実装する。
6. 全パッケージについて `gofmt -l .` が差分ゼロであることを確認する。
7. `go vet ./internal/guardrails/...` と `golangci-lint run ./internal/guardrails/...`（Issue A 提供の設定）がエラーゼロであることを確認する。
8. `go test -race -cover ./internal/guardrails/...` を実行し、全パスかつ各パッケージ line coverage 80% 以上を確認する。
9. `go test -run=NONE -bench=BenchmarkScanPatch10MiB -benchtime=1x ./internal/guardrails/secrets/...` を実行し、2 秒未満であることを確認する。

## テスト計画（必須テストケース表: テスト名 / 入力 / 期待結果。攻撃ケースを含む）

### `paths.ValidateSessionID` / `paths.SafeJoin` 攻撃ケース（25 件以上）

`SafeJoin` を対象とするケースはすべて `root` に `t.TempDir()` が返す絶対パスを使う（本番相当の使われ方に合わせるため）。下表の `elem` 列は `root` に続けて渡す可変長引数を示す。

| # | テスト名 | 入力 | 対象関数 | 期待結果 |
|---|---|---|---|---|
| 1 | valid_ok | `"20260702T091500Z-a1b2c3"` | `ValidateSessionID` | `nil`（正常系。攻撃ケースの比較対象として含める） |
| 2 | dotdot_relative | `elem="../x"` | `SafeJoin` | error |
| 3 | dotdot_url_encoded | `elem="..%2Fx"` | `SafeJoin` | 許可（`%2F` はスラッシュへデコードされない生文字列。`SafeJoin` は URL デコード済み文字列を受け取る前提で確定済み。デコード責務は HTTP ハンドラ側〔Issue F〕が `SafeJoin` を呼ぶ前に済ませる。`%`, `2`, `F` は通常のファイル名文字として扱われる） |
| 4 | dotdot_percent_literal | `elem="%2e%2e/x"` | `SafeJoin` | 許可（`%2e%2e` も同様にデコードされない生文字列。ケース 3 と同じ理由） |
| 5 | absolute_path_element | `elem="/etc/passwd"` | `SafeJoin` | error |
| 6 | nested_traverse | `elem="a/../../b"` | `SafeJoin` | error |
| 7 | nul_byte | `elem="a\x00b"` | `SafeJoin` | error |
| 8 | backslash | `elem="a\\b"` | `SafeJoin` | error |
| 9 | empty_element | `elem=""` | `SafeJoin` | 許可（root 自体を指す。error にはしない） |
| 10 | id_len_22_missing_char | `"20260702T091500Z-a1b2c"` (22 文字) | `ValidateSessionID` | error |
| 11 | id_len_24_extra_char | `"20260702T091500Z-a1b2c3x"` (24 文字) | `ValidateSessionID` | error |
| 12 | id_uppercase_hex | `"20260702T091500Z-A1B2C3"` | `ValidateSessionID` | error（hex は小文字限定） |
| 13 | id_out_of_range_hour | `"20260702T991500Z-a1b2c3"` | `ValidateSessionID` | 許可（`nil`）。`ValidateSessionID` は桁数と文字種のみを検証し、時刻としての実在性〔99 時が存在しないこと等〕は検証しない契約である。テストコードにこの理由を明記し、「攻撃ケースに見えるが仕様上は正常系」であることを示すこと |
| 14 | id_missing_T | `"20260702091500Z-a1b2c3"` | `ValidateSessionID` | error |
| 15 | id_missing_Z | `"20260702T091500-a1b2c3"` | `ValidateSessionID` | error |
| 16 | id_missing_hyphen | `"20260702T091500Za1b2c3"` | `ValidateSessionID` | error |
| 17 | id_empty | `""` | `ValidateSessionID` | error |
| 18 | id_path_traversal | `"../../../etc/passwd"` | `ValidateSessionID` | error |
| 19 | id_null_byte | `"20260702T091500Z-a1b2c3\x00"` | `ValidateSessionID` | error（長さ超過にもなる） |
| 20 | id_sql_like | `"20260702T091500Z-a1b2c3' OR '1'='1"` | `ValidateSessionID` | error |
| 21 | id_script_tag | `"<script>alert(1)</script>"` | `ValidateSessionID` | error |
| 22 | id_unicode_lookalike | `"２０２６０７０２T091500Z-a1b2c3"`（全角数字） | `ValidateSessionID` | error |
| 23 | join_root_itself | `elem=(none)` | `SafeJoin` | root 自身を返す。error なし |
| 24 | join_multiple_elems_ok | `elem=("sessions", "20260702T091500Z-a1b2c3")` | `SafeJoin` | root 配下の結合パスを返す。error なし |
| 25 | join_dotdot_in_second_elem | `elem=("sessions", "../../etc/passwd")` | `SafeJoin` | error |
| 26 | join_windows_drive_style | `elem="C:\\Windows"` | `SafeJoin` | error（バックスラッシュ含有で拒否） |
| 27 | join_home_tilde | `elem="~/secrets"` | `SafeJoin` | 許可（`~` はシェル展開されない生文字列であり、`filepath` パッケージは特別扱いしないため通常のファイル名として root 配下に許可されるのが正しい挙動。シェル展開を signal しない前提を明記） |
| 28 | join_single_dot | `elem="."` | `SafeJoin` | root 自身を指す。許可 |
| 29 | join_double_dot_alone | `elem=".."` | `SafeJoin` | error |
| 30 | join_trailing_slash | `elem="sub/"` | `SafeJoin` | 許可（`filepath.Clean` が trailing slash を正規化） |

**攻撃ケース総数**: 上表で `SafeJoin` を対象とするもの（#2〜#9, #23〜#30）と `ValidateSessionID` を対象とするもの（#1, #10〜#22）を合わせて 30 ケース。基準書要求の「25 ケース以上」を満たす。実装者は上表をそのまま `paths_test.go` の table-driven test に落とし込むこと。ケース #3, #4, #13, #27 のように「一見攻撃に見えるが実際は許可が正しい」ケースは、テストコード中のコメントで理由を明記すること（境界の意味論を誤解して実装を壊さないため）。

### `FuzzValidateSessionID` / `FuzzSafeJoin` の seed corpus

| Fuzz 関数 | seed 値 | 目的 |
|---|---|---|
| `FuzzValidateSessionID` | `"20260702T091500Z-a1b2c3"` | 正常系の起点 |
| `FuzzValidateSessionID` | `""` | 空文字 |
| `FuzzValidateSessionID` | `"../../../etc/passwd"` | パストラバーサル文字列 |
| `FuzzValidateSessionID` | `"20260702T091500Z-a1b2c3\x00"` | NUL 混入 |
| `FuzzValidateSessionID` | `strings.Repeat("a", 10000)` | 極端に長い入力（性能・panic 無しの確認） |
| `FuzzSafeJoin` | `"a", "b"` | 正常系の起点（root="a", elem="b"） |
| `FuzzSafeJoin` | `"a", "../b"` | 単純な脱出 |
| `FuzzSafeJoin` | `"a", "b/../../c"` | ネストした脱出 |
| `FuzzSafeJoin` | `"a", "b\x00c"` | NUL 混入 |
| `FuzzSafeJoin` | `"a", "b\\c"` | バックスラッシュ混入 |

fuzz 関数は `go test -fuzz` で手動/nightly 実行する前提（基準書 §7）であり、CI の通常テストには含めない。ただし `f.Add(...)` によるシードは `go test ./...` の通常実行時にも回帰テストとして実行されるため、`_test.go` へのコミットは必須。

参照実装（`fuzz_test.go` の骨格）:

```go
package paths_test

import (
	"strings"
	"testing"

	"github.com/Saber5656/Sentinel/internal/guardrails/paths"
)

func FuzzValidateSessionID(f *testing.F) {
	f.Add("20260702T091500Z-a1b2c3")
	f.Add("")
	f.Add("../../../etc/passwd")
	f.Add("20260702T091500Z-a1b2c3\x00")
	f.Add(strings.Repeat("a", 10000))

	f.Fuzz(func(t *testing.T, id string) {
		// Must never panic. Error is a valid, expected outcome for
		// almost all fuzzed input.
		_ = paths.ValidateSessionID(id)
	})
}

func FuzzSafeJoin(f *testing.F) {
	f.Add("a", "b")
	f.Add("a", "../b")
	f.Add("a", "b/../../c")
	f.Add("a", "b\x00c")
	f.Add("a", "b\\c")

	f.Fuzz(func(t *testing.T, root, elem string) {
		got, err := paths.SafeJoin(root, elem)
		if err != nil {
			return
		}
		// Invariant: whenever SafeJoin succeeds, the result must not
		// contain the literal ".." path segment sequence that would
		// indicate an escape slipped through.
		if strings.Contains(got, "..") {
			t.Fatalf("SafeJoin(%q, %q) = %q contains \"..\" despite nil error", root, elem, got)
		}
	})
}
```

### `secrets` テスト計画

全テストは `ScanPatch(raw []byte)` を経由させる（`scanLine`/`parseNewFileHeader` を直接呼ばない）。
「ファイル `.env` の行 `"KEY=value"`」という記述は、実際には次の形の合成 patch を入力として構築することを意味する
（`+`/`-`/` ` の diff マーカーを必ず含める。マーカーを含めない bare 文字列を直接 `ScanPatch` に渡すテストは、
T1（マーカー未除去）バグを再現できず無意味なので禁止）:

```text
--- a/.env
+++ b/.env
@@ -1,1 +1,1 @@
+KEY=value
```

| # | テスト名 | ルール | 入力（構築方法に注意。下記「テストフィクスチャ規則」参照） | 期待結果 |
|---|---|---|---|---|
| 1 | private_key_positive | `private-key` | `"-----BEGIN RSA PRIVATE KEY-----"` を含む行 | Finding 1 件、RuleID=`private-key` |
| 2 | private_key_negative_begin_only | `private-key` | `"-----BEGIN CERTIFICATE-----"` のみ（END PRIVATE KEY マーカー無し） | Finding 0 件 |
| 3 | github_token_ghp_positive | `github-token` | `"ghp_"` + 36 文字の英数字（文字列連結で構築） | Finding 1 件 |
| 4 | github_token_pat_positive | `github-token` | `"github_pat_"` + 22 文字の英数字/アンダースコア | Finding 1 件 |
| 5 | github_token_negative_short | `github-token` | `"ghp_"` + 10 文字のみ（36 未満） | Finding 0 件 |
| 6 | aws_key_positive | `aws-access-key` | `"AKIA"` + 16 文字の大文字英数字 | Finding 1 件 |
| 7 | aws_key_negative_lowercase | `aws-access-key` | `"akia"` + 16 文字（小文字プレフィックス） | Finding 0 件 |
| 8 | anthropic_key_positive | `anthropic-key` | `"sk-ant-"` + 20 文字以上の英数字/ハイフン | Finding 1 件、RuleID=`anthropic-key` |
| 9 | openai_key_positive_standalone | `openai-key` | `"sk-"` + 25 文字（`sk-ant-` を含まない） | Finding 1 件、RuleID=`openai-key` |
| 10 | anthropic_suppresses_openai_same_line | 両方 | 同一行に `"sk-ant-"` + 24 文字のみ（`sk-ant-...` 全体が単一マッチ） | Finding は `anthropic-key` の 1 件のみ。`openai-key` の重複 Finding が発生しない |
| 11 | anthropic_and_independent_openai_same_line | 両方 | 同一行に `"sk-ant-" + 24文字` と、スペースで区切られた別の `"sk-" + 25文字`（`ant-` を含まない）が両方存在 | Finding 2 件（`anthropic-key` 1 件 + `openai-key` 1 件）。独立した openai-key マッチは抑止されない |
| 12 | slack_token_positive | `slack-token` | `"xoxb-"` + 10 文字以上の英数字/ハイフン | Finding 1 件 |
| 13 | slack_token_negative_bad_type_char | `slack-token` | `"xoxz-"` + 10 文字（`z` は許可された種別文字 `baprs` に無い） | Finding 0 件 |
| 14 | jwt_positive | `jwt` | `"eyJ"` + 10 文字 + `"."` + 10 文字 + `"."` + 10 文字（3 セグメント構造） | Finding 1 件 |
| 15 | jwt_negative_two_segments | `jwt` | `"eyJ"` + 10 文字 + `"."` + 10 文字（2 セグメントのみ） | Finding 0 件 |
| 16 | env_file_positive | `env-file` | `.env` の追加行 `+API_KEY=abcdefgh12345`（`+` マーカー付き） | Finding 1 件、RuleID=`env-file`。マーカーを剥がした `API_KEY=abcdefgh12345` が `Masked` の元テキストになる（T1 回帰テスト） |
| 17 | env_file_positive_suffix | `env-file` | `.env.production` の追加行 `+DB_PASSWORD=supersecret1` | Finding 1 件 |
| 18 | env_file_negative_changeme | `env-file` | `.env` の追加行 `+SECRET=changeme_please` | Finding 0 件（除外語） |
| 19 | env_file_negative_example | `env-file` | `.env` の追加行 `+TOKEN=example_value_here` | Finding 0 件 |
| 20 | env_file_negative_dollar | `env-file` | `.env` の追加行 `+PATH=$HOME/bin` | Finding 0 件（`$` 始まり除外） |
| 21 | env_file_negative_wrong_file | `env-file` | `config.json` の追加行 `+API_KEY=abcdefgh12345` | Finding 0 件（`.env` 系ファイルでない） |
| 22 | env_file_negative_short_value | `env-file` | `.env` の追加行 `+X=short`（値が 8 文字未満） | Finding 0 件 |
| 22b | env_file_positive_context_line | `env-file` | `.env` の**変更されていない**行（マーカー ` `（半角スペース）+ `API_KEY=abcdefgh12345`） | Finding 1 件（context 行も検出対象。`+`/`-`/` ` いずれのマーカーでもマッチすることを確認） |
| 22c | env_file_positive_deleted_file | `env-file` | 削除ファイル `.env` の patch（`--- a/.env` → `+++ /dev/null` → 削除行 `-DB_PASSWORD=supersecret1`） | Finding 1 件、`Path` が空文字ではなく `.env` になっている（T2 回帰テスト。`+++ /dev/null` で `currentPath` が失われないことを確認） |
| 23 | path_tracking_multi_file | 任意 | `+++ b/a.env` の後に secret 行、続いて `+++ b/b.txt` の後に別の secret 行 | 各 Finding の `Path` がそれぞれ `a.env` / `b.txt` に正しく割り当てられる |
| 24 | path_tracking_quoted | 任意 | `+++ b/"a b.txt"`（クオート形式） のヘッダ | `Finding.Path` は `"a b.txt"`（クオート含む生文字列）としてそのまま保持される（デコードしない） |
| 25 | findings_sorted | 複数ファイル・複数行 | 複数ファイルにまたがる複数 Finding をあえて非順序で生成させる入力 | 返り値が `(Path, Line)` 昇順にソートされている |
| 26 | mask_ascii | — | `Mask("sk-ant-abcdefg")` | `"sk-a…(14 chars)"` |
| 27 | mask_short_input | — | `Mask("ab")` | `"ab…(2 chars)"`（4 文字未満はあるだけ使う） |
| 28 | mask_multibyte | — | `Mask("秘密トークンabcdef")` | `"秘密トー…(12 chars)"`。先頭 4 ルーン（`"秘密トー"`）+ 総ルーン数 12（バイト数ではなくルーン数で計算され、マルチバイト文字境界で文字化けしない） |
| 29 | mask_empty | — | `Mask("")` | `"…(0 chars)"` |
| 30 | scanpatch_no_findings | — | secret を含まない通常の diff | 空スライス（`nil` または `len==0`） |

### `secrets` テストフィクスチャ規則（公開リポジトリ向け・禁止事項として厳守）

secret らしきテスト値をソースコードにリテラルの完成形で書いてはならない。理由は 2 点ある。

1. GitHub の push protection / secret scanning が、テストコードであっても「本物の secret らしき文字列」をコミット時にブロックし得る。
2. 開発者がテストコードから値をコピー＆ペーストして別の場所で誤って使う、または将来 grep で「本物の漏洩」と誤認される事故を防ぐ。

そのため、テストコード内の secret らしき値は**必ず文字列連結（またはそれに準ずる非リテラル構築）で組み立てる**こと。

```go
// 禁止: 完成形のトークンらしき文字列をそのままソースに書く
badExample := "ghp_0123456789012345678901234567890123456"

// 必須: 文字列連結で構築する
goodExample := "ghp_" + strings.Repeat("0123456789", 4)[:36]

// anthropic-key の例
anthropicLike := "sk-ant-" + strings.Repeat("a1B2", 6) // 24文字の英数字部

// aws-access-key の例
awsLike := "AKIA" + strings.Repeat("Q", 16)

// private key の例（マーカー文字列自体は秘密ではないため連結は必須ではないが、
// 一貫性のため本文サンプル行も含めて連結で組み立ててよい）
pemLike := "-----BEGIN " + "RSA PRIVATE KEY" + "-----"
```

この規則は `secrets_test.go` と `bench_test.go` の**すべて**のテストデータ生成箇所に適用する。golden ファイル（`testdata/*.patch`）を使う場合も同様に、ファイル内に完成形の secret らしき文字列を直接書かず、テストコード側で `.env` の値部分などを実行時に連結生成してから一時ファイル/バイト列として渡す方式にする。

### `escape` テスト計画

| # | テスト名 | 対象関数 | 入力 | 期待結果 |
|---|---|---|---|---|
| 1 | html_basic_tags | `HTML` | `"<script>alert(1)</script>"` | `&lt;script&gt;alert(1)&lt;/script&gt;` |
| 2 | html_ampersand | `HTML` | `"a & b"` | `"a &amp; b"` |
| 3 | html_quotes | `HTML` | `` `a "b" 'c'` `` | ダブル・シングルクオートともにエンティティ化される |
| 4 | html_empty | `HTML` | `""` | `""` |
| 5 | fence_no_backticks | `MarkdownFence` | `"plain text"` | `` "```" ``（3 backtick） |
| 6 | fence_single_backtick_in_content | `MarkdownFence` | `` "some `code` here" `` | `` "```" ``（最長連続1+1=2だが最低3が優先） |
| 7 | fence_triple_backtick_collision | `MarkdownFence` | `` "```already fenced```" `` | `` "````" ``（4 backtick。3連続+1） |
| 8 | fence_long_run | `MarkdownFence` | 6 連続バッククォートを含む文字列 | 7 backtick |
| 9 | fence_empty_content | `MarkdownFence` | `""` | `` "```" ``（最低3が適用） |
| 10 | redact_inside_repo | `RedactRepoPath` | repo 配下の絶対パス、repoRoot | repo 相対パス（`filepath.ToSlash` 済み） |
| 11 | redact_outside_repo | `RedactRepoPath` | repoRoot と無関係な絶対パス | `"<external>"` |
| 12 | redact_dotdot_escape | `RedactRepoPath` | `repoRoot + "/../outside/file"` | `"<external>"`（`filepath.IsLocal` が `..` 込みの rel を拒否） |
| 13 | redact_empty_inputs | `RedactRepoPath` | `p=""` または `repoRoot=""` | `"<external>"` |
| 14 | redact_root_itself | `RedactRepoPath` | `p == repoRoot` | `"."`（repo ルート自身を指す相対パス） |

### `privacy` テスト計画

| # | テスト名 | 対象関数 | 入力 | 期待結果 |
|---|---|---|---|---|
| 1 | bind_localhost_ipv4 | `ValidateBindAddr` | `host="127.0.0.1", allowNonLocal=false` | `nil` |
| 2 | bind_localhost_ipv6 | `ValidateBindAddr` | `host="::1", allowNonLocal=false` | `nil` |
| 3 | bind_localhost_name | `ValidateBindAddr` | `host="localhost", allowNonLocal=false` | `nil` |
| 4 | bind_nonlocal_denied | `ValidateBindAddr` | `host="0.0.0.0", allowNonLocal=false` | error |
| 5 | bind_nonlocal_allowed | `ValidateBindAddr` | `host="0.0.0.0", allowNonLocal=true` | `nil` |
| 6 | bind_lan_ip_denied | `ValidateBindAddr` | `host="192.168.1.10", allowNonLocal=false` | error |
| 7 | bind_lan_ip_allowed | `ValidateBindAddr` | `host="192.168.1.10", allowNonLocal=true` | `nil` |
| 8 | bind_case_sensitive | `ValidateBindAddr` | `host="Localhost", allowNonLocal=false` | error（完全一致のみ。大文字小文字を区別する） |
| 9 | bind_empty_host | `ValidateBindAddr` | `host="", allowNonLocal=false` | error |
| 10 | policy_zero_value | `Policy{}` | — | `AllowExternal == false` |
| 11 | policy_default | `Default()` | — | `Policy{AllowExternal: false}` と等しい |

### `perf` テスト計画（境界値: 閾値ちょうど・±1 を必須で含む）

| # | テスト名 | 入力 (sizeBytes, files, changedLines) | 期待結果 |
|---|---|---|---|
| 1 | normal_all_zero | (0, 0, 0) | `Normal` |
| 2 | bytes_warn_boundary_exact | (`WarnBytes`, 0, 0) | `Normal`（ちょうど閾値は超過とみなさない） |
| 3 | bytes_warn_boundary_plus1 | (`WarnBytes+1`, 0, 0) | `Warn` |
| 4 | bytes_large_boundary_exact | (`LargeBytes`, 0, 0) | `Warn`（ちょうどは大きい方の超過にならない） |
| 5 | bytes_large_boundary_plus1 | (`LargeBytes+1`, 0, 0) | `Large` |
| 6 | files_warn_boundary_exact | (0, `WarnFiles`, 0) | `Normal` |
| 7 | files_warn_boundary_plus1 | (0, `WarnFiles+1`, 0) | `Warn` |
| 8 | files_large_boundary_exact | (0, `LargeFiles`, 0) | `Warn` |
| 9 | files_large_boundary_plus1 | (0, `LargeFiles+1`, 0) | `Large` |
| 10 | lines_warn_boundary_exact | (0, 0, `WarnLines`) | `Normal` |
| 11 | lines_warn_boundary_plus1 | (0, 0, `WarnLines+1`) | `Warn` |
| 12 | lines_large_boundary_exact | (0, 0, `LargeLines`) | `Warn` |
| 13 | lines_large_boundary_plus1 | (0, 0, `LargeLines+1`) | `Large` |
| 14 | mixed_one_axis_large_others_normal | (`LargeBytes+1`, 1, 1) | `Large`（1軸だけでも昇格） |
| 15 | negative_bytes_defensive | (-1, 0, 0) | `Normal`（負値は想定外だが panic しないことを確認する防御的テスト） |

## 性能基準（10MiB 合成 patch に対する `ScanPatch` が 2 秒未満）

`bench_test.go` に次の内容のベンチマークテストを実装する。合成 patch は「secret を含まない通常のコード変更行」を繰り返して 10 MiB に到達させたものを基本とし、
数十件の secret らしき行（前述のフィクスチャ規則に従い文字列連結で構築）を散りばめたものを使う。これは「secret が無ければ速いが、あると遅い」というワーストケース回避のズルを防ぐため。

```go
package secrets_test

import (
	"bytes"
	"strings"
	"testing"

	"github.com/Saber5656/Sentinel/internal/guardrails/secrets"
)

// buildSyntheticPatch10MiB constructs a deterministic ~10MiB unified diff
// patch containing a mix of ordinary changed lines and a scattering of
// secret-like lines (built via string concatenation per the test
// fixture rule — see the Issue E design document's "テストフィクスチャ規則").
func buildSyntheticPatch10MiB(tb testing.TB) []byte {
	tb.Helper()
	var buf bytes.Buffer
	buf.WriteString("+++ b/synthetic/large_file.go\n")

	ghpLike := "ghp_" + strings.Repeat("0123456789", 4)[:36]
	awsLike := "AKIA" + strings.Repeat("Q", 16)

	ordinaryLine := "+    result := compute(a, b, c) // ordinary changed line for benchmark padding\n"
	secretLine1 := "+    token := \"" + ghpLike + "\"\n"
	secretLine2 := "+    key := \"" + awsLike + "\"\n"

	const target = 10 << 20 // 10 MiB
	i := 0
	for buf.Len() < target {
		buf.WriteString(ordinaryLine)
		i++
		if i%5000 == 0 {
			buf.WriteString(secretLine1)
		}
		if i%7000 == 0 {
			buf.WriteString(secretLine2)
		}
	}
	return buf.Bytes()
}

func BenchmarkScanPatch10MiB(b *testing.B) {
	patch := buildSyntheticPatch10MiB(b)
	b.ResetTimer()
	for i := 0; i < b.N; i++ {
		_ = secrets.ScanPatch(patch)
	}
}

func TestScanPatch10MiBUnderTwoSeconds(t *testing.T) {
	if testing.Short() {
		t.Skip("skipping performance test in -short mode")
	}
	patch := buildSyntheticPatch10MiB(t)

	start := timeNow()
	_ = secrets.ScanPatch(patch)
	elapsed := timeSince(start)

	if elapsed.Seconds() >= 2.0 {
		t.Fatalf("ScanPatch on 10MiB patch took %s, want < 2s", elapsed)
	}
}
```

`timeNow` / `timeSince` は `time.Now()` / `time.Since()` を指す（本文の折り返し都合の仮名。実装時は `time` パッケージを直接 import し `time.Now()` / `time.Since(start)` と書くこと）。
`TestScanPatch10MiBUnderTwoSeconds` は通常の `go test` 実行にも含める（fuzz とは異なり、これは CI で毎回検証すべき性能ゲートである）。CI 環境の性能変動を考慮し、閾値は基準の「2 秒未満」をそのまま採用し緩めない。

## 受け入れ基準（Definition of Done）

- [ ] `internal/guardrails/{escape,paths,privacy,secrets,perf}` の 5 パッケージが基準書 §4.4 のシグネチャと完全に一致して実装されている
- [ ] 5 パッケージのいずれも他の `internal` パッケージを import していない（`go.mod` で定義される module 内の `internal/session`, `internal/gitio`, `internal/viewer` 等への依存が無い）
- [ ] `secrets` パッケージの 8 ルールが基準書の表と完全一致し、anthropic-key が openai-key より先に評価され、同一マッチ範囲で openai-key が抑止される
- [ ] `Finding.Masked` 以外の経路で secret の生値がテストコード外に露出しない（`Finding` 構造体に生値フィールドが存在しない）
- [ ] `perf.Classify` の閾値定数が基準書の値と完全一致する
- [ ] `gofmt -l .` の差分がゼロ
- [ ] `go vet ./internal/guardrails/...` がエラーゼロ
- [ ] `golangci-lint run ./internal/guardrails/...`（Issue A 提供設定）がエラーゼロ
- [ ] `go test -race -cover ./internal/guardrails/...` が全パスし、各パッケージの line coverage が 80% 以上
- [ ] `govulncheck ./internal/guardrails/...` が既知脆弱性ゼロ
- [ ] `paths` の攻撃ケーステーブル（30 ケース、基準の 25 以上を満たす）がすべて実装され、パスしている
- [ ] `FuzzValidateSessionID` と `FuzzSafeJoin` が seed corpus 付きで実装されている（CI では通常テストとしてのみ実行、fuzz モードは手動/nightly）
- [ ] `BenchmarkScanPatch10MiB` と `TestScanPatch10MiBUnderTwoSeconds` が実装され、10 MiB 合成 patch で 2 秒未満を満たす
- [ ] テストコード中の secret らしき値がすべて文字列連結（非リテラル）で構築されている（`git grep` でハードコードされたトークン様文字列パターンが無いことを目視確認する）
- [ ] 新規依存ゼロ（`go.mod` の変更なし。stdlib のみ使用）
- [ ] 本 Issue で追加した公開関数すべてに GoDoc コメントが付いている

## 検証コマンド

```bash
gofmt -l ./internal/guardrails/
go vet ./internal/guardrails/...
golangci-lint run ./internal/guardrails/...
go test -race -cover ./internal/guardrails/...
go test -race -covermode=atomic -coverprofile=/tmp/cover.out ./internal/guardrails/... && go tool cover -func=/tmp/cover.out
govulncheck ./internal/guardrails/...
go test -run=NONE -bench=BenchmarkScanPatch10MiB -benchtime=1x ./internal/guardrails/secrets/...
go test -run=TestScanPatch10MiBUnderTwoSeconds ./internal/guardrails/secrets/...
go test -fuzz=FuzzValidateSessionID -fuzztime=30s ./internal/guardrails/paths/...
go test -fuzz=FuzzSafeJoin -fuzztime=30s ./internal/guardrails/paths/...
```

## 禁止事項（共通リスト + Issue 固有）

### 共通（基準書 §5 より再掲。本 Issue にも適用される）

| 禁止 | 代替 |
|---|---|
| go.mod への依存追加 | stdlib のみ |
| `exec.Command("sh", "-c", …)` / 文字列結合コマンド | 本 Issue は `exec` を一切使わない |
| `bufio.Scanner` で diff/patch を読む | `bufio.Reader.ReadString('\n')`（`secrets.ScanPatch` で使用） |
| `math/rand` による ID・token 生成 | 本 Issue は ID 生成を行わない（`session.NewID` の責務）。`crypto/rand` が必要になった場合のみ使う |
| innerHTML 等 | 本 Issue は frontend コードを持たない |
| `http.FileServer(http.Dir(...))` | 本 Issue は HTTP サーバを持たない |
| 0644 での session 書き込み | 本 Issue はファイル書き込みを行わない |
| 検証なしで git 引数へユーザー入力 | 本 Issue は git を呼ばない |
| ローカル絶対パスの export 出力 | `RedactRepoPath` を必ず経由させる（本 Issue が提供する側） |
| `time.Now()` のローカル時刻保存 | 本 Issue はタイムスタンプを永続化しない |
| fmt.Sprintf での HTML/URL 組み立て | `escape.HTML` を経由する（本 Issue が提供する側） |

### Issue 固有

| 禁止 | 理由 |
|---|---|
| `secrets` ルールの評価順序を変更する（`anthropic-key` を `openai-key` より後にする等） | 抑止アルゴリズムが機能しなくなり、`sk-ant-...` が誤って `openai-key` としても二重検出される |
| `Finding` 構造体に生の secret 値を保持するフィールドを追加する | R9 違反。設計の前提を破壊する |
| `secrets_test.go` / `bench_test.go` に secret らしき値をリテラル完成形で書く | GitHub push protection の誤作動、コピペ事故のリスク（前述の禁止事項節を参照） |
| `filepath.HasPrefix` 文字列比較で `SafeJoin` の脱出判定を実装する | sibling ディレクトリ名衝突で脆弱性化する。必ず `filepath.IsLocal(filepath.Rel(...))` を使う |
| `paths`, `escape`, `privacy`, `secrets`, `perf` のいずれかから他の `internal/guardrails/*` パッケージを import する | 5 パッケージは互いに独立でなければならない（本 Issue 内での循環依存・密結合を防ぐ） |
| `perf.Classify` の閾値比較に `>=` を使う（`>` であるべき） | 境界値ちょうどの分類結果が基準書と食い違う |
| `ValidateBindAddr` で `strings.HasPrefix(host, "127.")` のような緩い判定をする | `"127.0.0.1"` 以外の `127.x.x.x` を無条件許可してしまう。完全一致のみが正しい |
| `ValidateSessionID` で正規表現の代わりに `strings.HasSuffix`/`HasPrefix` の組み合わせで簡易判定する | 中間部分の文字種検証が漏れる。必ず `regexp.MustCompile` の完全一致を使う |

## 未決事項

なし。以下は人間承認済みで本文へ確定事項として反映済み。

- **`paths.SafeJoin` の「デコード前提」**: `SafeJoin` は URL デコード済み文字列を受け取る前提。
  デコード責務は HTTP ハンドラ（Issue F）側にあり、`paths` パッケージ自体はデコードを行わない
  （本書「参照実装」の `SafeJoin` GoDoc、テストケース #3/#4 参照）。
- **`secrets.ScanPatch` の `env-file` 除外語の大文字小文字**: 大文字小文字を区別しない
  （`CHANGEME` 等も除外対象。`isExcludedEnvValue` は `strings.ToLower` してから前方一致判定する）。
- **`RedactRepoPath` のシンボリックリンク解決**: 行わない（`filepath.Abs` のみ）。symlink 経由の
  repo 外パス偽装は本関数の防御範囲外とする（純粋層・I/O なしの制約を優先）。

## 参考（要件 doc の該当節、関連 Issue、基準書の節番号）

- 要件書 §6.6「local-first / security」（no telemetry default, explicit network opt-in, localhost bind, path traversal 防止, HTML escape, secret redaction）
- 要件書 §11「実装上の注意」（セキュリティレビューを P0 に含める）
- 基準書 §2（リポジトリレイアウト、純粋層の依存規則）
- 基準書 §4.4（本 Issue の公開 API 契約、secret ルール表）
- 基準書 §5（セキュリティ標準 R1〜R10、共通禁止事項）
- 基準書 §6（Guardrail enforcement matrix）
- 基準書 §7（テスト・CI 標準）
- 基準書 §8（Issue ツリー: Issue E は親 #8、依存は A のみ、Wave1 で B と並列実装）
- 関連 Issue: C（session、`paths.ValidateSessionID` を使用）, D（gitio/diff capture、`perf.Classify` と `secrets.ScanPatch` を使用）, F（viewer、`privacy.ValidateBindAddr` と `paths.ValidateSessionID` を使用）, #7（export、`escape.RedactRepoPath` と `escape.MarkdownFence` を使用）
