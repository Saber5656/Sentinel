> **親**: #2 / **Wave**: 5 / **依存（先行必須）**: #14, #15
> **必読**: 実装前に Epic #1 の「共通アーキテクチャ基準書」を必ず読むこと。本設計書は基準書に従属する。

---

# Issue I 設計書: UX — `/sentinel` launcher と Codex 統合フロー

- Issue タイトル: UX: /sentinel launcher and Codex integration flow（親: #2）
- 準拠: Sentinel 共通アーキテクチャ基準書 v1.0（以下「基準書」）§8 Issue I 行
- 実装 Wave: Wave5（D, F の完了後）

## 背景 / 目的

要件 doc §4.1 のとおり、Sentinel の Codex App 向け入口は「composer から `/sentinel` と打つだけで、
一時的な diff/review overlay が開き、確認後すぐ元の thread へ戻れる」体験である。

公開仕様では Codex App の native UI へ任意の modal を差し込めないため（要件 §4.1 制約表）、
MVP では次の 2 部品でこの体験を実現する。

1. Codex の custom prompts 機構（`~/.codex/prompts/<name>.md` が `/<name>` として slash command
   一覧に現れる公開機能）に `sentinel.md` を配置し、`/sentinel` を Codex 上のコマンドにする。
   これは要件 §4.1「実現方式」表で現実的初期案とされた「Codex skill/plugin から Sentinel を起動」に相当する。
2. プロンプト本文が Codex エージェントに `sentinel diff --open --json` を実行させ、
   ブラウザで viewer を一時 overlay として開く。ユーザーは Esc（または Cmd+W）で閉じて thread へ戻る。

本 Issue は、このプロンプト本文（正本）と、それをユーザー環境へ導入する
`sentinel integrate codex` サブコマンドを提供する。

## スコープ（やること）

| 項目 | 内容 |
|---|---|
| プロンプト正本 | `integrations/codex/sentinel-prompt.md`（本文は §「インストールされるプロンプト本文」で全文確定） |
| embed | プロンプト本文を `go:embed` でバイナリへ埋め込む |
| `sentinel integrate codex` | `--prompts-dir` / `--remove` / `--force` を持つインストーラ（`internal/cli/integrate.go`） |
| 出力文言 | インストール成功 / 上書き確認 / dir なしエラー / remove の文言を本書で確定 |
| 起動速度設計 | 体感 1 秒以内の時間内訳目標と、`sentinel diff --json` への `captureMs` 追記仕様（Issue D への追記依頼） |
| テスト | table-driven テスト、golden 一致テスト、プロンプト本文チェックリストテスト |

## スコープ外（やらないこと・他 Issue の所有物）

| 項目 | 理由 / 所有 |
|---|---|
| `sentinel diff` の capture・`--open`・`--json` の実装 | Issue D 所有。本書は消費者としてフィールドを参照し、`captureMs` の追記のみ依頼する |
| viewer server・listener・auth token・URL 生成 | Issue F 所有 |
| viewer 内 Esc キーで overlay/タブを閉じる挙動 | Issue G（keyboard.js）所有。本書はユーザー向け文言として「Esc（または Cmd+W）」を案内するのみ |
| Claude Code 用 skill（`/sentinel` 相当） | 将来拡張。本 Issue の構造（embed + integrate サブコマンド）を流用可能にしておく |
| `sentinel://session/<id>` deep link | 将来拡張（要件 §1.1 の候補。OS への URL scheme 登録が必要で MVP 外） |
| Codex App native 機能としての `/sentinel` 提案 | 将来の理想形（要件 §4.1）。公開仕様で実装不可のため対象外 |
| `~/.codex/prompts` ディレクトリの作成 | 行わない。他アプリ所有のディレクトリを Sentinel が勝手に作らない（本書エラー処理参照） |
| README への使い方追記 | Issue A 所有ファイルのため別 PR |

## 依存関係

| 依存先 | 内容 |
|---|---|
| Issue A | `internal/cli/cli.go` の dispatch 骨格。`integrate.go` の stub があれば差し替える |
| Issue D（ブロック元） | `sentinel diff --open --json` の実体。JSON スキーマへの `captureMs` 追記（本書 §「JSON 契約」） |
| Issue F（ブロック元） | `--open` 時に開く viewer（listener ready ≤200ms 目標の担い手） |
| Issue G（弱い依存） | Esc で閉じる体験。未実装でも Cmd+W で成立するため launcher の出荷は妨げない |

## 所有するファイル・パッケージ（新規作成する全ファイルの一覧）

| パス | 種別 | 内容 |
|---|---|---|
| `integrations/codex/sentinel-prompt.md` | 新規 | `/sentinel` プロンプト本文の正本 |
| `integrations/codex/prompt.go` | 新規 | `go:embed` 用の極小パッケージ（「基準書からの逸脱」参照） |
| `internal/cli/integrate.go` | 新規（stub 差し替え） | `sentinel integrate codex` 実装 |
| `internal/cli/integrate_test.go` | 新規 | table-driven テスト |
| `internal/cli/testdata/sentinel-prompt.golden.md` | 新規 | embed 一致検証用 golden（正本の複製） |

`internal/cli/cli.go`（Issue A 所有）への変更は dispatch 表への 1 行追加のみとする。

## 設計

### 実現方式（要件 §4.1 との整合）

| 要件 §4.1 の制約 | 本設計での扱い |
|---|---|
| native UI へ任意の modal を差し込めない | ブラウザで開く一時 overlay を MVP の overlay 体験とする |
| enabled skills / prompts は slash command 一覧に出る | `~/.codex/prompts/sentinel.md` により `/sentinel` を一覧へ出す |
| Codex App 側 panel を Esc で閉じる保証はできない | 閉じる操作は「ブラウザ内の Esc（Issue G）または Cmd+W」と案内する |

引数は Codex custom prompts の `$ARGUMENTS` プレースホルダで本文へ展開される。
プレースホルダ展開が無い古い Codex でも、本文中の対応表により agent が引数を解釈できる（縮退動作）。
YAML frontmatter（`description` / `argument-hint`）は未対応の Codex では本文としてモデルに渡るが無害であり、許容する。

### データ構造 / API（Go シグネチャ。基準書 §4 との対応を明記）

基準書 §4.7 の `sentinel integrate codex [--prompts-dir <dir>]` を実装し、
`--remove` / `--force` を追加する（契約への追記であり矛盾ではない。未決事項 2 参照）。

```go
// integrations/codex/prompt.go
// Package codex holds the embedded Codex custom prompt installed by
// `sentinel integrate codex`. Not a stable public API.
package codex

import _ "embed"

//go:embed sentinel-prompt.md
var PromptMD []byte
```

```go
// internal/cli/integrate.go（Issue I 所有。cli.go の dispatch から呼ばれる）
func runIntegrate(args []string, stdout, stderr io.Writer) int

type integrateOptions struct {
    promptsDir string // --prompts-dir。空なら homeDir()/.codex/prompts
    remove     bool   // --remove
    force      bool   // --force（--remove 併用時は無効果と規定）
}

// テスト注入点。本番配線は newIntegrateEnv() が生成する。
type integrateEnv struct {
    homeDir       func() (string, error) // 本番: os.UserHomeDir
    stdinIsTTY    func() bool            // 本番: 下記参照実装
    confirmReader io.Reader              // 本番: os.Stdin
}

func runIntegrateCodex(opts integrateOptions, env integrateEnv, stdout, stderr io.Writer) int
```

セキュリティ・判定境界の参照実装（コピーして使用する）:

```go
func stdinIsTTY() bool {
    fi, err := os.Stdin.Stat()
    if err != nil {
        return false
    }
    return fi.Mode()&os.ModeCharDevice != 0
}

// writeFileAtomic は同一ディレクトリ内 tmp + rename の原子的書き込み（基準書 §3.1 と同型）。
func writeFileAtomic(target string, data []byte) error {
    var rnd [4]byte
    if _, err := rand.Read(rnd[:]); err != nil { // crypto/rand
        return err
    }
    tmp := target + ".tmp-" + hex.EncodeToString(rnd[:])
    if err := os.WriteFile(tmp, data, 0o644); err != nil {
        return err
    }
    if err := os.Rename(tmp, target); err != nil {
        os.Remove(tmp)
        return err
    }
    return nil
}
```

パーミッションは 0o644 とする（内容は公開リポジトリ収載物で秘密を含まず、通常の dotfile 慣行に合わせる。
基準書の 0600 義務は session 書き込みに対する規定であり本ファイルは対象外）。

上書き確認時の差分表示は、stdlib のみで行単位 LCS を実装する（`cli → intraline` 依存は基準書 §2 で不許可のため流用しない）:

```go
// lineDiff は old→new の unified 風・全行コンテキスト差分文字列を返す純粋関数。
func lineDiff(oldText, newText string) string {
    a := strings.Split(oldText, "\n")
    b := strings.Split(newText, "\n")
    if len(a) > 2000 || len(b) > 2000 {
        return "(files differ; diff omitted: input too large)\n"
    }
    dp := make([][]int, len(a)+1)
    for i := range dp {
        dp[i] = make([]int, len(b)+1)
    }
    for i := len(a) - 1; i >= 0; i-- {
        for j := len(b) - 1; j >= 0; j-- {
            switch {
            case a[i] == b[j]:
                dp[i][j] = dp[i+1][j+1] + 1
            case dp[i+1][j] >= dp[i][j+1]:
                dp[i][j] = dp[i+1][j]
            default:
                dp[i][j] = dp[i][j+1]
            }
        }
    }
    var sb strings.Builder
    sb.WriteString("--- installed sentinel.md\n+++ bundled sentinel.md\n")
    emitted := 0
    for i, j := 0, 0; i < len(a) || j < len(b); {
        switch {
        case i < len(a) && j < len(b) && a[i] == b[j]:
            sb.WriteString(" " + a[i] + "\n"); i++; j++
        case j < len(b) && (i == len(a) || dp[i][j+1] >= dp[i+1][j]):
            sb.WriteString("+" + b[j] + "\n"); j++
        default:
            sb.WriteString("-" + a[i] + "\n"); i++
        }
        if emitted++; emitted >= 400 {
            sb.WriteString("... (diff truncated at 400 lines)\n")
            return sb.String()
        }
    }
    return sb.String()
}
```

### インストールされるプロンプト本文（正本・全文）

`integrations/codex/sentinel-prompt.md` の内容を以下に確定する。インストール先ファイル名は
`sentinel.md` 固定（= コマンド名 `/sentinel`）。以下の 4 バッククォートフェンス内が本文の全てである。

````markdown
---
description: Open the current diff in Sentinel's local review overlay
argument-hint: "[staged | <base>..<head>]"
---

Open the user's current code changes in Sentinel, a local-first diff review
workspace, and report only the result metadata back to this thread.

## Privacy rules (apply to every step)

- Never paste diff contents, file bodies, hunks, or secret values into this
  conversation. Report metadata only (counts, statistics, session id, masked
  findings). The user reads the diff in the Sentinel overlay, not here.
- Do not print the viewer URL: it contains a one-time auth token.
- Respond in the language the user is using in this thread.

## Step 1 — choose the command from the arguments

Prompt arguments: `$ARGUMENTS`

| Arguments | Command |
|---|---|
| (empty) | `sentinel diff --open --json` |
| `staged` | `sentinel diff --staged --open --json` |
| `<base>..<head>` (contains `..`) | `sentinel diff --base <base> --head <head> --open --json` |

With no arguments, Sentinel captures all uncommitted changes (staged +
unstaged). For `<base>..<head>`, split on the first `..`: the left side is
`<base>`, the right side is `<head>`. If the arguments match none of these
forms, list the three supported forms to the user and stop without running
anything.

## Step 2 — run the command

Run the chosen command in the workspace root. Capture stdout (JSON), stderr,
and the exit code. If the shell reports that `sentinel` is not found (for
example exit code 127 or "command not found"), tell the user Sentinel is not
installed, show this install command, then stop:

`go install github.com/Saber5656/Sentinel/cmd/sentinel@latest`

## Step 3 — report by exit code

### Exit code 0 — success

Parse stdout as JSON and report a short table with exactly these fields:

| sessionId | files | additions | deletions | sizeClass |
|---|---|---|---|---|

Then tell the user:

- "The diff overlay is now open in your browser. When you finish reviewing,
  press Esc (or Cmd+W) to close it and return to this thread."
- To reopen the same session later: `sentinel diff --session <sessionId>`.
- If `sizeClass` is `warn` or `large`, add that files start collapsed for
  performance.

### Exit code 3 — potential secrets detected, display blocked

Sentinel found strings that look like secrets and refused to open the diff.
Parse stdout as JSON if present (it confirms `secretsBlocked: true` and gives
`sessionId`/`sizeClass`, but never lists individual findings). The finding
details are printed as a human-readable summary on stderr instead — read that
summary and report only the number of findings and, for each finding, its
rule id, file path, line number, and masked preview as shown there. Never
output raw secret values, and never quote the surrounding diff lines.

Then tell the user: to review anyway, re-run the same command with
`--allow-secrets` added (for example `sentinel diff --allow-secrets --open`).
Do not run that override yourself unless the user explicitly asks.

### Any other non-zero exit code

Summarize stderr in one or two sentences without quoting any diff content,
and suggest the most likely fix (for example: not a git repository, invalid
ref name, git not installed).
````

### JSON 契約（Issue D スキーマへの依存と追記依頼）

プロンプトが解釈する `sentinel diff --json` の stdout フィールド集合。スキーマの所有は Issue D であり、
本書はこのキー名での提供を interlock として要求する。issue-D-capture.md の確定スキーマ（同書「`--json`
出力の完全なスキーマ」節）と突き合わせ済みで、以下は D の実スキーマと一致させた版である
（D には `url` フィールドは存在せず、`secretFindings` の詳細も stdout には含まれない。旧版の本表は
この 2 点で D のスキーマと不一致だったため本 Issue 側を D に合わせて修正した）。

| key | 型 | プロンプトでの用途 |
|---|---|---|
| `sessionId` | string | 成功報告・再表示コマンド案内 |
| `path` | string | 使用しない（repo 相対パス。thread への報告項目には含めない） |
| `files` | int | 成功報告（変更ファイル数） |
| `additions` / `deletions` | int | 成功報告 |
| `sizeClass` | string | 成功報告（`warn`/`large` 時の補足文） |
| `secretsBlocked` | bool | exit 3 時 true |
| `warnings` | 配列（string） | 使用しない（プロンプト本文では報告しない） |
| `captureMs` | int | **本 Issue が追記を依頼した新規フィールド**（D 側で採用済み。下記） |

secret findings の詳細（`ruleId`/`path`/`line`/`masked`）は **stdout の `--json` には含まれない**
（issue-D-capture.md の確定仕様: 「findings の詳細は `--json` の stdout スキーマには含めない。詳細は
常に stderr の人間向けサマリでのみ表現する」）。したがって exit code 3 時にプロンプトが個々の
finding を報告する情報源は **stdout の JSON ではなく stderr**であり、下記「インストールされる
プロンプト本文」の Step 3 はこの前提で「stdout の JSON（`secretsBlocked` 等の概要）と stderr の
人間向けサマリ（finding 一覧）の両方を読む」よう明記している。

`captureMs` の仕様（Issue D の `--json` スキーマへの追記依頼。D 側で採用済みで、issue-D-capture.md
「`--json` 出力の完全なスキーマ」表に記載済みであることを確認済み）:
capture 開始から `session.Save` 完了までの経過 wall clock を `time.Since(start).Milliseconds()` で
記録した値。exit 0 / exit 3 のいずれでも出力する。

### 起動速度設計（要件 §4.1「体感 1 秒以内」）

| 区間 | 目標 | 所有 | 計測手段 |
|---|---|---|---|
| capture（git diff 実行〜session 保存） | ≤300ms（通常リポジトリ・sizeClass=normal） | Issue D | `captureMs` |
| viewer listener ready（`--open` 時） | ≤200ms | Issue F | 手動（時刻ログ） |
| ブラウザ起動・初回描画 | OS 任せ（目標値を置かない） | — | — |

根拠: 基準書 ADR-7 と §4.6 のとおり viewer は遅延パース設計であり、初期表示は
session 一覧メタ（`session.Summary` / `FileMeta`）のみで描画できる。hunk/line の解析は
`GET /api/sessions/{id}/diff?file=<idx>` 要求時まで発生しないため、first paint は patch サイズに比例しない。
warn/large 時は R10 により全 collapse 初期表示となり、体感速度はさらに保たれる。

### 処理フロー（ステップ列挙）

`runIntegrate`（dispatch 入口）:

1. `args[0]` が `codex` でなければ usage エラー（exit 2、対応 target は `codex` のみと表示）。
2. `flag.NewFlagSet("integrate codex", flag.ContinueOnError)` で `--prompts-dir` / `--remove` / `--force` を解析。解析失敗は exit 2。
3. 解析後の残余引数が 1 個以上あれば exit 2（`unexpected argument`）。
4. `newIntegrateEnv()` で本番 env を構築し `runIntegrateCodex` を呼ぶ。

`runIntegrateCodex`（remove モード: `opts.remove == true`）:

1. `opts.promptsDir` が空なら `env.homeDir()` + `/.codex/prompts` を `filepath.Join` で解決。失敗は exit 1。
2. `target := filepath.Join(promptsDir, "sentinel.md")` を `os.Lstat`。
3. 不存在（`errors.Is(err, fs.ErrNotExist)`。prompts dir 自体の不存在を含む）→ `not installed` を stdout に出し exit 0。
4. ディレクトリ → exit 1（`os.RemoveAll` は使用禁止。何も削除しない）。
5. それ以外（regular file / symlink）→ `os.Remove` し、成功メッセージを stdout に出し exit 0。失敗は exit 1。

`runIntegrateCodex`(install モード):

1. promptsDir を remove モードと同一手順で解決し `filepath.Clean` する（tilde 展開は行わない。shell に委ねる）。
2. `os.Stat(promptsDir)`: 不存在 → **作成せず** exit 1（文言表 E1。他アプリのディレクトリを勝手に作らない方針）。
   ディレクトリでない → exit 1（E2）。
3. `target` を `os.Lstat`: ディレクトリなら exit 1（E3）。
4. target 不存在 → `writeFileAtomic(target, codex.PromptMD)` → 成功メッセージ M1（exit 0）。
5. target 存在 → `os.ReadFile`（symlink は追跡される）。`bytes.Equal(existing, codex.PromptMD)` なら M2（exit 0、書き込みなし）。
6. 内容が異なり `--force` あり → 確認・diff 表示なしで上書き → M3（exit 0）。
7. 内容が異なり `--force` なし → `lineDiff` の結果を stderr へ出力し、
   a. `env.stdinIsTTY()` が false → 上書きせず E4 を stderr へ出し exit 1。
   b. true → stderr に確認プロンプト P1 を出し、`bufio.NewReader(env.confirmReader)` で 1 行読む。
      trim + 小文字化して `y` または `yes` → 上書きし M3（exit 0）。それ以外（EOF・空行含む）→ E5 を stderr へ出し exit 1。

出力先の規定: 成功メッセージ（M1〜M5）= stdout。diff・確認プロンプト・エラー・ヒント = stderr。

### 出力メッセージ文言（確定。`%s` は対象の絶対パス）

| ID | 文言（改行含む・書式そのまま） | stream / exit |
|---|---|---|
| M1 | `installed: %s`␊`next: restart Codex (or start a new session) and type /sentinel` | stdout / 0 |
| M2 | `already up to date: %s` | stdout / 0 |
| M3 | `updated: %s` | stdout / 0 |
| M4 | `removed: %s` | stdout / 0 |
| M5 | `not installed: %s (nothing to remove)` | stdout / 0 |
| P1 | `overwrite %s? [y/N]: `（改行なし） | stderr / — |
| E1 | `error: prompts directory not found: %s`␊`hint: Sentinel does not create directories owned by other applications. Create it yourself, or pass --prompts-dir <dir> if your Codex prompts live elsewhere.` | stderr / 1 |
| E2 | `error: prompts path is not a directory: %s` | stderr / 1 |
| E3 | `error: %s exists but is not a regular file; remove it manually and re-run` | stderr / 1 |
| E4 | `error: %s already exists and differs from the bundled version`␊`no interactive terminal available to confirm; re-run with --force to overwrite` | stderr / 1 |
| E5 | `cancelled: existing file left unchanged: %s` | stderr / 1 |
| E6 | `error: cannot resolve home directory: %v`␊`hint: pass --prompts-dir <dir>` | stderr / 1 |

### エラー処理（エラー種別 × メッセージ × exit code/HTTP status）

| 種別 | 判定 | メッセージ | exit |
|---|---|---|---|
| target 未指定 / 未知 target | `args[0] != "codex"` | usage（`supported: codex`） | 2 |
| 未知フラグ / 余剰引数 | FlagSet 解析失敗 / `NArg() > 0` | FlagSet 出力 + usage | 2 |
| home 解決失敗 | `os.UserHomeDir` error | E6 | 1 |
| prompts dir 不存在 | `os.Stat` ErrNotExist | E1（作成しない） | 1 |
| prompts dir が非ディレクトリ | `!fi.IsDir()` | E2 | 1 |
| target がディレクトリ | Lstat IsDir | E3（install/remove 共通） | 1 |
| 非対話で内容相違・--force なし | `!stdinIsTTY()` | E4 | 1 |
| 確認で拒否 | 入力が y/yes 以外 | E5 | 1 |
| 書き込み/削除の OS エラー | WriteFile/Rename/Remove error | `error: %v` を stderr | 1 |

HTTP status は本 Issue に該当なし（サーバ経路を持たない）。

### セキュリティ要件（共通 R 参照 + この Issue 固有）

| 要件 | 本 Issue での具体化 |
|---|---|
| R1 | `integrate` はサブプロセスを一切起動しない（git も open も呼ばない） |
| R5 | ネットワーク送信なし。`net/http` Client 不使用 |
| R7 | 書き込みファイル名は定数 `sentinel.md` 固定で、外部入力からパスを合成しない。`--prompts-dir` はローカルユーザー本人の指定であり信頼境界を越えない（SafeJoin 不要と判断） |
| R9 | プロンプト本文が「diff 本文・secret 生値・viewer URL(token) を thread へ出力しない」を明文化（(c)(g) と URL 規則） |
| 固有 | 削除は `os.Remove` のみ（`os.RemoveAll` 禁止）。target がディレクトリなら install/remove とも拒否 |
| 固有 | 書き込みは同一ディレクトリ tmp + rename の原子的手順。crypto/rand 使用（math/rand 禁止） |
| 固有 | prompts ディレクトリを作成しない（他アプリ所有領域への副作用を持たない） |

## 実装手順（番号付き。ファイル単位で「何を作り、何をテストするか」）

1. `integrations/codex/sentinel-prompt.md` を新規作成。本書 §「インストールされるプロンプト本文」の
   フェンス内を byte 単位でそのまま書く（末尾は改行 1 つで終える）。
2. `integrations/codex/prompt.go` を新規作成（本書のコードをそのまま使用）。`go build ./...` が通ることを確認。
3. `internal/cli/testdata/sentinel-prompt.golden.md` に 1 と同一内容を複製する。
4. `internal/cli/integrate.go` を新規作成: flags 解析、`integrateOptions` / `integrateEnv`、
   install/remove フロー、文言定数（M1〜M5, P1, E1〜E6）、`stdinIsTTY` / `writeFileAtomic` / `lineDiff`。
5. `internal/cli/cli.go` の dispatch 表へ `"integrate": runIntegrate` 相当の 1 行を追加
   （Issue A の骨格に stub があれば差し替え）。
6. `internal/cli/integrate_test.go` を新規作成し、テスト計画の全ケースを table-driven で実装
   （`t.TempDir()` を prompts-dir に見立て、`integrateEnv` を注入）。
7. 検証コマンド節の smoke を実行し、出力文言が本書の表と一致することを目視確認。

## テスト計画（必須テストケース表: テスト名 / 入力 / 期待結果。攻撃ケースを含む）

| テスト名 | 入力 | 期待結果 |
|---|---|---|
| fresh_install | 空の `t.TempDir()` を `--prompts-dir` に | exit 0、`sentinel.md` 生成、内容 == `codex.PromptMD`、stdout=M1 |
| embed_matches_golden | `codex.PromptMD` vs `testdata/sentinel-prompt.golden.md` | byte 完全一致（不一致時は「正本と golden を同一 PR で更新せよ」と失敗メッセージに明記） |
| existing_same | 事前に embed と同一内容を配置 | exit 0、stdout=M2、ファイル内容不変 |
| existing_diff_noninteractive | 異なる内容を配置、`stdinIsTTY=false`、`--force` なし | exit 1、stderr に lineDiff 出力と E4、ファイル未変更 |
| existing_diff_interactive_yes | 同上、`stdinIsTTY=true`、confirmReader=`"y\n"` | exit 0、stderr に diff と P1、内容 == embed、stdout=M3 |
| existing_diff_interactive_no | 同上、入力 `"n\n"` / `"\n"` / EOF の 3 変種 | いずれも exit 1、E5、ファイル未変更 |
| force_overwrite | 異なる内容を配置、`--force` | exit 0、確認・diff なし、内容 == embed、stdout=M3 |
| dir_missing | 存在しないパスを `--prompts-dir` に | exit 1、stderr=E1、ディレクトリが作成されていないこと |
| dir_is_file（攻撃/異常） | `--prompts-dir` に regular file のパス | exit 1、stderr=E2 |
| target_is_dir_install（攻撃/異常） | `sentinel.md` をディレクトリとして作成 | exit 1、stderr=E3、ディレクトリ残存 |
| remove_existing | 配置後 `--remove` | exit 0、stdout=M4、ファイル消滅 |
| remove_missing | 空 dir で `--remove` | exit 0、stdout=M5 |
| remove_dir_refused（攻撃/異常） | `sentinel.md` がディレクトリで `--remove` | exit 1、stderr=E3、ディレクトリと中身が残存（RemoveAll 不使用の検証） |
| symlink_replaced | `sentinel.md` が別ファイルへの symlink、`--force` | exit 0、target が regular file 化、リンク先ファイルは未変更 |
| default_dir_resolution | `--prompts-dir` なし、`env.homeDir`=fake home（`.codex/prompts` 作成済み） | fake home 配下へインストール |
| homedir_error | `env.homeDir` が error を返す | exit 1、stderr=E6 |
| usage_no_target | `integrate` のみ | exit 2 |
| usage_unknown_target | `integrate claude` | exit 2、`supported: codex` を含む |
| usage_extra_arg | `integrate codex extra` | exit 2 |
| write_denied（攻撃/異常、unix のみ） | prompts dir を 0o500 に chmod | exit 1、OS エラーが stderr に出る（`runtime.GOOS != "windows"` ガード） |
| linediff_basic | 追加・削除・変更を含む 2 文字列 | `+`/`-`/` ` 行が LCS どおり、ヘッダ 2 行付き |
| linediff_too_large | 2001 行入力 | `(files differ; diff omitted: input too large)` のみ |
| run_dispatch_end_to_end | `cli.Run(["integrate","codex","--prompts-dir",tmp], …)` | exit 0（配線確認。非 TTY 環境でも新規インストールは成功する） |
| prompt_checklist | `codex.PromptMD` | 下記チェックリストの必須文字列を全て含む |

プロンプト本文の受け入れチェックリスト（prompt_checklist テストで機械検証する必須部分文字列）:

| 要件 | 必須部分文字列 |
|---|---|
| (a) 実行と JSON 解析 | `sentinel diff --open --json` / `Parse stdout as JSON` |
| (b) 成功報告と overlay 案内 | `sessionId` / `sizeClass` / `Esc (or Cmd+W)` |
| (c) secret block 対応 | `Exit code 3` / `--allow-secrets` / `Never` + `raw secret values` |
| (d) その他非 0 | `Summarize stderr` |
| (e) 未インストール案内 | `go install github.com/Saber5656/Sentinel/cmd/sentinel@latest` |
| (f) 引数対応 | `$ARGUMENTS` / `--staged` / `--base <base> --head <head>` |
| (g) privacy 規則 | `Never paste diff contents` / `Do not print the viewer URL` |

## 受け入れ基準（Definition of Done）

1. 基準書 §7 の CI ゲート全通過（gofmt / go vet / golangci-lint / `go test -race -cover` / govulncheck）。
2. 新規依存ゼロ（go.mod / go.sum に差分がない）。
3. 上記テスト計画の全ケースが実装され green。`internal/cli` の新規追加分は line coverage 80% 以上。
4. embed_matches_golden と prompt_checklist が green（(a)〜(g) の機械検証）。
5. 出力文言が本書の M1〜M5 / P1 / E1〜E6 と一字一句一致する。
6. 手動 smoke（検証コマンド節）で install → 再実行（up to date）→ remove の 3 段が文言どおり動く。
7. 実機 Codex での `/sentinel` 表示・overlay 起動・Esc/Cmd+W 復帰の確認を 1 回実施
   （実行不能な環境の場合は PR 説明に「未実施」と理由を明記する）。
8. Issue D への `captureMs` 追記依頼と、基準書 §4.7 への `[--remove] [--force]` 追記依頼を
   それぞれ Issue コメントとして起票済み。

## 検証コマンド

```sh
gofmt -l .                 # 出力なし
go vet ./...
golangci-lint run
go test -race -cover ./...
govulncheck ./...

# 手動 smoke（一時ディレクトリで完結。実環境の ~/.codex を汚さない）
d=$(mktemp -d)
go run ./cmd/sentinel integrate codex --prompts-dir "$d"          # M1
go run ./cmd/sentinel integrate codex --prompts-dir "$d"          # M2
go run ./cmd/sentinel integrate codex --prompts-dir "$d" --remove # M4
go run ./cmd/sentinel integrate codex --prompts-dir "$d" --remove # M5
go run ./cmd/sentinel integrate codex --prompts-dir "$d/nope"     # E1, exit 1
```

## 禁止事項（共通リスト + Issue 固有）

共通（基準書 §5 より再掲）: go.mod への依存追加 / `exec.Command("sh", "-c", …)` /
`bufio.Scanner` での patch 読み込み / `math/rand` による ID・token 生成 / innerHTML 等 /
`http.FileServer(http.Dir(…))` / 0644 での **session** 書き込み / 検証なし git 引数 /
ローカル絶対パスの export 出力 / `time.Now()` ローカル時刻保存 / fmt.Sprintf での HTML/URL 組み立て。

Issue 固有:

| 禁止 | 代替 / 理由 |
|---|---|
| prompts ディレクトリの自動作成（`os.MkdirAll` 等） | E1 を出して終了。他アプリ所有領域を作らない |
| `os.RemoveAll` の使用 | `os.Remove` のみ。ディレクトリは E3 で拒否 |
| プロンプト本文の二重管理（integrate.go 内への文字列リテラル複製） | 正本は `sentinel-prompt.md`、検証は golden テスト |
| プロンプト本文に diff 内容・viewer URL・token を thread へ出力させる記述 | privacy 規則 (g) と URL 規則を維持 |
| `sentinel.md` 以外のファイル名・複数ファイルのインストール | コマンド名 `/sentinel` の固定維持 |
| `--prompts-dir` 値の tilde（`~`）展開の独自実装 | shell 展開に委ねる。値は `filepath.Clean` のみ |

## 未決事項（あれば。A/B 選択肢つきで人間承認待ちを明示）

1. 【基準書からの逸脱・要人間承認】embed の配置。`go:embed` は `..` を含むパスを埋め込めないため、
   `internal/cli` から repo 直下 `integrations/codex/sentinel-prompt.md` を直接 embed できない。
   - A（推奨）: `integrations/codex/prompt.go`（package codex、公開 var `PromptMD`）を新設し `internal/cli` が import する。
     基準書 §2「Go パッケージは internal/ 配下のみ」原則および cli の依存先リストからの最小逸脱。
     正本ファイルの位置（§2 レイアウト）と「integrations/codex を embed する」要求を両立できる。
   - B: `internal/cli/codex_prompt.md` として複製を embed し、テストで `../../integrations/codex/sentinel-prompt.md` と
     byte 一致を検証する。原則は守れるが正本が二重化する。
2. 【解消済み】基準書 §4.7 の `sentinel integrate codex` 行は現行の基準書で既に
   `[--prompts-dir <dir>] [--remove] [--force]` として確定済みであることを確認した（追記依頼は完了扱い）。
3. 【解消済み・interlock】Issue D の `--json` 正式キー名（`sessionId` / `path` / `files` / `additions` /
   `deletions` / `sizeClass` / `secretsBlocked` / `warnings` / `captureMs`）を issue-D-capture.md の
   確定スキーマと突き合わせ済み。`captureMs` は D 側で採用済み。ただし旧版の本書 §「JSON 契約」表は
   D に存在しない `url`／`secretFindings`（stdout 内での詳細配列）を前提としていたため、本改訂で
   D の実スキーマに合わせて修正した（`url`→`path` へ差し替え、`secretFindings` は stdout ではなく
   stderr 由来である旨を明記、`warnings` を追加）。プロンプト本文の exit code 3 節も stderr 参照へ修正済み。

## 参考（要件 doc の該当節、関連 Issue、基準書の節番号）

| 参照先 | 該当箇所 |
|---|---|
| 要件 doc（docs/requirements/product-requirements-ja.md） | §1.1 コマンド体系 / §4.1 `/sentinel` 体験・制約表・実現方式表・「刺さる条件」（起動 1 秒以内） / §8 将来拡張 |
| 基準書 | §1 exit code 表 / §2 レイアウトと依存方向 / §3 Session schema（Summary） / §4.4 secrets.Mask / §4.6 viewer 遅延パース / §4.7 CLI 契約 / §5 R1・R5・R7・R9 / §7 テスト・CI / §8 Issue I 行 / §9 テンプレート |
| 関連 Issue | 親 #2 / D（capture CLI・JSON スキーマ・captureMs） / F（viewer listener） / G（Esc ハンドリング） / 将来: Claude Code skill・deep link・native 提案 |
