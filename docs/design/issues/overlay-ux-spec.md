## 背景

SentinelのMVP価値は、差分表示機能そのものではなく、Codex作業中に一瞬で開き、大きく見て、Escで閉じられるUI/UXにある。

## スコープ

- `/sentinel` の起動導線を定義する
- `sentinel diff` で現在のworkspace / worktreeのdiffを取得して一時overlayで表示する
- file単位に集約されたdiff listを表示する
- overlayは広い領域を使い、diff/reviewを主役にする
- `Esc` で閉じる
- 未保存コメントなど閉じる前に保護すべき状態がある場合のみ確認する

## UX要件

- 起動から初期表示まで体感1秒以内を目指す
- mouseなしで主要操作が完結する
- `j/k` で移動、`Enter` で展開、`f` でfilter、`p` でpin、`Esc` でcloseを基本候補にする
- 高度操作は隠し、初期表示は単純にする

## 完了条件

- サンプルdiffで一時overlayを表示できる
- `Esc` で確実に閉じられる
- file単位で展開/折りたたみできる
- 操作後に元の作業文脈を邪魔しない

Parent: #1

---

# Issue #2 追記: `/sentinel` 一時 diff/review overlay UX 仕様

- 本追記は Issue #2（umbrella）の本文に追記する。実装は子 Issue F/G/H/I へ委譲する。
- 準拠: Sentinel 共通アーキテクチャ基準書 v1.0（以下「基準書」）。矛盾する記述はなく、
  未確定点はすべて「未決事項」に列挙する。
- 対応する要件: `docs/requirements/product-requirements-ja.md` §4.1（Codex App 向け `/sentinel` 体験）、
  §4.2（MVP と最終形の分離）。
- 本書はキーボード割り当ての**正本**を兼ねる（§2）。他の子 Issue 設計書とキー割り当てが
  食い違う場合は本書を正とする。

## 背景 / 目的

要件 §4.1 は、Sentinel の Codex App 向け入口を「composer から `/sentinel` と打つだけで一時
diff/review overlay が開き、確認後すぐ元の thread へ戻れる」体験と定義する。この体験の価値は
差分表示機能そのものではなく、**確認に入るまでの操作コストと、確認後に元の作業へ戻るコストを
極限まで下げる UI/UX** にある（要件 §4.1 冒頭）。

Issue #2 はこの overlay 体験の umbrella であり、実際の実装は Issue F（server）、G（frontend
MVP）、H（highlight）、I（launcher）に分割済みである（基準書 §8）。本追記は、これら子 Issue が
個別に設計する前に確定しておくべき**横断的な UX 契約**（起動シーケンス、キーマップ全体、時間
予算、Esc の意味、初期表示の単純性、未保存コメントガード、受け入れシナリオ）をこの Issue に
集約し、子 Issue 設計書がこの契約に従うことを保証する。

## スコープ（やること）

| # | 内容 |
|---|---|
| 1 | overlay 体験の全体シーケンス（起動〜表示〜復帰）を確定する |
| 2 | 全キー割り当ての正本表（現在実装分 + 将来 Issue のプレースホルダ）を確定する |
| 3 | 起動時間バジェット（体感 1 秒以内）を区間ごとに配分する |
| 4 | `Esc` の意味論を状態遷移として確定する |
| 5 | 初期表示に出してよい要素・出してはいけない要素を確定する |
| 6 | 未保存コメントガードの発火条件と文言方針を確定する（実装は将来 Issue） |
| 7 | 手動受け入れシナリオ 5 本を確定する |
| 8 | 子 Issue への分担表を提示する |

## スコープ外（やらないこと・他 Issue の所有物）

| 項目 | 所有 |
|---|---|
| HTTP server、認証、CSP、API 実装 | Issue F |
| frontend の DOM/state/render/keyboard 実装コード | Issue G（本書のキーマップ・Esc 意味論に**従う**） |
| syntax highlight、word-level 強調の実装 | Issue H |
| `/sentinel` プロンプト本文、`sentinel integrate codex` | Issue I（本書の起動シーケンス・時間バジェットに**従う**） |
| filter / hide / pin / collapse 永続化の実装 | #4（本書のキー予約に**従う**） |
| inline comment / review decision / composer 実装 | Issue K / #5（本書の未保存コメントガード方針に**従う**） |
| noise / risk ラベルの判定ロジック | Issue J |
| Markdown export | #7 |
| noise / risk・filter・hide・pin の UI 挙動の詳細仕様 | #4 追記 Issue |
| review decision・inline comment の UI 挙動の詳細仕様 | #5 追記 Issue |

## 依存関係

本追記自体はコードを持たないため技術的な依存はないが、内容としては以下を前提にする。

| 前提 | 出典 |
|---|---|
| 認証フロー（`/auth?token=` → Cookie） | 基準書 ADR-8、§4.6 |
| API 契約（`/api/sessions*`）と応答形式 | 基準書 §4.6 |
| `Esc` の 3 段階遷移（help → raw → close）と `window.close()` + 150ms fallback | Issue G 設計書（既存ドラフト）と整合させ、本書 §4 で正本化する |
| `sentinel diff --open --json` の起動と JSON 契約（`sessionId`/`sizeClass`/`captureMs` 等） | Issue I 設計書（既存ドラフト）と整合させ、本書 §1・§3 で正本化する |
| sizeClass 別の初期折りたたみ（R10） | 基準書 §5 R10、§4.4 `perf.Classify` |
| 未保存コメントの永続化構造 | 基準書 §3.2 `ReviewState.Comments`（Issue K 所有）。本書は UI 上の確認ダイアログ方針のみを扱う |

子 Issue 側の到達点: 本追記は Issue G・I の既存設計書と**矛盾しない**ことを確認済みである
（§1・§2・§4 内の対比コメント参照）。今後 G・I が改訂される場合は本書との整合を維持すること。

## 所有するファイル・パッケージ

本追記はドキュメントのみであり、コード・パッケージを所有しない。Issue #2 本文（この GitHub
Issue 自体）が成果物である。

## 設計

### 1. overlay 体験の全体シーケンス

起動から復帰までを 1 本のシーケンスとして確定する。矢印はテキストで表現する。

```text
[Codex App composer]
      | ユーザーが `/sentinel` と入力（Issue I の custom prompt）
      v
[Codex agent]
      | シェルで `sentinel diff --open --json` を実行
      | 標準出力から sessionId / files / additions / deletions / sizeClass /
      |   secretsBlocked / secretFindings / captureMs を読む（URL は読むが thread へは出力しない）
      v
[sentinel diff コマンド（Issue D 所有・本書はここを消費するだけ）]
      | 1. diff を capture（perf.Classify → secrets.ScanPatch → session.Save）
      | 2. --open のため viewer listener を起動（Issue F）
      | 3. OS 標準の open/xdg-open でブラウザへ
      |      `http://127.0.0.1:<port>/auth?token=<one-time-token>` を渡す
      v
[ブラウザ]
      | GET /auth?token=... （token を constant-time 照合）
      | -> Set-Cookie: sentinel_auth=<token>; HttpOnly; SameSite=Strict
      | -> 303 で `/` （または `--session <id>` 指定時は `/s/<id>`）へ
      v
[Viewer overlay 表示（Issue G）]
      | 上部 session 情報バー + 左ファイルリスト + 右 diff pane（先頭ファイルのみ展開）
      | ユーザーが `j`/`k`/`Enter`/`o`/`n`/`p`/`r`/`?` などキーボードのみで確認する
      v
[確認完了]
      | `Esc` を押す（または Cmd+W / Ctrl+W でタブを閉じる）
      v
[Codex App の元の thread へ戻る]
      | overlay を開いた Codex agent 呼び出しは既に完了しており、
      | 新たな agent 実行は発生しない（ブラウザタブを閉じるだけの操作）
```

補足:

- `/sentinel` から `sentinel diff --open --json` の実行までは Codex agent 内で完結する
  ワンショットのコマンド実行である。overlay を開いた後、Codex agent 側は追加の作業をしない
  （要件 §4.1 の「思考の流れを切らずに戻る」を、agent 実行を止めたまま長時間待たせない設計で
  実現する）。
- token 付き URL は Codex agent の標準出力・stderr 経由で一度だけ扱われ、thread 本文へは
  出力しない（Issue I 設計書のプロンプト本文で確定済み: `Do not print the viewer URL`）。
- deep link `/s/<id>` での再訪（S3 シナリオ、§7）は、この起動シーケンスの `/auth` を経由済みで
  Cookie が残っている前提の別経路であり、`sentinel diff --session <id> --open` または直接 URL
  貼り付けから始まる。

### 2. キーボードマスターマップ（正本）

全キー割り当てを一箇所に集約する。**キー衝突の裁定はこの表を正とする。** 子 Issue（G、#4、
#5）はここに列挙されたキーのみを使用し、新規キーを追加する場合は本 Issue へのコメントで
この表を更新してから実装すること。

| キー | コンテキスト | 動作 | 状態 | 所有 Issue |
|---|---|---|---|---|
| `?` | グローバル | ヘルプオーバーレイのトグル | 実装済み | G |
| `Esc` | グローバル | 文脈依存（優先順位は §4 参照: help を閉じる → raw を閉じる → close） | 実装済み | G |
| `r` | グローバル | raw 表示のトグル | 実装済み | G |
| `j` | ファイルリスト | 次のファイルを選択 | 実装済み | G |
| `k` | ファイルリスト | 前のファイルを選択 | 実装済み | G |
| `Enter` | ファイルリスト | 選択ファイルの展開トグル | 実装済み | G |
| `o` | ファイルリスト | 選択ファイルの展開トグル（`Enter` の別名） | 実装済み | G |
| `n` | ファイルリスト／diff pane | 次の hunk header へスクロール | 実装済み | G |
| `p` | ファイルリスト／diff pane | 前の hunk header へスクロール | 実装済み | G |
| `f` | ファイルリスト | filter バーの表示切替 | 将来（#4） | #4 |
| `h` | ファイルリスト | 選択ファイルの hide トグル | 将来（#4） | #4 |
| `P`（大文字） | ファイルリスト | 選択ファイルの pin トグル | 将来（#4） | #4 |
| `c` | diff pane | 選択行/hunk へコメント作成（composer を開く） | 将来（#5） | #5 |
| `a` | diff pane | 選択ファイルを `approved` に設定 | 将来（#5） | #5 |
| `x` | diff pane | 選択ファイルを `needs-change` に設定 | 将来（#5） | #5 |
| `q` | diff pane | 選択ファイルを `question` に設定 | 将来（#5） | #5 |
| `i` | diff pane | 選択ファイルを `ignored` に設定 | 将来（#5） | #5 |

規則:

1. **`p` と `P` は別キーとして扱う。** 小文字 `p` は既に「前の hunk へ移動」として実装済み
   （Issue G）であるため、pin 操作は大文字 `P`（Shift+p）に割り当てる。要件 §4.1 の刺さる
   条件表にある `p` の記述は「hunk 移動」を指すものとし、pin は本書で新たに `P` へ割り当てる
   （経緯は「確定済み事項」節の `p` キーの割り当てを参照。人間承認済み・A案）。
2. **`input`・`textarea`・`select`・`isContentEditable` な要素にフォーカスが当たっている間は
   グローバルキーを含め全キー無効。** これは Issue G が既に実装済みの規則であり、`c`
   （コメント作成、#5）で composer を開いた後の文字入力中も同様に適用される。
3. `metaKey` / `ctrlKey` / `altKey` を伴う組み合わせでは表のキーは発火しない（`?` の Shift 修飾は
   例外として許可。`Shift+p` = `P` も同様に許可）。
4. help オーバーレイ表示中は `Esc` と `?` 以外のキーは無視する（Issue G 実装済み規則を維持）。
5. `f`・`h`・`P` は #4 が実装するまでは何も起きない（keydown ハンドラに登録されていないため
   ブラウザ既定動作もない）。`c`・`a`・`x`・`q`・`i` も #5 実装までは同様に無反応とする。
6. 将来 Issue が新しいキーを追加する際、既存キーとの衝突が疑われる場合は実装前に本 Issue へ
   コメントし、この表を更新してから着手すること。

### 3. 起動時間バジェット

要件 §4.1「起動が速い（`/sentinel` 実行から初期表示まで体感 1 秒以内を目指す）」を、区間ごとの
目標値へ分解する。

| 区間 | 目標 | 所有 | 計測手段 |
|---|---|---|---|
| capture（`git diff` 実行 〜 `session.Save` 完了） | ≤300ms（sizeClass=normal の通常サイズリポジトリ） | Issue D | `sentinel diff --json` 応答の `captureMs` フィールド（Issue I が Issue D へ追記依頼済み） |
| viewer listener ready（`--open` 時のポート bind 完了まで） | ≤200ms | Issue F | 手動計測（時刻ログ） |
| first paint（ブラウザが `/auth` を経由して最初の diff 画面を描画し終えるまで） | ≤500ms | Issue F・G | 手動計測（ブラウザ DevTools Performance または目視） |
| 合計目標（`/sentinel` 実行 〜 初期表示完了） | ≤1s | 横断 | 上記 3 区間の合算 + OS のブラウザ起動時間（OS 任せ、目標値を置かない） |

設計上の根拠: 基準書 ADR-7（表示モデルは永続化せず raw.patch から再計算）と §4.6（diff API は
file 単位の遅延パース）により、初期表示は session 一覧メタ（`session.Summary` / `FileMeta`）
のみで描画でき、hunk/line 解析は `GET /api/sessions/{id}/diff?file=<idx>` 要求時まで発生しない
ため first paint は patch サイズに比例しない。**sizeClass=`warn`/`large` のとき、first paint を
守るため初期表示は全ファイル collapse とする**（基準書 §5 R10。Issue G の `setMeta` mutation で
`sizeClass` が `normal` 以外なら `expanded` を空集合にする規則と一致）。ブラウザプロセス起動
自体（OS のアプリ起動時間）は制御外のため合計目標には含めるが、区間別の個別目標は置かない。

### 4. Esc セマンティクス

`Esc` は状態に応じて 4 段階の優先順位で解決する。**上から順に該当する条件を確認し、最初に
該当したものだけを実行する。**

| 優先順位 | 条件 | 動作 |
|---|---|---|
| 1 | help オーバーレイが開いている | help を閉じる（overlay 自体は開いたまま） |
| 2 | raw view が表示されている（help は閉じている） | raw view を閉じ、diff pane 表示へ戻る |
| 3 | コメント下書き（composer）が非空（将来 #5。help・raw のいずれも表示していない） | 破棄確認ダイアログを表示する（下記参照） |
| 4 | 上記いずれにも該当しない | `window.close()` を試行し、150ms 後にまだ閉じていなければ「Cmd+W（Ctrl+W）で戻る」案内を表示する |

優先順位 1・2・4 は Issue G の既存設計書で実装済みの `escapeAction` にそのまま対応する
（`helpOpen` → `rawView` → `window.close()` + 150ms fallback の 3 分岐）。優先順位 3 は
composer が実装される Issue #5 の時点で `escapeAction` へ挿入される新しい分岐であり、本書は
その挿入位置（raw view のチェックと close 試行の間）と発火条件（composer 本文が空文字列
でない）をここで確定する。

優先順位 4 の詳細（Issue G 実装済み。本書で再確認・正本化する）:

```text
window.close() を呼ぶ
  → タブがスクリプトから開かれたものであれば閉じる（Codex agent 経由で開いた overlay は通常この経路）
  → 150ms 待っても閉じていない場合（ブラウザがスクリプトによる close を許可しない場合）
     → 画面中央にオーバーレイで案内を表示する:
        「確認完了 — Cmd+W（Ctrl+W）でタブを閉じて元の作業へ」
     → 閉じるボタン付き。再度 Esc を押すとこの案内自体は消える
```

優先順位 3 の詳細（将来 #5 実装。本書は方針のみを確定し、実装は #5 に委譲する）:

- 発火条件: composer の入力欄（textarea）が空文字列でない状態で `Esc` を押した場合。
- 表示: 確認ダイアログ（`confirm` 相当。実装方式は未決事項 3）。文言方針は「未保存のコメント
  があります。破棄して閉じますか？」のような、破棄操作であることが一読でわかる内容にする。
- 確認で「破棄する」を選んだ場合のみ、優先順位 4 の close フローへ進む。「キャンセル」を
  選んだ場合は composer にフォーカスを戻し、`Esc` の処理はここで終了する。

「閉じるのが確実」という要件（要件 §4.1 刺さる条件表: 「`Esc` で閉じる。未保存コメントがある
場合だけ確認を出す」）は、この 4 段階の優先順位表と `window.close()` + 150ms fallback の
組み合わせによって充足される。すなわち、通常時（help・raw・未保存コメントのいずれもない
最も多いケース）は 1 回の `Esc` で必ず「閉じる、または閉じられない理由付きの案内」のいずれかに
到達し、無反応で終わることがない。

### 5. 初期表示の単純性規則

要件 §4.1 刺さる条件表「高度操作は隠す（file hide、collapse、filter、pin は可能だが、初期画面は
単純にする）」を、画面要素の allowlist として確定する。

初期表示（overlay を開いた直後、キー操作前）に含めてよい要素は次の 4 種のみとする。

| # | 要素 | 内容 |
|---|---|---|
| 1 | session 情報バー | branch / scope（uncommitted 等） / 統計（ファイル数・追加行・削除行） / sizeClass バッジ（normal 時は非表示） / legacy バッジ（該当時のみ） |
| 2 | ファイルリスト | 変更ファイルの一覧。各行にパス・変更種別・追加削除数・ノイズ/リスクのラベル（表示のみ。折りたたみ操作の起点にはなるが、初期状態では非表示 UI を出さない） |
| 3 | 先頭ファイルの diff | sizeClass=normal のときのみ、リスト先頭（配列インデックス 0）のファイルを自動展開して表示する。sizeClass が warn/large のときは全 collapse とし、diff pane には「大きな diff のため全ファイルを折りたたんでいます」のバナー文言のみを出す（§3 の設計根拠と同一） |
| 4 | ヘルプ導線 | `?` キーで開けることを示す最小限のヒント（例: topbar のヘルプボタン）。ヘルプの中身自体は初期状態では非表示 |

初期表示に**含めてはならない**要素:

| 要素 | 開示条件 |
|---|---|
| filter バー | `f` キー（将来 #4） |
| noise 制御（一括非表示・ラベル別フィルタ等） | `f` キー（将来 #4）、または `?` ヘルプ内の説明のみ |
| review 機能（comment composer、approve/needs-change 等のボタン列） | `c`/`a`/`x`/`q`/`i` キー操作（将来 #5） |
| pin 済みファイルの特別な並び替え | `P` キー操作（将来 #4） |
| 全キー一覧・詳細な操作説明 | `?` キー（ヘルプオーバーレイ） |

この規則は Issue G の `render.js` 分岐（通常時は topbar + banner + layout のみを構築し、
`rawView` / `helpOpen` はオーバーレイとしてのみ重ねる）と一致しており、G 側の実装がこの
allowlist を破らないことを本書が保証する。

### 6. 未保存コメントガード

**実装は Issue K（永続化）および #5（composer UI）が所有する。本書はガードの発火仕様の
正本として、実装前に確定しておくべき挙動を定義する。**

| トリガー | 条件 | 動作 |
|---|---|---|
| `beforeunload`（ブラウザタブを直接閉じる・リロードする・URL 遷移する） | composer の下書き本文が非空 | ブラウザ標準の離脱確認ダイアログを出す（`event.preventDefault()` + `event.returnValue = ""` のイベント登録のみ。カスタム文言はブラウザ側が上書きするため指定しない） |
| `Esc` キー押下 | composer の下書き本文が非空（§4 優先順位 3 と同一条件） | §4 に定義したアプリ内確認ダイアログを出す |

規則:

- 「非空」の判定は composer のテキスト内容が空文字列でないことのみを基準とし、空白文字のみの
  入力を「空」とみなすかどうかは #5 の実装判断とする（未決事項 4）。
- `beforeunload` と `Esc` は独立したイベント経路であり、両方に同じ発火条件（下書き非空）を
  適用するが、確認 UI の見た目はそれぞれ異なる（前者はブラウザ標準、後者はアプリ内モーダル）。
- 下書きが保存済み（送信済み）コメントになった時点でガード対象から外れる。下書き中の未送信
  テキストのみがガード対象である。
- このガードは「未保存コメントがあるときだけ確認を出す」という要件 §4.1 の文言をそのまま
  実装する。下書きがない通常のケース（S1・S5 シナリオ）では確認なしで即座に閉じる／遷移できる
  ことが前提であり、確認ダイアログを毎回出す設計は不可とする。

### 7. 受け入れシナリオ（手動検証スクリプト）

以下 5 本は、子 Issue の実装が揃った時点（少なくとも F・G・I）で手動実行する受け入れ
シナリオである。番号付き手順と期待結果を固定する。

#### S1. 通常 diff を開いて Esc で戻る

| # | 手順 | 期待結果 |
|---|---|---|
| 1 | 作業ツリーに小規模な uncommitted 変更（数ファイル程度）を用意する | — |
| 2 | Codex composer で `/sentinel` を実行する | ブラウザが自動で開き、`/auth?token=...` を経由して overlay が表示される |
| 3 | 表示を確認する | session 情報バーに branch・統計・sizeClass（normal のため非表示）が出る。ファイルリストが全件表示される。先頭ファイルの diff が自動展開されている |
| 4 | `Esc` を押す | タブが閉じる（またはブラウザ制約で閉じない場合、150ms 後に「Cmd+W（Ctrl+W）で戻る」案内が出る） |
| 5 | Codex thread を確認する | thread は overlay 起動前の状態のまま維持されており、diff 内容・secret 値・token 付き URL が thread 本文に出力されていない |

#### S2. large diff（warn 閾値超）で初期 collapse と banner

| # | 手順 | 期待結果 |
|---|---|---|
| 1 | 基準書 §4.4 の `WarnBytes`（1 MiB）または `WarnFiles`（100 ファイル）を超える変更を用意する | — |
| 2 | `sentinel diff --open` を実行する（または `/sentinel`） | overlay が開く |
| 3 | 初期表示を確認する | 全ファイルが折りたたまれた状態（diff pane が展開されていない）。「大きな diff のため全ファイルを折りたたんでいます」のバナーが表示される |
| 4 | topbar の sizeClass バッジを確認する | `warn` または `large` を示すバッジが表示される（`Classify` の結果に応じる） |
| 5 | `Enter` または `o` で任意の 1 ファイルを展開する | そのファイルのみ diff が fetch・表示される。他のファイルは折りたたまれたまま |
| 6 | 起動から初期表示までの体感時間を確認する | §3 の合計目標（≤1s）内に収まる（sizeClass が warn/large でも全 collapse のため first paint は保たれる） |

#### S3. deep link `/s/<id>` 再訪（cookie 済み）

| # | 手順 | 期待結果 |
|---|---|---|
| 1 | S1 の手順で一度 overlay を開き、`/auth` を経由して Cookie（`sentinel_auth`）を取得済みの状態にする | — |
| 2 | overlay を閉じた後、同じブラウザプロファイルで直接 `http://127.0.0.1:<port>/s/<session-id>` を開く（token パラメータなし） | `/auth` を経由せず、既存 Cookie のみで直接 session が表示される |
| 3 | 表示内容を確認する | S1 の手順 3 と同一の内容が再現される |
| 4 | Cookie を削除した状態（別ブラウザ・シークレットウィンドウ等）で同じ URL を開く | 401（認証エラー）となり、Issue G が定義する認証案内画面が表示される（`sentinel diff --open` の再実行を促す文言） |

#### S4. secret-blocked session の案内表示

| # | 手順 | 期待結果 |
|---|---|---|
| 1 | 基準書 §4.4 の secret ルール表に該当する文字列（例: ダミーの `AKIA` 形式の文字列）を含む変更を用意する | — |
| 2 | `sentinel diff --open` を実行する（`--allow-secrets` は付けない） | CLI 側は exit code 3 で終了する（基準書 §1）。それでも session 自体は保存され、viewer は起動する（診断のため喪失させない、基準書 §4.4） |
| 3 | ブラウザで overlay を確認する | diff 内容・raw 表示のいずれも表示されず、「シークレット検出により diff 表示がブロックされています」の専用画面が出る |
| 4 | 専用画面の内容を確認する | 検出ルール一覧（`ruleId`/`path`/`line`/`masked`）が表示される。生の secret 値は一切表示されない（`masked` のみ）。`--allow-secrets` での再実行手順が案内される |
| 5 | この画面でのキー操作を確認する | `j`/`k`（ファイル一覧移動）と `?`（ヘルプ）のみ有効。`r`/`Enter`/`o` は無反応（no-op） |

#### S5. キーボードのみで file → hunk → raw → close 完結

| # | 手順 | 期待結果 |
|---|---|---|
| 1 | S1 と同様に overlay を開く（マウス・トラックパッドには一切触れない） | — |
| 2 | `j` を複数回押す | 選択ファイルが順に下へ移動し、選択行がハイライトされ、リスト外にあれば自動スクロールで追従する |
| 3 | `k` を複数回押す | 選択ファイルが順に上へ移動する。先頭で止まる（範囲外へは進まない） |
| 4 | `Enter` を押す | 選択中ファイルの diff が展開される（未取得なら初回のみ fetch） |
| 5 | `n` を複数回押す | diff pane 内で次の hunk header へ順にスクロールする |
| 6 | `p` を複数回押す | 前の hunk header へ順に戻る |
| 7 | `r` を押す | raw view（`raw.patch` の全文）が表示される |
| 8 | `Esc` を押す | raw view が閉じ、diff pane 表示へ戻る（§4 優先順位 2） |
| 9 | `Esc` をもう一度押す | overlay が閉じる（または close-fallback 案内が出る、§4 優先順位 4） |
| 10 | 手順 2〜9 の全工程を通してマウス操作が一切不要だったことを確認する | 要件 §4.1「キーボード完結」を満たす |

### 8. 子 Issue への分担表

Issue #2 umbrella の実装は以下の子 Issue へ委譲する（基準書 §8 と一致）。本節はテンプレート
§9 の「実装手順」に代わる分担表である。

| プレースホルダ | Issue タイトル | 担当領域 | 本書との対応節 |
|---|---|---|---|
| `#15` | Viewer: localhost-only HTTP server and session API | `/auth` 認証フロー、API エンドポイント、CSP・セキュリティヘッダ、listener 起動 | §1（Viewer server 区間）、§3（listener ready ≤200ms） |
| `#16` | Viewer: frontend MVP (file list, diff pane, keyboard navigation) | file list・diff pane の DOM/state/render、`j`/`k`/`Enter`/`o`/`n`/`p`/`r`/`?`/`Esc` の実装、初期表示の allowlist 遵守 | §2（実装済みキー）、§4（優先順位 1・2・4）、§5、S1・S2・S3・S5 |
| `#18` | Viewer: syntax highlighting and word-level diff emphasis | syntax highlight、`parts` フィールドの word-level 強調描画 | first paint 予算（§3）を悪化させないこと |
| `#19` | UX: /sentinel launcher and Codex integration flow | `/sentinel` custom prompt、`sentinel integrate codex`、`sentinel diff --open --json` の JSON 契約（`captureMs` 含む） | §1（Codex App 〜 sentinel diff 区間）、§3（capture 区間）、S1 手順 2 |

将来 Issue（本書の規定を先取りして参照するが、umbrella #2 の子ではない別 Issue）:

| Issue | 担当領域 | 本書との対応節 |
|---|---|---|
| #4 | triage UI（filter/hide/pin + 永続化） | §2（`f`/`h`/`P`）、§5（初期非表示要素の開示 UI） |
| #5 | review workspace UI | §2（`c`/`a`/`x`/`q`/`i`）、§4（優先順位 3）、§6（アプリ内モーダル実装） |
| Issue K | review state model and persistence API | §6（`ReviewState.Comments` 永続化、#5 が消費する POST API） |

## テスト計画（シナリオ検証）

本追記はコードを持たないため、自動テストの対象はない。検証は §7 の受け入れシナリオ 5 本
（S1〜S5）を、依存する子 Issue（少なくとも F・G・I。S4 は Issue E の secret 検出も必要）の
実装が揃った時点で手動実行することとする。

| シナリオ | 検証する Issue の組み合わせ | 前提となる子 Issue の完了 |
|---|---|---|
| S1 | 起動シーケンス全体 | F, G, I |
| S2 | sizeClass 連動の初期表示 | F, G（Issue D の `perf.Classify` 呼び出しも前提） |
| S3 | Cookie 認証・deep link | F, G |
| S4 | secret gate | F, G（Issue E の `secrets.ScanPatch` も前提） |
| S5 | キーボード完結性 | F, G |

各シナリオが失敗した場合は、該当する子 Issue の設計書またはコードが本書の契約
（§1〜§6）と乖離していることを意味する。乖離が発見された場合は、本書側の規定が誤っている
のか、実装側が規定から逸脱しているのかを子 Issue 側で切り分け、必要なら「基準書からの逸脱」
に準じた手続き（人間承認）で本書を改訂する。

## 受け入れ基準（Definition of Done）

- [ ] §1〜§8 の全節が、Issue F・G・I の既存設計書（存在する場合）の記述と矛盾しないことを
      確認済み（本書作成時点で G・I の既存ドラフトと突き合わせ済み。今後 G・I が改訂された
      場合は再確認する）
- [ ] §2 のキーボードマスターマップが、他のいかなる Issue 設計書のキー割り当てとも
      衝突しない（`p`＝hunk 移動、`P`＝pin の区別を含む）
- [ ] §7 の受け入れシナリオ 5 本（S1〜S5）が、対応する子 Issue の実装完了後にすべて手動実行
      され、期待結果どおりに動作する
- [ ] 未決事項（下記）がすべて A/B 選択肢付きで提示され、人間承認を経て確定している
- [ ] 基準書で確定済みの事項（ADR-8 の認証フロー、§4.6 の API 契約、§5 R10 等）を
      再決定・変更していない

## 検証コマンド

本追記はドキュメントのみのため、CI ゲート（基準書 §7）の対象外である。検証は前述の手動
受け入れシナリオ（§7）のみとする。子 Issue（F・G・H・I）が実装するコードの検証コマンドは、
それぞれの Issue 設計書に従う。

## 禁止事項

| 禁止 | 代替 |
|---|---|
| 本書のキーマップ（§2）を確認せずに新しいキーを子 Issue で割り当てること | 実装前に本 Issue へコメントし、§2 の表を更新してから着手する |
| `Esc` の優先順位（§4）を子 Issue 側で独自に変更すること | 変更が必要な場合は本 Issue で先に合意し、本書を改訂してから実装する |
| 初期表示（§5）に filter バー・review 機能・pin 表示などを含めること | `?` ヘルプまたは対応するキー操作でのみ開示する |
| 未保存コメントがない通常ケースでも確認ダイアログを出すこと | §6 の発火条件（下書き非空）を厳守する |
| 基準書で確定済みの事項（ADR・§4 の API シグネチャ等）をこの UX 仕様で再定義すること | 基準書を正とし、矛盾に気づいたら未決事項へ記載する |

確定済み事項（旧未決事項 1・2。人間承認済み・A案採用）:

- **`p` キーの割り当て**: 要件 §4.1 の刺さる条件表「`j/k`、`Enter`、`h/l`、`f`、`p`、`Esc`」の `p` は
  pin の含意もあり得たが、Issue G 実装済みの仕様（`p`＝前の hunk へ移動）を維持することを確定する。
  pin 操作は新規に `P`（大文字、Shift+p）へ割り当てる。理由: Issue G が既に `p`＝hunk 移動で実装済みであり、
  変更は Issue G の改修コストを不要に発生させるため。
- **`h`/`l` キーの割り当て**: 要件 §4.1 は `h/l` を pane 間移動キーとして例示するが、`h` は hide 専用
  （#4 所有）とすることを確定する。pane 間移動（side-by-side 表示）用のキーは、その機能の担当 Issue が
  決定した時点で別途割り当てる（side-by-side 表示自体が Issue G 未決事項 5 でまだ Issue 未割当のため、
  今は `h/l` を pane 間移動へ予約しない）。`l` は現時点でどの機能にも割り当てない（予約なし）。

## 未決事項

| # | 事項 | 選択肢 | 推奨 |
|---|---|---|---|
| 1 | §4 優先順位 3（未保存コメント確認ダイアログ）の実装方式。ネイティブ `window.confirm` か、CSP 適合の自作モーダルか | A: `window.confirm`（実装コスト低、見た目がブラウザ標準） / B: 自作モーダル（`.overlay` 系スタイルと統一できるが実装コスト増） | 未決。#5 の設計時に確定 |
| 2 | §6 の「下書き非空」判定で、空白文字のみの入力を「空」とみなすか | A: 空白のみは「空」とみなす（トリムして判定） / B: 1 文字でも入力があれば「非空」（トリムしない） | 未決。#5 の設計時に確定 |
| 3 | S4（secret-blocked）シナリオで使う「ダミーの secret 文字列」の具体例。本書は意図的に実パターンを記載しない | A: 各実行者が基準書 §4.4 のルール表から任意にダミー値を生成する（本書には例を書かない） / B: `testdata/` に承認済みの安全なダミー secret 文字列セットを用意する | A を暫定採用。実装は Issue E/D の `testdata/` に委ねる |

## 参考

| 参照先 | 該当箇所 |
|---|---|
| 要件（`docs/requirements/product-requirements-ja.md`） | §4.1（Codex App 向け `/sentinel` 体験、UI/UX 独自性表、刺さる条件表、overlay 要件表）、§4.2（MVP と最終形の分離、最終的に内包すべきレビュー機能） |
| 基準書 | ADR-8（token 認証）、§4.4（perf.Classify、secrets.ScanPatch、SecretFinding）、§4.6（HTTP/JSON 契約、CSP）、§5 R10（large diff 初期 collapse）、§8（Issue ツリーと所有権） |
| 関連 Issue（子） | F（server/API、依存元）、G（frontend/keyboard、既存ドラフトと突き合わせ済み）、H（highlight）、I（launcher、既存ドラフトと突き合わせ済み） |
| 関連 Issue（将来） | #4（triage UI）、#5（review workspace UI）、Issue K（review state model） |
