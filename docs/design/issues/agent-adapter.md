> **親**: #3 / **Wave**: 6 / **依存（先行必須）**: #14
> **必読**: 実装前に Epic #1 の「共通アーキテクチャ基準書」を必ず読むこと。本設計書は基準書に従属する。

---

# Issue L 設計書: Capture — Codex/Claude agent output adapter

- Issue タイトル: Capture: Codex/Claude agent output adapter（親: #3）
- 準拠: Sentinel 共通アーキテクチャ基準書 v1.0（以下「基準書」）§8 Issue L 行
- 実装 Wave: Wave6（D の完了後。#4, #5, #6 と同時並行）
- 所有: `internal/agentlog`、および `internal/cli/diff.go` への `--agent-log` フラグ追加（cli.go 本体は Issue A 所有のまま変更しない）

## 背景 / 目的

要件 doc §6.1「agent出力アダプタ」（P1）: 「Codex / Claude の出力からdiffや変更ファイルを抽出してセッション化する」。

Codex/Claude のセッションログ・会話書き出しファイルには、fenced code block（` ```diff `/` ```patch `）や、
コードブロック外の素の `diff --git a/...` から始まる unified diff がそのまま含まれることがある。
本 Issue は、こうしたログファイルまたは標準入力から unified diff 部分だけを機械的に抽出し、
Issue D が実装した通常の capture パイプライン（parse → noise → perf → secrets → save）へ
**そのまま流し込む** 抽出層を提供する。

最重要制約は基準書 §6 enforcement matrix の 1 行である。

> agent adapter（Issue L）: 抽出結果も通常 capture と同一パイプラインを通す（guardrails を素通りさせない）

本 Issue が作るのは「diff を取り出す前処理」だけである。抽出した patch を `secrets.ScanPatch` や
`perf.Classify` を経由せずに保存する経路、`session.Save` 以外でセッション化する経路は**新設しない**。
`internal/agentlog` は Issue D の capture フローが呼ぶ 1 関数を提供する純粋抽出層であり、
自分ではファイル I/O・session 保存・secret 判定を行わない。

## スコープ（やること）

| 項目 | 内容 |
|---|---|
| `internal/agentlog.Extract` | agent ログから unified diff 部分を抽出し、出現順に連結した `[]byte` を返す純粋関数 |
| 抽出アルゴリズム | fenced `diff`/`patch` block 優先 → fence 外の bare `diff --git` ブロック、の 2 段階 |
| 入力上限・行長対策 | `maxBytes` によるハード上限、`bufio.Reader` による無制限行対策 |
| 抽出失敗時のエラー | diff を 1 つも含まないログへの明確なエラー |
| CLI 統合 | `internal/cli/diff.go` に `--agent-log <file|->` / `--agent codex\|claude` を追加し、Issue D の capture パイプラインへ配線 |
| Source メタデータ | `Kind="agent-codex"\|"agent-claude"`、`Detail=<basename>`、`TaskRef=--task-ref` の設定規則 |
| テスト | table-driven ユニットテスト（`internal/agentlog`）+ CLI 結合テスト（`internal/cli`） |

## スコープ外（やらないこと・他 Issue の所有物）

| 項目 | 理由 / 所有 |
|---|---|
| unified diff の構文解析（file/hunk/line 分解） | Issue B 所有 `internal/diffparse`。本 Issue はバイト列を渡すだけ |
| noise/risk ラベル付与 | Issue J 所有 `internal/noise` |
| `perf.Classify` / `secrets.ScanPatch` の実装 | Issue E 所有。本 Issue は Issue D の既存呼び出しを経由させるだけ |
| `session.Save` の実装、schema、原子的書き込み | Issue C 所有 |
| `--staged`/`--base`/`--head`/`--commit`/`--file`/`--stdin` の capture フロー本体、exit code 決定、標準出力文言 | Issue D 所有。本 Issue は入力ソースを 1 つ追加するだけ |
| 自然文（「〜を修正しました」等）からの diff 復元・生成 | 行わない。診断不能で誤った patch を生成しうる |
| agent ログ自体を session に永続化すること | 行わない。抽出済み patch のみ保存（ADR-6 の raw.patch と同じ扱い） |
| Codex/Claude の実ログ形式・保存場所の調査、自動収集 | 対象外。ユーザーが用意したログファイルまたは stdin を受け取るだけ |
| `sentinel integrate codex` からの `/sentinel` 経由呼び出し | Issue I の関心事。本 Issue は CLI フラグの提供のみ |

## 依存関係

| 依存先 | 内容 |
|---|---|
| Issue D（ブロック元・必須） | `internal/cli/diff.go` の capture フロー骨格、入力ソース分岐、`perf.Classify → secrets.ScanPatch → session.Save` の既存呼び出し列。本 Issue はこの列の**手前**に抽出を挿入するだけで列自体は変更しない |
| Issue B（弱い依存・型のみ） | 直接 import しない。抽出結果は Issue D 経由で `diffparse.Parse` に渡る前提で設計する |
| Issue C（弱い依存） | `Source` 構造体（基準書 §3.2）を参照するのみ。`internal/session` は import しない（設定は Issue D フロー内で行う） |
| Issue E（弱い依存） | `secrets.ScanPatch` を直接呼ばない。Issue D の既存呼び出しに乗る |

## 所有するファイル・パッケージ（新規作成する全ファイルの一覧）

| パス | 種別 | 内容 |
|---|---|---|
| `internal/agentlog/agentlog.go` | 新規 | `Extract` 本体、`ExtractResult` 型、抽出アルゴリズム |
| `internal/agentlog/agentlog_test.go` | 新規 | table-driven ユニットテスト |
| `internal/agentlog/testdata/*.txt` | 新規 | golden 入力ログ fixture |
| `internal/cli/diff.go`（Issue D 所有ファイルへ追記） | 追記 | `--agent-log`/`--agent`/`--task-ref` 解析と agent 入力モード分岐。既存の perf→secrets→save 列には手を入れない |
| `internal/cli/diff_agentlog_test.go` | 新規 | CLI 結合テスト |

`internal/agentlog` は基準書 §2 の純粋層一覧（`diffparse`/`intraline`/`noise`/`guardrails/*`）には
含まれないが、他の internal パッケージを一切 import しない（Go 標準ライブラリのみ）設計とし、
テスト容易性を純粋層と同等に保つ。

## 設計

### データ構造 / API（基準書 §4 との対応）

基準書 §4 は `internal/agentlog` の API を確定していない（§8 の Issue 一覧表に行があるのみ）。
本書が Issue タスク指定のシグネチャをそのまま正式契約として確定する。

```go
// internal/agentlog/agentlog.go
package agentlog

// ExtractResult is the outcome of scanning an agent conversation log for
// unified diff content.
type ExtractResult struct {
    Patch    []byte   // 抽出したブロックを出現順に "\n" で連結した unified diff
    Blocks   int      // 抽出したブロック数（fenced + bare の合計）
    Warnings []string // 復旧可能な異常（診断用。抽出失敗の理由にはしない）
}

// Extract scans r for unified diff content and returns it concatenated in
// the order the blocks appeared. Extract never parses or validates diff
// syntax; that is diffparse's job. Extract is a pure, in-memory function:
// no file I/O, no network access, no import of any other internal package.
//
// maxBytes bounds how much of r Extract will read before giving up with
// ErrTooLarge. Pass 0 to use DefaultMaxBytes (50 MiB).
func Extract(r io.Reader, maxBytes int64) (*ExtractResult, error)

const DefaultMaxBytes = 50 << 20 // 50 MiB

var ErrTooLarge = errors.New("agentlog: input exceeds maximum size")

// ErrNoDiffFound is returned when Extract reaches EOF without extracting
// any block.
var ErrNoDiffFound = errors.New("no unified diff found in agent log")
```

基準書 §4.1（`diffparse.Options{MaxBytes,...}`）と同じ「0 はデフォルト値」慣行に揃える。
`ErrTooLarge`/`ErrNoDiffFound` は `errors.Is` で判定する sentinel error とする。

### 抽出アルゴリズム（優先順・番号付き。確定仕様）

`Extract` は入力全体を 1 パスで走査し、次の優先順で「diff ブロック候補」を集める。

1. **fenced diff/patch block**: 開始行が `^```(diff|patch)\s*$` に完全一致する行から、直後に現れる
   `^```\s*$` に一致する行（終端フェンス）までを 1 ブロックとする。終端フェンスに達せず EOF に達したら
   そのブロックは「未終端」として破棄し、Warnings に `"unterminated fenced block starting at line %d"`
   を追記する（抽出しない）。開始行・終端行を除く中身をそのまま候補テキストとする。
2. **fence 外の bare block**: ルール 1 のフェンス区間の**外側**のみを対象に、`^diff --git a/` に一致した
   行から開始し、次のいずれかに到達するまでを 1 ブロックとする: (a) 新しい `^diff --git a/` 行（前のブロックを
   終端し新ブロックを開始）、(b) `^```` に一致する行（fenced block の開始とみなしルール 1 に戻る）、(c) EOF。
   (a) により 1 ファイルの入力から複数の bare ブロックが生成されうる。
3. ルール 1・2 で集めたブロックを**入力中の出現順**に並べ、各ブロック末尾に改行がなければ `\n` を補い、
   `\n` で連結して `ExtractResult.Patch` とする。`Blocks` はこの時点の合計ブロック数。
4. fenced block と bare block が同一内容を含む重複でも、**重複除去は行わず両方を `Patch` へ含める**
   （Issue タスク指定の仕様）。この場合 Warnings に
   `"block %d duplicates block %d (byte-identical); both were kept for diffparse to handle"` を追記する
   （判定基準はバイト完全一致のみ。正規化・空白無視比較はしない）。後段の `diffparse.Parse` が
   同一ファイルへの 2 系統のハンクをどう解釈するかは Issue B の責務であり、本関数は関与しない。
5. 走査完了後 `Blocks == 0` なら `ErrNoDiffFound` を返す。**判定基準はブロック数であり
   `diff --git` 文字列の有無ではない**（fenced block の中身が `diff --git` を含まなくても、
   フェンスタグだけでブロックとしてカウントする。次段落参照）。

fenced block の中身に `diff --git a/` が 1 行も含まれない場合（Issue タスク項目 9 対応）:
`Extract` はフェンスの言語タグ（`diff`/`patch`）のみを信頼し中身の構文チェックはしない。
` ```diff ` フェンス内に diff 以外のテキストが混ざっていてもそのまま候補として採用し `Blocks` にカウントする。
実際に diff として成立するかの診断は、後段の `diffparse.Parse` の Warnings に委ねる。

### 入力上限とストリーミング読み取り

`maxBytes`（既定 `DefaultMaxBytes`=50 MiB）超過は `ErrTooLarge` で拒否する。判定は「累計読み取りバイト数が
`maxBytes` を超えた時点」で行い、超過分を読み切ってからエラーにする実装は禁止する（検知時点で即座に打ち切る）。

行の走査には `bufio.Reader.ReadString('\n')` を使う。`bufio.Scanner` は**使用禁止**（基準書 §5 共通禁止表）。
理由: `bufio.Scanner` の既定バッファは `bufio.MaxScanTokenSize`（64KiB）が上限で、agent ログに 64KiB を
超える 1 行（長大な JSON 1 行ログ等）が出現すると `bufio.ErrTooLong` で全体が失敗する。`ReadString` は
区切り文字が見つかるまで内部で読み進め、1 行がバッファ長を超えても複数回に分けて `err == nil` のまま返す
ためこの失敗モードを持たない。

参照実装（コピーして使用する）:

```go
// readAllBounded reads all of r up to maxBytes using bufio.Reader (never
// bufio.Scanner). It returns ErrTooLarge as soon as the cumulative byte
// count would exceed maxBytes, without buffering more than maxBytes+1
// bytes even when a single line has no newline for many megabytes.
//
// The bound is enforced by wrapping r in io.LimitReader(r, maxBytes+1)
// BEFORE handing it to bufio.Reader. This is the part that must not be
// skipped: checking `total > maxBytes` only after br.ReadString('\n')
// returns is not sufficient on its own, because ReadString does not
// return until it finds '\n' (or hits EOF) — an attacker-supplied log
// containing one very long line (or no newline at all) would have that
// entire line buffered into memory by ReadString first, and the size
// check would only fire afterward, defeating the purpose of maxBytes as
// a hard ceiling. Limiting the underlying reader first means
// br.ReadString itself can never pull more than maxBytes+1 bytes off
// r no matter how the input is shaped, so the excess is never buffered
// in the first place; the post-hoc `total > maxBytes` check below only
// has to turn that capped excess into ErrTooLarge.
func readAllBounded(r io.Reader, maxBytes int64) ([]byte, error) {
    br := bufio.NewReader(io.LimitReader(r, maxBytes+1))
    var buf bytes.Buffer
    var total int64
    for {
        line, err := br.ReadString('\n')
        total += int64(len(line))
        if total > maxBytes {
            return nil, ErrTooLarge
        }
        buf.WriteString(line)
        if err != nil {
            if err == io.EOF {
                return buf.Bytes(), nil
            }
            return nil, fmt.Errorf("agentlog: read: %w", err)
        }
    }
}
```

`Extract` はこの `readAllBounded` で入力全体をメモリへ読み込んでから行単位に分割し、アルゴリズム §1〜5
の走査を行う（総量が既に `maxBytes` で有界なため、以後の追加のメモリ上限判定は不要）。
`strings.Split(string(data), "\n")` で行配列化してよい。

CRLF 対応: 行末が `\r\n` のログに対し、フェンス境界・`diff --git a/` の判定は**各行から末尾の `\r` を
1 個だけ trim してから**照合する（`strings.TrimSuffix(line, "\r")`。`strings.TrimRight(line, "\r\n")` は
使わない。末尾 1 文字のみの trim とし、行内の意図的な `\r` を壊さない）。`Patch` へ書き戻す際は `\n` 区切りで
再結合し `\r` は破棄する。理由: `diffparse` の hunk header 正規表現（基準書 §4.1）は末尾の `(.*)`
（SectionHeading）が `\r` を取り込んでしまい表示崩れを起こしうるため、抽出層で正規化するのが安全側の既定動作である。

### CLI 統合

基準書 §4.7 の CLI 契約（`--agent-log <file|->` 追記済み）:

```text
sentinel diff [--staged | --base <ref> --head <ref> | --commit <sha> | --file <path> | --stdin
               | --agent-log <file|-> --agent codex|claude]
              [--open] [--session <id>] [--list] [--json]
              [--allow-secrets] [--agent <name>] [--task-ref <s>] [--follow-up <parent-id>]
```

`--agent-log <file|->`/`--agent <name>`/`--task-ref <s>` はすべて基準書 §4.7 に確定済みの契約である。
本 Issue は次の形で実装する。

```text
sentinel diff --agent-log <file|-> --agent codex|claude [--task-ref <s>]
              [--open] [--json] [--allow-secrets]
```

フラグの意味と相互排他規則（確定仕様）:

| フラグ | 型 | 既定値 | 規則 |
|---|---|---|---|
| `--agent-log` | string | 未指定 | 指定するとログ入力モードになる。値 `-` は stdin から読む。それ以外はファイルパス（`gitio.ValidateRef` の対象ではない。§セキュリティ要件参照） |
| `--agent` | string（`codex`\|`claude` のみ） | 未指定 | `--agent-log` と同時使用が必須。単独使用は無効 |
| `--task-ref` | string | 空 | `--agent-log` の有無に関わらず既存契約どおり任意指定 |

相互排他: `--agent-log` は `--staged`/`--base`/`--head`/`--commit`/`--file`/`--stdin` のいずれとも同時
指定できない。Issue D の入力モード判定（1 つの入力ソースだけを選ぶ排他ロジック）に「agent-log モード」を
追加の選択肢として組み込む（実装箇所は Issue D の既存コードに従う）。

`--agent` 省略時: `--agent-log` 指定時に `--agent` 未指定なら usage エラー（exit 2）とする。
理由は `Source.Kind` を `"agent-codex"`/`"agent-claude"` に一意決定するために必須だからである。
`codex`/`claude` 以外の値も同じ usage エラー区分とする。

`--agent-log -`（stdin からログを読む）と既存の `--stdin`（stdin から diff を直接読む）は**別モード**であり、
同時指定は相互排他違反として usage エラーにする（意味が異なるため自動優先の曖昧な解決はしない）。

### 処理フロー（Issue D の capture フロー内へ挿入する 1 分岐）

Issue D 実装済みの capture フロー（入力ソース判定 → 読み取り → `perf.Classify` → `secrets.ScanPatch` →
`session.Save`）に対し、本 Issue が追加する agent-log 入力ソースの処理内容。既存の `perf.Classify`
以降の呼び出し列は一切変更しない。

1. フラグ解析後、`--agent-log` が設定されていれば agent-log モードと判定する（相互排他は前節のとおり Issue D の既存ロジックに組み込む）。
2. `--agent` が空、または `codex`/`claude` のいずれでもない場合は usage エラー（exit 2）。入力ファイルを開く**前**に検査する。
3. `--agent-log` の値が `-` なら、`cli.Run(args []string, stdin io.Reader, stdout, stderr io.Writer) int`
   （基準書 §4.7 確定シグネチャ）が受け取った `stdin` をそのまま `io.Reader` として使う。
   `internal/cli/diff.go` は `os.Stdin` を直接参照しない（`os.Stdin` 直接参照は `cmd/sentinel/main.go`
   の1箇所のみ）。`--agent-log -` 以外は `os.Open(path)`。オープン失敗は exit 1。
4. reader を `agentlog.Extract(r, 0)`（既定 50 MiB）に渡す。ファイル入力は defer で close、stdin は close しない。
5. `ErrNoDiffFound` → `no unified diff found in agent log: %s`（`%s` は basename。stdin は `"stdin"`）を
   stderr へ出し exit 1（usage ではなくログ内容起因の実行時エラーのため、基準書 §1 の分類に従い exit 1）。
6. `ErrTooLarge` → `agent log exceeds maximum size (%d bytes)` を stderr へ出し exit 1。
7. その他の error（`os.Open` 由来の I/O エラー等）→ `%v` をそのまま stderr へ出し exit 1。
8. 抽出成功時、`Warnings` が 1 件以上あれば `warning: %s` を stderr へ出す（`--json` 指定時も stdout は
   JSON 専用に保つ既存規則があるため、stderr への出力は `--json` の有無に関わらず行ってよい）。
9. `ExtractResult.Patch` を、Issue D が既存で持つ「読み取った raw patch バイト列を受け取ってから
   `perf.Classify` を呼ぶ」直前の地点へ、他の入力モードが生成する `[]byte` と全く同じ型・扱いで渡す。
   以降のステップ（`perf.Classify → secrets.ScanPatch → block 判定 → session.Save → 統計サマリ`）は
   Issue D の既存実装をそのまま通過させ、本 Issue はここに分岐・迂回・別関数呼び出しを一切追加しない。
   これが enforcement matrix 準拠の核心である。
10. `session.Save` 直前に設定する `Source` フィールド（他モードと同じ設定箇所に agent-log 用の値を追加）:
    - `Kind`: `--agent codex` → `"agent-codex"`、`--agent claude` → `"agent-claude"`（基準書 §3.2 の列挙値のまま）
    - `Detail`: ログファイルの **basename のみ**（`filepath.Base(path)`）。stdin なら `"stdin"`。
      フルパスは `Detail` にもセッションにも保存しない（Issue タスク項目 7 の明示指示）
    - `Agent`: `--agent` の値そのまま（`"codex"`/`"claude"`）
    - `TaskRef`: `--task-ref` の値（未指定なら空文字列。基準書 §3.2 で `omitempty`）

### エラー処理（エラー種別 × メッセージ × exit code）

| 種別 | 判定 | メッセージ | exit |
|---|---|---|---|
| `--agent-log` と他入力モードの併用 | 相互排他チェック | `--agent-log cannot be combined with --staged/--base/--head/--commit/--file/--stdin` | 2 |
| `--agent-log -` と `--stdin` の併用 | 同上 | `--agent-log - and --stdin are mutually exclusive` | 2 |
| `--agent` 省略（`--agent-log` あり） | 文字列空チェック | `--agent is required when --agent-log is set (codex or claude)` | 2 |
| `--agent` に不正値 | `codex`/`claude` 以外 | `unknown --agent value %q (expected codex or claude)` | 2 |
| ログファイルを開けない | `os.Open` エラー | `%v`（`*PathError` 文言そのまま） | 1 |
| ログに diff が 1 つもない | `errors.Is(err, agentlog.ErrNoDiffFound)` | `no unified diff found in agent log: %s` | 1 |
| ログが上限超過 | `errors.Is(err, agentlog.ErrTooLarge)` | `agent log exceeds maximum size (%d bytes)` | 1 |
| 抽出後、`--allow-secrets` なしで secret 検出 | Issue D 既存の secret block 分岐（変更しない） | Issue D 既存メッセージのまま | 3 |

HTTP status は本 Issue に該当なし（サーバ経路を持たない）。

### セキュリティ要件（共通 R 参照 + この Issue 固有）

| 要件 | 本 Issue での具体化 |
|---|---|
| 基準書 §6 enforcement matrix「agent adapter」 | `Extract` の出力は Issue D の既存 `perf.Classify → secrets.ScanPatch → session.Save` 列にそのまま渡す。`internal/agentlog` は secret 判定・サイズ分類・保存を行わない（二重実装はどちらかの改修漏れが guardrails バイパスを生む） |
| R5（no telemetry / 外部送信禁止） | `internal/agentlog` はネットワークアクセスを一切行わない。`net/http` を import しない |
| R8（untrusted テキストのエスケープ） | agent ログは untrusted 入力。`Extract` はレンダリングしないため R8 の実装義務自体は Issue D 以降・viewer 側にあるが、`Warnings` の文字列はログ内容の断片を引用せず行番号・ブロック番号のみを含める |
| ログ自体を session に保存しない | 抽出前のログ・stdin バイト列は `internal/agentlog` の外へ返さない（`ExtractResult` のみを返す）。ADR-6（raw patch のみ保存）と整合する |
| 抽出時のメモリ上限 | `maxBytes`（既定 50 MiB）でハード制限。`readAllBounded` 参照実装を使用する |
| フルパスを session に持ち込まない | `Source.Detail` は `filepath.Base` のみ。basename 化は Issue D 側の agent-log 分岐コードの責務（`internal/agentlog` 自体はパスを扱わない） |
| R1（単一ランタイム・サブプロセス制限） | `internal/agentlog` はサブプロセスを起動しない |
| R7（パス検証） | `--agent-log` はローカルユーザー本人が指定する CLI 引数であり、`gitio.ValidateRef`/`guardrails/paths.SafeJoin` の対象（session ID・API 入力の検証境界）ではない。`os.Open` に直接渡してよい（`--file` の既存扱いと同じ） |

## 実装手順（番号付き。ファイル単位で「何を作り、何をテストするか」）

1. `internal/agentlog/agentlog.go` を新規作成する。`ExtractResult`、`DefaultMaxBytes`、`ErrTooLarge`、
   `ErrNoDiffFound`、`readAllBounded`、`Extract` 本体（§抽出アルゴリズム 1〜5）を書く。他の internal
   パッケージを import しないことを `go build ./internal/agentlog/...` 後に `go list -deps` で確認する。
2. `internal/agentlog/testdata/` に本書テスト計画の各ケースに対応する `.txt` fixture を作成する
   （secret 値を含む fixture は文字列連結で構築し、`testdata/` にリテラルの secret パターンを直接埋め込まない）。
3. `internal/agentlog/agentlog_test.go` を新規作成し、テスト計画の全ケースを table-driven で実装する。
4. `internal/cli/diff.go`（Issue D 所有・既存ファイル）に §CLI 統合・§処理フローのとおり
   `--agent-log`/`--agent`/`--task-ref` の解析、相互排他チェック、agent-log 読み取り分岐、`Source` 構築を
   追記する。Issue D の既存コード（`perf.Classify` 以降の呼び出し列）には**手を入れない**。
5. `internal/cli/diff_agentlog_test.go` を新規作成し、CLI 結合テストケースを実装する。`t.TempDir()` に
   ログファイルを作り `cli.Run` を直接呼ぶ形式とする（`os/exec` は使わずパッケージ内呼び出しで完結させる）。
6. `go vet ./... && golangci-lint run && go test -race -cover ./internal/agentlog/... ./internal/cli/...`
   を実行し、§受け入れ基準のカバレッジ目標を満たすことを確認する。

## テスト計画（必須テストケース表: テスト名 / 入力 / 期待結果。攻撃ケースを含む）

### `internal/agentlog.Extract` 単体テスト

| テスト名 | 入力 | 期待結果 |
|---|---|---|
| fenced_diff_single | ` ```diff `〜diff 本体 1 件〜 ` ``` ` のみのログ | `Blocks=1`、`Patch` が中身と一致、`Warnings` 空 |
| fenced_patch_tag | ` ```patch ` フェンス 1 件 | `Blocks=1`、`patch` タグも `diff` タグと同様に抽出される |
| fenced_diff_multiple | ` ```diff ` ブロック 2 件、間にフェンス外の説明文 | `Blocks=2`、`Patch` は出現順に連結 |
| bare_diff_git_only | フェンスなし、`diff --git a/foo b/foo` から始まる 1 ブロック | `Blocks=1`、`Patch` が範囲と一致 |
| bare_diff_multiple_files | フェンスなしで `diff --git a/x` の直後に別の `diff --git a/y` が連続 | `Blocks=2`（新しい diff --git 行で前ブロックを終端する規則） |
| fence_and_bare_mixed | 前半に fenced diff、後半（フェンス外）に bare diff --git | `Blocks=2`、出現順（fenced が先）で連結 |
| duplicate_content_both_kept | 同一 diff が fenced block と bare block の両方に登場 | `Blocks=2`、`Patch` に同一内容が 2 回（重複除去しない）、`Warnings` に duplicate 記録 1 件 |
| no_diff_found | 通常の会話テキストのみ | `errors.Is(err, agentlog.ErrNoDiffFound)`、`result` は nil |
| fence_with_non_diff_text | ` ```diff ` の中身が `diff --git` を含まない自然文のみ | `Blocks=1` としてカウント（フェンスタグのみで判定）。`Patch` にその文がそのまま入る。`err` は nil |
| unterminated_fence | ` ```diff ` 開始行はあるが終端 ` ``` ` がないまま EOF | ブロックは破棄され `Blocks` に含まれない。`Warnings` に unterminated 記録。他に有効ブロックがなければ `ErrNoDiffFound` |
| exceeds_max_bytes | `maxBytes=100` に対し 100 バイト超の入力 | `errors.Is(err, agentlog.ErrTooLarge)` |
| exceeds_max_bytes_single_huge_line_no_newline | `maxBytes=1024` に対し、改行を1つも含まない 10MiB の1行だけの入力 | `errors.Is(err, agentlog.ErrTooLarge)`。かつ `readAllBounded` が呼び出し中に確保するメモリが `maxBytes` のオーダーに収まる（`io.LimitReader` で入力側を制限しているため、行が改行なしでどれだけ長くても `ReadString` が一度に読み込む量が制限されることを確認する回帰テスト） |
| default_max_bytes_zero | `maxBytes=0`、小さい正常入力 | `DefaultMaxBytes`（50 MiB）が適用され成功 |
| empty_file | 0 バイト入力 | `errors.Is(err, agentlog.ErrNoDiffFound)` |
| crlf_log | fenced diff ブロックを含むログ全体が `\r\n` 改行 | `Blocks=1`、`Patch` は `\n` に正規化され行末に `\r` が残らない |
| secret_fixture_pipeline_marker | `env-file` ルール（基準書 §4.4）該当値を持つ diff を含む fenced block。値はテストコードが文字列連結で構築（生の secret パターンをリポジトリにコミットしない） | `Extract` は secret 判定を一切行わないため `Blocks>=1` で成功し `Patch` に値がそのまま残る（実際の block 挙動は下記 `cli_agentlog_secret_blocks` で検証） |
| long_single_line | 1 行が 128KiB（`bufio.Scanner` の 64KiB 上限超）の JSON ログ行の外側に有効な fenced diff | エラーにならず `Blocks=1` で成功（`bufio.ErrTooLong` が起きないことの確認） |

### `internal/cli` 結合テスト（`--agent-log` 経由の capture）

| テスト名 | 入力 | 期待結果 |
|---|---|---|
| cli_agentlog_codex_basic | `--agent-log <fenced diff 1件> --agent codex` | exit 0、`Source.Kind=="agent-codex"`、`Source.Detail==filepath.Base(path)`（basenameのみ） |
| cli_agentlog_claude_taskref | `--agent-log <file> --agent claude --task-ref T-123` | exit 0、`Source.Kind=="agent-claude"`、`Source.TaskRef=="T-123"` |
| cli_agentlog_stdin | `--agent-log -`（stdin 経由）`--agent codex` | exit 0、`Source.Detail=="stdin"` |
| cli_agentlog_missing_agent | `--agent-log <file>` のみ（`--agent` なし） | exit 2、`--agent is required` を含む |
| cli_agentlog_invalid_agent_value（攻撃/異常） | `--agent-log <file> --agent gemini` | exit 2、`unknown --agent value` を含む |
| cli_agentlog_and_stdin_conflict（攻撃/異常） | `--agent-log - --stdin --agent codex` | exit 2、相互排他メッセージ |
| cli_agentlog_and_staged_conflict（攻撃/異常） | `--agent-log <file> --staged --agent codex` | exit 2、相互排他メッセージ |
| cli_agentlog_no_diff（攻撃/異常） | 通常の会話文のみのログ、`--agent codex` | exit 1、`no unified diff found in agent log` を含む |
| cli_agentlog_too_large（攻撃/異常） | 51 MiB のダミーファイル | exit 1、`exceeds maximum size` を含む |
| cli_agentlog_file_not_found（攻撃/異常） | 存在しないパスを `--agent-log` に | exit 1、`*PathError` 文言（`no such file or directory` 等） |
| cli_agentlog_secret_blocks | fenced diff 内に `env-file` ルール等（基準書 §4.4）該当値を含むログ（値はテストコードが文字列連結で構築） | 抽出は成功するが以後 secret gate へ渡り `SecretsBlocked==true`、`--allow-secrets` なしで exit 3。同一 patch を `--file` で流した結果と比較し完全一致を確認（enforcement matrix 準拠のリグレッションテスト） |
| cli_agentlog_warnings_to_stderr | duplicate ブロックまたは unterminated fence を含むログ | 有効ブロックが残れば exit 0、stderr に `warning:` 行、stdout は通常サマリのみ（Warnings が混入しない） |

## 受け入れ基準（Definition of Done）

1. 基準書 §7 の CI ゲート全通過（`gofmt -l .` 差分ゼロ / `go vet ./...` / `golangci-lint run` / `go test -race -cover ./...` 全パス / `govulncheck ./...` 既知脆弱性ゼロ）。
2. 新規依存ゼロ（go.mod / go.sum に差分がない）。
3. `internal/agentlog` が line coverage 80% 以上（基準書 §7、新規パッケージ要件）。
4. 上記テスト計画（単体・結合とも）が全て実装され green。
5. `internal/agentlog` が他の internal パッケージを import しないこと（`go list -deps` 確認結果を PR 説明に記載）。
6. `cli_agentlog_secret_blocks` により、agent-log 経由の patch が通常 capture と完全に同一の secret block 挙動を示すことを実証済み。
7. `--agent-log` 使用時、フルパスがどのログ・エラーメッセージ・session フィールドにも出力されないことをテストで確認済み。
8. 基準書 §4.7 CLI 契約に `--agent-log <file|->` が追記済みであることを確認済み。

## 検証コマンド

```sh
gofmt -l .                 # 出力なし
go vet ./...
golangci-lint run
go test -race -cover ./internal/agentlog/... ./internal/cli/...
govulncheck ./...

# 手動 smoke（一時ファイルで完結）
f=$(mktemp)
cat > "$f" <<'EOF'
Codex: I updated the greeting.

```diff
diff --git a/hello.txt b/hello.txt
index e69de29..3b18e51 100644
--- a/hello.txt
+++ b/hello.txt
@@ -0,0 +1 @@
+hello
```
EOF
go run ./cmd/sentinel diff --agent-log "$f" --agent codex --json
go run ./cmd/sentinel diff --agent-log "$f"                        # exit 2（--agent 欠落）
go run ./cmd/sentinel diff --agent-log "$f" --stdin --agent codex  # exit 2（相互排他）
```

## 禁止事項（共通リスト + Issue 固有）

共通（基準書 §5 より再掲）: go.mod への依存追加 / `exec.Command("sh", "-c", …)` / `bufio.Scanner` での
diff/patch 読み込み / `math/rand` による ID・token 生成 / innerHTML 等 / `http.FileServer(http.Dir(…))` /
0644 での session 書き込み / 検証なしで git 引数へユーザー入力 / ローカル絶対パスの export 出力 /
`time.Now()` のローカル時刻保存 / fmt.Sprintf での HTML/URL 組み立て。

Issue 固有:

| 禁止 | 代替 / 理由 |
|---|---|
| `internal/agentlog` から `secrets.ScanPatch`/`perf.Classify`/`session.Save` を直接呼ぶこと | 抽出結果は Issue D の既存呼び出し列を必ず経由させる。二重実装は改修漏れによる guardrails バイパスを生む |
| agent ログ由来の別 session 保存経路（`session.Save` 以外の書き込み関数）の新設 | 禁止。保存経路は常に 1 つ（Issue C 所有 `session.Save`）に統一する |
| agent ログのテキスト内容（自然文）から diff を合成・復元するロジック | 行わない。診断不能なため誤った patch を生成しレビュー対象を偽る危険がある |
| fenced block 中身の diff 構文チェック（`Extract` 内で「本当に diff か」を検証すること） | 行わない。診断は `diffparse.Parse` の Warnings に委ねる |
| 重複ブロックの自動除去（fenced/bare 重複時に片方を捨てる実装） | 行わない。両方を保持し Warnings に記録するのみ |
| `Source.Detail` へのフルパス格納 | `filepath.Base` のみ格納する |
| ログファイル・stdin の生バイト列を session ディレクトリへ保存すること | 行わない。保存されるのは `Extract` が返した `Patch` のみ |
| `--agent-log` と他の入力モードフラグの併用を許容し、どちらか一方を暗黙に優先する実装 | 禁止。必ず usage エラー（exit 2）にする |

## 未決事項

なし。以下は解消済みで本文へ反映済み。

- **基準書 §4.7 への `--agent-log <file|->` 追記**: 反映済み。基準書 §4.7 の `sentinel diff […]` 行に
  `--agent-log <file|-> --agent codex|claude` が明記されている。
- **`cli.Run` の stdin 経路**: 基準書 §4.7 で `internal/cli.Run` の正式シグネチャは
  `func Run(args []string, stdin io.Reader, stdout, stderr io.Writer) int` と確定した。`--agent-log -`
  はこの `stdin` をそのまま使う（本書「処理フロー」ステップ 3 参照）。`os.Stdin` 直接参照は
  `cmd/sentinel/main.go` の1箇所のみ。
- **`Detail="stdin"` と Issue D の既存慣行との整合**: Issue D は `--stdin`（diff 直接入力）モードで
  `Source.Detail` を設定しない（`Source.Kind="stdin"` のみ設定）。したがって本 Issue が
  `--agent-log -` 時に `Source.Detail="stdin"` を設定しても Issue D との命名衝突は無く、
  そのまま採用する。

## 参考（要件 doc の該当節、関連 Issue、基準書の節番号）

| 参照先 | 該当箇所 |
|---|---|
| 要件 doc（docs/requirements/product-requirements-ja.md） | §6.1 agent出力アダプタ（P1） / §2 既存構想のClaude/Codex連携の扱い / §5 想定ユーザー「AIエージェントを使う開発者」 |
| 基準書 | §0 ADR-4（secret block）・ADR-6（raw.patch 別ファイル） / §1 exit code 表 / §2 レイアウト・依存方向 / §3.2 `Source` 構造体 / §4.7 CLI 契約 / §5 R1・R5・R7・R8 / §6 enforcement matrix「agent adapter（Issue L）」行 / §7 テスト・CI 標準 / §8 Issue L 行 / §9 テンプレート |
| 関連 Issue | 親 #3 / D（capture CLI・入力モード判定・perf/secrets/save 呼び出し列。ブロック元） / B（diffparse。抽出結果の最終消費者） / C（Source 構造体・session.Save の所有） / E（secrets/perf の所有） / I（Codex integration。将来 `/sentinel` から agent-log を使う可能性はあるが対象外） |
