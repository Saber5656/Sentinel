## 背景

Sentinel は、単なる `git diff` の見た目改善ではなく、Codex App作業中に一瞬で開き、大きく見て、Escで閉じられる差分確認体験から始め、最終的にはレビュー完了まで進められるローカル作業場を目指す。

既存のCodex Appにはdiff panel / review pane / inline comments / stage/revertがあるため、差別化は機能の有無ではなく、`composer -> temporary overlay -> Escで復帰` という低摩擦UXと、review sessionとして判断履歴を持てる点に置く。

## 名称とコマンド体系

- Product name: `Sentinel`
- Slash command: `/sentinel`
- CLI: `sentinel diff`, `sentinel review`, `sentinel export`
- Session directory: `.sentinel/sessions/`

## 目標

- MVPでは `/sentinel` 相当の起動で、広い一時diff/review overlayを開けるようにする
- その後、file/hunk単位のreview decision、inline comment、Codexへの修正依頼、Markdown exportまで内包する
- 原則local-firstで動作し、外部送信やAI要約は明示opt-inにする

## ロードマップ

- MVP: `/sentinel` temporary diff overlay
- v0.2: file aggregation and noise triage
- v0.3: inline review workspace
- v0.4: Codex feedback loop and session history
- v1.0: local review OS with exportable review evidence

## 完了条件

- 各実装issueが作成され、MVPからv1.0までの依存関係が追える
- READMEまたはdocsにプロダクトの狙いが記載されている
- Sentinelの価値が「diff表示」ではなく「Codex作業中の低摩擦review workspace」として説明できる

---

## 細分化と設計の確定 (2026-07-03)

要件（docs/requirements/product-requirements-ja.md）にもとづき、実装タスクを Issue 単位へ細分化し、各 Issue に詳細設計を付与した。
本節と下記「共通アーキテクチャ基準書」が全実装 Issue の正本である。

### 確定済みアーキテクチャ決定（人間承認済み）

| ID | 決定 |
|---|---|
| Q1 | 正式ランタイムは **Go**（stdlib のみ・ランタイム third-party 依存ゼロ） |
| Q2 | secret 検出はデフォルト block、`--allow-secrets` で明示 override |
| Q3 | 最初の公開範囲は CLI / session / guardrails（viewer は後続） |
| Q4 | 未知の session schemaVersion は明確なエラーで reject |
| Q5 | LICENSE は **MIT** |

既存の探索実装（issue #3 の Python worktree、issue #8 の Node worktree）は**仕様・テスト期待値の供給源**としてのみ扱い、コードは採用しない。

### Issue ツリー

| Wave | Issue | 内容 | 依存 |
|---|---|---|---|
| 0 | #9 | Go scaffolding / CI / AGENTS.md / LICENSE(MIT) | なし |
| 1 | #10 | unified diff parser（表示モデル） | #9 |
| 1 | #11 | guardrails 5パッケージ（escape/paths/privacy/secrets/perf） | #9 |
| 2 | #12 | session schema v1 / store / legacy 読み取り | #9, #11 |
| 2 | #13 | noise / risk 検出エンジン | #9, #10 |
| 3 | #14 | `sentinel diff` capture CLI + gitio | #10, #12, #11, #13 |
| 3 | #15 | localhost viewer server + session API | #10, #12, #11 |
| 4 | #16 | viewer frontend MVP | #15 |
| 4 | #17 | review state model + 永続化 API | #12, #15 |
| 5 | #18 | syntax highlight + word-level 強調 | #10, #16 |
| 5 | #19 | /sentinel 起動導線（Codex 連携） | #14, #15 |
| 5 | #7 | Markdown export | #12, #11（review 反映は #17 後） |
| 6 | #4 | triage UI（hide/collapse/pin/filter） | #13, #16, #17 |
| 6 | #5 | review workspace UI | #17, #16 |
| 6 | #6 | Codex fix prompt + re-review 連鎖 | #17, #14 |
| 6 | #20 | Codex/Claude agent 出力アダプタ | #14 |

既存 Issue の位置づけ: #2 = overlay UX の umbrella（子: #15 #16 #18 #19）/ #3 = foundation の umbrella（子: #10 #12 #14 #20）/ #8 = hardening の umbrella（子: #11、enforcement は各実装 Issue 内）。

### 実装エージェントへの指示

1. 担当 Issue の本文（設計書）と、本 Issue の「共通アーキテクチャ基準書」を**必ず両方読む**こと。
2. 基準書と担当設計書が矛盾する場合は、作業を止めて Issue コメントで報告すること（勝手に裁定しない）。
3. 所有ファイル以外を変更しないこと。依存 Issue が未マージの場合は着手しないこと。

---

## 共通アーキテクチャ基準書



# Sentinel 共通アーキテクチャ基準書 v1.0 (2026-07-02)

全Issueの設計・実装が従う共通契約。各Issue設計はこの基準書と矛盾してはならない。
矛盾が必要な場合は設計側に「基準書からの逸脱」節を設けて理由を明記し、人間承認を得る。

## 0. 決定事項（Architecture Decision Record）

| ID | 決定 | 理由 |
|---|---|---|
| ADR-1 | 正式ランタイムは **Go**（ユーザー決定 2026-07-02、Q1=C） | 静的型+コンパイラ+gofmt で弱い推論エージェントのミスを機械検出。単一バイナリ配布。html/template の自動エスケープ |
| ADR-2 | **ランタイム third-party 依存ゼロ**。Go 標準ライブラリのみで実装する | サプライチェーン安全・レビュー容易性。例外は frontend にベンダリングする highlight.js のみ（Issue H、SHA-256 照合手順つき） |
| ADR-3 | 既存 #3 worktree（Python）と #8 worktree（Node）のコードは**採用しない**。仕様・テスト期待値の供給源としてのみ参照 | 単一ランタイム原則（R1）。二重実装は enforcement バイパスを生む |
| ADR-4 | secret 検出はデフォルト **block**、明示 override（`--allow-secrets`）で解除（Q2=B） | ユーザー既決 |
| ADR-5 | 未知の schemaVersion は**明確なエラーで reject**（Q4=A） | ユーザー既決 |
| ADR-6 | raw patch は session JSON に埋め込まず **`raw.patch` 別ファイル**にバイト列そのまま保存 | byte-for-byte 保全（R3/R4）。JSON エスケープによる曖昧さ排除。大容量時のメモリ抑制 |
| ADR-7 | 表示モデル（file/hunk/line）は**永続化せず、ロード時に raw.patch から再計算** | parser を唯一の真実にする。派生データの乖離を構造的に防ぐ。session.json には file 単位メタ（統計・ラベル）のみ保持 |
| ADR-8 | Viewer は localhost 専用 + **ランダムトークン認証**（URL で 1 回受け渡し→Cookie 化） | 同一マシン他ユーザー/他プロセスからの diff 読み取りを防ぐ |
| ADR-9 | frontend はビルドステップなしの vanilla JS（ES modules）、`go:embed` で配布 | ツールチェーン事故の排除。単一バイナリ配布の維持 |
| ADR-10 | 外部ネットワーク送信機能は MVP に**存在しない**（テレメトリなし、AI 要約なし）。将来追加時も `privacy.Policy.AllowExternal`（default false）ゲート必須 | R5。local-first の核 |

## 1. 固定識別子・定数

| 項目 | 値 |
|---|---|
| Go module | `github.com/Saber5656/Sentinel` |
| Go バージョン | go.mod に `go 1.24`（それ以降のパッチで開発可） |
| バイナリ名 | `sentinel`（`cmd/sentinel`） |
| session ディレクトリ | `<git root>/.sentinel/sessions/<id>/` |
| 旧互換（読み取り専用） | `<git root>/.sentineldiff/sessions/<id>.json` |
| Viewer デフォルト | `127.0.0.1:4687`（使用中なら +1 ずつ最大 4699 まで試行） |
| session ID 形式 | `YYYYMMDDTHHMMSSZ-xxxxxx`（UTC 時刻 + crypto/rand 由来 hex 6 桁）。正規表現 `^[0-9]{8}T[0-9]{6}Z-[0-9a-f]{6}$` |
| schemaVersion | `1`（int） |
| 時刻 | 保存はすべて UTC の RFC3339（`time.Now().UTC()`） |
| exit code | 0=成功 / 1=実行時エラー / 2=usage エラー / 3=secret block |

## 2. リポジトリレイアウト（Issue A が作成、以後全員がこれに従う）

```text
go.mod                        # module github.com/Saber5656/Sentinel / go 1.24
cmd/sentinel/main.go          # 薄い entrypoint。os.Exit(cli.Run(os.Args[1:], os.Stdout, os.Stderr))
internal/cli/                 # サブコマンド dispatch（stdlib flag のみ。cobra 等禁止）
  cli.go                      # func Run(args []string, stdout, stderr io.Writer) int
  diff.go serve.go review.go export.go integrate.go version.go
internal/diffparse/           # unified diff parser（純粋・I/O なし）        … Issue B
internal/intraline/           # word-level 差分 segment（純粋）              … Issue H
internal/session/             # schema v1 / store / legacy 読み取り          … Issue C
internal/config/              # .sentinel/config.json                        … Issue C
internal/gitio/               # git サブプロセス wrapper                     … Issue D
internal/guardrails/escape/   # HTML/Markdown エスケープ・パス秘匿           … Issue E
internal/guardrails/paths/    # session ID / パス検証                        … Issue E
internal/guardrails/privacy/  # 外部送信 opt-in・bind 検証                   … Issue E
internal/guardrails/secrets/  # secret 検出                                  … Issue E
internal/guardrails/perf/     # diff サイズ分類                              … Issue E
internal/noise/               # noise / risk ラベル判定（純粋）              … Issue J
internal/reviewstate/         # review decision / comment / checklist 操作   … Issue K
internal/export/              # Markdown export                              … #7
internal/fixprompt/           # Codex 修正依頼生成                           … #6
internal/agentlog/            # Codex/Claude 出力からの diff 抽出            … Issue L
internal/viewer/              # HTTP server / API / middleware               … Issue F
  server.go router.go middleware.go api.go auth.go
  static/                     # go:embed する frontend                       … Issue G/H
    index.html app.css
    js/main.js js/api.js js/state.js js/render.js js/keyboard.js js/dom.js
    vendor/highlight.min.js vendor/highlight.LICENSE                        … Issue H
integrations/codex/sentinel-prompt.md   # /sentinel 用プロンプト             … Issue I
docs/                         # 既存。設計・仕様ノート
.github/workflows/ci.yml      # CI ゲート                                    … Issue A
AGENTS.md CONTRIBUTING.md README.md .gitignore .golangci.yml Makefile        … Issue A
```

原則: `internal/` 配下のみ（外部 import API を公開しない）。パッケージ間依存は「下向きのみ」:
`cli → (session, gitio, guardrails/*, diffparse, viewer, export, fixprompt, agentlog, noise, reviewstate, version)`、
`viewer → (session, diffparse, intraline, guardrails/*, noise, reviewstate, version)`、
`session → guardrails/paths`、`export → (session, diffparse, guardrails/*, version)`。
`internal/version/` は `var Version = "dev"` と `func String() string`（debug.ReadBuildInfo fallback）だけを持つ共有パッケージ（Issue A 所有。cli と export が import する。Version 変数の二重定義を禁止）。
`diffparse / intraline / noise / guardrails/*` は純粋層（I/O なし・ネットワークなし）。
純粋層の依存規則: `guardrails/*` と `diffparse` は他の internal パッケージへ依存禁止。
`intraline` と `noise` は **`diffparse` の型のみ** import 可（それ以外の internal 依存は禁止）。

## 3. Session schema v1（Issue C が所有。他 Issue は変更禁止・追記は C への PR で）

### 3.1 ストレージレイアウト

```text
<git root>/.sentinel/
  .gitignore          # 内容は "*\n"（自己 ignore。git 管理に混入させない）
  config.json         # 任意。無ければデフォルト
  sessions/<id>/
    session.json      # 0600
    raw.patch         # 0600。入力バイト列そのまま（改変・正規化・エスケープ禁止）
```

ディレクトリは 0700、ファイルは 0600。書き込みは「同一ディレクトリに `.tmp-<crypto/rand hex8>` を書いて `os.Rename`」の原子的手順のみ。

### 3.2 Go 構造体（JSON タグ = 正式なキー名。camelCase）

```go
package session

const SchemaVersion = 1

type Session struct {
    SchemaVersion int             `json:"schemaVersion"`
    ID            string          `json:"id"`
    CreatedAt     time.Time       `json:"createdAt"`            // UTC
    Source        Source          `json:"source"`
    Repo          RepoMeta        `json:"repo"`
    RawPatch      RawPatchMeta    `json:"rawPatch"`
    Files         []FileMeta      `json:"files"`                // capture 時に導出、ラベルを永続化
    Guardrails    GuardrailsMeta  `json:"guardrails"`
    Review        ReviewState     `json:"review"`               // Issue K が意味論を所有
    Parent        string          `json:"parentSessionId,omitempty"` // #6 re-review 連鎖
    Legacy        bool            `json:"legacy,omitempty"`     // 旧 .sentineldiff 由来
}

type Source struct {
    Kind    string `json:"kind"`             // "stdin"|"file"|"git-diff"|"git-show"|"agent-codex"|"agent-claude"
    Detail  string `json:"detail,omitempty"` // 例: 相対ファイル名、"base...head"、"--staged"
    Agent   string `json:"agent,omitempty"`
    TaskRef string `json:"taskRef,omitempty"`
}

type RepoMeta struct {
    Root      string `json:"root"`                // ローカル絶対パス（ローカル専用情報。export 時は必ず秘匿）
    Branch    string `json:"branch,omitempty"`
    HeadSHA   string `json:"headSha,omitempty"`
    BaseRef   string `json:"baseRef,omitempty"`
    HeadRef   string `json:"headRef,omitempty"`
    RemoteURL string `json:"remoteUrl,omitempty"` // userinfo（認証情報）除去済みであること
    Dirty     bool   `json:"dirty,omitempty"`
    Scope     string `json:"scope,omitempty"`     // "uncommitted"|"staged"|"range"|"commit"|"external"
}

type RawPatchMeta struct {
    File      string `json:"file"`      // 常に "raw.patch"
    SHA256    string `json:"sha256"`    // hex
    SizeBytes int64  `json:"sizeBytes"`
    LineCount int    `json:"lineCount"`
}

type FileMeta struct {
    Path        string   `json:"path"`              // 新パス（削除時は旧パス）
    OldPath     string   `json:"oldPath,omitempty"` // rename/copy 時のみ
    ChangeKind  string   `json:"changeKind"`        // "added"|"deleted"|"modified"|"renamed"|"copied"|"binary"|"mode"|"submodule"
    Additions   int      `json:"additions"`
    Deletions   int      `json:"deletions"`
    NoiseLabels []string `json:"noiseLabels,omitempty"` // Issue J の語彙
    RiskLabels  []string `json:"riskLabels,omitempty"`  // Issue J の語彙
}

type GuardrailsMeta struct {
    SizeClass      string          `json:"sizeClass"`               // "normal"|"warn"|"large"
    SecretFindings []SecretFinding `json:"secretFindings,omitempty"`
    SecretsBlocked bool            `json:"secretsBlocked"`
    SecretsAckAt   *time.Time      `json:"secretsAckAt,omitempty"`  // --allow-secrets 承認時刻
    Captured       CapturedPolicy  `json:"captured"`
}

type SecretFinding struct {
    RuleID string `json:"ruleId"`
    Path   string `json:"path"`
    Line   int    `json:"line"`   // raw.patch 内の行番号（1 始まり）
    Masked string `json:"masked"` // 生値を含めてはならない
}

type CapturedPolicy struct {
    Telemetry       bool `json:"telemetry"`       // 常に false
    ExternalAllowed bool `json:"externalAllowed"` // MVP は常に false
}

// ReviewState は Issue K が意味論を所有（FixRequests のみ #6 が所有）。schema 枠だけ v1 で予約する。
type ReviewState struct {
    Decisions   map[string]FileDecision  `json:"decisions,omitempty"` // key: FileMeta.Path
    Comments    []Comment                `json:"comments,omitempty"`
    Checklist   []ChecklistItem          `json:"checklist,omitempty"`
    FileView    map[string]FileViewState `json:"fileView,omitempty"`  // hidden/collapsed/pinned/noise 上書き
    FixRequests []FixRequest             `json:"fixRequests,omitempty"` // #6 Codex 修正依頼の履歴
    UpdatedAt   *time.Time               `json:"updatedAt,omitempty"`
}
type FixRequest struct {
    ID         string    `json:"id"`         // Comment.ID と同じ生成規則
    CreatedAt  time.Time `json:"createdAt"`
    CommentIDs []string  `json:"commentIds"`
    Text       string    `json:"text"`       // 生成した修正依頼全文（secret gate 通過済みのみ保存）
}
type FileDecision struct {
    State     string    `json:"state"` // "approved"|"needs-change"|"question"|"ignored"|"not-reviewed"
    UpdatedAt time.Time `json:"updatedAt"`
}
type Comment struct {
    ID        string    `json:"id"`             // session ID と同形式の生成規則（時刻+rand hex6）
    Path      string    `json:"path"`
    HunkIndex int       `json:"hunkIndex"`      // -1 = file 全体
    Line      int       `json:"line,omitempty"` // 新側行番号。0 = hunk 全体
    Body      string    `json:"body"`
    Resolved  bool      `json:"resolved"`
    CreatedAt time.Time `json:"createdAt"`
}
type ChecklistItem struct {
    ID    string `json:"id"`
    Title string `json:"title"`
    Done  bool   `json:"done"`
    Auto  bool   `json:"auto"` // 自動生成項目か
}
type FileViewState struct {
    Hidden        bool   `json:"hidden,omitempty"`
    Collapsed     bool   `json:"collapsed,omitempty"`
    Pinned        bool   `json:"pinned,omitempty"`
    NoiseOverride string `json:"noiseOverride,omitempty"` // "none"（ノイズ扱い解除）またはラベル名の強制付与
}
```

### 3.3 ロード規則

1. `guardrails/paths.ValidateSessionID(id)` を最初に呼ぶ。失敗なら即エラー。
2. `session.json` を読み、まず `schemaVersion` のみ確認。`!= 1` なら
   `unsupported session schema version %d (this build supports 1)` で reject（ADR-5）。
3. 未知 JSON フィールドは**許容**する（同一メジャー内の前方互換のため）。`DisallowUnknownFields` は使わない。
4. raw.patch 読み込み後、SHA-256 を `RawPatch.SHA256` と照合。不一致は「破損」エラー。
5. legacy（`.sentineldiff/sessions/<id>.json`）は読み取り専用。v1 構造体へ in-memory 変換し `Legacy: true`。書き戻し禁止。

## 4. パッケージ公開 API 契約（シグネチャ固定。所有 Issue 以外は変更禁止）

### 4.1 internal/diffparse（Issue B 所有）

```go
type Options struct {
    MaxBytes     int64 // 0 → 200 MiB。超過で ErrTooLarge
    MaxLineBytes int   // 0 → 1 MiB。超過行は打ち切り、Diff.Warnings に記録
}
func Parse(r io.Reader, o Options) (*Diff, error)

type ChangeKind string // "added","deleted","modified","renamed","copied","binary","mode","submodule"
type LineKind byte     // Context=' ', Add='+', Del='-', NoNewline='\'

type Diff struct {
    Files          []*FileDiff
    TotalAdditions int
    TotalDeletions int
    Warnings       []string // 復旧可能な異常（不正 hunk header の読み飛ばし等）
}
type FileDiff struct {
    OldPath, NewPath   string // git の a/ b/ prefix を除去した repo 相対。無い側は ""
    ChangeKind         ChangeKind
    OldMode, NewMode   string
    SimilarityIndex    int
    IsBinary           bool
    Hunks              []*Hunk
    Additions, Deletions int
}
type Hunk struct {
    OldStart, OldCount, NewStart, NewCount int
    SectionHeading string // "@@ ... @@ func foo()" の末尾部
    Lines          []Line
}
type Line struct {
    Kind   LineKind
    Content string // 先頭マーカー(+/-/space)を除いた本文。改行を含まない
    OldNo  int     // 0 = 該当なし
    NewNo  int
}
```

必須挙動: `bufio.Reader`（`Scanner` 禁止・64KiB 制限のため）/ hunk header 正規表現
`^@@ -([0-9]+)(?:,([0-9]+))? \+([0-9]+)(?:,([0-9]+))? @@(.*)$` / `\ No newline at end of file` /
rename・copy・mode・binary・submodule 検出 / C クオートされたパス（`"a/b c.txt"`）のデコード /
不明行はエラーにせず Warnings に集約して継続。

### 4.2 internal/session（Issue C 所有）

```go
func NewID(now time.Time) string                  // now.UTC().Format("20060102T150405Z") + "-" + randHex(6)
func ResolveRoot(repoRoot string) string          // filepath.Join(repoRoot, ".sentinel")
func Save(sentinelDir string, s *Session, rawPatch []byte) error
func Load(sentinelDir, id string) (*Session, []byte, error)   // raw.patch も返す
func List(sentinelDir string) ([]Summary, int, error)         // createdAt 降順。int は読めず skip した数
func LoadLegacy(repoRoot, id string) (*Session, []byte, error)
func ListLegacy(repoRoot string) ([]Summary, int, error)

type Summary struct {
    ID string; CreatedAt time.Time; SourceKind string; Branch string
    Files int; Additions int; Deletions int
    SizeClass string; SecretsBlocked bool; Legacy bool
}
```

### 4.3 internal/gitio（Issue D 所有）

```go
type SpecKind string // "uncommitted","staged","range","commit"
type Spec struct {
    Kind  SpecKind
    Base, Head string // Kind=="range" のみ。三点 diff（merge-base 比較）: git diff base...head
    Commit string     // Kind=="commit" のみ
    Paths  []string   // 空 = 全体。必ず "--" の後に置く
}
func Diff(ctx context.Context, repoDir string, spec Spec) ([]byte, error)
func Info(ctx context.Context, dir string) (Meta, error)
type Meta struct {
    Root string; Branch string; HeadSHA string
    RemoteURL string // userinfo 除去済み
    Dirty bool
}
func ValidateRef(ref string) error // ^[A-Za-z0-9._/@^~+-]+$ かつ先頭 '-' 禁止・".." 含み禁止・最長 256
```

固定 git 引数: `git -C <dir> diff --no-color --no-ext-diff --no-textconv --find-renames --full-index`。
`exec.CommandContext` のみ（シェル経由禁止）。デフォルトタイムアウト 60 秒。出力上限 = perf.MaxBytes。

### 4.4 internal/guardrails/*（Issue E 所有）

```go
// escape
func HTML(s string) string                          // html.EscapeString の薄い wrapper
func MarkdownFence(content string) string           // 内容中の最長バッククォート連続+1（最低3）の fence 文字列を返す
func RedactRepoPath(p, repoRoot string) string      // 絶対パス→repo 相対。repo 外は "<external>"

// paths
func ValidateSessionID(id string) error              // 正規表現完全一致のみ
func SafeJoin(root string, elem ...string) (string, error)
// SafeJoin 規則: 各 elem に NUL・'\\' が含まれたら error。join 後 filepath.Clean し、
// filepath.IsLocal(rel) でない（"..” 脱出・絶対パス）なら error。返り値は root 配下の絶対パス。

// privacy
type Policy struct{ AllowExternal bool }             // ゼロ値 = すべて禁止
func Default() Policy                                // {AllowExternal: false}
func ValidateBindAddr(host string, allowNonLocal bool) error // "127.0.0.1","::1","localhost" 以外は allowNonLocal 必須

// secrets
type Finding struct{ RuleID, Path string; Line int; Masked string }
func ScanPatch(raw []byte) []Finding                 // +++ ヘッダで Path を追跡。全行を走査
func Mask(s string) string                           // 先頭4文字 + "…(" + 総文字数 + " chars)"

// perf
type SizeClass string // "normal","warn","large"
const (
    WarnBytes  = 1 << 20;  LargeBytes = 10 << 20; MaxBytes = 200 << 20
    WarnFiles  = 100;      LargeFiles = 1000
    WarnLines  = 10_000;   LargeLines = 100_000
)
func Classify(sizeBytes int64, files, changedLines int) SizeClass // いずれか1軸でも閾値超えで昇格
```

secret ルール表（v1 固定。追加は Issue E への PR でのみ）:

| RuleID | 検出 | 備考 |
|---|---|---|
| `private-key` | 行に `-----BEGIN ` と ` PRIVATE KEY-----` を含む | |
| `github-token` | `\b(ghp\|gho\|ghu\|ghs\|ghr)_[A-Za-z0-9]{36,}\b` または `\bgithub_pat_[A-Za-z0-9_]{22,}\b` | |
| `aws-access-key` | `\b(AKIA\|ASIA)[0-9A-Z]{16}\b` | |
| `anthropic-key` | `\bsk-ant-[A-Za-z0-9-]{20,}\b` | openai-key より先に評価し、同一マッチ範囲は openai-key を抑止 |
| `openai-key` | `\bsk-[A-Za-z0-9_-]{20,}\b` | RE2 に lookahead は無い。上記の順序制御で対応 |
| `slack-token` | `\bxox[baprs]-[A-Za-z0-9-]{10,}\b` | |
| `jwt` | `\beyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\b` | |
| `env-file` | 対象ファイル basename が `.env` または `.env.*` かつ行が `^[A-Z0-9_]{2,}=.{8,}` | 値が `changeme|example|dummy|xxx|<`, `$` 始まりなら除外 |

block 挙動（ADR-4）: findings が 1 件以上 → `SecretsBlocked=true` で session は保存する（診断のため喪失させない）。
Viewer 表示・raw 表示・export は `--allow-secrets`（または保存済み `SecretsAckAt`）が無い限り拒否し、exit code 3。
config `secrets.disabledRules` で誤検知ルールを repo 単位で無効化できる。

### 4.5 internal/intraline（Issue H 所有）

```go
type Segment struct{ Start, End int; Changed bool }  // Line.Content へのバイトオフセット [Start,End)
func DiffLine(oldLine, newLine string) (oldSegs, newSegs []Segment)
// トークン化: [unicode Letter|Digit|'_'] の連続 = 1 トークン、その他は 1 文字 = 1 トークン
// LCS を DP で計算。行 > 2000 bytes またはトークン > 300 の場合は nil（=行全体強調）を返す
func PairLines(h *diffparse.Hunk) [][2]int // hunk 内の Del 連続塊と Add 連続塊を index 順に対応付け
```

### 4.6 internal/viewer（Issue F 所有）HTTP 契約

| Method/Path | 内容 | 認可 |
|---|---|---|
| GET `/auth?token=<t>` | token 照合（constant-time）→ `Set-Cookie: sentinel_auth=<t>; HttpOnly; SameSite=Strict; Path=/` → `/` へ 303 | token のみ |
| GET `/` , `/s/<id>` | index.html（embed） | Cookie |
| GET `/static/…` | embed アセットのみ（ディレクトリ列挙なし） | Cookie |
| GET `/api/sessions` | `[]session.Summary` | Cookie |
| GET `/api/sessions/{id}` | session.json 内容 | Cookie |
| GET `/api/sessions/{id}/diff?file=<idx>` | 指定 file の hunk/line JSON（遅延パース。intraline segment 含む） | Cookie + secret gate |
| GET `/api/sessions/{id}/raw` | raw.patch（`text/plain; charset=utf-8`） | Cookie + secret gate |
| POST `/api/sessions/{id}/review` | review 操作（Issue K で定義する op payload） | Cookie + CSRF ヘッダ |

middleware（全ルート・この順序で）:
1. bind は `privacy.ValidateBindAddr` 通過済みのアドレスのみ
2. Host ヘッダ検証: `127.0.0.1[:port]` / `localhost[:port]` / `[::1][:port]` 以外は 421
3. 認証: `/auth` 以外は Cookie `sentinel_auth` と server token の constant-time 比較（`crypto/subtle`）
4. POST は `Origin` ヘッダが self（`http://127.0.0.1:<port>` 等）であること + `X-Sentinel-Csrf: 1` ヘッダ必須
5. 応答ヘッダ固定: `Content-Security-Policy: default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self'; connect-src 'self'`、`X-Content-Type-Options: nosniff`、`Referrer-Policy: no-referrer`、`Cache-Control: no-store`
6. CORS ヘッダはいかなる場合も**返さない**（same-origin のみ）

エラー応答は `{"error":{"code":"...","message":"..."}}`。session id は必ず `ValidateSessionID` 後に使用。

`GET /api/sessions/{id}/diff?file=<idx>` の応答形式（F/G/H はこれに固定）:

```json
{
  "file": { …FileMeta… },
  "hunks": [
    {
      "header": "@@ -1,5 +1,7 @@",
      "sectionHeading": "func main()",
      "lines": [
        { "k": " ", "c": "line content", "on": 1, "nn": 1 },
        { "k": "-", "c": "old",  "on": 2, "nn": 0,
          "parts": [ { "t": "unchanged", "c": false }, { "t": "old", "c": true } ] },
        { "k": "+", "c": "new",  "on": 0, "nn": 2,
          "parts": [ { "t": "unchanged", "c": false }, { "t": "new", "c": true } ] }
      ]
    }
  ]
}
```

`k` は `" "`,`"+"`,`"-"`,`"\\"`。`parts` は Issue H 導入後の任意フィールドで、**行本文をテキスト片に分割済み**の配列
（`t`=テキスト、`c`=変更部分か）。Go 側 `intraline.Segment` はバイトオフセットだが、**API 層で必ずテキスト片へ変換**する。
JS 側でのオフセット計算（UTF-16 と UTF-8 の不一致事故）を構造的に禁止するため、オフセットを JSON に出してはならない。

### 4.7 CLI 契約（internal/cli。dispatch は Issue A、各サブコマンドは各 Issue）

```text
sentinel version
sentinel diff [--staged | --base <ref> --head <ref> | --commit <sha> | --file <path> | --stdin
               | --agent-log <file|-> --agent codex|claude]
              [--open] [--session <id>] [--list] [--json]
              [--allow-secrets] [--agent <name>] [--task-ref <s>] [--follow-up <parent-id>]
   引数なし = uncommitted（git diff HEAD 相当。staged+unstaged）
   --session <id> --open = 既存 session を in-process serve + browser open で再表示
sentinel serve [--port <n>] [--bind <addr>] [--allow-nonlocal-bind] [--session <id>] [--open]
sentinel review <list|comment|decide|resolve|check|fix-prompt|history> …   # Issue K（fix-prompt/history は #6）
sentinel export <session-id> [--format pr|vault] [--out <file>] [--force] [--allow-secrets]   # #7
sentinel integrate codex [--prompts-dir <dir>] [--remove] [--force]  # Issue I
```

`internal/cli.Run` の正式シグネチャは `func Run(args []string, stdin io.Reader, stdout, stderr io.Writer) int`
（`--stdin` / `--agent-log -` のテスト容易性のため。`os.Stdin` 直接参照は main.go の1箇所のみ）。

`--json` 時は stdout に JSON のみ（人間向けメッセージは stderr）。
capture 成功時の標準出力（human）: 統計サマリ + 再表示コマンド `sentinel diff --session <id>`。

## 5. セキュリティ標準（R1〜R10 の Go 具体化）

| R | 要件 | 実装上の義務 |
|---|---|---|
| R1 | 単一ランタイム | Go のみ。サブプロセスは `git` と（--open 時の）`open`/`xdg-open` のみ許可 |
| R2 | `.sentinel/sessions/` 正、旧は読み取り専用 | LoadLegacy は書き込み API を持たない |
| R3/R4 | raw patch byte 保全・非エスケープ | raw.patch 別ファイル。エスケープは表示/エクスポート境界のみ |
| R5 | no telemetry / 外部は opt-in | 外部送信コードを書かない。`net/http` の Client 使用は禁止（server 用途のみ許可） |
| R6 | localhost bind | `ValidateBindAddr` を経ない Listen 禁止 |
| R7 | パス・ID 検証 | `ValidateSessionID` / `SafeJoin` / `ValidateRef` を境界の最初に呼ぶ |
| R8 | untrusted テキストのエスケープ | frontend: `textContent`/`createElement` のみ（innerHTML 禁止。唯一の例外は highlight.js 出力、Issue H の定義に従う）。server: `html/template` 自動エスケープ |
| R9 | secret block | ADR-4 のとおり。findings に生値を入れない |
| R10 | large diff | `perf.Classify` を capture で必ず実行。warn 以上は viewer 初期表示を全 collapse + 遅延ロード |

### 全 Issue 共通の禁止事項（各 Issue 本文にも再掲する）

| 禁止 | 代替 |
|---|---|
| go.mod への依存追加 | stdlib。例外は Issue H の vendored highlight.js（go.mod 外） |
| `exec.Command("sh", "-c", …)` / 文字列結合コマンド | 固定 argv の `exec.CommandContext` |
| `bufio.Scanner` で diff/patch を読む | `bufio.Reader.ReadString('\n')` |
| `math/rand` による ID・token 生成 | `crypto/rand` |
| innerHTML / insertAdjacentHTML / document.write / eval | textContent・createElement（例外は Issue H 定義の 1 箇所のみ） |
| `http.FileServer(http.Dir(...))` | `go:embed` + 明示ルート |
| 0644 での session 書き込み | 0600/0700 + 原子的 rename |
| 検証なしで git 引数へユーザー入力 | `ValidateRef` + `--` 区切り |
| ローカル絶対パスの export 出力 | `RedactRepoPath` |
| `time.Now()` のローカル時刻保存 | `time.Now().UTC()` |
| fmt.Sprintf での HTML/URL 組み立て | html/template / net/url |

## 6. Guardrail enforcement matrix（どの境界で何を呼ぶか）

| 境界 | 必須呼び出し |
|---|---|
| capture（Issue D） | `perf.Classify` → `secrets.ScanPatch` → `session.Save`（0600/0700・原子的）→ block 時 exit 3 |
| load / reopen | `paths.ValidateSessionID` → schemaVersion 検査 → SHA-256 照合 |
| viewer（Issue F） | bind 検証・Host 検証・token 認証・CSRF・CSP・secret gate・`ValidateSessionID` |
| frontend（Issue G/H） | textContent 原則。API から来た文字列を DOM 構築以外に使わない |
| export（#7） | secret gate（`--allow-secrets` 必須）→ `RedactRepoPath` → `MarkdownFence` |
| fix prompt（#6） | export と同じ gate（Codex へ渡す文章に secret を混ぜない） |
| agent adapter（Issue L） | 抽出結果も通常 capture と同一パイプライン（guardrails を素通りさせない） |

## 7. テスト・CI 標準（Issue A が CI を作り、全 Issue が従う）

| ゲート | コマンド | 基準 |
|---|---|---|
| フォーマット | `test -z "$(gofmt -l .)"` | 差分ゼロ |
| 静的検査 | `go vet ./...` | エラーゼロ |
| lint | `golangci-lint run`（設定は Issue A が提供: errcheck, staticcheck, gosec, revive, govet） | エラーゼロ |
| テスト | `go test -race -cover ./...` | 全パス。`internal/*` の新規パッケージは line coverage 80% 以上 |
| 脆弱性 | `govulncheck ./...` | 既知脆弱性ゼロ（stdlib 由来は Go 更新で対応） |

テスト規約: table-driven / `testdata/` に golden ファイル / ネットワークアクセス禁止（viewer テストは `httptest` + `127.0.0.1`）/
`t.TempDir()` を使い repo を汚さない / セキュリティ要件（R7/R8/R9）はそれぞれ**攻撃入力を含む否定テスト**を必ず持つ
（例: `../../etc/passwd`、`%2e%2e%2f`、`<script>`、`javascript:`、10MiB 超入力、`-upload-pack=…` 風 ref）。
fuzz: `FuzzParse`（diffparse）、`FuzzValidateSessionID`、`FuzzSafeJoin` の seed corpus をコミット（CI では通常テストのみ、fuzz は手動/nightly）。

## 8. Issue ツリーと所有権

| Issue | タイトル（英） | 親 | 依存（ブロック元） | 所有パッケージ |
|---|---|---|---|---|
| A | Foundation: Go project scaffolding, CI gates, and agent implementation rules | #1 | なし | cmd/, internal/cli(骨格), CI, AGENTS.md |
| B | Foundation: Unified diff parser producing the file/hunk/line display model | #3 | A | internal/diffparse |
| E | Hardening: guardrails packages (escape, paths, privacy, secrets, perf) | #8 | A | internal/guardrails/* |
| C | Foundation: Session schema v1, durable store, and legacy migration | #3 | A, E | internal/session, internal/config |
| J | Review focus: noise and risk detection engine | #4 | A, B | internal/noise |
| D | Foundation: `sentinel diff` capture CLI with git integration | #3 | B, C, E(, J: ラベル付与) | internal/gitio, internal/cli/diff.go |
| F | Viewer: localhost-only HTTP server and session API | #2 | C, E, B | internal/viewer(サーバ側) |
| G | Viewer: frontend MVP (file list, diff pane, keyboard navigation) | #2 | F | internal/viewer/static |
| H | Viewer: syntax highlighting and word-level diff emphasis | #2 | B, G | internal/intraline, static/vendor |
| I | UX: /sentinel launcher and Codex integration flow | #2 | D, F | integrations/codex, cli/integrate.go |
| K | Review: review state model and persistence API | #5 | C, F | internal/reviewstate, viewer POST |
| L | Capture: Codex/Claude agent output adapter | #3 | D | internal/agentlog |
| #4 追記 | triage UI（hide/collapse/pin/filter + 永続化） | #1 | J, G, K | static(js/state, render 拡張) |
| #5 追記 | review workspace UI | #1 | K, G | static 拡張 |
| #6 追記 | fix prompt 生成 + re-review 連鎖 | #1 | K, D | internal/fixprompt |
| #7 追記 | Markdown export | #1 | C, E(, K) | internal/export, cli/export.go |

実装 Wave（並列実行の目安）: Wave0=A → Wave1=B,E → Wave2=C,J → Wave3=D,F → Wave4=G,K → Wave5=H,I,#7 → Wave6=#4,#5,#6,L。

## 9. Issue 設計書の必須構成（テンプレート）

```markdown
## 背景 / 目的
## スコープ（やること）
## スコープ外（やらないこと・他 Issue の所有物）
## 依存関係
## 所有するファイル・パッケージ（新規作成する全ファイルの一覧）
## 設計
### データ構造 / API（Go シグネチャ。基準書 §4 との対応を明記）
### 処理フロー（ステップ列挙）
### エラー処理（エラー種別 × メッセージ × exit code/HTTP status）
### セキュリティ要件（共通 R 参照 + この Issue 固有）
## 実装手順（番号付き。ファイル単位で「何を作り、何をテストするか」）
## テスト計画（必須テストケース表: テスト名 / 入力 / 期待結果。攻撃ケースを含む）
## 受け入れ基準（Definition of Done）
## 検証コマンド
## 禁止事項（共通リスト + Issue 固有）
## 未決事項（あれば。A/B 選択肢つきで人間承認待ちを明示）
## 参考（要件 doc の該当節、関連 Issue、基準書の節番号）
```

執筆ルール:
1. 日本語で書く（識別子・コード・コマンドは英語のまま）。
2. **公開リポジトリに載る**。ローカル絶対パス（/Users/…）、Vault パス、私的情報を書かない。
3. 実装者は推論の弱いエージェントと仮定する。「適宜」「必要に応じて」「よしなに」を禁止。すべての選択に具体的な既定値を与える。
4. セキュリティ境界の関数（検証・エスケープ・認証）は**コピーして使える参照実装**をコード块で載せる。
5. テスト計画には正常系だけでなく攻撃入力・境界値・破損入力を必ず含める。
6. 基準書で確定済みの事項を再決定・変更しない。矛盾に気づいたら「未決事項」に書く。
7. DoD には CI ゲート全通過（§7）と「新規依存ゼロ」を必ず含める。
```
