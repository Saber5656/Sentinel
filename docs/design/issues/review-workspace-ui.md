## 背景

最終形のSentinelは、使いやすいdiff viewerで止まらず、inline reviewや承認判断まで内包する必要がある。Codex App標準機能と競合するためではなく、一時overlayからレビュー完了までの流れを分断しないために持つ。

## スコープ

- `sentinel review` でreview sessionを開ける
- file / hunk / lineにinline commentを付けられる
- file / hunk単位でreview decisionを保存する
- review checklistを表示・更新できる
- unresolved comments / unreviewed files / risky hunks を一覧できる
- commentやdecisionはsessionに保存する

## review decision候補

- `approved`
- `needs-change`
- `question`
- `ignored`
- `not-reviewed`

## 完了条件

- overlayを閉じてもコメントとreview decisionが残る
- 未解決コメントと未確認ファイルが追える
- review状態をMarkdown exportの材料として使える
- 初期導線は軽いまま、review機能は必要時に開ける

Parent: #1
Depends on: #3, #4

---

# Issue #5 追記設計書 — review workspace UI（コメント・decision・checklist・outstanding）

| 項目 | 値 |
|---|---|
| Issue | #5 追記（親: #1） |
| 依存 | Issue K（`internal/reviewstate`、POST `/api/sessions/{id}/review` handler・op payload 定義）、Issue G（frontend 基盤: `state.js`/`render.js`/`dom.js`/`api.js`/`keyboard.js`/`fmt.js`） |
| 所有 | `internal/viewer/static/js/` 配下の review UI 拡張（state 拡張・render 拡張・新規モジュール）のみ。POST handler 本体・op 定義・CLI は所有しない |
| 基準書対応 | §3.2 `ReviewState`、§4.6 POST `/api/sessions/{id}/review`、§5 R7/R8 |

## 背景 / 目的

Sentinel の差別化は「diff を見せる」だけでなく「レビュー記録をセッション資産として残す」ことにある
（要件 §4.2「最終的に内包すべきレビュー機能」、§6.4、§6.5）。Issue K が `internal/reviewstate` と
POST `/api/sessions/{id}/review`（op を受け取り `session.ReviewState` を更新して返す handler）を
サーバ側に用意する。本 Issue はその上に乗る**画面**（コメント作成・表示、5 状態 decision、
checklist、outstanding 一覧）と、**op を送信する配線**を作る。

データモデル・POST の op 種別・payload 形式・HTTP handler 実装は Issue K の所有物であり、
本設計では再設計しない。本設計は Issue K が公開する契約（基準書 §3.2 の型、§4.6 の HTTP パス）を
利用する側として、UI 状態・DOM・キー操作・通信ヘルパーの配線のみを規定する。

## スコープ（やること）

| # | 内容 |
|---|---|
| 1 | diff pane の行フォーカスモデル（↑/↓・クリックでのフォーカス、視覚リング） |
| 2 | 行直下のインラインコメント composer（開閉・下書き・送信・破棄） |
| 3 | コメントスレッド表示（resolved 畳み込み、削除、file 全体コメント） |
| 4 | file ヘッダの 5 状態 decision バー（キー割当・チップ表示） |
| 5 | checklist サイドパネル（生成・チェック・手動追加） |
| 6 | outstanding サマリパネルとジャンプ導線（導出規則を JS で固定） |
| 7 | `postOp` 通信ヘルパー（CSRF ヘッダ・エラー envelope・楽観的更新+ロールバック・トースト） |
| 8 | 未保存ガード（`beforeunload` + Esc confirm） |
| 9 | 上記に必要な `state.js` / `render.js` / `keyboard.js` の拡張と新規モジュール |

## スコープ外（やらないこと・他 Issue の所有物）

| 項目 | 所有 |
|---|---|
| `session.ReviewState`/`Comment`/`FileDecision`/`ChecklistItem` の Go 型定義 | Issue K（基準書 §3.2 で schema 枠は予約済み） |
| POST `/api/sessions/{id}/review` の handler・op 種別・payload バリデーション・router 登録 | Issue K |
| `sentinel review <list\|comment\|decide\|check>` CLI | Issue K |
| checklist 自動生成のロジック（何を項目にするか） | Issue K（本 Issue は「生成」ボタンで op を送るだけ） |
| noise/risk ラベルの判定基準そのもの | Issue J（本 Issue は risky を「`riskLabels` が 1 件以上」として利用するのみ） |
| file list・diff pane・キーボード基盤・`dom.js`・`api.js`(GET)・`fmt.js` 既存関数 | Issue G（拡張はするが破壊しない） |
| syntax highlight・word-level 強調（`parts`） | Issue H |
| hide/collapse/pin/filter の triage UI | #4（outstanding パネルとは別物） |
| Codex への修正依頼生成・re-review 連鎖 | #6（`FixRequest` は Issue K 所有） |
| Markdown export 本体 | #7（本 Issue は decision が export 材料になることをシナリオ確認するのみ） |

## 依存関係

- **ブロック元**: Issue K（POST 契約が無いと通信できない）、Issue G（`state.js` の
  createState/mutation パターン、`render.js` の全再描画方式、`dom.js` の `el`/`attrAllowed`、
  `api.js` の `ApiError`/`SESSION_ID_RE`、`keyboard.js` のガード規則に**従って拡張**する）。
- **ブロック先**: #7（Markdown export は本 Issue が保存した `ReviewState` を材料にする）。
- 実装順序: Issue K の op 契約確定後に着手する。未確定の間、本設計の op 名・payload は
  「提案値」であったが、K の確定契約に合わせて本書を更新済み（旧未決事項1は解消）。

## 所有するファイル・パッケージ（新規作成する全ファイルの一覧）

| ファイル | 責務 |
|---|---|
| `internal/viewer/static/js/review.js` | review 用 state 拡張関数（focus/composer/decision/checklist/outstanding の mutation）。純粋（DOM 禁止） |
| `internal/viewer/static/js/reviewRender.js` | composer・スレッド・decision バー・checklist パネル・outstanding パネルの DOM 構築 |
| `internal/viewer/static/js/reviewApi.js` | `postOp(sessionId, op)` ヘルパーと op ビルダー |
| `internal/viewer/jstests/review.test.mjs` | outstanding 導出規則・composer 状態遷移のテスト |
| `internal/viewer/jstests/reviewApi.test.mjs` | `postOp` のエラーロールバック（fetch を stub） |

以下は Issue G 作成済みファイルへの**追記**（新規作成ではない。既存の型・挙動は変更しない）:

| ファイル | 追記内容 |
|---|---|
| `state.js` | `createState()` に review 関連フィールド追加、`setMeta` にリセット処理追加 |
| `render.js` | composer/thread/decision バー/checklist パネル/outstanding パネル/トーストの描画配線 |
| `keyboard.js` | `c`/`a`/`x`/`q`/`i`/`t` の分岐追加 |
| `main.js` | review 系 actions 追加、`beforeunload` リスナー登録 |
| `app.css` | review UI クラスのスタイル追記 |

## 設計

### 前提: Issue K が公開する契約（利用するだけ。再定義ではない）

基準書 §3.2 より `GET /api/sessions/{id}` の応答に `review: session.ReviewState` が含まれる
（camelCase）。`decisions` に file の path キーが無い場合は `not-reviewed` 相当として扱う。
`Comment.HunkIndex === -1` は file 全体コメント、`Comment.Line === 0` は hunk 全体コメント。

基準書 §4.6 の review 操作 payload は Issue K の `internal/reviewstate.Op` 型が正本として確定した。
本設計は K の確定契約にそのまま合わせる（旧稿の「提案 op 契約」は破棄。トップレベルキーは
`op` ではなく **`kind`**、値は K の `Op.Kind` と完全一致させる）。

| kind 名（K準拠） | payload フィールド（K準拠） | 効果 |
|---|---|---|
| `comment.add` | `path, hunkIndex, line, body` | `Comments` へ 1 件追加（id はサーバ採番） |
| `comment.resolve` | `id, resolved` | 該当 `Comment.Resolved` 更新 |
| `comment.delete` | `id` | 該当 `Comment` 削除 |
| `decide` | `path, state` | `Decisions[path]` 更新 |
| `checklist.generate` | なし | `Checklist` 自動生成（重複防止付き。K の `applyChecklistGenerate` 仕様） |
| `check.toggle` | `id, done` | 該当 `ChecklistItem.Done` 更新 |
| `check.add` | `title` | `Checklist` へ手動項目追加（`auto:false`） |

payload 形（確定。K の `Op` 構造体そのまま）: `{"kind": "<kind名>", ...上表フィールド}`。
`hunkIndex` は K 側で `*int` ポインタ型（省略と明示 0 を区別するため）だが、JS 側は
「値を指定する場合は必ず数値を送る」運用とし、省略不可のフィールドとして扱う（`comment.add` は
`hunkIndex` を必須送信する。K のバリデーション表「`missing-hunk-index`」を JS 側でも事前チェックする）。
`resolved`/`done` も同様に、値を送る場合は必ず bool を送る（省略時のみ K が `missing-resolved`/
`missing-done` を返す設計のため、JS は該当 op を送る際は必ずフィールドを含める）。
成功応答は `200` + 更新後 `ReviewState`（基準書 §4.6「応答の ReviewState で state を置換」原則、
かつ K の `handleReview` が `l.sess.Review` をそのまま返す実装と一致）。失敗は
`{"error":{"code":"...","message":"..."}}`（K のエラーコード表がそのまま `code` の値になる）。

### データ構造 / API（JS。基準書 §4 との対応を明記）

#### state.js 追加フィールド（既存フィールドは不変）

```js
// createState() の返却オブジェクトに追加
focusedLine: null,     // null | { path, hunkIndex, line, k }
composer: null,        // null | { path, hunkIndex, line, draft: string }
checklistPanelOpen: false,   // t で開閉
outstandingOpen: null, // null | "decisions" | "comments" | "risky"
pendingJumpCommentId: null,  // outstanding からのジャンプ待ち（未展開ファイル用）
expandedComments: new Set(), // resolved コメントの展開状態（Comment.id 集合）
reviewBusy: new Set(), // 送信中 op 名の集合（多重送信防止・busy 表示）
toast: null,            // null | { kind: "error"|"info", message: string, id: number }
```

`focusedLine`/`composer`/`checklistPanelOpen`/`outstandingOpen`/`pendingJumpCommentId`/
`expandedComments` は Issue G の `setMeta`（session 切替時に `hunksByFile` 等をリセットする
mutation）に追記する形で、session 切替時に同時リセットする（Issue G の関数シグネチャは変えない）。

#### review.js（新規。純粋モジュール。DOM/window/fetch 禁止）

```js
const FOCUSABLE_KINDS = new Set([" ", "+", "-"]);   // "\\" 行はフォーカス不可
export function canFocusLine(k) { return FOCUSABLE_KINDS.has(k); }

export function focusLine(state, path, hunkIndex, line, k) {
  if (!canFocusLine(k)) return false;
  state.focusedLine = { path, hunkIndex, line, k };
  return true;
}
export function clearFocus(state) { state.focusedLine = null; }

export function hasComposerDraft(state) {
  return state.composer !== null && state.composer.draft.trim().length > 0;
}
export function openComposer(state, path, hunkIndex, line) {
  state.composer = { path, hunkIndex, line, draft: "" };   // line=0 は hunk 全体扱いも許可
}
export function updateComposerDraft(state, text) {
  if (state.composer === null) return;
  state.composer.draft = text;
}
export function closeComposer(state) { state.composer = null; }

export function decisionState(review, path) {
  return review?.decisions?.[path]?.state ?? "not-reviewed";
}
export function isRisky(fileMeta) {
  return Array.isArray(fileMeta?.riskLabels) && fileMeta.riskLabels.length > 0;
}

// outstanding 導出規則（下の確定表の実装。state に保持せず毎 render 時に呼ぶ）
export function outstandingCounts(meta) {
  const files = meta?.files ?? [];
  const review = meta?.review ?? {};
  const comments = review.comments ?? [];
  return {
    undecidedFiles: files.filter((f) => decisionState(review, f.path) === "not-reviewed"),
    unresolvedComments: comments.filter((c) => c.resolved !== true),
    riskyUnconfirmed: files.filter(
      (f) => isRisky(f) && decisionState(review, f.path) === "not-reviewed"
    ),
  };
}

export function checklistProgress(review) {
  const items = review?.checklist ?? [];
  return { done: items.filter((i) => i.done === true).length, total: items.length };
}

export function truncateOneLine(body, maxLen) {
  const oneLine = String(body).replace(/\s+/g, " ").trim();
  return oneLine.length > maxLen ? oneLine.slice(0, maxLen) + "…" : oneLine;
}
```

outstanding 導出規則の確定表（実装エージェント向けに固定。以後この表が正）:

| 項目 | 条件 |
|---|---|
| 未 decision ファイル | `meta.files` のうち `decisions[path]` が無い、または `state==="not-reviewed"` |
| 未解決コメント | `review.comments` のうち `resolved !== true` |
| risky 未確認 | `meta.files` のうち `riskLabels.length > 0` かつ 未 decision の条件も満たす |

#### reviewApi.js（新規。`postOp` と op ビルダー）

Issue G の `api.js` にある `ApiError`/`SESSION_ID_RE` を import して再利用する（作り直さない）。
POST 専用のため `api.js`（GET 専用、Issue G 所有）とは別ファイルに分離する。

```js
import { ApiError } from "./api.js";
import { SESSION_ID_RE } from "./fmt.js";

const CSRF_HEADER = "X-Sentinel-Csrf";   // 基準書 §4.6 middleware(4) と同一
const CSRF_VALUE = "1";

function checkId(id) {
  if (!SESSION_ID_RE.test(id)) throw new ApiError(0, "bad-id", "invalid session id");
}

// postOp(sessionId, op) — op は {"kind": "<name>", ...fields}（K の reviewstate.Op 確定形状）
// 成功時: 更新後の ReviewState を l.sess.Review としてそのまま返す（K の handleReview 実装どおり）。
export async function postOp(sessionId, op) {
  checkId(sessionId);
  let res;
  try {
    res = await fetch("/api/sessions/" + encodeURIComponent(sessionId) + "/review", {
      method: "POST",
      headers: { "Content-Type": "application/json", [CSRF_HEADER]: CSRF_VALUE },
      body: JSON.stringify(op),
    });
  } catch (e) { throw new ApiError(0, "network", String(e)); }
  if (!res.ok) {
    let code = "", message = "";
    try { const b = await res.json(); code = b?.error?.code ?? ""; message = b?.error?.message ?? ""; }
    catch { /* envelope でない応答は status のみで扱う */ }
    throw new ApiError(res.status, code, message);
  }
  try { return await res.json(); }
  catch { throw new ApiError(res.status, "bad-response", "invalid JSON body"); }
}

// op ビルダー（K の reviewstate.Op 確定形状。トップレベルキーは "kind"）
export function opCommentAdd(path, hunkIndex, line, body) { return { kind: "comment.add", path, hunkIndex, line, body }; }
export function opCommentResolve(id, resolved) { return { kind: "comment.resolve", id, resolved }; }
export function opCommentDelete(id) { return { kind: "comment.delete", id }; }
export function opDecide(path, state) { return { kind: "decide", path, state }; }
export function opChecklistGenerate() { return { kind: "checklist.generate" }; }
export function opCheckToggle(id, done) { return { kind: "check.toggle", id, done }; }
export function opCheckAdd(title) { return { kind: "check.add", title }; }
```

`Content-Type: application/json` は基準書 §4.6 の CSRF 要求（Origin 完全一致 + ヘッダ）に**追加**
するものであり既存検証を置き換えない。CORS ヘッダをサーバが返さない前提のため他 origin からは
送信不能。

#### main.js への配線（楽観的更新 + 失敗ロールバック + トースト。参照実装）

```js
// applyOptimistic/rollback は同じ引数で呼べる対の関数として action ごとに定義する
async function runReviewOp(opKey, opPayload, applyOptimistic, rollback) {
  if (store.state.reviewBusy.has(opKey)) return;   // 多重送信防止
  applyOptimistic(store.state);
  store.state.reviewBusy.add(opKey);
  store.notify();
  try {
    const nextReview = await postOp(store.state.sessionId, opPayload);
    if (store.state.meta) store.state.meta.review = nextReview;   // サーバ応答で置換（真実source）
  } catch (e) {
    rollback(store.state);
    store.state.toast = { kind: "error", message: toastMessageFor(e), id: Date.now() };
  } finally {
    store.state.reviewBusy.delete(opKey);
    store.notify();
  }
}
```

id をサーバ採番する op（`comment.add`/`checklist.generate`）は楽観的更新を行わず、送信中は busy
表示のみ行い、一覧項目自体はサーバ応答後（`meta.review` 置換後）の再描画で現れる形にする
（仮 id で仮描画すると resolve/delete の対象特定ができないため）。

### 処理フロー（ステップ列挙）

**1. 行フォーカス**: hunk テーブルの各 `<tr>` に `tabindex="-1"` を付け、クリックで
`focusLine(state, path, hunkIndex, line, k)` を呼ぶ（`line`/`k` は diff JSON の `nn`/`k` から。
`nn===0` の del 行は `line=0`）。`k==="\\"` の行はクリックリスナーを付けない。`↑`/`↓`（keyboard.js
に追加）は選択中ファイルの展開済み hunk 内で focusable な行を 1 行分移動する。`focusedLine===null`
時、`↓`は最初の focusable 行、`↑`は no-op。ファイル境界は越えない（越境は Issue G の `j`/`k` に
任せる）。CSS `.line-focused { outline: 2px solid #1a73e8; outline-offset: -2px; }`。移動後は
対象行へ `scrollIntoView({block:"nearest"})`。

**2. コメント作成**: フォーカス行で `c`。
- `composer===null` → `openComposer` で新規オープン。
- `composer!==null` かつ `hasComposerDraft` が false → 既存を暗黙破棄して新規オープン（confirm 不要）。
- `composer!==null` かつ `hasComposerDraft` が true → confirm（後述の「UI 文言表」参照）。OK で
  `closeComposer→openComposer`、キャンセルで何もしない（既存 composer を維持）。

composer は対象行の直後に `<tr>`（`colspan` で全幅の `<td>` に `textarea`+送信/キャンセル）を
挿入。`textarea` の `input` で `updateComposerDraft`→notify。

送信（`Cmd/Ctrl+Enter` またはボタン）: `draft.trim()===""` は no-op（textarea にフォーカスのみ）。
`draft.length > 10000` は送信せずエラー表示、送信ボタン `disabled`（文字数は入力中つねに表示）。
通過後 `opCommentAdd(...)` を組み立て `runReviewOp("comment.add", ...)`（楽観的更新なし。送信中は
`aria-busy="true"` + 入力欄/ボタン `disabled`）。成功で `closeComposer`（応答の `ReviewState` に
新規コメントが含まれ自動反映）。失敗で composer は draft ごと維持しトースト表示。

キャンセル/`Esc`: `hasComposerDraft` false は即 `closeComposer`、true は confirm。この confirm は
help/raw の Esc フローより**先に**評価する（Issue G の `escapeAction` の先頭に追加）。同時に開ける
composer は常に 1 個のみ（行違いでも自動破棄しない）。

**3. コメント表示**: 各行直後にそのコメント（`path`+`hunkIndex`+`line` 完全一致）を
`<tr class="comment-thread">` で描画。`line===0` は対象 hunk 最終行直後に 1 箇所。
`hunkIndex===-1`（file 全体）は diff pane ではなく file ヘッダ直下 `div.file-comments` に描画。

`body` は `<p class="comment-body">` に **textContent** で設定（CSS `white-space:pre-wrap` で
改行保持。Markdown/HTML 変換はしない）。`createdAt` は相対時刻（`review.js` に追加する純粋関数
`relativeTime(iso, now)`。例: `"3分前"`、24h 超は日付表示）。Resolved チェックボックスは `change`
で `opCommentResolve(id, checked)`（楽観的更新あり）。削除ボタンは confirm 後
`opCommentDelete(id)`（楽観的更新なし。サーバ確定後に一覧から消す）。

`resolved===true` は `.comment-resolved`（`opacity:.55`）を付け、`truncateOneLine(body, 80)` の
要約をデフォルト表示、クリックで `expandedComments` をトグルし全文展開。削除ボタンは常に表示。

**4. decision バー**: file ヘッダに 5 ボタン。現在状態に `.decision-active`、チップ表示
（`span.chip.decision-chip`）。クリックまたはキー（`a`=approved,`x`=needs-change,`q`=question,
`i`=ignored。file フォーカス中＝選択中ファイルに対して有効）で `opDecide(path, targetState)`。
`not-reviewed` に戻すキーは割り当てない（ボタンクリックのみで確定。旧未決事項2は解消）。楽観的更新あり。
file list の `li.file-row` に決定チップを兄弟要素として追加し、`approved` は
`.file-approved`（左端 3px 緑ボーダー）を付与する。

**5. checklist パネル**: `t`（input 系フォーカス中は Issue G ガード規則により無効）で
`checklistPanelOpen` をトグル。`aside.checklist-panel`（幅 320px、`div.layout` 右側、開いている
ときのみ描画）。「生成」ボタン→`opChecklistGenerate()`（生成中 `disabled`+「生成中…」）。項目は
`input[checkbox]`+`label`、`change`で`opCheckToggle(id, checked)`（楽観的更新あり）。手動追加は
`input[text]`+「追加」（Enter でも送信、空文字はボタン `disabled`、送信後クリア）。削除 UI は本
Issue のスコープ外（提供しない）。見出しに `checklistProgress` の `"done / total"`。
`total===0` は空状態文言。

**6. outstanding パネル**: `nav.sidebar` 下部、`ul.file-list` の後に `div.outstanding-panel` を
常設（折りたたみ不可）。毎 render 時に `outstandingCounts(meta)` を呼び 3 行表示
（`未 decision ファイル: n` / `未解決コメント: n` / `risky 未確認: n`）。各行は
`button.outstanding-row`、クリックで `outstandingOpen` を該当キーにトグル（再クリックで `null`）。

開いた行の直下に該当リストを展開: decisions/risky は `path` を列挙、comments は `path`+`body` 1
行要約。項目クリックでジャンプ: file 系は `selectFile`（Issue G 所有）で選択→`expanded` 追加
（未展開なら `fetchIfNeeded`）→file ヘッダへ `scrollIntoView({block:"start"})`。comment 系は対象
`path` を選択・展開した上で、行要素に付与する `data-review-line="path::hunkIndex::line"` 属性で
`querySelector` して `scrollIntoView({block:"center"})`＋`focusLine`。対象行が未展開で DOM に無い
場合は `pendingJumpCommentId` に保持し、`fetchIfNeeded` 完了後の次回 render で一度だけ探索・
スクロール・クリアする（ロード中インジケータは出さない。未決事項 4）。

### エラー処理（エラー種別 × メッセージ × HTTP status）

POST 操作は exit code を持たないため「検知条件 × state 変化 × トースト文言」で規定する。

| 状況 | 検知 | state 変化 | トースト文言（確定） |
|---|---|---|---|
| 認証切れ | 401 | `error.kind="auth"`（Issue G 既存の全画面遷移。トーストなし） | — |
| CSRF/Origin 拒否 | 403 `code==="forbidden"` | ロールバックのみ | `操作を送信できませんでした（不正なリクエスト）。ページを再読み込みしてください。` |
| secret block | 403 `code==="secrets-blocked"` | ロールバック+`markSecretsBlocked`（Issue G 既存） | `シークレット検出のためレビュー操作はブロックされています。` |
| session 不在 | 404 | ロールバック | `セッションが見つかりません。ページを再読み込みしてください。` |
| バリデーション失敗 | 400 | ロールバック | `入力内容を確認してください: ` + `e.message`（textContent 経由。HTML 解釈しない） |
| server エラー | 5xx | ロールバック | `サーバーエラーが発生しました。しばらくして再試行してください。` |
| 接続不能 | fetch 例外(status 0) | ロールバック | `サーバーに接続できません。viewer が終了した可能性があります。` |
| 応答形式不正 | JSON parse 失敗 | ロールバック | `応答の形式が不正です。ページを再読み込みしてください。` |
| 文字数超過 | composer 送信前チェック | 送信しない | `本文が長すぎます（10000 文字以内、現在 {n} 文字）。` |
| 空 composer 送信 | composer 送信前チェック | 送信しない | （トーストなし。textarea フォーカスのみ） |
| 多重送信防止 | `reviewBusy.has(opKey)` | no-op | （トーストなし。ボタン disabled で示す） |

トーストは `div.toast`（`#app` 直下、`position:fixed` 右下）に 1 件のみ、4 秒後に自動で
`toast=null`→notify（`setTimeout` は関数参照を渡す形。文字列引数の setTimeout は使わない）。
新規発生で旧トーストは即座に上書き（キューイングしない）。

#### UI 文言表（confirm 文言・空状態文言。日本語で確定。全て textContent 経由で表示）

| 用途 | 文言 |
|---|---|
| composer 破棄 confirm（非空下書きを別 composer で上書き時、または Esc/キャンセル時） | `未送信のコメントがあります。破棄しますか？` |
| コメント削除ボタン confirm | `このコメントを削除しますか？この操作は取り消せません。` |
| checklist 手動項目に削除 UI が無いことの代替説明（空状態ではないが確認用） | （削除 UI 自体を提供しないため文言は不要。誤操作防止のため意図的に未実装） |
| checklist 空状態（`checklist.length===0`） | `まだ確認観点がありません。「生成」ボタンで自動作成するか、下の入力欄から追加してください。` |
| checklist 生成中 | `生成中…` |
| outstanding 該当リストが空（例: 未 decision ファイル 0 件でも行自体は常設） | 該当行クリックしても展開領域に `該当項目はありません` を表示（0 件でも行は消さない） |
| comment thread 空（対象行にコメントが 1 件も無い） | （何も描画しない。空状態文言は不要 — 行が増えるだけで UI が煩雑になるため） |

### セキュリティ要件（共通 R 参照 + この Issue 固有）

| 要件 | 実装 |
|---|---|
| R8（XSS） | Issue G の `dom.js` 規則を継承。コメント body・checklist title・トースト文言・エラー message はすべて `textContent`/`createTextNode` 経由のみ。`innerHTML` 系は本 Issue のファイルでも一切不使用 |
| R7（検証） | `postOp` は `SESSION_ID_RE` 検証済み id のみ URL 使用（Issue G の `checkId` パターン再利用）。comment/checklist の `id` を DOM 属性に使う場合も `attrAllowed`（`data-*` prefix許可）経由に限定 |
| CSRF | `postOp` は必ず `X-Sentinel-Csrf: 1` を付与（基準書 §4.6 middleware(4)）。付けない fetch を本 Issue のファイルに書かない |
| R5（外部送信なし） | fetch 先は相対パス `/api/sessions/{id}/review` のみ。外部 URL・`sendBeacon`・`WebSocket` 不使用 |
| 楽観的更新の一貫性 | 失敗時ロールバックを必ず対で実装（片方だけ禁止）。テスト計画で全 op のロールバックを検証 |
| 未保存データ保護 | `beforeunload` は `hasComposerDraft` が true のときのみ `preventDefault()`+`returnValue=""` |
| 文字数上限 | body 10000 字超はクライアント側で送信前ブロック（サーバ側上限は Issue K の責務。防御的二重化） |

## 実装手順（番号付き。ファイル単位で「何を作り、何をテストするか」）

1. `review.js` 作成 → `jstests/review.test.mjs`（outstanding 全分岐、composer 状態遷移）。
2. `reviewApi.js` 作成（`api.js` の `ApiError`/`SESSION_ID_RE` を再利用）→
   `jstests/reviewApi.test.mjs`（fetch stub による 9 パターンのエラー伝播）。
3. `state.js`/`setMeta` に review フィールドとリセット処理を追記（既存フィールド・型は不変）→
   既存 `state.test.mjs`（Issue G 所有）へリセット確認ケースを追記。既存ケースは壊さない。
4. `reviewRender.js` 作成: composer 行/thread 行/decision バー/checklist パネル/outstanding
   パネルの DOM 構築（`dom.js` の `el`/`attrAllowed` のみ使用、`(データ,actions)`→Node の形）。
5. `render.js` を拡張して 4 の描画関数を配線（「処理フロー」節の描画位置どおり）。全再描画方式を踏襲。
6. `keyboard.js` に `c`/`a`/`x`/`q`/`i`/`t` を追加（既存ガード規則を継承。composer textarea
   フォーカス中は `Cmd/Ctrl+Enter`/`Esc` のみ処理し他は標準動作に任せる）。
7. `main.js` に review 系 actions（「処理フロー」節の各操作に対応する on* 関数）を `runReviewOp`
   経由で定義。boot 時に `beforeunload` リスナーを登録。
8. `app.css` に review UI クラス一式（「処理フロー」節に登場する全クラス名）を追記。
9. Issue K の POST handler 利用可能後、実サーバ+実 session で受け入れシナリオ 5 本を手動実行
   （未着手の間は `postOp` を fetch stub でユニットテストするに留める）。
10. 検証コマンド節を全実行し DoD を満たすことを確認。

## テスト計画（必須テストケース表）

### jstests（`node --test internal/viewer/jstests/`。Node 20+ 組み込み、npm 依存ゼロ）

| テスト名 | 入力 | 期待結果 |
|---|---|---|
| outstanding/空 | files=[], review={} | 3 カウントとも 0 |
| outstanding/未decision | files 1件・decisions 空 | undecidedFiles.length===1 |
| outstanding/decision済み除外 | decisions[path].state="approved" | undecidedFiles.length===0 |
| outstanding/not-reviewed明示 | decisions[path].state="not-reviewed" | undecidedFiles に含まれる |
| outstanding/resolved混在 | comments 3件(resolved: true/false/false) | unresolvedComments.length===2 |
| outstanding/risky未確認 | riskLabels有+未decision 1件、riskLabels有+approved 1件 | riskyUnconfirmed.length===1 |
| outstanding/riskyだがラベルなし | riskLabels=[]・未decision | riskyUnconfirmed.length===0 |
| composer/canFocusLine | " ","+","-","\\" | true,true,true,false |
| composer/open | openComposer呼び出し | composer が {path,hunkIndex,line,draft:""} |
| composer/hasDraft_空 | draft="" / "   " | false / false |
| composer/hasDraft_非空 | draft="x" | true |
| composer/updateDraft_null時 | composer=null で呼び出し | 例外にならず no-op |
| composer/close | closeComposer | composer===null |
| decision/未設定 | decisions に path なし | "not-reviewed" |
| decision/設定済み | decisions[path].state="question" | "question" |
| decision/isRisky | riskLabels=["auth"] / [] / undefined | true / false / false |
| checklist/progress_空 | checklist なし | {done:0,total:0} |
| checklist/progress_一部完了 | 5件中2件done | {done:2,total:5} |
| postOp/成功 | fetch stub 200+ReviewState JSON | 戻り値一致、header に X-Sentinel-Csrf:1 |
| postOp/401 | fetch stub 401 | ApiError.status===401 |
| postOp/403_forbidden | fetch stub 403+code:"forbidden" | ApiError.code==="forbidden" |
| postOp/403_secrets | fetch stub 403+code:"secrets-blocked" | ApiError.code==="secrets-blocked" |
| postOp/404 | fetch stub 404 | ApiError.status===404 |
| postOp/400 | fetch stub 400+message | ApiError.message に該当文字列 |
| postOp/5xx | fetch stub 500 | ApiError.status===500 |
| postOp/network例外 | fetch stub reject | status===0, code==="network" |
| postOp/不正JSON | res.json() が throw | code==="bad-response" |
| postOp/不正sessionId | postOp("../evil", op) | ApiError.code==="bad-id"、fetch 未呼び出し |
| opビルダー/全種 | 7関数それぞれ代表引数 | `kind` フィールドと各フィールド名がK準拠の上表と一致 |

### 手動チェックリスト（実サーバ+実 session。Issue K 実装後）

受け入れシナリオ 5 本（次節）に加え、キーボードのみ操作:

| # | 操作 | 期待 |
|---|---|---|
| 1 | マウス不使用で j/k 選択→Enter 展開→↓ 行フォーカス | フォーカスリング表示、選択行が追従スクロール |
| 2 | フォーカス行で c→本文入力→Cmd/Ctrl+Enter | composer が閉じ直下にコメント表示。マウス不要 |
| 3 | 別行で c（前 composer は空のまま） | confirm なしで新規オープン |
| 4 | composer に入力→別行で c | confirm 表示、キャンセルで前内容保持 |
| 5 | file フォーカス中に a/x/q/i を順に押す | decision チップが都度切替 |
| 6 | t でパネル開閉 | checklist パネル表示/非表示、フォーカス維持 |
| 7 | input フォーカス中に c/a 等を押す | 何も起きない（Issue G ガード規則） |

## 受け入れシナリオ（5 本。DoD の中核）

| # | シナリオ | 手順 | 期待 |
|---|---|---|---|
| 1 | コメント→リロード→残存 | 行にコメント追加→ページリロード | 同一コメントが同じ行に再表示される（サーバ保存の確認） |
| 2 | decision→export 材料 | file を approved に→（#7 実装後）`sentinel export` 実行 | 出力 Markdown に decision 状態が反映される（本 Issue は decision 保存までを検証し、export 自体は #7 側の受け入れで確認） |
| 3 | resolved 畳み | コメントを resolve→再描画 | `.comment-resolved` で薄く表示、1 行要約になる。クリックで全文展開 |
| 4 | checklist 生成→チェック→リロード | 「生成」→項目チェック→リロード | 生成項目とチェック状態がリロード後も保持される |
| 5 | outstanding ジャンプ | outstanding の未解決コメント行をクリック | 該当ファイルが選択・展開され、該当行までスクロールしフォーカスリングが付く |

## 受け入れ基準（Definition of Done）

- [ ] 所有ファイル一覧の新規ファイルがすべて作成され、`go build ./...` が成功（embed 込み）
- [ ] CI ゲート全通過（基準書 §7: gofmt/go vet/golangci-lint/`go test -race -cover ./...`/govulncheck）
- [ ] `node --test internal/viewer/jstests/` が Node 20+ で全パス（Issue G 既存テストを壊さない）
- [ ] `grep -rn "innerHTML\|insertAdjacentHTML\|document.write" internal/viewer/static/js/` の出力が空
- [ ] `grep -rn "eval(\|new Function\|document\.cookie\|localStorage\|sessionStorage" internal/viewer/static/js/` の出力が空
- [ ] composer body が 10000 字超で送信ボタン disabled・文字数表示（手動確認+ユニットテスト）
- [ ] 受け入れシナリオ 5 本すべて手動確認で期待どおり（Issue K 実装後）
- [ ] 全 op（comment.add/resolve/delete、decide、checklist.generate、check.toggle/add）で楽観的
      更新の失敗ロールバックが実装され、対応する jstests が存在する
- [ ] 新規依存ゼロ（go.mod 差分なし、npm 依存追加なし）
- [ ] 基準書・Issue K/G の確定事項との矛盾なし（未決事項に挙げた項目を除く）

## 検証コマンド

```sh
go build ./...
test -z "$(gofmt -l .)" && go vet ./... && go test -race -cover ./...
node --test internal/viewer/jstests/

# 出力が空（grep exit code 1）なら合格
grep -rn "innerHTML\|insertAdjacentHTML\|document.write" internal/viewer/static/js/
grep -rn "eval(\|new Function\|document\.cookie\|localStorage\|sessionStorage" internal/viewer/static/js/

# CSRF ヘッダが postOp に必ず含まれることの静的確認（1件以上ヒット）
grep -n "X-Sentinel-Csrf" internal/viewer/static/js/reviewApi.js

# 手動確認（Issue K の POST handler 実装後）
sentinel diff --open
```

## 禁止事項（共通リスト + Issue 固有）

基準書 §5 の共通禁止事項をすべて適用する。特に本 Issue に直接関係するもの:

| 禁止 | 代替 |
|---|---|
| innerHTML/insertAdjacentHTML/document.write/eval/new Function | `dom.el`（Issue G 参照実装を再利用） |
| コメント body/checklist title/トースト文言を HTML として組み立てる | `textContent`/`createTextNode` のみ |
| `postOp` で `X-Sentinel-Csrf` ヘッダを省略する | 必ず付与（基準書 §4.6 準拠） |
| 楽観的更新を rollback 対なしで実装する | 成功/失敗の両分岐を必ず対で書く |
| `session.ReviewState` 等の Go 型・POST handler を本 Issue のファイルで変更する | Issue K へ依頼 |
| `api.js`（Issue G 所有・GET 専用）へ POST 処理を追記する | `reviewApi.js` に分離する |
| composer body の文字数上限チェックを省略する | 10000 字超は送信前にブロック |
| `beforeunload` を常時 `preventDefault` する | `hasComposerDraft` が true のときのみ |
| outstanding の集計結果を `state` に保存しキャッシュとして使い回す | 毎 render 時に `meta.review` から導出 |
| `jstests/` を `static/` 配下に置く | `internal/viewer/jstests/`（embed 外） |

## 確定事項（旧・未決事項。人間承認済み）

1. **POST の op 名・payload フィールド名・応答形状**（確定）: K の `internal/reviewstate.Op`
   構造にそのまま一致させた（トップレベルキーは `kind`。応答は `l.sess.Review` を直接返す、
   入れ子で包まない）。§「前提」節・`reviewApi.js` を参照。
2. **`not-reviewed` へ戻す操作はボタンのみで確定**: `a`/`x`/`q`/`i` の4キーに加えて新規キーを
   割り当てることはしない。

## 未決事項

| # | 事項 | 選択肢 | 推奨 |
|---|---|---|---|
| 1 | file 全体コメント（hunkIndex=-1）表示は「file ヘッダは選択中なら常に描画される」という Issue G の既存仕様前提 | A: Issue G 実装確認後、齟齬があれば `reviewRender.js` の描画位置のみ調整 / B: 先に Issue G 実装者へ確認 | A |
| 2 | outstanding の「comments ジャンプ」で未展開ファイルへの非同期ジャンプ中、ロード表示の要否が未指定のため「無表示で待つ」とした | A: 現状のまま / B: ロード中インジケータを追加 | A（軽い初期導線の原則を優先） |

## 参考

- 要件: §4.2（inline comment/review decision/review checklist/unresolved tracker）、
  §6.4（review decision記録）、§6.5（comment thread）
- 基準書: §3.2（`ReviewState`/`Comment`/`FileDecision`/`ChecklistItem`）、
  §4.6（POST 認可・CSRF・エラー envelope・「応答の ReviewState で state を置換」原則）、
  §5 R7/R8、§6 enforcement matrix「frontend」行、§7（CI）、§9（本書が従うテンプレート）
- 関連 Issue: K（`internal/reviewstate`・POST handler・op 契約、依存元）、
  G（frontend 基盤、依存元）、#4（triage UI。outstanding パネルとは別物）、
  #6（fix prompt。`FixRequests` は Issue K 所有）、
  #7（Markdown export。本 Issue が保存した `ReviewState` を材料として消費する）
