> **親**: #3 / **Wave**: 1 / **依存（先行必須）**: #9
> **必読**: 実装前に Epic #1 の「共通アーキテクチャ基準書」を必ず読むこと。本設計書は基準書に従属する。

---

# Issue B 設計書: Foundation — Unified diff parser producing the file/hunk/line display model

- Issue タイトル: Foundation: Unified diff parser producing the file/hunk/line display model（親: #3）
- 準拠: Sentinel 共通アーキテクチャ基準書 v1.0（以下「基準書」）§8 Issue B 行
- 実装 Wave: Wave1（A の完了後、E と並列）

## 背景 / 目的

Sentinel は raw patch をそのままバイト列で保存し（ADR-6）、表示用の file/hunk/line モデルは
永続化せず毎回 raw.patch から再計算する（ADR-7）。この再計算を担う唯一の場所が
`internal/diffparse` である。

`internal/diffparse` は Sentinel 全体で「unified diff テキストを構造化データへ変換する」処理の
単一の真実源（single source of truth）になる。CLI の capture 表示、viewer の API 応答、
Markdown export、noise/risk 判定（Issue J）は、すべてこのパッケージが返す `*Diff` を経由する。
parser がここで見落とした情報は、システムのどこにも復元できない。

要件 doc §6.1「raw patch保持」「unified diff入力」、§11「raw patchと表示モデルを分ける」が
本 Issue の直接の根拠である。要件 doc の元記述（旧MVP `diffParser.js`）は仕様の参考のみとし、
コードは採用しない（基準書 ADR-3）。

本 Issue は**設計のみ**を対象とし、実装は行わない。実装エージェントは本書の記述だけで
`internal/diffparse` を完成させられなければならない。

## スコープ（やること）

| 項目 | 内容 |
|---|---|
| 公開 API | 基準書 §4.1 のシグネチャを一字一句そのまま実装する（`Parse` / `Options` / `Diff` / `FileDiff` / `Hunk` / `Line` / `ChangeKind` / `LineKind`） |
| ヘッダ解析 | `diff --git` 行とその後に続く拡張ヘッダ行（mode / rename / copy / similarity / index / binary / submodule）を全種認識する |
| C クオートパスのデコード | `unquoteGitPath` を実装し、`"a/日本語 ファイル.txt"` のような形式を正しい UTF-8 文字列へ戻す |
| hunk 解析 | `@@ ... @@` ヘッダの正規表現マッチ、`OldNo`/`NewNo` の割り当て、`\ No newline at end of file` の扱い |
| ChangeKind 導出 | ヘッダ情報から `ChangeKind` を一意に決定する優先順位ロジック |
| 前置テキスト・破損入力の許容 | `git show` のコミットメッセージ等の前置テキストを読み飛ばし、ファイル区切り後の不明行は `Diff.Warnings` に集約して処理を継続する |
| サイズ制限 | `Options.MaxBytes` / `Options.MaxLineBytes` のカウンティング・打ち切り実装 |
| sentinel error | `ErrTooLarge` 等のパッケージレベル error 変数を定義する |
| テスト | golden ファイル方式の table-driven テスト最低16ケース、`FuzzParse`、ベンチマーク |

## スコープ外（やらないこと・他 Issue の所有物）

| 項目 | 理由 / 所有 |
|---|---|
| ファイル・stdin・`git diff` からのバイト列取得 | Issue D（`internal/gitio`, `internal/cli/diff.go`）所有。本パッケージは `io.Reader` を受け取るだけで、その出所を一切知らない |
| session への保存・raw.patch の SHA-256 計算 | Issue C（`internal/session`）所有 |
| word-level（トークン単位）の差分強調 | Issue H（`internal/intraline`）所有。本パッケージは `Line.Content` という「1行分の生テキスト」を提供するところまで |
| noise/risk ラベル付け（generated file 検出、format-only 推定等） | Issue J（`internal/noise`）所有。本パッケージは `ChangeKind` と `Line` 列挙までを提供する |
| viewer API レスポンスの JSON 形状（`k`/`c`/`on`/`nn` 等の短縮キー） | Issue F 所有。本パッケージの `Line.Kind`/`Content`/`OldNo`/`NewNo` を変換する層は viewer 側にある |
| secret 検出 | Issue E（`internal/guardrails/secrets`）所有。本パッケージは raw バイト列に一切の検閲を行わない（ADR-6 の byte-for-byte 保全と矛盾するため） |
| 構文ハイライト | Issue H 所有 |

## 依存関係

| 依存先 | 内容 |
|---|---|
| Issue A（ブロック元） | `go.mod`（module `github.com/Saber5656/Sentinel`, `go 1.24`）、`internal/` ディレクトリ構成、CI ゲート設定一式 |
| 他 internal パッケージへの依存 | **禁止**（基準書 §2「純粋層の依存規則」: `guardrails/*` と `diffparse` は他の internal パッケージへ依存禁止）。import してよいのは Go 標準ライブラリのみ |
| 本パッケージに依存する側 | `internal/cli`, `internal/viewer`, `internal/intraline`, `internal/noise`, `internal/export`（基準書 §2 の下向き依存図）。これらへの後方互換を破壊する変更は本 Issue のスコープ外（別途合意が必要） |

## 所有するファイル・パッケージ（新規作成する全ファイルの一覧）

| パス | 内容 |
|---|---|
| `internal/diffparse/diffparse.go` | 公開型定義（`Options`, `Diff`, `FileDiff`, `Hunk`, `Line`, `ChangeKind`, `LineKind`）と `Parse` のエントリポイント |
| `internal/diffparse/header.go` | `diff --git` 行と拡張ヘッダ行の解析（mode/rename/copy/similarity/index/binary/submodule） |
| `internal/diffparse/quote.go` | `unquoteGitPath` とパス prefix 除去 |
| `internal/diffparse/hunk.go` | hunk header 正規表現、hunk 本文の行解析、`OldNo`/`NewNo` 割り当て |
| `internal/diffparse/errors.go` | sentinel error 変数一覧 |
| `internal/diffparse/diffparse_test.go` | golden ファイル駆動の table-driven テスト、エラーケース、境界値テスト |
| `internal/diffparse/fuzz_test.go` | `FuzzParse` と seed corpus 登録 |
| `internal/diffparse/bench_test.go` | 10MiB 合成入力のベンチマーク |
| `internal/diffparse/testdata/*.patch`, `internal/diffparse/testdata/*.json` | golden ファイルペア（テスト計画節で列挙） |
| `internal/diffparse/testdata/fuzz/FuzzParse/*` | fuzz seed corpus |

## 設計

### データ構造 / API（Go シグネチャ。基準書 §4.1 との対応を明記）

以下は基準書 §4.1 の**確定シグネチャそのもの**である。フィールド名・型・順序を変更しない。
コメントは本書での補足であり、実装時にコードコメントとして残してよい。

```go
package diffparse

import (
    "bufio"
    "errors"
    "io"
)

// Options は Parse の挙動を制御する。ゼロ値は「デフォルト値を使う」ことを意味する。
type Options struct {
    // MaxBytes は読み取り総バイト数の上限。0 の場合はデフォルト値 200 MiB
    // （200 * 1024 * 1024）を使う。超過したら ErrTooLarge を返す。
    MaxBytes int64
    // MaxLineBytes は1行あたりの上限バイト数。0 の場合はデフォルト値 1 MiB
    // （1 * 1024 * 1024）を使う。超過した行は MaxLineBytes で打ち切り、
    // Diff.Warnings に記録して処理を継続する（エラーにはしない）。
    MaxLineBytes int
}

// Parse は unified diff テキストを構造化する。r から EOF まで読み切る。
// 空入力（0バイト）に対しては空の *Diff を返し、エラーは返さない。
func Parse(r io.Reader, o Options) (*Diff, error)

// ChangeKind はファイル単位の変更種別。
type ChangeKind string

const (
    ChangeAdded     ChangeKind = "added"
    ChangeDeleted   ChangeKind = "deleted"
    ChangeModified  ChangeKind = "modified"
    ChangeRenamed   ChangeKind = "renamed"
    ChangeCopied    ChangeKind = "copied"
    ChangeBinary    ChangeKind = "binary"
    ChangeMode      ChangeKind = "mode"
    ChangeSubmodule ChangeKind = "submodule"
)

// LineKind は hunk 内の1行の種別。文字コードは unified diff の行頭記号と一致させる。
type LineKind byte

const (
    Context   LineKind = ' '  // 変更なしのコンテキスト行
    Add       LineKind = '+'  // 追加行
    Del       LineKind = '-'  // 削除行
    NoNewline LineKind = '\\' // "\ No newline at end of file" マーカー行
)

// Diff は入力全体の解析結果。
type Diff struct {
    Files          []*FileDiff
    TotalAdditions int
    TotalDeletions int
    // Warnings は復旧可能な異常の説明文（人間可読、英語）。
    // 不正な hunk header の読み飛ばし、MaxLineBytes 超過行の打ち切り等を記録する。
    // 個数の上限はない（巨大化を避けたい場合は呼び出し側が別途丸める）。
    Warnings []string
}

// FileDiff は1ファイル分の変更。
type FileDiff struct {
    // OldPath, NewPath は git の "a/" "b/" prefix を除去した repo 相対パス。
    // 対応する側が存在しない場合（added の OldPath、deleted の NewPath）は "" とする。
    OldPath, NewPath string
    ChangeKind       ChangeKind
    OldMode, NewMode string // 例 "100644"。不明なら ""
    SimilarityIndex  int    // rename/copy の類似度(%)。該当なしは 0
    IsBinary         bool
    Hunks            []*Hunk
    Additions, Deletions int
}

// Hunk は1つの "@@ ... @@" ブロック。
type Hunk struct {
    OldStart, OldCount, NewStart, NewCount int
    // SectionHeading は "@@ ... @@" 行の "@@" 後に続く任意テキスト
    // （例 "@@ -1,5 +1,7 @@ func foo()" の "func foo()" 部分）。前後の空白は削除する。
    SectionHeading string
    Lines          []Line
}

// Line は hunk 内の1行。
type Line struct {
    Kind LineKind
    // Content は先頭マーカー（'+'/'-'/' '/'\\'）を1文字だけ除いた本文。
    // 行末の '\n' は含まない。'\r' は含む（後述「読み取り規則」参照）。
    Content string
    OldNo int // 0 = 該当なし（Add 行など旧側に存在しない行）
    NewNo int // 0 = 該当なし（Del 行など新側に存在しない行）
}

var (
    // ErrTooLarge は Options.MaxBytes を超えて読み取ろうとしたときに返す。
    ErrTooLarge = errors.New("diffparse: input exceeds MaxBytes limit")
)
```

型定義は上記1ファイル（`diffparse.go`）に集約してよい。実装を複数ファイルへ分割する場合も
`package diffparse` は変えない。

### デフォルト値の定数化

`Options` のゼロ値解釈をコード上に明示するため、以下の非公開定数を `diffparse.go` に置く。

```go
const (
    defaultMaxBytes     int64 = 200 * 1024 * 1024 // 200 MiB
    defaultMaxLineBytes int   = 1 * 1024 * 1024    // 1 MiB
)

func (o Options) maxBytes() int64 {
    if o.MaxBytes <= 0 {
        return defaultMaxBytes
    }
    return o.MaxBytes
}

func (o Options) maxLineBytes() int {
    if o.MaxLineBytes <= 0 {
        return defaultMaxLineBytes
    }
    return o.MaxLineBytes
}
```

`<= 0` を「未指定」として扱う（負値の明示指定を許容する仕様ではない。負値は誤指定とみなし
デフォルトへフォールバックする。これにより呼び出し側のゼロ値・誤設定の両方が安全側に倒れる）。

### 読み取り規則（bufio.Reader 固定）

**`bufio.Scanner` は使用禁止**とする（基準書 §5「全 Issue 共通の禁止事項」表、
基準書 §4.1「必須挙動」に明記済み）。理由:

`bufio.Scanner` の `Scan()` は内部バッファの既定上限が 64 KiB
（`bufio.MaxScanTokenSize = 64 * 1024`）であり、`Buffer()` で上限を引き上げない限り、
1行が 64 KiB を超えると `bufio.ErrTooLong` を返して**それ以降のスキャンが継続不能**になる。
diff の1行（特に minified JS の1行差分や生成された JSON の1行差分）はこの上限を容易に超え得る。
`Scanner` を使うと「本来は `Options.MaxLineBytes` で打ち切って警告を出し処理を継続する」
という要求（本書の要件10参照）を満たせず、パッケージ全体が silent に壊れる。
`bufio.Reader.ReadString('\n')` は1行の長さに上限がなく、呼び出し側が任意の長さで
打ち切り判断を行えるため、この問題が起きない。

読み取りの参照実装:

```go
func newLineReader(r io.Reader, maxBytes int64) *lineReader {
    return &lineReader{
        br:       bufio.NewReader(r),
        maxBytes: maxBytes,
    }
}

type lineReader struct {
    br       *bufio.Reader
    maxBytes int64
    read     int64 // これまでに読んだ総バイト数
    lineNo   int   // raw.patch 内の行番号。1始まり。次に返す行の番号
}

// readLine は1行を返す。行末の '\n' は除去済み。'\r' は Content の一部として保持する
// （下記「行末の扱い」参照）。最終行に '\n' が無くても line と io.EOF を同時に返す。
func (lr *lineReader) readLine() (line string, err error) {
    raw, err := lr.br.ReadString('\n')
    if len(raw) == 0 && err != nil {
        return "", err // 純粋な EOF。行データなし
    }
    lr.read += int64(len(raw))
    lr.lineNo++
    if lr.maxBytes > 0 && lr.read > lr.maxBytes {
        return "", ErrTooLarge
    }
    line = strings.TrimSuffix(raw, "\n")
    if err == io.EOF {
        return line, io.EOF // line を先に処理してよい。次回呼び出しは無い想定
    }
    if err != nil {
        return "", err // io.EOF 以外の読み取りエラーはそのまま伝播
    }
    return line, nil
}
```

呼び出し側のループ雛形:

```go
for {
    line, err := lr.readLine()
    if line != "" || err == nil {
        // line を処理する
    }
    if err == io.EOF {
        break
    }
    if err != nil {
        if errors.Is(err, ErrTooLarge) {
            return nil, ErrTooLarge
        }
        return nil, fmt.Errorf("diffparse: read failed: %w", err)
    }
}
```

#### 行末の扱い（raw 忠実性）

`readLine` は `\n` のみを除去し、`\r` は **`Content` に含めたまま保持する**。
これは CRLF 入力（Windows 由来の diff 等）で `\r` を silent に消してしまうと、
raw.patch の再パース時に元の見た目（末尾の見えない `\r`）を再現できなくなるためである。
`\r` を除去して表示するかどうかは表示側（viewer / export）の責務であり、
本パッケージは「行内容をそのまま渡す」ことだけを保証する。

ヘッダ行の照合（`diff --git ` 等の prefix マッチ）や hunk header の正規表現マッチは、
`\r` が末尾に付いていても誤動作しないよう、**マッチ判定の直前でのみ** `\r` を許容する形にする
（例: 正規表現の末尾を `\r?$` にする、または `strings.HasPrefix` の判定後に残り文字列から
`\r` をトリムしてから使う）。ただし `Line.Content` へ格納する値そのものからは `\r` を削らない。

### C クオートされたパスのデコード（`unquoteGitPath`）

git は診断出力・patch 生成時、パスに非 ASCII 文字や特殊文字（ダブルクオート、バックスラッシュ、
タブ、改行等）が含まれると、パス全体をダブルクオートで囲み、内部をエスケープする
（"C style quoting"）。例:

```
diff --git "a/\346\227\245\346\234\254\350\252\236.txt" "b/\346\227\245\346\234\254\350\252\236.txt"
```

これは `日本語.txt` の UTF-8 バイト列を8進エスケープしたものである。`--- a/...` `+++ b/...` 行や
`rename from`/`rename to`/`copy from`/`copy to` の値も同じ形式でクオートされ得る。

参照実装（コピーして使用する）:

```go
// unquoteGitPath は git のC-style quoted pathをデコードする。
// 入力が `"` で始まり `"` で終わる場合のみクオート解除を行い、それ以外は
// 変更せずそのまま返す（git は quoting が不要な場合は quote しないため）。
func unquoteGitPath(s string) string {
    if len(s) < 2 || s[0] != '"' || s[len(s)-1] != '"' {
        return s
    }
    inner := s[1 : len(s)-1]
    var buf bytes.Buffer
    for i := 0; i < len(inner); i++ {
        c := inner[i]
        if c != '\\' {
            buf.WriteByte(c)
            continue
        }
        i++
        if i >= len(inner) {
            // 末尾が不正な '\' で終わっている。壊れた入力として '\' をそのまま出力する。
            buf.WriteByte('\\')
            break
        }
        switch inner[i] {
        case '"':
            buf.WriteByte('"')
        case '\\':
            buf.WriteByte('\\')
        case 't':
            buf.WriteByte('\t')
        case 'n':
            buf.WriteByte('\n')
        default:
            // 8進エスケープ \NNN（3桁固定）を試みる。
            if isOctalDigit(inner[i]) && i+2 < len(inner) &&
                isOctalDigit(inner[i+1]) && isOctalDigit(inner[i+2]) {
                v := (int(inner[i]-'0') << 6) | (int(inner[i+1]-'0') << 3) | int(inner[i+2]-'0')
                buf.WriteByte(byte(v))
                i += 2
            } else {
                // 未知のエスケープ。バックスラッシュを捨て文字だけ出力する
                // （壊れた入力でも読める部分を返す方針。本パッケージ全体の復旧優先原則に合わせる）。
                buf.WriteByte(inner[i])
            }
        }
    }
    return buf.String()
}

func isOctalDigit(b byte) bool {
    return b >= '0' && b <= '7'
}
```

8進エスケープは常に3桁固定（`\NNN`）で出現する（git の実装がそう出力するため）。
2桁以下しか続かない場合は「壊れた入力」として扱い、上記の `default` 分岐でバックスラッシュを
捨てて文字だけを出力する（エラーにしない。復旧優先の原則、本書の要件8参照）。

#### `a/` `b/` prefix 除去規則

`unquoteGitPath` でデコードした後（クオートされていないパスはデコード不要でそのまま）、
以下の規則で prefix を除去して `FileDiff.OldPath` / `NewPath` に格納する:

```go
// stripGitPathPrefix は "a/" または "b/" の2文字 prefix を除去する。
// prefix が無い場合はそのまま返す（例: /dev/null、または --no-prefix 生成物への耐性）。
func stripGitPathPrefix(p string) string {
    if len(p) >= 2 && (p[:2] == "a/" || p[:2] == "b/") {
        return p[2:]
    }
    return p
}
```

`/dev/null` はどの prefix にもマッチしないため `stripGitPathPrefix` を素通りする。
`/dev/null` を検出した場合の扱いは後述「`--- `/`+++ ` 行の解析」を参照。

`diff --git a/x b/y` 行のパース手順:

1. 行が `diff --git ` (末尾スペース込み、10文字) で始まることを確認する。
2. 残り文字列を空白区切りで "old 側トークン" と "new 側トークン" に分割する必要があるが、
   パスそのものに空白を含み得るため単純な `strings.Fields` は使えない。以下の手順で分割する:
   - 残り文字列の先頭が `"` の場合、対応する閉じ `"` までを old 側トークンとする
     （閉じクオート内の `\"` はエスケープなのでクオート終端とみなさない。
     `unquoteGitPath` と同じ要領でバックスラッシュの次の1文字を読み飛ばしながら走査する）。
   - 先頭が `"` でない場合、次の単一スペース文字までを old 側トークンとする。
   - 残った文字列の先頭からも同じ規則で new 側トークンを取る（クオートされていれば `"..."`
     全体、されていなければ残り全部）。
   - このアルゴリズムは「old/new 双方とも `a/` `b/` prefix を持つ通常ケース」と
     「一方または両方がクオートされたケース」を両方処理できる。両トークンが取得できない
     （空白区切りが見つからずクオートも無いのに1トークンしか取れない等）場合は、
     この行を「解析不能な `diff --git` 行」として `Diff.Warnings` に追記し、
     フォールバックとして行全体を空白1個で2分割した結果を使う（最善努力。要件8の復旧優先）。
3. 各トークンに `unquoteGitPath` を適用し、その後 `stripGitPathPrefix` を適用する。
4. 結果を暫定の `OldPath`/`NewPath` とする（後続の `--- `/`+++ `/`rename`/`copy` 行で
   より正確な値に上書きされ得る。優先順位は後述）。

`diff --git` 行のパス確定値は**暫定値**であり、`--- a/x` `+++ b/y` 行が続けば
そちらの値で上書きする（`---`/`+++` は個別にクオート・エスケープされるため、より正確なことがある）。
`--- `/`+++ ` 行が存在しない変更種別（例: mode のみの変更、binary 変更で
`GIT binary patch` のみが続くケース）では `diff --git` 行の値を最終値として使う。

### 認識するヘッダ全種

`diff --git` 行の直後から、次の `diff --git` 行または入力終端までの範囲を「1ファイルブロック」
とする。ファイルブロック内で認識すべき行の一覧（行頭で判定。大文字小文字は区別する。
`git` の実出力に厳密に合わせる）:

| 行パターン（先頭一致） | 意味 | FileDiff への反映 |
|---|---|---|
| `diff --git a/x b/y`（クオート形式含む） | ファイルブロックの開始。旧/新パスの暫定値 | `OldPath`, `NewPath`（暫定） |
| `old mode <mode>` | mode 変更の旧値 | `OldMode` |
| `new mode <mode>` | mode 変更の新値 | `NewMode` |
| `deleted file mode <mode>` | ファイル削除 | `ChangeKind` 候補=deleted, `OldMode`=`<mode>`, `NewPath`="" |
| `new file mode <mode>` | ファイル新規追加 | `ChangeKind` 候補=added, `NewMode`=`<mode>`, `OldPath`="" |
| `copy from <path>` | copy 元パス | `OldPath` 上書き（unquote+prefix除去適用） |
| `copy to <path>` | copy 先パス | `NewPath` 上書き。`ChangeKind` 候補=copied |
| `rename from <path>` | rename 元パス | `OldPath` 上書き |
| `rename to <path>` | rename 先パス | `NewPath` 上書き。`ChangeKind` 候補=renamed |
| `similarity index <N>%` | rename/copy の類似度 | `SimilarityIndex` = N（int） |
| `dissimilarity index <N>%` | rename/copy の非類似度 | 保持先フィールドなし。値は破棄してよい（`FileDiff` に非類似度フィールドは存在しない。基準書 §4.1 の型を追加拡張しない） |
| `index <hash>..<hash>` または `index <hash>..<hash> <mode>` | blob ハッシュ変更（表示に不使用） | 無視してよい（`FileDiff` にハッシュ保持フィールドは無い。行の存在は次行の判定を妨げないよう読み飛ばすだけでよい） |
| `--- a/x` または `--- /dev/null` | unified diff 標準ヘッダ（旧側） | `OldPath` 確定値（`/dev/null` なら `OldPath` = ""） |
| `+++ b/y` または `+++ /dev/null` | unified diff 標準ヘッダ（新側） | `NewPath` 確定値（`/dev/null` なら `NewPath` = ""） |
| `Binary files a/x and b/y differ` または `Binary files a/x and /dev/null differ` 等 | バイナリ変更（差分本体なし） | `IsBinary` = true, `ChangeKind` 候補=binary |
| `GIT binary patch` | バイナリ変更（base85 エンコード本体が続く） | `IsBinary` = true, `ChangeKind` 候補=binary。後続の base85 本文行（`literal <N>` / `delta <N>` 行と base85 データ行、空行で終端）は本文として消費するが構造化はしない（`Hunks` には含めない） |
| `Subproject commit <sha>` | submodule の中身変更（本文行として出現） | `ChangeKind` 候補=submodule |

`similarity index` の数値抽出:

```go
// parseSimilarity は "N%" 形式の先頭にある整数を返す。パース失敗時は 0 と ok=false。
func parseSimilarity(s string) (int, bool) {
    s = strings.TrimSuffix(strings.TrimSpace(s), "%")
    n, err := strconv.Atoi(s)
    if err != nil || n < 0 || n > 100 {
        return 0, false
    }
    return n, true
}
```

`ok=false` の場合は `SimilarityIndex` を 0 のまま据え置き、`Diff.Warnings` に
「similarity index 行の解析に失敗した」旨を記録して処理を継続する（エラーにしない）。

submodule 検出は2経路ある。`OldMode`/`NewMode` の少なくとも一方が `"160000"`
（git の submodule 用 mode）であるケースと、hunk 本文中に `Subproject commit <sha>` 行が
現れるケースの2つで、どちらか一方でも真なら submodule 扱いとする
（詳細な優先順位は後述「ChangeKind 導出の優先順位」）。

### `--- `/`+++ ` 行の解析

```go
// parseFileHeaderPath は "--- a/x" や "+++ b/y" 行から prefix を取り除いた
// パスを返す。"/dev/null" の場合は "" を返す（該当なしを表す）。
// タブ以降（git が付与するタイムスタンプコメント）は無視する。
func parseFileHeaderPath(afterMarker string) string {
    // afterMarker は "--- " または "+++ " (4文字) を除いた残り。
    // 末尾のタブ + タイムスタンプ（例 "\t2026-07-02 10:00:00.000000000 +0900"）を切り捨てる。
    if idx := strings.IndexByte(afterMarker, '\t'); idx >= 0 {
        afterMarker = afterMarker[:idx]
    }
    afterMarker = strings.TrimRight(afterMarker, "\r")
    if afterMarker == "/dev/null" {
        return ""
    }
    return stripGitPathPrefix(unquoteGitPath(afterMarker))
}
```

`--- `/`+++ ` はどちらも4文字の固定 prefix（`"--- "` / `"+++ "`、末尾スペース込み）で判定する。
この4文字 prefix に一致しない `-`/`+` で始まる行は hunk 内の Del/Add 行であり、
ファイルヘッダ行としては扱わない（hunk header 未検出の状態でこの行に遭遇した場合は
「hunk 開始前の不正な行」として `Diff.Warnings` に記録し読み飛ばす）。

### hunk header 正規表現と行番号割り当て

hunk header の正規表現は基準書 §4.1 に確定済み:

```go
var hunkHeaderRe = regexp.MustCompile(`^@@ -([0-9]+)(?:,([0-9]+))? \+([0-9]+)(?:,([0-9]+))? @@(.*)$`)
```

マッチ後の解釈: group1=`OldStart`（必須）、group2=`OldCount`（省略時は1。count省略は
その側の変更がちょうど1行であることを意味する）、group3=`NewStart`（必須）、
group4=`NewCount`（省略時は1）、group5=`SectionHeading`（先頭の空白を1つ `TrimPrefix` してから
保持、無ければ ""）。

参照実装:

```go
func parseHunkHeader(line string) (h *Hunk, ok bool) {
    line = strings.TrimRight(line, "\r")
    m := hunkHeaderRe.FindStringSubmatch(line)
    if m == nil {
        return nil, false
    }
    oldStart, err1 := strconv.Atoi(m[1])
    newStart, err2 := strconv.Atoi(m[3])
    if err1 != nil || err2 != nil {
        return nil, false
    }
    oldCount := 1
    if m[2] != "" {
        n, err := strconv.Atoi(m[2])
        if err != nil {
            return nil, false
        }
        oldCount = n
    }
    newCount := 1
    if m[4] != "" {
        n, err := strconv.Atoi(m[4])
        if err != nil {
            return nil, false
        }
        newCount = n
    }
    heading := strings.TrimPrefix(m[5], " ")
    return &Hunk{
        OldStart: oldStart, OldCount: oldCount,
        NewStart: newStart, NewCount: newCount,
        SectionHeading: heading,
    }, true
}
```

`OldCount`/`NewCount` が `0` である場合（例 `@@ -0,0 +1,5 @@`、新規ファイル全体追加）は
正当な値として受理する（0 はエラーではない。追加のみ・削除のみの hunk を表す）。

#### `OldNo`/`NewNo` 割り当てアルゴリズム

hunk header の直後から、次の hunk header・次の `diff --git` 行・入力終端のいずれかまでを
「hunk 本文」として、1行ずつ `LineKind` を判定しながら `OldNo`/`NewNo` を進める。

擬似コード:

```text
oldNo := hunk.OldStart
newNo := hunk.NewStart
for each raw line in hunk body:
    if raw line == "\ No newline at end of file":
        append Line{Kind: NoNewline, Content: "", OldNo: 0, NewNo: 0} to hunk.Lines
        continue  // 行番号は進めない。直前行に対する注記のため
    if raw line is empty string:
        // マーカーすら無い完全な空行。Context かつ Content="" として扱う（寛容な解釈）
        kind := Context
        content := ""
    else:
        marker := raw line[0]
        content := raw line[1:]
        switch marker:
            case ' ': kind := Context
            case '+': kind := Add
            case '-': kind := Del
            default:
                // 未知のマーカー。復旧優先で Context 扱いにし、マーカーを削らず全体を保持する
                append warning "unrecognized line in hunk body: <先頭32文字>" to Diff.Warnings
                kind := Context
                content := raw line
    switch kind:
        case Context:
            line := Line{Kind: Context, Content: content, OldNo: oldNo, NewNo: newNo}
            oldNo++; newNo++
        case Add:
            line := Line{Kind: Add, Content: content, OldNo: 0, NewNo: newNo}
            newNo++
        case Del:
            line := Line{Kind: Del, Content: content, OldNo: oldNo, NewNo: 0}
            oldNo++
    append line to hunk.Lines
    if kind == Add: FileDiff.Additions++; Diff.TotalAdditions++
    if kind == Del: FileDiff.Deletions++; Diff.TotalDeletions++
```

`\ No newline at end of file` は完全一致（`==`）で判定し、trim しない（git は常にこの
正確な文字列を出力するため）。**統計に数えない**（`Additions`/`Deletions` を増やさない）。
擬似コード内で `continue` の前に append しているため、入力順どおりの位置が自然に保たれる。

`MaxLineBytes` 超過行の扱い（本節のアルゴリズムより前段、行読み取り直後に適用する）:

```go
func truncateLine(line string, maxLineBytes int) (out string, truncated bool) {
    if len(line) <= maxLineBytes {
        return line, false
    }
    return line[:maxLineBytes], true
}
```

`truncated == true` の場合、その旨を `Diff.Warnings` に
`"line truncated at <path>:<lineNoInPatch>: exceeds MaxLineBytes"` の形式で1件追加し、
`Line.Content` には切り詰め後の文字列を格納した上で通常どおり `Line` を作る
（行そのものは破棄しない。エラーにもしない。要件9）。
`<lineNoInPatch>` は raw.patch 先頭からの物理行番号（1始まり）とし、`lineReader.lineNo` を使う。
マルチバイト UTF-8 文字の境界を割ってしまう可能性があるが、これは許容する
（`Options.MaxLineBytes` は安全弁であり文字集合の正しさを保証する機構ではないため。
実運用では巨大な1行は生成データや minify 済みコードであり文字境界の破損は実害が小さい）。

### ChangeKind 導出の優先順位

ファイルブロック全体を読み終えた時点で、収集済みの情報から以下の優先順位で
`ChangeKind` を1つに決定する（上から順に判定し、最初に条件を満たしたもので確定する）。

| 優先順位 | 条件 | ChangeKind |
|---|---|---|
| 1 | `new file mode` 行が存在した | `added` |
| 2 | `deleted file mode` 行が存在した | `deleted` |
| 3 | `rename from` と `rename to` の両方が存在した | `renamed` |
| 4 | `copy from` と `copy to` の両方が存在した | `copied` |
| 5 | `IsBinary == true`（`Binary files ... differ` または `GIT binary patch` を検出） | `binary` |
| 6 | `OldMode`/`NewMode` がともに非空かつ異なる値で、かつ `Hunks` が空 | `mode` |
| 7 | `OldMode == "160000"` または `NewMode == "160000"`、または hunk 本文に `Subproject commit ` で始まる行がある | `submodule` |
| 8 | 上記いずれにも該当しない | `modified` |

優先順位1〜4は git のヘッダ行として明示されるため最優先で確定する。
優先順位5（binary）は rename/copy と同時に付くことがある（例: バイナリファイルの rename）ため
1〜4より後に判定し、その場合は表の順序どおり `renamed`/`copied` が優先される
（確定済み。binary + rename/copy 同時発生時は `ChangeKind` を `renamed`/`copied` とし、
`IsBinary` は `true` のまま保持する。基準書には明記が無いため本書が定める設計判断だが、人間承認済み）。
優先順位6（mode のみ）は「`Hunks` が空」が条件であり、mode 変更と内容変更が同時に起きた
通常ファイルは優先順位8の `modified` に落ちる。
優先順位7（submodule）は1〜6のいずれにも当たらない場合のみ評価する
（submodule の mode 変更や新規追加は1・2で先に確定するため、7に届くのは
既存 submodule の参照コミットだけが変わったケースが主）。

判定用に、ヘッダ解析中は以下のフラグ・値をファイルブロックごとに保持しておく
（`FileDiff` の公開フィールドではなく、parser 内部の一時構造体でよい）:

```go
type fileHeaderState struct {
    hasNewFileMode     bool
    hasDeletedFileMode bool
    hasRenameFrom      bool
    hasRenameTo        bool
    hasCopyFrom        bool
    hasCopyTo          bool
    hasSubprojectLine  bool // hunk 本文中に "Subproject commit " 行を検出したら true
}
```

### 前置テキストの扱い

`git show <sha>` の出力はコミットメッセージ（作者、日時、コミットメッセージ本文）が
先頭に付き、その後に `diff --git ...` から始まる差分本体が続く。この前置部分は
diff 構造を持たないため、**最初に出現する `diff --git ` 行（正確に10文字の prefix 一致）
より前の全ての行を無条件に読み飛ばす**。

```text
state := SEEKING_FIRST_DIFF   // 初期状態
for each line read via readLine():
    if state == SEEKING_FIRST_DIFF:
        if line starts with "diff --git ":
            state := IN_FILE_BLOCK
            # このファイルブロックの処理を開始する（下記参照）
        else:
            continue  # 無条件に読み飛ばす。警告も出さない
    else:
        # 通常のファイルブロック内処理
        ...
```

前置テキストの読み飛ばしは**警告を出さない**（`git show` 出力の取り込みは想定内の正常系
であり、異常ではないため。要件8「黙って読み飛ばす」）。

一方、`SEEKING_FIRST_DIFF` を抜けて `IN_FILE_BLOCK` に入った後、ファイルブロックの
文法として解釈できない行（本書の各表に無い行パターン）に遭遇した場合は
`Diff.Warnings` に `"unrecognized line in file header: <path>: <先頭64文字>"` の形式で
記録し、その行は無視して次の行の解析を続ける（エラーで停止しない。要件8）。

入力全体を通じて一度も `diff --git ` 行が見つからなかった場合（前置テキストのみ、
または完全に無関係なテキストが渡された場合）は、`Diff{Files: nil}` を返し、
エラーは返さない（「解析できる diff が0件だった」ことはエラーではなく結果の一種として扱う。
空入力の扱いと対称にするため）。

### 空入力

`r` から1バイトも読めなかった場合（即座に `io.EOF`）は、`&Diff{}` を返し、エラーは返さない
（`Diff{}` はゼロ値。`Files` は `nil` スライス、`TotalAdditions`/`TotalDeletions` は 0、
`Warnings` は `nil`）。基準書 §4.1 と要件10の確定事項。

### MaxBytes 超過（カウンティングリーダー）

`Options.MaxBytes` はパッケージ内部で「これまでに `ReadString` が返した総バイト数」を
積算してチェックする。専用の `io.Reader` wrapper は導入せず、前述の `lineReader.read`
フィールドで代用する（読み取り単位が既に「行」であるため、行単位の加算で十分にカウントできる。
バイト単位の `io.Reader` wrapper を別途重ねる必要はない）。

上限判定は `lineReader.readLine()` 内で行う（前掲の参照実装のとおり）。
超過を検知したら、その時点までに構築済みの部分的な `*Diff` は**破棄**し、
`Parse` は `(nil, ErrTooLarge)` を返す（部分結果は返さない。MaxBytes は
「これ以上メモリに載せない」という安全弁であり、壊れた入力の復旧優先原則とは別種の制約のため。
壊れた構文は読める範囲を返すが、サイズ超過は読み取り自体を打ち切るべきという判断）。

### エラー型一覧

```go
// internal/diffparse/errors.go
package diffparse

import "errors"

var (
    // ErrTooLarge は Options.MaxBytes を超える入力を読み取ろうとしたときに返る。
    ErrTooLarge = errors.New("diffparse: input exceeds MaxBytes limit")
)
```

`ErrTooLarge` 以外に本パッケージが `Parse` から返すエラーは、`r` からの読み取り自体が
失敗した場合（`io.EOF` 以外の read error）の `fmt.Errorf("diffparse: read failed: %w", err)`
でラップした値のみとする。構文的に解釈できない diff テキストはエラーにせず
`Diff.Warnings` に集約するため、**parser 独自の「構文エラー」型は定義しない**
（基準書の確定方針「壊れた入力でも読める部分を返す」を型システムでも一貫させる）。

### 処理フロー（ステップ列挙）

状態機械は2状態のみ（`SEEKING_FIRST_DIFF` / `IN_FILE_BLOCK`）。行分岐の詳細は
「認識するヘッダ全種」表・「hunk header 正規表現と行番号割り当て」節を参照する。

1. `Options` のデフォルト値を解決し（`maxBytes()` / `maxLineBytes()`）、`lineReader` を初期化する。
2. `state = SEEKING_FIRST_DIFF` で `readLine()` をループし、最初の `diff --git ` 行を探す。
   見つからず `io.EOF` に達したら `&Diff{Files: nil}, nil` を返す。
3. `diff --git ` 行を見つけたら `fileHeaderState` と `*FileDiff` を新規作成し
   `state = IN_FILE_BLOCK` にする。「`a/` `b/` prefix 除去規則」節のアルゴリズムで
   `OldPath`/`NewPath` 暫定値を設定する。
4. `IN_FILE_BLOCK` の間、1行ずつ「認識するヘッダ全種」表の該当行に従って処理する。
   次の `diff --git ` 行に遭遇したら現在の `*FileDiff` を確定（ChangeKind 導出を実行）して
   `Diff.Files` に追加し、手順3から繰り返す。`GIT binary patch` 検出後は、その
   base85 本体行（`literal <N>`/`delta <N>` 開始、空行終端）に限り「解釈不能行」warning を
   出さずに読み飛ばす（構文上ヘッダにも hunk にも一致しないことが確定しているため）。
   どの規則にも一致しない行は `Diff.Warnings` に記録して無視する。
5. hunk header 正規表現にマッチした行では、新しい `*Hunk` を作り「hunk 本文行番号割り当て
   アルゴリズム」に従って本文を読み進める。`Subproject commit ` 行を検出したら
   `fileHeaderState.hasSubprojectLine = true` とする。
6. `io.EOF` に達したら処理中の `*FileDiff`（あれば）を確定して `Diff.Files` に追加する。
7. `Diff.TotalAdditions`/`TotalDeletions` は hunk 処理中（手順5）に随時加算し、二重計上を避ける。
8. `MaxBytes` 超過を検知した時点（手順2〜6のどこでも起こり得る）で即座に打ち切り、
   `(nil, ErrTooLarge)` を返す。

### エラー処理（エラー種別 × メッセージ × exit code/HTTP status）

`internal/diffparse` はライブラリであり CLI・HTTP に直接触れないため、exit code や
HTTP status は本パッケージの責務外である（呼び出し側の Issue D・Issue F が
`ErrTooLarge` を受け取って適切な exit code / status に変換する）。
本パッケージが規定するのは Go の `error` 値そのものまで。

| エラー種別 | 発生条件 | 返り値 |
|---|---|---|
| サイズ超過 | 総読み取りバイト数が `Options.MaxBytes`（既定 200 MiB）を超えた | `(nil, ErrTooLarge)` |
| 読み取りエラー | `r.Read` が `io.EOF` 以外のエラーを返した | `(nil, fmt.Errorf("diffparse: read failed: %w", err))` |
| 構文的に解釈不能な行 | ヘッダ・hunk のどの規則にも一致しない | エラーにしない。`Diff.Warnings` へ追記して継続 |
| 1行が `MaxLineBytes` 超過 | 単一行が既定 1 MiB を超えた | エラーにしない。打ち切って `Diff.Warnings` へ追記 |
| 空入力 | `r` が0バイト | `(&Diff{}, nil)` |
| diff 構造が1件も見つからない非空入力 | `diff --git ` 行が皆無 | `(&Diff{Files: nil}, nil)` |

### セキュリティ要件（共通 R 参照 + この Issue 固有）

| 要件 | 適用 |
|---|---|
| R3/R4（raw patch byte 保全・非エスケープ、基準書 §5） | 本パッケージは `Line.Content` に対して HTML エスケープ・トリム（`\r` を含む）・正規化を一切行わない。エスケープは表示境界（viewer/export）の責務であり、parser が先回りしてはならない |
| R8（untrusted テキストのエスケープ、基準書 §5） | 本パッケージ自体は HTML を出力しないため直接の適用対象ではないが、`Line.Content` は常に「未検証の外部入力」として扱われる前提で設計する（呼び出し側がエスケープを忘れないよう、本パッケージ側で決して代わりにエスケープしない＝二重エスケープ事故の防止） |
| メモリ安全（DoS 耐性） | `Options.MaxBytes` と `Options.MaxLineBytes` により、悪意ある巨大入力（1行が数GBの diff 等）に対してもメモリ使用量を有界に保つ。`bufio.Reader.ReadString('\n')` は区切り文字が現れるまで内部バッファを伸長し続けるため、`MaxLineBytes` チェックを**行取得の直後**に必ず行うこと（バッファ伸長そのものを止める手段が標準ライブラリに無いため、読み終えてから切り詰める方式を採る。これは「読み取り中にメモリを食う」ことを完全には防げないが、`MaxBytes` の総量上限が最終的な歯止めになる） |
| 純粋層の依存規則（基準書 §2） | Go 標準ライブラリ以外の import を追加しない。他の `internal/*` パッケージを import しない。ネットワークアクセス・ファイルアクセスを一切行わない（`io.Reader` を受け取るだけ） |
| 正規表現によるバックトラック DoS | `hunkHeaderRe` は選択（`|`）や入れ子の量指定子を持たない単純なパターンであり、Go の `regexp`（RE2 系、線形時間保証）を使う限り ReDoS のリスクはない。この特性を壊す変更（`.*` の入れ子等）を加えない |

## 実装手順（番号付き。ファイル単位で「何を作り、何をテストするか」）

1. **`internal/diffparse/diffparse.go`**: 公開型（`Options`, `Diff`, `FileDiff`, `Hunk`, `Line`,
   `ChangeKind`, `LineKind` とその定数群）を本書の Go 定義どおりに書く。`Parse` は空入力の
   早期リターンのみ実装し、本体は後続手順の関数を呼ぶ形にする。`go build ./...` が通ることを確認する。
   テスト: 空入力 → `&Diff{}, nil` を返す単体テスト。
2. **`internal/diffparse/errors.go`**: `ErrTooLarge` を定義する。単体テストは手順1と合わせてビルド確認のみ。
3. **`internal/diffparse/quote.go`**: `unquoteGitPath` と `stripGitPathPrefix` を実装する。
   テスト: クオートなしパス、単純クオート、`\"` `\\` `\t` `\n` エスケープ各種、8進エスケープ
   （日本語パス相当のマルチバイト列）、末尾が不正な `\` で終わる壊れた入力を含む table-driven テスト。
   `a/`/`b/` prefix の有無両方を確認する。
4. **`internal/diffparse/header.go`**: `diff --git` 行のパス抽出、拡張ヘッダ行
   （mode/rename/copy/similarity/index/binary/submodule 検出行）のパース、
   `parseFileHeaderPath`、`parseSimilarity`、`fileHeaderState`、ChangeKind 導出関数を実装する。
   テスト: ヘッダ各種を1行ずつ渡す単体テスト。ChangeKind 優先順位表の8ケースを
   最小フラグ組み合わせで検証する table-driven テスト。
5. **`internal/diffparse/hunk.go`**: `hunkHeaderRe`、`parseHunkHeader`、hunk 本文の
   行番号割り当てアルゴリズム、`\ No newline at end of file` 処理、`truncateLine` を実装する。
   テスト: hunk header の正常系（count 省略あり/なし）、不正な hunk header（数値が壊れている等）、
   `OldNo`/`NewNo` が Context/Add/Del で正しく進むこと、`\ No newline` が統計に算入されないこと、
   `MaxLineBytes` 超過行の切り詰めと warning 生成。
6. **`internal/diffparse/diffparse.go` の `Parse` 本体**: 手順3〜5の関数を使い「処理フロー」節の
   ステップ1〜8を実装する。前置テキスト読み飛ばし、ファイルブロック境界検出、`MaxBytes` 超過時の
   打ち切りを含める。テスト: この時点で golden ファイルテスト（後述16ケース）を通す。
7. **`internal/diffparse/testdata/`**: テスト計画節の一覧を1ケースずつ `.patch` と `.json` の
   ペアで用意する。`.json` は `encoding/json.MarshalIndent`（インデント2スペース）で保存する。
8. **`internal/diffparse/fuzz_test.go`**: `FuzzParse` を実装し、`testdata/` の `.patch` を
   `f.Add` で seed corpus 登録する。「`Parse` がクラッシュ・無限ループを起こさないこと」
   のみを検証する（golden 一致は検証しない。fuzz の目的はクラッシュ発見）。
9. **`internal/diffparse/bench_test.go`** を作成する。10 MiB の合成 unified diff
   （多数の小ファイル変更を連結して生成するヘルパー関数を testdata 生成ではなく
   ベンチマーク内で `strings.Builder` により動的生成する）を用意し、
   `BenchmarkParseLarge` で計測する。
10. 全ファイルに対し `gofmt -l .` の差分ゼロ、`go vet ./internal/diffparse/...` エラーゼロ、
    `go test -race -cover ./internal/diffparse/...` 全パスかつ line coverage 80% 以上を
    確認する（基準書 §7）。

## テスト計画（必須テストケース表: テスト名 / 入力 / 期待結果）

golden ファイル方式: `testdata/<name>.patch` を `Parse` に通した結果を
`json.MarshalIndent(diff, "", "  ")` した文字列と `testdata/<name>.json` を比較する。
`Diff.Warnings` の文言まで golden に固定すると文言修正のたびに大量の golden 差分が出るため、
`Warnings` フィールドは golden 比較では**個数のみ**を検証し（別途 `len(diff.Warnings)` の
期待値をテーブルの `期待結果` 列に記述する）、JSON 比較対象からは `Warnings` を除外した
構造体（`Files`, `TotalAdditions`, `TotalDeletions` のみを含む比較用の別構造体）を使う。

| No | テスト名 | 入力（golden ファイル） | 期待結果 |
|---|---|---|---|
| 1 | 単純変更 | `simple_modify.patch`: 1ファイル、1 hunk、追加2行削除1行のテキスト変更 | `ChangeKind=modified`、`Additions=2`、`Deletions=1`、hunk 1件、`OldNo`/`NewNo` が連番で一致 |
| 2 | 追加 | `add_file.patch`: `new file mode 100644` を含む新規ファイル追加（全行 Add） | `ChangeKind=added`、`OldPath=""`、`NewPath` 設定済み、全 Line が `Kind=Add` かつ `OldNo=0` |
| 3 | 削除 | `delete_file.patch`: `deleted file mode 100644` を含む全行削除 | `ChangeKind=deleted`、`NewPath=""`、全 Line が `Kind=Del` かつ `NewNo=0` |
| 4 | rename+編集 | `rename_and_edit.patch`: `rename from`/`rename to`/`similarity index 87%` + hunk 1件 | `ChangeKind=renamed`、`OldPath`≠`NewPath`、`SimilarityIndex=87`、hunk あり |
| 5 | copy | `copy_file.patch`: `copy from`/`copy to`/`similarity index 100%`、hunk なし | `ChangeKind=copied`、`OldPath`≠`NewPath`、`Hunks` は空スライス |
| 6 | binary | `binary_change.patch`: `Binary files a/logo.png and b/logo.png differ` | `ChangeKind=binary`、`IsBinary=true`、`Hunks` は空 |
| 7 | submodule | `submodule_bump.patch`: `index <h>..<h> 160000` + hunk 内 `-Subproject commit <sha1>` / `+Subproject commit <sha2>` | `ChangeKind=submodule`、hunk 自体は通常どおり解析される（Del/Add 各1行） |
| 8 | mode のみ | `mode_only.patch`: `old mode 100644` / `new mode 100755`、hunk なし | `ChangeKind=mode`、`OldMode="100644"`、`NewMode="100755"`、`Hunks` 空 |
| 9 | C クオート日本語パス | `quoted_japanese_path.patch`: `diff --git "a/日本語 ファイル.txt" "b/日本語 ファイル.txt"` 形式（実ファイルは8進エスケープ列で記述） | `NewPath="日本語 ファイル.txt"`（UTF-8 復元、空白含む）、`Warnings` 0件 |
| 10 | no-newline | `no_newline.patch`: 最終行が `+foo` で直後に `\ No newline at end of file` | 該当 hunk の最終 `Line` が `Kind=NoNewline`、その1つ前の `Line` の `Content` は変更なし、`FileDiff.Additions` は `NoNewline` 行を含めずカウント |
| 11 | 複数ファイル | `multi_file.patch`: 3ファイル分の `diff --git` ブロックを連結（追加/削除/変更が混在） | `len(Diff.Files)==3`、各 `FileDiff` が独立して正しく分離される、`TotalAdditions`/`TotalDeletions` が3ファイル分の合計と一致 |
| 12 | git show 出力（コミットメッセージ前置） | `git_show_output.patch`: `commit <sha>` / `Author:` / `Date:` / 空行 / インデントされたコミットメッセージ本文 / 空行 の後に `diff --git` が続く | 前置部分は `Diff` に一切反映されず、`diff --git` 以降のみ通常どおり解析される。`Warnings` 0件（前置は黙って読み飛ばすため） |
| 13 | 不正 hunk header | `broken_hunk_header.patch`: `@@ -1 +1,abc @@`（数値でない count）を含む | 該当行が hunk として解析されず `Diff.Warnings` に1件以上追加される。ファイル自体は `Diff.Files` に含まれる（クラッシュしない） |
| 14 | 途中で切れた入力 | `truncated_input.patch`: hunk 本文の途中でファイルが終わる（`\n` なしで EOF、または `--- `/`+++ ` の片方だけで hunk が続かない） | エラーを返さず、読み取れた範囲までを `*Diff` として返す。最後の hunk は途中までの `Lines` を持つ |
| 15 | CRLF | `crlf_input.patch`: 全行が `\r\n` で終端される unified diff | 各 `Line.Content` の末尾に `\r` が残っていること（除去しないことを明示的に検証）。ヘッダ行・hunk header のマッチ自体は `\r` に妨げられず成功すること |
| 16 | 空入力 | 空バイト列（0バイト） | `Parse` が `(&Diff{}, nil)` を返す（`Files` は `nil` または空スライスのどちらでもよいが `len()==0`、`Warnings` も `len()==0`） |

追加テストケース（golden ファイル方式ではなく専用の単体テスト・ベンチマークで検証）:

| No | テスト名 | 内容 | 期待結果 |
|---|---|---|---|
| 17 | 巨大行（MaxLineBytes 超過） | `Options.MaxLineBytes` に小さい値（例 100）を設定し、200 バイトの1行を含む diff を解析する | `Parse` はエラーを返さない。該当 `Line.Content` の長さが 100 に切り詰められている。`Diff.Warnings` に切り詰めの記録が1件以上ある |
| 18 | MaxBytes 超過 | `Options.MaxBytes` に小さい値（例 1024）を設定し、それを超えるサイズの diff を解析する | `Parse` が `(nil, ErrTooLarge)` を返す（`errors.Is(err, diffparse.ErrTooLarge)` で判定） |
| 19 | FuzzParse | `testdata/` の全 `.patch` ファイルを seed corpus として登録した `FuzzParse` | `go test -fuzz=FuzzParse -fuzztime=<任意>` でクラッシュ・パニック・無限ループが発生しない。seed corpus は `testdata/fuzz/FuzzParse/` にコミットする |
| 20 | ベンチマーク基準 | 10 MiB の合成 unified diff（多数ファイルの小変更を連結して動的生成） | `BenchmarkParseLarge` で1回の `Parse` 呼び出しが2秒未満で完了する（CI では計測のみ行い閾値超過で fail させる仕組みまでは本 Issue のスコープ外。閾値判定を自動化したい場合は Issue A の CI 設計への別途提案とする） |

table-driven テストの実装方針（基準書 §7「テスト規約」準拠）:

```go
func TestParseGolden(t *testing.T) {
    cases := []struct {
        name string
        file string
    }{
        {"simple_modify", "simple_modify"},
        {"add_file", "add_file"},
        // ... 表の16ケースをすべて列挙する
    }
    for _, tc := range cases {
        t.Run(tc.name, func(t *testing.T) {
            patch, err := os.ReadFile(filepath.Join("testdata", tc.file+".patch"))
            if err != nil {
                t.Fatalf("read patch: %v", err)
            }
            got, err := Parse(bytes.NewReader(patch), Options{})
            if err != nil {
                t.Fatalf("Parse: %v", err)
            }
            want, err := os.ReadFile(filepath.Join("testdata", tc.file+".json"))
            if err != nil {
                t.Fatalf("read golden: %v", err)
            }
            gotJSON, _ := json.MarshalIndent(comparableDiff(got), "", "  ")
            if string(gotJSON) != strings.TrimRight(string(want), "\n") {
                t.Errorf("golden mismatch for %s:\n got: %s\nwant: %s", tc.file, gotJSON, want)
            }
        })
    }
}
```

`comparableDiff` は `Warnings` を除いた比較用の型変換ヘルパーとする（前述の理由）。

## 受け入れ基準（Definition of Done）

- 基準書 §4.1 の全シグネチャ（`Options`, `Parse`, `ChangeKind`, `LineKind`, `Diff`, `FileDiff`,
  `Hunk`, `Line`）が一字一句そのまま実装されている。
- `internal/diffparse` が Go 標準ライブラリ以外を import していない
  （`go list -deps ./internal/diffparse/...` で確認できる）。
- `internal/diffparse` が他の `internal/*` パッケージを import していない。
- `bufio.Scanner` を使用していない（`grep -rn "bufio.Scanner" internal/diffparse/` が
  ヒットしないことを確認する）。
- 本書テスト計画のケース1〜20をすべて実装し、`go test -race -cover ./internal/diffparse/...`
  が全パスする。
- line coverage が 80% 以上（基準書 §7）。
- `gofmt -l internal/diffparse` の出力が空。
- `go vet ./internal/diffparse/...` がエラーゼロ。
- `golangci-lint run ./internal/diffparse/...`（Issue A 提供設定）がエラーゼロ。
- `govulncheck ./internal/diffparse/...` が既知脆弱性ゼロ。
- **新規依存ゼロ**（`go.mod` に変更がない）。
- `FuzzParse` の seed corpus が `testdata/fuzz/FuzzParse/` にコミットされている。
- `BenchmarkParseLarge` が実装され、手元実行で10 MiB 入力を2秒未満で処理することを
  確認したログ（実行結果）を PR 説明に添付する。

## 検証コマンド

```bash
gofmt -l internal/diffparse
go vet ./internal/diffparse/...
golangci-lint run ./internal/diffparse/...
go test -race -cover ./internal/diffparse/...
govulncheck ./internal/diffparse/...
go test -run=^$ -bench=BenchmarkParseLarge -benchtime=3x ./internal/diffparse/...
go test -fuzz=FuzzParse -fuzztime=30s ./internal/diffparse/...
go list -deps ./internal/diffparse/... | grep -v '^github.com/Saber5656/Sentinel/internal/diffparse$' | grep 'Saber5656/Sentinel/internal'
# 最後のコマンドは何も出力しないことを確認する（他 internal パッケージへの依存が無いこと）
```

## 禁止事項（共通リスト + Issue 固有）

基準書 §5「全 Issue 共通の禁止事項」より、本 Issue に直接関係するもの:

| 禁止 | 代替 |
|---|---|
| `go.mod` への依存追加 | Go 標準ライブラリのみで実装する |
| `bufio.Scanner` で diff/patch を読む | `bufio.Reader.ReadString('\n')`（本書「読み取り規則」節） |

Issue 固有の禁止事項:

| 禁止 | 理由 |
|---|---|
| `internal/session`、`internal/gitio`、`internal/guardrails/*` など他の `internal/*` パッケージの import | 純粋層の依存規則（基準書 §2）。`diffparse` は他の internal パッケージへ依存禁止 |
| ファイルアクセス・ネットワークアクセス（`os.Open`、`net/http` 等）をパッケージ内から行うこと | 本パッケージは `io.Reader` のみを受け取る。I/O の取得は呼び出し側（Issue D）の責務 |
| `Line.Content` に対する HTML エスケープ・トリム・正規化 | raw 忠実性（ADR-6, R3/R4）。エスケープは表示境界の責務 |
| `\r` の除去 | raw 忠実性。表示側（viewer/export）が処理する |
| 構文エラーを `error` として `Parse` から返すこと（`ErrTooLarge` と読み取りエラーを除く） | 復旧優先の原則（要件8）。`Diff.Warnings` に集約する |
| golden JSON への `Warnings` の文言そのものの組み込み | 文言変更のたびに golden 全体が壊れるのを防ぐため、比較対象からは除外し件数のみ検証する（本書テスト計画節） |

## 未決事項

なし。以下は人間承認済みで本文へ確定事項として反映済み。

- **`dissimilarity index` を保持するフィールドが `FileDiff` に無い件**: 解析対象として認識するが値は捨てる
  （基準書の型を変更しない）。基準書 §4.1 の `FileDiff` は `SimilarityIndex int` のみを持つ現状のまま。
- **binary + rename が同時に起きた場合の `ChangeKind` 優先順位**: rename/copy（優先順位3〜4）を binary
  （優先順位5）より先に判定する。`ChangeKind` は `renamed`/`copied`、`IsBinary` は `true` のまま保持する。
- **`index <hash>..<hash> <mode>` 行の mode トークンと `old mode`/`new mode` 行の優先関係**: `index` 行の
  mode トークンは無視し、`old mode`/`new mode` 行のみを採用する。

## 参考（要件 doc の該当節、関連 Issue、基準書の節番号）

- 要件 doc §6.1「差分入力・セッション化」: unified diff 入力、raw patch 保持、メタデータ保存
- 要件 doc §11「実装上の注意」: 「raw patchと表示モデルを分ける」「session schemaを早めに固定しすぎない」
- 基準書 §0 ADR-6（raw.patch 別ファイル保存）、ADR-7（表示モデルは非永続・ロード時再計算）
- 基準書 §2（リポジトリレイアウト、純粋層の依存規則）
- 基準書 §4.1（本 Issue の公開 API 契約、確定シグネチャ）
- 基準書 §4.6（viewer API の diff レスポンス形状。本パッケージの `Line` がどう変換されるかの
  消費側仕様。本 Issue のスコープ外だが、`Line.Kind`/`Content`/`OldNo`/`NewNo` の意味が
  そのまま `k`/`c`/`on`/`nn` に対応する前提を共有する）
- 基準書 §5（R3/R4/R8、共通禁止事項表）
- 基準書 §7（テスト・CI 標準、fuzz corpus 方針）
- 基準書 §8 Issue B 行（親 #3、依存 A、所有パッケージ `internal/diffparse`）
- 関連 Issue: J（`internal/noise`、`diffparse` の型のみ import 可）、
  H（`internal/intraline`、同じく `diffparse` の型のみ import 可）、
  D（`internal/gitio`、`internal/cli/diff.go`。本パッケージの `io.Reader` 呼び出し元）、
  F（`internal/viewer`。`Line` を JSON 形状へ変換する消費者）
