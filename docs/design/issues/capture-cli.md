> **親**: #3 / **Wave**: 3 / **依存（先行必須）**: #10, #12, #11, #13
> **必読**: 実装前に Epic #1 の「共通アーキテクチャ基準書」を必ず読むこと。本設計書は基準書に従属する。

---

# Issue D 設計書: Foundation — `sentinel diff` capture CLI with git integration

- Issue タイトル: Foundation: `sentinel diff` capture CLI with git integration（親: #3）
- 準拠: Sentinel 共通アーキテクチャ基準書 v1.0（以下「基準書」）§8 Issue D 行
- 実装 Wave: Wave3（B, E, C, J の完了後）

## 背景 / 目的

Sentinel の全機能は「差分をどう取り込み、どう session 化するか」から始まる。
要件 doc §6.1 は、file / stdin / `git diff` / `git show` からの unified diff 入力と、
session 保存・raw patch 保持・メタデータ保存（repo path、branch、base/head、作成日時、source、
agent 名、prompt/task id）を P0 要件と定めている。

本 Issue は、この入力取り込みの実体である `sentinel diff` capture パスと、
その基盤となる git サブプロセス wrapper（`internal/gitio`）を実装する。
capture は基準書 §6 enforcement matrix が定める境界であり、
`diffparse.Parse → FileMeta 構築 → noise.LabelAll → perf.Classify → secrets.ScanPatch → session.Save`
という固定順序を守る唯一の実装地点である。この順序を通らない diff 取り込み経路を作ってはならない。

`internal/gitio` は git を安全に呼び出すための唯一の窓口であり、
`internal/cli/diff.go` 以外のパッケージ（Issue L の agent adapter 等）から直接呼ばれる可能性があるため、
シェル非経由・タイムアウト・出力上限・ref 検証をこのパッケージ内で一元的に保証する。

## スコープ（やること）

| 項目 | 内容 |
|---|---|
| `internal/gitio` | git サブプロセス wrapper。`Diff` / `Info` / `ValidateRef`（基準書 §4.3 シグネチャ固定） |
| `internal/cli/diff.go` | `sentinel diff` サブコマンド本体。フラグ解析・入力モード判定・capture パイプライン起動 |
| capture パイプライン | 基準書 §6 の順序を実装する関数群（`internal/cli` 内、非公開） |
| `--list` / `--session <id>` | 既存 session 一覧表示・存在検証（表示自体は viewer or human 出力の最小実装） |
| `--json` 出力 | capture 結果の機械可読スキーマ |
| human 出力 | 統計サマリ + 再表示コマンド案内 |
| secret block フロー | ADR-4 に基づく exit 3・findings サマリ・`--allow-secrets` override |
| repo 外 `--file`/`--stdin` | 最小 RepoMeta（`Scope: "external"`）での capture |
| エラー表・exit code | git 不在・not a repo・不正 ref・タイムアウト・出力超過・parse 失敗・save 失敗 |

## スコープ外（やらないこと・他 Issue の所有物）

| 項目 | 理由 / 所有 |
|---|---|
| unified diff の parse ロジックそのもの | Issue B 所有。`diffparse.Parse` を呼ぶだけ |
| session schema・保存フォーマット・原子的書き込み | Issue C 所有。`session.Save` を呼ぶだけ |
| secret 検出ルール・`ScanPatch` 実装・マスク処理 | Issue E 所有。`secrets.ScanPatch` を呼ぶだけ |
| サイズ分類の閾値定義 | Issue E 所有。`perf.Classify` を呼ぶだけ |
| noise / risk ラベル判定ロジック | Issue J 所有。`noise.LabelAll` を呼ぶだけ |
| `--open` でブラウザを開く挙動、viewer の起動・待受 | Issue F / I 所有。本書は capture 完了時・`--session <id>` の存在検証完了時それぞれで `--open` の値と対象 session ID を Issue F/I の起動関数へ渡すところまでを扱う。実際の HTTP サーバ起動・ブラウザ起動処理そのものは実装しない |
| `sentinel serve` の実装 | Issue F 所有 |
| Codex/Claude agent 出力からの diff 抽出（`--agent` フラグの値そのものの意味論を除く） | Issue L 所有。本書は `Source.Agent` / `Source.TaskRef` へ値を素通しするのみ |
| `sentinel review` / `sentinel export` | Issue K / #7 所有 |
| legacy（`.sentineldiff/`）からの読み取り | Issue C 所有（`LoadLegacy` / `ListLegacy`）。本書は `--list` でそれらを呼び出し統合表示するのみ |

## 依存関係

| 依存先 | 内容 |
|---|---|
| Issue A（ブロック元） | `internal/cli/cli.go` の dispatch 骨格。`diff.go` の stub があれば差し替える |
| Issue B（ブロック元） | `diffparse.Parse` / `diffparse.Options` / `diffparse.Diff` 型 |
| Issue C（ブロック元） | `session.NewID` / `ResolveRoot` / `Save` / `Load` / `List` / `LoadLegacy` / `ListLegacy` と `Session` 系構造体 |
| Issue E（ブロック元） | `guardrails/perf.Classify`、`guardrails/secrets.ScanPatch` / `Mask`、`guardrails/paths.ValidateSessionID` / `SafeJoin` |
| Issue J（ブロック元・必須） | `noise.LabelAll`。基準書 §8 Wave 順序表（Wave2=C,J → Wave3=D,F）のとおり、Issue J の完了は Issue D 着手の厳密な前提条件である。capture パイプラインは常に `noise.LabelAll` を呼ぶ（未実装時のスキップ分岐は存在しない） |
| Issue F / I（後続の消費者） | `--json` の `sessionId` / `captureMs` フィールドは Issue I の起動速度計測が参照する。フィールド追加は本書が正本 |
| Issue L（後続の消費者） | agent adapter は capture パイプラインの内部関数を再利用する想定（本書「処理フロー」の関数分割で考慮） |

## 所有するファイル・パッケージ（新規作成する全ファイルの一覧）

| パス | 種別 | 内容 |
|---|---|---|
| `internal/gitio/gitio.go` | 新規 | `Spec` / `SpecKind` / `Diff` / `Info` / `Meta` / `ValidateRef` |
| `internal/gitio/argv.go` | 新規 | `Spec` → argv 組み立て（Kind 別） |
| `internal/gitio/remote.go` | 新規 | `RemoteURL` の credential 除去 |
| `internal/gitio/gitio_test.go` | 新規 | 実 git repo を使う統合テスト |
| `internal/gitio/argv_test.go` | 新規 | argv 組み立てのテーブルテスト |
| `internal/gitio/validate_test.go` | 新規 | `ValidateRef` の攻撃入力テスト（`FuzzValidateRef` 含む） |
| `internal/cli/diff.go` | 新規（stub 差し替え） | `sentinel diff` フラグ解析・dispatch |
| `internal/cli/diff_capture.go` | 新規 | capture パイプライン本体（`captureDiff` 等） |
| `internal/cli/diff_output.go` | 新規 | `--json` / human 出力の整形 |
| `internal/cli/diff_list.go` | 新規 | `--list` / `--session <id>` |
| `internal/cli/diff_test.go` | 新規 | table-driven テスト（Run() 経由） |
| `internal/cli/testdata/diff/*.patch` | 新規 | fixture（secret 入りは文字列連結で構築するため生ファイルには含めない。通常 diff の golden のみ） |

`internal/cli/cli.go`（Issue A 所有）への変更は dispatch 表への 1 行追加のみとする。

## 設計

### データ構造 / API（Go シグネチャ。基準書 §4 との対応を明記）

#### internal/gitio（基準書 §4.3 固定シグネチャ）

以下は基準書 §4.3 の再掲であり、本 Issue はこれを**そのまま実装する**（変更不可）。

```go
package gitio

type SpecKind string // "uncommitted","staged","range","commit"

type Spec struct {
    Kind       SpecKind
    Base, Head string   // Kind=="range" のみ。三点 diff（merge-base 比較）: git diff base...head
    Commit     string   // Kind=="commit" のみ
    Paths      []string // 空 = 全体。必ず "--" の後に置く
}

func Diff(ctx context.Context, repoDir string, spec Spec) ([]byte, error)

func Info(ctx context.Context, dir string) (Meta, error)

type Meta struct {
    Root      string
    Branch    string
    HeadSHA   string
    RemoteURL string // userinfo 除去済み
    Dirty     bool
}

func ValidateRef(ref string) error // ^[A-Za-z0-9._/@^~+-]+$ かつ先頭 '-' 禁止・".." 含み禁止・最長 256
```

固定 git 引数（全 `Diff` 呼び出し共通のプレフィックス。基準書 §4.3）:

```text
git -C <dir> diff --no-color --no-ext-diff --no-textconv --find-renames --full-index
```

実装義務（基準書 §4.3 / §5 R1 / 禁止事項表の具体化）:

- `exec.CommandContext` **のみ**を使う。`exec.Command("sh", "-c", …)` や文字列結合コマンドは禁止。
- デフォルトタイムアウトは **60 秒**。`Diff` / `Info` の内部で `context.WithTimeout(ctx, 60*time.Second)` を
  呼び出し側 `ctx` に重ねる（呼び出し側が既にそれより短い deadline を持つ場合はそちらが優先される。
  `context.WithTimeout` の通常の合成規則に従う）。
- stdout は `io.LimitedReader` で `perf.MaxBytes + 1` バイトまで読む。読めたバイト数が
  `perf.MaxBytes + 1` に達したらプロセスを `cmd.Process.Kill()` で終了させ、
  `ErrOutputTooLarge` を返す（+1 は「ちょうど MaxBytes」を正常系として通すための番人）。
- stderr は最大 8KiB まで `io.LimitedReader` で捕捉し、コマンド失敗時のエラーメッセージに含める。
  8KiB を超えた分は破棄する（エラーメッセージの肥大化防止。全量保持は不要）。
- `cmd.Env` は明示的に設定しない（プロセス環境をそのまま継承）。ただし `GIT_TERMINAL_PROMPT=0` を
  常に追加し、認証プロンプトでハングしないようにする。

```go
// internal/gitio/gitio.go 内、Diff の実装（コピーして使える参照実装）
func Diff(ctx context.Context, repoDir string, spec Spec) ([]byte, error) {
    argv, err := buildDiffArgv(spec) // internal/gitio/argv.go
    if err != nil {
        return nil, err
    }
    return runGit(ctx, repoDir, argv, perf.MaxBytes)
}

// cappedWriter accumulates up to N bytes and silently discards the rest.
// Used to bound stderr capture without an unbounded buffer.
type cappedWriter struct {
    buf bytes.Buffer
    max int
}

func (w *cappedWriter) Write(p []byte) (int, error) {
    if room := w.max - w.buf.Len(); room > 0 {
        if room > len(p) {
            room = len(p)
        }
        w.buf.Write(p[:room])
    }
    return len(p), nil // stderr capture never causes the git process to fail
}

func runGit(ctx context.Context, dir string, argv []string, maxBytes int64) ([]byte, error) {
    ctx, cancel := context.WithTimeout(ctx, 60*time.Second)
    defer cancel()

    cmd := exec.CommandContext(ctx, "git", argv...)
    cmd.Dir = dir
    cmd.Env = append(os.Environ(), "GIT_TERMINAL_PROMPT=0")

    stdout, err := cmd.StdoutPipe()
    if err != nil {
        return nil, fmt.Errorf("gitio: stdout pipe: %w", err)
    }
    stderr := &cappedWriter{max: 8 << 10}
    cmd.Stderr = stderr

    if err := cmd.Start(); err != nil {
        return nil, fmt.Errorf("gitio: start git: %w", err)
    }

    limited := &io.LimitedReader{R: stdout, N: maxBytes + 1}
    data, readErr := io.ReadAll(limited)
    tooLarge := limited.N <= 0
    if tooLarge {
        _ = cmd.Process.Kill()
    }

    waitErr := cmd.Wait()

    switch {
    case ctx.Err() == context.DeadlineExceeded:
        return nil, fmt.Errorf("gitio: git command timed out after 60s: %w", ErrTimeout)
    case tooLarge:
        return nil, fmt.Errorf("gitio: git output exceeded %d bytes: %w", maxBytes, ErrOutputTooLarge)
    case waitErr != nil:
        return nil, fmt.Errorf("gitio: git %v: %s: %w", argv, stderr.buf.String(), waitErr)
    case readErr != nil:
        return nil, fmt.Errorf("gitio: read git stdout: %w", readErr)
    }
    return data, nil
}
```

要点: stdout は Reader 側なので `io.LimitedReader` で読む。stderr は Writer 側なので
上記の `cappedWriter`（8KiB 上限、超過分は黙って破棄）で受ける。`bufio.Scanner` は
diff/patch のような大きい入力に使わない（基準書 §5 禁止事項表）。

**argv 組み立て表（Kind 別。`internal/gitio/argv.go` が実装）:**

| Kind | argv（`git` の後に続く部分） | 備考 |
|---|---|---|
| `uncommitted` | `diff HEAD` | staged + unstaged の両方を含む（`git diff HEAD` の標準挙動）。要件 §引数なし=uncommitted に対応 |
| `staged` | `diff --staged` | |
| `range` | `diff base...head` | 三点 diff。`base` と `head` の merge-base を起点にした比較で、**GitHub 等の PR diff と同じ意味論**になる。`Spec.Base` / `Spec.Head` は別引数で受け取り、本関数内で文字列 `base + "..." + head` を組み立てる（呼び出し側が `"a...b"` のような結合済み文字列を渡す API にはしない） |
| `commit` | `show --no-color --no-ext-diff --no-textconv --format= <sha>` | `--format=` を空値で渡すことでコミットメッセージ本文を抑止し、diff 部分のみを出力させる。`diff` サブコマンドではなく `show` を使う点に注意（固定 git 引数プレフィックスは `diff` 用であり `show` には適用されないため、`--no-color`・`--no-ext-diff`・`--no-textconv` は `show` の argv にも改めて明示的に含める。特に `--no-textconv` を省略すると、repo に textconv driver が設定されている場合に `git show` が外部コマンドを実行し、raw patch として保存されるはずのバイト列が変換後のテキストにすり替わる。これは基準書 R4「raw patch は無加工」と直接矛盾するため必須） |

全 Kind 共通: `Paths` が非空なら argv 末尾に `--` を追加し、続けて `Paths` の各要素を追加する
（`--` の前に置いてはならない。git の path 引数解釈の標準規則）。`commit` の場合も同様に
`show ... <sha> -- <path>...` の順になる。

**ValidateRef 参照実装（コピーして使用する）:**

```go
package gitio

import (
    "errors"
    "fmt"
    "regexp"
)

var refPattern = regexp.MustCompile(`^[A-Za-z0-9._/@^~+-]+$`)

var ErrInvalidRef = errors.New("gitio: invalid ref")

// ValidateRef rejects any ref that could be interpreted as a git command-line
// flag or that uses path-traversal-like syntax. Call this before any ref
// string reaches exec.CommandContext.
func ValidateRef(ref string) error {
    if len(ref) == 0 {
        return fmt.Errorf("%w: empty ref", ErrInvalidRef)
    }
    if len(ref) > 256 {
        return fmt.Errorf("%w: ref exceeds 256 characters", ErrInvalidRef)
    }
    // 先頭 '-' を禁止する。これを許すと "--upload-pack=..." や "-o" のような
    // git のオプション文字列をユーザー入力からコマンド引数へ注入できてしまう
    // （git argument injection）。git は argv の要素をオプションかオペランドか
    // 先頭バイトだけで判定するため、先頭 '-' の拒否だけで一括して防げる。
    if ref[0] == '-' {
        return fmt.Errorf("%w: ref must not start with '-'", ErrInvalidRef)
    }
    if !refPattern.MatchString(ref) {
        return fmt.Errorf("%w: ref contains disallowed characters", ErrInvalidRef)
    }
    if containsDotDot(ref) {
        return fmt.Errorf("%w: ref must not contain '..'", ErrInvalidRef)
    }
    return nil
}

func containsDotDot(s string) bool {
    for i := 0; i+1 < len(s); i++ {
        if s[i] == '.' && s[i+1] == '.' {
            return true
        }
    }
    return false
}
```

補足: `".."` 禁止は range 記法（`base..head` / `base...head`）をユーザー入力の ref 文字列そのものに
混入させないためである。range 記法は `Spec.Base` / `Spec.Head` を別引数で受け取り `gitio` 内部で
組み立てる設計（上記 argv 表）なので、ユーザーが渡す個々の ref 文字列に `..` が現れる正当な理由はない。
`ValidateRef` は `--base` / `--head` / `--commit` の各フラグ値に対して**フラグ解析の直後**に呼ぶ
（`internal/cli/diff.go` の役割。後述「処理フロー」参照）。

#### Info とメタデータ収集

`Info` は 5 つの git 呼び出しを内部で行う。**個々の呼び出しは独立した `runGit` 実行**であり、
1 つが失敗しても他のフィールドの収集を止めない（原則は「取れる情報は取る」）。

| 収集項目 | git コマンド | 失敗時の扱い |
|---|---|---|
| `Meta.Root` | `rev-parse --show-toplevel` | 失敗（=repo 外）は `Info` 全体のエラーとして返す（呼び出し元が repo 外判定に使う） |
| `Meta.Branch` | `rev-parse --abbrev-ref HEAD` | 失敗（=unborn branch 等）は空文字で許容 |
| `Meta.HeadSHA` | `rev-parse HEAD` | 失敗（=コミットなし）は空文字で許容 |
| `Meta.RemoteURL` | `remote get-url origin` | 失敗（=origin 未設定）は空文字で許容 |
| `Meta.Dirty` | `status --porcelain` | 出力は 1MiB 上限（`perf.MaxBytes` ではなく `Info` 専用の固定 1MiB。ステータス出力は diff 本体と異なり巨大化を想定しないため）。出力が非空なら `Dirty = true`。1MiB 超過はエラーとして `Info` 全体を失敗させる（通常発生しないため許容判定を分岐させない） |

`Meta.Root` の取得のみが repo 判定を兼ねるため、`Info` は内部で `rev-parse --show-toplevel` を
最初に実行し、これが失敗した時点で即座にエラーを返す（残り 4 項目の実行を省略する）。
これにより「git repo 外で `Info` を呼ぶと明確なエラーが返る」という契約を 1 箇所で保証する。

**RemoteURL の credential 除去 参照実装（コピーして使用する）:**

```go
package gitio

import (
    "net/url"
    "regexp"
    "strings"
)

var scpUserPattern = regexp.MustCompile(`^[^@/]+@`)

// schemeUserinfoPattern matches "scheme://userinfo@" so a malformed URL
// that url.Parse rejects can still have its credential portion stripped
// on a best-effort basis (see the parse-failure branch below).
var schemeUserinfoPattern = regexp.MustCompile(`^([A-Za-z][A-Za-z0-9+.-]*://)[^/@]*@`)

// redactRemoteURL strips embedded credentials from a git remote URL.
// Supports both standard URLs (https://user:pass@host/path) and the
// SCP-like syntax git also accepts (git@host:path).
func redactRemoteURL(raw string) string {
    raw = strings.TrimSpace(raw)
    if raw == "" {
        return ""
    }
    if strings.Contains(raw, "://") {
        u, err := url.Parse(raw)
        if err != nil {
            // A malformed URL that still contains "scheme://user:pass@"
            // must not be returned verbatim: RemoteURL is stored in
            // session metadata and can be displayed or exported, so a
            // credential leak here defeats the contract of this
            // function regardless of whether url.Parse can make sense
            // of the rest of the string. Strip everything between
            // "://" and the last '@' before the first remaining '/' on
            // a best-effort basis; if no userinfo-like prefix is found,
            // the string had no credentials to begin with and is safe
            // to return as-is.
            return schemeUserinfoPattern.ReplaceAllString(raw, "$1")
        }
        u.User = nil
        return u.String()
    }
    // SCP-like syntax: "git@host:path" → "host:path"
    if scpUserPattern.MatchString(raw) {
        return scpUserPattern.ReplaceAllString(raw, "")
    }
    return raw
}
```

`Info` はこの `redactRemoteURL` を `remote get-url origin` の出力（末尾改行を `strings.TrimRight` で
除去済み）に適用してから `Meta.RemoteURL` へ格納する。

### 処理フロー（ステップ列挙）

#### A. `internal/cli/diff.go` のフラグ表（基準書 §4.7 準拠）

```text
sentinel diff [--staged | --base <ref> --head <ref> | --commit <sha> | --file <path> | --stdin]
              [--open] [--session <id>] [--list] [--json]
              [--allow-secrets] [--agent <name>] [--task-ref <s>]
```

| フラグ | 型 | 既定値 | 意味 |
|---|---|---|---|
| `--staged` | bool | false | 入力モード: staged diff のみ |
| `--base` | string | "" | 入力モード: range diff の起点 ref。`--head` と対で必須 |
| `--head` | string | "" | 入力モード: range diff の終点 ref。`--base` と対で必須 |
| `--commit` | string | "" | 入力モード: 単一コミットの diff（`git show` 相当） |
| `--file` | string | "" | 入力モード: 指定パスの unified diff ファイルを読む |
| `--stdin` | bool | false | 入力モード: stdin から unified diff を読む |
| `--open` | bool | false | capture 成功後、または `--session <id>` 指定時はその session の存在検証後、viewer を起動してブラウザで開く（Issue F/I 所管の in-process serve + browser open。本書はこのフラグの値と対象 session ID を後続処理へ渡すだけで、起動そのものは実装しない） |
| `--session` | string | "" | 指定 session を再表示する（capture は行わない）。`--list` と併用不可ではないが、`--session` 指定時は `--list` を無視し session 詳細表示を優先する |
| `--list` | bool | false | 既存 session の一覧を表示する（capture は行わない） |
| `--json` | bool | false | 出力を機械可読 JSON にする（stdout は JSON のみ） |
| `--allow-secrets` | bool | false | secret 検出時も capture を継続する override |
| `--agent` | string | "" | `Source.Agent` へ格納（Issue L 用。値の意味論は関与しない） |
| `--task-ref` | string | "" | `Source.TaskRef` へ格納 |

**入力モードの相互排他規則:**

「入力モード」は `--staged` / `(--base かつ --head)` / `--commit` / `--file` / `--stdin` の
5 択（`--base`+`--head` はペアで 1 モード扱い）。フラグ解析後、以下の順で検証する。

1. `--base` と `--head` は**必ず対で指定**する。片方のみの指定は
   `usage: --base and --head must be specified together` を stderr に出し **exit 2**。
2. 上記 5 択のうち **2 つ以上**が同時に指定された場合、
   `usage: only one input mode may be specified (got: --staged, --commit)`
   （実際に指定されたモード名を列挙）を stderr に出し **exit 2**。
3. どれも指定されない場合は「引数なし = uncommitted」（基準書 §4.7）として扱う。
   これは「モード未指定」であり相互排他違反ではない。
4. `--list` または `--session <id>` が指定された場合、入力モードフラグ
   （`--staged` 等）が同時に指定されていてもエラーにはしない。ただし capture は実行せず、
   `--session` を優先し、次に `--list` を実行する（後述「F. `--list` と `--session`」）。
   入力モードフラグは無視する（警告は出さない。単純化のため）。

**入力モードごとの必須/禁止フラグ:**

| 入力モード | git repo 必須 | `--file` / `--stdin` との関係 |
|---|---|---|
| `--staged` | 必須 | 排他 |
| `--base`+`--head` | 必須 | 排他 |
| `--commit` | 必須 | 排他 |
| 引数なし（uncommitted） | 必須 | 排他（`--file`/`--stdin` が指定されていればそちらが優先されるモードになるため、この行は「他モード未指定かつ `--file`/`--stdin` も未指定」の場合にのみ成立） |
| `--file <path>` | 不要 | - |
| `--stdin` | 不要 | - |

#### B. capture パイプライン（基準書 §6 enforcement matrix の順序で実装。番号は実装上の関数呼び出し順）

`internal/cli/diff_capture.go` の `captureDiff` 関数がこの全ステップを直列に実行する。
途中で失敗した場合は原則としてそのステップのエラーを exit code とメッセージへ変換して即座に return する
（後続ステップは実行しない）。例外はステップ 8（secret block）で、これは session を保存**した後**に
block するため、通常のエラーとは扱いが異なる（後述）。

1. **入力取得**: 入力モードに応じて raw バイト列を取得する。
   - `--staged` / `--base`+`--head` / `--commit` / 引数なし(uncommitted) → `gitio.Info` で
     `Meta`（repo root, branch, headSHA, remoteURL, dirty）を取得した上で `gitio.Diff` を呼ぶ。
     `--base` / `--head` / `--commit` の値は `gitio.Diff` を呼ぶ**前**に `gitio.ValidateRef` へ通す。
   - `--file <path>` → `os.ReadFile(path)`。読み込みは `perf.MaxBytes` を超えないよう
     事前に `os.Stat` でサイズを確認し、超過なら読み込まずエラーにする。
   - `--stdin` → `io.LimitReader(stdin, perf.MaxBytes+1)` で読み、超過を検出したらエラー。`stdin` は
     `cli.Run(args []string, stdin io.Reader, stdout, stderr io.Writer) int`（基準書 §4.7）が受け取った
     `io.Reader` をそのまま流用する。`internal/cli` 配下のコードが `os.Stdin` を直接参照することは禁止
     （`os.Stdin` 直接参照は `cmd/sentinel/main.go` の1箇所のみ。Issue A 所有）。
   - `--file` / `--stdin` の場合、後続の repo メタデータ取得は「cwd が git repo 内かどうか」で分岐する
     （後述「G. git repo 外」）。
2. **`diffparse.Parse`**: 取得した raw バイト列を `bytes.NewReader` でラップし、
   `diffparse.Options{}`（ゼロ値 = MaxBytes 200MiB, MaxLineBytes 1MiB のデフォルト）で呼ぶ。
   戻り値 `*diffparse.Diff` が以後の FileMeta 構築・件数集計の元になる。
3. **FileMeta 構築**: `diffparse.Diff.Files`（`[]*diffparse.FileDiff`）を走査し、
   `session.FileMeta` のスライスへ変換する（`Path` / `OldPath` / `ChangeKind` / `Additions` / `Deletions`
   をコピー。`NoiseLabels` / `RiskLabels` はこの時点では未設定＝nil）。
4. **`noise.LabelAll` でラベル付与**: 構築した `[]session.FileMeta` と `*diffparse.Diff` を渡し、
   各要素の `NoiseLabels` / `RiskLabels` を埋める。Issue J は基準書 §8 Wave 順序表のとおり Issue D の
   厳密な前提条件であり（Wave2=C,J → Wave3=D,F）、本ステップは**常に**実行する。
   `noise` パッケージが利用できない、またはラベル付け関数が存在しないことを理由に本ステップを
   スキップする分岐は実装しない。
5. **`perf.Classify`**: `diffparse.Diff` から得た `sizeBytes`（raw バイト列の長さ）、
   `files`（`len(Diff.Files)`）、`changedLines`（`Diff.TotalAdditions + Diff.TotalDeletions`）を渡し、
   `GuardrailsMeta.SizeClass` を決定する。
6. **`secrets.ScanPatch`**: raw バイト列をそのまま渡す（parse 後の構造体ではなく生バイト列を渡す。
   `secrets.ScanPatch` のシグネチャは `func ScanPatch(raw []byte) []Finding` であり raw を要求する）。
   戻り値 `[]secrets.Finding` を `session.SecretFinding` へ変換し `GuardrailsMeta.SecretFindings` に格納する。
   1 件以上あれば `GuardrailsMeta.SecretsBlocked = true`。
7. **`session.Save`**: ここまでに構築した `Session` 構造体（`SchemaVersion=1`、`ID=session.NewID(time.Now())`、
   `CreatedAt=time.Now().UTC()` 等）と raw バイト列を渡して保存する。
   **raw バイト列はステップ 1 で取得したものを一切変更せず（無加工のまま）渡す**
   （ADR-6/ADR-7・R3/R4 の直接的な帰結。parse や整形のために作った中間文字列を保存してはならない）。
   `session.Save` は `.sentinel/` を 0700・`session.json`/`raw.patch` を 0600 で原子的に書き込む
   （Issue C の責務。本 Issue はこの契約を信頼して呼ぶだけで再実装しない）。
   `session.Save` がエラーを返した場合は「save 失敗」としてエラー表に従い処理する（exit 1）。
   **findings があっても session.Save 自体は実行する**（ステップ 6 の `SecretsBlocked` は
   `Session.Guardrails` の一部として保存され、診断のため失われない。基準書 §4.4 block 挙動）。
8. **secret block 判定**: ステップ 6 で `SecretsBlocked == true` かつ `--allow-secrets` 未指定なら、
   session は既に保存済みの状態で、findings サマリと override 手順を stderr に出し **exit 3** で終了する
   （後述「secret block 挙動」）。`--allow-secrets` 指定時は `GuardrailsMeta.SecretsAckAt` に
   `time.Now().UTC()` を設定してから `session.Save` を呼ぶ（つまりステップ 7 の実行前に
   `--allow-secrets` の有無を反映させておく。時系列としてはステップ 6→7 の間に
   「`--allow-secrets` なら `SecretsAckAt` を設定」を挟む形になる。実装上はステップ 6/7/8 を
   1 つの関数内で連続実行して構わない）。
9. **結果出力**: `--json` なら JSON スキーマ（後述）を stdout へ、それ以外は human 出力を stdout へ書く。
   secret block（exit 3）の場合、findings サマリと override 手順は**常に stderr**であり、
   `--json` 指定時でも stdout の JSON 自体は出力する（`secretsBlocked: true` を含む。
   「stdout は JSON のみ」の原則は維持しつつ、block の詳細説明は stderr に分離する）。

**空 diff の扱い**: ステップ 2 の結果 `len(Diff.Files) == 0`（変更ファイルなし）の場合、
ステップ 3 以降を実行せず `no changes to capture` を stderr に出し **exit 0** で終了する。
session は作らない（`session.Save` を呼ばない）。`--json` 指定時も同様に session を作らず、
stdout には何も書かない（空 diff は成功でも session 化対象でもない中立的な結果として扱う）。

#### C. `--json` 出力の完全なスキーマ

`--json` 指定時、capture パス（`--list`/`--session` を伴わない実行）の stdout は
以下のスキーマの JSON **のみ**とする（末尾改行のみ許容。人間向け文言を一切混在させない）。

```json
{
  "sessionId": "20260703T091500Z-a1b2c3",
  "path": ".sentinel/sessions/20260703T091500Z-a1b2c3",
  "files": 5,
  "additions": 42,
  "deletions": 7,
  "sizeClass": "normal",
  "secretsBlocked": false,
  "warnings": [],
  "captureMs": 123
}
```

| フィールド | 型 | 内容 |
|---|---|---|
| `sessionId` | string | `session.NewID` が生成した ID（基準書 §1 の正規表現に一致） |
| `path` | string | `.sentinel/sessions/<id>`。**repo ルートからの相対パス固定**。ローカル絶対パスを出力しない |
| `files` | number | `len(Diff.Files)` |
| `additions` | number | `Diff.TotalAdditions` |
| `deletions` | number | `Diff.TotalDeletions` |
| `sizeClass` | string | `GuardrailsMeta.SizeClass`（`"normal"` \| `"warn"` \| `"large"`） |
| `secretsBlocked` | bool | `GuardrailsMeta.SecretsBlocked` |
| `warnings` | array of string | `diffparse.Diff.Warnings` をそのまま格納（空なら `[]`。`null` にしない） |
| `captureMs` | number | ステップ 1 開始から ステップ 7（`session.Save` 完了）までの経過時間（ミリ秒、`time.Since(start).Milliseconds()`） |

secret block（exit 3）の場合も上記スキーマを stdout へ出す（`secretsBlocked: true` を含む）。
findings の詳細（ruleId 等）は `--json` の stdout スキーマには**含めない**。
詳細は常に stderr の人間向けサマリ（本書「E. secret block 挙動」）でのみ表現する。
これは「stdout は JSON のみ / 人間向けメッセージは stderr」（基準書 §4.7）の原則を、
secret block 時にも一貫させるための規定である。

空 diff（exit 0、session 未作成）の場合、`--json` 指定時でも stdout には何も書かない
（本書「B. capture パイプライン」の「空 diff の扱い」を参照。空 diff は session を持たないため
上記スキーマの `sessionId` を埋められず、スキーマを満たせない出力を出すよりは無出力を選ぶ）。

#### D. human 出力の例文

`--json` を指定しない通常実行時、capture 成功後に stdout へ書く内容（統計サマリ + 再表示コマンド）:

```text
Captured 5 files (+42/-7) into session 20260703T091500Z-a1b2c3
  sizeClass: normal

Reopen with:
  sentinel diff --session 20260703T091500Z-a1b2c3
```

`sizeClass` が `"warn"` または `"large"` の場合、2 行目に一言添える（基準書 R10 の
「warn 以上は viewer 初期表示を全 collapse」への導線として、capture 時点でも注意喚起する）:

```text
Captured 1204 files (+38291/-1027) into session 20260703T091500Z-a1b2c3
  sizeClass: large (viewer will collapse all files by default)

Reopen with:
  sentinel diff --session 20260703T091500Z-a1b2c3
```

`diffparse.Diff.Warnings` が非空の場合、統計サマリの後に `Warnings:` ブロックを追加する
（1 warning につき 1 行、先頭に `  - `）。再表示コマンド案内の前に置く。

再表示コマンドの command phrase は常に `sentinel diff --session <id>` の完全形とし、
要件 doc §1.1 の command phrase 方針（旧 MVP の `open sentinelDiff <session-id>` を
`sentinel diff --session <id>` へ寄せる）と一致させる。

#### E. secret block 挙動（ADR-4 の具体化）

exit 3 時に stderr へ出す内容（human 出力と `--json` 出力の両方でこの stderr 部分は共通）:

```text
sentinel: secrets detected in captured diff (session saved as <id>)

  RULE            PATH                  LINE  MASKED
  github-token    internal/api/auth.go  42    ghp_…(40 chars)
  aws-access-key  deploy/prod.env       3     AKIA…(20 chars)
  ... (2 more findings not shown)

To review anyway, re-run with --allow-secrets, or inspect the session later:
  sentinel diff --session <id> --allow-secrets
```

規則:

- findings は最大 **20 件**まで表形式で表示し、それを超える件数は
  `... (N more findings not shown)` の 1 行で集約する（N = 総件数 - 20）。
- `MASKED` 列は `guardrails/secrets.Mask` の出力をそのまま使う（生値を絶対に表示しない）。
- 表示順は `session.Save` に渡した `SecretFindings` の順（＝ `secrets.ScanPatch` の戻り順）を維持する。
  独自の再ソートは行わない（Issue E の検出順が診断上の意味を持つ可能性があるため）。
- override 手順として `--allow-secrets` の使い方を必ず案内する。
  再表示コマンド例には常に session ID（実際に保存された ID）を埋め込む。

#### F. `--list` と `--session <id>`

`--list`（`internal/cli/diff_list.go` が実装）:

`session.List(sentinelDir)` と `session.ListLegacy(repoRoot)` の両方を呼び、
`[]session.Summary` を `CreatedAt` 降順でマージした 1 本のリストとして表示する
（`session.List` は既に降順、`ListLegacy` も同様に降順を仮定し、単純な 2-way merge で結合する。
`Legacy` フィールドで由来を区別できるため、マージ後に由来別ソートは行わない）。

human 出力の列:

| 列 | 内容 |
|---|---|
| ID | `Summary.ID` |
| created | `Summary.CreatedAt` を `2006-01-02 15:04` 形式（UTC のまま。ローカル時刻へ変換しない） |
| source | `Summary.SourceKind` |
| branch | `Summary.Branch`（空なら `-`） |
| files | `Summary.Files` |
| +/- | `+Additions/-Deletions`（例: `+42/-7`） |
| sizeClass | `Summary.SizeClass` |
| flags | `S`（`SecretsBlocked` が true）と `L`（`Legacy` が true）を連結。両方 false なら `-` |

`--session <id>` を伴う `--list`（両方指定時は「A. フラグ表」規則 4 により `--session` を優先するため、
このケースでは `--list` は実行されない。表は成立しない組み合わせであり実装上の分岐は不要）。

`--session <id>` 単独指定時: `internal/cli/diff_list.go` は次を行う。

1. `guardrails/paths.ValidateSessionID(id)` を呼ぶ。失敗ならエラー表「不正 session id」に従う。
2. `session.Load(sentinelDir, id)` を試し、失敗（NotFound）なら `session.LoadLegacy(repoRoot, id)` を試す
   （新形式優先のフォールバック）。両方失敗した場合はエラー表「session が見つからない」に従う。
3. **存在検証**を行い、見つかった `Session` の要約（`--list` の 1 行と同等の情報）を human 出力する。
4. `--open` が同時指定されていれば、存在検証済みの session ID を Issue F/I が提供する
   in-process serve 起動関数へそのまま渡し、viewer をその session で開く（基準書 §4.7 確定:
   「`--session <id> --open` = 既存 session を in-process serve + browser open で再表示」）。
   実際の HTTP サーバ起動・ブラウザ起動処理そのものは Issue F/I の実装であり、本 Issue は
   `--open` フラグの値と検証済み session ID を渡すところまでを担当する（URL 生成・トークン発行は
   viewer 側の責務）。`--open` 未指定時はこのステップを行わない。
5. `--json` 指定時は `{"sessionId":"<id>","found":true,"legacy":false}` 相当の最小 JSON を返す
   （フル `Session` を JSON dump することは行わない。詳細表示は viewer の役割）。

#### G. git repo 外での `--file` / `--stdin`

`--file` / `--stdin` はステップ 1（入力取得）の後、`gitio.Info(ctx, cwd)` を試みる。

- 成功（=cwd が git repo 内）: 通常の repo 内 capture と同じ扱いで `RepoMeta` を埋める
  （`Root` は `gitio.Info` が返す `Meta.Root`。`.sentinel/` はこの `Root` 配下に作る）。
- 失敗（=cwd が git repo 外、または git バイナリ不在）: **エラーにせず**、以下の縮退動作を行う。
  - `.sentinel/` を **cwd** に作成する（`session.ResolveRoot(cwd)`）。
  - `RepoMeta` は最小構成にする: `Root = cwd`（絶対パスに解決したもの）、
    `Branch` / `HeadSHA` / `RemoteURL` / `BaseRef` / `HeadRef` は空文字、`Dirty = false`、
    **`Scope = "external"`**。
  - `Source.Kind` は `--file` なら `"file"`、`--stdin` なら `"stdin"`（`Source` は基準書 §3.2 の
    既存語彙をそのまま使う。repo 外専用の新しい Kind は作らない）。

git repo が**必須**の入力モード（`--staged` / `--base`+`--head` / `--commit` / 引数なし(uncommitted)）で
`gitio.Info` が失敗した場合は、上記の縮退を行わず、エラー表「not a repo」に従い明確なエラーで終了する
（これらのモードはそもそも git 操作を伴うため、repo 外での実行自体が無意味）。

### エラー処理（エラー種別 × メッセージ × exit code）

| エラー種別 | 発生条件 | stderr メッセージ（例） | exit code |
|---|---|---|---|
| git 不在 | `exec.LookPath("git")` 相当の失敗、または `exec.CommandContext` 実行時に `exec.ErrNotFound` | `sentinel: git executable not found in PATH` | 1 |
| not a repo | git 必須モードで `gitio.Info` の `rev-parse --show-toplevel` が失敗 | `sentinel: not a git repository (or any of the parent directories): <cwd>` | 1 |
| 不正 ref | `gitio.ValidateRef` がエラーを返す（`--base`/`--head`/`--commit` のいずれか） | `sentinel: invalid ref "<value>": <ValidateRef のエラー理由>` | 2 |
| 相互排他違反 | 入力モードフラグが 2 つ以上指定、または `--base`/`--head` の片方のみ | `usage: only one input mode may be specified (got: --staged, --commit)` 等 | 2 |
| タイムアウト | `gitio.Diff`/`gitio.Info` が 60 秒以内に完了しない | `sentinel: git command timed out after 60s` | 1 |
| 出力超過 | git 出力または `--file`/`--stdin` 入力が `perf.MaxBytes` 超過 | `sentinel: diff output exceeds maximum size (200 MiB)` | 1 |
| parse 失敗 | `diffparse.Parse` がエラーを返す（`ErrTooLarge` 以外の構文エラー等） | `sentinel: failed to parse diff: <元エラー>` | 1 |
| save 失敗 | `session.Save` がエラーを返す（ディスク書き込み失敗等） | `sentinel: failed to save session: <元エラー>` | 1 |
| secret block | ADR-4（本書「E. secret block 挙動」） | 上記フォーマット | 3 |
| 空 diff | 変更ファイルなし | `sentinel: no changes to capture` | 0 |
| session 未検出（`--session`） | `session.Load` / `LoadLegacy` 両方失敗 | `sentinel: session not found: <id>` | 1 |
| 不正 session id（`--session`） | `paths.ValidateSessionID` 失敗 | `sentinel: invalid session id: <id>` | 2 |
| `--file` 読み込み失敗 | `os.ReadFile` エラー（存在しない・権限なし等） | `sentinel: failed to read file "<path>": <元エラー>` | 1 |

exit code の割り当ては基準書 §1「exit code」（0=成功 / 1=実行時エラー / 2=usage エラー / 3=secret block）
に厳密に従う。usage エラー（フラグの組み合わせ・値そのものの形式不正）は 2、
それ以外の実行時失敗（環境・入出力・処理失敗）は 1、secret block のみ 3。

### セキュリティ要件（共通 R 参照 + この Issue 固有）

| 要件 | 適用箇所 |
|---|---|
| R1（単一ランタイム・許可サブプロセスのみ） | `internal/gitio` は `git` 以外のバイナリを起動しない。シェル非経由。`exec.CommandContext` のみ |
| R3/R4（raw patch 保全） | capture パイプライン ステップ 7 で raw バイト列を無加工のまま `session.Save` へ渡す。ステップ 1〜6 のどこにも raw を書き換えるコードを置かない |
| R7（境界検証） | `--base`/`--head`/`--commit` は `gitio.ValidateRef` を **`gitio.Diff` 呼び出し前**に必ず通す。`--session` は `paths.ValidateSessionID` を **`session.Load` 呼び出し前**に必ず通す |
| R9（secret block） | capture パイプライン ステップ 6/8 が ADR-4 を実装する唯一の場所。findings の生値を stderr / JSON いずれにも出さない（`Masked` のみ使用） |
| R10（large diff は `perf.Classify` 必須） | capture パイプライン ステップ 5 が必須実行（スキップ不可） |
| 本 Issue 固有: git argument injection 対策 | `ValidateRef` の先頭 `-` 禁止（本書「ValidateRef 参照実装」の注釈）。加えて `Spec.Paths` は必ず `--` の後に置く（argv 組み立て表） |
| 本 Issue 固有: credential 漏洩対策 | `Meta.RemoteURL` は `redactRemoteURL` を通してからしか `session.Save` へ渡る経路がないようにする（`gitio.Info` の戻り値をそのまま使う限り自動的に満たされる） |

## 実装手順（番号付き。ファイル単位で「何を作り、何をテストするか」）

1. **`internal/gitio/gitio.go`**: `SpecKind` / `Spec` / `Meta` / `Diff` / `Info` の型とシグネチャを定義する。
   `runGit` ヘルパー（stdout `io.LimitedReader`、stderr capped writer、タイムアウト合成）を実装する。
   `ErrTimeout` / `ErrOutputTooLarge` / `ErrInvalidRef` をパッケージレベル error として定義する。
   テスト: `t.TempDir()` に `git init` → 1 コミットのヘルパー（`newTestRepo(t) string`）を用意し、
   uncommitted / staged / range / commit の 4 パターンで `Diff` を呼び、期待する unified diff 文字列と
   一致することを確認する（golden 文字列 or 部分文字列マッチ）。
2. **`internal/gitio/argv.go`**: `buildDiffArgv(spec Spec) ([]string, error)` を実装する。
   Kind 別の argv 組み立て表を関数化し、`range` では `Base`/`Head` を `ValidateRef` に通してから
   `base + "..." + head` を組み立てる。`Paths` 非空時は `--` を追加する分岐を実装する。
   テスト: Kind 別の argv 期待値をテーブルテストで検証する（`reflect.DeepEqual` で `[]string` 比較）。
3. **`internal/gitio/validate_test.go` を書きながら `ValidateRef` を実装**（本書「参照実装」をそのまま使用）。
   テスト: 正常系（`main`、`feature/foo`、`HEAD~2`、`v1.2.3`、`abc123`）に加え、
   攻撃入力（`--upload-pack=x`、`-o`、`a..b`、257 文字文字列、空文字、`;rm -rf /`）を全て拒否することを確認する。
   `FuzzValidateRef` を追加し、上記攻撃入力を seed corpus としてコミットする
   （fuzz 自体は CI では実行しない。基準書 §7）。
4. **`internal/gitio/remote.go`**: `redactRemoteURL` を実装する（本書「参照実装」をそのまま使用）。
   テスト: `https://user:token@github.com/x/y.git` → `https://github.com/x/y.git`、
   `git@github.com:x/y.git` → `github.com:x/y.git`、credential なし URL はそのまま、の 3 系統。
5. **`internal/cli/diff.go`**: `stdlib flag.FlagSet` でフラグを定義し、
   相互排他検証（本書「A. フラグ表」の規則 1〜4）を実装する。検証通過後、
   `--list`/`--session` 分岐、それ以外は capture パイプラインへ進む dispatch を書く。
   テスト: フラグの組み合わせパターンを network 経由でなく `Run()` 呼び出しの table-driven で検証する
   （exit code のみでなく stderr の usage メッセージも部分一致で確認する）。
6. **`internal/cli/diff_capture.go`**: `captureDiff` 関数として本書「B. capture パイプライン」の
   9 ステップを実装する。`noise.LabelAll` は Issue J 完了後に必ず利用可能な前提で常時呼び出す
   （スキップ分岐・差し替え機構は設けない）。
   テスト: 空 diff → exit 0・session 未作成、通常 diff → exit 0・session 作成・`FileMeta` 件数一致、
   repo 外 `--stdin` → `Scope: "external"` の session が作成されることを確認する。
7. **`internal/cli/diff_output.go`**: `--json` スキーマと human 出力（統計サマリ・secret block サマリ）
   の整形関数を実装する。テスト: `--json` 出力を `json.Unmarshal` で構造体に戻し、
   フィールド名・型が本書「`--json` 出力の完全なスキーマ」と一致することを確認する。
8. **`internal/cli/diff_list.go`**: `--list` のマージ表示と `--session <id>` の存在検証を実装する。
   テスト: `session.List` と `session.ListLegacy` それぞれ 1 件ずつ用意し、
   マージ後の順序（`CreatedAt` 降順維持）を確認する。
9. **secret fixture 生成ヘルパー**（`internal/cli/diff_test.go` 内、テスト専用非公開関数）:
   secret 文字列は**リテラルで書かず文字列連結で構築する**（GitHub の push protection・
   secret scanning に本リポジトリ自体が引っかかることを避けるため。基準書には明記されないが
   OSS 公開リポジトリという前提から導かれる実務上の要請）。
   例: `"ghp_" + strings.Repeat("a", 40)` のように、パターンに合致するが実在しない値を組み立てる。
10. **`internal/cli/diff_test.go` 本体**: 「テスト計画」章の全ケースを table-driven で実装する。
    `Run(args []string, stdin io.Reader, stdout, stderr io.Writer) int` を経由して呼び、標準出力・標準エラー・exit code の
    3 点を検証する。git 統合が必要なケースは `t.TempDir()` に実 repo を作るヘルパーを共有する
    （`internal/gitio` のテストヘルパーと重複する場合、`internal/cli` 側に独立してコピーしてよい。
    テストヘルパーの共有パッケージ化は本 Issue のスコープ外とする）。
11. **`internal/cli/cli.go` への統合**: `diff` サブコマンド名を dispatch 表に追加する
    （Issue A が用意した stub があればそれを置き換える）1 行changesのみ。
12. **`gofmt` / `go vet` / `golangci-lint run` / `go test -race -cover ./internal/gitio/... ./internal/cli/...`**
    を実行し、基準書 §7 のゲートを通すことを確認する。

## テスト計画（必須テストケース表: テスト名 / 入力 / 期待結果。攻撃ケースを含む）

### internal/gitio（実 git repo を使う統合テスト。`t.TempDir()` + `git init` + 1 commit ヘルパー）

| テスト名 | 入力 | 期待結果 |
|---|---|---|
| `TestDiff_Uncommitted` | repo に未 staged 変更を作り `Spec{Kind: "uncommitted"}` | 変更内容を含む unified diff が返る |
| `TestDiff_Staged` | `git add` 済み変更を作り `Spec{Kind: "staged"}` | staged 分のみの unified diff が返る |
| `TestDiff_Range` | 2 コミット作成し `Spec{Kind: "range", Base: c1, Head: c2}` | `base...head` の 3 点 diff が返る（merge-base 起点） |
| `TestDiff_Commit` | 1 コミットの SHA を `Spec{Kind: "commit", Commit: sha}` | コミットメッセージを含まない diff 本文のみが返る |
| `TestDiff_PathsAfterDoubleDash` | `Spec{..., Paths: []string{"a.txt"}}` | argv に `--` `a.txt` がこの順で含まれる（argv 検証） |
| `TestValidateRef_RejectsUploadPackInjection` | `"--upload-pack=x"` | エラー（`ErrInvalidRef`） |
| `TestValidateRef_RejectsShortFlag` | `"-o"` | エラー |
| `TestValidateRef_RejectsDotDot` | `"a..b"` | エラー |
| `TestValidateRef_RejectsTooLong` | 257 文字の英数字文字列 | エラー |
| `TestValidateRef_AcceptsValidRefs` | `"main"`, `"feature/x"`, `"HEAD~2"`, `"v1.2.3"` | エラーなし |
| `TestDiff_Timeout` | `context.WithTimeout` を極短時間（例: 1ns）に設定して呼ぶ、または擬似的に遅延するテスト用 git 代替（`PATH` を差し替えてスリープするスクリプトを git として実行させる） | `ErrTimeout` を含むエラーが返る |
| `TestDiff_OutputTooLarge` | `perf.MaxBytes` を下回るテスト専用の小さい上限を注入できるようにした内部関数（`runGit` を直接呼ぶ内部テスト）で、上限を超えるダミー出力を返すコマンドを実行 | `ErrOutputTooLarge` を含むエラーが返り、プロセスが kill される |
| `TestInfo_OutsideRepo` | git repo でない一時ディレクトリで `Info` を呼ぶ | エラーが返る（`Meta.Root` 取得失敗） |
| `TestInfo_NoRemote` | origin 未設定の repo | `Meta.RemoteURL == ""`、エラーにはならない |
| `TestInfo_Dirty` | 未コミット変更がある repo | `Meta.Dirty == true` |
| `TestRedactRemoteURL_HTTPSWithCredentials` | `"https://user:token@github.com/x/y.git"` | `"https://github.com/x/y.git"` |
| `TestRedactRemoteURL_SCPSyntax` | `"git@github.com:x/y.git"` | `"github.com:x/y.git"` |
| `FuzzValidateRef` | seed corpus に上記攻撃入力を含める | パニックしない（クラッシュゼロ）。CI では通常テストとしては実行せず存在確認のみ |

### internal/cli（`Run()` 経由の table-driven テスト）

| テスト名 | 入力 | 期待結果 |
|---|---|---|
| `TestRun_MutuallyExclusiveFlags` | `["diff", "--staged", "--commit", "abc"]` | exit 2、stderr に usage メッセージ |
| `TestRun_BaseWithoutHead` | `["diff", "--base", "main"]` | exit 2、stderr に `--base and --head must be specified together` 相当 |
| `TestRun_EmptyDiff` | uncommitted 差分がない repo で `["diff"]` | exit 0、stderr に `no changes to capture`、session 未作成 |
| `TestRun_SecretBlockedBySearchFixture` | 文字列連結で構築した secret 入り diff を `--stdin` で渡す | exit 3、stderr に findings サマリと override 手順、session は保存されている（`session.List` で確認） |
| `TestRun_AllowSecretsOverride` | 同上 fixture + `--allow-secrets` | exit 0、`GuardrailsMeta.SecretsAckAt` が設定されている |
| `TestRun_JSONSchema` | 通常 diff + `--json` | stdout が `--json` 出力の完全なスキーマ（本書該当節）と一致する JSON。stdout に人間向け文言が混在しない |
| `TestRun_StdinOutsideRepo` | git repo でない `t.TempDir()` を cwd にして `--stdin` | exit 0、`RepoMeta.Scope == "external"`、`.sentinel/` が cwd 直下に作られる |
| `TestRun_InvalidRefRejected` | `["diff", "--base", "--upload-pack=x", "--head", "main"]` | exit 2（`ValidateRef` エラーが usage エラーとして扱われる） |
| `TestRun_List_MergesLegacyAndCurrent` | 新形式 session 1 件 + legacy session 1 件を用意して `["diff", "--list"]` | 両方が `CreatedAt` 降順でマージ表示される。`flags` 列に `L` が legacy 側のみ付く |
| `TestRun_SessionNotFound` | 存在しない ID で `["diff", "--session", "20260101T000000Z-000000"]` | exit 1、stderr に `session not found` |
| `TestRun_InvalidSessionID` | `["diff", "--session", "../../etc/passwd"]` | exit 2、stderr に `invalid session id` |
| `TestRun_CommitModeStripsMessage` | 特徴的な文字列をコミットメッセージに持つコミットを `--commit <sha>` で capture | 保存された `raw.patch` にコミットメッセージ文字列が含まれない |

## 受け入れ基準（Definition of Done）

- 基準書 §7 の CI ゲート（`gofmt`、`go vet`、`golangci-lint run`、`go test -race -cover`、`govulncheck`）を
  `internal/gitio` と `internal/cli` の変更差分について全通過する。
- `internal/gitio` と `internal/cli/diff.go` の新規コードが line coverage 80% 以上（基準書 §7）。
- 新規依存ゼロ（`go.mod` に third-party モジュールを追加しない）。
- 「テスト計画」章の全テストケースが実装され、パスする。
- `sentinel diff`（引数なし）を任意の git repo で実行すると、uncommitted 差分が session 化され、
  human 出力に統計サマリと `sentinel diff --session <id>` 案内が表示される。
- secret 入り diff を capture すると exit 3 で終了し、`--allow-secrets` で解除できる（ADR-4 の
  end-to-end 動作確認）。
- `--json` の出力が本書のスキーマと完全一致し、`jq` 等で機械的にパース可能である。
- ref インジェクション攻撃文字列（`--upload-pack=`、`-o` 等）が `gitio.ValidateRef` で確実に拒否される。

## 検証コマンド

```bash
gofmt -l ./internal/gitio ./internal/cli
go vet ./internal/gitio/... ./internal/cli/...
golangci-lint run ./internal/gitio/... ./internal/cli/...
go test -race -cover ./internal/gitio/... ./internal/cli/...
govulncheck ./internal/gitio/... ./internal/cli/...

# 手動確認例（任意の git repo 内で）
go run ./cmd/sentinel diff
go run ./cmd/sentinel diff --staged --json
go run ./cmd/sentinel diff --list
```

## 禁止事項（共通リスト + Issue 固有）

基準書 §5「全 Issue 共通の禁止事項」を再掲する（本 Issue にも適用）:

| 禁止 | 代替 |
|---|---|
| go.mod への依存追加 | stdlib のみ |
| `exec.Command("sh", "-c", …)` / 文字列結合コマンド | 固定 argv の `exec.CommandContext` |
| `bufio.Scanner` で diff/patch を読む | `bufio.Reader.ReadString('\n')` |
| `math/rand` による ID・token 生成 | `crypto/rand`（`session.NewID` が既に担うため本 Issue で新規に ID 生成コードを書く場面は基本的にない） |
| `http.FileServer(http.Dir(...))` | 該当なし（本 Issue は HTTP を扱わない） |
| 0644 での session 書き込み | `session.Save` に委譲（本 Issue 内で直接ファイル書き込みしない） |
| 検証なしで git 引数へユーザー入力 | `ValidateRef` + `--` 区切り |
| ローカル絶対パスの export 出力 | 該当なし（本 Issue は export を実装しない。ただし `--json` の `path` フィールドは
  `.sentinel/sessions/<id>` という repo 相対パスであり、絶対パスを出力しない） |
| `time.Now()` のローカル時刻保存 | `time.Now().UTC()` |
| fmt.Sprintf での HTML/URL 組み立て | 該当なし（本 Issue は HTML/URL を組み立てない） |

Issue D 固有の禁止事項:

| 禁止 | 理由 |
|---|---|
| `gitio.Diff` / `gitio.Info` を経由しない `exec.Command` の直接呼び出しを `internal/cli` 内に書くこと | git 呼び出し経路を一元化する設計原則（タイムアウト・出力上限・引数検証の抜け穴を防ぐ） |
| secret findings の生値を stderr・`--json` 出力・ログのいずれかに書くこと | R9。`Masked` のみ使用可 |
| capture パイプラインのステップ順序を入れ替える、または一部を省略すること（ラベル付与の一時的スキップを除く） | 基準書 §6 enforcement matrix が定める固定順序。`perf.Classify` と `secrets.ScanPatch` は常に実行必須 |
| raw バイト列に対する正規化・改行コード変換・trailing whitespace 除去などの「親切な」前処理 | ADR-6/ADR-7・R3/R4。raw.patch は入力そのものでなければならない |
| secret 入り diff テストケースをリテラル文字列としてソースに埋め込むこと | OSS 公開リポジトリでの secret scanning 誤検知回避。文字列連結で構築する |

## 未決事項

なし。以下は確定済みで本文へ反映済み。

- **`noise.LabelAll` の必須実行**: Issue J は Issue D の厳密な前提条件（基準書 §8 Wave 順序表:
  Wave2=C,J → Wave3=D,F）。capture パイプラインは常に `noise.LabelAll` を呼び、未実装時のスキップ
  分岐は存在しない（本書「B. capture パイプライン」ステップ 4）。
- **`--session <id>` と `--open` の組み合わせ**: `--session <id> --open` は既存 session を
  in-process serve + browser open で再表示する（基準書 §4.7 確定）。`--session` 指定時も `--open`
  が有効であり、capture は行わず指定 session をそのまま viewer に渡す。起動そのものの実装は
  Issue F/I の管轄のままだが、`internal/cli/diff.go` は `--open` フラグの値を常に後続処理へ渡す
  （本書「F. `--list` と `--session`」参照）。

## 参考（要件 doc の該当節、関連 Issue、基準書の節番号）

- 要件 doc §6.1「差分入力・セッション化」（unified diff 入力、session 保存、raw patch 保持、
  メタデータ保存、agent 出力アダプタ、command phrase の P0/P1 要件）
- 要件 doc §1.1「名称とコマンド体系」（`sentinel diff` の位置づけ）
- 要件 doc §6.6「local-first / security」（no telemetry、secret redaction の P0/P1 要件）
- 基準書 §0 ADR-4（secret block）、ADR-6（raw.patch 別ファイル）、ADR-7（表示モデル非永続化）
- 基準書 §4.3（`internal/gitio` API 契約）、§4.7（CLI 契約）
- 基準書 §5（R1/R3/R4/R7/R9/R10 のセキュリティ標準、禁止事項表）
- 基準書 §6（Guardrail enforcement matrix、capture 行）
- 基準書 §8（Issue D の行。依存: B, C, E(, J: ラベル付与)）
- 関連 Issue: B（`internal/diffparse`）、C（`internal/session`）、E（`internal/guardrails/*`）、
  J（`internal/noise`、未決事項 1）、F/I（viewer 起動・`--open` の消費者、未決事項 2）、
  L（`internal/agentlog`、capture パイプラインの再利用者）
