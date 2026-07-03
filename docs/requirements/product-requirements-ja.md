---
title: Sentinel 日本語プロダクト要件
created: 2026-06-29
status: draft
project: Sentinel
task_id: TSK-product-requirements-ja-2026-06-29
mode: strict
source_repo: "."
source_project: "<local Vault>/11_Projects/SentinelDiff"
tags:
  - Sentinel
  - requirements
  - product-strategy
  - diff-tools
---

# Sentinel 日本語プロダクト要件

## 1. 要約

Sentinel は、単なる `git diff` の見た目改善ツールではなく、**AIエージェントや開発者が生成した差分をローカルに記録し、人間がレビューしやすい形へ整理する差分レビュー作業場**として位置づける。

`delta`、`difftastic`、`diffnav` のような既存OSSは、差分の表示・構文理解・TUIナビゲーションに強い。
そのため Sentinel は「きれいなdiff表示」だけを主価値にしない。

差別化の中心は次の5点とする。

| 独自性 | 説明 |
|---|---|
| AI提案差分のセッション化 | Codex / Claude などが出した変更を、あとから開けるレビュー単位として保存する |
| レビュー意図の可視化 | 差分そのものだけでなく、変更意図、リスク、確認観点、見る順番を提示する |
| ノイズ除去と優先順位付け | lockfile、generated file、format-only、whitespace-only などを折りたたみ、重要差分へ集中させる |
| レビュー体験の内包 | inline comment、review decision、修正依頼、承認、記録、exportまでSentinel内で扱う |
| ローカルファースト | diff、レビューコメント、AI要約、メタデータを原則ローカルに保持し、外部送信は明示的な opt-in にする |

## 1.1 名称とコマンド体系

プロダクト名は **Sentinel** とする。

旧称 `SentinelDiff` は、既存リポジトリ名・過去メモ・旧MVP実装の参照としてだけ残す。
ユーザーに見せるプロダクト名、slash command、CLI、deep link、保存ディレクトリは `Sentinel` に寄せる。

| 種別 | 採用名 / 形式 | 用途 |
|---|---|---|
| Product name | `Sentinel` | 公開名、README、UI表示 |
| Codex slash command | `/sentinel` | Codex App作業中に一時diff/review overlayを開く |
| CLI root | `sentinel` | ローカルCLIのroot command |
| CLI diff | `sentinel diff` | diff capture、diff overlay起動、session表示 |
| CLI review | `sentinel review` | review session、inline comments、review decision操作 |
| CLI export | `sentinel export` | PR/Vault向けMarkdown evidence出力 |
| Session directory | `.sentinel/sessions/` | review session保存先 |
| Deep link候補 | `sentinel://session/<id>` | 将来のlocal viewer / app連携 |

旧MVPの `sentineldiff` CLI、`.sentineldiff/sessions/`、`sentineldiff://` は互換対象として扱う。
新規実装では `sentinel` 系を正とし、必要ならmigrationまたはaliasを提供する。

## 2. 既存構想・実装から抽出した要素

元プロジェクト `<local Vault>/11_Projects/SentinelDiff` には、MVPとして次が実装・計画されていた。

| 項目 | 抽出内容 | 今後の扱い |
|---|---|---|
| CLI | `capture` / `serve` コマンドがある | 継続。`stdin`、`git diff` 直接実行、agent log入力へ拡張する |
| diff parser | unified diff を file / hunk / line に分解する | 継続。raw patch保持、rename/binary/submodule対応を追加する |
| session store | 旧MVPでは `.sentineldiff/sessions/<id>.json` に保存していた | `.sentinel/sessions/` を正とし、repo、branch、agent、prompt、base/head、レビュー状態を持たせる |
| local server | `127.0.0.1:4687` でViewerとAPIを提供する | 継続。local-first UXの核にする |
| browser UI | GitHub Desktop風に file list + diff pane を表示する | 継続。レビュー状態、要約、コメント、ノイズ折りたたみを足す |
| command phrase | 旧MVPでは `open sentinelDiff <session-id>` を出力していた | `/sentinel` と `sentinel diff --session <id>` へ寄せる |
| Claude/Codex連携 | 連携要件定義が進行中 | 最重要差別化ポイントとしてP0/P1に昇格する |
| deep link | 旧MVPでは `sentineldiff://` が計画されていた | `sentinel://session/<id>` を候補にする |
| inline comment | READMEのNext stepsにある | P1。差分を読むだけでなくレビュー記録へ変える |
| syntax highlight | READMEのNext stepsにある | 必須だが差別化要素ではなく基本品質として扱う |

## 3. 解決する課題

現在の課題は「`git diff` がターミナルで見にくい」だけではない。

AIエージェントによる開発が増えると、より大きい課題は次になる。

| 課題 | 詳細 |
|---|---|
| 差分の量が多く、どこから見ればよいかわからない | AIは複数ファイルを一気に変更しがちで、重要箇所とノイズが混ざる |
| 変更意図がdiffだけでは読み取りづらい | 「なぜこの変更が必要か」「どの仕様に対応したか」がdiffには残らない |
| レビュー結果が散らばる | ターミナル、チャット、PR、メモに判断が分散し、あとから再利用しにくい |
| 既存diff viewerは表示中心 | 見やすくはなるが、レビュー観点、リスク、確認順序までは扱わない |
| 外部サービスへdiffを送る不安がある | 未公開コードや秘密情報を含む可能性があり、local-firstが重要 |

## 4. プロダクトコンセプト

Sentinel は次のコンセプトで説明する。

> AI時代のローカル差分レビュー作業場。
> AIや人間が生成した変更をセッション化し、重要差分、リスク、確認観点、レビュー記録をまとめて扱えるようにする。

避けるべき説明:

| 避ける説明 | 理由 |
|---|---|
| `git diff` をきれいにするツール | `delta` や `diff-so-fancy` と正面衝突する |
| syntax-aware diff engine | `difftastic` が強い |
| terminal Git client | `lazygit`、`GitUI`、`tig` が成熟している |
| merge conflict resolver | GUI/merge専用ツールと別市場になる |

## 4.1 Codex App向け `/sentinel` 体験

Codex Appユーザー向けには、Sentinel の入口を **composerから起動する一時diff/review overlay** として設計する。

ここでの差別化は、差分表示やinline reviewという機能要件そのものではない。
Codex Appには既にdiff panel、review pane、inline comments、stage/revertがある。

Sentinel が狙うべき価値は、**差分確認に入るまでの操作コストと、確認後に元の作業へ戻るコストを極限まで下げるUI/UX** である。

想定体験:

1. Codex Appのcomposerで `/sentinel` を実行する。
2. 現在のworkspace / worktree / threadの差分を取得する。
3. 画面の広い領域に、一時モーダルとしてファイル単位diffを開く。
4. ユーザーはファイルごとに展開、折りたたみ、非表示、pin、filterを行う。
5. `Esc` で閉じて、思考の流れを切らずに元のCodex threadへ戻る。

この体験の価値は、既存のdiff viewerを置き換えることではなく、**Codexで作業中に思考を止めず、必要な時だけ差分を大きく見て、すぐ閉じること** にある。

### UI/UXとしての独自性

| 観点 | 既存review paneで起きやすい摩擦 | Sentinel `/sentinel` overlayの狙い |
|---|---|---|
| 起動 | パネルを探す、ショートカットを思い出す、表示位置を調整する | composerで `/sentinel` と打つだけ |
| 表示領域 | sidebar/pane内では差分の横幅が足りないことがある | 一時モーダルで画面の広い領域を使う |
| 作業復帰 | panelを閉じる/切り替える操作が残る | `Esc` で即座に元のthreadへ戻る |
| 確認粒度 | ファイルやhunkは見えるが、作業中の認知負荷は残る | file単位で集約、非表示、pin、filterを前面に出す |
| mental model | Git操作・review操作の一部として開く | 「今だけ差分を見る」一時ビューとして開く |
| Codex作業との相性 | review paneは強力だが常設UI寄り | 会話中の短い確認に最適化する |

この設計が開発者に刺さる条件:

| 条件 | 必要な水準 |
|---|---|
| 起動が速い | `/sentinel` 実行から初期表示まで体感1秒以内を目指す |
| 閉じるのが確実 | `Esc` で閉じる。未保存コメントがある場合だけ確認を出す |
| 画面が広い | diff表示時は主役を差分にする。通常の補助パネル扱いにしない |
| キーボード完結 | `/sentinel`、`j/k`、`Enter`、`h/l`、`f`、`p`、`Esc` で主要操作が終わる |
| 状態が軽い | 閉じた後にCodex threadの会話や作業文脈を邪魔しない |
| 高度操作は隠す | file hide、collapse、filter、pinは可能だが、初期画面は単純にする |

コマンド名:

| 候補 | 評価 |
|---|---|
| `/sentinel` | 採用。独自性があり、Codex CLI既存 `/diff` と衝突しない |
| `/diff` | 不採用。直感的だが、Codex CLIの既存 `/diff` と意味が衝突しやすい |
| `/sdiff` | 短いがやや覚えにくい |

採用方針は `/sentinel` を主コマンドにし、UI内では「Diff / Review overlay」と明示すること。
将来Codex App native機能として提案できる場合でも、重複回避のため基本は `/sentinel` を維持する。

### 公式Codex機能との差分

2026-06-29時点のOpenAI Codex manualでは、Codex Appには既にdiff/review機能がある。

| 既存Codex App機能 | 仕様上の意味 | Sentinelの差別化余地 |
|---|---|---|
| Diff panel toggle | `Cmd + Option + B` でdiff panelを切り替えられる | composerから `/sentinel` で即時起動する一時overlayにする |
| Built-in Git tools | local/worktree checkoutのGit diffを表示できる | review intent、noise triage、session evidenceを追加する |
| Review pane | uncommitted / all branch changes / last turn changesを表示できる | last turnをさらに要約し、ファイル単位で重要度順に並べる |
| Inline comments | diff行にコメントしてCodexへ指示できる | コメントをreview decisionやMarkdown exportに残す |
| Stage/revert | diff全体、file、hunk単位でstage/revertできる | 直接Git操作はCodex既存機能に任せ、Sentinelは理解と記録に寄せる |
| App slash commands | Appには `/review` はあるが、公開一覧に `/diff` はない | `/sentinel` として独自体験にできる |
| CLI slash commands | CLIには `/diff` がある | Sentinel CLIは `sentinel diff` として別体系にする |

重要な制約:

| 制約 | 判断 |
|---|---|
| 公開仕様だけではCodex Appのnative UIへ任意のmodalを差し込めるとは確認できない | まずは外部local viewer / in-app browser / plugin skill導線で実現する |
| enabled skillsはslash command listに出る可能性がある | `/sentinel` skill/pluginとして起動できる余地はある |
| `Esc` でCodex App側のpanelを閉じる挙動は外部ツールだけでは保証できない | Sentinel viewer内のoverlayをEscで閉じる仕様から始める |

### `/sentinel` overlayの要件

| 要件 | 説明 | 優先度 |
|---|---|---|
| composer起動 | Codex Appの会話中に、diff確認のためだけに文脈を切らず起動できる | P0 |
| 一時表示 | 確認後に `Esc` で閉じ、元のthreadに戻る | P0 |
| file単位集約 | 変更ファイルを一覧化し、追加/削除数、重要度、ノイズ種別を表示する | P0 |
| file単位collapse/hide | generated、lockfile、format-onlyなどをファイル単位で畳む/隠す | P0 |
| scope切替 | uncommitted、staged、unstaged、last turn、branch diffを切り替える | P1 |
| last turn重視 | Codexが直近で変更した差分だけを素早く確認できる | P1 |
| review focus | 「見るべき順」「危ない差分」「確認済み/未確認」を表示する | P1 |
| Codex feedback連携 | 選択したfile/hunkに対して、Codexへ修正指示を返せる | P1 |
| Markdown export | 確認結果をPR説明、作業ログ、Vaultへ出力できる | P1 |

### 実現方式

| 方式 | 実現性 | UX | 判断 |
|---|---|---|---|
| Native Codex App機能として `/sentinel` を実装 | 不明。公開仕様だけでは外部実装不可 | 最良 | 将来の理想形 |
| Codex skill / pluginからSentinelを起動 | 高い | 良い | 現実的な初期案 |
| `sentinel diff` してlocal viewerを開く | 高い | 中 | MVPで実装可能 |
| in-app browserでlocal viewerを開く | 中 | 良い | Codex App内体験に寄せられる |
| CLI `/diff` の代替を作る | 中 | 限定的 | 競合が強く、主戦場にしない |

推奨:

> Sentinel のCodex App向け独自性は、`/sentinel` からCodex作業中に一時的に開ける「agent-aware diff/review overlay」に置く。

より正確には:

> Sentinel の価値は、差分表示機能の再実装ではなく、Codex作業中に「一瞬で開き、大きく見て、Escで閉じる」差分確認体験を作ることにある。

## 4.2 MVPと最終形の分離

MVPでは、使いやすいdiff overlayだけでも価値がある。
ただし、最終形を「ただの使いやすいdiff viewer」に留めると、既存OSSやCodex App標準機能との差分が薄くなる。

Sentinel の長期的な狙いは、**差分確認の入口を圧倒的に軽くし、そのままレビュー完了まで進められる作業場に育てること** である。

| 段階 | 位置づけ | 主な価値 |
|---|---|---|
| MVP | 気持ちいいdiff overlay | `/sentinel` で開く、広く見る、Escで閉じる |
| v0.2 | Review-aware diff | file/hunk単位の確認済み、非表示、pin、リスク表示 |
| v0.3 | Inline review workspace | inline comment、質問、修正依頼、承認判断を持つ |
| v0.4 | Codex feedback loop | コメントや修正依頼をCodexへ戻し、再生成差分を同じsessionで追跡する |
| v1.0 | Local review OS | diff、review、AI要約、判断履歴、PR/Vault exportを一体化する |

### 最終的に内包すべきレビュー機能

Codex App標準でできることも、Sentinelが長期的には内包する。
理由は、機能を真似るためではなく、**一時overlayからレビュー完了までの流れを分断しないため** である。

| 機能 | Sentinelでの扱い | 優先度 |
|---|---|---|
| inline comment | file/hunk/lineにコメントを付け、review sessionに保存する | P1 |
| review decision | file/hunk単位で `approved`、`needs-change`、`question`、`ignored` を記録する | P1 |
| Codexへの修正依頼 | 選択したコメントやhunkから、Codexへ渡す修正指示を生成する | P1 |
| 再レビュー | Codex修正後の差分を同じsession内でbefore/after比較する | P2 |
| stage/revert連携 | Sentinel自体で直接Git操作するか、Codex既存機能へ委譲するかを選べる | P2 |
| PR/Vault export | review結果、未解決コメント、確認済み範囲をMarkdownで出力する | P1 |
| review checklist | 差分から確認観点を作り、完了状態を保存する | P1 |
| unresolved tracker | 未確認ファイル、未解決コメント、危険差分を残タスクとして表示する | P1 |

### 内包するときの設計原則

| 原則 | 意味 |
|---|---|
| 入口は軽く、奥行きは深く | 最初はdiffを見るだけ。必要になったらreview機能が出る |
| Git操作は慎重に扱う | stage/revertは便利だが破壊的操作に近いので、初期はCodexやGit標準へ委譲してもよい |
| コメントはsession資産にする | 画面を閉じてもreview判断が残り、PR説明やVault記録へ再利用できる |
| Codexとの差分はUXで作る | Codexができる機能でも、Sentinelでは「一時overlayから自然に続く体験」にする |
| review結果を持ち運べるようにする | Codex thread、PR、Obsidian Vault、ローカルMarkdownへ出せる状態にする |

## 5. 想定ユーザー

| ユーザー | ニーズ |
|---|---|
| AIエージェントを使う開発者 | Codex / Claude が出した変更を、PR前にローカルで安全に確認したい |
| OSS開発者 | 差分を外部サービスへ送らず、手元でレビュー・要約・記録したい |
| 大きめの変更を扱う開発者 | generated fileやlockfileを畳み、重要な実装差分から読みたい |
| レビュー記録を残したい個人/チーム | 何を確認し、何を承認し、何を懸念したかをMarkdownで残したい |

## 6. 必須要件

### 6.1 差分入力・セッション化

| 要件 | 説明 | 優先度 |
|---|---|---|
| unified diff入力 | file、stdin、`git diff`、`git show` から差分を取り込む | P0 |
| セッション保存 | 取り込んだ差分を `.sentinel/sessions/` に保存し、あとから再表示できる | P0 |
| raw patch保持 | 人間向け表示を加工しても、元のpatchを失わない | P0 |
| メタデータ保存 | repo path、branch、base/head、作成日時、source、agent名、prompt/task idを保存する | P0 |
| agent出力アダプタ | Codex / Claude の出力からdiffや変更ファイルを抽出してセッション化する | P1 |
| deep link / command phrase | `/sentinel`、`sentinel diff --session <id>`、`sentinel://session/<id>` で開ける | P1 |

### 6.2 レビューViewer

| 要件 | 説明 | 優先度 |
|---|---|---|
| file list + diff pane | 既存MVPの2ペインUIを維持する | P0 |
| hunk navigation | file / hunk をキーボードで移動できる | P0 |
| unified / side-by-side表示 | 読み方に応じて切り替えられる | P0 |
| syntax highlight | 言語別に読みやすく表示する | P0 |
| word-level highlight | 行全体ではなく、変わった単語・トークンを目立たせる | P0 |
| raw view | いつでも元のunified diffを確認できる | P0 |
| responsive local UI | ブラウザViewerでもTUIでも、広い画面と狭い画面で破綻しない | P1 |

### 6.3 ノイズ除去・優先順位付け

| 要件 | 説明 | 優先度 |
|---|---|---|
| generated file検出 | lockfile、build artifact、generated codeを自動ラベル付けする | P0 |
| whitespace-only検出 | 空白だけの変更を折りたためる | P0 |
| format-only推定 | formatter由来の大規模変更を通常のロジック変更と分ける | P1 |
| review order | 重要度の高いファイル・hunkから読む順序を提案する | P1 |
| risk label | API変更、認証、権限、DB migration、セキュリティ周辺などをラベル付けする | P1 |

### 6.4 レビュー知性

| 要件 | 説明 | 優先度 |
|---|---|---|
| 変更サマリー | 変更ファイル、主な変更領域、追加/削除量を日本語/英語で要約する | P1 |
| 確認チェックリスト | 差分内容から、人間が確認すべき観点を出す | P1 |
| hunk引用付き説明 | 要約やリスク指摘は file / hunk に紐づける | P1 |
| AI optional mode | 外部LLM利用は明示 opt-in にし、デフォルトはローカル解析にする | P1 |
| review decision記録 | approved / needs change / question / skipped などをfile/hunk単位で残す | P1 |

### 6.5 レビュー記録・エクスポート

| 要件 | 説明 | 優先度 |
|---|---|---|
| Markdown export | PR説明、作業ログ、Vault記録に貼れるMarkdownを生成する | P1 |
| comment thread | diff行やhunkにコメントを付けられる | P1 |
| evidence bundle | session JSON、raw patch、review summaryをまとめて保存できる | P1 |
| PR連携 | `gh pr diff` や `.patch` URLからセッションを作れる | P2 |

### 6.6 local-first / security

| 要件 | 説明 | 優先度 |
|---|---|---|
| no telemetry default | 利用状況やdiff内容を送信しない | P0 |
| explicit network opt-in | AI要約や外部連携は、設定と実行時表示で明示する | P0 |
| localhost bind | Viewer serverはデフォルトで `127.0.0.1` にbindする | P0 |
| path traversal防止 | session id、static path、API入力を検証する | P0 |
| HTML escape | diff内容、file path、agent出力をHTMLとして解釈しない | P0 |
| secret redaction | `.env`、tokenらしき文字列、秘密情報を表示・export前に警告できる | P1 |

## 7. MVPの範囲

最初に作るべきMVPは、次に絞る。

| 優先 | 機能 |
|---|---|
| P0 | file/stdin/`git diff` からcapture |
| P0 | session保存、raw patch保持、metadata保存 |
| P0 | local viewerで file list + diff pane + hunk表示 |
| P0 | syntax highlight、word highlight、raw view |
| P0 | generated / lockfile / whitespace-only のラベル付けと折りたたみ |
| P0 | localhost限定、HTML escape、session id検証 |
| P1 | review summary、risk label、review order |
| P1 | Codex / Claude adapter |
| P1 | Markdown export |
| P1 | file/hunk単位のreview decision |

## 8. 将来の拡張

| 拡張 | 説明 |
|---|---|
| TUI版 | ターミナル内で完結するreview workspace |
| structured diff | JSON/YAML/TOML/package-lock などの意味的diff |
| tree-sitter overlay | 必要な言語だけsyntax-aware diffを追加する |
| PR provider連携 | GitHub / GitLab のPR diffを直接session化する |
| team review mode | 複数人のコメント・承認状態を共有する |
| CI/test impact | 変更から影響しそうなテストや確認コマンドを提案する |

## 9. 非目標

| 非目標 | 理由 |
|---|---|
| `delta` の完全代替 | pretty diff単体では既存OSSが強すぎる |
| `difftastic` の完全代替 | syntax-aware diff engineは別の深い専門領域 |
| `lazygit` のようなGitクライアント | branch、stash、commit、pushまで広げると焦点がぼやける |
| 3-way merge editor | merge conflict解決は別プロダクト級の複雑さがある |
| 常時クラウドAI前提 | OSS利用者の信頼と未公開コード保護に反する |

## 10. アピールメッセージ

### 一文

Sentinel は、AIが生成したコード差分をローカルで安全にセッション化し、重要箇所・リスク・確認観点を整理して、人間が納得してレビューできるようにする差分レビュー作業場です。

### OSS README向け

`git diff` は変更内容を表示します。
Sentinel は、変更をレビュー可能なセッションに変えます。

AIエージェントが出した大きな差分でも、生成物・lockfile・format-only変更を畳み、重要なhunkから確認できます。
レビュー結果はローカルに保存され、PR説明や作業ログへMarkdownで書き出せます。

### 競合比較での言い方

| 既存ツール | 強み | Sentinelの立ち位置 |
|---|---|---|
| `delta` | 美しいterminal diff | 表示品質は参考にしつつ、レビュー記録と要約に寄せる |
| `difftastic` | 構文理解diff | 構文理解は補助機能とし、レビュー優先順位付けを主価値にする |
| `diffnav` | TUI navigation | navigationに加えて、AI提案差分のsession/evidenceを扱う |
| `lazygit` | Git操作全体 | Git操作ではなく、差分レビューに深く集中する |

## 11. 実装上の注意

| 注意点 | 理由 |
|---|---|
| raw patchと表示モデルを分ける | 表示のために加工したdiffをpatchとして誤用しないため |
| session schemaを早めに固定しすぎない | agent連携、review decision、risk labelで拡張が必要になるため |
| AI機能は初期からopt-in設計にする | 後付けだとprivacy設計が崩れやすい |
| frontendはtestableに分割する | 現行 `app.js` はimport時にDOMへ触るため、テストしづらい |
| セキュリティレビューをP0に含める | diff内容は外部入力であり、XSSやpath traversalのリスクがある |

## 12. 参考にしたローカル資料

| Path | 抽出した内容 |
|---|---|
| `<local Vault>/11_Projects/SentinelDiff/README.md` | MVP goal、AI integration note、Next steps |
| `<local Vault>/11_Projects/SentinelDiff/src/cli.js` | 旧MVPの `capture` / `serve`、session id、command phrase |
| `<local Vault>/11_Projects/SentinelDiff/src/diffParser.js` | unified diff parser構造 |
| `<local Vault>/11_Projects/SentinelDiff/src/store.js` | `.sentineldiff/sessions/` 保存 |
| `<local Vault>/11_Projects/SentinelDiff/src/server.js` | local HTTP server、session API |
| `<local Vault>/11_Projects/SentinelDiff/src/static/app.js` | file list、diff pane、HTML escape、recent sessions |
| `<local Vault>/11_Projects/SentinelDiff/docs/project-management/task-list.md` | Claude/Codex連携、deep link、test、security、OSS公開の未完タスク |
| `<local Vault>/11_Projects/SentinelDiff/docs/project-management/wbs.md` | MVP基盤、エージェント統合、品質保証、OSS公開運用 |
| `docs/research/diff-product-market-research-2026-06-29.md`（repo相対） | 競合分析と差別化方向 |

## 13. 次の意思決定

次に決めるべきことは、最初の公開版でどこまで含めるか。

| 案 | 内容 | 推奨 |
|---|---|---|
| A | まずは `delta` 風に読みやすいdiff viewerを作る | 非推奨。車輪の再発明感が強い |
| B | AI提案差分のsession化、noise triage、review summaryを核にする | 推奨 |
| C | JSON/YAMLなどのstructured diffに特化する | 後続の差別化として有効 |

推奨は **BをMVPの核にし、Aは基本品質、Cは将来の強化として扱う** こと。
