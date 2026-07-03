## 背景

SentinelはCodex作業中の差分確認体験から始まるため、レビューコメントや修正依頼をCodexへ戻す導線が重要になる。差分を見て終わりではなく、修正依頼、再生成、再レビューを同じsessionで追えるようにする。

## スコープ

- 選択したfile / hunk / line / commentからCodex向け修正指示を生成する
- 複数コメントをまとめて修正依頼にできる
- 修正前後のdiff snapshotをsession内で追跡する
- re-review対象だけを表示できる
- Codex threadへ貼り付けやすいMarkdown/command形式で出力する
- `sentinel review` から修正依頼を生成し、`sentinel diff` で再取得した差分へ関連付ける

## 完了条件

- review commentから修正依頼テキストを生成できる
- 修正後のdiffを同じsessionに関連付けられる
- before/afterのレビュー状態が追える
- Codexへ渡す出力が過不足なく、人間が編集しやすい

Parent: #1
Depends on: #5

---

# Issue #6 追記: fix prompt 生成 + re-review 連鎖

本節は既存 Issue #6 本文の下に追記する設計書である。Issue #6 のスコープ（Codex 向け修正指示生成、
before/after 追跡、re-review 対象表示）は変更しない。実装は行わず、設計のみを規定する。

## 背景 / 目的

Sentinel は AI エージェント（主に Codex）が生成した diff をローカルでレビューする作業場である
（要件 §1・§4.2）。v0.3 までで inline comment・review decision の記録が可能になる（Issue K）。

v0.4 の核心は「Codex feedback loop」（要件 §4.2 表・§6.4）である。人間がレビュー中に付けた
comment を、Codex に渡せる修正指示テキストへ変換し、修正後の再 diff を同一 session 系列として
追跡できるようにする。これにより「一時 overlay で差分を見る」体験から「レビュー完了まで進める」
体験（要件 §4.2「内包するときの設計原則」）へ接続する。

本 Issue が所有するのは、この feedback loop の生成・保存・連鎖表示ロジックである。
Codex への実際の送信（ネットワーク I/O）は行わない。人間がコピーして Codex thread に貼る
テキストを作るところまでが責務であり、これは基準書 ADR-10（外部送信機能は MVP に存在しない）
と整合する。

## スコープ（やること）

1. `internal/fixprompt` パッケージ新規作成: session の未解決/指定 comment から Codex 向け
   修正依頼 Markdown テキストを生成する `Generate` 関数。
2. `internal/cli/review.go` への `fix-prompt` サブコマンド追加
   （`sentinel review fix-prompt <session-id> ...`）。
3. `internal/cli/diff.go` への `--follow-up <parent-session-id>` フラグ追加
   （再 diff capture 時に `Session.Parent` を設定する）。
4. `internal/cli/review.go` への `history` サブコマンド追加
   （`sentinel review history <session-id>`。Parent チェーンを遡って表形式出力）。
5. `internal/reviewstate` の Apply 分岐へ `fixrequest.add` op の case を追加する設計
   （実装は Issue K 所有ファイルへの追記として、本 Issue が具体的な追記手順を規定する）。
6. viewer frontend（`internal/viewer/static/js/*`）への親子 session 表示
   （re-review バナー・親の未解決コメント読み取りパネル・優先表示の並び順追記）。
7. viewer server（`internal/viewer/api.go` 想定）への
   `GET /api/sessions/{id}` を親 session 取得のために frontend から追加呼び出しする経路の明記
   （新規 HTTP エンドポイントの追加はしない。既存エンドポイントの再利用のみ）。

## スコープ外（やらないこと・他 Issue の所有物）

| 項目 | 所有 Issue | 理由 |
|---|---|---|
| `internal/reviewstate` の `Apply` 関数本体・他 op（`comment.add`、`decision.set` 等） | K | 本 Issue は `fixrequest.add` 一 case のみ追記する |
| `internal/reviewstate` の `Comment`/`FileDecision` 意味論 | K | 基準書 §3.2 に明記済み。変更しない |
| Codex への実送信・API 連携 | なし（MVP 非対象） | ADR-10。人間がテキストをコピーする運用に留める |
| `internal/gitio` の diff 取得ロジック本体 | D | `--follow-up` は既存 capture フローに 1 ステップ足すのみ |
| viewer の認証・CSRF・CSP・bind 検証 | F | 既存 middleware をそのまま使う。変更しない |
| `internal/session.Save`/`Load` のファイル I/O 実装 | C | 本 Issue は `Session.Parent` フィールド（既に §3.2 で予約済み）を使うのみ |
| `internal/guardrails/escape` の関数実装 | E | `MarkdownFence`/`RedactRepoPath` をそのまま呼ぶ。シグネチャ変更しない |
| Markdown export（PR/Vault 向け） | #7 | 別コマンド。本 Issue の出力形式とは独立 |

## 依存関係

基準書 §8 の記載通り: 親 #1、依存元 K（review state）, D（`sentinel diff` capture CLI）。
加えて C（session schema・`Session.Parent` フィールド）、E（`escape.MarkdownFence`/`RedactRepoPath`）、
F（viewer API）、G（frontend 描画基盤）に暗黙依存する。Wave6（K, D 完了後）で実装する。

## 所有するファイル・パッケージ（新規作成する全ファイルの一覧）

```text
internal/fixprompt/
  fixprompt.go          # Generate 関数・テンプレート定義・エラー型
  fixprompt_test.go     # golden テスト・異常系テスト
  testdata/
    golden/*.md          # Generate() の期待出力（golden file）
    fixtures/*.patch     # テスト用 raw diff 断片

internal/cli/review.go への追記:
  - runReviewFixPrompt 関数（fix-prompt サブコマンド本体）
  - runReviewHistory 関数（history サブコマンド本体）

internal/cli/diff.go への追記:
  - --follow-up フラグの flag 登録・validation・Session.Parent 設定

internal/reviewstate/apply.go（Issue K 所有ファイルへの追記。新規作成しない）:
  - case "fixrequest.add": の 1 ブランチ追加

internal/viewer/static/js/render.js, state.js, api.js への追記:
  - 親子 session バナー描画・親 session の unresolved comment 読み取りパネル・並び順ロジック
```

## 設計

### データ構造 / API（Go シグネチャ。基準書 §4 との対応を明記）

`internal/fixprompt` は基準書 §2 のレイアウトに新規追加されるパッケージである
（`internal/fixprompt/ # Codex 修正依頼生成 … #6`）。依存方向は基準書 §2「原則」に従い
`cli → fixprompt` の一方向のみ。`fixprompt` は `session`・`diffparse`・`guardrails/escape` に依存してよい。

```go
package fixprompt

import (
    "errors"
    "fmt"

    "github.com/Saber5656/Sentinel/internal/diffparse"
    "github.com/Saber5656/Sentinel/internal/guardrails/escape"
    "github.com/Saber5656/Sentinel/internal/session"
)

// ErrSecretsBlocked は session.Guardrails.SecretsBlocked が true かつ
// SecretsAckAt が nil のときに返す。呼び出し側（cli）はこれを検出して exit code 3 にする。
var ErrSecretsBlocked = errors.New("fixprompt: session has unacknowledged secret findings")

// ErrNoComments は commentIDs が空かつ session に未解決 comment が 1 件もないとき、
// または commentIDs を明示指定したが対象が 0 件に絞られたときに返す。
var ErrNoComments = errors.New("fixprompt: no comments to include")

// UnknownCommentIDError は commentIDs に session.Review.Comments に存在しない ID が
//含まれていたときに返す。
type UnknownCommentIDError struct {
    ID string
}

func (e *UnknownCommentIDError) Error() string {
    return fmt.Sprintf("fixprompt: comment id %q not found in session", e.ID)
}

// Generate は session s と、s の raw.patch を diffparse.Parse 済みの d から、
// Codex 向け修正依頼 Markdown テキストを組み立てる。
//
// commentIDs が空スライス（または nil）の場合、s.Review.Comments のうち
// Resolved == false の全件を対象にする。
// commentIDs が非空の場合、その ID のみを対象にする（Resolved の値は問わない）。
// commentIDs に session に存在しない ID が 1 件でもあれば *UnknownCommentIDError を返す
// （他の ID が有効でも全体を失敗させる。部分成功を許さない）。
//
// 対象コメントが最終的に 0 件になった場合（未指定で未解決コメントが無い、または
// 指定 ID が対象だが該当なしになるケースは UnknownCommentIDError で先に弾かれるため
// ここでは「未解決コメントが0件」の場合のみ）は ErrNoComments を返す。
//
// s.Guardrails.SecretsBlocked が true かつ s.Guardrails.SecretsAckAt が nil の場合、
// 他のどのチェックよりも先に ErrSecretsBlocked を返す（本文組み立てを一切行わない）。
func Generate(s *session.Session, d *diffparse.Diff, commentIDs []string) (string, error) {
    // 実装詳細は「処理フロー」節を参照。ここはシグネチャ契約のみ。
    panic("design only")
}
```

型の対応関係:

- `s *session.Session` は基準書 §3.2 の `Session` 構造体そのもの。`s.Review.Comments []Comment`
  （`Comment.ID`/`Path`/`HunkIndex`/`Line`/`Body`/`Resolved`）を参照する。
- `d *diffparse.Diff` は基準書 §4.1 の `Diff` 構造体そのもの。呼び出し側（cli）が
  `session.Load` で得た raw.patch を `diffparse.Parse` した結果を渡す。`fixprompt` パッケージ内で
  raw.patch を再パースしない（ADR-7「表示モデルはロード時に再計算」の責務は呼び出し側にあり、
  `fixprompt` は純粋に文字列生成のみを担う）。
- `commentIDs []string` は CLI の `--comments id1,id2,...` をカンマ分割した結果、または
  `--all-unresolved` 指定時は呼び出し側が空スライスを渡す。

### 生成テンプレートの完全な本文（text/template）

`text/template`（HTML エスケープ不要な出力のため `html/template` ではなく `text/template` を使う。
ただし各値は後述の「値の事前処理」でエスケープ・整形してからテンプレートに渡すため、テンプレート内で
生の diff 行や comment body を直接埋め込んでも injection にはならない。値そのものは Markdown として
安全になるよう Go 側で組み立ててから渡す）。

```go
const tmplText = `以下のレビュー指摘を修正してください。

- Session: {{.SessionID}}
- Branch: {{.Branch}}
- Scope: {{.Scope}}

{{range .Items}}### {{.Index}}. {{.Path}}

{{.HunkHeader}}
{{if .HasCode}}{{.CodeFence}}
{{.CodeBlock}}
{{.CodeFence}}

{{end}}> {{.QuoteBody}}

{{end}}---

制約:
- 指摘範囲以外を変更しないこと
- 変更後にテストを実行すること
- 変更ファイル一覧を報告すること
`
```

テンプレートの `{{.Path}}` は「見出し行に file path と（分かれば）行番号を 1 つの文字列として
埋め込む」ためのフィールドであり、`Line` という別フィールドをテンプレート側では持たない
（行番号表示の要不要・書式は Go 側の文字列組み立てで確定してから渡す。テンプレートは
値をそのまま出力するだけにし、条件分岐をテンプレート内に持ち込まない）。

テンプレートに渡すデータ構造（`fixprompt.go` 内、非公開型）:

```go
type templateData struct {
    SessionID string
    Branch    string // 空なら "(unknown)"
    Scope     string // s.Repo.Scope。空なら "(unknown)"
    Items     []templateItem
}

type templateItem struct {
    Index      int    // 1 始まりの連番（出現順）
    Path       string // 見出し行に出す文字列。"path:line" または "path (hunk)"（下記「値の事前処理」参照）
    HunkHeader string // 対象 hunk の "@@ -a,b +c,d @@ heading" 行そのもの
    HasCode    bool   // false の場合 CodeFence/CodeBlock ブロックをテンプレートから省略する
    CodeFence  string // escape.MarkdownFence(CodeBlock) の返り値。HasCode==false なら未使用
    CodeBlock  string // diff 抜粋（+/-/space マーカー付き、複数行、末尾改行なし）。HasCode==false なら空文字列
    QuoteBody  string // Comment.Body を "> " 付き複数行 blockquote に変換済みの文字列
}
```

**フェンスと本文を分離する設計判断（明記必須）**: `CodeBlock`（diff 抜粋）はコードフェンス内に置き、
`QuoteBody`（人間の指摘本文）はフェンスの外側で `> ` blockquote にする。指摘本文をフェンス内に
入れない理由は、指摘本文が任意の自由記述テキストであり、その中に ` ``` ` を含む可能性があるため。
もし指摘本文もフェンスで囲むと、`escape.MarkdownFence` は「diff 抜粋」と「指摘本文」を別々に
評価するかフェンス文字列を共有するかの判断が必要になり、共有した場合は片方の内容が長いバッククォート
連続を持つと不要に長いフェンスを両方に強制する。分離すれば diff 抜粋だけを `MarkdownFence` で
保護すればよく、指摘本文は blockquote 記法（`> `）が Markdown のブロック区切り文字であるため
それ自体が fence 衝突を起こさない。よってテンプレート出力は「hunk 情報 → フェンス付き diff 抜粋 →
フェンスなし blockquote 指摘本文」の順で固定する。

### 値の事前処理（`Generate` 内、テンプレート実行前に行う）

1. **Header**: `SessionID = s.ID`、`Branch = s.Repo.Branch`（空文字なら `"(unknown)"` に置換）、
   `Scope = s.Repo.Scope`（空文字なら `"(unknown)"` に置換）。
2. **対象コメント抽出**（下記「処理フロー」節で確定した `[]session.Comment` を使う）。
3. **コメントごとのブロック生成**（出現順は「処理フロー」節のソート規則に従う）:
   - `Path`: `comment.Line != 0` の場合 `fmt.Sprintf("%s:%d", comment.Path, comment.Line)`。
     `comment.Line == 0`（hunk 全体コメント）の場合 `fmt.Sprintf("%s (hunk)", comment.Path)`。
     この文字列は見出し行にそのまま出力される最終形であり、テンプレート側では
     `{{.Path}}` として参照するのみで、行番号の有無による書式分岐はテンプレートに持ち込まない
     （分岐は Go 側のこの `Path` 組み立てだけで完結させる）。
   - `HunkHeader`: comment が属する `diffparse.Hunk` の `"@@ -%d,%d +%d,%d @@%s"` 形式
     （`OldStart,OldCount,NewStart,NewCount,SectionHeading` から re-format）。
     `comment.HunkIndex == -1`（file 全体コメント）の場合は `HunkHeader = "(file全体のコメント)"`。
   - `HasCode`: `comment.HunkIndex == -1`（file 全体コメント）の場合のみ `false`。それ以外は `true`。
   - `CodeBlock`: `HasCode == false` の場合は空文字列（フェンスブロックはテンプレートの
     `{{if .HasCode}}` により出力自体が省略される）。`HasCode == true` の場合、対象 hunk の
     `Lines []diffparse.Line` から次の「hunk 端でのコンテキスト切り詰め規則」で決めた
     `[start, end)` 範囲を抽出する。各行は `string(l.Kind) + l.Content`（`Kind` は
     `' '`/`'+'`/`'-'`/`'\\'` のいずれか。基準書 §4.1 の `LineKind` 定義通り）の形式で 1 行にし、
     複数行を `"\n"` で結合する（末尾に余分な `"\n"` を付けない）。
   - **hunk 端でのコンテキスト切り詰め規則（最終決定）**: hunk の `Lines` 長を `n` とする。
     - `comment.Line != 0` で中心行の index `i` が解決できた場合（「処理フロー」節手順4参照）:
       `start = max(0, i-10)`、`end = min(n, i+10)`（`end` は exclusive）。
       この範囲は中心行を含めて最大 20 行になる
       （hunk 先頭・末尾で `max`/`min` によりクランプされた場合はそれより少ない行数になる。
       21 行や 20 行ちょうどになるよう水増しはしない）。
     - `comment.Line == 0`（hunk 全体コメント。中心行なし）の場合: `start = 0`、
       `end = min(n, 20)`（hunk 先頭から最大 20 行）。
   - `CodeFence = escape.MarkdownFence(CodeBlock)`（基準書 §4.4 のシグネチャそのまま呼ぶ。
     「内容中の最長バッククォート連続+1（最低3）」を返すため、`CodeBlock` 内に ` ``` ` があっても
     4 連続以上のバッククォートでフェンスが自動的に上書きされ、Markdown レンダリング時に
     内側の ``` ``` ``` がコードブロックの終端と誤認されない）。
   - `QuoteBody`: `comment.Body` を `"\n"` で分割し、各行の先頭に `"> "` を付けて再結合する
     （空行は `">"` のみにする。末尾の空行は削除しない。`comment.Body` が空文字列の場合、
     `Comment.Body` は reviewstate 側（Issue K）が空文字列を許さない前提のため、ここでは
     防御的に `QuoteBody = "> (no comment body)"` にフォールバックする）。
4. `Items` はコメント数と同数の `templateItem` を持つ配列。

### 処理フロー（ステップ列挙）

1. **secret gate 判定（最優先）**: `s.Guardrails.SecretsBlocked && s.Guardrails.SecretsAckAt == nil`
   なら即座に `ErrSecretsBlocked` を返す。他のいかなる検証（comment ID 存在確認含む）よりも先に行う。
2. **対象コメントの決定**:
   a. `commentIDs` が空（`len(commentIDs) == 0`）の場合: `s.Review.Comments` を先頭から走査し、
      `Resolved == false` の要素のみを対象集合とする。対象集合が 0 件なら `ErrNoComments` を返す。
   b. `commentIDs` が非空の場合: `commentIDs` を先頭から走査し、各 ID について
      `s.Review.Comments` を線形探索する。見つからない ID があれば、その時点で
      `&UnknownCommentIDError{ID: id}` を返す（残りの ID を検証せず、最初に見つからなかった
      ID で即座に打ち切る。決定的な挙動にするため走査順は `commentIDs` の指定順とする）。
      全 ID が見つかった場合、対象集合は `commentIDs` の指定順に対応する `Comment` 値の並びとする
      （`Resolved` の値は問わない。明示指定は解決済みコメントも許可する）。
      対象集合が 0 件になることは `commentIDs` が空でない限り発生しないため、
      このパスでの `ErrNoComments` 判定は不要（`commentIDs` は関数シグネチャ上 `[]string` であり、
      呼び出し側が空でない非 nil スライスかつ要素も空文字列というケースは
      「存在しない ID」として `UnknownCommentIDError` で弾かれる）。
3. **hunk 解決**: 対象集合の各 `Comment` について、`d.Files` から `Path == comment.Path`
   （`ChangeKind == "renamed"` の場合は `NewPath` と比較。旧パスへのコメントは Issue K の
   `Comment.Path` が常に新パスを指す前提とする）の `FileDiff` を探す。見つからない場合、
   または `comment.HunkIndex >= 0` だが `len(FileDiff.Hunks) <= comment.HunkIndex` の場合は、
   **`fmt.Errorf("fixprompt: comment %s references missing file or hunk in current diff", comment.ID)`**
   でラップしたエラーを返す（diff 側が古い、または破損しているケース。これは
   `UnknownCommentIDError` とは別のエラー型ではなく通常の `error` でよい。exit code は
   cli 側で「実行時エラー」= 1 として扱う）。
4. **中心行 index の解決**: `comment.Line != 0` の場合、対象 hunk の `Lines` から
   `NewNo == comment.Line`（`comment.Line` は新側行番号。基準書 §3.2 の `Comment.Line` コメント
   「新側行番号」に従う）を満たす最初の要素の index を中心行とする。見つからない場合は
   hunk の `Lines` 先頭（index 0）を中心行とする（フォールバック。エラーにはしない。
   古い diff に対するコメントが多少ずれても生成自体は継続できるようにするため）。
   `comment.Line == 0` の場合は中心行なしとして「値の事前処理」節の hunk 全体抽出規則を適用する。
5. **テンプレート値組み立て**: 「値の事前処理」節の手順で `templateData` を構築する。
   `Items` の順序は「対象集合」の順序（2a の場合は `s.Review.Comments` の出現順、
   2b の場合は `commentIDs` の指定順）をそのまま使う。`Index` は 1 始まりでこの順に採番する。
6. **テンプレート実行**: `text/template.New("fixprompt").Parse(tmplText)` を `Generate` 呼び出しごとに
   都度パースする（パッケージ変数として `sync.Once` 等でキャッシュしてもよいが必須ではない。
   `Parse` はテンプレート文字列が定数のため実行時エラーにならず、`must` パターンでパニックにしても
   よいが、`Generate` 自体は `panic` せず `error` を返す関数として実装すること）。
   `template.Execute` の結果を `strings.Builder` に書き込み、`.String()` を返り値の `string` とする。
7. **返り値**: 生成テキストと `nil` エラーを返す。

### エラー処理（エラー種別 × メッセージ × exit code/HTTP status）

`internal/fixprompt` 自体は HTTP を持たないため exit code のみ規定する（CLI 側 `review.go` の
`fix-prompt` サブコマンドが `Generate` の返り値をこの表に従って変換する）。

| エラー種別 | 発生条件 | メッセージ（stderr） | exit code |
|---|---|---|---|
| `fixprompt.ErrSecretsBlocked` | secret gate 未通過 | `error: session <id> has unacknowledged secret findings; re-run with --allow-secrets or acknowledge via sentinel diff --allow-secrets` | 3 |
| `fixprompt.ErrNoComments` | 未解決コメント 0 件（`--all-unresolved` 相当時） | `error: no unresolved comments in session <id>` | 1 |
| `*fixprompt.UnknownCommentIDError` | 指定 ID が存在しない | `error: comment id "<id>" not found in session <id>` | 1 |
| その他の `Generate` エラー（hunk/file 不一致） | diff が古い/破損 | `error: <err.Error()>` | 1 |
| `--comments` と `--all-unresolved` 同時指定 | CLI flag 検証（`Generate` 呼び出し前） | `error: --comments and --all-unresolved are mutually exclusive` | 2 |
| `--comments` も `--all-unresolved` も未指定 | CLI flag 検証 | 既定値として `--all-unresolved` 相当（空 `commentIDs`）にフォールバックする（エラーにしない。使いやすさ優先） | - |
| session id 不正形式 | `paths.ValidateSessionID` 失敗（cli 側で先に呼ぶ） | `error: invalid session id "<id>"` | 2 |
| session 不存在 | `session.Load` が `os.ErrNotExist` 相当 | `error: session <id> not found` | 1 |
| `--out` 指定先が既存ファイルかつ `--force` 未指定 | CLI 側 os.Stat 判定 | `error: output file <path> already exists; use --force to overwrite` | 1 |

### secret gate の根拠（明記必須）

`SecretsBlocked && SecretsAckAt == nil` の session を拒否する理由:
基準書 §4.4「block 挙動」により、secret findings が 1 件でもあれば session は
`SecretsBlocked=true` で保存される（診断のため喪失させない設計）。この状態のまま
`fixprompt.Generate` が diff 抜粋（`CodeBlock`）を組み立てて Codex thread に貼るテキストへ
含めてしまうと、secret を含む可能性のある生の diff 行が Codex という外部 AI サービスへの
入力テキストとして人間にコピーされる導線を作ってしまう。これは基準書 §6「fix prompt（#6）」の
enforcement matrix で「export と同じ gate（Codex へ渡す文章に secret を混ぜない）」と明記されて
おり、本設計はこれをそのまま踏襲する。

逆に、`SecretsBlocked == false` の session（そもそも secret findings が 0 件）であれば、
`s.Guardrails.SecretFindings` が空であることが保証されており、diff 抜粋のどの行にも
検出済み secret パターンは含まれない。そのため抜粋を安全に Codex へ渡せると判断できる
（secret 検出ルール自体の検出漏れ・偽陰性はこのゲートの範囲外の既知の限界であり、
本 Issue が新たに解決する課題ではない）。

`--allow-secrets` で承認済み（`SecretsAckAt != nil`）の session は、ユーザーが明示的に
「secret を含むと分かった上で先に進める」と判断済みであるため、`fixprompt.Generate` もこれを
尊重して通す（ADR-4 の一貫適用）。

### 保存: `fixrequest.add` op

生成成功時、CLI 側（`review.go` の `fix-prompt` サブコマンド）は `Generate` の返り値を
`internal/reviewstate` の Apply 経由で `s.Review.FixRequests` へ追記し、`session.Save` を呼ぶ。
Apply 経由にする理由は、viewer からの POST 経路と CLI からの直接呼び出し経路で同じ検証ロジックを
再利用するため。基準書 §3.2 では `ReviewState.FixRequests []FixRequest` フィールドと
`FixRequest{ID, CreatedAt, CommentIDs, Text}` が既に v1 スキーマとして予約されている。

**Issue K の `internal/reviewstate` の `Op`/`Apply` は確定済みである。** 以下はその確定シグネチャに
一致させた追記手順である（旧稿は K 未参照のため `apply.go`・`fmt.Errorf`・`time.Now()` 直接呼び出し・
異なるエラー文言を仮置きしていたが、いずれも誤りだったため本節で修正した）。

訂正点の要約:
- 追記先ファイルは `internal/reviewstate/apply.go` ではなく **`internal/reviewstate/reviewstate.go`**
  （K の「所有するファイル」節に明記された唯一の Apply 実装ファイル）。
- `Apply` のシグネチャは `func Apply(s *session.Session, d *diffparse.Diff, op Op, now time.Time) error`
  であり、**`now` は呼び出し側から渡される引数**である。`fixrequest.add` の case 内で `time.Now()` を
  直接呼んではならない（他の7 kind と同じ規約）。
- エラーは `*reviewstate.ValidationError`（`Code`/`Message` フィールド、`newErr(code, format, a...)`
  ヘルパーで構築）を返す。素の `fmt.Errorf` を返さない。
- 未知 kind のエラー文言は K の確定文言 `unknown op kind: %q`（`unknown-kind` コード）であり、
  「`unknown review op kind %q`」ではない。
- `s.Review.UpdatedAt = &now` の設定は `Apply` 本体の `switch` の外側で共通処理されるため
  （K の dispatch skeleton 参照）、`fixrequest.add` の case 内で重複して設定しない。

`internal/reviewstate/reviewstate.go` の `Apply` 内 `switch op.Kind { ... }` へ次の case を追加する
（`Op` 構造体に `CommentIDs []string`・`Text string` フィールドを追加する。JSON タグは
`commentIds,omitempty` / `text,omitempty` とし、K の既存フィールドの命名規則
—`camelCase`・`omitempty`—に合わせる）:

```go
case "fixrequest.add":
    err = applyFixRequestAdd(s, op, now)
```

```go
func applyFixRequestAdd(s *session.Session, op Op, now time.Time) error {
    if len(op.CommentIDs) == 0 {
        return newErr("missing-comment-ids", "fixrequest.add requires at least one comment id")
    }
    if strings.TrimSpace(op.Text) == "" {
        return newErr("invalid-text", "fixrequest.add requires non-empty text")
    }
    fr := FixRequest{
        ID:         session.NewID(now), // Comment.ID と同じ生成規則（基準書 §3.2 準拠）
        CreatedAt:  now,
        CommentIDs: op.CommentIDs,
        Text:       op.Text,
    }
    s.Review.FixRequests = append(s.Review.FixRequests, fr)
    return nil
}
```

`Apply` 本体の `switch` は次のように変わる（K の dispatch skeleton への追記箇所を明示する。
既存の7 kind の分岐・`default:` のエラー・`s.Review.UpdatedAt = &now` の共通処理は変更しない）:

```go
	case "fileview.set":
		err = applyFileViewSet(s, op)
	case "fixrequest.add":
		err = applyFixRequestAdd(s, op, now)
	default:
		return newErr("unknown-kind", "unknown op kind: %q", op.Kind)
	}
```

`CommentIDs` の各 ID が実際に `s.Review.Comments` に存在するかの検証は `Apply` 層では行わない
（`fixprompt.Generate` の時点で既に検証済みのため。`Apply` は「空でないこと」のみを見る）。

CLI からの呼び出し順序: `fixprompt.Generate` 成功 →
`reviewstate.Apply(s, d, reviewstate.Op{Kind: "fixrequest.add", CommentIDs: commentIDs, Text: text}, time.Now().UTC())`
（`d` は CLI 側が既に `diffparse.Parse` 済みの `*diffparse.Diff`。`commentIDs` は `Generate` が内部で
確定した対象コメントの ID 一覧を使う。CLI 引数の生文字列をそのまま渡さない） →
`session.Save(sentinelDir, s, rawPatch)`。

### CLI: `sentinel review fix-prompt`

```text
sentinel review fix-prompt <session-id> [--comments id1,id2,...] [--all-unresolved] [--out <file>] [--force]
```

| フラグ | 既定値 | 意味 |
|---|---|---|
| `<session-id>`（位置引数、必須） | なし | 対象 session。`paths.ValidateSessionID` を最初に通す |
| `--comments <id1,id2,...>` | 未指定 | カンマ区切り comment ID。`--all-unresolved` と併用不可 |
| `--all-unresolved` | 未指定時のデフォルト動作として扱う（明示指定は任意） | 未解決コメント全件を対象にする |
| `--out <file>` | 未指定 = stdout | 生成テキストの出力先ファイル |
| `--force` | false | `--out` の対象ファイルが既存でも上書きする |

検証順序:
1. `--comments` と `--all-unresolved` が両方明示指定されていれば usage エラー（exit 2）。
2. `session-id` を `paths.ValidateSessionID` で検証（exit 2）。
3. `session.Load` で session と raw.patch を取得（不存在は exit 1）。
4. `diffparse.Parse` で raw.patch から `*diffparse.Diff` を得る。
5. `commentIDs` を確定（`--comments` 指定時はカンマ分割した非空文字列のスライス。
   空文字列要素が混入した場合、例えば `--comments id1,,id2` は空文字列を 1 つの ID として扱い、
   `UnknownCommentIDError{ID: ""}` に帰着させる。特別扱いしない）。
6. `fixprompt.Generate(s, d, commentIDs)` を呼ぶ。エラーは「エラー処理」表の通り変換する。
7. 成功時、`reviewstate.Apply` → `session.Save`（保存: 節の手順通り）。
8. **出力**: `--out` 未指定なら生成テキストを stdout にそのまま書く（末尾に余分な改行を足さない。
   テンプレート自体が末尾 `"\n"` で終わるためそのままで良い）。
   `--out <file>` 指定時は次の手順でファイル書き込みする:
   a. `os.Stat(file)` でファイル存在確認。存在し、かつ `--force` 未指定なら
      「エラー処理」表の `--out` 既存エラーを返す（exit 1）。session の保存（手順7）は
      **既に完了させた後**でこのチェックを行う（生成・保存自体は成功しているため、
      出力ファイル書き込みの失敗で `fixrequest.add` の記録を失わせない設計とする）。
   b. `os.WriteFile(file, []byte(text), 0600)`（基準書 §5 の「0644 での session 書き込み」禁止に
      準拠し、fix-prompt 出力も 0600 で書く。session ディレクトリ外の任意パスに書くファイルだが、
      修正指示テキストという機微情報に準じるものとして同じパーミッションを適用する）。
      `--force` かつ既存ファイルの場合も同じ `os.WriteFile` で上書きする（`O_TRUNC` 相当）。
   c. 成功時、stderr に人間向けメッセージ `wrote fix prompt to <file>` を出す（stdout は空、
      または `--json` 指定時は `{"file":"<file>","fixRequestId":"<id>"}` を stdout に出す。
      `--json` の扱いは基準書 §4.7「`--json` 時は stdout に JSON のみ」に従う）。

### 再 review 連鎖: `sentinel diff --follow-up`

```text
sentinel diff --follow-up <parent-session-id> [既存 diff フラグを通常通り併用]
```

処理順序:
1. 既存の `sentinel diff` の capture フロー（scope 決定 → `gitio.Diff` → `perf.Classify` →
   `secrets.ScanPatch` → session 組み立て）を**変更せずそのまま実行する**。
   `--follow-up` は capture 内容そのものには一切影響しない。
2. capture 完了直前（`session.Save` 呼び出し前）に、`--follow-up` が指定されていれば
   以下を行う:
   a. `paths.ValidateSessionID(parentID)` で形式検証（exit 2）。
   b. `session.Load(sentinelDir, parentID)` で親 session の存在を検証する
      （legacy session への follow-up は不可とする。`session.LoadLegacy` は呼ばない。
      `Load` が失敗したら「親 session が存在しない」エラーとして扱う）。
   c. 検証成功後、新しく組み立て中の `session.Session` の `Parent` フィールド
      （基準書 §3.2 の `Parent string \`json:"parentSessionId,omitempty"\``）に
      `parentID` を設定する。
3. 通常通り `session.Save` を実行する。

エラー処理:

| エラー種別 | 条件 | メッセージ | exit code |
|---|---|---|---|
| `--follow-up` の値が不正な session id 形式 | `ValidateSessionID` 失敗 | `error: invalid --follow-up session id "<id>"` | 2 |
| 親 session が存在しない | `session.Load` 失敗 | `error: --follow-up parent session <id> not found` | 1 |

「通常 capture 後に `Session.Parent` に設定する」という指示通り、親存在検証は capture の
成否そのものには影響させない設計にする（親検証で先にエラーになった場合、diff capture 自体は
まだ `session.Save` されていないため、副作用は残らない。手順1で capture 処理は完了しているが
メモリ上の `*session.Session` があるだけで、`Save` は手順3で初めて呼ばれるため、
親検証エラー時は `Save` に到達せず session は保存されない）。

### CLI: `sentinel review history`

```text
sentinel review history <session-id>
```

処理:
1. `session-id` を `ValidateSessionID` → `session.Load` で検証・取得。
2. `chain []*session.Session` を組み立てる。`current := loaded session`、
   `visited := map[string]bool{}` を用意し、次のループを回す:

   ```go
   chain := []*session.Session{current}
   visited := map[string]bool{current.ID: true} // 訪問済み ID。起点を含む
   truncated := false
   for len(chain) < 50 && current.Parent != "" {
       if visited[current.Parent] {
           truncated = true // 循環検出（例: a→b→a）。親を追加せず打ち切る
           break
       }
       parent, _, err := session.Load(sentinelDir, current.Parent)
       if err != nil {
           break // 親が読めない（削除済み等）。エラーにせずチェーンをここで打ち切る
       }
       chain = append(chain, parent)
       visited[parent.ID] = true
       current = parent
   }
   if len(chain) >= 50 && current.Parent != "" {
       truncated = true // 50件到達時点でまだ親がある
   }
   ```

   `truncated == true` の場合のみ stderr に警告を出す:
   `warning: history chain truncated at 50 sessions or cycle detected (stopped at <last id>)`。
3. 出力（人間向け表形式。列は id / createdAt / files / +/- / decision 集計）:

   ```text
   ID                          CREATED AT            FILES  +/-       DECISIONS
   20260703T091500Z-a1b2c3     2026-07-03T09:15:00Z  4      +120/-45  approved:2 needs-change:1 not-reviewed:1
   20260702T140000Z-9f8e7d     2026-07-02T14:00:00Z  3      +80/-20   approved:3
   ```

   各行の `FILES` は `len(session.Files)`、`+/-` は `TotalAdditions`/`TotalDeletions` 相当
   （`FileMeta.Additions`/`Deletions` の合計。基準書 §3.2 の `FileMeta` に集計済みフィールドは
   ないため、`history` コマンドがこの場で `sum(f.Additions)`/`sum(f.Deletions)` を計算する）。
   `DECISIONS` は `s.Review.Decisions map[string]FileDecision` の `State` 値ごとの件数を
   `state:count` 形式でスペース区切り列挙する（0件の state は表示しない。表示順は
   `approved`, `needs-change`, `question`, `ignored`, `not-reviewed` の固定順）。
   表示順序は `chain` の並び順（先頭が指定 session、以降は親へ遡る順）のまま、最新→最古で表示する。
   `truncated == true` の場合、表の下に `(chain truncated; see warning above)` を追記する。
   `--json` 指定時は `[]HistoryEntry` を stdout に JSON で出す（`HistoryEntry` は
   `{id, createdAt, files, additions, deletions, decisions: map[string]int, parent}` のフィールドを
   持つ非公開型を想定。基準書 §4.7 の `--json` 契約に従い、この場合は人間向けメッセージを出さない）。

## viewer 表示（親子 session バナー・読み取り専用パネル・並び順）

### re-review バナー

`internal/viewer/static/js/render.js`（想定ファイル）が session meta（`GET /api/sessions/{id}`
の応答。基準書 §4.6「session.json 内容」の既存契約であり新規フィールド追加は不要。
`parentSessionId` は Go タグ `json:"parentSessionId,omitempty"` のまま応答に含まれる）を
描画する際、`parentSessionId` が空文字列でなければ diff pane 上部に固定のバナー要素を追加描画する。

バナー仕様:
- 表示文言: `re-review of <parent-id>`。`<parent-id>` はリンクテキストとして
  `/s/<parent-id>` への `<a>` タグにする（既存ルーティング `GET /s/<id>` をそのまま使う。
  基準書 §4.6 の既存ルートであり新規追加不要）。
- 生成方法: R8 準拠で `document.createElement('a')` + `.textContent = parentID` +
  `.setAttribute('href', '/s/' + encodeURIComponent(parentID))`
  （`innerHTML` は使わない。基準書 §5「innerHTML 禁止」に従う）。
- 挿入位置: file list より上、diff pane のヘッダ直下（既存レイアウトの最上部固定領域）。

### 親の未解決コメント読み取りパネル

`parentSessionId` が存在する場合、frontend は `GET /api/sessions/<parent-id>` を追加で
1 回呼び出す（基準書 §4.6 の既存エンドポイントをそのまま再利用する。新規 HTTP エンドポイントの
追加はしない）。取得した親 session の `review.comments` のうち `resolved == false` の要素を、
折りたたみ可能な読み取り専用パネル（例: 「親レビューの未解決コメント (N件)」というアコーディオン
ヘッダ）に列挙する。各コメントは `path:line` とコメント本文を `textContent` で描画する
（R8 準拠。クリック等の編集操作は持たない。このパネルからの comment 追加・decision 変更は
一切できない）。

**decision/comment の自動引き継ぎをしない設計判断（明記必須）**: 親 session の decision や
comment を、re-review 先の子 session へ自動的にコピー・適用することはしない。理由は、
修正後の diff は本質的に別物（別の raw.patch、別の hunk 構成）であり、「親 session である
file X の hunk 3 が approved だった」という判断を、修正後の file X の（行番号がずれた、
あるいは内容が変わった）hunk へ機械的に引き継ぐと、実際には変更されているにもかかわらず
古い承認判断が誤って有効に見えてしまう「誤承認リスク」が生じる。特に修正依頼で意図した
変更点が正しく反映されたかどうかの確認こそが re-review の目的であるため、確認前に
承認状態を引き継ぐことは目的と矛盾する。よって親の情報は「参照可能だが読み取り専用」に
留め、子 session 上の decision/comment は常に子 session 自身の review 操作（Issue K の
既存 API）でゼロから記録させる。

### 「re-review 対象だけ表示」の充足（並び順規則への追記）

`sentinel review history` が before/after の decision 集計比較を表形式で出す（上記
「CLI: `sentinel review history`」節の通り）ことに加え、viewer frontend 側では次の並び順ルールを
既存の file list 並び順規則に追記する（Issue G/#4 が定義した既存の並び順ロジックへの
追記であり、既存規則を置き換えない）:

`parentSessionId` を持つ session を表示中、かつ親 session の未解決コメントが存在する場合、
file list のデフォルトフィルタ状態に **`filter=review-needed`** を追加する。この filter は
「親 session の未解決コメントの `path` に一致する file」を優先的に上位表示する
（既存の noise/risk ラベルによる並び順が Issue J/#4 で定義済みである前提で、
本 Issue はその並び順の**手前に** review-needed 一致 file を挿入する追加ソートキーとして
扱う。具体的なソート実装は Issue #4/G が所有する `state.js`/`render.js` の並び替え関数へ、
本 Issue が「review-needed 一致 file を最優先」という 1 つの比較条件を追加する形で統合する）。
`filter=review-needed` はデフォルトで有効だが、ユーザーが明示的に他の filter へ切り替えれば
解除される（他の filter トグルと同じ UI 挙動に従う。新規 UI コンポーネントは追加せず、
既存 filter トグル群に 1 選択肢を足すのみ）。

## 実装手順（番号付き。ファイル単位で「何を作り、何をテストするか」）

対応するテストケースの詳細（入力・期待結果）は後続の「テスト計画」表に一元化する。
ここでは実装対象ファイルとテストファイルの対応のみ列挙する。

1. **`internal/fixprompt/fixprompt.go` 作成**: `Generate` 関数、`ErrSecretsBlocked`/
   `ErrNoComments`/`UnknownCommentIDError`、`templateData`/`templateItem`、`tmplText` 定数を実装。
   テストは `fixprompt_test.go`（`TestGenerate_*` 群）と `testdata/golden/`（手動コミット。
   基準書 §7「`testdata/` に golden ファイル」規約に従う）。
2. **`internal/reviewstate/apply.go` への追記**（Issue K 実装完了後に着手。Issue K の
   実際のシグネチャに合わせて「保存」節の追記手順を適用する）: `fixrequest.add` case の追加。
   テストは既存 `apply_test.go`（Issue K 所有）への追記（`TestApply_FixRequestAdd_*` 群）。
3. **`internal/cli/review.go` への `fix-prompt` サブコマンド追加**: flag 定義
   （`--comments`, `--all-unresolved`, `--out`, `--force`）、相互排他検証、
   `session.Load` → `diffparse.Parse` → `fixprompt.Generate` → `reviewstate.Apply` →
   `session.Save` → 出力（stdout/`--out`）の一連の呼び出しを実装。
   テストは `review_test.go`（`TestCLI_FixPrompt_*` 群。`t.TempDir()` に fixture session を配置）。
4. **`internal/cli/diff.go` への `--follow-up` フラグ追加**: 既存 flag 群に追加し、
   capture フロー末尾（`session.Save` 直前）に親検証・`Parent` 設定を挿入。
   テストは `diff_test.go`（`TestCLI_Diff_FollowUp_*` 群）。
5. **`internal/cli/review.go` への `history` サブコマンド追加**: チェーン遡り・循環検出・
   50件上限・表形式出力・`--json` 出力を実装。
   テストは `review_test.go`（`TestCLI_History_*` 群。循環参照 fixture を `t.TempDir()` 上に手作り）。
6. **`internal/viewer/static/js/render.js`／`state.js`／`api.js` への追記**:
   re-review バナー描画関数、親 session 取得・未解決コメントパネル描画関数、
   `review-needed` 並び順キーの追加。frontend の自動テスト手法は Issue G の設計に従う。
   検証観点は「バナー要素が `parentSessionId` の有無で出し分けられること」
   「未解決コメントパネルが decision/comment 操作 API を一切呼ばないこと」の2点。
7. **CI 確認**: `gofmt`/`go vet`/`golangci-lint`/`go test -race -cover`/`govulncheck` を
   全て通す（基準書 §7）。`internal/fixprompt` は新規パッケージのため line coverage 80% 以上。

## テスト計画（必須テストケース表）

| テスト名 | 入力 | 期待結果 |
|---|---|---|
| `TestGenerate_Golden_SingleComment` | 1 file・1 hunk・comment 1件（fence 衝突なし） | golden ファイルと完全一致するテキスト |
| `TestGenerate_Golden_FenceCollision` | comment body に ` ``` ` を含む diff 抜粋（コード内に3連続バッククォート） | `CodeFence` が4連続以上のバッククォートになり、golden ファイルと一致 |
| `TestGenerate_Golden_JapaneseComment` | comment body が日本語（マルチバイト文字を含む） | blockquote 変換後も文字化けせず golden ファイルと一致（UTF-8 バイト列として比較） |
| `TestGenerate_Golden_MultipleComments` | 3件の comment（異なる file/hunk） | `Index` が1,2,3で採番され、指定順（`commentIDs` 指定時）または出現順（未指定時）で golden ファイルと一致 |
| `TestGenerate_Golden_HunkEdgeTruncation` | comment の中心行が hunk 先頭から3行目・末尾から2行目 | 前後の実際の存在行数までしか抽出されない（20行に水増ししない）。golden ファイルと一致 |
| `TestGenerate_Golden_FileLevelComment` | `HunkIndex == -1` の file 全体コメント | `CodeBlock` セクションが省略され `HunkHeader = "(file全体のコメント)"` で golden ファイルと一致 |
| `TestGenerate_UnknownCommentID` | `commentIDs = ["not-exist"]` | `*UnknownCommentIDError` を返す。`errors.As` で型検出できる |
| `TestGenerate_UnknownCommentID_PartialValid` | `commentIDs = ["valid-id", "not-exist"]` | 最初の不正 ID で `*UnknownCommentIDError{ID:"not-exist"}` を返す（valid-id は無視され部分成功しない） |
| `TestGenerate_NoUnresolvedComments` | `commentIDs = nil`、session の全 comment が `Resolved == true` | `ErrNoComments` を返す |
| `TestGenerate_ZeroComments_EmptySession` | `commentIDs = nil`、`s.Review.Comments` が空スライス | `ErrNoComments` を返す |
| `TestGenerate_SecretsBlocked_NoAck` | `SecretsBlocked=true, SecretsAckAt=nil` | 他の入力に関わらず `ErrSecretsBlocked` を最優先で返す（本文組み立てなし） |
| `TestGenerate_SecretsBlocked_Acked` | `SecretsBlocked=true, SecretsAckAt=<非nil>` | 正常に生成される（secret gate を通過） |
| `TestGenerate_SecretsNotBlocked` | `SecretsBlocked=false` | 正常に生成される |
| `TestCLI_FixPrompt_ExitCode3_Blocked` | blocked session に対して `sentinel review fix-prompt` を実行 | exit code 3、stderr に secret gate メッセージ |
| `TestCLI_FixPrompt_Out_FileMode0600` | `--out /tmp/x.md` 指定、ファイル未存在 | 生成後、`os.Stat` で mode が `0600` であることを確認 |
| `TestCLI_FixPrompt_Out_ExistingWithoutForce` | `--out` 対象が既存ファイル、`--force` 未指定 | exit code 1、ファイル内容は変更されない |
| `TestCLI_FixPrompt_Out_ExistingWithForce` | `--out` 対象が既存ファイル、`--force` 指定 | 上書きされ exit code 0 |
| `TestCLI_FixPrompt_MutuallyExclusiveFlags` | `--comments a --all-unresolved` 同時指定 | exit code 2、stderr に相互排他メッセージ |
| `TestCLI_Diff_FollowUp_ParentNotFound` | `--follow-up <存在しないID>` | exit code 1、session は保存されない（`.sentinel/sessions/` にディレクトリが増えない） |
| `TestCLI_Diff_FollowUp_ParentInvalidFormat` | `--follow-up "../../etc/passwd"` | exit code 2（`ValidateSessionID` で拒否。パス traversal 攻撃ケース） |
| `TestCLI_Diff_FollowUp_Success` | `--follow-up <存在するID>` | capture 成功、生成された `session.json` の `parentSessionId` が指定値と一致 |
| `TestCLI_History_LinearChain` | a→b→c の3件チェーン（循環なし） | 3行の表形式出力、`truncated` 警告なし |
| `TestCLI_History_CycleDetected` | a.Parent=b, b.Parent=a（循環） | `truncated` 警告を stderr に出し、chain は `[a, b]` の2件で打ち切り（3件目で a が再訪問され停止） |
| `TestCLI_History_50Limit` | 60件の直列チェーン | chain は50件で打ち切り、`truncated` 警告あり |
| `TestApply_FixRequestAdd_EmptyCommentIDs` | `Op{Kind:"fixrequest.add", CommentIDs:[], Text:"x"}` | エラーを返す。`s.Review.FixRequests` は変化しない |
| `TestApply_FixRequestAdd_EmptyText` | `Op{Kind:"fixrequest.add", CommentIDs:["c1"], Text:""}` | エラーを返す。`s.Review.FixRequests` は変化しない |
| `TestApply_FixRequestAdd_Success` | 正常な `CommentIDs`・`Text` | `s.Review.FixRequests` に1件追記、`s.Review.UpdatedAt` が更新される |

## 受け入れ基準（Definition of Done）

- [ ] `internal/fixprompt.Generate` が本設計の通りに実装され、上記全 golden/異常系テストが green
- [ ] `sentinel review fix-prompt` が secret gate・相互排他フラグ・`--out` 0600/`--force` を正しく処理する
- [ ] `sentinel diff --follow-up` が親検証を行い、成功時のみ `Session.Parent` を設定する
- [ ] `sentinel review history` が循環検出・50件上限・decision 集計表示を行う
- [ ] `internal/reviewstate` の Apply（Issue K 実装後）に `fixrequest.add` case が追加され、
      `CommentIDs`/`Text` の空検証テストが green
- [ ] viewer frontend に re-review バナー・親の未解決コメント読み取りパネル・
      `review-needed` 優先並び順が実装され、decision/comment の自動引き継ぎが一切発生しない
- [ ] `gofmt -l .` 差分ゼロ、`go vet ./...` エラーゼロ、`golangci-lint run` エラーゼロ、
      `go test -race -cover ./...` 全パス、`govulncheck ./...` 既知脆弱性ゼロ（基準書 §7）
- [ ] `internal/fixprompt` の line coverage が 80% 以上
- [ ] 新規依存ゼロ（go.mod に third-party 追加なし。基準書 ADR-2）

## 検証コマンド

```bash
gofmt -l .
go vet ./...
golangci-lint run
go test -race -cover ./internal/fixprompt/... ./internal/cli/... ./internal/reviewstate/... ./internal/viewer/...
govulncheck ./...
```

手動確認（CI では自動化しない範囲）:

```bash
# 正常系: 修正依頼生成 → stdout 確認
sentinel review fix-prompt <session-id> --all-unresolved

# ファイル出力・パーミッション確認
sentinel review fix-prompt <session-id> --out /tmp/fix.md
ls -l /tmp/fix.md   # -rw------- であること

# re-review 連鎖
sentinel diff --follow-up <parent-session-id>
sentinel review history <new-session-id>
```

## 禁止事項（共通リスト + Issue 固有）

基準書 §5「全 Issue 共通の禁止事項」をすべて継承する（go.mod 依存追加禁止、
`exec.Command("sh","-c",...)` 禁止、`bufio.Scanner` での diff 読み込み禁止、
`math/rand` での ID 生成禁止、`innerHTML` 等禁止、`http.FileServer(http.Dir(...))` 禁止、
0644 での session 書き込み禁止、検証なし git 引数禁止、ローカル絶対パス export 禁止、
`time.Now()` ローカル時刻保存禁止、`fmt.Sprintf` での HTML/URL 組み立て禁止）。

Issue 固有:

| 禁止 | 理由 |
|---|---|
| `fixprompt.Generate` 内で `net/http` の Client を使う・任意の外部送信を行う | ADR-10。生成はテキスト組み立てのみ |
| secret gate 判定を `Generate` の他のロジックより後に行う | 「その他の検証を通過してから secret を吐き出す」実装ミスを防ぐため、最優先チェックとして明記した |
| 指摘本文（`QuoteBody`）をコードフェンス内に含める | fence 衝突・区切り崩壊のリスク。「フェンスと本文を分離する設計判断」節参照 |
| 親 session の decision/comment を子 session へ自動コピーする実装 | 「decision/comment の自動引き継ぎをしない設計判断」節の誤承認リスクに反する |
| `history` の循環検出で `visited` セットを使わず単純な深さカウントだけに頼る | 深さカウントのみでは、a→b→a→b の循環で50件上限に達するまで無駄なループを回してしまう。`visited` による即時検出を必須とする |
| viewer frontend が親 session パネルから直接 POST /review を呼ぶ実装 | パネルは読み取り専用。誤操作による親 session の書き換えを防ぐ |

## 確定事項（旧・未決事項。人間承認済み）

1. **`internal/reviewstate` の `Op`/`Apply` のシグネチャは K で確定済み**: `func Apply(s
   *session.Session, d *diffparse.Diff, op Op, now time.Time) error`。`Op` は `Kind string` に
   加え各 kind 用フィールドをフラットに持つ構造体（K が正本）。「未知 kind」エラー文言は
   `unknown op kind: %q`（コード `unknown-kind`）。本書の「保存」節・`fixrequest.add` 追記手順は
   この確定シグネチャに合わせて更新済み（旧稿の `apply.go`／`fmt.Errorf`／`time.Now()` 直接呼び出し／
   異なるエラー文言はすべて誤りだったため修正した）。

## 未決事項（あれば。A/B 選択肢つきで人間承認待ちを明示）

1. **`internal/viewer/static/js/*` の既存ファイル構成・並び順ロジックの正確な関数名**は、
   Issue G/H/#4 の設計書がこのセッションで確認できなかったため、本設計は「既存の並び替え
   関数へ 1 つの比較条件を追加する」という抽象的な統合方針のみを規定した。
   - A: Issue G/#4 の設計確定後、具体的な関数名・挿入位置を本 Issue の該当節に追記する（推奨）。
   - B: 本 Issue 実装時に frontend 担当エージェントが Issue G/#4 の実装済みコードを直接読んで
     判断する（設計書に書ききれない詳細を実装時の裁量に委ねることになるため、基準書 §9
     執筆ルール3「よしなに禁止」との緊張がある）。
   人間承認は不要だが、Issue G/#4 の実装が本 Issue より先行することを実装順序の前提とする。

補足（未決事項ではない。確認済みの既定事実）: 基準書 §3.2 の `FileMeta` は `Additions int`/
`Deletions int` を**ファイル単位で**既に持つ（集計フィールドが無いのはセッション単位の合計のみ）。
`history` コマンドはこの既存フィールドを `sum(f.Additions)`/`sum(f.Deletions)` で合算するだけであり、
新規フィールド追加や基準書変更は不要（chain が50件でも file 数×2回の加算のみで軽微）。

## 参考（要件 doc の該当節、関連 Issue、基準書の節番号）

- 要件: `docs/requirements/product-requirements-ja.md` §4.2「MVPと最終形の分離」v0.4 行、
  「内包するときの設計原則」表、§6.4「レビュー知性」表
- 基準書: §3.2（`Session.Parent`/`ReviewState`/`FixRequest` 型定義）、§4.4（`escape.MarkdownFence`/
  `RedactRepoPath`）、§4.6（`GET /api/sessions/{id}` 契約・POST /review 契約）、§4.7（CLI 契約・
  `--json` 規約）、§5（R8/R9/R10 セキュリティ標準）、§6（enforcement matrix「fix prompt（#6）」行）、
  §8（Issue ツリー・依存関係・Wave6）
- 関連 Issue: K（`internal/reviewstate`）、D（`sentinel diff` capture / `internal/gitio`）、
  C（session schema・`internal/session`）、E（`guardrails/escape`）、F（viewer server）、
  G（viewer frontend）、#4（noise triage UI の並び順ロジック）
