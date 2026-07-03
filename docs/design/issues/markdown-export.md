## 背景

Sentinelのreview sessionは、画面内で完結するだけではなく、PR説明、作業ログ、Obsidian Vault、チーム共有へ持ち出せる必要がある。

## スコープ

- `sentinel export` でsession summaryをMarkdown出力する
- 変更ファイル一覧、review decision、未解決コメント、risk labelを含める
- 確認済み範囲と未確認範囲を明示する
- PR descriptionに貼りやすい短縮版を出力する
- Vault/task record向けの詳細版を出力する

## export内容候補

- session id / repo / branch / diff scope
- changed files summary
- hidden/collapsed/generated files
- review checklist results
- unresolved comments
- approved files/hunks
- follow-up tasks

## 完了条件

- PR用MarkdownとVault用Markdownを生成できる
- review状態がexportに反映される
- raw patchやsession JSONへの参照を含められる
- export内容だけでレビュー判断の根拠が追える

Parent: #1
Depends on: #5

---

# Issue #7 追記: Markdown export（PR 版 / Vault 版）設計

| 項目 | 内容 |
|---|---|
| 親 Issue | #1 |
| 対象 | #7（本書はこの Issue 本文に追記する。スコープは既存本文と同一） |
| 依存 | Issue C（`internal/session`）、Issue E（`internal/guardrails/escape`, `secrets`）。Issue K は `ReviewState` の型形状のみに依存し、型は基準書 §3.2 で確定済みのため実装順序上のブロック要因ではない（`internal/reviewstate` を import しない） |
| 実装 Wave | Wave5 |
| 所有 | `internal/export`、`internal/cli/export.go` |
| 基準書対応 | §3.2（Session/ReviewState 型）、§4.4（escape）、§4.7（CLI 契約）、§6（enforcement matrix export 行）、ADR-4（secret block）、ADR-6/7（raw patch 分離・再計算） |

## 背景 / 目的

Sentinel のレビューは画面内で完結しない。要件 §6.5 は、PR description・作業ログ・Vault 記録へ
持ち出せる Markdown evidence の生成を P1 要件と定め、Issue #7 本文は「export 内容だけでレビュー
判断の根拠が追える」ことを完了条件にしている。本追記はこの完了条件を満たす具体的な API・
テンプレート本文・エスケープ規約・CLI 契約を確定し、実装者が再解釈の余地なく実装できる状態にする。

## スコープ（やること）

| # | 内容 |
|---|---|
| 1 | `internal/export.Render(s, d, format)` の実装。PR 版 / Vault 版テンプレートの完全な本文 |
| 2 | user text（コメント本文・checklist タイトル）の blockquote エスケープ、テーブルセルの `\|` エスケープ、frontmatter の YAML クォート |
| 3 | secret gate（`SecretsBlocked && SecretsAckAt==nil` → exit 3）と `--allow-secrets` の一度限り override |
| 4 | `sentinel export <session-id> [--format pr\|vault] [--out <file>] [--allow-secrets] [--force]` の実装 |
| 5 | 出力の決定性（同一 session → バイト同一。map 反復順に非依存） |
| 6 | legacy session（`Legacy: true`）の export 対応 |

## スコープ外（やらないこと・他 Issue の所有物）

| 項目 | 所有 |
|---|---|
| `ReviewState` の書き込み・意味論（decision/comment/checklist の作成・更新） | Issue K |
| diff の unified diff parse そのもの | Issue B（`internal/export` は `diffparse.Parse` の**呼び出し元**にならない。パースは `internal/cli/export.go` が行い、結果を `Render` へ渡す） |
| noise/risk ラベルの判定ロジック | Issue J（`internal/export` はラベル文字列を出力するだけで、語彙・判定条件を再定義しない） |
| Codex への修正依頼生成 | #6（`internal/fixprompt`）。ただし secret gate の方針は同一境界として §6 enforcement matrix に従う |
| PR プロバイダ連携（`gh pr diff` 取り込み等） | 要件 §6.5 の P2 項目。本 Issue は Markdown 生成のみで PR API 連携は行わない |
| diff hunk/line の抜粋表示 | 本 Issue では**意図的に含めない**（下記エスケープ規約の節で理由を明記） |

## 依存関係

| 依存先 | 利用する API（基準書 §4） |
|---|---|
| Issue C `internal/session` | `Load`, `LoadLegacy`, `Session` / `ReviewState` / `Comment` / `FileDecision` / `ChecklistItem` / `FixRequest` 型（§3.2） |
| Issue E `internal/guardrails/paths` | `ValidateSessionID` |
| Issue E `internal/guardrails/escape` | `RedactRepoPath` |
| Issue B `internal/diffparse`（`internal/cli/export.go` および `internal/export` 双方） | `Parse`, `Diff` 型 |
| Issue A `internal/version` | `String()`（`Version` の自前複製はしない） |

## 基準書との整合（確定済み。旧「基準書からの逸脱」節）

基準書 §2 の依存表は `export → (session, diffparse, guardrails/*, version)` へ更新済みであり、
`internal/export` が `internal/diffparse` の型（`*diffparse.Diff`）に依存することは正式契約と
なった（旧稿はこれを「逸脱」として人間承認待ちにしていたが、承認済みのため確定事項として扱う）。
理由: メタ表の `+n -n` 合計は ADR-7（表示モデルは raw.patch から再計算する）に従い、
`session.json` に永続化された `FileMeta.Additions/Deletions` の合計ではなく、raw.patch から
新規に parse した `diffparse.Diff.TotalAdditions/TotalDeletions` を正とすることで、export を
「捕獲時点のスナップショット」ではなく「今読める raw.patch の忠実な要約」にするためである。
`d` の役割はこの集計 2 値に限定し、per-file の追加/削除・順序・コメント突合には使わない
（下記「処理フロー」参照）。

同様に基準書 §4.7 の export 行は `--force` を含めて更新済みであり、
`sentinel export <session-id> [--format pr|vault] [--out <file>] [--allow-secrets] [--force]`
が正式な CLI 契約である。

## 所有するファイル・パッケージ（新規作成する全ファイルの一覧）

| ファイル | 内容 |
|---|---|
| `internal/export/export.go` | `Format` 型・定数、`Render`、テンプレート実行（`Version` は自前定義せず `internal/version.String()` を呼ぶ） |
| `internal/export/templates.go` | `sharedBodyTemplateSrc` / `prTemplateSrc` / `vaultTemplateSrc`（raw string 定数） |
| `internal/export/funcmap.go` | `blockquote` / `tableCell` / `yamlQuote` と `FuncMap` |
| `internal/export/viewmodel.go` | `viewModel` 型、`buildViewModel`、各セクション組み立て関数 |
| `internal/export/viewmodel_test.go` | `buildViewModel` のテーブル駆動テスト |
| `internal/export/export_test.go` | golden テスト、決定性テスト、絶対パス不在テスト |
| `internal/export/testdata/golden/pr.md` | PR 版 golden fixture |
| `internal/export/testdata/golden/vault.md` | Vault 版 golden fixture（`exported:` 行はプレースホルダ） |
| `internal/cli/export.go` | `sentinel export` サブコマンド本体 |
| `internal/cli/export_test.go` | `Run()` 経由の table-driven テスト |

## 設計

### データ構造 / API（Go シグネチャ。基準書 §4 との対応を明記）

```go
package export

import (
	"github.com/Saber5656/Sentinel/internal/diffparse"
	"github.com/Saber5656/Sentinel/internal/session"
)

type Format string

const (
	FormatPR    Format = "pr"
	FormatVault Format = "vault"
)

// Render produces portable Markdown review evidence. d must be
// diffparse.Parse(rawPatch) for the same raw.patch bytes that session.Load
// (or LoadLegacy) returned alongside s. Render does not re-verify this
// pairing (session.Load already checks the raw.patch SHA-256 against
// RawPatchMeta.SHA256 before returning); callers outside internal/cli must
// preserve this invariant themselves.
//
// Render is deterministic for format == FormatPR: identical (s, d) always
// produce identical bytes. For format == FormatVault, output is
// deterministic except for the single `exported:` frontmatter line, which
// carries the wall-clock render time (see "決定性" below).
func Render(s *session.Session, d *diffparse.Diff, format Format) ([]byte, error)
```

**バージョン表示は `internal/version` パッケージを import して使う（確定）。** 基準書 §2 は
`internal/version`（`var Version = "dev"` と `func String() string`）を「cli と export が import する」
共有パッケージとして既に定義しており、「Version 変数の二重定義を禁止する」と明記している。
本書の旧稿にあった `internal/export.Version` の自前複製・独立 `-ldflags` パターンは削除する
（二重定義そのものであり基準書違反だったため）。テンプレート内の `{{.Version}}` には
`version.String()` の結果を `buildViewModel` が `viewModel.Version` として渡す。

```go
import "github.com/Saber5656/Sentinel/internal/version"

var nowFunc = time.Now       // テストで固定可能にする（vault の `exported` 行用）

// buildViewModel 内: vm.Version = version.String()
```

### 処理フロー（ステップ列挙）

1. **`internal/cli/export.go`**: フラグ解析 → `paths.ValidateSessionID(sessionID)` →
   `session.Load(sentinelDir, id)`、失敗（NotFound）なら `session.LoadLegacy(repoRoot, id)`
   （Issue D/F と同一のフォールバック順序）。
2. secret gate 判定（下記「エラー処理」参照）。ブロックなら exit 3 でここまでで終了。
3. `diffparse.Parse(bytes.NewReader(rawPatch), diffparse.Options{})` を呼び `*diffparse.Diff`
   を得る（ゼロ値 Options = 既定閾値）。raw.patch の SHA-256 は Load 側で既に照合済みのため
   通常失敗しないが、失敗時は exit 1 で扱う（防御的処理。ADR-7 は「再計算」を要求しており、
   parse をスキップして `FileMeta` の永続値だけで代用することは禁止）。
4. `export.Render(s, d, format)` を呼ぶ。
5. `--out` の有無で出力先を分岐（下記 CLI 契約）。
6. `internal/export.Render` 内部:
   a. `buildViewModel(s, d)` が `s.Files`・`s.Review` の全フィールドを走査し、
      決定的な順序でソート済みの `viewModel`（テンプレートへ渡す最終データ）を構築する。
      **ループ・条件分岐は `buildViewModel` とその配下のセクション組み立て関数（Go コード）
      だけが行い、テンプレート本体には `{{range}}` / `{{if}}` を一切書かない。** 各セクションは
      「既に完成した Markdown 文字列」として `viewModel` のフィールドに入る
      （`vm.ConfirmedSection` のように）。この設計により、空白・改行制御の失敗リスクを
      テンプレート言語からふつうの Go 文字列処理へ移し、`go test` で個別に検証できるようにする。
   b. `tmpl.ExecuteTemplate(&buf, "pr"|"vault", vm)` を実行し `[]byte` を返す。

### `viewModel` とセクション組み立て（`internal/export/viewmodel.go`）

```go
type viewModel struct {
	SessionID, Branch, Scope, SizeClass string
	FileCount, Additions, Deletions     int
	Version                             string

	ReviewSummaryTable        string // "### Review summary" の表本体
	ConfirmedSection          string
	NeedsAttentionSection     string
	UnresolvedCommentsSection string
	SkippedAsNoiseSection     string
	RiskNotesSection          string

	// vault のみ
	FrontmatterTitle, RepoRel, CreatedAt, ExportedAt string
	AllFilesTable, ChecklistSection                  string
	FixRequestsSection, ParentSection, RawPatchRef    string
}

// decision は s.Review.Decisions のエントリが無いファイルを "not-reviewed" として
// 扱う。既知5値（approved/needs-change/question/ignored/not-reviewed）以外の文字列は
// 破損データとみなし "not-reviewed" 扱いにフォールバックする（バケットから漏らさない）。
func decision(s *session.Session, path string) string {
	fd, ok := s.Review.Decisions[path]
	if !ok {
		return "not-reviewed"
	}
	switch fd.State {
	case "approved", "needs-change", "question", "ignored", "not-reviewed":
		return fd.State
	default:
		return "not-reviewed"
	}
}

// sortedUnresolved returns every unresolved comment across the whole
// session, sorted by (path, line, createdAt) as required by 決定性.
func sortedUnresolved(s *session.Session) []session.Comment {
	out := make([]session.Comment, 0, len(s.Review.Comments))
	for _, c := range s.Review.Comments {
		if !c.Resolved {
			out = append(out, c)
		}
	}
	sort.Slice(out, func(i, j int) bool {
		if out[i].Path != out[j].Path {
			return out[i].Path < out[j].Path
		}
		if out[i].Line != out[j].Line {
			return out[i].Line < out[j].Line
		}
		return out[i].CreatedAt.Before(out[j].CreatedAt)
	})
	return out
}

// commentBlock renders one comment as a label paragraph followed by a
// blank line and a blockquote of the body. Used identically for both
// "Needs attention" and "Unresolved comments" (intentional duplication;
// see 充足表).
func commentBlock(c session.Comment) string {
	return fmt.Sprintf("`%s:%d`\n\n%s", c.Path, c.Line, blockquote(c.Body))
}
```

セクション組み立て規則（全 Go 関数、`buildViewModel` から呼ぶ）:

| 関数 | 入力 | 出力ルール |
|---|---|---|
| `buildReviewSummaryTable` | `s.Files`, `s.Review.Decisions` | 5行固定の GFM 表。行順は `approved, needs-change, question, ignored, not-reviewed` 固定。各行のカウントは `decision(s, path)` の集計 |
| `buildConfirmedSection` | `s.Files`（順序維持）, decision | `decision==approved` のファイルを `s.Files` 順に `- \`path\`` で列挙。0件なら `_None._` |
| `buildNeedsAttentionSection` | `s.Files`, `sortedUnresolved` | `decision` が `needs-change`/`question` のファイルを `s.Files` 順に `#### \`path\` — <state>` で見出し化し、その直下に**そのファイルの**未解決コメント（`sortedUnresolved` を path で絞り込んだ部分列。既にソート済みなので再ソート不要）を `commentBlock` で列挙。0件なら見出しの下に `_No unresolved comments._`。対象ファイル自体が0件なら節全体を `_None._` |
| `buildUnresolvedCommentsSection` | `sortedUnresolved(s)` 全件 | ファイルの decision に関係なく**全**未解決コメントを `commentBlock` で列挙（Needs attention との重複は意図的）。0件なら `_None._` |
| `buildSkippedAsNoiseSection` | `s.Files[*].NoiseLabels` | ラベル文字列ごとの出現ファイル数を集計する表 `\| Label \| Files \|`。1ファイルが複数ラベルを持つ場合は各ラベルの数へ加算する（多重カウント）。ラベルはラベル名の文字列昇順でソートする。0件なら `_None._` |
| `buildRiskNotesSection` | `s.Files[*].RiskLabels`, decision | `len(RiskLabels)>0` のファイルを `s.Files` 順に `\| path \| labels(", "区切り) \| decision \|` 表で列挙。0件なら `_None._` |
| `buildAllFilesTable`（vault） | `s.Files` | 全ファイルを `s.Files` 順に `\| path \| changeKind \| decision \|` で列挙（0件は空リポジトリのみで起き得るが、その場合も表ヘッダのみ出力し `_None._` は使わない） |
| `buildChecklistSection`（vault） | `s.Review.Checklist`（**元の順序を維持。再ソートしない**） | 各項目を `**Checklist — done: yes\|no**\n\n<blockquote(Title)>` として列挙。0件なら `_None._` |
| `buildFixRequestsSection`（vault） | `s.Review.FixRequests`（**元の順序を維持**） | `\| ID \| Created at (UTC) \| Comments \|` 表。`Comments` 列は `len(CommentIDs)`。`Text` フィールドは出力しない（要求仕様どおり id/createdAt/対象コメント数のみ）。0件なら `_None._` |
| `buildParentSection`（vault） | `s.Parent` | 非空なら `Parent session: \`<id>\`` 一行。空なら `_None._`。**多段チェーンを遡ることはしない**（`Render` は1 session しか受け取らないため単一ホップ限定。将来チェーン全体を見せる場合は CLI 側で複数回 Load して別途組み立てる必要があり本 Issue のスコープ外） |
| `buildRepoRel`（vault frontmatter `repo`） | `s.Repo.RemoteURL`, `s.Repo.Root` | **確定（旧未決事項3。B案採用）**: `s.Repo.RemoteURL` が非空ならそれをそのまま使う（`RemoteURL` は基準書 §3.2 により userinfo 除去済みであることが保証されているため追加のエスケープ不要）。`RemoteURL` が空なら `s.Repo.Root` から repo ディレクトリの basename のみを使う: `s.Repo.Root == ""` なら literal `"(external)"`、それ以外は `filepath.Base(s.Repo.Root)`（`RedactRepoPath` は絶対パスの構成要素を落とすために内部的に使ってもよいが、最終出力は basename 1 要素のみであり親ディレクトリ相対化ではない） |

`buildViewModel` はこれらを呼び、`FileCount = len(d.Files)`, `Additions = d.TotalAdditions`,
`Deletions = d.TotalDeletions`（ADR-7 に従い raw.patch 再パース値を正とする。§「基準書からの
逸脱」参照）。`Branch` は `s.Repo.Branch`、空文字なら `"(none)"` に置換する。

### エスケープ規約（表で固定）

| 対象 | 規則 | 理由 |
|---|---|---|
| コメント本文・checklist タイトル等のユーザーテキスト | 各行に `> ` を前置した blockquote（`blockquote()`）。fence には入れない | fence 衝突の回避を、fence 長計算ではなく構造的に（テキストが `>` の外へ出られない形で）行うため |
| diff 抜粋（hunk/line の内容） | 本 Issue では**含めない**。将来含める場合は `escape.MarkdownFence` を使う | PR description に貼る想定のため、hunk 全文を含めると本文が肥大化し「短縮版」の要件（要件 §6.5）に反する。Vault 版でも同じ理由で除外し、代わりに raw.patch への相対参照だけを持たせる |
| パス（file path） | そのまま出力。ただし Markdown テーブルのセル内では `\|` エスケープ（`tableCell()`） | パス自体は表示上安全だが、GFM の表セルは1物理行が前提のため改行と `\|` だけは構造上エスケープが必須 |
| 絶対パス | 出力へ一切含めない。repo 情報は `escape.RedactRepoPath` 適用済みの相対のみ | R8 相当。`.sentinel/sessions/` の実体は常にローカル絶対パスを含み得るため境界で必ず断つ |
| YAML frontmatter の各スカラー値（`title`/`created`/`session`/`repo`/`branch`/`scope`/`exported`） | `yamlQuote()` で二重引用符クォート（`\`→`\\`, `"`→`\"`） | エスケープ規約表には明示が無いが、branch 名等に `:` や YAML 予約文字が含まれると frontmatter の構文自体が壊れるため構造上必須（tags 配列は固定リテラルのため対象外） |

`internal/export/funcmap.go`（`blockquote` / `tableCell` / `yamlQuote` は `FuncMap` 登録関数としても、
`buildViewModel` 配下からの直接呼び出しとしても同一実装を使う。テンプレート側では
メタ表の `Branch` セルに `{{tableCell .Branch}}` として1箇所だけ明示的に使用し、
`text/template` + `FuncMap` の要件を満たす）:

**重要**: Vault テンプレートの frontmatter は `{{yamlQuote ...}}` を7箇所で呼ぶ。`text/template` は
`Parse`/`Must` の時点でテンプレート内の全関数名が渡された `FuncMap` に存在することを要求するため、
`yamlQuote` を `FuncMap` に登録し忘れると Vault テンプレートの初期化自体が失敗し（`template: ... function "yamlQuote" not defined`）、
export 機能全体が使えなくなる。3関数とも必ず登録すること。

```go
var FuncMap = template.FuncMap{
	"blockquote": blockquote,
	"tableCell":  tableCell,
	"yamlQuote":  yamlQuote,
}

func blockquote(s string) string {
	lines := strings.Split(s, "\n")
	for i, l := range lines {
		if l == "" {
			lines[i] = ">"
		} else {
			lines[i] = "> " + l
		}
	}
	return strings.Join(lines, "\n")
}

func tableCell(s string) string {
	s = strings.ReplaceAll(s, "\n", " ")
	return strings.ReplaceAll(s, "|", "\\|")
}

func yamlQuote(s string) string {
	s = strings.ReplaceAll(s, `\`, `\\`)
	s = strings.ReplaceAll(s, `"`, `\"`)
	return `"` + s + `"`
}
```

**テスト必須**: `Render` の全 format の出力に `/Users/`, `/home/`, `C:\` のいずれの
部分文字列も含まれないことをアサートする（`TestRender_NoAbsolutePaths`）。

### PR 版テンプレート本文（`internal/export/templates.go`）

```gotemplate
const sharedBodyTemplateSrc = `{{define "evidence_body" -}}
## Review evidence (Sentinel)

| Field | Value |
|---|---|
| Session | ` + "`{{.SessionID}}`" + ` |
| Branch | {{tableCell .Branch}} |
| Scope | {{.Scope}} |
| Files | {{.FileCount}} |
| Changes | +{{.Additions}} -{{.Deletions}} |
| Size | {{.SizeClass}} |

### Review summary

{{.ReviewSummaryTable}}

### Confirmed

{{.ConfirmedSection}}

### Needs attention

{{.NeedsAttentionSection}}

### Unresolved comments

{{.UnresolvedCommentsSection}}

### Skipped as noise

{{.SkippedAsNoiseSection}}

### Risk notes

{{.RiskNotesSection}}
{{end -}}`

const prTemplateSrc = `{{define "pr" -}}
{{template "evidence_body" .}}
---

_Generated by Sentinel {{.Version}} / session {{.SessionID}}_
{{end -}}`
```

（`` "`{{.SessionID}}`" `` は raw string にバッククォートを書けないための連結回避。結果は単に `` `<id>` `` というインラインコードになる。）

### Vault 版テンプレート本文

```gotemplate
const vaultTemplateSrc = `{{define "vault" -}}
---
title: {{yamlQuote .FrontmatterTitle}}
created: {{yamlQuote .CreatedAt}}
session: {{yamlQuote .SessionID}}
repo: {{yamlQuote .RepoRel}}
branch: {{yamlQuote .Branch}}
scope: {{yamlQuote .Scope}}
tags: [Sentinel, review-evidence]
exported: {{yamlQuote .ExportedAt}}
---

{{template "evidence_body" .}}
### All files

{{.AllFilesTable}}

### Checklist

{{.ChecklistSection}}

### Fix requests

{{.FixRequestsSection}}

### Parent session

{{.ParentSection}}

### Raw patch

raw patch: {{.RawPatchRef}}

---

_Generated by Sentinel {{.Version}} / session {{.SessionID}}_
{{end -}}`
```

Vault 版は「PR 版の全セクション」（タイトル行〜Risk notes、フッタを除く）を
`{{template "evidence_body" .}}` で再利用し、frontmatter・All files・Checklist・
Fix requests・Parent session・Raw patch を追加したうえで、フッタは文書最後に1回だけ出す
（フッタを途中に挟むと文書構造として不自然なため、最終行に固定する解釈を採る）。

`FrontmatterTitle = "Sentinel review evidence: " + s.ID`、`CreatedAt = s.CreatedAt.UTC().Format(time.RFC3339)`、
`ExportedAt = nowFunc().UTC().Format(time.RFC3339)`、`RawPatchRef = ".sentinel/sessions/" + s.ID + "/raw.patch"`。

### 決定性

| 対象 | 保証 |
|---|---|
| `Render(s, d, FormatPR)` | 同一 `(s, d)` なら常にバイト同一。実行時刻・環境変数・map 反復順に非依存 |
| `Render(s, d, FormatVault)` | `exported:` 行を除く全行がバイト同一。`exported:` 行のみ `nowFunc()` に依存する意図的な例外（frontmatter 以外に実行時刻を書き込まない。要件どおり） |
| 走査順序 | ファイルは常に `s.Files` のスライス順（`d.Files` の順序にも `map` 順にも依存しない）。コメントは `(Path, Line, CreatedAt)` 昇順。checklist / fixRequests は元のスライス順を維持（再ソートしない） |
| テストでの固定方法 | `internal/export` パッケージ変数 `nowFunc func() time.Time` をテストから差し替え、vault golden 比較時は `exported:` 行を正規表現で除外してから比較する |

### エラー処理（エラー種別 × メッセージ × exit code）

| エラー種別 | 発生条件 | stderr メッセージ | exit |
|---|---|---|---|
| 不正 session id | `paths.ValidateSessionID` 失敗 | `sentinel: invalid session id: <id>` | 2 |
| 不明 `--format` | 値が `pr`/`vault` 以外 | `usage: --format must be "pr" or "vault" (got "<value>")` | 2 |
| 引数不足/過多 | `<session-id>` が 0 個または 2 個以上 | `usage: sentinel export <session-id> [--format pr\|vault] [--out <file>] [--allow-secrets] [--force]` | 2 |
| session 未検出 | `session.Load` / `LoadLegacy` 両方失敗 | `sentinel: session not found: <id>` | 1 |
| secret block | `SecretsBlocked && SecretsAckAt==nil` かつ `--allow-secrets` 未指定 | 下記「secret block 挙動」 | 3 |
| diff parse 失敗 | `diffparse.Parse(rawPatch)` エラー | `sentinel: failed to parse session diff for export: <元エラー>` | 1 |
| Render 失敗 | `export.Render` がエラーを返す | `sentinel: failed to render export: <元エラー>` | 1 |
| `--out` 既存ファイル | `--force` なしで対象パスが既に存在 | `sentinel: output file already exists (use --force to overwrite): <path>` | 1 |
| `--out` 書き込み失敗 | `os.OpenFile`/`Write` エラー（権限・ディスク等） | `sentinel: failed to write output file: <元エラー>` | 1 |

**secret block 挙動（ADR-4・基準書 §6 export 行）**:

```text
sentinel: export blocked: session <id> has unacknowledged secret findings
  (guardrails.secretsBlocked=true, secretsAckAt=null)

To export anyway for this run only:
  sentinel export <id> --allow-secrets

To permanently acknowledge and unblock this session for future exports:
  sentinel diff --session <id> --allow-secrets
```

`--allow-secrets` は**この実行だけ**ゲートを解除する。`session.Save` を呼ばず
`GuardrailsMeta.SecretsAckAt` を一切変更しない。capture 側（`sentinel diff --allow-secrets`、
Issue D）は逆に `SecretsAckAt` を永続化し、以後 `--allow-secrets` なしでも解除済みになる。
export は読み取り専用境界（本 Issue は `internal/session` の書き込み API を一切呼ばない）
であるため、export での override が永続化されないのは意図的な非対称であり、バグではない。

### セキュリティ要件（共通 R 参照 + この Issue 固有）

| R | 適用 |
|---|---|
| R7（パス・ID 検証） | `paths.ValidateSessionID` を `session.Load` 呼び出し前に必ず通す |
| R8（untrusted テキストのエスケープ） | コメント本文・checklist タイトルは必ず `blockquote()` を経由する。テンプレートへ生文字列を直接渡さない |
| R9（secret block） | `SecretFinding.Masked` 以外の生値を export 出力へ書かない（本 Issue は findings 自体を出力しないため該当箇所なし。ただし将来 findings サマリを追加する場合もこの原則を継承する） |
| Issue 固有 | 絶対パスの非出力（上記エスケープ規約表）、`--out` の 0600 権限、YAML frontmatter のクォート漏れ防止 |

## 実装手順（番号付き。ファイル単位で「何を作り、何をテストするか」）

1. `internal/export/export.go`: `Format`/定数/`nowFunc`/`Render`/`init()` でのテンプレート登録
   （`internal/version` を import し `version.String()` を使う。`Version` を自前定義しない）。
2. `internal/export/funcmap.go`: `blockquote`/`tableCell`/`yamlQuote`/`FuncMap`。単体テストで空文字列・
   複数行・`|` 混在・バッククォート混在を確認する。
3. `internal/export/templates.go`: 3つの raw string 定数。`template.Must` でパースできることを
   `init()` 実行（テスト起動時）で検証する。
4. `internal/export/viewmodel.go`: `viewModel` 型と全セクション組み立て関数。
   テスト: 各 `build*Section` 関数を個別に、0件/1件/複数件/多重ラベルの入力で単体テストする。
5. `internal/export/export_test.go`: fixture session 構築ヘルパー（下記テスト計画）、golden テスト、
   決定性テスト、絶対パス不在テスト。
6. `internal/cli/export.go`: フラグ解析、session lookup、secret gate、`diffparse.Parse` 呼び出し、
   `--out` の 0600/`--force` 処理。
7. `internal/cli/export_test.go`: `Run()` 経由の table-driven テスト（下記テスト計画）。
8. `internal/cli/cli.go` へ `export` サブコマンドを dispatch 表へ追加（1行）。
9. `gofmt` / `go vet` / `golangci-lint run` / `go test -race -cover ./internal/export/... ./internal/cli/...`
   を実行し基準書 §7 のゲートを通す。

## テスト計画（必須テストケース表）

fixture session（`internal/export/export_test.go` 内のヘルパー `newFixtureSession(t)` が構築。
以下を**すべて**含める）: 日本語コメント本文を持つ `Comment`、バッククォートを含む
`Comment.Body`（例: `` "here `x` matters" ``）、`|` を含む `FileMeta.Path`（例:
`` "docs/a|b.md" ``）、`NoiseLabels`/`RiskLabels` の両方が付いたファイル、`Checklist` 2件以上
（done true/false 混在）、`FixRequests` 1件以上、`Parent` に非空の値。

| テスト名 | 入力 | 期待結果 |
|---|---|---|
| `TestRender_GoldenPR` | fixture + `FormatPR` | `testdata/golden/pr.md` とバイト一致 |
| `TestRender_GoldenVault` | fixture + `FormatVault`（`nowFunc` を固定値へ差し替え） | `exported:` 行を除き `testdata/golden/vault.md` とバイト一致。`exported:` 行は RFC3339 UTC パターンに一致することを個別に確認 |
| `TestVaultTemplate_ParsesWithoutPanic` | パッケージ init 時（`text/template.Must` を呼ぶ箇所） | パッケージ import だけで `template: ... function "yamlQuote" not defined` が起きないことを確認する回帰テスト（レビューで発見された `FuncMap` 登録漏れの再発防止） |
| `TestBuildViewModel_NotReviewedAggregation` | `s.Review.Decisions` に一部ファイルのみエントリがある session | エントリ無しファイルが `not-reviewed` として `ReviewSummaryTable`・`AllFilesTable` の双方で正しく集計される |
| `TestRender_UnknownFormat` | `Render(s, d, Format("xml"))` | `nil, error`。エラー文言に `"xml"` を含む |
| `TestRender_Deterministic` | 同一 fixture を `FormatPR` で2回 `Render` | 完全バイト一致 |
| `TestRender_NoAbsolutePaths` | `s.Repo.Root` が `/Users/...` 形式の fixture | 全 format（pr/vault）の出力に `/Users/`, `/home/`, `C:\` のいずれも含まれない |
| `TestCLIExport_SecretBlocked` | `SecretsBlocked=true, SecretsAckAt=nil` の session、フラグ無し | exit 3、stderr にガイダンス全文、stdout 空 |
| `TestCLIExport_AllowSecretsOverride` | 同上 + `--allow-secrets` | exit 0。直後に再度 `--allow-secrets` なしで実行すると exit 3 に戻る（`SecretsAckAt` が非永続であることの確認） |
| `TestCLIExport_OutFilePermissions` | `--out <tmpdir>/out.md` | ファイル作成、`os.Stat` の perm が `0600` |
| `TestCLIExport_OutFileRejectsExisting` | 既存ファイルへ `--out`（`--force` なし） | exit 1、既存ファイルの内容が変更されない |
| `TestCLIExport_OutFileForceOverwrites` | 既存ファイルへ `--out --force` | exit 0、ファイル内容が新しい出力に置換される |
| `TestCLIExport_UnknownFormatFlag` | `--format json` | exit 2、`session.Load` は呼ばれない（副作用なしを session 未作成で確認） |
| `TestCLIExport_LegacySession` | `Legacy: true` の fixture（`LoadLegacy` 経由のみ解決可能な id） | exit 0、出力に legacy 由来であることが妨げにならず全セクションが生成される |
| `TestCLIExport_SessionNotFound` | 未使用の妥当な形式 session id | exit 1、`session not found` |

## 受け入れ基準（Definition of Done）

- [ ] `internal/export.Render` が PR/Vault 両 format で本書のテンプレート本文どおりに出力する
- [ ] golden テスト（pr/vault）が fixture の全要素（日本語・バッククォート・`\|`・risk/noise・
      checklist・fixRequests・parent）を正しくレンダリングする
- [ ] `--allow-secrets` なしの blocked session は exit 3、案内文が表示され、`--allow-secrets`
      使用後も `SecretsAckAt` が変更されない
- [ ] `--out` が 0600 で作成され、既存ファイルは `--force` なしで拒否される
- [ ] 全 format の出力に絶対パス（`/Users/`, `/home/`, `C:\`）が一切含まれないことがテストで
      保証される
- [ ] 同一 session からの `FormatPR` 出力が2回の実行でバイト同一
- [ ] legacy session（`Legacy: true`）が `--session` 相当の解決経路（`Load`→`LoadLegacy`
      フォールバック）で export できる
- [ ] `gofmt` 差分ゼロ・`go vet` エラーゼロ・`golangci-lint run` エラーゼロ・
      `go test -race -cover ./internal/export/... ./internal/cli/...` 全パス・
      新規パッケージ line coverage 80% 以上（基準書 §7）
- [ ] `go.mod` への新規依存追加ゼロ（stdlib のみ）

## 検証コマンド

```bash
gofmt -l internal/export internal/cli
go vet ./internal/export/... ./internal/cli/...
golangci-lint run ./internal/export/... ./internal/cli/...
go test -race -cover ./internal/export/... ./internal/cli/...
go build ./cmd/sentinel && ./sentinel export <session-id> --format pr
./sentinel export <session-id> --format vault --out /tmp/evidence.md
```

## 禁止事項（共通リスト + Issue 固有）

基準書 §5「全 Issue 共通の禁止事項」を再掲する:

| 禁止 | 代替 |
|---|---|
| go.mod への依存追加 | stdlib のみ（`text/template`, `bytes`, `sort`, `strings`, `time`, `path/filepath`） |
| `math/rand` による ID 生成 | 本 Issue は ID を生成しない（`s.ID` を読むのみ） |
| innerHTML 相当の未エスケープ出力 | `blockquote`/`tableCell`/`yamlQuote` を必ず経由する |
| 0644 での出力ファイル書き込み | `--out` は `os.OpenFile` に `0600` を明示指定 |
| ローカル絶対パスの export 出力 | `RedactRepoPath` 適用済みの相対のみ（本書「エスケープ規約」） |
| `time.Now()` の直接使用（テスト不能な実行時刻埋め込み） | `nowFunc` 経由。frontmatter の `exported` フィールド以外に実行時刻を書かない |

Issue #7 固有の禁止事項:

| 禁止 | 理由 |
|---|---|
| テンプレート本体（`{{define}}` ブロック）に `{{range}}`/`{{if}}` を追加すること | 本設計の核心（空白制御の失敗リスクをテンプレートから排除する）を崩す。新しいループが必要な場合は `viewModel` へ事前計算フィールドを追加する |
| diff の hunk/line 抜粋をテンプレートへ追加すること | 「エスケープ規約」節に明記した意図的除外。追加する場合は本 Issue の再設計・人間承認が必要 |
| `--allow-secrets` 使用時に `session.Save` や `SecretsAckAt` の変更を行うこと | capture 側との非対称性を壊す（本書「secret block 挙動」） |
| golden fixture に実在しそうな secret パターンをリテラルで埋め込むこと | OSS 公開リポジトリでの secret scanning 誤検知回避。文字列連結で構築する（Issue D と同じ方針） |

## 確定事項（旧・未決事項。人間承認済み）

1. **基準書 §2/§4.7 の更新**（確定・A案採用）: §2 の依存表は `export → (session, diffparse,
   guardrails/*, version)` へ、§4.7 の export 行は `--force` 込みへ更新済み。本書の設計がそのまま
   正式契約である。
2. **`internal/export` のバージョン表示**（確定）: `internal/version` パッケージ（Issue A 所有、
   `cli` と `export` の双方が import する共有パッケージ）をそのまま使う。`internal/export.Version`
   の自前複製・独立 `-ldflags` は行わない（基準書 §2 の「Version 変数の二重定義を禁止」に従う）。
   旧未決事項2（Makefile 同期の要否）はこれにより解消した（Makefile 変更自体が不要になったため）。
3. **Vault frontmatter の `repo` フィールド**（確定・B案採用）: `s.Repo.RemoteURL` が非空ならそれを
   優先表示し、空なら repo ディレクトリの basename にフォールバックする。§「セクション組み立て規則」
   表の `buildRepoRel` 行を参照。

## 参考（要件 doc の該当節、関連 Issue、基準書の節番号）

| 参照先 | 該当箇所 |
|---|---|
| 要件（`docs/requirements/product-requirements-ja.md`） | §6.5（レビュー記録・エクスポート）、§4.2（PR/Vault export を長期的に内包すべき機能として列挙） |
| 基準書 | §3.2（Session/ReviewState 型）、§4.4（escape 関数）、§4.7（CLI 契約）、§6（enforcement matrix export 行）、ADR-4/ADR-6/ADR-7 |
| 関連 Issue | Issue C（session 型・Load/LoadLegacy の提供元）、Issue E（escape/secrets の提供元）、Issue K（ReviewState を書き込む側。本 Issue は読むだけ）、#6（fixprompt。同じ secret gate 境界を共有） |
