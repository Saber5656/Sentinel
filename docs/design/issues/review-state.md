> **親**: #5 / **Wave**: 4 / **依存（先行必須）**: #12, #15
> **必読**: 実装前に Epic #1 の「共通アーキテクチャ基準書」を必ず読むこと。本設計書は基準書に従属する。

---

# Issue K 設計書 — Review: review state model and persistence API

| 項目 | 内容 |
|---|---|
| 親 Issue | #5（Review workspace） |
| 依存 | Issue C（session）、Issue F（viewer server）。データ検証で Issue B（diffparse）の型を直接使用 |
| 実装 Wave | Wave4（Issue G と並列） |
| 所有 | `internal/reviewstate`（新規パッケージ）、`internal/viewer/review.go`（新規ファイル。POST ハンドラ）、`internal/cli/review.go`（新規ファイル） |
| 基準書対応 | §3.2（ReviewState 型。変更禁止・再利用のみ）、§4.6（POST /review 契約）、§4.7（CLI 契約）、§6、§7 |

## 背景 / 目的

Sentinel の差分レビューは「見る」だけでなく「判断を記録する」ことが差別化の核である
（要件 §6.4 レビュー知性、§6.5 レビュー記録・エクスポート）。基準書 §3.2 は `session.ReviewState` の
JSON スキーマを既に確定しているが、その中身（file 単位の decision、inline comment、checklist、
file view の表示状態）をどう検証し、どう変更するかという**意味論**は本 Issue が所有する
（§3.2 コメント「ReviewState は Issue K が意味論を所有」）。

本 Issue は 3 つの成果物を作る。

1. `internal/reviewstate`: JSON operation（`Op`）を受け取り `session.Session.Review` を変更する
   純粋に近いロジック層（`session`/`diffparse` の型のみに依存し、HTTP や CLI の知識を持たない）。
2. viewer の `POST /api/sessions/{id}/review` ハンドラ（Issue F が用意した拡張点への追加実装）。
3. `sentinel review` CLI サブコマンド一式。

viewer と CLI は同じ `reviewstate.Apply` を呼ぶ**同一の意味論**を持つ。二重実装は禁止する
（要件 §11「session schemaを早めに固定しすぎない」と整合させつつ、操作ロジックは 1 箇所に閉じ込める）。

## スコープ（やること）

1. `internal/reviewstate.Op` 型と JSON タグの確定（本書が正本。既に確定済みとして扱う）。
2. `internal/reviewstate.Apply(s, d, op, now) error`: 8 種類の `Op.Kind` を検証・適用する。
3. `internal/reviewstate.Outstanding(s) Report`: 未決ファイル・未解決コメント・危険未承認ファイルの
   3 リストを毎回計算する（永続化しない）。
4. `checklist.generate` のラベル→チェックリスト文言生成規則。
5. viewer 側 `POST /api/sessions/{id}/review` ハンドラ（Issue F の `router.go`/`server.go` への
   小さな追記を含む。範囲は「所有するファイル」節で明示する）。
6. `sentinel review list|decide|comment|resolve|check` の 5 サブコマンド。
7. 上記すべてに対する table-driven テスト（攻撃・境界値・並行性を含む）。

## スコープ外（やらないこと・他 Issue の所有物）

| 対象 | 所有 |
|---|---|
| `session.ReviewState`/`FileDecision`/`Comment`/`ChecklistItem`/`FileViewState` の Go 構造体定義・JSON タグ | Issue C（§3.2 で確定済み。本 Issue は変更禁止で再利用のみ） |
| `session.NewID`/`session.Load`/`session.Save`/`session.ResolveRoot` の実装 | Issue C |
| `FixRequest` の生成・意味論、`fixrequest.add` という新しい `Op.Kind` の追加 | #6（本書は拡張点として `unknown kind` エラー分岐を用意するのみ） |
| viewer サーバ本体（`Options`/`Server`/起動・shutdown・middleware・認証・CSRF・CSP・Host 検証・
  `loadSession`/`secretGate`/`writeErr`/`apiError`/parse キャッシュ） | Issue F。本 Issue はこれらを**そのまま呼ぶ**。同名の別実装を作らない |
| `internal/cli` の dispatch 骨格（`Run`、`commands` map の型、usage 生成） | Issue A。本 Issue は `commands` map へ 1 エントリ追加するのみ |
| `internal/cli/serve.go` の repo root 探索ヘルパー（`findRepoRoot`） | Issue F。本 Issue は再利用するのみで再実装しない |
| `FileMeta.NoiseLabels`/`RiskLabels` の判定ロジックと語彙 | Issue J。本 Issue は既に `session.json` へ書き込み済みの文字列を読むだけ |
| review workspace のフロントエンド UI（file view の描画、コメント入力欄、checklist 表示） | Issue G / #5 追記 |
| Markdown export | #7 |
| secret 検出・`--allow-secrets` の意味論 | Issue E。本 Issue は「review 操作は secret gate の対象外」という**適用範囲**のみ規定する |

## 依存関係

| 依存先 | 利用する API |
|---|---|
| Issue C `internal/session` | `Session`/`ReviewState`/`FileDecision`/`Comment`/`ChecklistItem`/`FileViewState`/`FileMeta`（型）、`NewID(now)`、`Load(sentinelDir, id)`、`Save(sentinelDir, s, rawPatch)`、`ResolveRoot(repoRoot)`、`ErrInvalidID`/`ErrNotFound`/`ErrCorrupt`/`ErrUnsupportedVersion`（センチネルエラー） |
| Issue B `internal/diffparse` | `Parse(r, Options)`、`Diff`/`FileDiff`/`Hunk`/`Line` 型（`comment.add` の HunkIndex/Line 検証に必須。ADR-7「表示モデルは永続化せず raw.patch から再計算」の直接的帰結） |
| Issue F `internal/viewer` | `Server`（`sentinelDir`/`cache` フィールド）、`loadSession(id) (*loaded, *apiError)`、`writeErr(w, status, code, msg)`、`apiError`/`loaded` 型、parse キャッシュ相当のヘルパー。すべて同一パッケージ内の関数として直接呼ぶ（import 不要） |
| Issue F `internal/cli` | `findRepoRoot(start string) string`（`serve.go` 所有。同一パッケージ `cli` 内で共有） |
| Issue A `internal/cli` | `commands map[string]command`、`command{summary, run}` 型 |
| Issue J（間接・読み取りのみ） | `session.FileMeta.RiskLabels`/`NoiseLabels` に格納済みの文字列語彙。`internal/noise` を import しない（型レベルの依存は発生しない） |

`internal/reviewstate` 自体は `session` と `diffparse` のみに依存する（基準書 §2 の「下向きのみ」原則。
`viewer`/`cli` から見て reviewstate は下位パッケージであり、reviewstate から viewer/cli への依存は無い）。

## 所有するファイル・パッケージ（新規作成する全ファイルの一覧）

| ファイル | 内容 | 種別 |
|---|---|---|
| `internal/reviewstate/reviewstate.go` | `Op`/`ValidationError`/`Report` 型、`Apply`/`Outstanding`、8 kind の適用ロジックと検証ヘルパー | 新規 |
| `internal/reviewstate/reviewstate_test.go` | `Apply`/`Outstanding` の table-driven テスト | 新規 |
| `internal/reviewstate/checklist_rules.go` | `checklist.generate` のラベル→文言テーブルと生成ロジック | 新規 |
| `internal/reviewstate/checklist_rules_test.go` | ラベル別・重複防止のテスト | 新規 |
| `internal/viewer/review.go` | `handleReview`、`sessionMutexRegistry`（package `viewer`。Issue F と同一パッケージ） | 新規 |
| `internal/viewer/review_test.go` | `httptest` ベースのハンドラテスト（並行性テストを含む） | 新規 |
| `internal/cli/review.go` | `runReview` と 5 サブコマンド実装、共有ヘルパー `loadApplySave` | 新規 |
| `internal/cli/review_test.go` | サブコマンド exit code テスト | 新規 |
| `internal/viewer/server.go` | `Server` 構造体へ `reviewLocks sessionMutexRegistry` フィールドを 1 行追加 | 既存（Issue F 所有）への小追記 |
| `internal/viewer/router.go` | `routes()` 内の Issue K マーカー位置へ `mux.HandleFunc("POST /api/sessions/{id}/review", s.handleReview)` を 1 行追加 | 既存（Issue F 所有）への小追記 |
| `internal/cli/cli.go` | `commands` map へ `"review"` エントリを 1 行追加 | 既存（Issue A 所有）への小追記 |

既存ファイルへの追記はいずれも 1 行〜数行に限定し、それ以外の変更（関数シグネチャ・構造体の他フィールド・
ルーティング順序等）は行わない。追記位置がドキュメント執筆時点の想定と異なる場合は、実装時に該当 Issue の
実コードを確認して合わせること（未決事項参照）。

## 設計

### データ構造 / API（Go シグネチャ。基準書 §4 との対応を明記）

#### Op 型（本書が正本。gofmt 整形済み）

```go
// internal/reviewstate/reviewstate.go
package reviewstate

import (
	"fmt"
	"strings"
	"time"

	"github.com/Saber5656/Sentinel/internal/diffparse"
	"github.com/Saber5656/Sentinel/internal/session"
)

// Op は POST /api/sessions/{id}/review の本文であり、sentinel review CLI が
// 内部で組み立てる値でもある。Kind ごとに読むフィールドが異なり、無関係な
// フィールドは Apply が無視する。
//
// bool/int/string へのポインタ型を使っているフィールド（HunkIndex, Resolved,
// Done, Hidden, Collapsed, Pinned, NoiseOverride）は、JSON で「値が省略された」
// (nil) と「意図的に false/0/空文字を指定した」(非 nil) を区別するためである。
// Line が plain int なのは 0 が「hunk 全体」という意味を持つ確定値であり、
// 「省略」と「明示的な 0」を区別する必要が無いため。Path/State/Body/ID/Title/
// Kind が plain string なのは、空文字は常に「無効・未指定」として扱ってよい
// ためである。
type Op struct {
	Kind          string  `json:"kind"`
	Path          string  `json:"path,omitempty"`
	State         string  `json:"state,omitempty"`
	HunkIndex     *int    `json:"hunkIndex,omitempty"`
	Line          int     `json:"line,omitempty"`
	Body          string  `json:"body,omitempty"`
	ID            string  `json:"id,omitempty"`
	Resolved      *bool   `json:"resolved,omitempty"`
	Done          *bool   `json:"done,omitempty"`
	Title         string  `json:"title,omitempty"`
	Hidden        *bool   `json:"hidden,omitempty"`
	Collapsed     *bool   `json:"collapsed,omitempty"`
	Pinned        *bool   `json:"pinned,omitempty"`
	NoiseOverride *string `json:"noiseOverride,omitempty"`
}

// ValidationError は Apply が返す唯一のエラー型。呼び出し側（viewer/CLI）は
// errors.As で判定し、Code を HTTP エラー envelope の code またはユーザー
// メッセージに使う。
type ValidationError struct {
	Code    string
	Message string
}

func (e *ValidationError) Error() string { return e.Message }

func newErr(code, format string, a ...any) *ValidationError {
	return &ValidationError{Code: code, Message: fmt.Sprintf(format, a...)}
}
```

再利用する既存型（§3.2 で確定済み。フィールド名のみ要約する。正本は基準書であり本書では変更しない）:

| 型 | フィールド |
|---|---|
| `session.ReviewState` | `Decisions map[string]FileDecision`、`Comments []Comment`、`Checklist []ChecklistItem`、`FileView map[string]FileViewState`、`FixRequests []FixRequest`（#6 所有。本 Issue は触れない）、`UpdatedAt *time.Time` |
| `session.FileDecision` | `State string`、`UpdatedAt time.Time` |
| `session.Comment` | `ID string`、`Path string`、`HunkIndex int`、`Line int`、`Body string`、`Resolved bool`、`CreatedAt time.Time` |
| `session.ChecklistItem` | `ID string`、`Title string`、`Done bool`、`Auto bool` |
| `session.FileViewState` | `Hidden bool`、`Collapsed bool`、`Pinned bool`、`NoiseOverride string` |
| `session.FileMeta`（`Session.Files` の要素） | `Path string`、`OldPath string`、`ChangeKind string`、`Additions/Deletions int`、`NoiseLabels/RiskLabels []string` |

#### Apply / Outstanding シグネチャ

```go
// Apply は 1 つの Op を s.Review へ適用する。d は HunkIndex/Line の構造検証に
// 使う raw.patch のパース結果（ADR-7: 表示モデルは永続化しないため、検証の
// たびに呼び出し側が渡す）。成功時は s.Review.UpdatedAt を &now に更新する。
// 失敗時は *ValidationError を返し、s は一切変更しない（部分適用しない）。
func Apply(s *session.Session, d *diffparse.Diff, op Op, now time.Time) error

// Report は Outstanding の戻り値。永続化しない。呼び出しのたびに s.Files /
// s.Review から再計算する。
type Report struct {
	UndecidedFiles     []string
	UnresolvedComments []session.Comment
	RiskyUndecided     []string
}

func Outstanding(s *session.Session) Report
```

#### Kind 一覧とバリデーション表

| kind | 必須フィールド | 検証規則 | 失敗時エラーコード |
|---|---|---|---|
| `decide` | `Path`, `State` | `Path` が `s.Files[].Path` に完全一致存在。`State` が `approved`/`needs-change`/`question`/`ignored`/`not-reviewed` の5種のいずれか | `unknown-file` / `invalid-state` |
| `comment.add` | `Path`, `HunkIndex`（非nil）, `Body` | `Path` が `s.Files` に存在**かつ** `d.Files` 内に対応する `FileDiff` が存在。`HunkIndex` は `-1`（file全体）〜`len(hunks)-1`。`Line` は `0`（hunk全体。`HunkIndex==-1` のときは `0` 以外禁止）または対応 hunk 内のいずれかの行の新側行番号（`Line.NewNo`）と一致。`Body` は `strings.TrimSpace` 後 1〜10000 バイト | `unknown-file` / `missing-hunk-index` / `invalid-hunk-index` / `invalid-line` / `invalid-body` |
| `comment.resolve` | `ID`, `Resolved`（非nil） | `ID` が `s.Review.Comments[].ID` に存在 | `unknown-comment` / `missing-resolved` |
| `comment.delete` | `ID` | `ID` が `s.Review.Comments[].ID` に存在 | `unknown-comment` |
| `check.add` | `Title` | `strings.TrimSpace` 後 1〜200 バイト | `invalid-title` |
| `check.toggle` | `ID`, `Done`（非nil） | `ID` が `s.Review.Checklist[].ID` に存在 | `unknown-checklist-item` / `missing-done` |
| `checklist.generate` | なし | 追加フィールド不要。既存 `Checklist` の `Title` と重複する項目は追加しない | （バリデーションエラーなし） |
| `fileview.set` | `Path` | `Path` が `s.Files` に存在。`Hidden`/`Collapsed`/`Pinned`/`NoiseOverride` のうち少なくとも1つが非nil。`NoiseOverride` が非nilの場合は空文字列を禁止（値そのものの語彙検証はしない。後述） | `unknown-file` / `empty-fileview-op` / `invalid-noise-override` |
| その他（未知 kind） | — | — | `unknown-kind`（`unknown op kind: %q`） |

**文字数はバイト長（`len(string)`）で判定する**（Go の UTF-8 バイト長。ルーン数ではない）。基準書に
規定が無いため本書が確定するが、Unicode コードポイント数での判定に変更したい場合は人間承認を得ること
（未決事項参照）。

**`fileview.set` の `NoiseOverride` は値の語彙検証をしない**（`"none"` またはラベル名であることを
強制しない）。理由は Issue J 自身が `Config.Overrides` について同じ判断（語彙外文字列でもそのまま
採用しバリデーションしない）を下しており、`internal/reviewstate` が `internal/noise` の語彙定数へ
依存すると基準書 §2 に無い新規パッケージ間結合が生まれるため。非空文字列であることのみを検証する。

**拡張点**: `unknown-kind` は #6（fix prompt 生成）が `fixrequest.add` という新しい `Op.Kind` を
追加するための唯一の分岐である。追加時は `Apply` の `switch` に 1 case を足すだけでよく、`Op` 構造体は
既存フィールドを再利用する（`ID`/`Body` 等を転用可能）か、不足があれば新フィールドを追記する
（既存フィールドの意味・JSON タグは変更しない）。`session.ReviewState.FixRequests` の枠は既に
§3.2 で予約済みであり、`internal/session` 側の変更は不要。

#### ID 生成・UpdatedAt 更新

- `Comment.ID` と `ChecklistItem.ID` は `session.NewID(now)` で生成する（session ID と同じ
  `YYYYMMDDTHHMMSSZ-xxxxxx` 形式だが、用途は JSON map/slice のキーであり、ファイルパスには一切
  使わない。`guardrails/paths.SafeJoin`/`ValidateSessionID` を通す必要は無い）。
- `checklist.generate` が同一 `now` で複数項目を生成する場合でも、`NewID` は呼び出しごとに
  `crypto/rand` で 6 バイトを新たに読むため ID は必ず相異なる。
- `Apply` が成功したときは**必ず** `s.Review.UpdatedAt = &now` を設定する（8 kind 共通。`switch` の
  外側、`return nil` の直前で 1 回だけ行う）。

#### 検証ヘルパーと dispatch skeleton（コピーして使える参照実装）

```go
var validStates = map[string]bool{
	"approved": true, "needs-change": true, "question": true,
	"ignored": true, "not-reviewed": true,
}

func Apply(s *session.Session, d *diffparse.Diff, op Op, now time.Time) error {
	var err error
	switch op.Kind {
	case "decide":
		err = applyDecide(s, op, now)
	case "comment.add":
		err = applyCommentAdd(s, d, op, now)
	case "comment.resolve":
		err = applyCommentResolve(s, op)
	case "comment.delete":
		err = applyCommentDelete(s, op)
	case "check.add":
		err = applyCheckAdd(s, op, now)
	case "check.toggle":
		err = applyCheckToggle(s, op)
	case "checklist.generate":
		err = applyChecklistGenerate(s, now)
	case "fileview.set":
		err = applyFileViewSet(s, op)
	default:
		// 拡張点: #6 が "fixrequest.add" を追加する。case を1つ増やすだけでよい。
		return newErr("unknown-kind", "unknown op kind: %q", op.Kind)
	}
	if err != nil {
		return err
	}
	s.Review.UpdatedAt = &now
	return nil
}

func pathExists(s *session.Session, path string) bool {
	for _, f := range s.Files {
		if f.Path == path {
			return true
		}
	}
	return false
}

func findComment(s *session.Session, id string) int {
	for i := range s.Review.Comments {
		if s.Review.Comments[i].ID == id {
			return i
		}
	}
	return -1
}

func findChecklistItem(s *session.Session, id string) int {
	for i := range s.Review.Checklist {
		if s.Review.Checklist[i].ID == id {
			return i
		}
	}
	return -1
}
```

`decide`（短く、パターンの雛形）:

```go
func applyDecide(s *session.Session, op Op, now time.Time) error {
	if !pathExists(s, op.Path) {
		return newErr("unknown-file", "unknown file path: %q", op.Path)
	}
	if !validStates[op.State] {
		return newErr("invalid-state", "invalid decision state: %q", op.State)
	}
	if s.Review.Decisions == nil {
		s.Review.Decisions = make(map[string]session.FileDecision)
	}
	s.Review.Decisions[op.Path] = session.FileDecision{State: op.State, UpdatedAt: now}
	return nil
}
```

`comment.add`（最も複雑。`diffparse.Diff` から hunk 構造を検証する唯一の kind）:

```go
// findFileDiff は表示パスから対応する *diffparse.FileDiff を探す。
// deleted は OldPath、それ以外は NewPath で一致させる
// （session.FileMeta.Path の規則「新パス（削除時は旧パス）」と同一ロジック）。
func findFileDiff(d *diffparse.Diff, path string) *diffparse.FileDiff {
	for _, fd := range d.Files {
		if fd.ChangeKind == "deleted" {
			if fd.OldPath == path {
				return fd
			}
			continue
		}
		if fd.NewPath == path {
			return fd
		}
	}
	return nil
}

func applyCommentAdd(s *session.Session, d *diffparse.Diff, op Op, now time.Time) error {
	if !pathExists(s, op.Path) {
		return newErr("unknown-file", "unknown file path: %q", op.Path)
	}
	if op.HunkIndex == nil {
		return newErr("missing-hunk-index", "hunkIndex is required for comment.add")
	}
	hi := *op.HunkIndex
	fd := findFileDiff(d, op.Path)
	if fd == nil {
		return newErr("unknown-file", "no parsed diff entry for path: %q", op.Path)
	}
	if hi < -1 || hi > len(fd.Hunks)-1 {
		return newErr("invalid-hunk-index",
			"hunkIndex %d out of range for %q (valid: -1..%d)", hi, op.Path, len(fd.Hunks)-1)
	}
	if hi == -1 {
		if op.Line != 0 {
			return newErr("invalid-line", "line must be 0 when hunkIndex is -1 (file-wide comment)")
		}
	} else if op.Line != 0 {
		found := false
		for _, ln := range fd.Hunks[hi].Lines {
			if ln.NewNo == op.Line {
				found = true
				break
			}
		}
		if !found {
			return newErr("invalid-line",
				"line %d not present on the new side of hunk %d in %q", op.Line, hi, op.Path)
		}
	}
	body := strings.TrimSpace(op.Body)
	if len(body) == 0 || len(body) > 10000 {
		return newErr("invalid-body",
			"comment body must be 1-10000 bytes after trimming, got %d", len(body))
	}
	s.Review.Comments = append(s.Review.Comments, session.Comment{
		ID: session.NewID(now), Path: op.Path, HunkIndex: hi, Line: op.Line,
		Body: body, Resolved: false, CreatedAt: now,
	})
	return nil
}
```

残る4 kind は同じパターンの短い実装で、上の表がバリデーション仕様の正本である:

```go
func applyCommentResolve(s *session.Session, op Op) error {
	if op.Resolved == nil {
		return newErr("missing-resolved", "resolved is required for comment.resolve")
	}
	i := findComment(s, op.ID)
	if i < 0 {
		return newErr("unknown-comment", "unknown comment id: %q", op.ID)
	}
	s.Review.Comments[i].Resolved = *op.Resolved
	return nil
}

func applyCommentDelete(s *session.Session, op Op) error {
	i := findComment(s, op.ID)
	if i < 0 {
		return newErr("unknown-comment", "unknown comment id: %q", op.ID)
	}
	s.Review.Comments = append(s.Review.Comments[:i], s.Review.Comments[i+1:]...)
	return nil
}

func applyCheckAdd(s *session.Session, op Op, now time.Time) error {
	title := strings.TrimSpace(op.Title)
	if len(title) == 0 || len(title) > 200 {
		return newErr("invalid-title", "checklist title must be 1-200 bytes after trimming, got %d", len(title))
	}
	s.Review.Checklist = append(s.Review.Checklist, session.ChecklistItem{
		ID: session.NewID(now), Title: title, Done: false, Auto: false,
	})
	return nil
}

func applyCheckToggle(s *session.Session, op Op) error {
	if op.Done == nil {
		return newErr("missing-done", "done is required for check.toggle")
	}
	i := findChecklistItem(s, op.ID)
	if i < 0 {
		return newErr("unknown-checklist-item", "unknown checklist item id: %q", op.ID)
	}
	s.Review.Checklist[i].Done = *op.Done
	return nil
}

func applyFileViewSet(s *session.Session, op Op) error {
	if !pathExists(s, op.Path) {
		return newErr("unknown-file", "unknown file path: %q", op.Path)
	}
	if op.Hidden == nil && op.Collapsed == nil && op.Pinned == nil && op.NoiseOverride == nil {
		return newErr("empty-fileview-op",
			"fileview.set requires at least one of hidden/collapsed/pinned/noiseOverride")
	}
	if op.NoiseOverride != nil && *op.NoiseOverride == "" {
		return newErr("invalid-noise-override", "noiseOverride must not be empty when provided")
	}
	if s.Review.FileView == nil {
		s.Review.FileView = make(map[string]session.FileViewState)
	}
	fv := s.Review.FileView[op.Path]
	if op.Hidden != nil {
		fv.Hidden = *op.Hidden
	}
	if op.Collapsed != nil {
		fv.Collapsed = *op.Collapsed
	}
	if op.Pinned != nil {
		fv.Pinned = *op.Pinned
	}
	if op.NoiseOverride != nil {
		fv.NoiseOverride = *op.NoiseOverride
	}
	s.Review.FileView[op.Path] = fv
	return nil
}
```

#### `checklist.generate` 生成規則表（`internal/reviewstate/checklist_rules.go`）

ラベル文字列は基準書外だが、並行実装される Issue J 設計書が確定した語彙
（`noiseVocabulary`/`riskVocabulary`）と完全一致させている。`migration` と `sql` はいずれか一方でも
一致すれば同じ1文言を1件だけ追加する（両方一致しても重複しない。後述の重複防止ロジックによる）。

| ラベル | 種別（RiskLabels/NoiseLabels） | 生成される checklist 文言 |
|---|---|---|
| `security-sensitive` | Risk | 認証・認可・入力検証への影響を確認 |
| `migration` | Risk | スキーマ変更の後方互換とロールバック手順を確認 |
| `sql` | Risk | スキーマ変更の後方互換とロールバック手順を確認 |
| `ci-workflow` | Risk | CI 権限と外部 action の変更を確認 |
| `docker` | Risk | ベースイメージと公開ポートの変更を確認 |
| `api-surface` | Risk | API 互換性への影響を確認 |
| `format-heavy` | Noise | format-only か実質変更かを確認 |
| （常に1件） | — | 重要ファイルから順に全ファイルを確認 |

```go
// internal/reviewstate/checklist_rules.go
package reviewstate

import "github.com/Saber5656/Sentinel/internal/session"

type checklistRule struct {
	label string // FileMeta.RiskLabels または NoiseLabels に含まれるべき値
	risk  bool   // true=RiskLabels を見る、false=NoiseLabels を見る
	title string
}

var checklistRules = []checklistRule{
	{label: "security-sensitive", risk: true, title: "認証・認可・入力検証への影響を確認"},
	{label: "migration", risk: true, title: "スキーマ変更の後方互換とロールバック手順を確認"},
	{label: "sql", risk: true, title: "スキーマ変更の後方互換とロールバック手順を確認"},
	{label: "ci-workflow", risk: true, title: "CI 権限と外部 action の変更を確認"},
	{label: "docker", risk: true, title: "ベースイメージと公開ポートの変更を確認"},
	{label: "api-surface", risk: true, title: "API 互換性への影響を確認"},
	{label: "format-heavy", risk: false, title: "format-only か実質変更かを確認"},
}

const alwaysChecklistTitle = "重要ファイルから順に全ファイルを確認"

// applyChecklistGenerate は checklist.generate を適用する。既存 Checklist の
// Title と重複する項目は追加しない（手動で check.add 済みの同名項目も対象）。
// エラーを返すことはない（kind 自体のバリデーションのみで追加フィールド無し）。
func applyChecklistGenerate(s *session.Session, now time.Time) error {
	existing := make(map[string]bool, len(s.Review.Checklist))
	for _, item := range s.Review.Checklist {
		existing[item.Title] = true
	}
	add := func(title string) {
		if existing[title] {
			return
		}
		s.Review.Checklist = append(s.Review.Checklist, session.ChecklistItem{
			ID: session.NewID(now), Title: title, Done: false, Auto: true,
		})
		existing[title] = true
	}
	for _, rule := range checklistRules {
		matched := false
		for _, f := range s.Files {
			labels := f.NoiseLabels
			if rule.risk {
				labels = f.RiskLabels
			}
			for _, l := range labels {
				if l == rule.label {
					matched = true
					break
				}
			}
			if matched {
				break
			}
		}
		if matched {
			add(rule.title)
		}
	}
	add(alwaysChecklistTitle) // 常に1件。重複防止ロジックにより2回目以降の generate では増えない
	return nil
}
```

#### `Outstanding`（`internal/reviewstate/reviewstate.go`）

反復順序は決定性のため必ず `s.Files`（スライス）の順序に従う。`s.Review.Decisions` は map なので
直接反復してはならない（Go の map 反復順序は不定であり、CLI 出力・テストが非決定的になる）。

```go
// Outstanding は3リストを毎回その場で計算する（永続化しない）。
//   - UndecidedFiles: decisions に無いか state=="not-reviewed" のファイル。
//     hidden==true（FileView）のファイルはこのリストからのみ除外する。
//   - UnresolvedComments: Resolved==false のコメント全て。
//   - RiskyUndecided: RiskLabels が非空 かつ 未 approved のファイル。
//     hidden の除外はしない（UndecidedFiles とは異なる扱い。意図的）。
func Outstanding(s *session.Session) Report {
	var report Report
	for _, f := range s.Files {
		if fv, ok := s.Review.FileView[f.Path]; ok && fv.Hidden {
			continue
		}
		dec, ok := s.Review.Decisions[f.Path]
		if !ok || dec.State == "not-reviewed" {
			report.UndecidedFiles = append(report.UndecidedFiles, f.Path)
		}
	}
	for _, c := range s.Review.Comments {
		if !c.Resolved {
			report.UnresolvedComments = append(report.UnresolvedComments, c)
		}
	}
	for _, f := range s.Files {
		if len(f.RiskLabels) == 0 {
			continue
		}
		dec, ok := s.Review.Decisions[f.Path]
		if !ok || dec.State != "approved" {
			report.RiskyUndecided = append(report.RiskyUndecided, f.Path)
		}
	}
	return report
}
```

### 処理フロー（ステップ列挙）

#### viewer POST `/api/sessions/{id}/review` フロー

Issue F の `Server.Handler()` が Host 検証・Cookie 認証・（POST の）Origin + `X-Sentinel-Csrf` 検証・
セキュリティヘッダ付与を**既に終えた後**に本ハンドラへ到達する。本ハンドラはこれらを再検証しない。

1. `id := r.PathValue("id")`。
2. `r.Body = http.MaxBytesReader(w, r.Body, 64*1024)` でボディを 64KiB に制限する。
3. `json.NewDecoder(r.Body).Decode(&op)`。エラーが `*http.MaxBytesError` なら 400 `body-too-large`、
   それ以外の JSON エラーなら 400 `bad-request`。**session I/O より先に行う**（不正な入力を
   ディスクアクセス前に弾く）。
4. `s.reviewLocks.forSession(id)` で取得したロックを `Lock()`。`defer Unlock()`。同一 session への
   並行 POST をここから直列化する。
5. `l, apiErr := s.loadSession(id)`（Issue F 所有。ID 検証・v1/legacy 判定・404/400 判定を内包する）。
   `apiErr != nil` なら `writeErr(w, apiErr.Status, apiErr.Code, apiErr.Msg)` で返す。
6. `l.sess.Legacy` が `true` なら 400 `legacy-read-only` で拒否する（`.sentineldiff` は読み取り専用。
   Issue C に legacy 用の Save 関数が存在しないため、ここで弾かないと後段の `session.Save` が
   `ErrInvalidID` で失敗し原因不明の 500 になる）。
7. **secret gate は呼ばない**。review 操作は secrets-blocked セッションでも許可する
   （§セキュリティ要件参照）。
8. `d, err := s.parsedDiff(id, l)` で raw.patch のパース結果を取得する（Issue F の parse キャッシュ
   統合ポイント。下記コラム参照）。エラーなら 500 `internal`。
9. `reviewstate.Apply(l.sess, d, op, time.Now().UTC())`。`*reviewstate.ValidationError` を
   `errors.As` で判定できれば 400 + `ve.Code`/`ve.Message`。それ以外のエラーは 500 `internal`。
10. `session.Save(s.sentinelDir, l.sess, l.raw)`。エラーなら 500 `internal`。
11. 200、`Content-Type: application/json; charset=utf-8`、body は更新後の `l.sess.Review`
    （`session.ReviewState`）をそのまま JSON 化したもの（ラップしない。Issue F の他エンドポイントが
    `*session.Session`/`summaryJSON` を直接返す方式と一貫させる）。

**parse キャッシュ統合ポイント（コラム）**: Issue F は `Server.cache *parseCache`
（`cacheEntry{diff, rawSHA, mtime, lastUsed}`、上限5件・LRU・mtime+SHA256無効化）を既に設計している。
本ハンドラは `handleDiff` と同じキャッシュを再利用すべきであり、独自の別キャッシュを作らない。
Issue F の `api.go` に `handleDiff` から再利用可能な形の内部ヘルパー（例:
`func (s *Server) parsedDiff(id string, l *loaded) (*diffparse.Diff, error)`）が無い場合、本 Issue の
実装者が `api.go` へこの 1 関数を追加し、`handleDiff` 内の該当ロジックをこの呼び出しへ置き換える
リファクタを行ってよい（Issue F の公開シグネチャ・ルーティング・エラー処理は変更しない、内部の
重複排除のみ）。既に同等のヘルパーが存在する場合はそれをそのまま呼ぶ。

**参照実装**（`internal/viewer/review.go`。`sessionMutexRegistry` は本 Issue が新規定義し、
`Server` 構造体に 1 フィールド追加する。ゼロ値で使えるため `Server` の初期化コード変更は不要）:

```go
package viewer

import (
	"encoding/json"
	"errors"
	"net/http"
	"sync"
	"time"

	"github.com/Saber5656/Sentinel/internal/reviewstate"
	"github.com/Saber5656/Sentinel/internal/session"
)

const maxReviewBodyBytes = 64 * 1024

type sessionMutexRegistry struct {
	mu    sync.Mutex
	table map[string]*sync.Mutex
}

func (r *sessionMutexRegistry) forSession(id string) *sync.Mutex {
	r.mu.Lock()
	defer r.mu.Unlock()
	if r.table == nil {
		r.table = make(map[string]*sync.Mutex)
	}
	m, ok := r.table[id]
	if !ok {
		m = &sync.Mutex{}
		r.table[id] = m
	}
	return m
}

// handleReview implements POST /api/sessions/{id}/review (Issue K).
// Host / auth / CSRF はここに到達する前に Server.Handler()（Issue F）が
// 検証済みという前提で書く。
func (s *Server) handleReview(w http.ResponseWriter, r *http.Request) {
	id := r.PathValue("id")

	r.Body = http.MaxBytesReader(w, r.Body, maxReviewBodyBytes)
	var op reviewstate.Op
	if err := json.NewDecoder(r.Body).Decode(&op); err != nil {
		var maxErr *http.MaxBytesError
		if errors.As(err, &maxErr) {
			writeErr(w, http.StatusBadRequest, "body-too-large", "request body exceeds 64KiB limit")
			return
		}
		writeErr(w, http.StatusBadRequest, "bad-request", "request body is not valid JSON")
		return
	}

	lock := s.reviewLocks.forSession(id)
	lock.Lock()
	defer lock.Unlock()

	l, apiErr := s.loadSession(id)
	if apiErr != nil {
		writeErr(w, apiErr.Status, apiErr.Code, apiErr.Msg)
		return
	}
	if l.sess.Legacy {
		writeErr(w, http.StatusBadRequest, "legacy-read-only",
			"review operations are not supported on legacy sessions; re-capture with sentinel diff")
		return
	}
	// secretGate は意図的に呼ばない。review 操作は secrets-blocked セッションでも許可する。

	d, err := s.parsedDiff(id, l)
	if err != nil {
		writeErr(w, http.StatusInternalServerError, "internal", "failed to parse stored patch")
		return
	}

	if err := reviewstate.Apply(l.sess, d, op, time.Now().UTC()); err != nil {
		var ve *reviewstate.ValidationError
		if errors.As(err, &ve) {
			writeErr(w, http.StatusBadRequest, ve.Code, ve.Message)
			return
		}
		writeErr(w, http.StatusInternalServerError, "internal", "failed to apply review operation")
		return
	}

	if err := session.Save(s.sentinelDir, l.sess, l.raw); err != nil {
		writeErr(w, http.StatusInternalServerError, "internal", "failed to persist review state")
		return
	}

	w.Header().Set("Content-Type", "application/json; charset=utf-8")
	w.WriteHeader(http.StatusOK)
	_ = json.NewEncoder(w).Encode(l.sess.Review)
}
```

`router.go` の `routes()` 内、Issue F が残した Issue K 用マーカーコメント位置に 1 行追加する:

```go
mux.HandleFunc("POST /api/sessions/{id}/review", s.handleReview)
```

#### CLI フロー（`sentinel review ...`）

`internal/cli/cli.go` の `commands` map（Issue A 所有）へ 1 エントリ追加する:

```go
"review": {
	summary: "manage review decisions, comments, and checklist",
	run:     runReview,
},
```

`command.run` の型は `func(args []string, stdout, stderr io.Writer) int`（Issue A 固定）で
`sentinelDir` を受け取れないため、`runReview` 自身が repo root を解決する。Issue F の
`internal/cli/serve.go` が定義する package-private ヘルパー `findRepoRoot(start string) string`
（同一パッケージ `cli` 内で共有・import 不要）をそのまま使う。

全サブコマンドは同一経路 `Load → parse → Apply → Save` を通る（viewer と別ロジックを作らない）。
この経路は共有ヘルパー `loadApplySave` に閉じ込め、`opBuilder` コールバックで各サブコマンドが
`Op` を組み立てる（`check --toggle` のように「現在の Done を反転する」など、Load 後の `Session` を
見ないと `Op` を組み立てられないケースに対応するため。二重 Load を避ける設計）。

```go
package cli

import (
	"bytes"
	"errors"
	"flag"
	"fmt"
	"io"
	"os"
	"text/tabwriter"
	"time"

	"github.com/Saber5656/Sentinel/internal/diffparse"
	"github.com/Saber5656/Sentinel/internal/reviewstate"
	"github.com/Saber5656/Sentinel/internal/session"
)

func runReview(args []string, stdout, stderr io.Writer) int {
	if len(args) == 0 {
		fmt.Fprintln(stderr, "usage: sentinel review <list|decide|comment|resolve|check> ...")
		return 2
	}
	wd, err := os.Getwd()
	if err != nil {
		fmt.Fprintf(stderr, "failed to resolve working directory: %v\n", err)
		return 1
	}
	sentinelDir := session.ResolveRoot(findRepoRoot(wd)) // findRepoRoot は Issue F 所有（serve.go）

	sub, rest := args[0], args[1:]
	switch sub {
	case "list":
		return reviewList(rest, stdout, stderr, sentinelDir)
	case "decide":
		return reviewDecide(rest, stdout, stderr, sentinelDir)
	case "comment":
		return reviewComment(rest, stdout, stderr, sentinelDir)
	case "resolve":
		return reviewResolve(rest, stdout, stderr, sentinelDir)
	case "check":
		return reviewCheck(rest, stdout, stderr, sentinelDir)
	default:
		fmt.Fprintf(stderr, "unknown review subcommand: %q\n", sub)
		return 2
	}
}

// loadApplySave は Load → opBuilder(sess) で Op 構築 → parse → Apply → Save
// という review CLI 共通の処理を1箇所にまとめる。exit code は Issue C の
// エラー表（ErrInvalidID→2、それ以外→1）にそのまま従う。
func loadApplySave(
	sentinelDir, id string,
	opBuilder func(sess *session.Session) (reviewstate.Op, error),
	stderr io.Writer,
) (*session.Session, int) {
	sess, raw, err := session.Load(sentinelDir, id)
	if err != nil {
		fmt.Fprintf(stderr, "failed to load session %s: %v\n", id, err)
		if errors.Is(err, session.ErrInvalidID) {
			return nil, 2
		}
		return nil, 1
	}
	op, err := opBuilder(sess)
	if err != nil {
		fmt.Fprintf(stderr, "%v\n", err)
		return nil, 1
	}
	d, err := diffparse.Parse(bytes.NewReader(raw), diffparse.Options{})
	if err != nil {
		fmt.Fprintf(stderr, "failed to parse stored patch: %v\n", err)
		return nil, 1
	}
	if err := reviewstate.Apply(sess, d, op, time.Now().UTC()); err != nil {
		fmt.Fprintf(stderr, "review operation failed: %v\n", err)
		return nil, 1
	}
	if err := session.Save(sentinelDir, sess, raw); err != nil {
		fmt.Fprintf(stderr, "failed to save session: %v\n", err)
		return nil, 1
	}
	return sess, 0
}
```

`session.Load` は `.sentinel/sessions/<id>/` のみを読む（`LoadLegacy` を呼ばない）ため、
`loadApplySave` に legacy session が渡ることは構造的に無い。legacy 形式の id は
`session.Load` 内部の `paths.ValidateSessionID` で `ErrInvalidID` となり exit 2 で弾かれる。

`decide` と `resolve` は `opBuilder` が最も単純なケース（Load 後の `Session` を見ずに `Op` を
即座に組み立てられる）。`comment`/`check --toggle` との違いは次のコードで対比して読むこと:

```go
func reviewDecide(args []string, stdout, stderr io.Writer, sentinelDir string) int {
	if len(args) != 3 {
		fmt.Fprintln(stderr, "usage: sentinel review decide <session-id> <path> <state>")
		return 2
	}
	id, path, state := args[0], args[1], args[2]
	op := reviewstate.Op{Kind: "decide", Path: path, State: state}
	if _, code := loadApplySave(sentinelDir, id, func(*session.Session) (reviewstate.Op, error) {
		return op, nil
	}, stderr); code != 0 {
		return code
	}
	fmt.Fprintf(stdout, "decided %s: %s\n", path, state)
	return 0
}

func reviewResolve(args []string, stdout, stderr io.Writer, sentinelDir string) int {
	if len(args) < 2 {
		fmt.Fprintln(stderr, "usage: sentinel review resolve <session-id> <comment-id> [--unresolve]")
		return 2
	}
	id, commentID := args[0], args[1]
	fs := flag.NewFlagSet("review resolve", flag.ContinueOnError)
	fs.SetOutput(stderr)
	unresolve := fs.Bool("unresolve", false, "mark the comment as unresolved instead of resolved")
	if err := fs.Parse(args[2:]); err != nil {
		return 2
	}
	resolved := !*unresolve
	op := reviewstate.Op{Kind: "comment.resolve", ID: commentID, Resolved: &resolved}
	if _, code := loadApplySave(sentinelDir, id, func(*session.Session) (reviewstate.Op, error) {
		return op, nil
	}, stderr); code != 0 {
		return code
	}
	state := "resolved"
	if *unresolve {
		state = "unresolved"
	}
	fmt.Fprintf(stdout, "comment %s marked %s\n", commentID, state)
	return 0
}
```

`comment`（Go の `flag` パッケージは最初の非フラグ引数で解析を止めるため、位置引数
`<session-id> <path>` を**インデックスで手動抽出してから**残りを `FlagSet.Parse` に渡す。
これを守らないと `--hunk`/`-m` が一切解釈されない）:

```go
func reviewComment(args []string, stdout, stderr io.Writer, sentinelDir string) int {
	if len(args) < 2 {
		fmt.Fprintln(stderr, "usage: sentinel review comment <session-id> <path> --hunk N [--line M] -m <text>")
		return 2
	}
	id, path := args[0], args[1] // 位置引数を先に確定させる（flag.Parse に渡す前）

	fs := flag.NewFlagSet("review comment", flag.ContinueOnError)
	fs.SetOutput(stderr)
	hunk := fs.Int("hunk", 0, "hunk index, -1 for file-wide comment (required)")
	line := fs.Int("line", 0, "new-side line number, 0 for hunk-wide comment")
	body := fs.String("m", "", "comment body (required)")
	if err := fs.Parse(args[2:]); err != nil {
		return 2 // flag パッケージが usage を stderr に出力済み
	}

	hunkSet := false
	fs.Visit(func(f *flag.Flag) {
		if f.Name == "hunk" {
			hunkSet = true
		}
	})
	if !hunkSet {
		fmt.Fprintln(stderr, "--hunk is required")
		return 2
	}

	op := reviewstate.Op{Kind: "comment.add", Path: path, HunkIndex: hunk, Line: *line, Body: *body}
	sess, code := loadApplySave(sentinelDir, id, func(*session.Session) (reviewstate.Op, error) {
		return op, nil
	}, stderr)
	if code != 0 {
		return code
	}
	fmt.Fprintf(stdout, "comment added (%d total)\n", len(sess.Review.Comments))
	return 0
}
```

`check`（`--generate` と `--toggle <item-id>` は排他。`--toggle` は現在の `Done` を Load 後に見て
反転する必要があるため、`opBuilder` クロージャの中で `sess` を参照する — このために
`loadApplySave` は Op ではなく `opBuilder` を受け取る設計にしてある）:

```go
func reviewCheck(args []string, stdout, stderr io.Writer, sentinelDir string) int {
	if len(args) < 1 {
		fmt.Fprintln(stderr, "usage: sentinel review check <session-id> --generate | --toggle <item-id>")
		return 2
	}
	id := args[0]

	fs := flag.NewFlagSet("review check", flag.ContinueOnError)
	fs.SetOutput(stderr)
	generate := fs.Bool("generate", false, "auto-generate checklist items from file labels")
	toggle := fs.String("toggle", "", "checklist item id to toggle done state")
	if err := fs.Parse(args[1:]); err != nil {
		return 2
	}
	if *generate == (*toggle != "") {
		fmt.Fprintln(stderr, "specify exactly one of --generate or --toggle <item-id>")
		return 2
	}

	var opBuilder func(*session.Session) (reviewstate.Op, error)
	if *generate {
		opBuilder = func(*session.Session) (reviewstate.Op, error) {
			return reviewstate.Op{Kind: "checklist.generate"}, nil
		}
	} else {
		opBuilder = func(sess *session.Session) (reviewstate.Op, error) {
			for _, item := range sess.Review.Checklist {
				if item.ID == *toggle {
					next := !item.Done
					return reviewstate.Op{Kind: "check.toggle", ID: *toggle, Done: &next}, nil
				}
			}
			return reviewstate.Op{}, fmt.Errorf("unknown checklist item id: %q", *toggle)
		}
	}

	if _, code := loadApplySave(sentinelDir, id, opBuilder, stderr); code != 0 {
		return code
	}
	fmt.Fprintln(stdout, "ok")
	return 0
}
```

`list`（`Outstanding` を表形式で出力。`text/tabwriter` は stdlib）:

```go
func reviewList(args []string, stdout, stderr io.Writer, sentinelDir string) int {
	if len(args) != 1 {
		fmt.Fprintln(stderr, "usage: sentinel review list <session-id>")
		return 2
	}
	id := args[0]
	sess, _, err := session.Load(sentinelDir, id)
	if err != nil {
		fmt.Fprintf(stderr, "failed to load session %s: %v\n", id, err)
		if errors.Is(err, session.ErrInvalidID) {
			return 2
		}
		return 1
	}
	report := reviewstate.Outstanding(sess)

	tw := tabwriter.NewWriter(stdout, 0, 4, 2, ' ', 0)
	fmt.Fprintf(tw, "Undecided files (%d)\n", len(report.UndecidedFiles))
	for _, p := range report.UndecidedFiles {
		fmt.Fprintf(tw, "  %s\n", p)
	}
	fmt.Fprintf(tw, "Unresolved comments (%d)\n", len(report.UnresolvedComments))
	if len(report.UnresolvedComments) > 0 {
		fmt.Fprintf(tw, "  ID\tPATH\tHUNK\tLINE\tBODY\n")
		for _, c := range report.UnresolvedComments {
			fmt.Fprintf(tw, "  %s\t%s\t%d\t%d\t%s\n", c.ID, c.Path, c.HunkIndex, c.Line, firstLine(c.Body))
		}
	}
	fmt.Fprintf(tw, "Risky undecided files (%d)\n", len(report.RiskyUndecided))
	for _, p := range report.RiskyUndecided {
		fmt.Fprintf(tw, "  %s\n", p)
	}
	_ = tw.Flush()
	return 0
}

// firstLine は複数行コメントの表整形崩れを防ぐ。Body は必ず %s の「引数」として
// 渡し、書式文字列自体には絶対に使わない（Body に "%d" 等が含まれても
// fmt が誤解釈しないようにするため）。
func firstLine(s string) string {
	if i := strings.IndexByte(s, '\n'); i >= 0 {
		return s[:i] + "…"
	}
	return s
}
```

### エラー処理（エラー種別 × メッセージ × exit code/HTTP status）

#### viewer（HTTP）

Issue F の envelope `{"error":{"code":"...","message":"..."}}` と `writeErr` をそのまま使う。
code は Issue F の既存語彙（`bad-request`/`not-found`/`bad-session-id`/`internal` 等）とハイフン
区切りの命名規則を共有する。

| 状況 | HTTP status | code | 由来 |
|---|---|---|---|
| Session ID 形式不正 | 400 | `bad-session-id` | `s.loadSession`（Issue F） |
| Session が存在しない | 404 | `not-found` | `s.loadSession`（Issue F） |
| legacy session への review 操作 | 400 | `legacy-read-only` | 本ハンドラ（新規） |
| リクエストボディが 64KiB 超 | 400 | `body-too-large` | 本ハンドラ（新規） |
| JSON decode 失敗 | 400 | `bad-request` | 本ハンドラ（Issue F の code を再利用） |
| `Apply` が `*ValidationError` を返す | 400 | 表「Kind 一覧とバリデーション表」のコード | `reviewstate.Apply` |
| raw.patch の再パース失敗 | 500 | `internal` | 本ハンドラ（Issue F の code を再利用） |
| `Apply` が想定外エラーを返す（バグ） | 500 | `internal` | 本ハンドラ |
| `session.Save` 失敗（disk I/O 等） | 500 | `internal` | 本ハンドラ |
| 認証/CSRF/Host 不一致 | 401/403/421 | Issue F 既定 | `Server.Handler()`（本ハンドラに到達しない） |

#### CLI（exit code）

| 状況 | exit code |
|---|---|
| 成功 | 0 |
| フラグ・引数不足、`--generate`/`--toggle` 同時指定・両方省略などの usage エラー | 2 |
| `session.Load` が `errors.Is(err, session.ErrInvalidID)` | 2 |
| `session.Load` のその他エラー（`ErrNotFound`/`ErrCorrupt`/`ErrUnsupportedVersion`。Issue C 設計書のエラー表に従う） | 1 |
| `reviewstate.Apply` が `*ValidationError` を返す | 1 |
| `diffparse.Parse`/`session.Save` の失敗 | 1 |
| `check --toggle <未知ID>` | 1 |

このサブコマンド群は secret block による exit 3 を返さない。review 操作は secrets-blocked
セッションでも許可されるため（次節）。

### セキュリティ要件（共通 R 参照 + この Issue 固有）

| 要件 | 適用 |
|---|---|
| R7（パス・ID検証） | viewer は `s.loadSession`（内部で `paths.ValidateSessionID` 実行済み）を再利用。CLI は `session.Load` の内部検証にそのまま従う。本 Issue が独自の ID 検証コードを重複して書くことは禁止 |
| R8（untrusted テキストのエスケープ） | JSON 応答は `encoding/json` の既定エスケープ（`<`,`>`,`&` を `\uXXXX` 化）に任せ `SetEscapeHTML(false)` を呼ばない。CLI は `Body`/`Title` を必ず `%s` の**引数**として渡し、書式文字列そのものへ埋め込まない（`fmt.Sprintf(userInput, ...)` の形を禁止。`fmt.Fprintf(w, "%s", userInput)` の形のみ許可） |
| R9（secret block は診断・記録用途を妨げない） | review 操作は secrets-blocked セッションでも許可する。gate 対象は「diff 本文の表示」（`GET .../diff`、`GET .../raw`）のみであり、`POST .../review` は Issue F 自身のルーティング表でも secret gate 列を持たない。理由: findings 確認→コメント記録という診断ワークフローを妨げないため（レビュー担当者は「何がブロックされたか」を見てコメントする必要がある） |
| 並行性・データ整合性 | 同一 session への並行 POST は `sessionMutexRegistry`（per-session `sync.Mutex`）で直列化する。CI の `-race` ゲートで検証する |
| DoS 耐性 | `http.MaxBytesReader` で 64KiB 上限。`comment.add` の Body は 10000 バイト上限、`check.add` の Title は 200 バイト上限（`Apply` 側でも重ねて検証するため、MaxBytesReader の上限を仮に緩めても Op 単位の上限は独立して効く） |
| ReDoS | `reviewstate` は正規表現を一切使わない（文字列比較・`strings.TrimSpace`・長さ判定のみ） |

## 実装手順（番号付き。ファイル単位で「何を作り、何をテストするか」）

1. `internal/reviewstate/reviewstate.go`: `Op`/`ValidationError`/`Report`/`Apply`/`Outstanding` と
   8 kind の適用ロジック・検証ヘルパーを実装する。単一ファイルにまとめる（8 kind はどれも短く、
   ファイルを分けるより線形に読めることを優先した）。テスト: 各 kind の正常系・異常系（次節の表）。
2. `internal/reviewstate/checklist_rules.go`: `checklistRules`/`applyChecklistGenerate` を実装する。
   テスト: 各ラベル1件ずつのマッチ、複数ラベル一致、重複防止（2回連続 generate）、ラベル無しでも
   「常に1件」が追加されること。
3. `internal/viewer/review.go`: `sessionMutexRegistry`/`handleReview` を実装する。Issue F の
   `api.go` に `parsedDiff` 相当のヘルパーが無ければ追加する（既存 `handleDiff` のロジックを
   置き換えるリファクタを含めてよい。Issue F のエラー処理・ルーティングは変更しない）。
   `server.go` の `Server` 構造体へ `reviewLocks sessionMutexRegistry` を追加する。`router.go` の
   `routes()` へ 1 行登録する。テスト: `httptest` で 64KiB 超・不正 JSON・各 kind の成功/失敗・
   legacy 拒否・secrets-blocked でも 200・並行 POST。
4. `internal/cli/cli.go` の `commands` map へ `"review"` エントリを追加する（1行）。
5. `internal/cli/review.go`: `runReview`/`loadApplySave`/5 サブコマンドを実装する。テスト:
   各サブコマンドの exit code、`--hunk` 省略検知、`--generate`/`--toggle` 排他、`--unresolve`。
6. 結合テスト: `t.TempDir()` に `session.Save` で fixture を作り、`Apply → session.Save → session.Load`
   の往復で `Review` が正しく永続化されることを確認する（viewer・CLI 双方の経路で）。

## テスト計画（必須テストケース表）

| # | テスト名 | 入力 | 期待結果 |
|---|---|---|---|
| 1 | decide_ok | 存在する path、State=`approved` | 成功。`Decisions[path].State=="approved"`、`UpdatedAt` 更新 |
| 2 | decide_unknown_path | 存在しない path | `*ValidationError{Code:"unknown-file"}` |
| 3 | decide_invalid_state | State=`"wat"` | `Code:"invalid-state"` |
| 4 | comment_add_ok_filewide | HunkIndex=-1, Line=0, Body="ok" | 成功。`Comments` に1件追加、ID が session ID 形式一致 |
| 5 | comment_add_ok_hunkline | 実在する hunk の実在 NewNo | 成功 |
| 6 | comment_add_unknown_path | 存在しない path | `Code:"unknown-file"` |
| 7 | comment_add_missing_hunk_index | HunkIndex=nil | `Code:"missing-hunk-index"` |
| 8 | comment_add_hunk_index_too_low | HunkIndex=-2 | `Code:"invalid-hunk-index"` |
| 9 | comment_add_hunk_index_too_high | HunkIndex=len(hunks) | `Code:"invalid-hunk-index"` |
| 10 | comment_add_line_on_filewide | HunkIndex=-1, Line=5 | `Code:"invalid-line"` |
| 11 | comment_add_line_not_in_hunk | HunkIndex=0, Line=99999 | `Code:"invalid-line"` |
| 12 | comment_add_body_empty | Body="   "（trim後空） | `Code:"invalid-body"` |
| 13 | comment_add_body_10000_ok | Body 長10000バイト | 成功 |
| 14 | comment_add_body_10001_fail | Body 長10001バイト | `Code:"invalid-body"` |
| 15 | comment_resolve_ok | 実在ID, Resolved=true | 成功。`Resolved==true` |
| 16 | comment_resolve_unresolve | 実在ID, Resolved=false | 成功。`Resolved==false` |
| 17 | comment_resolve_unknown_id | 存在しないID | `Code:"unknown-comment"` |
| 18 | comment_resolve_missing_resolved | Resolved=nil | `Code:"missing-resolved"` |
| 19 | comment_delete_ok | 実在ID | 成功。`Comments` から1件消える |
| 20 | comment_delete_unknown_id | 存在しないID | `Code:"unknown-comment"` |
| 21 | check_add_ok | Title="レビュー観点" | 成功。`Checklist` に1件追加、`Auto==false` |
| 22 | check_add_empty_title | Title="  " | `Code:"invalid-title"` |
| 23 | check_add_title_201 | Title 長201バイト | `Code:"invalid-title"` |
| 24 | check_toggle_ok | 実在ID, Done=true | 成功 |
| 25 | check_toggle_unknown_id | 存在しないID | `Code:"unknown-checklist-item"` |
| 26 | check_toggle_missing_done | Done=nil | `Code:"missing-done"` |
| 27 | checklist_generate_each_label | RiskLabels/NoiseLabels を1ラベルずつ持つ7ケース（サブテスト） | 各ケースで対応する文言が1件追加、`Auto==true` |
| 28 | checklist_generate_migration_and_sql | RiskLabels=["migration","sql"] | 「スキーマ変更の…」が1件のみ（2件にならない） |
| 29 | checklist_generate_no_labels | ラベル無しファイルのみ | 「重要ファイルから順に…」1件のみ追加 |
| 30 | checklist_generate_idempotent | generate を2回連続 | 2回目で件数が増えない |
| 31 | fileview_set_ok_single | Hidden=&true のみ | 成功。他フィールドは既定値のまま |
| 32 | fileview_set_unknown_path | 存在しない path | `Code:"unknown-file"` |
| 33 | fileview_set_all_nil | 4フィールドすべて nil | `Code:"empty-fileview-op"` |
| 34 | fileview_set_empty_noise_override | NoiseOverride=&"" | `Code:"invalid-noise-override"` |
| 35 | apply_unknown_kind | Kind="bogus" | エラーメッセージが `unknown op kind: "bogus"` と完全一致 |
| 36 | apply_updates_updated_at | 任意の成功 Op | `s.Review.UpdatedAt` が渡した `now` と一致 |
| 37 | apply_failure_no_partial_mutation | 失敗する Op（例: unknown-file） | `s.Review` が呼び出し前と完全に等しい（部分適用されていない） |
| 38 | outstanding_undecided_excludes_hidden | 3ファイル中1件が hidden かつ未決定 | `UndecidedFiles` に hidden ファイルを含まない |
| 39 | outstanding_unresolved_comments | Resolved混在の3コメント | `UnresolvedComments` が Resolved==false の2件のみ、元の順序を保持 |
| 40 | outstanding_risky_undecided_includes_hidden | risk label 付き かつ hidden かつ未 approved | `RiskyUndecided` に**含む**（hidden 除外は UndecidedFiles のみという仕様の回帰テスト） |
| 41 | outstanding_deterministic_order | 同一 Session で2回 `Outstanding` 呼び出し | 3リストとも完全に同じ順序 |
| 42 | roundtrip_apply_save_load | `Apply`→`session.Save`→`session.Load` | 再ロードした `Session.Review` が保存直前と（時刻精度を除き）一致 |
| 43 | http_body_too_large | 65KiB の JSON body で POST | 400、`body-too-large` |
| 44 | http_invalid_json | 不正 JSON で POST | 400、`bad-request` |
| 45 | http_success_returns_review | 有効な `decide` Op で POST | 200、body が更新後 `ReviewState` の JSON |
| 46 | http_legacy_session_rejected | legacy fixture の id へ POST | 400、`legacy-read-only` |
| 47 | http_secrets_blocked_still_allowed | `SecretsBlocked=true` fixture へ `comment.add` POST | 200（secret gate が適用されないことの回帰テスト） |
| 48 | http_concurrent_mutex | 同一 session へ `t.Parallel` で10並行 `comment.add` POST | 全10件が200。再ロード後 `len(Comments)==10`、ID が全て相異なる（データ破損なし） |
| 49 | cli_decide_ok | `review decide <id> <path> approved` | exit 0 |
| 50 | cli_decide_missing_args | `review decide <id> <path>`（stateなし） | exit 2 |
| 51 | cli_decide_invalid_state | `review decide <id> <path> bogus` | exit 1（`Apply` の `ValidationError`） |
| 52 | cli_comment_hunk_required | `review comment <id> <path> -m "x"`（`--hunk` 省略） | exit 2、stderr に `--hunk is required` |
| 53 | cli_comment_hunk_zero_explicit | `review comment <id> <path> --hunk 0 -m "x"` | exit 0（`--hunk 0` が「省略」と誤判定されないことの回帰テスト） |
| 54 | cli_resolve_default_and_unresolve | `review resolve <id> <cid>` / 同 `--unresolve` | 両方 exit 0。前者は `Resolved=true`、後者は `false` |
| 55 | cli_check_generate | `review check <id> --generate` | exit 0 |
| 56 | cli_check_toggle | `review check <id> --toggle <item-id>` | exit 0。2回連続実行で `Done` が反転を繰り返す |
| 57 | cli_check_both_flags | `review check <id> --generate --toggle x` | exit 2 |
| 58 | cli_check_no_flags | `review check <id>` | exit 2 |
| 59 | cli_list_ok | `review list <id>` | exit 0、stdout に3見出し（Undecided/Unresolved/Risky）を含む |
| 60 | cli_invalid_session_id | `review decide "../../etc/passwd" x approved` | exit 2（`session.Load` の `ErrInvalidID`） |
| 61 | cli_session_not_found | 正形式だが存在しない id | exit 1 |

## 受け入れ基準（Definition of Done）

- [ ] `internal/reviewstate` の公開 API（`Op`/`Apply`/`Outstanding`/`Report`/`ValidationError`）が
      本書のシグネチャと完全一致する
- [ ] テスト計画 61 ケースすべて実装・パス（攻撃・境界ケース 8〜14, 33〜34, 43〜48, 52〜53, 60 を含む）
- [ ] CI ゲート全通過: `gofmt` 差分ゼロ / `go vet` / `golangci-lint run`（gosec 含む）/
      `go test -race -cover ./...` / `govulncheck`（基準書 §7）
- [ ] `internal/reviewstate` の line coverage 80% 以上
- [ ] **新規依存ゼロ**（`go.mod` 変更なし。stdlib のみ）
- [ ] `internal/reviewstate` が `session`/`diffparse` 以外の `internal/*` パッケージへ依存しない
- [ ] `POST /api/sessions/{id}/review` が secrets-blocked セッションでも 200 を返す（テスト47で機械検証）
- [ ] 同一 session への 10 並行 POST でデータ破損が起きない（テスト48で `-race` 込みで検証）
- [ ] `sentinel review` の全サブコマンドが viewer と同じ `reviewstate.Apply` を通る（コードレビューで
      `Apply` 呼び出しが `internal/viewer/review.go` と `internal/cli/review.go` の2箇所のみであることを確認）

## 検証コマンド

```sh
gofmt -l . && go vet ./...
golangci-lint run ./internal/reviewstate/... ./internal/viewer/... ./internal/cli/...
go test -race -cover ./internal/reviewstate/... ./internal/viewer/... ./internal/cli/...
go test -race -cover ./...
govulncheck ./...

# 並行性テストの単独実行（race detector を必ず有効化する）
go test -race -run TestHandleReview_Concurrent ./internal/viewer/...
```

## 禁止事項（共通リスト + Issue 固有）

基準書 §5 の共通禁止事項（依存追加 / `sh -c` / `bufio.Scanner` / `math/rand` / innerHTML /
`http.FileServer(http.Dir(...))` / 0644 書き込み / 未検証 git 引数 / ローカル絶対パス出力 /
ローカル時刻 / fmt.Sprintf での HTML・URL 組み立て）に加え、本 Issue 固有:

1. `Apply`/`Outstanding` を含む `internal/reviewstate` 配下のいかなる関数も `os.Exit` を呼ばない
   （エラーは戻り値で返す。exit code の決定は `internal/cli` のみの責務）
2. `internal/reviewstate` から `internal/viewer` または `internal/cli` への import 禁止（下向きのみ
   の原則。reviewstate は `session`/`diffparse` のみに依存する）
3. `checklist.generate` のラベル判定で `internal/noise` を import しない（文字列リテラル比較のみ。
   §データ構造/API の理由参照）
4. `POST /api/sessions/{id}/review` ハンドラで `secretGate` を呼ばない（review 操作は
   secrets-blocked セッションでも許可するという確定仕様に反するため）
5. CLI で `Body`/`Title` などユーザー入力を `fmt.Sprintf`/`fmt.Fprintf` の**書式文字列**として使わない
   （必ず `%s` の引数として渡す）
6. `sessionMutexRegistry` を呼び出しごとに使い捨てない（`Server` にフィールドとして保持し、
   プロセス生存中は同一 session id に対して同一 `*sync.Mutex` を返す）
7. `internal/viewer/review.go` で `session.Load`/`paths.ValidateSessionID` を直接呼ばない
   （`s.loadSession` を再利用する。二重実装・検証漏れの温床になるため）
8. `internal/cli/review.go` で独自の repo root 探索コードを書かない（`findRepoRoot` を再利用する）

## 確定事項（旧・未決事項。人間承認済み）

1. **`cli → reviewstate` の依存**（確定・A案採用）: 基準書 §2 に追記済み。`cli → (session, gitio,
   guardrails/*, diffparse, viewer, export, fixprompt, agentlog, noise, reviewstate, version)` の列に
   `reviewstate` を含む形が正本となった。`internal/cli/review.go` が `reviewstate.Apply` を直接呼ぶ
   設計のまま実装してよい。
2. **CLI は `resolve` を含む5サブコマンド構成**（確定・A案採用）: 基準書 §4.7 は
   `sentinel review <list|comment|decide|resolve|check|fix-prompt|history> …` に更新済み
   （fix-prompt/history は #6 所有）。本書の5サブコマンド（list/comment/decide/resolve/check）設計を
   そのまま正とする。
3. **Body・Title の上限はバイト長で判定**（確定・本書採用のまま）: `len(string)`（Go の UTF-8 バイト長）
   による判定を正式に確定する。コードポイント数への変更は行わない。

## 未決事項（あれば。A/B 選択肢つきで人間承認待ち）

1. **Issue F/A の実コードと本書の統合ポイント（マーカー位置・ヘルパー名・`Server` フィールド追加）が
   ずれる可能性**: 本書は Issue F/A の設計書（実装前）を根拠に統合ポイントを記述している。
   実装時に F/A の実コードがこれと異なっていた場合、本 Issue の実装者は実コードを正としてこの節を
   PR 内で補記し、独自の別実装を作らないこと。

## 参考（要件 doc の該当節、関連 Issue、基準書の節番号）

- 基準書: §3.2（`ReviewState` 型・本 Issue が意味論を所有する範囲）、§4.6（POST /review の認可列・
  応答契約）、§4.7（CLI 契約）、§1（session ID 形式・exit code）、§2（パッケージ依存規則）、
  §5（R7〜R9・共通禁止事項）、§6（viewer 行の enforcement matrix）、§7（テスト・CI 標準）、
  §8（Issue K の行・Wave4・依存 C/F）
- 要件: `docs/requirements/product-requirements-ja.md` §6.4（レビュー知性: 確認チェックリスト、
  review decision記録）、§6.5（レビュー記録・エクスポート: comment thread、unresolved tracker）
- 関連 Issue: C（`session.ReviewState` 型・`Load`/`Save`/`NewID` の実装元）、F（viewer サーバ・
  `loadSession`/`writeErr`/parse キャッシュ・`findRepoRoot` の実装元）、A（`internal/cli` dispatch
  骨格）、J（noise/risk ラベル語彙。`checklist.generate` が読む）、B（`diffparse` 型。HunkIndex/Line
  検証に使用）、#6（`fixrequest.add` 拡張点の消費者）、#4追記/#5追記（本 Issue の API を使う
  フロントエンド UI）
