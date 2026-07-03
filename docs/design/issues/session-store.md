> **親**: #3 / **Wave**: 2 / **依存（先行必須）**: #9, #11
> **必読**: 実装前に Epic #1 の「共通アーキテクチャ基準書」を必ず読むこと。本設計書は基準書に従属する。

---

# Issue C 設計書 — Foundation: Session schema v1, durable store, and legacy migration

| 項目 | 内容 |
|---|---|
| 親 Issue | #3（Foundation） |
| 依存 | Issue A（scaffolding）、Issue E（`internal/guardrails/paths` の `ValidateSessionID` / `SafeJoin`） |
| 実装 Wave | Wave2（Issue J と並列） |
| 所有 | `internal/session`、`internal/config` |
| 基準書対応 | §3（本 Issue が所有する正式仕様）、§4.2（公開 API 契約）、ADR-5〜ADR-7、§5、§6 |

## 背景 / 目的

Sentinel の全機能は「capture した diff をあとから開けるセッションとして保存する」ことを土台にする（要件 §1、§6.1）。本 Issue はその永続化層であり、D（capture）・F（viewer）・K（review）・#7（export）が上に積み上がる。

保証すべきことは3つ。

1. **byte-for-byte 保全**（ADR-6/R3/R4）: raw patch を無加工で `raw.patch` に保存し、SHA-256 で破損を検出する。
2. **原子性と権限**: 途中終了しても壊れた session を残さない。ファイルは他ユーザーから読めない（0600/0700）。
3. **前方互換と reject の両立**（ADR-5）: `schemaVersion == 1` 内の未知フィールドは許容し、異なるメジャーは明確なエラーで reject する。

加えて旧 MVP（`.sentineldiff/sessions/<id>.json`）からの**読み取り専用**移行経路と、`internal/config`（`.sentinel/config.json`）を提供する。

## スコープ（やること）

1. 基準書 §3.2 の全構造体を `internal/session` に定義する。
2. `NewID(now time.Time) string` の実装。
3. 原子的書き込みヘルパー（非公開）。
4. `Save` / `Load` / `List` の実装。
5. legacy 読み取り専用サポート（`LoadLegacy` / `ListLegacy`）。
6. `internal/config` の型定義と `Load`。
7. 上記すべてに対するテーブル駆動テスト（攻撃入力・破損入力を含む）。

## スコープ外（やらないこと・他 Issue の所有物）

| 対象 | 所有 |
|---|---|
| `ReviewState` 配下（`Decisions`/`Comments`/`Checklist`/`FileView`）の読み書き・意味論 | Issue K |
| `FixRequest` の生成・意味論 | #6 |
| `FileMeta.NoiseLabels`/`RiskLabels` の判定ロジック（本 Issue は保存するだけ） | Issue J |
| `guardrails/paths.ValidateSessionID`/`SafeJoin` 自体の実装 | Issue E |
| `guardrails/secrets.ScanPatch` の実装、`GuardrailsMeta` へ値を詰める判断 | Issue E（実装）/ D（capture 時に詰める） |
| capture フロー全体（git 実行・secret scan・`Save` 呼び出しの統合） | Issue D |
| `.sentinel/config.json` の値の利用方法（例: noise 判定への反映） | J / D / F 各利用箇所 |
| viewer からの呼び出し・HTTP 応答形状 | Issue F |

## 依存関係

| 依存先 | 利用する API |
|---|---|
| Issue E `internal/guardrails/paths` | `ValidateSessionID(id string) error`、`SafeJoin(root string, elem ...string) (string, error)` |

`internal/session` と `internal/config` は上記以外の `internal/*` へ依存しない。標準ライブラリのみ使用する（`crypto/rand`、`crypto/sha256`、`encoding/json`、`encoding/hex`、`os`、`path/filepath`、`time`、`sort`、`regexp`、`errors`、`fmt`）。

## 所有するファイル・パッケージ（新規作成する全ファイルの一覧）

| ファイル | 内容 |
|---|---|
| `internal/session/schema.go` | 基準書 §3.2 の全構造体、`SchemaVersion` 定数 |
| `internal/session/id.go` | `NewID`、`randHex` |
| `internal/session/atomic.go` | `writeFileAtomic`、`ensureDir`（非公開） |
| `internal/session/store.go` | `ResolveRoot`、`Save`、`Load`、`List`、`Summary` |
| `internal/session/legacy.go` | `LoadLegacy`、`ListLegacy`、legacy id 検証・変換 |
| `internal/session/errors.go` | センチネルエラー |
| `internal/session/{id,atomic,store,legacy}_test.go` | テーブル駆動テスト |
| `internal/session/testdata/legacy/*.json` | legacy fixture（変換可能・不可能） |
| `internal/session/testdata/corrupt/*.json` | 破損 JSON fixture |
| `internal/config/config.go` | `Config` 型、`Load`、`Default` |
| `internal/config/config_test.go` | テーブル駆動テスト |
| `internal/config/testdata/*.json` | config fixture |

## 設計

### データ構造 / API（Go シグネチャ。基準書 §4 との対応を明記）

#### 1. `internal/session/schema.go` — 完全な Go 定義（基準書 §3.2 を正式仕様として採用）

```go
package session

import "time"

// SchemaVersion は本ビルドが書き込む session.json のスキーマバージョン。
// ADR-5: これと異なる schemaVersion の session.json は Load で reject する。
const SchemaVersion = 1

type Session struct {
	SchemaVersion int            `json:"schemaVersion"`
	ID            string         `json:"id"`
	CreatedAt     time.Time      `json:"createdAt"` // 常に UTC
	Source        Source         `json:"source"`
	Repo          RepoMeta       `json:"repo"`
	RawPatch      RawPatchMeta   `json:"rawPatch"`
	Files         []FileMeta     `json:"files"`
	Guardrails    GuardrailsMeta `json:"guardrails"`
	Review        ReviewState    `json:"review"`
	Parent        string         `json:"parentSessionId,omitempty"`
	Legacy        bool           `json:"legacy,omitempty"`
}

type Source struct {
	Kind    string `json:"kind"`
	Detail  string `json:"detail,omitempty"`
	Agent   string `json:"agent,omitempty"`
	TaskRef string `json:"taskRef,omitempty"`
}

type RepoMeta struct {
	Root      string `json:"root"`
	Branch    string `json:"branch,omitempty"`
	HeadSHA   string `json:"headSha,omitempty"`
	BaseRef   string `json:"baseRef,omitempty"`
	HeadRef   string `json:"headRef,omitempty"`
	RemoteURL string `json:"remoteUrl,omitempty"`
	Dirty     bool   `json:"dirty,omitempty"`
	Scope     string `json:"scope,omitempty"`
}

type RawPatchMeta struct {
	File      string `json:"file"`
	SHA256    string `json:"sha256"`
	SizeBytes int64  `json:"sizeBytes"`
	LineCount int    `json:"lineCount"`
}

type FileMeta struct {
	Path        string   `json:"path"`
	OldPath     string   `json:"oldPath,omitempty"`
	ChangeKind  string   `json:"changeKind"`
	Additions   int      `json:"additions"`
	Deletions   int      `json:"deletions"`
	NoiseLabels []string `json:"noiseLabels,omitempty"`
	RiskLabels  []string `json:"riskLabels,omitempty"`
}

type GuardrailsMeta struct {
	SizeClass      string          `json:"sizeClass"`
	SecretFindings []SecretFinding `json:"secretFindings,omitempty"`
	SecretsBlocked bool            `json:"secretsBlocked"`
	SecretsAckAt   *time.Time      `json:"secretsAckAt,omitempty"`
	Captured       CapturedPolicy  `json:"captured"`
}

type SecretFinding struct {
	RuleID string `json:"ruleId"`
	Path   string `json:"path"`
	Line   int    `json:"line"`
	Masked string `json:"masked"`
}

type CapturedPolicy struct {
	Telemetry       bool `json:"telemetry"`
	ExternalAllowed bool `json:"externalAllowed"`
}

// ReviewState はスキーマ上の「枠」を v1 で確定するのみ。
// Decisions/Comments/Checklist/FileView の読み書きと意味論は Issue K が所有する。
// FixRequests の生成と意味論は #6 が所有する。
// 本 Issue はこの構造体を JSON へ正しく往復させる責務のみを負い、中身を
// 解釈・検証・変更しない（ゼロ値のまま Save してよい）。
type ReviewState struct {
	Decisions   map[string]FileDecision  `json:"decisions,omitempty"`
	Comments    []Comment                `json:"comments,omitempty"`
	Checklist   []ChecklistItem          `json:"checklist,omitempty"`
	FileView    map[string]FileViewState `json:"fileView,omitempty"`
	FixRequests []FixRequest             `json:"fixRequests,omitempty"` // 枠のみ予約。意味論は #6 所有
	UpdatedAt   *time.Time               `json:"updatedAt,omitempty"`
}
type FixRequest struct { // 枠のみ予約。意味論は #6 所有
	ID         string    `json:"id"`
	CreatedAt  time.Time `json:"createdAt"`
	CommentIDs []string  `json:"commentIds"`
	Text       string    `json:"text"`
}
type FileDecision struct { // 枠のみ予約。意味論は Issue K 所有
	State     string    `json:"state"`
	UpdatedAt time.Time `json:"updatedAt"`
}
type Comment struct { // 枠のみ予約。意味論は Issue K 所有
	ID        string    `json:"id"`
	Path      string    `json:"path"`
	HunkIndex int       `json:"hunkIndex"`
	Line      int       `json:"line,omitempty"`
	Body      string    `json:"body"`
	Resolved  bool      `json:"resolved"`
	CreatedAt time.Time `json:"createdAt"`
}
type ChecklistItem struct { // 枠のみ予約。意味論は Issue K 所有
	ID    string `json:"id"`
	Title string `json:"title"`
	Done  bool   `json:"done"`
	Auto  bool   `json:"auto"`
}
type FileViewState struct { // 枠のみ予約。意味論は Issue K 所有
	Hidden        bool   `json:"hidden,omitempty"`
	Collapsed     bool   `json:"collapsed,omitempty"`
	Pinned        bool   `json:"pinned,omitempty"`
	NoiseOverride string `json:"noiseOverride,omitempty"`
}
```

**フィールド意味・制約表**（本 Issue は値の「検証」はしない＝呼び出し側が正しい値を渡す責務を負う。例外は `ID`・`SchemaVersion`・`RawPatch.*` で、これらは `Save` が強制的に正しい値へ上書きする）:

| フィールド | 意味 | 制約・既定値 |
|---|---|---|
| `Session.SchemaVersion` | スキーマメジャー番号 | `Save` が常に `1` を書く（呼び出し側の値を上書き） |
| `Session.ID` | session 識別子 | `^[0-9]{8}T[0-9]{6}Z-[0-9a-f]{6}$`。`Save`/`Load` の先頭で `paths.ValidateSessionID` により検証必須 |
| `Session.CreatedAt` | 作成時刻 | UTC 固定。呼び出し側が渡した値をそのまま書く（`Save` は上書きしない） |
| `Session.Source.Kind` | 入力経路 | `"stdin"｜"file"｜"git-diff"｜"git-show"｜"agent-codex"｜"agent-claude"`。列挙は強制しない（Issue D 責務） |
| `Session.Repo.Root` | repo のローカル絶対パス | ローカル専用情報。export 時は `guardrails/escape.RedactRepoPath` で秘匿すること（export 実装者への注意） |
| `Session.Repo.RemoteURL` | git remote URL | userinfo 除去済みが前提（除去は Issue D 責務） |
| `Session.RawPatch.File` | 常に `"raw.patch"` | `Save` が固定値で書く |
| `Session.RawPatch.SHA256` | raw patch の SHA-256 | 小文字 hex 64 文字。`Save` が算出（呼び出し側の値は無視） |
| `Session.RawPatch.SizeBytes` | raw patch のバイト数 | `Save` が `len(rawPatch)` から算出 |
| `Session.RawPatch.LineCount` | raw patch の行数 | `Save` が算出。定義: `bytes.Count(rawPatch, []byte("\n"))` に、末尾が `\n` でない非空入力なら +1 |
| `Session.Files` | capture 時点のファイル一覧 | 空スライス可（binary-only diff 等）。`omitempty` 無しのため空でも `"files":[]` |
| `Guardrails.Captured.Telemetry`/`ExternalAllowed` | 常に `false` | `Save` は値をそのまま書く。`true` を書くコード自体を書いてはならない（基準書 §5） |
| `Session.Parent` | 親 session ID（re-review 連鎖） | 空なら `omitempty` で非出力。検証しない（#6 責務） |
| `Session.Legacy` | 旧 `.sentineldiff` 由来か | `Save` は常に `false` を書く。`true` は `LoadLegacy` の戻り値のみ |
| `FileMeta.ChangeKind` | 変更種別 | `diffparse.ChangeKind` と同じ語彙。列挙は強制しない |
| `GuardrailsMeta.SecretsAckAt` | `--allow-secrets` 承認時刻 | 未承認は `nil`。承認時は UTC（呼び出し側責務） |
| `ReviewState.*` | レビュー状態 | ゼロ値のまま JSON 往復できることのみ保証。意味論は Issue K/#6 |

#### 2. `internal/session/id.go` — `NewID` 参照実装

```go
package session

import (
	"crypto/rand"
	"encoding/hex"
	"fmt"
	"time"
)

// NewID は session ID・Comment.ID・FixRequest.ID に共通の生成規則を実装する。
// 形式: "YYYYMMDDTHHMMSSZ-xxxxxx"（UTC 時刻 + crypto/rand 由来 hex 6 桁）。
// 基準書 §1 の正規表現 ^[0-9]{8}T[0-9]{6}Z-[0-9a-f]{6}$ に一致する。
//
// crypto/rand を使う理由（math/rand 禁止。基準書 §5 共通禁止事項）:
//   - math/rand は暗号学的に予測不可能ではない。Go 1.20+ で自動シードされても
//     出力列の推測不可能性は保証されない。
//   - この ID は将来 URL 経由の共有等に使われうる（推測されると困る用途）。
//   - crypto/rand は OS の乱数源を使うため統計的偏りが生じない。
//   - 基準書 §5 の禁止事項表で math/rand は明示的に禁止されている。
func NewID(now time.Time) string {
	// randHex(n) returns 2n hex characters (hex.EncodeToString doubles
	// the byte count). The ID format and ValidateSessionID both require
	// exactly 6 hex characters after the hyphen, so this MUST call
	// randHex(3), not randHex(6) — passing 6 here would read 6 random
	// bytes and produce 12 hex characters, silently violating the ID
	// format and making every Save() fail its own ID validation.
	return now.UTC().Format("20060102T150405Z") + "-" + randHex(3)
}

// randHex は crypto/rand から n バイト読み、hex 文字列（長さ 2n）を返す。
// 呼び出し側は「欲しい hex 文字数の半分」を n に渡すこと（6 桁の hex が
// 欲しいなら randHex(3)）。
// crypto/rand.Read はエントロピー枯渇時以外は失敗しない。呼び出し元に error を
// 伝播させると全呼び出し箇所でハンドリングが必要になり、弱い推論エージェントが
// 誤って無視する温床になるため、失敗は panic にして即座に気づける形にする。
func randHex(n int) string {
	b := make([]byte, n)
	if _, err := rand.Read(b); err != nil {
		panic(fmt.Sprintf("session: crypto/rand unavailable: %v", err))
	}
	return hex.EncodeToString(b)
}
```

`Comment.ID`・`FixRequest.ID` の生成呼び出しは Issue K / #6 が行う。本 Issue は `NewID` を提供するのみ。

#### 3. `internal/session/atomic.go` — 原子的書き込みヘルパー

```go
package session

import (
	"os"
	"path/filepath"
)

// ensureDir は dir を 0700 で作成する（既存なら何もしない）。
func ensureDir(dir string) error {
	return os.MkdirAll(dir, 0o700)
}

// writeFileAtomic は data を dir 配下の name というファイル名で原子的に書き込む。
// 手順（順序固定）:
//  1. os.CreateTemp(dir, ".tmp-*") で同一ディレクトリに一時ファイルを作る
//     （Go が明示的に 0600 で開くため chmod 不要）。
//  2. f.Write(data)。
//  3. f.Sync() で OS バッファを確実にディスクへ反映する（ここで異常終了しても
//     宛先ファイルは無変化のため破損しない）。
//  4. f.Close()。
//  5. os.Rename(tmpPath, finalPath)（同一ファイルシステム内の Rename は POSIX で
//     原子的操作。読み手は更新前後どちらかの完全な内容しか観測しない）。
//
// 失敗時は一時ファイルを best-effort（戻り値無視）で削除してからエラーを返す。
func writeFileAtomic(dir, name string, data []byte) (err error) {
	tmp, err := os.CreateTemp(dir, ".tmp-*")
	if err != nil {
		return err
	}
	tmpPath := tmp.Name()
	defer func() {
		if err != nil {
			_ = os.Remove(tmpPath) // best-effort cleanup
		}
	}()

	if _, err = tmp.Write(data); err != nil {
		_ = tmp.Close()
		return err
	}
	if err = tmp.Sync(); err != nil {
		_ = tmp.Close()
		return err
	}
	if err = tmp.Close(); err != nil {
		return err
	}
	if err = os.Rename(tmpPath, filepath.Join(dir, name)); err != nil {
		return err
	}
	return nil
}
```

`.tmp-*` の乱数部は `os.CreateTemp` が標準ライブラリ内部で生成する（アプリケーションコードでの `math/rand` 使用ではないため基準書 §5 の禁止に抵触しない）。一時ファイル名の予測可能性は原子性に影響しない — 可視化されるのは `Rename` の一瞬のみ。

#### 4. `internal/session/store.go` — `ResolveRoot` / `Save` / `Load` / `List`

```go
package session

import "time"

// ResolveRoot は repoRoot 配下の .sentinel ディレクトリの絶対パスを返す。I/O なし。
func ResolveRoot(repoRoot string) string

func Save(sentinelDir string, s *Session, rawPatch []byte) error
func Load(sentinelDir, id string) (*Session, []byte, error)
func List(sentinelDir string) ([]Summary, int, error)          // 第2戻り値=skip件数。基準書 §4.2 と一致（確定）
func LoadLegacy(repoRoot, id string) (*Session, []byte, error)
func ListLegacy(repoRoot string) ([]Summary, int, error)       // 同上

type Summary struct {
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

基準書 §4.2 は `List`/`ListLegacy` を `([]Summary, int, error)`（第2戻り値=skip件数）と定めており、本設計はそのまま一致する（確定）。`Summary` の JSON タグは基準書に規定が無く、本 Issue が camelCase で確定する（Issue F がそのまま `GET /api/sessions` の応答として JSON 化する前提）。

`json.MarshalIndent(s, "", "  ")`（2 スペース）で `session.json` を生成する。

#### 5. `internal/config/config.go` — `.sentinel/config.json` の型定義

```go
package config

const SchemaVersion = 1

// Config は .sentinel/config.json の内容を表す。他の internal パッケージへ依存しない
// 素のデータ構造とする（session/guardrails からの参照を安全にするため。逆方向の
// import — config が session 等へ依存すること — は禁止）。
type Config struct {
	SchemaVersion int           `json:"schemaVersion"`
	Noise         NoiseConfig   `json:"noise"`
	Secrets       SecretsConfig `json:"secrets"`
	Viewer        ViewerConfig  `json:"viewer"`
	Privacy       PrivacyConfig `json:"privacy"`
}

type NoiseConfig struct {
	ExtraLockfiles []string          `json:"extraLockfiles,omitempty"`
	ExtraGenerated []string          `json:"extraGenerated,omitempty"`
	Overrides      map[string]string `json:"overrides,omitempty"`
	DisabledRules  []string          `json:"disabledRules,omitempty"` // noise/risk ルール ID の無効化（noise Issue の語彙参照。リード裁定 2026-07-03）
}
type SecretsConfig struct {
	DisabledRules []string `json:"disabledRules,omitempty"`
}
type ViewerConfig struct {
	Port int `json:"port,omitempty"` // 0 = internal/viewer の既定探索（4687始まり）を使う
}
type PrivacyConfig struct {
	AllowExternal bool `json:"allowExternal"`
}

// Default はファイル不在時の既定値。
func Default() Config {
	return Config{
		SchemaVersion: SchemaVersion,
		Viewer:        ViewerConfig{Port: 0},
		Privacy:       PrivacyConfig{AllowExternal: false},
	}
}

// Load は path（呼び出し側が組み立てた config.json の絶対パス）を読む。
// ファイル不在なら Default() を返す（エラーにしない）。
// schemaVersion != 1 なら reject。壊れた JSON はパス付きエラーを返す。
func Load(path string) (Config, error)
```

`internal/config` はパス検証を行わない。呼び出し側（`.sentinel` の位置を知る D/F 等）が `filepath.Join(session.ResolveRoot(repoRoot), "config.json")` を組み立てて渡す。

### 処理フロー（ステップ列挙）

#### Save フロー

1. `paths.ValidateSessionID(s.ID)` を呼ぶ。失敗ならそのまま返す（FS 未アクセス）。
2. `sessionDir := filepath.Join(sentinelDir, "sessions", s.ID)`。`s.ID` は手順1で正規表現完全一致検証済みのため、`filepath.Join` のみで安全（`..` やパス区切りを含み得ない）。追加の `SafeJoin` 呼び出しは不要。
3. `ensureDir(sentinelDir)` → `ensureDir(.../sessions)` → `ensureDir(sessionDir)` の順で 0700 作成。いずれか失敗時は作成済み `sessionDir` を best-effort 削除してエラーを返す。
4. `raw.patch` を先に書く: `writeFileAtomic(sessionDir, "raw.patch", rawPatch)`。失敗時は `sessionDir` を best-effort 削除。
5. `Save` 内で `s.SchemaVersion=1`、`s.RawPatch.File="raw.patch"`、`SHA256`/`SizeBytes`/`LineCount` を実データから算出し上書きする（呼び出し側の値は無視）。
6. `json.MarshalIndent(s, "", "  ")` で内容生成。失敗時は手順3と同じ後始末。
7. `session.json` を最後に書く: `writeFileAtomic(sessionDir, "session.json", data)`。**session.json の存在＝コミットポイント**（raw.patch だけがあり session.json が無い状態は「未完了」として List/Load から見えない）。失敗時は `sessionDir` を best-effort 削除。
8. `ensureSentinelGitignore(sentinelDir)` を呼ぶ。この失敗は `Save` 全体を失敗させず内部で握りつぶす（session 本体は既に保存済み。詳細は未決事項3）。
9. `nil` を返す。

`best-effort 削除` = `os.RemoveAll(sessionDir)` の戻り値を無視すること。`internal/session` は `io.Writer` を持たないため何も出力しない（警告出力は呼び出し側の責務。「パーミッション表」節参照）。

```go
func ensureSentinelGitignore(sentinelDir string) error {
	path := filepath.Join(sentinelDir, ".gitignore")
	if _, err := os.Stat(path); err == nil {
		return nil // 既存なら上書きしない
	} else if !os.IsNotExist(err) {
		return err
	}
	return writeFileAtomic(sentinelDir, ".gitignore", []byte("*\n"))
}
```

#### Load フロー（基準書 §3.3 の5段階を関数レベルに展開）

1. `paths.ValidateSessionID(id)`。失敗なら `ErrInvalidID` でラップして返す。
2. `sessionDir := .../sessions/<id>`、`jsonPath := sessionDir/session.json` を `os.ReadFile`。`os.IsNotExist` なら `ErrNotFound`。その他エラーはラップ。
3. **schemaVersion のみ先に probe**: `var probe struct{ SchemaVersion int `+"`json:\"schemaVersion\"`"+` }` へ部分 unmarshal。構文エラーなら `ErrCorrupt`。`probe.SchemaVersion != 1` なら
   ```
   fmt.Errorf("unsupported session schema version %d (this build supports 1)", probe.SchemaVersion)
   ```
   を `ErrUnsupportedVersion` でラップして返す（文言は一字一句このとおり。ADR-5）。
4. **全体 unmarshal**: `var s Session; json.Unmarshal(data, &s)`（`json.Decoder`+`DisallowUnknownFields` は使わない）。エラーなら `ErrCorrupt`。未知フィールドを許容する理由: 同一メジャー内の前方互換のため（基準書 §3.3 手順3）。新バイナリが書いた session.json を旧バイナリが読めなくなる事態を避ける。`DisallowUnknownFields` は使用禁止。
5. `raw.patch` を `os.ReadFile`。`os.IsNotExist` なら `ErrCorrupt`（session.json はあるが内部が壊れている状態のため `ErrNotFound` ではなく `ErrCorrupt`）。
6. SHA-256 照合: `sha256.Sum256(rawPatch)` の hex と `s.RawPatch.SHA256` を比較。不一致なら `ErrCorrupt`（メッセージに `raw.patch checksum mismatch` を含む）。
7. `(&s, rawPatch, nil)` を返す。

#### List フロー

1. `sessionsDir := sentinelDir/sessions` を `os.ReadDir`。`os.IsNotExist` なら `([]Summary{}, 0, nil)`（`.sentinel` 不在は「0件」であってエラーではない）。
2. `skipped := 0` を用意。各 entry について:
   - ディレクトリでなければ無視（skip カウントもしない）。
   - `paths.ValidateSessionID(entry.Name())` 失敗 → `skipped++` して次へ（不正名のディレクトリで List 全体を失敗させない）。
   - `Load(sentinelDir, entry.Name())` 失敗 → `skipped++` して次へ（個別破損が全体に波及しない）。
   - 成功 → `Session`→`Summary` 変換（変換規則は次表）して追加。
3. `sort.Slice` で `CreatedAt` 降順。
4. `(summaries, skipped, nil)` を返す。

`Session`→`Summary` 変換規則:

| Summary | 由来 |
|---|---|
| `ID`/`CreatedAt` | `Session.ID`/`Session.CreatedAt` |
| `SourceKind` | `Session.Source.Kind` |
| `Branch` | `Session.Repo.Branch` |
| `Files` | `len(Session.Files)` |
| `Additions`/`Deletions` | `Session.Files[].Additions`/`Deletions` の合計 |
| `SizeClass` | `Session.Guardrails.SizeClass` |
| `SecretsBlocked` | `Session.Guardrails.SecretsBlocked` |
| `Legacy` | `Session.Legacy` |

#### LoadLegacy / ListLegacy フロー（legacy 読み取り専用サポート）

対象: `<repoRoot>/.sentineldiff/sessions/<id>.json`。旧 MVP はスキーマ不確定。legacy id 検証は v1 とは別の正規表現 `^[A-Za-z0-9_-]{1,64}$`（旧 MVP は UUID や任意 slug を id にしていた可能性があり緩く許容しつつ、`/`・`\`・`.`・NUL 等 traversal 文字は排除する）。

```go
var legacyIDPattern = regexp.MustCompile(`^[A-Za-z0-9_-]{1,64}$`)

func validateLegacyID(id string) error {
	if !legacyIDPattern.MatchString(id) {
		return fmt.Errorf("%w: invalid legacy session id", ErrInvalidID)
	}
	return nil
}
```

`LoadLegacy(repoRoot, id string) (*Session, []byte, error)`:

1. `validateLegacyID(id)`。失敗なら即返す。
2. `legacyPath := filepath.Join(repoRoot, ".sentineldiff", "sessions", id+".json")`。`id` は手順1で `/`・`\`・`..` を含み得ないと保証済みのため `SafeJoin` 不要。
3. `os.ReadFile(legacyPath)`。`os.IsNotExist` なら `ErrNotFound`。
4. `data` を `map[string]any` として `json.Unmarshal`。失敗なら `ErrCorrupt`。
5. raw patch 本文をキー **`patch` → `rawPatch` → `diff` → `raw`** の順で string 型の値として探索する（最初に見つかった非空文字列を採用。先行キーが優先）。全て無ければ:
   ```
   fmt.Errorf("%w: legacy session %q has no convertible patch content (checked keys: patch, rawPatch, diff, raw)", ErrNotConvertible, id)
   ```
   を返す。
6. v1 `Session` 構造体へ in-memory 変換する（変換規則は次表）。
7. `s.Legacy = true`。
8. `(&s, rawPatch, nil)` を返す。**書き戻しは一切行わない**（`Save`/`writeFileAtomic` の呼び出し禁止）。

legacy→v1 変換規則（判明した情報のみ埋め、不明はゼロ値のまま）:

| v1 フィールド | 取得方法 | 無ければ |
|---|---|---|
| `ID` | 引数の `id` | — |
| `SchemaVersion` | 常に `1` | — |
| `CreatedAt` | キー `createdAt` を RFC3339 として parse | ゼロ値 |
| `Source.Kind` | キー `source` または `kind`（文字列） | `""` |
| `Repo.Root` | キー `repoRoot` または `root`（文字列） | `""` |
| `RawPatch.*` | 取得した `rawPatch` から都度算出（`raw.patch` 実ファイルは存在しないため永続化しない） | — |
| `Files` | **変換しない**（旧スキーマのファイル情報形式が不確定。誤った `ChangeKind` を捏造するリスクを避ける） | `nil` |
| `Guardrails` | **変換しない**（旧 MVP は secret scan 未実装の可能性が高い） | ゼロ値 |
| `Review` | 変換しない | ゼロ値 |
| `Legacy` | 常に `true` | — |

`ListLegacy(repoRoot string) ([]Summary, int, error)`:

1. `dir := repoRoot/.sentineldiff/sessions` を `os.ReadDir`。`os.IsNotExist` なら `([]Summary{}, 0, nil)`。
2. 各 entry: ディレクトリは skip（カウントしない）。拡張子が `.json` でなければ skip（カウントしない）。`id := TrimSuffix(name, ".json")` の `validateLegacyID` 失敗、または `LoadLegacy` 失敗（`ErrNotConvertible` 含む）は `skipped++` して次へ。
3. 成功分を v1 List と同じ変換規則で `Summary` 化し、`CreatedAt` 降順ソート。
4. `(summaries, skipped, nil)` を返す。

### エラー処理（エラー種別 × メッセージ × 呼び出し側 exit code）

```go
package session

import "errors"

var (
	ErrInvalidID          = errors.New("invalid session id")
	ErrNotFound           = errors.New("session not found")
	ErrCorrupt            = errors.New("session data is corrupt")
	ErrUnsupportedVersion = errors.New("unsupported session schema version")
	ErrNotConvertible     = errors.New("legacy session is not convertible")
)
```

呼び出し側は `errors.Is(err, session.ErrXxx)` で判別する。`internal/session`/`internal/config` は `os.Exit` を呼ばない — exit code の適用は `internal/cli` の責務であり、下表は CLI がどう解釈すべきかの契約を示す。

| エラー種別 | 発生関数 | メッセージ例 | exit code |
|---|---|---|---|
| `ErrInvalidID` | `Save`, `Load` | `invalid session id: <詳細>` | 2 |
| `ErrInvalidID`（legacy） | `LoadLegacy`, `ListLegacy` | `invalid session id: invalid legacy session id` | 2 |
| `ErrNotFound` | `Load`, `LoadLegacy` | `session not found: <id>` | 1 |
| `ErrCorrupt`（JSON構文） | `Load`, `LoadLegacy` | `session data is corrupt: <unmarshalエラー>` | 1 |
| `ErrCorrupt`（raw.patch欠落） | `Load` | `session data is corrupt: raw.patch is missing` | 1 |
| `ErrCorrupt`（SHA不一致） | `Load` | `session data is corrupt: raw.patch checksum mismatch (want <s.RawPatch.SHA256>, got <got>)` | 1 |
| `ErrUnsupportedVersion` | `Load` | `unsupported session schema version <N> (this build supports 1)` | 1 |
| `ErrNotConvertible` | `LoadLegacy` | `legacy session "<id>" has no convertible patch content (checked keys: patch, rawPatch, diff, raw)` | 1 |
| ディスク I/O エラー | 全関数 | OS エラーを `%w` でラップ | 1 |
| config schemaVersion 不一致 | `config.Load` | `unsupported config schema version <N> (this build supports 1)` | 1 |
| config JSON構文エラー | `config.Load` | `invalid config at <path>: <詳細>` | 1 |

### セキュリティ要件（共通 R 参照 + この Issue 固有）

| 要件 | 適用 |
|---|---|
| R2（正=`.sentinel/`、旧は読み取り専用） | `LoadLegacy`/`ListLegacy` に対応する書き込み関数を持たない。legacy.go 内に `.sentineldiff` への書き込みコードが無いことをテストで保証（テスト25） |
| R7（パス・ID検証） | `Save`/`Load` 先頭で `paths.ValidateSessionID`、`LoadLegacy`/`ListLegacy` 先頭で `validateLegacyID` を必ず呼ぶ。検証前の FS アクセス禁止 |
| R3/R4（raw patch保全） | `Save` は `rawPatch []byte` を無変換でそのまま `writeFileAtomic` に渡す。改行変換・trim・エンコーディング変換の実装禁止 |
| 権限 | 全書き込み経路でディレクトリ0700/ファイル0600を徹底（次節） |
| 原子性 | `session.json`と`raw.patch`は独立に`writeFileAtomic`。結合トランザクションは実装しない。「session.jsonの存在=コミットポイント」規約でカバーする |

## パーミッション表

| 対象 | perm | 設定箇所 |
|---|---|---|
| `.sentinel/`、`.sentinel/sessions/`、`.sentinel/sessions/<id>/` | 0700 | `ensureDir` |
| `session.json`、`raw.patch`、`.gitignore` | 0600 | `os.CreateTemp` の既定（0600）→ `Rename` で継承 |
| `.sentinel/config.json` | 規定なし | `internal/config` は書き込み API を持たない（ユーザーが手で作る想定） |

**既存ファイルの perm が緩い場合の扱い**: `internal/session`/`internal/config` の公開関数は既存ファイルの perm を検査・警告**しない**。理由は2点。

1. 両パッケージの API は `io.Writer`（stderr）を引数に持たない（基準書 §4.2 のシグネチャに無い）。警告を出す先が無い。
2. 警告責務は「stderr を持つ呼び出し側」（Issue D の capture CLI、Issue F の viewer 起動処理）に委譲する。D/F 側が `os.Stat` で `.sentinel` 配下の perm を確認し、0700/0600 より緩ければ `fmt.Fprintf(stderr, "warning: %s has permissive mode %04o (expected 0600)\n", path, mode.Perm())` 相当を出し、処理は継続する（本 Issue はこの委譲方針のみを規定する。実装は D/F 側）。

本 Issue が保証するのは「**自分が新規作成するファイル・ディレクトリを必ず0700/0600で作る**」ことのみ。既存の緩い perm の検出・是正はスコープ外（未決事項1に再掲）。

## 実装手順（番号付き。ファイル単位で「何を作り、何をテストするか」）

1. **schema.go**: 基準書 §3.2 の構造体を実装。`gofmt`/`go vet` が通ることのみ確認（JSON 往復テストは store_test.go 側）。
2. **id.go**: `NewID`/`randHex` を実装。`id_test.go`: (a) 形式が正規表現一致、(b) 1000回連続生成で全て相異なる、(c) JST 等ローカルタイムゾーン付き `now` でも UTC 表記になる。
3. **atomic.go**: `ensureDir`/`writeFileAtomic` を実装。`atomic_test.go`: (a) 通常書き込み成功と内容一致、(b) 書き込み先を0500にして失敗させ`.tmp-*`が残らない、(c) 作成物の perm が0600/0700。
4. **errors.go**: センチネルエラーを定義（専用テストなし。store/legacy テストから参照）。
5. **store.go**: `ResolveRoot`/`Save`/`Load`/`List`/`Summary` を実装。`store_test.go` にテスト計画1〜20を実装。
6. **legacy.go**: `LoadLegacy`/`ListLegacy`/`validateLegacyID` を実装。`legacy_test.go` にテスト計画21〜26を実装。`testdata/legacy/` に最低3種（`patch`キーで成功・`diff`キーで成功・変換失敗）を配置。
7. **config/config.go**: `Config`/`Default`/`Load` を実装。`config_test.go` にテスト計画27〜30を実装。`testdata/` に正常・schemaVersion違反・壊れたJSONの3種を配置。
8. `gofmt -l .`、`go vet ./internal/session/... ./internal/config/...`、`go test -race -cover ./internal/session/... ./internal/config/...` を実行し coverage 80%以上を確認。
9. `golangci-lint run ./internal/session/... ./internal/config/...` を実行。gosec 指摘（perm・エラー握りつぶし）が無いことを確認。意図的な握りつぶしには `//nolint:errcheck // best-effort cleanup` を付与する。

## テスト計画（必須テストケース表）

全テストは `t.TempDir()` を使い、実リポジトリを汚さない。

| # | テスト名 | 入力 | 期待結果 |
|---|---|---|---|
| 1 | id_format | `NewID(2026-07-02T10:30:00Z)` | 正規表現 `^[0-9]{8}T[0-9]{6}Z-[0-9a-f]{6}$` に一致、先頭 `20260702T103000Z-` |
| 2 | id_uniqueness | 同一 `now` で `NewID` を1000回 | 全て相異なる |
| 3 | id_timezone_normalized | `now` に JST を渡す | UTC 換算表記になる（ローカル時刻のまま出力されない） |
| 4 | save_load_roundtrip | 通常 `Session`+`rawPatch` を `Save`→同 id で `Load` | エラーなし。返る `*Session` が（Save上書き項目を除き）深い等価。`rawPatch` バイト列完全一致。SHA256一致 |
| 5 | save_sets_rawpatch_meta | 呼び出し側が `RawPatchMeta` にダミー値を入れて `Save` | `Load` 後は実データから算出した正しい値に上書きされている |
| 6 | perm_dir_0700 | `Save` 後、各ディレクトリを `Stat` | `Mode().Perm() == 0700` |
| 7 | perm_file_0600 | `Save` 後、`session.json`/`raw.patch` を `Stat` | `Mode().Perm() == 0600` |
| 8 | atomicity_no_partial_file | 書き込み先を0500にして `Save` | エラー。`.tmp-*` ファイルが1つも残らない |
| 9 | atomicity_session_dir_cleanup | `raw.patch` 成功後、`session.json` 書き込み段階で失敗するよう仕込む | `Save` がエラー。`sessions/<id>/` ごと best-effort 削除済み（`Stat`が`IsNotExist`） |
| 10 | sha_tamper_detected | `Save` 成功後、`raw.patch` を直接書き換え | `Load` が `ErrCorrupt`（`checksum mismatch` を含む） |
| 11 | schema_version_reject | `session.json` の `schemaVersion` を`2`に書き換えて `Load` | メッセージが `unsupported session schema version 2 (this build supports 1)` と完全一致。`errors.Is(err, ErrUnsupportedVersion)` |
| 12 | unknown_fields_tolerated | `session.json` へ未知トップレベルフィールドを追加して `Load` | エラーなし。既知フィールドは正しく読める |
| 13 | traversal_id_rejected_before_fs | `id="../../etc/passwd"` で `Save`/`Load` | `ErrInvalidID`。FS未アクセス（`t.TempDir()`外への影響なしを確認） |
| 14 | traversal_id_percent_encoded | `id="..%2f..%2fetc%2fpasswd"` | `ErrInvalidID`（URLデコードしないため文字列として非一致） |
| 15 | traversal_id_null_byte | `id="abc\x00../../etc/passwd"` | `ErrInvalidID` |
| 16 | not_found | 存在しない正形式idで `Load` | `ErrNotFound` |
| 17 | list_sorted_desc | 3 session を異なる `CreatedAt` で `Save` | `List` が `CreatedAt` 降順 |
| 18 | list_skips_bad_dirname | `sessions/`直下に不正名ディレクトリを作成 | エラーにならず結果へ含めず、`skipped`が1増える |
| 19 | list_skips_corrupt_json | 正形式idのディレクトリに構文的に壊れた`session.json` | エラーにならず`skipped`が1増える。他の正常sessionは含まれる |
| 20 | list_empty_no_sentinel_dir | `.sentinel`不在 | `([]Summary{}, 0, nil)` |
| 21 | legacy_convert_success_patch_key | `{"patch": "diff --git ..."}` fixture | 成功、`Legacy:true`、`rawPatch`がバイト列一致 |
| 22 | legacy_convert_success_key_priority | `{"patch":"A","diff":"B"}` | `rawPatch`は`"A"`（`patch`が`diff`より優先） |
| 23 | legacy_convert_fail_no_key | `{"unrelatedField":"x"}`のみ | `ErrNotConvertible`。メッセージに対象idを含む |
| 24 | legacy_id_invalid | `LoadLegacy(root, "../etc/passwd")` | `ErrInvalidID`。FS未アクセス |
| 25 | legacy_no_write_api | legacy.go のソースを静的検査 | `os.WriteFile`/`writeFileAtomic`/`os.Rename`相当の呼び出しが存在しない |
| 26 | list_legacy_skips_non_json | `.sentineldiff/sessions/`に`.json`以外を混在 | 結果にも`skipped`にも含まれない |
| 27 | config_default_no_file | 存在しないパスで `config.Load` | エラーなし。戻り値が`Default()`と等しい |
| 28 | config_schema_reject | `{"schemaVersion":2,...}` | メッセージ `unsupported config schema version 2 (this build supports 1)` |
| 29 | config_corrupt_json_path_in_error | 構文的に壊れたJSON | エラーメッセージに読み込みファイルパスを含む |
| 30 | config_full_roundtrip | 全フィールドを埋めた正常fixture | 戻り値の各フィールドがfixtureの値と一致 |

## 受け入れ基準（Definition of Done）

- [ ] 基準書 §3.2 の全構造体・JSONタグが本設計と一字一句一致する
- [ ] 基準書 §4.2 のシグネチャと一致する（`List`/`ListLegacy`の戻り値は`([]Summary, int, error)`で確定済み）
- [ ] テスト計画30ケースすべて実装・パス（攻撃ケース13〜15, 24を含む）
- [ ] CI ゲート全通過: `gofmt`差分ゼロ / `go vet` / `golangci-lint run`（gosec含む）/ `go test -race -cover ./...` / `govulncheck`（基準書§7）
- [ ] `internal/session`・`internal/config`のline coverage 80%以上
- [ ] **新規依存ゼロ**（go.mod変更なし。stdlibのみ）
- [ ] `internal/session`/`internal/config`が`internal/guardrails/paths`以外のinternalパッケージへ依存しない
- [ ] `LoadLegacy`/`ListLegacy`に対応する書き込み関数が存在しない
- [ ] Issue D/F/J/K が着手可能: `Session`構造体・`Save`/`Load`/`List`が実装済み、`config.Config`が参照可能

## 検証コマンド

```sh
gofmt -l . && go vet ./internal/session/... ./internal/config/...
golangci-lint run ./internal/session/... ./internal/config/...
go test -race -cover ./internal/session/... ./internal/config/...
govulncheck ./...

# 依存方向の確認（guardrails/paths 以外の internal 依存が無いこと。出力は空であるべき）
go list -f '{{join .Deps "\n"}}' ./internal/session/... | grep 'Saber5656/Sentinel/internal' | grep -v guardrails/paths
go list -f '{{join .Deps "\n"}}' ./internal/config/...  | grep 'Saber5656/Sentinel/internal'
```

## 禁止事項（共通リスト + Issue 固有）

基準書 §5 の共通禁止事項（依存追加 / `sh -c` / `bufio.Scanner` / `math/rand` / innerHTML / `http.FileServer(http.Dir(...))` / 0644書き込み / 未検証git引数 / ローカル絶対パス出力 / ローカル時刻 / fmt.Sprintfでの HTML・URL 組み立て）に加え、本 Issue 固有:

1. `json.NewDecoder(...).DisallowUnknownFields()` の使用禁止（前方互換を壊す）
2. `ValidateSessionID`/`validateLegacyID` を通過していない`id`での`os.*`呼び出し禁止
3. `raw.patch`の内容を変換・trim・正規化するコード禁止
4. `LoadLegacy`/`ListLegacy`内に`.sentineldiff`への書き込みコード禁止（R2）
5. `os.WriteFile`の直接呼び出し禁止（session.json/raw.patch/.gitignoreはすべて`writeFileAtomic`経由）
6. `internal/session`/`internal/config`の関数へ`io.Writer`引数を追加すること禁止（シグネチャ固定。ログ・警告は呼び出し側の責務）
7. `internal/config`から`internal/session`または他の`internal/*`へのimport禁止
8. `ReviewState`配下フィールドへの読み書き用ヘルパー関数の追加禁止（Issue K/#6所有。本Issueはスキーマ定義のみ）
9. `Session.CreatedAt`を`Save`内で`time.Now()`に上書きするコード禁止（`Save`が上書きしてよいのは`SchemaVersion`と`RawPatch.*`のみ）

## 未決事項（あれば。A/B 選択肢つきで人間承認待ち）

1. **既存ファイルのperm警告主体**: タスク要件9は「警告stderr、処理は継続」を求めるが、`internal/session`は`io.Writer`を持たない（§4.2）。
   - A: 警告責務を呼び出し側（D/F）へ委譲（本設計採用）。
   - B: `internal/session`のシグネチャに`io.Writer`を追加（§4.2変更が必要になり影響大。非推奨）。
2. **legacy変換で`Files`/`Guardrails`を空のまま残す判断**: 基準書に規定なし。
   - A: ゼロ値のまま残す（誤った推測データを作らない。本設計採用・推奨）。
   - B: 旧スキーマの想定キーからベストエフォート推測変換する（旧MVPスキーマ調査が必要でコスト増）。
3. **`.gitignore`作成失敗時の扱い**: 要件4は作成のみ指示し失敗時の扱いは未規定。
   - A: `Save`全体を失敗させず黙殺（本設計採用・推奨。`.gitignore`はsession整合性に無関係）。
   - B: `Save`のエラーとして伝播（誤ってgit管理に混入するリスクをより強く警告できるが、主目的を副次的問題で失敗させるため非推奨）。

## 参考

- 基準書: §3（本Issue所有の正式仕様。§3.1ストレージレイアウト、§3.2 Go構造体、§3.3ロード規則）、§4.2（公開API契約）、ADR-5（未知schemaVersion reject）、ADR-6（raw.patch別ファイル）、ADR-7（表示モデル非永続化）、§1（session ID形式・schemaVersion・exit code）、§2（パッケージ依存規則）、§5（R2/R3/R4/R7、共通禁止事項）、§6（load/reopenのenforcement matrix行）、§7（テスト・CI標準）、§8（Issue Cの所有範囲・依存・Wave2）
- 要件: `docs/requirements/product-requirements-ja.md` §6.1（差分入力・セッション化）、§1.1（旧称`SentinelDiff`の扱い、`.sentineldiff/sessions/`との関係）、§11（session schemaを早めに固定しすぎない、という実装上の注意 — 本Issueはスキーマの「枠」を固定しつつ`ReviewState`/`FixRequests`の意味論は後続Issueに委ねることで整合させている）
- 関連Issue: A（scaffolding）、E（`guardrails/paths`実装元）、D（capture CLIからの`Save`呼び出し）、F（viewerからの`Load`/`List`呼び出し）、J（`FileMeta.NoiseLabels`/`RiskLabels`の意味論）、K（`ReviewState`の意味論）、#6（`FixRequest`の意味論）、#7（exportでの`RepoMeta.Root`秘匿）
