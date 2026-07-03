> **親**: #4 / **Wave**: 2 / **依存（先行必須）**: #9, #10
> **必読**: 実装前に Epic #1 の「共通アーキテクチャ基準書」を必ず読むこと。本設計書は基準書に従属する。

---

# Issue J 設計書: Review focus — noise and risk detection engine

- Issue タイトル: Review focus: noise and risk detection engine（親: #4）
- 準拠: Sentinel 共通アーキテクチャ基準書 v1.0（以下「基準書」）§8 Issue J 行
- 実装 Wave: Wave2（A, B の完了後。C と並列）
- 所有パッケージ: `internal/noise`（純粋パッケージ。I/O なし）

## 背景 / 目的

要件 doc §6.3「ノイズ除去・優先順位付け」は、AI エージェントが一度に多数のファイルを変更したとき、
lockfile・generated file・whitespace-only・format-only のようなノイズと、認証・migration・CI 設定のような
危険度の高い差分とを機械的に分離し、人間のレビュー注意力を重要な差分へ集中させることを P0/P1 要件としている。

本 Issue は、この判定ロジックを純粋関数として提供する。ファイルパスと `diffparse.FileDiff` の内容だけを見て、
「これはノイズか」「これはリスクが高いか」を決定し、`[]string` のラベル集合として返す。

生成したラベルの下流消費（本書の対象外。確認のためのみ記載）:

| 消費者 | 用途 | 所有 Issue |
|---|---|---|
| `sentinel diff` capture | `LabelAll` の結果を `session.FileMeta.NoiseLabels` / `RiskLabels` に書き込み永続化 | Issue D |
| viewer 初期表示 | ノイズラベル付きファイルを折りたたみ表示 | Issue G |
| triage UI（hide/collapse/pin） | ユーザー操作結果は `session.ReviewState.FileView[path].NoiseOverride` に保存 | Issue K / #4 追記 |

`FileViewState.NoiseOverride`（基準書 §3.2、viewer 上のユーザーによる**実行時**上書き）と、本 Issue の
`Config.Overrides`（**設定ファイル由来**の上書き）は別物である。値の形（`"none"` またはラベル名）が似ているだけで
responsibility も保存場所も異なる。本書は `Config.Overrides` のみを扱う。混同しないこと。

## スコープ（やること）

| 項目 | 内容 |
|---|---|
| `noise.Config` / `noise.Result` 型 | §データ構造/API で全フィールド確定 |
| `noise.LabelFile` / `noise.LabelAll` | 1 ファイル判定 / `Diff` 全体一括判定（key は表示パス） |
| 8 ノイズルール | lockfile / generated / vendored / minified / whitespace-only / format-heavy / binary / large-file |
| 6 リスクルール | security-sensitive / ci-workflow / migration / sql / api-surface / docker |
| ルール参照実装 | 各ルールをコピーして使える Go 関数として掲載 |
| Overrides / DisabledRules 適用順序 | §処理フロー で確定 |
| 決定性・性能保証 | 同一入力→同一出力、1000 ファイル/10MiB で 1 秒未満 |
| テスト計画 | 25 ケース以上の table-driven テスト仕様 |

## スコープ外（やらないこと・他 Issue の所有物）

| 項目 | 理由 / 所有 |
|---|---|
| `internal/config`（`.sentinel/config.json` 読み込み・`config.Noise` 型） | Issue C 所有。本 Issue は `config.Noise → noise.Config` 詰め替えを**行わない** |
| 詰め替えコード自体 | `internal/cli`（Issue D）所有。純粋層は `internal/config` を import 不可（基準書 §2） |
| `session.FileMeta.NoiseLabels`/`RiskLabels` への書き込み・永続化 | Issue D 所有 |
| viewer での折りたたみ・非表示描画 | Issue G 所有 |
| `FileViewState.NoiseOverride`（実行時上書き）の適用 | Issue K / #4 追記 所有 |
| review order（重要度順の並び替え） | 要件 §6.3 の P1 項目だが本 Issue 外。将来 Issue がラベルを入力に使う想定 |
| secret 検出 | Issue E `guardrails/secrets` 所有。独立した仕組み |
| バイナリ判定そのもの | Issue B 所有（`diffparse.FileDiff.IsBinary`）。本 Issue は値を読むだけ |

## 依存関係

| 依存先 | 内容 |
|---|---|
| Issue A（ブロック元） | `internal/cli` dispatch 骨格、CI ゲート、go.mod |
| Issue B（ブロック元） | `internal/diffparse` の `Diff`/`FileDiff`/`Hunk`/`Line` 型（基準書 §4.1）。本 Issue はこれらの型のみ import |
| Issue D（本 Issue に依存する側） | capture フローで `noise.LabelAll` を呼び、config 詰め替えを行う |
| Issue C（並列。直接依存なし） | `session.FileMeta.NoiseLabels/RiskLabels` の器を所有。本 Issue は `Result` を返すだけ |

## 所有するファイル・パッケージ（新規作成する全ファイルの一覧）

| パス | 内容 |
|---|---|
| `internal/noise/noise.go` | `Config`/`Result` 型、`LabelFile`/`LabelAll` 公開 API |
| `internal/noise/rules_noise.go` | 8 ノイズルールの判定関数 |
| `internal/noise/rules_risk.go` | 6 リスクルールの判定関数 |
| `internal/noise/override.go` | `Overrides`/`DisabledRules` 適用ロジック |
| `internal/noise/noise_test.go` | `LabelFile`/`LabelAll` の table-driven テスト |
| `internal/noise/rules_noise_test.go` | ノイズルール単体テスト |
| `internal/noise/rules_risk_test.go` | リスクルール単体テスト |
| `internal/noise/testdata/` | golden 用の最小 diff サンプル（任意。§実装手順 8 参照） |
| `internal/noise/bench_test.go` | 性能ベンチマーク（1000 ファイル/10MiB） |

## 設計

### データ構造 / API（Go シグネチャ。基準書 §4 との対応を明記）

基準書 §4 に `internal/noise` の契約は未掲載（§4.1〜§4.6 のリストに無い）のため、本書が公開 API の正本を
新規確定する。制約は基準書 §2（`noise` は `diffparse` の型のみ import 可）と §3.2（`NoiseLabels`/`RiskLabels`
が `[]string`）。

```go
// internal/noise/noise.go
package noise

import "github.com/Saber5656/Sentinel/internal/diffparse"

// Config は判定を調整する。ゼロ値（Config{}）で全ルール有効・追加語彙なしとして動作する。
type Config struct {
    ExtraLockfiles []string          // lockfile ルールへ追加する basename。完全一致（大文字小文字区別）
    ExtraGenerated []string          // generated ルールへ追加するパス片。要素が "/" で終われば先頭ディレクトリ
                                      // prefix（例 "generated/"）、それ以外は suffix（例 ".gen.go"）として扱う
    Overrides      map[string]string // key=表示パス。値 "none" は Noise を空にする。それ以外はラベル名として
                                      // Noise をその1要素の slice に置換する（Risk には影響しない）
    DisabledRules  []string          // ルール ID の一覧。該当ルールの判定関数自体を呼び出さない
}

// Result は 1 ファイルの判定結果。Noise/Risk とも語彙定義順に整列済み。該当なしは空 slice（nil ではない）。
type Result struct {
    Noise []string
    Risk  []string
}

// LabelFile は 1 ファイルを判定する。f が nil なら Result{} を返す（panic しない）。
func LabelFile(f *diffparse.FileDiff, cfg Config) Result

// LabelAll は Diff 内の全 FileDiff を判定する。key は「表示パス」:
//   - 通常（added/modified/binary/mode/renamed/copied）: f.NewPath
//   - deleted: f.OldPath
// d が nil または d.Files が空なら空 map（非 nil）を返す。
func LabelAll(d *diffparse.Diff, cfg Config) map[string]Result
```

**`internal/config` を import しない理由と詰め替え責務**: 基準書 §2 は `noise` が `diffparse` の型のみ import 可能と
定めており、`.sentinel/config.json` の `noise` セクション（Issue C が型定義）を読むのは呼び出し側の責務になる。
`internal/cli/diff.go`（Issue D）が capture フロー内で行う想定:

```go
// internal/cli/diff.go 内（Issue D が実装。参考コード）
cfg := noise.Config{
    ExtraLockfiles: cfgFile.Noise.ExtraLockfiles,
    ExtraGenerated: cfgFile.Noise.ExtraGenerated,
    Overrides:      cfgFile.Noise.Overrides,
    DisabledRules:  cfgFile.Noise.DisabledRules,
}
results := noise.LabelAll(parsedDiff, cfg)
// IMPORTANT: index into sessionFiles by i, not by ranging over a copy.
// `for _, fm := range sessionFiles` binds fm to a copy of each element;
// writing fm.NoiseLabels/fm.RiskLabels there mutates only that copy and
// is silently discarded, so every captured session would be persisted
// with empty labels despite LabelAll finding real results. Always write
// back through sessionFiles[i].
for i := range sessionFiles {
    if r, ok := results[sessionFiles[i].Path]; ok {
        sessionFiles[i].NoiseLabels = r.Noise
        sessionFiles[i].RiskLabels = r.Risk
    }
}
```

`cfgFile.Noise` のフィールド名・型は Issue C が確定する（本書は 4 フィールドの対応関係のみ要望として示す。
フィールド名が異なっても `internal/noise` 側の契約には影響しない。未決事項 4 参照）。

### ノイズ語彙・リスク語彙（固定順序）

`Result.Noise`/`Risk` は常に次の順序で該当ラベルのみを含む slice を返す（決定性要件）。順序は評価順序でもある。

```go
// internal/noise/noise.go 内
var noiseVocabulary = []string{
    "lockfile", "generated", "vendored", "minified",
    "whitespace-only", "format-heavy", "binary", "large-file",
}
var riskVocabulary = []string{
    "security-sensitive", "ci-workflow", "migration", "sql", "api-surface", "docker",
}
```

複数ラベルの併存を許可する。例: `vendor/lib.min.js` の空白のみの変更は
`["vendored", "minified", "whitespace-only"]` を同時に持ちうる。

### 処理フロー（ステップ列挙）

`LabelFile(f, cfg)`:

1. `f == nil` なら `Result{}` を返して終了。
2. `noiseVocabulary` を順に走査。各ルール ID について、`cfg.DisabledRules` に含まれるなら判定関数を呼ばずスキップ。
   スキップしないなら判定関数を呼び、真なら `noise` 一時 slice に追記（走査順＝語彙順のため追記順も自動的に語彙順）。
3. `riskVocabulary` を同様に走査し `risk` 一時 slice を組み立てる（`DisabledRules` は risk にも同様に適用）。
4. Overrides を適用する（`risk` には影響しない）。
   表示パス（`f.NewPath` が非空ならそれ、空なら `f.OldPath`。`LabelAll` の key 規則と同一ロジックを共有関数
   `displayPath` で使う）で `cfg.Overrides` を引く。キーが無ければ何もしない。値が `"none"` なら `noise` を空
   slice に置換。値が `noiseVocabulary`（8 種）のいずれかに完全一致する場合のみ `noise` をその値 1 要素の
   slice に置換する。`"none"` でも 8 語彙のいずれでもない値（誤字・語彙外文字列）は**無視する**
   （`noise` を変更せず、エラーにもしない。既定判定の結果をそのまま使う。確定事項。§未決事項の A/B は
   B 案（語彙外は無視）で確定した）。
5. `Result{Noise: noise, Risk: risk}` を返す。

`LabelAll(d, cfg)`:

1. `d == nil` なら空 map（`map[string]Result{}`）を返す。
2. `make(map[string]Result, len(d.Files))` で確保。
3. `d.Files` を先頭から順に走査し、各 `f` について `displayPath(f)` をキーに `LabelFile(f, cfg)` の結果を格納。
4. `results` を返す。

同一表示パスを持つ 2 ファイルが diff 内に存在する異常系では「後勝ち」（`d.Files` のリスト順で最後に出現した方が
残る）。通常の unified diff ではこの状況は発生しないため、走査順序に依存する非決定性は実質発生しない。

### 各ルールの完全な判定表と参照実装

判定関数のシグネチャは統一して `func is<Rule>(f *diffparse.FileDiff, cfg Config) bool` とする
（`format-heavy` 等は内部で定数のみ参照し `cfg` を使わないが、シグネチャ統一のため受け取る）。

#### lockfile

basename が固定リスト（14 件）のいずれかに**完全一致**、または `cfg.ExtraLockfiles` のいずれかに完全一致。

固定リスト: `package-lock.json` `yarn.lock` `pnpm-lock.yaml` `bun.lockb` `Cargo.lock` `go.sum` `Gemfile.lock`
`poetry.lock` `uv.lock` `composer.lock` `Podfile.lock` `gradle.lockfile` `flake.lock` `packages.lock.json`

```go
// internal/noise/rules_noise.go
package noise

import (
    "path"
    "strings"

    "github.com/Saber5656/Sentinel/internal/diffparse"
)

var lockfileNames = map[string]bool{
    "package-lock.json": true, "yarn.lock": true, "pnpm-lock.yaml": true, "bun.lockb": true,
    "Cargo.lock": true, "go.sum": true, "Gemfile.lock": true, "poetry.lock": true,
    "uv.lock": true, "composer.lock": true, "Podfile.lock": true, "gradle.lockfile": true,
    "flake.lock": true, "packages.lock.json": true,
}

// displayPath は LabelAll の key 規則と同一ロジック。全ルール関数と LabelFile/LabelAll から共有する。
func displayPath(f *diffparse.FileDiff) string {
    if f.NewPath != "" {
        return f.NewPath
    }
    return f.OldPath
}

func isLockfile(f *diffparse.FileDiff, cfg Config) bool {
    base := path.Base(displayPath(f))
    if lockfileNames[base] {
        return true
    }
    for _, extra := range cfg.ExtraLockfiles {
        if base == extra {
            return true
        }
    }
    return false
}
```

#### generated

パス規則 OR 内容規則 OR `cfg.ExtraGenerated` 一致。**`path.Match`/`filepath.Glob` は使わない**（`**` 非対応・
OS 依存セパレータ事故を避けるため）。`strings.HasPrefix`/`HasSuffix`/`Split` の明示的マッチャーのみで実装する。

パス規則: 先頭ディレクトリが `dist` `build` `out` `target` `coverage` `__snapshots__` `node_modules` のいずれか
（`/` で `Split` し `parts[0]` を集合照合）、または suffix が `.pb.go` `_pb2.py` `.map`、または basename が
`.generated.` を含む（`.generated.*` の簡略化。曖昧な場合は誤検知側に倒す設計。未決事項 3 参照）。

内容規則: Add 行を先頭から数え、**通し番号が 50 に達するまで**の範囲で `Content` に次のいずれかの部分文字列を
含む行があれば true（大文字小文字は区別する）: `Code generated` `@generated` `DO NOT EDIT` `autogenerated`

```go
var generatedDirPrefixes = map[string]bool{
    "dist": true, "build": true, "out": true, "target": true,
    "coverage": true, "__snapshots__": true, "node_modules": true,
}
var generatedSuffixes = []string{".pb.go", "_pb2.py", ".map"}
var generatedContentMarkers = []string{"Code generated", "@generated", "DO NOT EDIT", "autogenerated"}

const generatedContentScanLimit = 50 // added 行の走査上限

func isGeneratedPath(p string) bool {
    parts := strings.Split(p, "/")
    if len(parts) > 0 && generatedDirPrefixes[parts[0]] {
        return true
    }
    for _, suf := range generatedSuffixes {
        if strings.HasSuffix(p, suf) {
            return true
        }
    }
    return strings.Contains(path.Base(p), ".generated.")
}

func isGeneratedContent(f *diffparse.FileDiff) bool {
    scanned := 0
    for _, h := range f.Hunks {
        for _, ln := range h.Lines {
            if ln.Kind != diffparse.LineKind('+') {
                continue
            }
            scanned++
            for _, marker := range generatedContentMarkers {
                if strings.Contains(ln.Content, marker) {
                    return true
                }
            }
            if scanned >= generatedContentScanLimit {
                return false
            }
        }
    }
    return false
}

func isGenerated(f *diffparse.FileDiff, cfg Config) bool {
    p := displayPath(f)
    if isGeneratedPath(p) || isGeneratedContent(f) {
        return true
    }
    for _, extra := range cfg.ExtraGenerated {
        if strings.HasSuffix(extra, "/") {
            parts := strings.Split(p, "/")
            if len(parts) > 0 && parts[0]+"/" == extra {
                return true
            }
            continue
        }
        if strings.HasSuffix(p, extra) {
            return true
        }
    }
    return false
}
```

#### vendored

パスを `/` で `Split` し、末尾（basename）以外のいずれかの要素が `vendor` または `third_party` と完全一致すれば
true（ファイル名自体が `vendor` である場合は対象外。ディレクトリ要素としての出現のみ検出する）。

```go
func isVendored(f *diffparse.FileDiff, cfg Config) bool {
    parts := strings.Split(displayPath(f), "/")
    if len(parts) < 2 {
        return false
    }
    for _, part := range parts[:len(parts)-1] {
        if part == "vendor" || part == "third_party" {
            return true
        }
    }
    return false
}
```

#### minified

basename の suffix が `.min.js` または `.min.css`。

```go
func isMinified(f *diffparse.FileDiff, cfg Config) bool {
    base := path.Base(displayPath(f))
    return strings.HasSuffix(base, ".min.js") || strings.HasSuffix(base, ".min.css")
}
```

#### whitespace-only

**設計理由**: 「行ごとに空白除去してから順序を保って連結」を採用する（全体を連結してから空白除去、ではない）。
順序を保つため行の並べ替え（reorder）は偶然一致しない限り誤検出しない。1 行内のインデント・行末空白・
タブ/スペース変換は空白除去後の内容が変わらない限り一致し続けるため、典型的な整形専用差分を正しく検出できる。

手順: 全 Del 行の `Content` から space/tab/CR を除去し出現順に連結して `delJoined`、全 Add 行から同様に
`addJoined` を作る。Del・Add 総数がともに 0 なら該当しない。`delJoined == addJoined` なら true。

```go
func stripWhitespace(s string) string {
    var b strings.Builder
    b.Grow(len(s))
    for _, r := range s {
        if r == ' ' || r == '\t' || r == '\r' {
            continue
        }
        b.WriteRune(r)
    }
    return b.String()
}

func isWhitespaceOnly(f *diffparse.FileDiff, cfg Config) bool {
    var delJoined, addJoined strings.Builder
    delCount, addCount := 0, 0
    for _, h := range f.Hunks {
        for _, ln := range h.Lines {
            switch ln.Kind {
            case diffparse.LineKind('-'):
                delCount++
                delJoined.WriteString(stripWhitespace(ln.Content))
            case diffparse.LineKind('+'):
                addCount++
                addJoined.WriteString(stripWhitespace(ln.Content))
            }
        }
    }
    if delCount == 0 && addCount == 0 {
        return false
    }
    return delJoined.String() == addJoined.String()
}
```

#### format-heavy

AND 条件: (a) `f.Additions + f.Deletions >= FormatHeavyMinLines`（20） かつ (b) 位置対応させたペアのうち
空白除去後一致する割合が `FormatHeavyRatio`（0.8）以上。

位置対応の定義: 各 hunk 内で `Kind=='-'` が連続する区間を 1 つの「Del 塊」、`Kind=='+'` の連続区間を
「Add 塊」とし、hunk 内での出現順で **i 番目の Del 塊と i 番目の Add 塊をペア**にする（典型的な diff は
`- - - + + +` の形で Del 塊直後に対応する Add 塊が来るため意味的に対応する）。ペア内は短い方の行数だけ
i 番目同士を比較する。長い方の余り行・ペア相手のいない塊の余り行は「不一致」として分母にのみ加算する。

```go
const (
    FormatHeavyMinLines = 20
    FormatHeavyRatio    = 0.8
)

type chunk struct {
    kind  diffparse.LineKind
    lines []string
}

func splitChunks(h *diffparse.Hunk) []chunk {
    var chunks []chunk
    var cur *chunk
    for _, ln := range h.Lines {
        if ln.Kind != diffparse.LineKind('-') && ln.Kind != diffparse.LineKind('+') {
            cur = nil
            continue
        }
        if cur != nil && cur.kind == ln.Kind {
            cur.lines = append(cur.lines, ln.Content)
            continue
        }
        chunks = append(chunks, chunk{kind: ln.Kind, lines: []string{ln.Content}})
        cur = &chunks[len(chunks)-1]
    }
    return chunks
}

func isFormatHeavy(f *diffparse.FileDiff, cfg Config) bool {
    if f.Additions+f.Deletions < FormatHeavyMinLines {
        return false
    }
    matched, total := 0, 0
    for _, h := range f.Hunks {
        var dels, adds []chunk
        for _, c := range splitChunks(h) {
            if c.kind == diffparse.LineKind('-') {
                dels = append(dels, c)
            } else {
                adds = append(adds, c)
            }
        }
        n := len(dels)
        if len(adds) < n {
            n = len(adds)
        }
        for i := 0; i < n; i++ {
            d, a := dels[i], adds[i]
            m := len(d.lines)
            if len(a.lines) < m {
                m = len(a.lines)
            }
            for j := 0; j < m; j++ {
                total++
                if stripWhitespace(d.lines[j]) == stripWhitespace(a.lines[j]) {
                    matched++
                }
            }
            total += abs(len(d.lines) - len(a.lines)) // 長い方の余りは不一致として分母のみ加算
        }
    }
    if total == 0 {
        return false
    }
    return float64(matched)/float64(total) >= FormatHeavyRatio
}

func abs(n int) int {
    if n < 0 {
        return -n
    }
    return n
}
```

#### large-file

`f.Additions + f.Deletions > 5000` または hunk 本文合計バイト数（全 `Line.Content` の `len()` 合計。
`SectionHeading` は含めない）`> 500 * 1024`。

```go
const (
    LargeFileMaxChangedLines = 5000
    LargeFileMaxHunkBytes    = 500 * 1024
)

func isLargeFile(f *diffparse.FileDiff, cfg Config) bool {
    if f.Additions+f.Deletions > LargeFileMaxChangedLines {
        return true
    }
    var total int
    for _, h := range f.Hunks {
        for _, ln := range h.Lines {
            total += len(ln.Content)
        }
    }
    return total > LargeFileMaxHunkBytes
}
```

#### binary

`diffparse.FileDiff.IsBinary` をそのまま返す。追加ロジックなし。

```go
func isBinary(f *diffparse.FileDiff, cfg Config) bool {
    return f.IsBinary
}
```

#### リスクルール: パス正規表現表

すべてパッケージ初期化時に `regexp.MustCompile` でコンパイルし、呼び出しの都度コンパイルしない（性能要件）。
`(?i)` は RE2 で大文字小文字非区別。`sql` と `docker`（basename 部分）は大文字小文字を区別しない
（本書で明示既定）。`ci-workflow` はパス区切りが常に `/` である前提（基準書 §4.1）で大文字小文字を区別する。

| ラベル | 判定方法 |
|---|---|
| `security-sensitive` | パス全体への部分一致 `(?i)(auth\|oauth\|security\|crypto\|passwd\|password\|secret\|token\|permission\|acl\|rbac)` |
| `ci-workflow` | `strings.HasPrefix(p, ".github/workflows/")` |
| `migration` | `(?i)(^\|/)migrations?(/\|$)`（複数形許容） |
| `sql` | suffix `.sql`（大文字小文字区別なし） |
| `api-surface` | suffix `.proto`、または basename（小文字化）に `openapi` か `swagger` を含む |
| `docker` | basename が `Dockerfile` で始まる、または（小文字化して）`compose` で始まり `.yml`/`.yaml` で終わる |

```go
// internal/noise/rules_risk.go
package noise

import (
    "path"
    "regexp"
    "strings"

    "github.com/Saber5656/Sentinel/internal/diffparse"
)

var securitySensitivePattern = regexp.MustCompile(
    `(?i)(auth|oauth|security|crypto|passwd|password|secret|token|permission|acl|rbac)`)
var migrationPattern = regexp.MustCompile(`(?i)(^|/)migrations?(/|$)`)

func isSecuritySensitive(f *diffparse.FileDiff, cfg Config) bool {
    return securitySensitivePattern.MatchString(displayPath(f))
}

func isCIWorkflow(f *diffparse.FileDiff, cfg Config) bool {
    return strings.HasPrefix(displayPath(f), ".github/workflows/")
}

func isMigration(f *diffparse.FileDiff, cfg Config) bool {
    return migrationPattern.MatchString(displayPath(f))
}

func isSQL(f *diffparse.FileDiff, cfg Config) bool {
    return strings.HasSuffix(strings.ToLower(displayPath(f)), ".sql")
}

func isAPISurface(f *diffparse.FileDiff, cfg Config) bool {
    p := displayPath(f)
    if strings.HasSuffix(p, ".proto") {
        return true
    }
    base := strings.ToLower(path.Base(p))
    return strings.Contains(base, "openapi") || strings.Contains(base, "swagger")
}

func isDocker(f *diffparse.FileDiff, cfg Config) bool {
    base := path.Base(displayPath(f))
    if strings.HasPrefix(base, "Dockerfile") {
        return true
    }
    lower := strings.ToLower(base)
    return strings.HasPrefix(lower, "compose") &&
        (strings.HasSuffix(lower, ".yml") || strings.HasSuffix(lower, ".yaml"))
}
```

### ノイズ・リスク判定関数の集約テーブル

`LabelFile` は以下の map を `noiseVocabulary`/`riskVocabulary` の順で for-range して呼び出す（if を 14 個
並べるより保守しやすく、順序の一貫性を構造的に保証できる。map の反復順序自体には依存しない）。

```go
// internal/noise/noise.go 内
type ruleFunc func(f *diffparse.FileDiff, cfg Config) bool

var noiseRules = map[string]ruleFunc{
    "lockfile": isLockfile, "generated": isGenerated, "vendored": isVendored, "minified": isMinified,
    "whitespace-only": isWhitespaceOnly, "format-heavy": isFormatHeavy, "binary": isBinary, "large-file": isLargeFile,
}
var riskRules = map[string]ruleFunc{
    "security-sensitive": isSecuritySensitive, "ci-workflow": isCIWorkflow, "migration": isMigration,
    "sql": isSQL, "api-surface": isAPISurface, "docker": isDocker,
}
```

### エラー処理（エラー種別 × メッセージ × exit code/HTTP status）

純粋パッケージであり I/O・パース・ネットワークを行わないため、**エラーを返す関数を 1 つも持たない**。
公開関数はすべて非 nil な値を返す（`LabelFile` は `f == nil` でも `Result{}`、`LabelAll` は `d == nil` でも
空 map）。exit code・HTTP status は本 Issue の対象外（呼び出し側の Issue D / Issue F が定義する）。

不正な `Config`（`Overrides` の存在しないパス、`DisabledRules` の存在しないルール ID）は**エラーにせず無視する**。
実装上は map 引き当てが単に成立しないだけで、特別なチェックコードは書かない。

### セキュリティ要件（共通 R 参照 + この Issue 固有）

| 要件 | 適用 |
|---|---|
| R1（単一ランタイム） | Go 標準ライブラリのみ（`path`,`regexp`,`strings`）。新規依存を追加しない |
| R8（untrusted テキストのエスケープ） | 直接該当しないが、`Result` は固定語彙のみを返すため diff 内容がラベル文字列へ混入することは構造的にない（`Overrides` の値をそのまま採用するケースを除く。未決事項 1） |
| DoS 耐性 | `isGeneratedContent` は added 行 50 行で打ち切る。正規表現はすべて alternation のみで量指定子のネストが無く ReDoS を起こさない構造 |
| パス由来の意図しない挙動 | `displayPath` は `diffparse.FileDiff` が既に検証済みの repo 相対パスをそのまま使う。path traversal 検証は Issue B/E の責務であり本 Issue は再検証しない |

### 決定性

同一の `(*diffparse.Diff, Config)` 入力に対し `LabelAll` は常に同一の `map[string]Result` を返す（`map` 自体の
反復順序は不定だが、値の集合として決定的）。`Result.Noise`/`Risk` は固定順序（§ノイズ語彙・リスク語彙）で
常に構築されるため **slice の要素順序も含めて**決定的である。乱数・時刻・環境変数・ファイルシステム参照を
一切行わない。テストでの検証方法: 同一入力で `LabelAll` を 2 回呼び `reflect.DeepEqual` で完全一致を確認する
（テスト #44）。

### パフォーマンス

基準: 1000 ファイル・合計 10MiB の diff を `LabelAll` に通したとき 1 秒未満で完了する（単発ベンチマークで
基準達成を確認すれば足りる。`benchstat` 比較は不要）。

達成の裏付け: 正規表現は `var` レベルで 1 回だけコンパイル / `isGeneratedContent` は 50 行で打ち切り /
`isWhitespaceOnly`・`isFormatHeavy` は `strings.Builder` を使い `+=` で連結しない / `LabelFile` はファイル単位で
完結するため将来の並列化余地はあるが**本 Issue のスコープでは並列化しない**（逐次実装で基準達成可能と想定。
超過時のみ実装者が検討してよいが、その場合も決定性を壊さないよう key ごとに独立した書き込みにすること）。

```go
// internal/noise/bench_test.go
package noise

import (
    "testing"
)

func BenchmarkLabelAll_1000Files10MiB(b *testing.B) {
    d := buildSyntheticDiff(1000, 10<<20) // 本ファイル内のヘルパー。diffparse.Diff を直接構築し
                                            // diffparse.Parse を経由しない（noise 自体の処理時間に限定するため）
    cfg := Config{}
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        _ = LabelAll(d, cfg)
    }
}
```

`buildSyntheticDiff(n, totalBytes)` は 1000 個の `*diffparse.FileDiff` を作り、各ファイルに 1 hunk・複数行を
持たせ、全ファイル合計の `Line.Content` バイト数が `totalBytes` に近づくよう行を生成するヘルパーとして
`bench_test.go` 内に実装する。

## 実装手順（番号付き。ファイル単位で「何を作り、何をテストするか」）

1. `internal/noise/noise.go` を作成する。`Config`/`Result` 型、`noiseVocabulary`/`riskVocabulary`、
   `LabelFile`/`LabelAll` を実装する（ルール関数は次ステップで追加するまでビルド不可）。
2. `internal/noise/rules_noise.go` を作成する。8 ノイズルール関数、`displayPath`、`stripWhitespace`、
   `noiseRules` map を実装する。
3. `internal/noise/rules_risk.go` を作成する。6 リスクルール関数、`riskRules` map を実装する。
4. `internal/noise/override.go` を作成する。Overrides 適用ロジックを
   `applyOverride(noise []string, cfg Config, path string) []string` として切り出す（`noise.go` から呼ぶ）。
5. `internal/noise/rules_noise_test.go` を作成する。§テスト計画 のノイズルール系ケースを table-driven で実装
   する（`*diffparse.FileDiff` をリテラル構築。`diffparse.Parse` には依存しない）。
6. `internal/noise/rules_risk_test.go` を作成する。§テスト計画 のリスクルール系ケースを実装する。
7. `internal/noise/noise_test.go` を作成する。Overrides/DisabledRules ケース、`LabelAll` の key 規則ケース、
   決定性ケースを実装する。
8. `internal/noise/testdata/` に、内容規則が絡むケース用の生 unified diff テキストを golden ファイルとして
   置く（任意。リテラル構築で足りるなら省略してよいが、人間レビュー用に 1〜2 個の現実的サンプルを推奨する）。
9. `internal/noise/bench_test.go` を作成する。`buildSyntheticDiff` と `BenchmarkLabelAll_1000Files10MiB` を実装し、
   `go test -bench=. -benchtime=1x ./internal/noise/` で 1 秒未満を手元確認する（CI ゲートには含めない）。
10. `go vet`、`gofmt -l`、`go test -race -cover` を実行し coverage 80% 以上を確認する。

## テスト計画（必須テストケース表: テスト名 / 入力 / 期待結果。攻撃ケースを含む）

すべて `internal/noise` 内の table-driven テストとして実装する。「入力」列は `diffparse.FileDiff` リテラルの
要点のみ記載する（実コードでは全フィールドを明示する）。

| # | テスト名 | 入力 | 期待結果 |
|---|---|---|---|
| 1 | lockfile/package-lock | `NewPath="package-lock.json"` | Noise に `lockfile` |
| 2 | lockfile/go.sum | `NewPath="go.sum"` | Noise に `lockfile` |
| 3 | lockfile/14件一括 | `NewPath` を固定リスト全件で反復（サブテスト） | 全件で Noise に `lockfile` |
| 4 | lockfile/ExtraLockfiles | `NewPath="poetry.lock.bak"`, `cfg.ExtraLockfiles=["poetry.lock.bak"]` | Noise に `lockfile` |
| 5 | lockfile/不一致 | `NewPath="mylockfile.txt"` | Noise に `lockfile` を含まない |
| 6 | generated/dist配下 | `NewPath="dist/bundle.js"` | Noise に `generated` |
| 7 | generated/pb.go | `NewPath="api/v1/service.pb.go"` | Noise に `generated` |
| 8 | generated/DO NOT EDIT | `NewPath="internal/x.go"`, Add行1行目=`"// Code generated by protoc-gen-go. DO NOT EDIT."` | Noise に `generated` |
| 9 | generated/マーカーが51行目 | Add行50行はマーカー無し、51行目にマーカー | Noise に `generated` を含まない（打ち切り確認） |
| 10 | generated/ExtraGenerated dir prefix | `NewPath="thirdparty-gen/x.go"`, `cfg.ExtraGenerated=["thirdparty-gen/"]` | Noise に `generated` |
| 11 | vendored/先頭要素 | `NewPath="vendor/lib/x.go"` | Noise に `vendored` |
| 12 | vendored/途中要素 | `NewPath="third_party/nested/pkg/x.go"` | Noise に `vendored` |
| 13 | vendored/basename一致は対象外 | `NewPath="src/vendor"`（ファイル名自体が vendor） | Noise に `vendored` を含まない |
| 14 | minified/.min.js | `NewPath="app.min.js"` | Noise に `minified` |
| 15 | whitespace-only/正例（インデントのみ） | Del=`"  foo()"`, Add=`"\tfoo()"` | Noise に `whitespace-only` |
| 16 | whitespace-only/負例（実変更混在） | Del=`"  foo()"`, Add=`"  bar()"` | Noise に `whitespace-only` を含まない |
| 17 | whitespace-only/負例（行並べ替え） | Del=`["  a","  b"]`, Add=`["b","a"]`（空白除去後に順序反転） | Noise に `whitespace-only` を含まない |
| 18 | whitespace-only/Del,Add双方0行 | Context 行のみ | Noise に `whitespace-only` を含まない |
| 19 | format-heavy/境界値19行 | Additions+Deletions=19、全ペア一致 | Noise に `format-heavy` を含まない |
| 20 | format-heavy/境界値20行 | Additions+Deletions=20、全ペア一致 | Noise に `format-heavy` |
| 21 | format-heavy/比率79% | 20行、一致比率が80%未満になるよう構成 | Noise に `format-heavy` を含まない |
| 22 | format-heavy/比率80% | 20行、一致比率がちょうど80%になるよう構成 | Noise に `format-heavy` |
| 23 | large-file/行数境界5000 | Additions+Deletions=5000 | Noise に `large-file` を含まない（`>` であり `>=` でない） |
| 24 | large-file/行数境界5001 | Additions+Deletions=5001 | Noise に `large-file` |
| 25 | large-file/バイト数境界 | 行数少・`Line.Content`合計=500KiB+1 | Noise に `large-file` |
| 26 | binary | `IsBinary=true` | Noise に `binary` |
| 27 | risk/security-sensitive 大文字 | `NewPath="src/Auth/Handler.go"` | Risk に `security-sensitive` |
| 28 | risk/security-sensitive 部分一致確認 | `NewPath="src/author/handler.go"`（`auth` を部分文字列として含む） | Risk に `security-sensitive`（部分一致仕様の回帰テスト） |
| 29 | risk/ci-workflow 正例 | `NewPath=".github/workflows/ci.yml"` | Risk に `ci-workflow` |
| 30 | risk/ci-workflow 負例 | `NewPath=".github/ISSUE_TEMPLATE/bug.md"` | Risk に `ci-workflow` を含まない |
| 31 | risk/migration 複数形 | `NewPath="db/migrations/0001_init.sql"` | Risk に `migration` と `sql` の両方 |
| 32 | risk/sql 大文字suffix | `NewPath="schema.SQL"` | Risk に `sql` |
| 33 | risk/api-surface proto | `NewPath="proto/service.proto"` | Risk に `api-surface` |
| 34 | risk/api-surface swagger大文字 | `NewPath="docs/SWAGGER.json"` | Risk に `api-surface` |
| 35 | risk/docker Dockerfile派生 | `NewPath="deploy/Dockerfile.prod"` | Risk に `docker` |
| 36 | risk/docker compose | `NewPath="compose.prod.yaml"` | Risk に `docker` |
| 37 | Overrides/none | 本来 Noise=`["lockfile"]` になるファイルに `cfg.Overrides[path]="none"` | Noise が空 slice。Risk は不変 |
| 38 | Overrides/強制ラベル | 本来 Noise が空のファイルに `cfg.Overrides[path]="lockfile"` | Noise が `["lockfile"]` の1要素のみ |
| 38b | Overrides/語彙外は無視 | 本来 Noise=`["lockfile"]` になるファイルに `cfg.Overrides[path]="typo-label"`（8語彙にも`"none"`にも不一致） | Noise は既定判定のまま `["lockfile"]`（上書きされない。エラーにもならない） |
| 39 | DisabledRules | `cfg.DisabledRules=["lockfile"]`, `NewPath="go.sum"` | Noise に `lockfile` を含まない |
| 40 | LabelAll/rename時のkey | `ChangeKind="renamed"`, `OldPath="old.go"`, `NewPath="new.go"` | map キーが `"new.go"` |
| 41 | LabelAll/削除時のkey | `ChangeKind="deleted"`, `OldPath="gone.go"`, `NewPath=""` | map キーが `"gone.go"` |
| 42 | LabelAll/nil Diff | `d = nil` | 空 map（非 nil） |
| 43 | LabelFile/nil FileDiff | `f = nil` | `Result{}` |
| 44 | 決定性/2回実行 | 同一 Diff+Config で `LabelAll` を2回呼ぶ | `reflect.DeepEqual` で完全一致 |
| 45 | ラベル順序/複数該当 | `vendor/app.min.js` の空白のみ変更 | Noise が `["vendored","minified","whitespace-only"]` の順 |

25 ケース以上（本表は 45 ケース）。攻撃・境界ケースは #9（打ち切り境界）、#13（basename 誤検知防止）、
#17（並べ替え誤検知防止）、#19-22（format-heavy 境界値）、#23-25（large-file 境界値）、#28（部分一致仕様の
回帰テスト）で担保する。

## 受け入れ基準（Definition of Done）

| 基準 | 内容 |
|---|---|
| CI ゲート全通過 | 基準書 §7 の 5 ゲート（gofmt / go vet / golangci-lint / go test -race -cover / govulncheck）すべて成功 |
| coverage | `internal/noise` の line coverage 80% 以上 |
| 新規依存ゼロ | `go.mod` 変更なし。import は `internal/diffparse` と stdlib（`path`,`regexp`,`strings`）のみ |
| 純粋性 | `internal/noise` 配下のいかなるファイルも `os`/`net`/`io`（テストコード除く）を import しない |
| 公開 API 一致 | 本書の `Config`/`Result`/`LabelFile`/`LabelAll` シグネチャと完全一致 |
| 決定性テスト green | テスト #44 が安定して green |
| ベンチマーク基準達成 | `BenchmarkLabelAll_1000Files10MiB` の単発計測で 1 回あたり 1 秒未満 |
| テスト表全件実装 | 本書 §テスト計画 の 45 ケースすべてが `go test` で実行される |

## 検証コマンド

```bash
cd internal/noise
gofmt -l .                                    # 差分ゼロであること
go vet ./...
golangci-lint run ./...
go test -race -cover ./...                    # 80% 以上
go test -bench=. -benchtime=1x -run=^$ ./...   # BenchmarkLabelAll_1000Files10MiB が 1 秒未満
govulncheck ./...
```

リポジトリルートから実行する場合は各コマンドの `./...` を `./internal/noise/...` に置き換える。

## 禁止事項（共通リスト + Issue 固有）

基準書 §5「全 Issue 共通の禁止事項」をすべて継承する。特に本 Issue に直接関わるもの:

| 禁止 | 代替 |
|---|---|
| go.mod への依存追加 | stdlib のみ（`path`,`regexp`,`strings`） |
| `internal/config` の import | 呼び出し側（Issue D）が詰め替える |
| `internal/diffparse` 以外の internal パッケージの import | 基準書 §2。`session`,`gitio`,`guardrails/*`,`viewer` 等は一切 import しない |
| `path.Match`/`filepath.Glob` によるパターンマッチ | `strings.HasPrefix`/`HasSuffix`/`Split` の明示的マッチャー |
| ルール関数内での `regexp.MustCompile` の都度呼び出し | パッケージレベル `var` で 1 回だけコンパイル |
| 文字列連結の `+=` によるループ内結合（大量データ想定箇所） | `strings.Builder` |
| map 反復順序に依存したラベル slice の構築 | `noiseVocabulary`/`riskVocabulary` の for-range |
| エラーを返す公開関数の追加 | 本パッケージの公開関数はすべて非 error 戻り値のみ |
| `Overrides`/`DisabledRules` の値バリデーション（未知IDでpanic等） | 黙って無視する |

## 確定事項（旧・未決事項。人間承認済み）

1. **`Config.Overrides` の強制ラベル値は語彙検証する**（確定）: `noiseVocabulary`（8 種）+ `"none"` の
   9 値のみ受理し、それ以外は無視して既定判定を使う（エラーにしない）。§処理フロー 手順4・
   テスト #38b で規定済み。

## 未決事項（あれば。A/B 選択肢つきで人間承認待ちを明示）

1. **rename/copy 時に旧パスへの `Overrides` 指定ができない点**
   - `LabelAll` の key 規則（rename は NewPath、delete は OldPath）により、rename されたファイルの旧パスを
     キーに `Overrides` を指定しても効果がない。
   - A案（本書の暗黙の前提）: 現状のまま。rename 後は新パスで再指定してもらう。
   - B案: `Overrides` の照合を NewPath と OldPath の両方で試みる。
   - 影響は小さいと判断し A 案のまま確定するが、Issue D 実装時に config UX 上の不満が出た場合は再検討する。

2. **`isGenerated` の `.generated.*` suffix 簡略化が要件意図と完全一致しない可能性**
   - `strings.Contains(base, ".generated.")` への単純化のため、`x.generated.min.js` は該当するが
     `.generatedfoo.js` のような偶然の部分文字列は該当しない。曖昧な場合は誤検知（見逃しより多重検知）側に
     倒す設計としたが、Issue 起票者の厳密な意図との完全一致は未検証。

3. **【解決済み 2026-07-03・リード裁定 A案】`config.NoiseConfig` へ `DisabledRules []string \`json:"disabledRules,omitempty"\`` を追加**する。
   session/config Issue の設計書に反映済み。`config.Noise → noise.Config` の詰め替えは
   `ExtraLockfiles` / `ExtraGenerated` / `Overrides` / `DisabledRules` の4フィールドがそのまま対応する。

## 参考（要件 doc の該当節、関連 Issue、基準書の節番号）

| 参考元 | 節 |
|---|---|
| 要件 doc | §6.3 ノイズ除去・優先順位付け（generated file検出・whitespace-only検出・format-only推定・risk label） |
| 要件 doc | §7 MVPの範囲（「generated / lockfile / whitespace-only のラベル付けと折りたたみ」が P0） |
| 基準書 | §2 リポジトリレイアウト・純粋層依存規則 |
| 基準書 | §3.2 `FileMeta.NoiseLabels`/`RiskLabels`、`FileViewState.NoiseOverride` |
| 基準書 | §4.1 `internal/diffparse` 公開 API（`FileDiff`/`Hunk`/`Line` の型定義） |
| 基準書 | §5 R1・R8 |
| 基準書 | §7 テスト・CI 標準 |
| 基準書 | §8 Issue ツリー（Issue J の行、Wave2） |
| 関連 Issue | Issue B（diffparse、依存元）、Issue D（消費者・詰め替え責務）、Issue G（viewer 表示）、Issue K・#4追記（triage/override） |
