> **親**: #2 / **Wave**: 4 / **依存（先行必須）**: #15
> **必読**: 実装前に Epic #1 の「共通アーキテクチャ基準書」を必ず読むこと。本設計書は基準書に従属する。

---

# Issue G 設計書 — Viewer: frontend MVP (file list, diff pane, keyboard navigation)

| 項目 | 値 |
|---|---|
| Issue | G（親: #2） |
| 依存 | Issue F（viewer server / API / embed / CSP）、Issue A（scaffolding / CI） |
| 所有 | `internal/viewer/static/` 配下の全ファイル、`internal/viewer/jstests/` |
| 基準書対応 | §2 レイアウト、§4.6 HTTP 契約、§5 R8/R10、ADR-8/ADR-9 |

## 背景 / 目的

Sentinel の viewer は「一瞬で開き、大きく見て、Esc で閉じる」差分確認体験の中核である
（要件 `docs/requirements/product-requirements-ja.md` §4.1、§6.2）。
Issue F が localhost 専用 HTTP server と JSON API を提供する。本 Issue G は、その上で動く
frontend MVP（file list + diff pane + キーボード操作）を実装する。

ADR-9 により frontend は**ビルドステップなしの vanilla JS（ES modules）**とし、`go:embed` で
単一バイナリに同梱する。npm / bundler / transpiler / framework は一切使わない。
diff 内容・パス・ラベルはすべて untrusted 入力であり、R8（XSS 防止）を構造的に強制する。

## スコープ（やること）

| # | 内容 |
|---|---|
| 1 | `index.html` / `app.css` / `js/` 配下 7 モジュールの新規作成 |
| 2 | 左=ファイルリスト、右=選択ファイルの diff、上部=session 情報バーの 2 ペイン UI |
| 3 | hunk / 行テーブル描画（`k` = `" "` / `"+"` / `"-"` / `"\"` の 4 種対応） |
| 4 | 遅延ロード（`/api/sessions/{id}/diff?file=<idx>` を初回のみ fetch、Map にキャッシュ） |
| 5 | sizeClass 連動の初期折りたたみ（R10）と large-diff バナー |
| 6 | キーボード操作: `j` `k` `Enter` `o` `n` `p` `r` `?` `Esc` |
| 7 | raw 表示（`/api/sessions/{id}/raw` → `<pre>` textContent） |
| 8 | 401 / 404 / 403(secrets-blocked) / network / 空一覧 の各状態画面（日本語 UI 文言確定） |
| 9 | `node --test`（Node 20+ 組み込み、npm 依存ゼロ）による pure モジュールのテスト |

## スコープ外（やらないこと・他 Issue の所有物）

| 項目 | 所有 |
|---|---|
| HTTP server / API / 認証 / CSP ヘッダ付与 / embed directive（`*.go` 全て） | Issue F |
| syntax highlight、`parts`（word-level 強調）の描画、`vendor/` 配下 | Issue H（G は `parts` を**無視して壊れない**こと） |
| side-by-side 表示（要件 §6.2 P0） | 未割当（未決事項 5 参照）。G は unified のみ |
| hide / collapse 永続化 / pin / filter（triage UI） | #4 |
| inline comment / review decision UI、POST `/api/.../review` | Issue K / #5 |
| noise / risk ラベルの**判定**（G は文字列として表示するだけ） | Issue J |
| Markdown export UI | #7 |
| session 切替 UI（ドロップダウン等）。開く session は URL `/s/<id>` か最新のみ | 将来 |
| i18n / テーマ切替 / レスポンシブ最適化（P1） | 将来 |

## 依存関係

- **ブロック元**: Issue F。API 応答形式（基準書 §4.6）、CSP、`/auth` フロー、embed 配信が前提。
  F の embed は `static/` 配下**全体**を含む方式（例: `//go:embed all:static`）であること。
  G はファイルを追加するだけで `*.go` を変更しない。
- **ブロック先**: Issue H（render の拡張点を利用）、#4 / #5（state / render を拡張）。
- データ形状の出所: session.json（基準書 §3.2、Issue C）、`Summary`（§4.2）、diff JSON（§4.6、Issue B/F）。

## 所有するファイル・パッケージ（新規作成する全ファイルの一覧）

| ファイル | 責務 | DOM/window 依存 |
|---|---|---|
| `internal/viewer/static/index.html` | HTML 骨格。`<script type="module">` 1 本のみ | — |
| `internal/viewer/static/app.css` | 全スタイル。インライン style 禁止の受け皿 | — |
| `internal/viewer/static/js/package.json` | `{"type":"module","private":true}`。Node が `.js` を ESM 解釈するためのマーカー | — |
| `internal/viewer/static/js/main.js` | entrypoint。boot フロー、store 生成、actions 定義、fetch オーケストレーション、購読→render | 可 |
| `internal/viewer/static/js/api.js` | fetch wrapper と `ApiError`。URL は固定パス+検証済み id のみ | fetch のみ可（DOM 禁止） |
| `internal/viewer/static/js/state.js` | `createState` / `createStore` / 全 mutation。**純粋** | 一切禁止（import 時・実行時とも） |
| `internal/viewer/static/js/render.js` | state → `#app` 配下の全再描画。DOM 構築は `dom.el` 経由のみ | 可 |
| `internal/viewer/static/js/keyboard.js` | keydown 処理、hunk スクロール移動、Esc フロー | 可 |
| `internal/viewer/static/js/dom.js` | `el()` / `attrAllowed()` / `clear()`。R8 の実装点 | `el()`/`clear()` 呼び出し時のみ。**トップレベルでは禁止** |
| `internal/viewer/static/js/fmt.js` | 表示文字列の純粋関数と UI 文言定数 `MSG`、`SESSION_ID_RE` | 一切禁止 |
| `internal/viewer/jstests/state.test.mjs` | state mutation 全種のテスト | Node のみ |
| `internal/viewer/jstests/fmt.test.mjs` | 表示文字列のテスト | Node のみ |
| `internal/viewer/jstests/dom.test.mjs` | `attrAllowed` の allowlist / 攻撃入力テスト | Node のみ |

`jstests/` は `static/` の**外**に置き、go:embed へ混入させない（バイナリ肥大と配信事故の防止）。
`js/fmt.js` と `jstests/` は基準書 §2 のレイアウト表に未掲載の追加ファイル（未決事項 4）。

## 設計

### データ構造 / API（Go シグネチャ。基準書 §4 との対応を明記）

本 Issue は JS のみで Go コードを書かない。従うべき契約は基準書 §4.6（HTTP/JSON）である。

#### 消費する API（基準書 §4.6 固定。変更禁止）

| Method/Path | 応答 | frontend での用途 |
|---|---|---|
| GET `/api/sessions` | `[]Summary`（createdAt 降順） | 起動時に最新 session を決定 |
| GET `/api/sessions/{id}` | session.json 内容（§3.2、camelCase） | メタ表示・files 一覧・guardrails 判定 |
| GET `/api/sessions/{id}/diff?file=<idx>` | `{file, hunks}`（下記） | 選択/展開時の遅延ロード |
| GET `/api/sessions/{id}/raw` | `text/plain; charset=utf-8` | raw 表示 |

diff 応答（§4.6 より。`parts` は Issue H の任意フィールドで G は無視する）:

```json
{ "file": { "path": "...", "changeKind": "modified", "additions": 1, "deletions": 1 },
  "hunks": [ { "header": "@@ -1,5 +1,7 @@", "sectionHeading": "func main()",
    "lines": [ { "k": " ", "c": "本文", "on": 1, "nn": 1 } ] } ] }
```

- `k` の JSON 値は 4 種: 半角スペース・`+`・`-`・バックスラッシュ 1 文字。
  JS ソース上の比較は `line.k === " "` / `"+"` / `"-"` / `"\\"`（`"\\"` はバックスラッシュ 1 文字のリテラル）。
- `on` / `nn` は 0 のとき「該当なし」= 空欄表示。
- エラー応答 envelope は `{"error":{"code":"...","message":"..."}}`。
- session.json / Summary の JSON キーは camelCase（`id`, `createdAt`, `sourceKind`, `branch`,
  `files`, `additions`, `deletions`, `sizeClass`, `secretsBlocked`, `legacy`）を前提とする（未決事項 1）。

#### index.html（全文。これ以外の要素を足す場合も inline 禁止規則に従う）

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Sentinel</title>
  <link rel="stylesheet" href="/static/app.css">
</head>
<body>
  <div id="app"></div>
  <script type="module" src="/static/js/main.js"></script>
</body>
</html>
```

#### CSP 適合の絶対規則（Issue F の CSP: `script-src 'self'; style-src 'self'` に適合）

| 禁止 | 代替 |
|---|---|
| inline `<script>...</script>` | `<script type="module" src="/static/js/main.js">` の 1 本のみ |
| inline イベントハンドラ属性（`onclick=` 等の `on*=`） | JS 側で `addEventListener` |
| inline `style="..."` 属性、`<style>` 要素 | `app.css` のクラス。JS からの見た目変更も class 付け外しのみ |
| 外部リソース（CDN、Web フォント、外部画像） | 参照ゼロ。フォントはシステムフォントスタック |
| `javascript:` / `data:` URL | 禁止（dom.js の href 検証でも拒否） |

#### XSS 規則（R8）と dom.js 参照実装

`innerHTML` / `outerHTML` / `insertAdjacentHTML` / `document.write` / `eval` / `new Function` /
文字列引数の `setTimeout`・`setInterval` は**全ファイルで禁止**。ただし唯一の例外として、
Issue H が `render.js` に追加する `setHighlighted` 関数 1 箇所のみ `innerHTML` の使用が許される
（基準書 §5 R8、Issue H 設計書「innerHTML 唯一の例外の設計」節で定義）。本 Issue G が実装する
ファイル・関数はこの例外に該当せず、`innerHTML` を使わない。DOM 構築は必ず `dom.el` 経由。
API から受けた文字列（path、branch、diff 本文、ラベル、message 等）は **textContent（テキスト子ノード）にのみ**使う。
class 名・id・data 属性値・URL に API 由来文字列を使ってはならない
（例外: session id のみ `SESSION_ID_RE` 完全一致検証後に URL パスへ使用可）。

```js
// dom.js（トップレベルで document/window を参照しない = Node で import 可能）
const ATTR_EXACT = new Set(["class", "id", "type", "href", "title", "tabindex"]);

export function attrAllowed(name, value) {         // 純粋関数（jstests 対象）
  if (typeof name !== "string" || typeof value !== "string") return false;
  const n = name.toLowerCase();
  if (n.startsWith("on")) return false;            // onclick 等を構造的に拒否
  if (n.startsWith("aria-") || n.startsWith("data-")) return true;
  if (!ATTR_EXACT.has(n)) return false;            // style, src, srcdoc 等は不許可
  if (n === "href") {                              // 内部パスのみ。//host と javascript: を拒否
    return value.startsWith("/") && !value.startsWith("//");
  }
  return true;
}

export function el(tag, attrs, ...children) {
  const node = document.createElement(tag);
  if (attrs) {
    for (const [k, v] of Object.entries(attrs)) {
      const s = String(v);
      if (!attrAllowed(k, s)) throw new Error("dom.el: disallowed attribute: " + k);
      node.setAttribute(k, s);                     // 検証済みのみ。プロパティ代入はしない
    }
  }
  for (const child of children.flat(Infinity)) {
    if (child === null || child === undefined) continue;
    if (typeof child === "string" || typeof child === "number") {
      node.append(document.createTextNode(String(child)));  // 文字列は必ずテキストノード
    } else {
      node.append(child);                          // Node のみ
    }
  }
  return node;
}

export function clear(node) { while (node.firstChild) node.removeChild(node.firstChild); }
```

`attrAllowed` が false のとき `el` は **throw する**（黙って落とさない。テストと開発時に即検出するため）。

#### テスト容易性規則（要件 §11「frontend は testable に分割する」）

| モジュール | 規則 |
|---|---|
| `state.js` / `fmt.js` | import 時・実行時とも `document` / `window` / `fetch` に一切触れない純粋モジュール |
| `dom.js` | トップレベル純粋（import 可）。`document` 参照は `el` / `clear` の関数本体内のみ |
| `api.js` | `fetch` のみ使用。DOM 禁止。Node テスト対象外 |
| `main.js` / `render.js` / `keyboard.js` | DOM 依存はこの 3 ファイルに隔離 |

#### state.js（完全定義）

```js
// state.js — 純粋モジュール。DOM/window/fetch 参照禁止
export function createState() {
  return {
    sessions: [],            // Summary[]（/api/sessions 応答そのまま）
    sessionId: null,         // string | null（検証済み session id）
    meta: null,              // /api/sessions/{id} 応答そのまま | null
    hunksByFile: new Map(),  // fileIndex(number) -> diff応答 {file,hunks} | {error:{kind,message}}
    selectedFile: 0,         // meta.files のインデックス
    expanded: new Set(),     // 展開中の fileIndex 集合
    rawView: false,          // false = 非表示 | string = raw 表示中（値は raw.patch 全文）
    helpOpen: false,         // ヘルプオーバーレイ表示中か
    loading: false,          // 起動ロード・raw fetch 中の busy 表示
    error: null,             // null | {kind:"auth"|"not-found"|"network"|"server"|"bad-response"|"bad-url", message:string}
  };
}

export function createStore() {
  const state = createState();
  const listeners = [];                       // 単純な listener 配列
  return {
    state,
    subscribe(fn) { listeners.push(fn); },
    notify() { for (const fn of listeners) fn(state); },
  };
}

function sizeClassOf(meta) { return meta?.guardrails?.sizeClass ?? "normal"; }
export function autoExpandOnSelect(meta) { return sizeClassOf(meta) === "normal"; }
```

全 mutation（純粋関数。**mutation は notify しない**。呼び出し側=actions が 1 操作 1 notify）:

| 関数 | 効果 |
|---|---|
| `setLoading(state, flag)` | `loading = !!flag` |
| `setError(state, err)` | `error = err`（null で解除） |
| `setSessions(state, list)` | `sessions = Array.isArray(list) ? list : []` |
| `setSessionId(state, id)` | `sessionId = id` |
| `setMeta(state, meta)` | `meta` 設定 + リセット: `hunksByFile = new Map()`、`selectedFile = 0`、`rawView = false`、`helpOpen = false`、`error = null`。`expanded` は sizeClass が `normal` かつ `files.length > 0` なら `{0}`、それ以外（warn/large/空）は空 Set |
| `selectFile(state, i)` | `meta` なし/`files` 空なら no-op。`i` を `[0, files.length-1]` に clamp して代入。`autoExpandOnSelect(meta)` なら `expanded.add(i)` |
| `moveSelection(state, delta)` | `selectFile(state, state.selectedFile + delta)` |
| `toggleExpand(state, i)` | `expanded` に `i` があれば delete、なければ add（範囲外 `i` は no-op） |
| `setHunks(state, i, payload)` | `hunksByFile.set(i, payload)` |
| `setHunksError(state, i, info)` | `hunksByFile.set(i, {error: info})`（`hunks` プロパティ無しが失敗の判定基準） |
| `clearHunks(state, i)` | `hunksByFile.delete(i)`（再試行用） |
| `showRaw(state, text)` | `rawView = String(text)`、`helpOpen = false` |
| `hideRaw(state)` | `rawView = false` |
| `toggleHelp(state)` / `closeHelp(state)` | `helpOpen` の反転 / false |
| `markSecretsBlocked(state)` | `meta` があれば `meta.guardrails.secretsBlocked = true`（403 受信時の防御的同期） |

render は「state → `#app` 配下の全再描画」の単純方式とする。差分更新は行わない。
ファイルリストは 1000 ファイルまで仮想化なしで許容（基準書 §4.4 LargeFiles=1000）。
hunk の DOM 構築は「選択中かつ展開済みかつロード済み」の 1 ファイル分のみなので描画コストは抑えられる。

#### api.js（参照実装）

```js
// api.js — fetch のみ。DOM 禁止。URL は固定パス + 検証済み id + 整数 index だけで組み立てる
import { SESSION_ID_RE } from "./fmt.js";

export class ApiError extends Error {
  constructor(status, code, message) {
    super(message || code || ("HTTP " + status));
    this.status = status;          // 0 = ネットワーク到達不能
    this.code = code || "";
  }
}

async function toApiError(res) {
  let code = "", message = "";
  try { const b = await res.json(); code = b?.error?.code ?? ""; message = b?.error?.message ?? ""; }
  catch { /* envelope でない応答は status のみで扱う */ }
  return new ApiError(res.status, code, message);
}

async function requestJSON(path) {
  let res;
  try { res = await fetch(path); }
  catch (e) { throw new ApiError(0, "network", String(e)); }
  if (!res.ok) throw await toApiError(res);
  try { return await res.json(); }
  catch { throw new ApiError(res.status, "bad-response", "invalid JSON body"); }
}

// LEGACY_ID_RE mirrors the server's legacyIDRe (viewer-server design,
// internal/viewer/api.go): a conservative allow-list for legacy
// .sentineldiff session ids, which may be UUIDs or arbitrary slugs
// rather than the v1 timestamp format. The server explicitly serves
// legacy sessions read-only (they carry `legacy: true` in the list/
// detail response and the UI renders a "legacy" badge for them), so
// rejecting every id that fails SESSION_ID_RE here would make every
// legacy session unopenable from the UI even though the backend can
// load it — checkId must accept either format, matching what the
// server itself is willing to serve.
const LEGACY_ID_RE = /^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$/;

function checkId(id) {
  if (!SESSION_ID_RE.test(id) && !(LEGACY_ID_RE.test(id) && !id.includes(".."))) {
    throw new ApiError(0, "bad-id", "invalid session id");
  }
}

export function fetchSessions() { return requestJSON("/api/sessions"); }
export function fetchSession(id) { checkId(id); return requestJSON("/api/sessions/" + encodeURIComponent(id)); }
export function fetchFileDiff(id, i) {
  checkId(id);
  if (!Number.isInteger(i) || i < 0) throw new ApiError(0, "bad-index", "invalid file index");
  return requestJSON("/api/sessions/" + encodeURIComponent(id) + "/diff?file=" + String(i));
}
export async function fetchRaw(id) {
  checkId(id);
  let res;
  try { res = await fetch("/api/sessions/" + encodeURIComponent(id) + "/raw"); }
  catch (e) { throw new ApiError(0, "network", String(e)); }
  if (!res.ok) throw await toApiError(res);
  return res.text();
}
```

GET のみのため CSRF ヘッダは不要（POST は Issue K）。Cookie は same-origin fetch で自動送信される。
JS から `document.cookie` に触れてはならない（token は HttpOnly Cookie。JS は token を一切扱わない）。

#### fmt.js（純粋関数と UI 文言）

```js
export const SESSION_ID_RE = /^[0-9]{8}T[0-9]{6}Z-[0-9a-f]{6}$/;  // 基準書 §1 と同一
```

| 関数 | 入力 → 出力（テストで完全一致を検証） |
|---|---|
| `countsText(a, d)` | `(12, 3)` → `"+12 -3"`、`(0, 0)` → `"+0 -0"` |
| `statsText(files, a, d)` | `(3, 12, 3)` → `"3 ファイル +12 -3"` |
| `changeKindLabel(k)` | added→`追加` deleted→`削除` modified→`変更` renamed→`リネーム` copied→`コピー` binary→`バイナリ` mode→`モード変更` submodule→`サブモジュール`、未知値はそのまま返す |
| `sizeClassLabel(s)` | normal→`""`、warn→`"大きめ (warn)"`、large→`"巨大 (large)"`、未知値はそのまま返す |
| `fileTitle(f)` | `oldPath` あり → `"old → new"`（` → ` 区切り）、なければ `path` |
| `hunkHeaderText(h)` | `header`、`sectionHeading` 非空なら `header + " " + sectionHeading` |
| `lineNoText(n)` | `n > 0` → `String(n)`、それ以外 → `""` |
| `branchText(b)` / `scopeText(s)` | 空/未定義 → `"(no branch)"` / `"-"`、それ以外はそのまま |
| `notFoundText(id)` | `"セッションが見つかりません: " + id` |
| `largeBannerText(sc)` | `"大きな diff のため全ファイルを折りたたんでいます。Enter または o で展開します。（sizeClass: " + sc + "）"` |

UI 静的文言は `export const MSG = Object.freeze({...})` に集約する（文言はエラー処理節の表が正）。

#### 画面構成と CSS クラス契約

```text
#app
 ├ header.topbar
 │   ├ span.app-title        "Sentinel"
 │   ├ span.session-line     branch / scope / statsText / session id
 │   ├ span.badge-size       sizeClassLabel（normal は非表示）
 │   ├ span.badge-legacy     "legacy"（meta.legacy 時のみ）
 │   ├ span.busy             loading 時のみ "…"
 │   ├ button.btn#btn-raw    "Raw"（aria-pressed で状態反映）
 │   └ button.btn#btn-help   "ヘルプ (?)"
 ├ div.banner-large          sizeClass warn/large 時のみ（largeBannerText）
 └ div.layout
     ├ nav.sidebar > ul.file-list
     │   └ li.file-row[data-file-index="i"]（選択中は .selected + aria-current="true"）
     │       ├ span.file-path（fileTitle）
     │       ├ span.badge-kind（changeKindLabel）
     │       ├ span.file-counts > span.count-add "+n" / span.count-del "-n"
     │       └ span.chips > span.chip.chip-noise*（noiseLabels）/ span.chip.chip-risk*（riskLabels）
     └ section.main-pane#main-pane
         ├ div.file-header（fileTitle + countsText + chips）
         └ 状態により: div.collapsed-note | div.loading-note | div.hunk-error
           | div.hunk*（div.hunk-header + table.hunk-table）
```

- 行テーブル: `tr` の class は `line-context` / `line-add` / `line-del` / `line-nonewline`。
  `td` は順に `.line-no`（old）、`.line-no`（new）、`.line-marker`、`.line-content`。
- `k === "\\"` の行: 行番号 2 セルは空、marker は `"\"`、content は固定文字列
  `"No newline at end of file"`（`c` の値は使わない）、class `line-nonewline`。
- オーバーレイ: `div.overlay.help-overlay[role="dialog"][aria-modal="true"]`（キー一覧表 + 「Esc で閉じる」）、
  `div.overlay.raw-view > pre.raw-pre`（textContent = `state.rawView`）。
  raw / help は `#app` 直下に layout の上へ重ねる。
- 全画面状態: `div.screen > h1.screen-title + p.screen-body (+ button.btn.retry)`。
- close-fallback: `div#close-fallback.overlay.close-fallback`（`document.body` 直下。render 対象外）。

必須スタイル（app.css。色は固定値、フォントはシステムのみ）:

| セレクタ | 必須ルール |
|---|---|
| `.layout` | `display:flex`。`.sidebar` 幅 320px 固定・`overflow-y:auto`、`.main-pane` は `flex:1`・`overflow-y:auto`。高さは viewport から topbar/banner を除く残り全部 |
| `.topbar` | 高さ 44px、`display:flex`、`align-items:center`、`gap:8px` |
| `.file-row.selected` | `background:#dbe9ff` |
| `.hunk-table` | `width:100%`、`border-collapse:collapse`、等幅フォント `ui-monospace,SFMono-Regular,Menlo,Consolas,monospace`、`font-size:12px` |
| `.line-add` / `.line-del` | `background:#e6ffec` / `background:#ffebe9` |
| `.line-no` | 右寄せ、`color:#888`、`user-select:none`、`white-space:nowrap` |
| `.line-content` | `white-space:pre-wrap`、`word-break:break-all`（長い行で横スクロール地獄にしない） |
| `.chip` | 小型角丸。`.chip-noise` は `background:#eee`、`.chip-risk` は `background:#ffd7d7` |
| `.banner-large` | `background:#fff3cd` |
| `.overlay` | `position:fixed`、topbar より手前、`background:rgba(255,255,255,.98)`、内部 `overflow:auto` |
| `.raw-pre` | 等幅、`white-space:pre`、`overflow:auto` |

`@import` / `url()` による外部参照は禁止。app.css 内で完結させる。

#### キーボード仕様（このIssueで実装する分のみ）

| キー | 動作 |
|---|---|
| `j` / `k` | 次 / 前のファイルを選択。render 後に選択行を `scrollIntoView({block:"nearest"})` |
| `Enter` / `o` | 選択ファイルの展開トグル（展開時に未取得なら fetch） |
| `n` / `p` | diff ペイン内で次 / 前の hunk header へスクロール（state 変更なし・DOM スクロールのみ） |
| `r` | raw 表示トグル（表示時に `/api/.../raw` を fetch） |
| `?` | ヘルプオーバーレイのトグル |
| `Esc` | help → raw → window close の順で閉じる（下記フロー） |

規則: `input` / `textarea` / `select` / `isContentEditable` にフォーカスがあるときは全キー無効。
`metaKey` / `ctrlKey` / `altKey` 併用時は無効（`?` の Shift は許可）。処理したキーのみ `preventDefault()`。
help / raw オーバーレイ表示中は `Esc` / `?` / `r` 以外を無視する。

```js
// keyboard.js — n/p は state を持たず DOM 幾何で決める（state 形状に hunk カーソルは無い）
export function scrollHunk(dir) {
  const pane = document.getElementById("main-pane");
  if (!pane) return;
  const headers = Array.from(pane.querySelectorAll(".hunk-header"));
  if (headers.length === 0) return;
  const top = pane.getBoundingClientRect().top, EPS = 4;
  let target = null;
  if (dir > 0) {
    target = headers.find((h) => h.getBoundingClientRect().top > top + EPS) ?? null;
  } else {
    const before = headers.filter((h) => h.getBoundingClientRect().top < top - EPS);
    target = before.length > 0 ? before[before.length - 1] : null;
  }
  if (target) target.scrollIntoView({ block: "start" });
}
```

`Esc` フロー（要件 §4.1「Esc で確実に閉じる」の充足方法として、この挙動を仕様とする）:

```js
// main.js の escape action
function escapeAction() {
  if (store.state.helpOpen) { closeHelp(store.state); store.notify(); return; }
  if (store.state.rawView !== false) { hideRaw(store.state); store.notify(); return; }
  window.close();                                   // script が開いたタブなら閉じる
  setTimeout(() => { showCloseFallback(); }, 150);  // 閉じたら実行されない
}
```

150ms 後にまだ閉じていなければ（ブラウザ制約で `window.close()` が無効な場合の fallback）、
`document.body` 直下に `#close-fallback` オーバーレイを 1 度だけ追加し、中央に
「確認完了 — Cmd+W（Ctrl+W）でタブを閉じて元の作業へ」を表示する（閉じるボタン付き、再 Esc で消す）。

### 処理フロー（ステップ列挙）

起動（main.js）:

1. `createStore()` を生成し、`subscribe` で `render(state, root, actions)` を登録。`keyboard` を install。
2. `location.pathname` を判定: `/` → id 未指定。`/s/<id>` → `<id>` を `SESSION_ID_RE` または `LEGACY_ID_RE`
   （`api.js` の `checkId` と同じ2形式。legacy セッションへの deep link も開けるようにする）で検証。
   どちらにも不一致なら `setError({kind:"bad-url"})` → notify で終了。
3. `setLoading(true)` → notify（「読み込み中…」表示）。
4. `fetchSessions()`。401 → `setError({kind:"auth"})`。成功 → `setSessions`。
5. id 未指定かつ一覧が空 → 空状態画面（error ではなく `sessions.length === 0` で描画分岐）で終了。
   id 未指定なら `sessions[0].id`（createdAt 降順の先頭 = 最新）を採用。
6. `setSessionId(id)` → `fetchSession(id)` → `setMeta(meta)`。404 → `setError({kind:"not-found"})`。
   `document.title = "Sentinel — " + id` を設定。
7. `meta.guardrails.secretsBlocked === true` → diff は fetch せず secret-blocked 画面（render が分岐）。
8. それ以外は `setLoading(false)` → notify → `fetchIfNeeded(selectedFile)`（normal なら 0 が展開済み）。

遅延ロード `fetchIfNeeded(i)`（main.js。`pending: Set<number>` を closure に持つ）:

1. `hunksByFile.has(i)` または `pending.has(i)` または `!expanded.has(i)` なら何もしない。
2. `pending.add(i)` → `fetchFileDiff(sessionId, i)`。
3. 成功: `state.sessionId` が変わっていなければ `setHunks(i, payload)`。
4. 失敗: 403 かつ `code === "secrets-blocked"` → `markSecretsBlocked(state)`。
   401 → `setError({kind:"auth"})`。その他 → `setHunksError(i, {kind, message})`。
5. `pending.delete(i)` → notify（1 回だけ）。

ファイル選択（クリック or `j`/`k`）: `selectFile`/`moveSelection` → notify → `fetchIfNeeded(選択先)`。
sizeClass normal は選択で自動展開されるため選択 = ロード。warn/large は `Enter`/`o` の展開時のみロード。

展開トグル（`Enter`/`o`）: `toggleExpand(selectedFile)` → notify → 展開になったら `fetchIfNeeded`。

raw トグル（`r` またはRawボタン）: 表示中なら `hideRaw` → notify。非表示なら
`secretsBlocked` のとき no-op。それ以外は `setLoading(true)` → notify → `fetchRaw(id)` →
成功 `showRaw(text)` / 403 `markSecretsBlocked` / 失敗 `setError` → `setLoading(false)` → notify。

再描画とスクロール保持: `render` は (1) `.sidebar` と `#main-pane` の `scrollTop` を退避、
(2) `clear(#app)` して全構築、(3) `scrollTop` を復元、(4) 選択行に
`scrollIntoView({block:"nearest"})`（可視なら何も起きない）。URL は変更しない（pushState 不使用）。

hunk エラーの再試行: `.hunk-error` 内の再試行ボタン → `clearHunks(i)` → notify → `fetchIfNeeded(i)`。

### エラー処理（エラー種別 × メッセージ × exit code/HTTP status）

frontend は exit code を持たないため「HTTP status / 検知条件 × state 変化 × 画面文言」で規定する。
以下の日本語文言を `fmt.js` の `MSG` に定数として確定する（表示は全て textContent）。

| 状況 | 検知 | state | 画面表示（確定文言） |
|---|---|---|---|
| 起動ロード中 | boot 中 | `loading=true` | `読み込み中…` |
| ファイル diff ロード中 | `expanded` かつ Map 未登録 | — | `diff を読み込み中…` |
| raw ロード中 | raw fetch 中 | `loading=true` | topbar busy `…` |
| 認証切れ | 任意 API が 401 | `error.kind="auth"` | 題: `認証が必要です` / 本文: `認証トークンが無効です。ターミナルで sentinel diff --open を再実行し、表示された URL から開き直してください。` |
| session 一覧が空 | `sessions.length===0` | — | 題: `セッションがありません` / 本文: `ターミナルで sentinel diff を実行してください。` |
| session 不在 | `/api/sessions/{id}` が 404 | `error.kind="not-found"` | 題: `notFoundText(id)` / 本文: `sentinel diff --list で一覧を確認してください。` |
| URL 不正 | `/s/<id>` が正規表現不一致 | `error.kind="bad-url"` | 題: `URL のセッション ID が不正です` |
| 接続不能 | fetch 例外（status 0） | `error.kind="network"` | 題: `サーバーに接続できません` / 本文: `viewer が終了した可能性があります。sentinel diff --open で再起動してください。` + `再試行` ボタン（boot をやり直す） |
| server エラー | 5xx | `error.kind="server"` | 題: `サーバーエラーが発生しました` / 本文: `HTTP <status>` + `再試行` ボタン |
| 応答形式不正 | JSON parse 失敗 | `error.kind="bad-response"` | 題: `応答の形式が不正です` |
| file diff 個別失敗 | diff fetch 失敗（401/403 以外） | `hunksByFile[i]={error}` | ペイン内: `この ファイル の diff を取得できませんでした` + `再試行` ボタン（全画面にしない） |
| secret block | `meta.guardrails.secretsBlocked` または diff/raw が 403 `secrets-blocked` | `markSecretsBlocked` | 下記の専用画面 |
| 折りたたみ中 | `!expanded.has(i)` | — | `折りたたみ中 — Enter または o で展開` |
| hunks 空 | `hunks.length===0` | — | changeKind 別: binary `バイナリファイルのため内容は表示されません` / mode `モード変更のみ（内容変更なし）` / submodule `サブモジュール参照の変更` / その他 `内容の変更はありません` |
| 変更ファイル 0 件 | `meta.files.length===0` | — | `変更ファイルがありません` |
| close 不可 fallback | `window.close()` 後 150ms 経過 | —（DOM のみ） | `確認完了 — Cmd+W（Ctrl+W）でタブを閉じて元の作業へ` |

secret-blocked 専用画面（メタ情報は表示してよい。diff/raw の内容は一切表示しない）:

- 題: `シークレット検出により diff 表示がブロックされています`
- `meta.guardrails.secretFindings` の一覧表（列: `ruleId` / `path` / `line` / `masked`。全て textContent）
- 手順文: `内容を確認し問題なければ、ターミナルで sentinel diff --session <id> --allow-secrets --open を実行すると表示できます。表示の前に、検出されたシークレットの無効化（ローテーション）を推奨します。`
- この画面では `r` / `Enter` / `o` は no-op。`j`/`k` のファイル一覧移動と `?` は有効。

### セキュリティ要件（共通 R 参照 + この Issue 固有）

| 要件 | 本 Issue での実装 |
|---|---|
| R8（XSS） | 上記 XSS 規則。DOM 構築は `dom.el` のみ、API 文字列は textContent のみ、属性 allowlist + `href` は先頭 `/`（`//` 不可）の内部パス限定 |
| R7（検証） | session id は client 側でも `SESSION_ID_RE` 完全一致を確認してから URL に使用。file index は `Number.isInteger && >= 0` |
| R10（large diff） | sizeClass warn/large は初期全 collapse + バナー + 展開時のみ fetch。hunk DOM は展開時のみ構築 |
| ADR-8（token） | JS は token を扱わない。`document.cookie` 読み書き禁止。401 は再起動案内のみ（token 再取得フローを JS に持たない） |
| CSP 適合 | inline script/style/イベント属性ゼロ。外部リソース参照ゼロ（`connect-src 'self'` の範囲内で相対パス fetch のみ） |
| R5（外部送信なし） | 外部 URL への fetch・`navigator.sendBeacon`・`WebSocket`・`EventSource` を使わない |
| 固有 | `window.open` 禁止。`localStorage`/`sessionStorage`/`indexedDB` 禁止（状態は全てメモリ）。`target="_blank"` の外部リンクを作らない |

## 実装手順（番号付き。ファイル単位で「何を作り、何をテストするか」）

1. `internal/viewer/static/js/package.json` と `internal/viewer/static/index.html` と
   `internal/viewer/static/app.css` を作成（本書の全文・クラス契約どおり）。`go build ./...` が通ることを確認
   （Issue F の embed が `static/` 全体を含む前提。含まれない場合は F へ報告し停止）。
2. `js/fmt.js`: `SESSION_ID_RE`、表の全関数、`MSG` を実装 → `jstests/fmt.test.mjs` を書き全パス。
3. `js/dom.js`: `attrAllowed` / `el` / `clear` を参照実装どおり作成 → `jstests/dom.test.mjs`
   （allowlist の正・攻撃ケース）を書き全パス。
4. `js/state.js`: `createState` / `createStore` / mutation 表の全関数 → `jstests/state.test.mjs`
   で mutation 全種 + 境界（clamp、sizeClass 別初期展開、リセット規則）を検証。
5. `js/api.js`: `ApiError` と 4 つの fetch 関数を参照実装どおり作成（テストは手動確認で代替）。
6. `js/render.js`: `render(state, root, actions)` を実装。分岐順: error → screen / sessions 空 →
   screen / meta 無し → loading / secretsBlocked → blocked 画面 / 通常 → topbar+banner+layout、
   その上に rawView / helpOpen のオーバーレイ。スクロール退避・復元と選択行 `scrollIntoView` を含む。
7. `js/keyboard.js`: keydown ハンドラ（ガード規則・キー表）と `scrollHunk` を実装。
8. `js/main.js`: store 生成、actions（selectFile / moveSelection / toggleExpandSelected /
   toggleRaw / toggleHelp / escape / retryBoot / retryFile(i)）、boot フロー、`fetchIfNeeded`、
   `showCloseFallback` を実装。イベントは全て `addEventListener`。
9. 実データで手動確認: Issue F の server を起動し、正常系 5 シナリオ + 補助シナリオ（下記チェックリスト）。
10. 検証コマンド節の grep / test を全て実行し、DoD を満たすことを確認。

## テスト計画（必須テストケース表: テスト名 / 入力 / 期待結果。攻撃ケースを含む）

自動テスト（`node --test internal/viewer/jstests/`。Node 20+ 組み込みランナー、npm 依存ゼロ、
`node_modules` / lockfile を作らない）:

| テスト名 | 入力 | 期待結果 |
|---|---|---|
| state/初期値 | `createState()` | 本書の初期値と完全一致（Map/Set は空、rawView===false） |
| state/純粋性 | テストプロセス | `typeof document === "undefined"` のまま import・全 mutation 実行が成功 |
| state/setMeta_normal | files 2 件・sizeClass normal | `expanded == {0}`、selectedFile 0、hunksByFile 空 |
| state/setMeta_warn | sizeClass warn | `expanded` 空 |
| state/setMeta_large_reset | 旧 state に hunks/raw/help あり | 全てリセットされる |
| state/setMeta_files空 | files 0 件 | `expanded` 空、selectFile が no-op |
| state/selectFile_clamp | `i=-5` / `i=999`（files 3 件） | 0 / 2 に clamp |
| state/selectFile_autoexpand | normal で `selectFile(1)` | `expanded.has(1)` true |
| state/selectFile_no_autoexpand | warn で `selectFile(1)` | `expanded.has(1)` false |
| state/moveSelection | delta ±1 連打 | 端で止まる |
| state/toggleExpand | 同一 i を 2 回 | add → delete |
| state/setHunks_cache | payload 設定 | `hunksByFile.get(i).hunks` 参照可 |
| state/setHunksError_retry | error 設定 → `clearHunks` | sentinel が入り、delete で消える |
| state/showRaw_hideRaw | `showRaw("abc")`（helpOpen=true から） | rawView==="abc" かつ helpOpen false → `hideRaw` で false |
| state/toggleHelp | 2 回 | true → false |
| state/markSecretsBlocked | meta あり/なし | guardrails.secretsBlocked=true / no-op |
| state/subscribe_notify | listener 2 個登録 → notify | 登録順に各 1 回、引数は state |
| fmt/全関数 | 上記 fmt 表の全入出力 | 完全一致（`countsText(0,0)==="+0 -0"` 等） |
| fmt/MSG_frozen | `Object.isFrozen(MSG)` | true |
| fmt/SESSION_ID_RE | `"20260702T120000Z-a1b2c3"` / `"../../etc"` / `"20260702T120000Z-A1B2C3"` | true / false / false |
| api/checkId_legacy_accepted | legacy 風 id `"a1b2c3d4-e5f6-7890-abcd-ef1234567890"`（UUID 形式） | throw しない（`LEGACY_ID_RE` 経由で許可される） |
| api/checkId_traversal_rejected | `"../../etc/passwd"` | `ApiError("bad-id")` を throw（`LEGACY_ID_RE` は `..` を含む文字列を明示的に拒否） |
| dom/onclick 拒否 | `attrAllowed("onclick","x")`・`"onClick"`・`"ONERROR"` | 全て false |
| dom/href_javascript | `("href","javascript:alert(1)")` | false |
| dom/href_external | `("href","https://evil.example")` / `("href","//evil.example")` / `("href","")` | false |
| dom/href_internal | `("href","/s/abc")` | true |
| dom/style_src 拒否 | `("style","x")` / `("src","/a.png")` / `("srcdoc","x")` | false |
| dom/allow 基本 | class/id/type/title/tabindex/aria-label/data-file-index | true |
| dom/非文字列 | `(1,"a")` / `("class",null)`（value は String 化前提の直接呼び出し） | false |

手動受け入れチェックリスト（5 シナリオ。Issue F の server + 実 session で確認）:

| # | シナリオ | 手順 | 期待 |
|---|---|---|---|
| 1 | 起動 | `sentinel diff --open` → ブラウザが `/auth?token=…` → `/` | 最新 session が開き、topbar に branch/scope/統計/sizeClass、左に全ファイル |
| 2 | 一覧 | `j`/`k` 連打・行クリック | 選択が移動しハイライト、リスト外は `scrollIntoView` で追従、+n/-n・changeKind・チップ表示 |
| 3 | 展開 | `Enter`/`o` をトグル、DevTools Network 監視 | 初回のみ `/diff?file=<idx>` が飛ぶ（再展開で再 fetch なし）。hunk header と行テーブル、add/del の背景色 |
| 4 | raw | `r` | raw.patch 全文が `<pre>` にそのまま（エスケープ表示・改変なし）。再度 `r` か `Esc` で戻る |
| 5 | Esc | `?` → Esc、`r` → Esc、素の状態で Esc | help が閉じる → raw が閉じる → タブが閉じる。閉じないブラウザでは 150ms 後に fallback メッセージ |

補助シナリオ: (a) `<script>alert(1)</script>` や `<img src=x onerror=alert(1)>` を含む patch を
capture して表示 → ダイアログが出ず文字列として見える（R8）。(b) warn/large session → 初期全
collapse + バナー、展開時のみ fetch。(c) secretsBlocked session → findings 表と手順文言、diff 非表示。
(d) server 停止後に操作 → 接続不能画面。(e) token 不一致 Cookie で `/api` 401 → 認証案内。
(f) session 0 件 → 空状態文言。(g) input にフォーカス中はキーが効かない（help 内に検証用 input を置かない場合は URL バーで代替確認不要、DevTools console から `document.body.append(document.createElement("input"))` で確認）。

## 受け入れ基準（Definition of Done）

- [ ] 所有ファイル一覧の全ファイルが作成され、`go build ./...` が成功（embed 込み）
- [ ] CI ゲート全通過（基準書 §7: gofmt / go vet / golangci-lint / `go test -race -cover ./...` / govulncheck）
- [ ] `node --test internal/viewer/jstests/` が Node 20+ で全パス。npm 依存ゼロ（`node_modules`・lockfile・`dependencies` フィールドが存在しない）
- [ ] `grep -rn "innerHTML\|insertAdjacentHTML\|document.write" internal/viewer/static/js/` の出力が空（0 件）
- [ ] `grep -rn "eval(\|new Function\|document\.cookie\|localStorage\|sessionStorage" internal/viewer/static/js/` の出力が空
- [ ] `index.html` の `<script>` は `src` 付き module 1 本のみ。`on*=` 属性・`style=` 属性・`<style>` が HTML/JS 生成物に存在しない
- [ ] `state.js` / `fmt.js` / `dom.js` が素の Node で import 可能（DOM 非依存の証明 = jstests が通ること）
- [ ] 手動チェックリスト 5 シナリオ + 補助 (a)〜(f) が全て期待どおり
- [ ] 新規依存ゼロ（go.mod 差分なし、外部 CDN/フォント参照なし）
- [ ] 基準書からの逸脱なし（未決事項に挙げた項目を除く）

## 検証コマンド

```sh
go build ./...
test -z "$(gofmt -l .)" && go vet ./... && go test -race -cover ./...
node --test internal/viewer/jstests/

# 出力が空（grep の exit code 1）なら合格
grep -rn "innerHTML\|insertAdjacentHTML\|document.write" internal/viewer/static/js/
grep -rn "eval(\|new Function\|document\.cookie\|localStorage\|sessionStorage" internal/viewer/static/js/
grep -n "on[a-z]*=\|style=" internal/viewer/static/index.html
grep -c "<script" internal/viewer/static/index.html   # 1 であること

# 手動確認（Issue F 実装後）
sentinel diff --open
```

## 禁止事項（共通リスト + Issue 固有）

基準書 §5 の共通禁止事項を全て適用する。特に本 Issue に直接関係するもの:

| 禁止 | 代替 |
|---|---|
| innerHTML / insertAdjacentHTML / document.write / eval / new Function / 文字列引数 setTimeout | `dom.el`（createElement + textContent + 検証済み setAttribute） |
| inline `<script>` / `<style>` / `style=` / `on*=` 属性 | 外部ファイル + `addEventListener` + class 操作 |
| go.mod への依存追加・npm 依存・bundler/transpiler 導入 | stdlib + vanilla ES modules（ADR-2/ADR-9） |
| 外部リソース参照（CDN・フォント・画像・外部 fetch・sendBeacon・WebSocket） | 全て同一 origin の相対パス（R5） |
| API 由来文字列を属性値・class 名・id・URL・HTML として使用 | textContent のみ（例外: `SESSION_ID_RE` 検証済み session id を URL パスへ） |
| `document.cookie` の読み書き、token の JS 保持、localStorage/sessionStorage/indexedDB | 認証は HttpOnly Cookie に任せる（ADR-8） |
| `window.open`、`history.pushState`、外部リンク生成 | URL は読み取り専用。閉じるのは `window.close()` + fallback のみ |
| `state.js` / `fmt.js` から DOM・window・fetch へのアクセス（import 時含む） | DOM 依存は main/render/keyboard に隔離 |
| `innerText` の使用 | `textContent` |
| `internal/viewer/*.go`・embed directive・API 形式の変更 | Issue F の所有物。必要なら F へ依頼 |
| `jstests/` を `static/` 配下に置くこと | `internal/viewer/jstests/`（embed 外）に置く |

## 未決事項（あれば。A/B 選択肢つきで人間承認待ちを明示）

| # | 事項 | 選択肢 | 推奨 |
|---|---|---|---|
| 1 | `session.Summary`（基準書 §4.2）に JSON タグが明示されておらず、Go 既定では `ID`/`CreatedAt` 等の PascalCase になる。本設計は camelCase（`id`/`createdAt`/…）を前提とした | A: Issue C/F 側で camelCase タグを付与 / B: PascalCase のまま確定し G が追随 | A（§3.2 の camelCase 原則と整合） |
| 2 | `node --test` の CI 組み込み（`.github/workflows/ci.yml` は Issue A 所有） | A: CI に step 追加（ubuntu-latest は Node 20+ 同梱） / B: ローカル検証のみ | A |
| 3 | `static/js/package.json`（type マーカー、約 40 bytes）が embed され `/static/js/package.json` として配信される | A: 許容（秘匿情報なし・実害なし） / B: Issue F の embed パターンで除外 | A |
| 4 | `js/fmt.js` と `internal/viewer/jstests/` は基準書 §2 レイアウト表に未掲載 | A: 基準書へ追記して承認 / B: fmt.js を state.js に統合し jstests を廃止 | A（テスト容易性の根拠は要件 §11） |
| 5 | side-by-side 表示（要件 §6.2 で P0）がどの Issue にも割り当てられていない | A: 新 Issue として起票（G の render 拡張として設計） / B: Issue H に含める | A |
| 6 | 要件 §4.1 は将来 `p` を pin に使う想定だが、本 Issue の指示により `p` = 前の hunk 移動で確定する。#4（triage UI）実装時に pin キーの再割当が必要（承認不要・情報共有） | — | #4 側で決定 |

## 参考

- 要件: `docs/requirements/product-requirements-ja.md` §4.1（/sentinel 体験・Esc・キーボード完結）、
  §6.2（レビュー Viewer）、§6.6（local-first / security）、§11（testable frontend）
- 基準書: §1（session ID 形式）、§2（レイアウト）、§3.2（session.json 形状）、§4.2（Summary）、
  §4.6（HTTP/JSON 契約・CSP）、§5（R5/R7/R8/R10・共通禁止事項）、§6（enforcement matrix「frontend」行)、
  §7（CI）、ADR-8（token 認証）、ADR-9（vanilla JS + go:embed）
- 関連 Issue: F（server/API、依存元）、H（highlight・`parts` 描画、依存先）、J（ラベル語彙）、
  K/#5（review UI）、#4（triage UI、`state.js`/`render.js` を拡張予定）
