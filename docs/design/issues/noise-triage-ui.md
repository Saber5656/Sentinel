## 背景

Sentinelのoverlayは、単にdiffを表示するだけでは弱い。開発者が大きい差分を短時間で把握できるよう、file単位の集約とノイズ制御を主機能として持つ。

## スコープ

- 変更ファイル一覧に additions / deletions / risk / noise label を表示する
- file単位でcollapse / hide / pinできる
- generated file、lockfile、vendored file、whitespace-only変更を検出する
- format-only変更を推定して別扱いする
- filterで `all` / `review-needed` / `hidden` / `pinned` / `risky` を切り替える

## ノイズ種別候補

- lockfile
- generated
- vendored
- whitespace-only
- format-heavy
- large-file
- binary or unsupported

## 完了条件

- 大きいdiffでも重要ファイルに集中できる
- hide/collapse/pin状態がsessionに保存される
- 初期表示は単純で、高度操作は必要時だけ見える
- ノイズ判定をユーザーが上書きできる

Parent: #1
Depends on: #3

---

# Issue #4 追記設計書 — Review focus: file aggregation, hide/collapse/pin, noise triage

| 項目 | 値 |
|---|---|
| Issue | #4 追記（親: #1） |
| 依存 | Issue J（`internal/noise` ラベル判定、`#13`）、Issue G（frontend 基盤の既存実装）、Issue K（review state 永続化 API・`fileview.set` op、`#17`） |
| 所有 | `internal/viewer/static/js/` 内の**追加**コード（既存関数の変更は最小限）、`internal/viewer/jstests/` の追加テスト |
| 基準書対応 | §3.2 `FileViewState`、§4.6 POST `/api/sessions/{id}/review`、§8 Issue ツリー |

## 背景 / 目的

要件 §6.3・§4.1 により、大きい diff でも重要ファイルに集中できることは P0 要件である。AI エージェントは
一度に多数のファイルを変更しがちで、lockfile や generated file が実装差分に混ざるとレビュー対象の
識別コストが跳ね上がる。本 Issue は、Issue J が判定した noise/risk ラベルと Issue G の file list UI を
土台に、file 単位の集約表示・hide・collapse・pin・noise triage を追加する。**判定ロジックは持たず、
表示順序・UI 操作・永続化の結線のみ**を担当する。

## スコープ（やること）

| # | 内容 |
|---|---|
| 1 | file list 行の表示拡張（noise/risk チップ、pinned マーク、hidden 分離） |
| 2 | 決定的な並び順（pinned → risk → 通常 → noise グループ → hidden グループ） |
| 3 | filter（all/review-needed/risky/pinned/hidden。`f` キー循環 + URL クエリ反映） |
| 4 | 操作: `h`（hide トグル）、`P`（pin トグル）、行メニュー（hide/pin/noise 上書き） |
| 5 | `fileview.set` op（Issue K 所有）への POST 結線（楽観的更新・ロールバック・トースト） |
| 6 | sizeClass 別初期表示規則、ファイル数上限（2000 件 + 500 件ずつページング） |
| 7 | `state.js`/`render.js` への追加フィールド・関数 |

## スコープ外（やらないこと・他 Issue の所有物）

| 項目 | 所有 |
|---|---|
| noise/risk ラベルの判定ロジック・語彙定義（本書はラベル文字列を不透明値として扱う） | Issue J |
| file list の基本骨格・diff pane・キーボード基盤・`dom.el`/`attrAllowed` | Issue G |
| POST handler・op payload の正式スキーマ・`ReviewState` への適用ロジック | Issue K |
| review decision（approved 等）の決定操作 UI（`c` キー含む） | #5 |
| `FileMeta.NoiseLabels`/`RiskLabels` の capture 時永続化 | Issue D, J |
| Markdown export | #7 |

## 依存関係

- ブロック元: Issue J（`FileMeta` にラベルが載ること）、Issue G（`createState`/`createStore`/
  `selectFile`/`toggleExpand`/`render(state, root, actions)`/`attrAllowed`/`el`/`SESSION_ID_RE` の既存実装）、
  Issue K（`fileview.set` を受ける POST エンドポイント）。
- ブロック先: #5 は本 Issue が確立した並び順・グループ構造を壊さないこと。
- `fileview.set` の payload 形状は K の Op 構造に確定済み（§「`fileview.set` op」節参照）。

## 所有するファイル・パッケージ

新規ファイルは作らない。Issue G 所有ファイルへの追加のみ。

| ファイル | 追加内容 |
|---|---|
| `internal/viewer/static/js/state.js` | フィールド・mutation 関数の追加 |
| `internal/viewer/static/js/render.js` | file list 描画の切り出しと追加関数 |
| `internal/viewer/static/js/keyboard.js` | `f`/`h`/`P` ハンドラ |
| `internal/viewer/static/js/api.js` | `postFileView(id, path, patch)`（内部で K の `{kind:"fileview.set", path, ...patch}` フラット形状に組み立てて POST する） |
| `internal/viewer/static/js/fmt.js` | 表示文字列関数・`MSG` 追加 |
| `internal/viewer/static/js/main.js` | actions 追加、boot 時の URL クエリ読み取り |
| `internal/viewer/jstests/state.test.mjs` | 並び順・filter・mutation テスト追加 |
| `internal/viewer/jstests/fmt.test.mjs` | チップ省略・グループラベルのテスト追加 |

## 設計

### 前提データ（基準書 §3.2 再掲・変更しない）

`FileMeta{Path, OldPath, ChangeKind, Additions, Deletions, NoiseLabels[], RiskLabels[]}`、
`FileViewState{Hidden, Collapsed, Pinned, NoiseOverride}`。
`meta.review.fileView` は `map[string]FileViewState`（key=Path）として `GET /api/sessions/{id}` に含まれる。

noise ラベル語彙（Issue J 所有。固定順序の判定基準としてのみ参照し追加・変更しない）:
`lockfile`→`generated`→`vendored`→`minified`→`format-heavy`→`whitespace-only`→`large-file`→`binary`。
未知ラベルは末尾に登場順で追加する防御的実装にする。

### `fileview.set` op（Issue K 所有。K の Op 構造に確定済み）

Issue K の `reviewstate.Op` はフラットな JSON 構造（`{kind, path, ...}`）であり、`{op, path, patch}` の
入れ子形式ではない。本書は K の確定契約に合わせる（旧稿の入れ子 `patch` 形式は破棄した）。

```json
{ "kind": "fileview.set", "path": "src/main.go", "hidden": true }
```

- トップレベルキーは `kind`（`"fileview.set"` 固定）。
- `path` は `FileMeta.Path`（rename 後の新パス）と完全一致。
- `hidden`/`collapsed`/`pinned`/`noiseOverride` は `session.FileViewState` のフィールドと同名で
  トップレベルに置く（K の `Op` 構造体そのまま）。**1 リクエストにつき 1 フィールドのみ設定する**
  （複数フィールド同時送信は禁止。ロールバックを単純化するため。K の `Op` 自体は複数同時設定を
  許容する構造だが、本 Issue の UI 操作は常に単一フィールドの変更のみを送る運用規約とする）。
  `noiseOverride` の値は Issue J の 8 ラベルいずれか、`"none"`（ノイズ扱い完全解除）のいずれか。
  K は `noiseOverride` の語彙検証をしない（非空文字列であることのみ検証）ため、`""`（上書き解除）は
  K 側で `invalid-noise-override` エラーになる。上書き解除の専用 UI は持たない（未決事項1のまま）。
- ヘッダ: `X-Sentinel-Csrf: 1` 必須、`Content-Type: application/json`。
- 応答 body は信頼しない。成功時は送信したフィールドを楽観的状態の確定値として使う（確定。
  確定済み）。

collapse の永続化は「file 単位の初期折りたたみ」のみを指す。**「noise グループの折りたたみ」は別概念で
ローカル state のみに保持し `fileview.set` を送らない**。

### 画面構成と CSS クラス契約（Issue G 契約への追加分）

`nav.sidebar > ul.file-list` の中身の構築方法を置き換える（`li.file-row[data-file-index]` の単体構造は保つ）。

```text
ul.file-list
 ├ li.file-row[data-file-index="i"]                  pinned/risk/通常グループの行
 │   ├ span.pin-mark        pinned のみ描画。CSS content で📌相当（絵文字はJSソースに書かない）
 │   ├ span.file-path       fileTitle（rename は "old → new"）
 │   ├ span.badge-kind      1文字アイコン（下表）。title 属性にフル名称
 │   ├ span.file-counts > span.count-add "+n" / span.count-del "-n"
 │   ├ span.chips           noise/riskチップ（各最大2個+"+n"）
 │   └ button.row-menu-btn[aria-label="ファイル操作メニュー"]  "⋯"
 ├ li.group-header[data-group="noise:lockfile"] 等   1行、collapsed既定。クリックで開閉
 │   └ 展開時: li.file-row.in-group を直後に並べる
 └ li.group-header[data-group="hidden"]              既定collapsed
```

行メニュー: `div.row-menu.overlay[role="menu"]`（`.overlay` パターン流用）。`row-menu-btn` 直下に開き、
メニュー外クリックか `Esc` で閉じる。

changeKind アイコン（ASCII 1文字。絵文字不使用）:

| changeKind | added | modified | deleted | renamed | copied | binary | mode | submodule |
|---|---|---|---|---|---|---|---|---|
| 文字 | A | M | D | R | C | B | M | M |

`mode`/`submodule` は `modified` と同じ `M` を使い、`title` 属性で区別する。

pinned マーク: `span.pin-mark` の `textContent` は空のまま、`app.css` に
`.pin-mark::before { content: "\1F4CC"; }` を追加する（CSS 経由、JS 文字列に絵文字を持たない）。
pinned でなければ要素自体を生成しない。

チップ省略表記: noise/risk は独立に判定する。先頭2個を `span.chip.chip-noise`（または `chip-risk`）、
3個目以降があれば `span.chip.chip-noise.chip-more`（`textContent="+"+残り件数`、`title`に残り全ラベルを
カンマ区切り）を1個追加。noise チップ群の直後に risk チップ群を並べる（最大4チップ+2省略）。

hidden な行は `ul.file-list` の通常位置に出さず、hidden グループへ完全に移す。

### 並び順（決定的アルゴリズム）

`orderedFileList(meta, fileView, noiseGroupsOpen, hiddenGroupOpen)` を `state.js` の純粋関数として
1個追加し、render はこの出力を上から並べるだけにする（並び順ロジックを render.js に書かない）。

出力要素は `{kind:"file", index}` または `{kind:"group-header", group, count, open}`
（`group` は `"noise:<label>"` か `"hidden"`。`open===true` の直後だけ該当ファイル行が連続する）。

同順位内は必ず `path` の**コードポイント順**昇順で安定ソートする（`a.path<b.path` 比較。`localeCompare`
は環境依存のため禁止）。手順:

1. **除外**: `fileView.get(path)?.hidden===true` は 2〜4 から除外し hidden グループへ回す。
2. **pinned**（hidden でない）: 順序は `meta.files` 配列の出現順（=diff内順）をそのまま使う
   （`FileViewState` に pin 順序フィールドが無いための代替規則。MVP で確定済み。§将来拡張参照）。
3. **risk あり**（pinned でも hidden でもない、riskLabels 非空）: `path` 昇順。
4. **通常**（pinned/risk/noise/hidden いずれでもない）: `path` 昇順。
5. **noise グループ**（pinned/hidden/risk のいずれでもなく noiseLabels 非空。risk 判定が noise より
   優先されるため二重計上しない。複数 noise ラベルを持つファイルは固定順序表で最初に一致した
   グループにのみ所属）: グループ順は上記語彙順、空グループはヘッダを出さない。
   `noiseGroupsOpen.has(group)` の時だけ直後に `path` 昇順で展開。
6. **hidden グループ**: 手順1の全行を集約、1ヘッダ、`hiddenGroupOpen` の時だけ `path` 昇順で展開
   （内部で pinned/risk/noise の区別はしない）。

実装骨子（この構造をそのまま state.js に移植する。関数はこの完全形で書く）:

```js
export function orderedFileList(meta, fileView, noiseGroupsOpen, hiddenGroupOpen) {
  const NOISE_ORDER = ["lockfile","generated","vendored","minified",
                       "format-heavy","whitespace-only","large-file","binary"];
  const byPath = (a, b) => (a.path < b.path ? -1 : a.path > b.path ? 1 : 0);
  const vs = (f) => fileView.get(f.path) ?? {};
  const toFile = (x) => ({ kind: "file", index: x.index });
  const idx = (meta?.files ?? []).map((f, index) => ({ f, index }));

  const hidden = idx.filter((x) => vs(x.f).hidden === true);
  const visible = idx.filter((x) => vs(x.f).hidden !== true);
  const pinned = visible.filter((x) => vs(x.f).pinned === true);          // 出現順のまま(ソートしない)
  const rest = visible.filter((x) => vs(x.f).pinned !== true);
  const risky = rest.filter((x) => (x.f.riskLabels?.length ?? 0) > 0).sort((a,b)=>byPath(a.f,b.f));
  const noRisk = rest.filter((x) => (x.f.riskLabels?.length ?? 0) === 0);

  const noiseOf = (x) => {
    const labels = x.f.noiseLabels ?? [];
    if (labels.length === 0) return null;
    for (const g of NOISE_ORDER) if (labels.includes(g)) return g;
    return labels[0];                                    // 未知ラベルは先頭を採用
  };
  const groupKeys = [...NOISE_ORDER];
  for (const x of noRisk) { const g = noiseOf(x); if (g && !groupKeys.includes(g)) groupKeys.push(g); }
  const normal = noRisk.filter((x) => noiseOf(x) === null).sort((a,b)=>byPath(a.f,b.f));

  const out = [...pinned.map(toFile), ...risky.map(toFile), ...normal.map(toFile)];

  for (const g of groupKeys) {
    const members = noRisk.filter((x) => noiseOf(x) === g).sort((a,b)=>byPath(a.f,b.f));
    if (members.length === 0) continue;
    const open = noiseGroupsOpen.has(g);
    out.push({ kind: "group-header", group: "noise:" + g, count: members.length, open });
    if (open) for (const x of members) out.push({ kind: "file", index: x.index, inGroup: true });
  }
  if (hidden.length > 0) {
    out.push({ kind: "group-header", group: "hidden", count: hidden.length, open: hiddenGroupOpen });
    if (hiddenGroupOpen) {
      for (const x of [...hidden].sort((a,b)=>byPath(a.f,b.f))) out.push({ kind:"file", index:x.index, inGroup:true });
    }
  }
  return out;
}
```

### filter 仕様

`state.filter` は `"all"|"review-needed"|"risky"|"pinned"|"hidden"` のいずれか。循環順序（`f` キー）:
`all→review-needed→risky→pinned→hidden→all`。

判定関数（`orderedFileList` とは独立にテスト可能な述語として `state.js` に追加）:

```js
export function isReviewNeeded(f, fv, decisionState) {
  if (fv?.hidden === true) return false;
  const hasNoise = (f.noiseLabels?.length ?? 0) > 0 && fv?.noiseOverride !== "none";
  if (hasNoise) return false;
  return decisionState !== "approved" && decisionState !== "ignored";
}
export function isRisky(f, decisionState) {
  return (f.riskLabels?.length ?? 0) > 0 && decisionState !== "approved";
}
export function matchesFilter(filter, f, fv, decisionState) {
  switch (filter) {
    case "review-needed": return isReviewNeeded(f, fv, decisionState);
    case "risky": return isRisky(f, decisionState);
    case "pinned": return fv?.pinned === true;
    case "hidden": return fv?.hidden === true;
    default: return true;                    // "all" と不正値は許可（防御的）
  }
}
```

`decisionState` は Issue K の `FileDecision.State` に対応する読み取り専用の参照（書き込みは #5）。
未定義（Issue K 未実装や空 session）の場合は常に `undefined` とし、判定に影響させない（安全側）。

filter は `orderedFileList` の**後**に適用する。group の `count` は filter 前の絶対数を表示し続け、
filter 後 0 件になったグループは group-header ごと非表示にする（render.js 側の責務）。

URL クエリ: `?filter=<value>` を `history.replaceState`（pushState は使わない。Issue G の既定に整合）で
反映する。boot 時に `URLSearchParams` から読み、5値一致なら採用、不一致・未指定は `"all"`。

フィルタバー: 初期非表示（`filterBarOpen=false`）。`f` の初回押下または topbar の `button#btn-filter`
クリックで表示。一度開いたら `f` では閉じない（循環のみ。閉じる専用 UI は持たない、確定済み）。

### 操作仕様

| 操作 | 対象 | 効果 |
|---|---|---|
| `h` | 選択中ファイル | hide トグル。pinned とは独立（hidden な行は表示上 hidden グループに現れる） |
| `P`（Shift+p） | 選択中ファイル | pin トグル |
| `c` | — | このIssueでは使わない（#5 予約、バインドしない） |
| `⋯`（`row-menu-btn`） | クリック行 | メニュー展開 |

行メニュー項目（条件で出し分け。排他表示のペアは同時に出さない）:

| 文言 | 条件 | patch |
|---|---|---|
| 非表示にする / 表示に戻す | `hidden!==true` / `hidden===true` | `{hidden:true}` / `{hidden:false}` |
| ピン留めする / ピン留めを解除 | `pinned!==true` / `pinned===true` | `{pinned:true}` / `{pinned:false}` |
| ノイズ扱いを解除 | noiseLabels 非空 | `{noiseOverride:"none"}` |
| lockfile として扱う | noiseLabels 空 | `{noiseOverride:"lockfile"}` |

`noiseOverride` を `""`（上書き解除）へ戻す専用メニュー項目は持たない（未決事項1）。
`P` とメニューの pin 項目は同じ `togglePin(state, index)` action を呼ぶ（重複実装しない）。

キーガードは Issue G の既存規則（input/textarea/select/isContentEditable 中は無効、
`metaKey`/`ctrlKey`/`altKey` 併用は無効）を継承する。`shiftKey` は許可対象のため `P` は抵触しない。
行メニュー表示中の `Esc` は最優先で閉じる（Issue G の `escapeAction` 冒頭に1判定を追加）。

### 初期表示規則（sizeClass 別）

| sizeClass | noise グループ | 非noiseファイル | 追加表示 |
|---|---|---|---|
| normal | 全collapsed | 並び替え後の先頭ファイルのみ `expanded` に追加 | なし |
| warn | 全collapsed | 全collapsed（自動展開なし） | 情報バナー（Issue G の `banner-large` 再利用） |
| large | 全collapsed | 全collapsed | warn と同じバナー + 「構文ハイライトは無効です」注記行 |

hidden グループは sizeClass 非依存で常に既定collapsed。

ファイル数上限: `orderedFileList` 出力の**先頭2000要素**（group-header も1要素として数える）のみ render。
超過時は末尾に `li.list-more > button.btn.load-more-btn`（文言 `"さらに 500 件 表示（残り n 件）"`）を出し、
クリックごとに `visibleFileListLimit` を500加算する（初期値2000）。仮想化は行わない（スコープ外）。

### state.js への追加フィールド

| フィールド | 型 | 初期値 | 意味 |
|---|---|---|---|
| `fileView` | `Map<string,FileViewState>` | `new Map()` | `setMeta` 時に `review.fileView` から構築 |
| `filter` | `string` | `"all"` | 5値のいずれか |
| `filterBarOpen` | `boolean` | `false` | フィルタバー表示状態 |
| `noiseGroupsOpen` | `Set<string>` | `new Set()` | 開いている noise グループ名。**ローカルのみ・非永続** |
| `hiddenGroupOpen` | `boolean` | `false` | hidden グループ開閉。**ローカルのみ・非永続** |
| `visibleFileListLimit` | `number` | `2000` | render するリスト要素数上限 |
| `rowMenuOpenFor` | `number\|null` | `null` | 行メニュー対象の `meta.files` index |
| `pendingFileViewOps` | `Set<string>` | `new Set()` | 応答待ちの path 集合（多重送信防止） |
| `toast` | `{kind:"error",message}\|null` | `null` | エラートースト内容 |

### state.js への追加 mutation 関数

Issue G の既存規則（純粋関数・DOM禁止・notify しない）を踏襲する。

| 関数 | 効果 |
|---|---|
| `setFileView(state, map)` | Map でなければ空 Map に矯正して代入 |
| `applyFileViewPatch(state, path, patch)` | 該当 path のエントリを浅くマージ（無ければ新規） |
| `rollbackFileViewPatch(state, path, previous)` | `previous` で復元。`undefined` なら delete |
| `markPending`/`clearPending(state, path)` | `pendingFileViewOps` へ add/delete |
| `setFilter(state, value)` | 5値のいずれかなら代入、それ以外は `"all"` |
| `cycleFilterValue(current)` | state 非依存の純粋関数。次の値を返す |
| `openFilterBar(state)` | `filterBarOpen=true` |
| `toggleNoiseGroup(state, group)` / `toggleHiddenGroup(state)` | Set add/delete / boolean 反転 |
| `bumpVisibleLimit(state)` | `+=500` |
| `openRowMenu(state, index)` / `closeRowMenu(state)` | `rowMenuOpenFor` 設定 / `null` |
| `setToast(state, toast)` | 代入（`null` で消去） |
| `orderedFileList(...)` / `isReviewNeeded`/`isRisky`/`matchesFilter` | 上記節の純粋関数 |

`setMeta`（Issue G 所有）自体は変更しない。呼び出し側 main.js で `setMeta` 直後に
`setFileView(state, new Map(Object.entries(meta.review?.fileView ?? {})))` を追加で呼ぶ。
`noiseGroupsOpen`/`hiddenGroupOpen`/`filter`/`visibleFileListLimit` は session 切替時もリセットしない
（session 切替 UI 自体が Issue G スコープ外のため実害はないが将来のため規定する。未決事項2）。

### render.js への追加関数

既存 `render` 本体の file list 構築 1 行だけを `renderFileList` 呼び出しへ置換し、他の分岐
（error/screens/secretsBlocked 等）は変更しない。

| 関数 | 責務 |
|---|---|
| `renderFileList(state, actions)` | `ul.file-list` 全体。`orderedFileList`→limit切り詰め→`dom.el` で構築 |
| `renderFileRow(f, index, fv, decisionState, inGroup, selected)` | 1行（pin-mark/path/kind/counts/chips/menu-btn） |
| `renderChips(labels, cssClass)` | noise/risk 共通の省略表記ロジック |
| `renderGroupHeader(entry, actions)` | `[label] n files` + クリックで開閉トグル |
| `renderFilterBar(state, actions)` | `filterBarOpen===true` の時のみ topbar 直下に構築 |
| `renderRowMenu(state, actions)` | `rowMenuOpenFor!==null` の時のみ該当行付近に構築 |
| `renderToast(state, actions)` | `toast!==null` の時のみ画面下部に構築（`button.toast-dismiss` 付き） |

fmt.js 追加関数: `noiseGroupLabel(group)`（ラベル文字列をそのまま返す。日本語訳マッピングは持たない、
英語表示で確定済み）、`groupHeaderText(group,count)`→`"["+label+"] "+count+" files"`、
`hiddenHeaderText(count)`→`"hidden "+count+" files"`、`loadMoreText(n)`、
`filterLabel(value)`（all=すべて/review-needed=要確認/risky=リスクあり/pinned=ピン留め/hidden=非表示）、
`sizeClassBannerNote(sc)`（large のみ「構文ハイライトは無効です。」、他は空文字）。

### 処理フロー

`h`/`P`/行メニュー押下（共通8ステップ。main.js）:
1. 対象 `path` を `meta.files[selectedFile].path`（またはメニュー対象行）から取得。
2. `pendingFileViewOps` に含まれていれば無視（連打防止）。
3. `patch` を決定（`h`→hidden反転、`P`→pinned反転、メニュー→対応値）。
4. `previous=fileView.get(path)` を退避。
5. `applyFileViewPatch`→`markPending`→notify（楽観的更新を即反映）。
6. `postFileView(sessionId, path, patch)` 呼び出し。
7. 成功: `clearPending`→notify。
8. 失敗: `rollbackFileViewPatch`→`clearPending`→`setToast({kind:"error",message:MSG.fileViewSaveFailed})`→notify。

`f` 押下: `filterBarOpen` が false なら `openFilterBar`→`setFilter(cycleFilterValue(現在値))`→
`history.replaceState(null,"","?filter="+next)`（pathname は変更しない）→notify。

boot 時（Issue G の起動フロー手順8の直後）: `URLSearchParams` から `filter` を読み5値一致なら採用。
`filterBarOpen` は URL 由来では開かない（常に false から開始）。sizeClass 別初期 `expanded` は
`setMeta` 直後、`normal` の場合のみ並び替え後の先頭ファイルを追加する1行を足す。

### エラー処理

| 状況 | 検知 | 挙動 |
|---|---|---|
| `fileview.set` が401 | POST応答401 | 既存の `error.kind="auth"` 全画面遷移（file単位問題ではないため） |
| `fileview.set` が403/404/409/5xx | POST応答エラー | ロールバック + トースト `MSG.fileViewSaveFailed`（"変更を保存できませんでした。ページを再読み込みしてください。"） |
| `fileview.set` がネットワーク到達不能 | fetch例外 | 同上 |
| トースト表示中に新規操作 | 任意のhide/pin/override | 新トーストで上書き（キューイングしない） |
| トースト自動消去 | 表示から5000ms | `setToast(null)`→notify（main.js に `setTimeout` を1箇所のみ許可） |

`button.toast-dismiss` クリックでも即座に `setToast(null)` 可能。

### セキュリティ要件

| 要件 | 実装 |
|---|---|
| R8（XSS） | noise/risk/path/changeKind 文字列は `dom.el` の textContent 経由のみ。pin マークは CSS content 経由でJS文字列を通らない |
| R7（検証） | `path` はサーバ由来の `FileMeta.Path` をそのままPOST bodyへ載せるのみ。URL/セレクタ/data属性には使わない |
| CSRF | `postFileView` に `X-Sentinel-Csrf: 1` を必須付与（Issue F middleware 要求） |
| 非永続化の徹底 | `localStorage`/`sessionStorage`/`indexedDB` 不使用。ローカルのみの state はリロードで消えて良い仕様として明示 |
| R5（外部送信なし） | POST先は `/api/sessions/{id}/review` の same-origin 相対パスのみ |

## 実装手順

1. `state.js`: フィールド追加 + `orderedFileList`/`isReviewNeeded`/`isRisky`/`matchesFilter`/
   `cycleFilterValue` を追加 → `jstests/state.test.mjs` に並び順・filter テストを追加し全パス。
2. `state.js`: 残りの mutation 関数を追加 → 対応テスト追加。
3. `fmt.js`: グループ/フィルタ表示関数と `MSG.fileViewSaveFailed` を追加 → `jstests/fmt.test.mjs` 追加。
4. `api.js`: `postFileView(id, path, patch)` を追加（送信 body は K の `{kind:"fileview.set", path, ...patch}`
   フラット形状に組み立てる。`X-Sentinel-Csrf:1` 付き POST、`toApiError` 再利用）。
5. `render.js`: 追加関数群を実装し `render` 本体の file list 構築を `renderFileList` に置換。
   `app.css` にクラス契約（`.pin-mark::before`、`.chip-more`、`.group-header`、`.row-menu`、`.toast` 等）追加。
6. `keyboard.js`: `h`/`P`/`f` の分岐を既存 switch に追加（`P` は `e.key==="P" && e.shiftKey`）。
7. `main.js`: actions（`toggleHide`/`togglePin`/`setNoiseOverride`/`cycleFilter`/
   `toggleNoiseGroupOpen`/`toggleHiddenGroupOpen`/`bumpVisibleLimit`/`openRowMenuFor`/`closeRowMenu`/
   `dismissToast`）、POSTオーケストレーション、boot時のURLクエリ読み取りを追加。
8. 実データで手動確認: 1000ファイル diff（900がnoise）を用意し受け入れシナリオ5本+手動チェックリスト実施。
9. 検証コマンドを全て実行しDoDを満たすことを確認。

## テスト計画

### jstests（純粋ロジック）

| テスト名 | 入力 | 期待結果 |
|---|---|---|
| order/pinned_first | pinned2件（出現順B,A）+通常1件 | 出力順 B,A,通常（出現順維持） |
| order/risk_before_normal | risk1件(`z.go`)+通常1件(`a.go`) | risk(`z.go`)が先 |
| order/path_ascending | 通常3件(`c.go`,`a.go`,`b.go`) | `a,b,c`順 |
| order/noise_group_sequence | lockfile→binary→generated の投入順 | ヘッダ出現順は lockfile→generated→binary（語彙順） |
| order/noise_group_collapsed_default | noiseGroupsOpen空 | 各ヘッダ `open===false`、直後にファイル行なし |
| order/noise_group_expanded | 該当groupをOpenに追加 | `open===true`、`path`昇順で展開 |
| order/hidden_excluded_and_grouped | hidden1件（pinnedでもある） | pinnedに出現せずhiddenヘッダにのみ含まれる |
| order/hidden_group_default_collapsed | hiddenGroupOpen false | 直後にファイル行なし |
| order/risk_and_pin_together | pinned かつ riskLabels非空 | pinnedにのみ出現（二重計上なし） |
| order/unknown_noise_label | ラベル`"weird-label"`のみ | 既知8種の後、末尾に`noise:weird-label` |
| order/deterministic_rerun | 同一入力を3回実行 | 3回とも値として完全一致 |
| filter/review_needed_excludes_hidden/noise/approved/ignored | 各条件を単独付与 | 全て false |
| filter/review_needed_noise_override_none | noise非空+override="none" | true（他条件満たす場合） |
| filter/review_needed_includes_undefined_decision | decisionState undefined | true |
| filter/risky_requires_label_excludes_approved | riskLabels空 / riskLabels非空+approved | false / false |
| filter/risky_includes_non_approved | riskLabels非空+needs-change | true |
| filter/matches_all_variants_and_invalid | 5値+不正値`"bogus"` | 表どおり。不正値はtrue（all相当） |
| filter/cycle_order | `cycleFilterValue`を5回連続適用 | all→review-needed→risky→pinned→hidden→all |
| chips/omit_at_three_and_five | noiseLabels3件/5件 | チップ2個+"+1" / チップ2個+"+3" |
| chips/no_omit_at_two / empty | 2件 / 0件 | 省略なし / チップ0個 |
| state/applyFileViewPatch_merge | 既存`{pinned:true}`に`{hidden:true}`をpatch | `{pinned:true,hidden:true}`に統合 |
| state/rollbackFileViewPatch_with_and_without_previous | patch後rollback / previous=undefinedでrollback | 完全復元 / エントリ削除 |
| fmt/groupHeaderText/hiddenHeaderText/loadMoreText | 各代表値 | 期待文字列と完全一致 |

### 手動チェックリスト

| # | シナリオ | 期待 |
|---|---|---|
| 1 | hide→reload復元 | `h`でhide→再読み込みでも維持（fileViewから再構築） |
| 2 | pin順維持 | 異なる順で3件`P`→再読み込みでも出現順で安定表示 |
| 3 | noise上書き→ラベル変化 | 「ノイズ扱いを解除」でchipとグループ所属が即変化 |
| 4 | filter循環 | `f`5連打でバー表示+ラベルが すべて→要確認→リスクあり→ピン留め→非表示→すべて、URLも追従 |
| 5 | 大規模diff初期表示 | 1000ファイル(900がnoise)で約100件のみ初期表示、残りはcollapsedグループ |

## 受け入れシナリオ

| # | シナリオ | 期待結果 |
|---|---|---|
| 1 | 1000ファイルdiff（900がnode_modules/lockfileノイズ）を開く | 見るべき約100ファイルのみ初期リストに並び、900件はcollapsedグループに畳まれる |
| 2 | riskyファイル1件を含むdiff | riskチップ付きファイルがpinnedの直後・通常より前に表示される |
| 3 | ファイルをpinしてから再読み込み | pin状態が維持され、pinnedグループ先頭付近に表示され続ける |
| 4 | noiseファイルで「ノイズ扱いを解除」を実行 | 即座に通常領域へ移動（楽観的更新）。POST成功で再読み込み後も維持 |
| 5 | `f`を押して`hidden`filterまで循環 | 非表示にした900件のみ表示され、他は一覧から消える |

## 検証コマンド

```sh
node --test internal/viewer/jstests/

# DoD: fileview.set 経由以外の永続化経路を作らない（出力が空=exit code 1であること）
grep -rn "localStorage\|sessionStorage\|indexedDB" internal/viewer/static/js/

# DoD: 絵文字リテラルをJSソースに書かない（pinマークはCSS content経由）
grep -rnP "\x{1F4CC}" internal/viewer/static/js/

# DoD: CSRFヘッダの付与漏れがないか
grep -n "X-Sentinel-Csrf" internal/viewer/static/js/api.js

go build ./...
test -z "$(gofmt -l .)" && go vet ./... && go test -race -cover ./...
```

## 禁止事項

基準書 §5 の共通禁止事項を全て適用する。Issue固有の追加分:

| 禁止 | 代替 |
|---|---|
| hide/pin/collapse/filter状態をlocalStorage等へ保存 | `fileview.set` POST（collapseのみ）または非永続ローカルstate（filterはURLクエリで代替） |
| noise/risk判定ロジックをこのIssueのJSに書く | Issue Jが付与した `NoiseLabels`/`RiskLabels` を不透明値として使うのみ |
| `orderedFileList`の並び順をrender.jsにインラインで書く | state.jsの純粋関数として定義しjstestsで検証する |
| `patch`に複数キーを同時POSTする | 1操作1patchキーに限定する |
| pinマークに絵文字リテラルをJS文字列として埋め込む | CSS `content` プロパティ経由 |
| `c`キーをこのIssueでreview decisionに割り当てる | #5のため未バインドのまま予約 |
| review decisionの書き込みUIをこのIssueに含める | 読み取りのみ（filter判定の入力として使うだけ） |
| POST応答の`FileViewState`を信頼してstateを上書きする | 送信した`patch`を確定値として使う |

## 確定事項（旧・未決事項。人間承認済み）

1. **`fileview.set` の payload 形状**（確定）: K の Op 構造（フラット `{kind, path, hidden?, collapsed?,
   pinned?, noiseOverride?}`）に一致させた。§「`fileview.set` op」節を参照。
2. **pin 順は MVP では `meta.files` 出現順で確定**: `orderedFileList` の pinned セクションは出現順を
   維持する現行案（A）のまま確定した。`FileViewState.PinnedAt` 追加案は将来拡張（スコープ外）へ
   移動する。基準書 §3.2 の変更は行わない。
3. **noise グループラベルは英語表示で確定**: `noiseGroupLabel` は語彙文字列をそのまま返す（日本語
   マッピング表は持たない）。フィルタバーを閉じる UI は「なし（`f` 循環と `?` ヘルプのみ）」で確定した
   （filter ボタン再クリックでのトグルは追加しない）。

## 未決事項

| # | 事項 | 選択肢 | 推奨 |
|---|---|---|---|
| 1 | `noiseOverride`を`""`へ戻す専用UIが無い | A: 現行案（逆方向上書きのみで代替） / B: 「上書きを取り消す」項目を追加 | A（指示の固定選択肢例に無いため現行確定） |
| 2 | session切替時に一部stateをリセットしない規定が、Issue Gスコープ外のsession切替UI前提で実害不明 | A: 現行案のまま（将来の手戻り防止） / B: 規定を削除 | A |

## 将来拡張（スコープ外）

- `FileViewState.PinnedAt`（pin 順序の明示フィールド）を基準書 §3.2 へ追加する案。要件の語感とは
  齟齬があるが、基準書変更は人間承認が必須であり MVP のスコープには含めない。

## 参考

- 要件: `docs/requirements/product-requirements-ja.md` §4.1（hide/collapse/pin/filter、高度操作は隠す原則）、
  §6.3（noise/risk要件）、§7（MVP範囲）
- 基準書: §3.2（`FileMeta`/`FileViewState`/`ReviewState`）、§4.6（POST契約・CSRF）、§5（R5/R7/R8）、
  §8（Issueツリー、`#4追記`行）
- 関連Issue草稿: Issue G（`state.js`/`render.js`/`keyboard.js`/`fmt.js`/`api.js` の既存契約全般）、
  Issue F（POST middlewareのCSRF/Origin検証）
- プレースホルダ: `#13`（noise/risk判定エンジン）、`#17`（review state永続化API）
