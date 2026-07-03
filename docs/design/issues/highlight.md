> **親**: #2 / **Wave**: 5 / **依存（先行必須）**: #10, #16
> **必読**: 実装前に Epic #1 の「共通アーキテクチャ基準書」を必ず読むこと。本設計書は基準書に従属する。

---

# Issue H 設計書 — Viewer: syntax highlighting and word-level diff emphasis

| 項目 | 値 |
|---|---|
| Issue | H（親: #2） |
| 依存 | Issue B（diffparse の型）、Issue G（frontend MVP: render.js / dom.js / app.css） |
| 実装 Wave | Wave5（I、#7 と並列） |
| 所有 | `internal/intraline/`、`internal/viewer/api.go` への `parts` 変換追加、`internal/viewer/static/vendor/`、`render.js` のハイライト適用部、`app.css` のハイライト関連ルール |
| 基準書対応 | §4.5（intraline API 固定）、§4.6（`parts` JSON 形式固定）、ADR-2（highlight.js が唯一の非 stdlib 依存）、§5 R8、§6 |

## 背景 / 目的

要件 §6.2 は syntax highlight と word-level highlight をともに P0 として定義する。`git diff` は行単位の追加・削除しか示さないが、レビューでは「行のどこが変わったか」（word-level）と「何の言語か」（syntax）が読解速度を左右する。

本 Issue は 2 機能を実装する。

1. **word-level diff emphasis（intraline）**: 連続する削除行と追加行を対応付け、行内のどのトークンが変わったかを Go 側で計算し、テキスト片として API 経由で frontend へ渡す。
2. **syntax highlighting**: 拡張子から言語を判定し、ベンダリングした highlight.js で色付けする。

ADR-2 によりランタイム依存はゼロが原則だが、syntax highlight の自前実装は非現実的に高コストなため、**highlight.js のみを唯一の例外としてベンダリングする**（go.mod には追加しない）。intraline と syntax highlight は**同一行で併用しない**（理由は設計節で明記）。

## スコープ（やること）

| # | 内容 |
|---|---|
| 1 | `internal/intraline`: `DiffLine` / `PairLines` の実装（基準書 §4.5 シグネチャ固定） |
| 2 | `internal/viewer/api.go` の `handleDiff` に `PairLines` → `DiffLine` → テキスト片変換を追加し、`lineJSON` に `parts` を追加 |
| 3 | highlight.js v11 系 common languages ビルドのベンダリング（SHA-256 記録・照合、ライセンス同梱） |
| 4 | 拡張子 → 言語名の明示マップ（25 個以上） |
| 5 | `render.js` にハイライト適用部を追加。`setHighlighted` のみが `innerHTML` を使う唯一の例外 |
| 6 | `parts`（word-level 強調）の DOM 描画。変更片を `<span class="il-ch">` |
| 7 | 性能ガード（大きい行・大きいファイルでのハイライト skip） |
| 8 | `app.css` へのハイライト関連ルール追加（`.il-ch`、light/dark 切替） |
| 9 | Makefile `check` への vendor SHA-256 照合追加 |

## スコープ外（やらないこと・他 Issue の所有物）

| 対象 | 所有 |
|---|---|
| unified diff parser 本体（`diffparse.Hunk`/`Line` の型） | Issue B |
| `internal/viewer` の server/router/middleware/認証/CSP | Issue F |
| `lineJSON` の `k`/`c`/`on`/`nn`（`parts` 追加のみ本 Issue） | Issue F |
| render.js の全体構造・topbar・file-list・オーバーレイ・状態分岐 | Issue G |
| `dom.js` の `el()`/`attrAllowed()`/`clear()`、`state.js`、キーボード操作 | Issue G |
| noise / risk ラベルの判定 | Issue J |
| review decision / inline comment | Issue K |

## 依存関係

| 依存先 | 利用する API |
|---|---|
| Issue B `internal/diffparse` | `Hunk`/`Line`/`LineKind`（`PairLines` の引数型、`Content` の読み取りのみ） |
| Issue F `internal/viewer/api.go` の `handleDiff`/`lineJSON` | 本 Issue が `parts` を追記する対象 |
| Issue G `render.js`/`dom.js`/`app.css` | 本 Issue が拡張する対象（行テーブル描画部の `td.line-content`） |

`internal/intraline` は **`internal/diffparse` の型のみ** import してよい（基準書 §2 純粋層の依存規則）。他の internal パッケージへは依存しない。

## 所有するファイル・パッケージ（新規作成する全ファイルの一覧）

| ファイル | 内容 |
|---|---|
| `internal/intraline/intraline.go` | `Segment`/`DiffLine`/`PairLines` |
| `internal/intraline/tokenize.go` | トークン化（非公開関数でよい） |
| `internal/intraline/intraline_test.go` | テスト計画の Go テスト全種 |
| `internal/intraline/fuzz_test.go` | `FuzzDiffLine` |
| `internal/viewer/static/vendor/highlight.min.js` | ベンダリングした highlight.js 本体（common languages） |
| `internal/viewer/static/vendor/highlight.LICENSE` | BSD-3-Clause 全文 |
| `internal/viewer/static/vendor/highlight.SHA256` | SHA-256（hex、1 行） |
| `internal/viewer/static/vendor/github.css` / `github.css.SHA256` | light テーマ + ハッシュ |
| `internal/viewer/static/vendor/github-dark.css` / `github-dark.css.SHA256` | dark テーマ + ハッシュ |
| `internal/viewer/static/js/lang.js` | 拡張子 → 言語名マップ、`languageFor(path)` |
| `internal/viewer/jstests/lang.test.mjs` | `languageFor` のテスト |
| `internal/viewer/jstests/highlight.test.mjs` | `setHighlighted` の fallback 分岐テスト |

以下は**既存ファイルへの追記**（所有権は元 Issue のまま。本 Issue が追記内容を規定する。ファイル全体は上書きしない）:

| ファイル | 追記内容 | 元の所有 |
|---|---|---|
| `internal/viewer/api.go` | `intraline` import、`segmentsToParts`、`lineJSON.Parts` | Issue F |
| `internal/viewer/static/index.html` | `<link>` 2 本 + `<script src="/static/vendor/highlight.min.js">` | Issue G |
| `internal/viewer/static/js/render.js` | `parts` 分岐 + `setHighlighted` 呼び出し | Issue G |
| `internal/viewer/static/app.css` | `.il-ch` + テーマ切替 | Issue G |
| `Makefile` | `vendor-verify` を `check` の前提に追加 | Issue A |

## 設計

### データ構造 / API（基準書 §4.5 固定シグネチャ）

```go
package intraline

// Segment は Line.Content へのバイトオフセット [Start,End) と、その範囲が変更部分かを表す。
type Segment struct {
	Start, End int
	Changed    bool
}

// DiffLine は 1 対の行をトークン単位で比較し、各行の Segment 列を返す。
// 制限（超過で nil, nil。呼び出し側は「行全体強調」へ fallback）:
//   - len(oldLine) > 2000 または len(newLine) > 2000（バイト）
//   - トークン数（oldLine と newLine の合計）> 300
// nil, nil はエラーではない（error を返さない）。oldSegs/newSegs どちらかが nil なら fallback。
func DiffLine(oldLine, newLine string) (oldSegs, newSegs []Segment)

// PairLines は hunk 内の連続 Del 塊と、その直後の連続 Add 塊を index 順に対応付ける。
// 要素は [oldLineIndex, newLineIndex]（h.Lines のインデックス）。余りは含めない。
func PairLines(h *diffparse.Hunk) [][2]int

const (
	maxLineBytes = 2000
	maxTokens    = 300
)
```

#### トークン化規則（コピーして使える参照実装）

規則: 「unicode の Letter・Digit・`_` の連続を 1 トークン、それ以外は 1 文字を 1 トークン」。`_` はどの unicode 分類にも属さないため明示判定する。バイトオフセットで前進するため、マルチバイト文字でも rune 境界を壊さない。

```go
package intraline

import "unicode/utf8"
import "unicode"

type token struct{ Start, End int } // [Start, End) バイトオフセット

func isWordRune(r rune) bool {
	return unicode.IsLetter(r) || unicode.IsDigit(r) || r == '_'
}

// tokenize は 1 行をトークン列へ分割する。Line.Content は改行を含まない前提。
func tokenize(s string) []token {
	var toks []token
	i := 0
	for i < len(s) {
		r, size := decodeRuneAt(s, i)
		if isWordRune(r) {
			start := i
			i += size
			for i < len(s) {
				r2, size2 := decodeRuneAt(s, i)
				if !isWordRune(r2) {
					break
				}
				i += size2
			}
			toks = append(toks, token{start, i})
			continue
		}
		toks = append(toks, token{i, i + size})
		i += size
	}
	return toks
}

// decodeRuneAt: 不正 UTF-8 でも utf8.RuneError と長さ 1 を返すため、
// 呼び出し側は必ず 1 バイト以上前進でき、無限ループにならない。
func decodeRuneAt(s string, i int) (rune, int) {
	r, size := utf8.DecodeRuneInString(s[i:])
	if size == 0 {
		size = 1
	}
	return r, size
}
```

#### LCS 計算と Segment 化（コピーして使える完全な参照実装）

規則: トークン列同士の LCS を `O(n*m)` の DP で計算し、共通トークンを「不変」、それ以外を「変更」としてマークしたあと、隣接する同種マークを圧縮して 1 Segment にする。トークンの内容比較は文字列一致（同一文字列は位置が違っても LCS 上「同じ」）。

```go
package intraline

func DiffLine(oldLine, newLine string) ([]Segment, []Segment) {
	if len(oldLine) > maxLineBytes || len(newLine) > maxLineBytes {
		return nil, nil
	}
	oldToks := tokenize(oldLine)
	newToks := tokenize(newLine)
	if len(oldToks)+len(newToks) > maxTokens {
		return nil, nil
	}
	if len(oldToks) == 0 && len(newToks) == 0 {
		return nil, nil
	}

	oldStrs := tokenStrings(oldLine, oldToks)
	newStrs := tokenStrings(newLine, newToks)

	n, m := len(oldStrs), len(newStrs)
	dp := make([][]int, n+1)
	for i := range dp {
		dp[i] = make([]int, m+1)
	}
	for i := 1; i <= n; i++ {
		for j := 1; j <= m; j++ {
			switch {
			case oldStrs[i-1] == newStrs[j-1]:
				dp[i][j] = dp[i-1][j-1] + 1
			case dp[i-1][j] >= dp[i][j-1]:
				dp[i][j] = dp[i-1][j]
			default:
				dp[i][j] = dp[i][j-1]
			}
		}
	}

	oldMatched := make([]bool, n)
	newMatched := make([]bool, m)
	i, j := n, m
	for i > 0 && j > 0 {
		switch {
		case oldStrs[i-1] == newStrs[j-1] && dp[i][j] == dp[i-1][j-1]+1:
			oldMatched[i-1], newMatched[j-1] = true, true
			i--
			j--
		case dp[i-1][j] >= dp[i][j-1]:
			i--
		default:
			j--
		}
	}
	return segmentsFromTokens(oldToks, oldMatched), segmentsFromTokens(newToks, newMatched)
}

func tokenStrings(line string, toks []token) []string {
	out := make([]string, len(toks))
	for i, t := range toks {
		out[i] = line[t.Start:t.End]
	}
	return out
}

// segmentsFromTokens: トークンごとの共通/変更フラグを隣接圧縮する。
func segmentsFromTokens(toks []token, matched []bool) []Segment {
	var segs []Segment
	for k := 0; k < len(toks); {
		changed := !matched[k]
		start, end := toks[k].Start, toks[k].End
		k++
		for k < len(toks) && !matched[k] == changed {
			end = toks[k].End
			k++
		}
		segs = append(segs, Segment{start, end, changed})
	}
	return segs
}
```

`dp` は `maxTokens=300` の上限（合計）により最悪でも概ね 300×300 未満の int（高々十数 KB）に収まるため、追加のメモリガードは不要。

#### PairLines（コピーして使える参照実装）

規則: 「連続する Del 行の塊」を見つけ、その**直後**に続く「連続する Add 行の塊」を探し、`min(delLen, addLen)` 組だけ index 順に対応付ける。余りは対応なし。「直後」= Del 塊の最後の次の要素が Add 行であること（間に Context 行があれば対応付けない）。

```go
package intraline

import "github.com/Saber5656/Sentinel/internal/diffparse"

func PairLines(h *diffparse.Hunk) [][2]int {
	if h == nil {
		return nil
	}
	var pairs [][2]int
	lines := h.Lines
	i := 0
	for i < len(lines) {
		if lines[i].Kind != diffparse.Del {
			i++
			continue
		}
		delStart := i
		for i < len(lines) && lines[i].Kind == diffparse.Del {
			i++
		}
		delEnd := i
		if i >= len(lines) || lines[i].Kind != diffparse.Add {
			continue // 直後が Add でない → 対応付けなし
		}
		addStart := i
		for i < len(lines) && lines[i].Kind == diffparse.Add {
			i++
		}
		addEnd := i
		n := delEnd - delStart
		if m := addEnd - addStart; m < n {
			n = m
		}
		for k := 0; k < n; k++ {
			pairs = append(pairs, [2]int{delStart + k, addStart + k})
		}
	}
	return pairs
}
```

`diffparse.Del`/`Add` は issue-B-parser.md で確定した `LineKind` 定数（`Context=' '`, `Add='+'`, `Del='-'`, `NoNewline='\\'`）と一致する識別子名である（確定済み。旧未決事項 1 を参照）。

### API 層変換（`internal/viewer/api.go` への追記）

基準書 §4.6: 「`intraline.Segment` はバイトオフセットだが、API 層で必ずテキスト片へ変換する。オフセットを JSON に出してはならない」。

**理由**: Go の文字列はバイト列、JS の文字列は UTF-16 コードユニット列。日本語・絵文字を含む行では、Go のバイトオフセットを JS でそのまま index として使うと境界がずれる。この事故はマルチバイト行でしか顕在化しないため気づきにくい。構造的排除の方法は「サーバ側で必ずオフセットを解決し、JSON にはオフセットを一切出さない」こと。API 層は `Segment` で `Line.Content` を **Go 側で slice** し、結果の文字列断片だけを `parts` として返す。JS 側はオフセット計算を一切行わない。

```go
// lineJSON は Issue F 定義の既存構造体。Parts のみ本 Issue が追加。
type lineJSON struct {
	K     string     `json:"k"`
	C     string     `json:"c"`
	On    int        `json:"on"`
	Nn    int        `json:"nn"`
	Parts []partJSON `json:"parts,omitempty"` // 本 Issue が追加
}

// partJSON は基準書 §4.6 の parts 形式: {"t":"...","c":true/false}
type partJSON struct {
	T string `json:"t"`
	C bool   `json:"c"`
}

// segmentsToParts は Content を Segment 境界で slice し {t,c} 配列へ変換する。
// オフセットは一切 JSON へ出力しない。segs が nil なら nil を返す（parts 省略）。
func segmentsToParts(content string, segs []intraline.Segment) []partJSON {
	if segs == nil {
		return nil
	}
	parts := make([]partJSON, 0, len(segs))
	for _, s := range segs {
		// Segment は tokenize(content) 由来なので Start/End は常に有効な rune 境界。
		parts = append(parts, partJSON{T: content[s.Start:s.End], C: s.Changed})
	}
	return parts
}
```

`handleDiff` 内の呼び出し位置（Issue F の既存フローへの挿入。変数名は F の実装に合わせる）:

```go
for _, h := range fileDiff.Hunks {
	pairs := intraline.PairLines(h)
	pairedOld := make(map[int]int, len(pairs)) // oldLineIndex -> newLineIndex
	pairedNew := make(map[int]int, len(pairs)) // newLineIndex -> oldLineIndex
	for _, p := range pairs {
		pairedOld[p[0]], pairedNew[p[1]] = p[1], p[0]
	}
	hj := hunkJSON{ /* Header, SectionHeading は既存どおり */ }
	for li, line := range h.Lines {
		lj := lineJSON{ /* K, C, On, Nn は既存どおり */ }
		switch {
		case line.Kind == diffparse.Del:
			if ni, ok := pairedOld[li]; ok {
				oldSegs, _ := intraline.DiffLine(line.Content, h.Lines[ni].Content)
				lj.Parts = segmentsToParts(line.Content, oldSegs)
			}
		case line.Kind == diffparse.Add:
			if oi, ok := pairedNew[li]; ok {
				_, newSegs := intraline.DiffLine(h.Lines[oi].Content, line.Content)
				lj.Parts = segmentsToParts(line.Content, newSegs)
			}
		}
		hj.Lines = append(hj.Lines, lj)
	}
	resp.Hunks = append(resp.Hunks, hj)
}
```

`DiffLine` が `nil, nil` を返す場合、`Parts` は `omitempty` により JSON から省略される。frontend はこれを「word-level 強調なし」と解釈し、既存の行全体強調（`.line-add`/`.line-del` 背景色）へ自然にフォールバックする。**追加のフォールバック処理は frontend 側に不要**。

### 拡張子 → 言語名マップ（`static/js/lang.js`）

```js
// lang.js — 純粋モジュール。DOM/window 参照禁止（jstests で import 可能）
const EXT_MAP = {
  ".go": "go", ".js": "javascript", ".mjs": "javascript", ".cjs": "javascript",
  ".jsx": "javascript", ".ts": "typescript", ".tsx": "typescript", ".py": "python",
  ".rb": "ruby", ".rs": "rust", ".java": "java", ".kt": "kotlin", ".kts": "kotlin",
  ".swift": "swift", ".c": "c", ".h": "c", ".cpp": "cpp", ".cc": "cpp", ".hpp": "cpp",
  ".cs": "csharp", ".php": "php", ".sh": "bash", ".bash": "bash", ".zsh": "bash",
  ".sql": "sql", ".html": "xml", ".htm": "xml", ".css": "css", ".scss": "scss",
  ".json": "json", ".yaml": "yaml", ".yml": "yaml", ".toml": "ini", ".md": "markdown",
  ".xml": "xml", ".proto": "protobuf",
  // ".tf" は意図的にマップしない（確定事項。hljs common build に terraform 文法が無いため
  // languageFor は null を返し plaintext 表示にフォールバックする）。
};
const BASENAME_MAP = { Dockerfile: "dockerfile", Makefile: "makefile" };

// languageFor: repo 相対パス → highlight.js 言語識別子。未知拡張子・拡張子なしは null。
export function languageFor(path) {
  if (typeof path !== "string" || path === "") return null;
  const base = path.split("/").pop();
  if (BASENAME_MAP[base]) return BASENAME_MAP[base];
  const dot = base.lastIndexOf(".");
  if (dot <= 0) return null; // 拡張子なし、または ".env" のような隠しファイルは対象外
  return EXT_MAP[base.slice(dot).toLowerCase()] ?? null;
}
```

| 拡張子/basename | 言語 | 拡張子/basename | 言語 | 拡張子/basename | 言語 |
|---|---|---|---|---|---|
| `.go` | go | `.java` | java | `.sql` | sql |
| `.js` `.mjs` `.cjs` `.jsx` | javascript | `.kt` `.kts` | kotlin | `.html` `.htm` | xml |
| `.ts` `.tsx` | typescript | `.swift` | swift | `.css` | css |
| `.py` | python | `.c` `.h` | c | `.scss` | scss |
| `.rb` | ruby | `.cpp` `.cc` `.hpp` | cpp | `.json` | json |
| `.rs` | rust | `.cs` | csharp | `.yaml` `.yml` | yaml |
| `.php` | php | `.toml` | ini | `.md` | markdown |
| `.sh` `.bash` `.zsh` | bash | `.xml` | xml | `.proto` | protobuf |
| `Dockerfile`（basename） | dockerfile | `Makefile`（basename） | makefile | `.tf` | （マップなし＝plaintext） |

`.toml` は common languages に専用文法が無い前提で `ini` にマップする（確定）。`.tf`（Terraform）はhljs の common languages ビルドに terraform 文法が含まれないため、意図的に `EXT_MAP` から外し`null`（plaintext）へフォールバックさせることを確定する。マップ外・拡張子なし（`LICENSE`、`.gitignore` 等）も同様に `null` → plaintext。

### highlight.js のベンダリング手順（ADR-2 の唯一の例外）

手順どおり実行する。判断の余地を残さない。

**(a) バージョン固定と取得**: **highlight.js v11 系の最新パッチ**（実装時点の最新 v11.x タグ）を採用し、実際に採用したバージョン番号をコミットメッセージに記録する。取得元は highlight.js 公式 GitHub Releases、または公式が案内する CDN 配布先のいずれか一方。取得は手元で 1 回だけ行い、**ランタイムに CDN アクセスを組み込まない**（(e) 参照）。取得するのは **common languages を含むビルド**（主要言語があらかじめバンドルされた `highlight.min.js`。core-only の 0 言語版ではない）。同時にテーマ CSS 2 本（`github.css`、`github-dark.css`）も同一バージョンから取得する。

**(b) SHA-256 の記録と照合**: 取得直後に記録する。

```sh
shasum -a 256 internal/viewer/static/vendor/highlight.min.js | awk '{print $1}' \
  > internal/viewer/static/vendor/highlight.SHA256
shasum -a 256 internal/viewer/static/vendor/github.css | awk '{print $1}' \
  > internal/viewer/static/vendor/github.css.SHA256
shasum -a 256 internal/viewer/static/vendor/github-dark.css | awk '{print $1}' \
  > internal/viewer/static/vendor/github-dark.css.SHA256
```

各 `*.SHA256` は hex 64 文字 + 改行のみ。以後の再取得・更新時は必ず次で照合してからコミットする。

```sh
cd internal/viewer/static/vendor
shasum -a 256 -c <(printf '%s  highlight.min.js\n' "$(cat highlight.SHA256)")
shasum -a 256 -c <(printf '%s  github.css\n' "$(cat github.css.SHA256)")
shasum -a 256 -c <(printf '%s  github-dark.css\n' "$(cat github-dark.css.SHA256)")
```

`FAILED` が出たら破損または改変。コミットしない。

**(c) ライセンス同梱**: highlight.js は BSD-3-Clause。取得したバージョンの `LICENSE` 全文を改変せず `internal/viewer/static/vendor/highlight.LICENSE` として保存する。

**(d) テーマ CSS**: `github.css`（light）/ `github-dark.css`（dark）を同一バージョンからそのまま取得し (b) と同様に SHA-256 を記録する。改変しない（Sentinel 独自の上書きは `app.css` 側のみ）。

**(e) ランタイムでの CDN・ネットワークアクセス禁止**: `index.html` からの参照はすべて `/static/vendor/...` の相対パス。絶対 URL（`https://cdn...`）を `<script src>`/`<link href>` に書かない。基準書 §4.6 の CSP（`script-src 'self'; style-src 'self'`）が万一の書き漏れも実行時にブロックするが、そもそも書かないことを一次防御とする。highlight.js 自体もランタイムでネットワークアクセスしない（追加言語の動的ロードは使わない）。

**(f) Makefile への SHA 照合追加**: Issue A 所有の `Makefile` `check` ターゲットへ、以下相当を追加する。

```make
.PHONY: vendor-verify
vendor-verify:
	@cd internal/viewer/static/vendor && \
	for f in highlight.min.js github.css github-dark.css; do \
		want=$$(cat $$f.SHA256); got=$$(shasum -a 256 $$f | awk '{print $$1}'); \
		if [ "$$want" != "$$got" ]; then \
			echo "vendor-verify: $$f SHA-256 mismatch (want $$want, got $$got)"; exit 1; \
		fi; \
	done
	@echo "vendor-verify: OK"

check: vendor-verify
```

`Makefile` の記法・既存ターゲット名は Issue A の実装に従う。本 Issue は `vendor-verify` の名前と `check` への追加のみ固定要求する（未決事項 1）。

### innerHTML 唯一の例外の設計

基準書 §5 R8: 「innerHTML 禁止。唯一の例外は highlight.js 出力、Issue H の定義に従う」。本 Issue は次のとおり確定する。

**`render.js` の関数 `setHighlighted(codeEl, text, lang)` のみが `innerHTML` を使用してよい。他のいかなるファイル・関数も禁止。**

```js
// SECURITY: innerHTML はこの関数以外で使用禁止。
// hljs.highlight は入力を内部でHTMLエスケープしてから span を付与するため安全。
// 第二防衛: CSP script-src 'self'、第三防衛: lang は拡張子マップ由来の固定値のみ。
export function setHighlighted(codeEl, text, lang) {
  if (!window.hljs || !lang) { codeEl.textContent = text; return; }
  try {
    codeEl.innerHTML = window.hljs.highlight(text, { language: lang, ignoreIllegals: true }).value;
  } catch (_e) { codeEl.textContent = text; }
}
```

3 層防御: (1) `hljs.highlight()` は内部で HTML エスケープしてから `<span class="hljs-...">` を付与する（主防御）。(2) CSP `script-src 'self'`（Issue F 実装済み）が万一の回避経路も実行ブロックする（縦深防御）。(3) `lang` は `languageFor(path)` の戻り値（固定文字列集合）または `null` のみを渡す（入力面の最小化）。

fallback 規則（**クラッシュ禁止**。以下いずれかで必ず `textContent` へ落ちる）:

| 条件 | 挙動 |
|---|---|
| `window.hljs` 未定義（vendor 読み込み失敗等） | `textContent` へ即 fallback |
| `lang` が `null`（未知拡張子） | `textContent` へ即 fallback（plaintext） |
| `hljs.highlight()` が例外を投げる | `try/catch` で捕捉し `textContent` へ fallback |

`setHighlighted` はハイライト専用であり、word-level 強調（`parts`）の描画には使わない。

### parts（word-level 強調）の描画とハイライトとの併用規則

**併用しない**: 1 行に対して intraline（`parts`）と syntax highlight（`setHighlighted`）を同時適用しない。複雑さ回避の設計判断。理由: (1) `parts` はテキスト片、これに hljs の色付け `<span>` を重ねるには「トークン境界と intraline 境界を両立する二重ネスト DOM」が必要で、境界ずれが文字欠落・重複の事故要因になる。(2) word-level 強調は「どこが変わったか」、syntax highlight は「何の言語か」を示す。変更行ではレビュー時に前者の優先度が高い。

| 行の種類 | `parts` の有無 | 適用する強調 |
|---|---|---|
| del / add 行 | あり | intraline のみ。各片を `<span>`（変更片は `class="il-ch"`）。syntax highlight なし |
| del / add 行 | なし（2000B超・300トークン超等） | syntax highlight のみ。行全体強調（`.line-add`/`.line-del` 背景色）は維持 |
| context 行 | 常に無し | syntax highlight のみ |
| `\`（NoNewline）行 | 常に無し | 強調なし。Issue G 仕様の固定文字列を表示 |

`parts` がある行の DOM 構築（`render.js` への追記。`dom.el` を使う）:

```js
import { el } from "./dom.js";

// render.js — parts がある行の td.line-content の中身を構築する。
function buildLineContentWithParts(parts) {
  const frag = document.createDocumentFragment();
  for (const part of parts) {
    if (part.c) frag.append(el("span", { class: "il-ch" }, part.t));
    else frag.append(document.createTextNode(part.t));
  }
  return frag;
}
```

`part.t` は `el()` のテキスト子ノードとしてのみ渡す（属性値・`innerHTML` への使用禁止。`dom.el` は文字列引数を常に `createTextNode` 経由にするため、この関数を経由する限り構造的に安全）。

`parts` が無い行での呼び出し:

```js
import { languageFor } from "./lang.js";

// render.js — parts が無い行の td.line-content を構築する。
function renderPlainOrHighlighted(td, content, filePath, sizeClass, lineCount) {
  const lang = highlightAllowed(sizeClass, lineCount, content) ? languageFor(filePath) : null;
  if (lang) setHighlighted(td, content, lang);
  else td.textContent = content;
}
```

### 性能ガード

| ガード | 条件 | 挙動 |
|---|---|---|
| 行長 | `content.length > 2000`（UTF-16 コードユニット基準） | その行は syntax highlight skip、`textContent` 描画。`parts` があれば intraline は適用 |
| ファイル行数 | 展開ファイルの全 hunk 合計行数 > 5000 | ファイル全体で syntax highlight off（全行 plain）。intraline は行ごと独立評価なので継続適用 |
| 展開状態 | ハイライトは**展開されたファイルのみ**対象 | 未展開は diff を fetch しないため計算自体が発生しない（Issue G 既存動作） |
| sizeClass | `meta.guardrails.sizeClass === "large"` | 構文ハイライト**全面 off**。**intraline は維持**（del/add の word-level 強調は sizeClass 非依存） |

```js
// render.js — 性能ガード判定。totalLines は現在描画対象 file の hunks 内合計行数。
function highlightAllowed(sizeClass, totalLines, content) {
  if (sizeClass === "large") return false;
  if (totalLines > 5000) return false;
  if (content.length > 2000) return false;
  return true;
}
```

Go 側の intraline（`DiffLine`）は独自に 2000B/300トークン超で `nil` を返すため、Go 側ガードは §4.5 のシグネチャに内包済み（本節では再定義しない）。frontend 側ガードは **syntax highlight にのみ**適用し、intraline の有無は `parts` フィールドの有無でそのまま判定する（frontend は独自再判定しない）。

### CSS（`app.css` への追記）

```css
.il-ch {
  background: var(--il-ch-bg, #fff3b0);
  border-radius: 2px;
}
@media (prefers-color-scheme: dark) {
  .il-ch { --il-ch-bg: #5a4a12; }
}
```

`index.html` の `<head>` への追加（`media` で light/dark 自動切替。JS 側の動的切替ロジックは持たない）:

```html
<link rel="stylesheet" href="/static/vendor/github.css" media="(prefers-color-scheme: light)">
<link rel="stylesheet" href="/static/vendor/github-dark.css" media="(prefers-color-scheme: dark)">
<script src="/static/vendor/highlight.min.js"></script>
<script type="module" src="/static/js/main.js"></script>
```

`highlight.min.js` は既存の `<script type="module">` より**前**、`type` 属性なし（通常スクリプト）で追加する。`main.js` 実行時に `window.hljs` が存在する順序を保証するため。

### 処理フロー（ステップ列挙）

サーバ側（`handleDiff` への挿入）:

1. `fileDiff.Hunks` を走査する（既存）。
2. 各 `Hunk` について `PairLines(h)` を 1 回呼び、`pairedOld`/`pairedNew` の対応表を作る。
3. `Hunk.Lines` 走査時、Del/Add でペア相手が存在する行のみ `DiffLine` を呼び `segmentsToParts` で変換して `Parts` にセットする。
4. ペアなし・Context・NoNewline は `Parts` を設定しない（`nil` のまま。JSON では省略）。
5. 通常どおり `diffResp` を JSON エンコードして返す。

クライアント側（`render.js` の行描画への挿入）:

1. 展開済みファイルの各行について `line.parts` の有無を確認する。
2. あれば `buildLineContentWithParts` で構築（syntax highlight なし）。
3. なければ `highlightAllowed` を評価し、true かつ `languageFor` が非 null なら `setHighlighted`、それ以外は `textContent`。
4. `line.k === "\\"` 行は Issue G の既存仕様（固定文字列）が優先し本ロジックを適用しない。

### エラー処理

新しい HTTP エンドポイントは追加しない（既存 `GET .../diff` の応答形状を拡張するのみ）ため、新規 HTTP エラーコードは発生しない。

| 状況 | 発生層 | 挙動 |
|---|---|---|
| `DiffLine` が `nil, nil`（サイズ超過等） | サーバ | `Parts` 未設定（`omitempty` で省略）。status は変わらず 200 |
| `PairLines` が対応を見つけられない | サーバ | 対応表に含まれず該当行は `Parts` 未設定のまま。エラーではない |
| `window.hljs` 未定義 | frontend | `setHighlighted` が `textContent` へ fallback。ユーザーへのエラー表示なし |
| `hljs.highlight()` が例外 | frontend | `try/catch` で捕捉し `textContent` へ fallback。ログ出力は行わない（未決事項 2） |
| `languageFor` が `null` | frontend | `setHighlighted` を呼ばず `textContent`（通常の plaintext パス） |
| vendor SHA-256 不一致 | ビルド/CI（`make check`） | `vendor-verify` が exit 1。CI 失敗（実行時エラーではなく供給チェーン検証） |

### セキュリティ要件（共通 R 参照 + この Issue 固有）

| 要件 | 実装 |
|---|---|
| R8（XSS） | `innerHTML` は `setHighlighted` 1 箇所のみ。3 層防御（hljs 内部エスケープ／CSP `script-src 'self'`／`lang` 入力面制限） |
| R8（`parts` 描画） | `part.t` は必ず `dom.el` のテキスト子ノード経由。属性値・`innerHTML` に使わない |
| ADR-2（依存ゼロの例外） | highlight.js は go.mod 非追加。`static/vendor/` への静的アセットのみ。SHA-256 照合で改変・すり替えを検出 |
| サプライチェーン | vendor は取得時に SHA-256 記録、`make check` で毎回照合。CDN 動的取得はランタイムに一切組み込まない |
| CSP 整合 | `<script>`/`<link>` はすべて `/static/...` same-origin パス。§4.6 の CSP に適合 |
| R7（オフセット非漏洩） | `Segment.Start/End` はサーバ内でのみ消費し、JSON へ一切出力しない |
| 純粋層の依存規則 | `internal/intraline` は `internal/diffparse` の型のみ import。他の internal・非標準ライブラリへ依存しない |

## 実装手順（番号付き）

1. `internal/intraline/tokenize.go`: `token`/`isWordRune`/`tokenize`/`decodeRuneAt`。テスト: ASCII・日本語・絵文字混在行でトークン境界がバイト境界と一致すること。
2. `internal/intraline/intraline.go`: `Segment`/`DiffLine`（LCS 含む）/`PairLines`。
3. `internal/intraline/intraline_test.go`: 下記テスト計画の Go テストケース全種。
4. `internal/intraline/fuzz_test.go`: `FuzzDiffLine` を seed corpus 付きで実装（CI は通常テストのみ実行）。
5. `internal/viewer/api.go` への追記: `intraline` import、`segmentsToParts`、`handleDiff` ループへの `Parts` 設定挿入、`lineJSON.Parts` 追加。テスト: 既存 golden ファイルへ `parts` を含むケース追加、またはマルチバイト行の新規 golden ファイルを追加。
6. highlight.js のベンダリング: 手順 (a)〜(d) を実施し `static/vendor/` の 7 ファイルを作成。テスト: `shasum -a 256 -c` の照合が成功することを確認。
7. `Makefile` への追記: `vendor-verify` を追加し `check` の依存に加える。テスト: 1 バイト改変で失敗することを確認。
8. `internal/viewer/static/js/lang.js`: `EXT_MAP`/`BASENAME_MAP`/`languageFor`。
9. `internal/viewer/jstests/lang.test.mjs`: マップ表の代表ケース + 未知拡張子 + 拡張子なし + `Dockerfile`/`Makefile` basename。
10. `render.js` への追記: `setHighlighted`、`buildLineContentWithParts`、`highlightAllowed`、`renderPlainOrHighlighted`、行描画ループの分岐（parts 優先 → highlight → plain）。
11. `internal/viewer/jstests/highlight.test.mjs`: `setHighlighted` の fallback 分岐（hljs 不在／lang null／highlight 例外）をモックで検証。
12. `index.html` への追記: `<link>` 2 本と `<script src="...highlight.min.js">` を既存 module script より前に追加。
13. `app.css` への追記: `.il-ch` とダークテーマ切替。
14. 結合確認: 日本語行の word-level 強調、既知拡張子の色付け、未知拡張子の plaintext、large session でのハイライト off を目視確認。

## テスト計画（必須テストケース表）

### Go テスト（`internal/intraline`）

| # | テスト名 | 入力 | 期待結果 |
|---|---|---|---|
| 1 | same_line_all_common | `DiffLine("foo bar", "foo bar")` | 両戻り値とも全 Segment が `Changed:false` |
| 2 | fully_different | `DiffLine("aaa", "zzz")` | 共通トークン 0 個。全 Segment が `Changed:true` |
| 3 | single_word_replaced | `DiffLine("let x = 1", "let x = 2")` | `"1"`/`"2"` のみ `Changed:true`、他は `false` |
| 4 | multibyte_boundary | `DiffLine("こんにちは世界", "こんにちは地球")` | 全 Segment の `Start`/`End` が rune 境界に一致（`content[s.Start:s.End]` が `utf8.ValidString`）。`"こんにちは"` は `false`、`"世界"`/`"地球"` は `true` |
| 5 | over_2000_bytes | 2001 バイトの行 + 短い行 | `oldSegs == nil && newSegs == nil` |
| 6 | exactly_2000_bytes | ちょうど 2000 バイト同士 | `nil` を返さない（境界値は許容） |
| 7 | over_300_tokens | 合計 301 トークン | `nil, nil` |
| 8 | exactly_300_tokens | 合計ちょうど 300 トークン | `nil` を返さない |
| 9 | both_empty | `DiffLine("", "")` | `nil, nil` |
| 10 | one_empty | `DiffLine("", "added")` | newSegs は全体 `Changed:true` の 1 Segment |
| 11 | pair_lines_basic | `-a -b -c` の直後 `+x +y` | `[[0,3],[1,4]]`（余り `-c` は対応なし） |
| 12 | pair_lines_equal_len | `-a -b` の直後 `+x +y` | `[[0,2],[1,3]]` |
| 13 | pair_lines_context_between | `-a` context `+x` | 対応なし（`[]`/`nil`） |
| 14 | pair_lines_no_del | `+x +y` のみ | `nil`/`[]` |
| 15 | pair_lines_multiple_blocks | `-a +b` context `-c -d +e +f` | 各ブロック独立対応（`[[0,1],[3,5]]`、混線しない） |
| 16 | pair_lines_nil_hunk | `PairLines(nil)` | `nil`（panic しない） |

**FuzzDiffLine**: seed corpus は表 1〜10 の入力ペア、ASCII/日本語/絵文字（4バイトUTF-8）を含む行、タブ・連続空白を含む行、不正 UTF-8（`string([]byte{0xff,0xfe})`）を含む行を最低 8 件、`testdata/fuzz/FuzzDiffLine/` にコミットする。検証: (1) panic しない、(2) 非 nil 戻り値の Segment が昇順・重複なく連続し `segs[0].Start==0`、`segs[i].End==segs[i+1].Start`、`segs[last].End==len(s)`。

### API 層プロパティテスト（`internal/viewer`）

| # | テスト名 | 入力 | 期待結果 |
|---|---|---|---|
| 17 | parts_concat_equals_content | マルチバイト del/add ペアを含む fixture、`GET .../diff?file=0` | `parts` がある各行で `parts.map(p=>p.t).join("")` が元の `Line.Content` と**完全一致**（ランダム生成した複数の日本語混在行ペアで検証） |
| 18 | parts_omitted_when_nil | 2001 バイトの行を含む del/add ペア | 応答 JSON の該当行に `parts` キーが存在しない |
| 19 | parts_no_offset_leak | 通常 fixture の応答 JSON 全体 | JSON 文字列表現に `"start"`/`"Start"`/`"end"`/`"End"` キーが一切出現しない |
| 20 | context_line_no_parts | context 行を含む fixture | context 行の JSON に `parts` キーが存在しない |

### jstests

| # | テスト名 | 入力 | 期待結果 |
|---|---|---|---|
| 21 | highlight/no_hljs | `window.hljs` 未定義で `setHighlighted(fakeEl,"text","go")` | `textContent==="text"`、`innerHTML` への書き込みなし |
| 22 | highlight/no_lang | hljs モック定義、`lang=null` | `textContent` へ fallback。`hljs.highlight` 未呼び出し |
| 23 | highlight/hljs_throws | `hljs.highlight` が例外を投げるモック | `textContent` へ fallback。例外で終了しない |
| 24 | highlight/hljs_success | 正常モック（`highlight()`→`{value:"<span>x</span>"}`） | `innerHTML` に `"<span>x</span>"` |
| 25 | lang/known_ext | `languageFor("internal/cli/diff.go")` | `"go"` |
| 26 | lang/unknown_ext | `languageFor("README.LICENSE")` | `null` |
| 27 | lang/no_ext | `languageFor("Makefile")` | `"makefile"` |
| 28 | lang/dotfile | `languageFor(".env")` | `null` |
| 29 | lang/case_insensitive_ext | `languageFor("main.GO")` | `"go"` |

## 受け入れ基準（Definition of Done）

- [ ] `internal/intraline` が基準書 §4.5 のシグネチャと完全一致
- [ ] Go テスト表 1〜16 が全実装・パス
- [ ] `FuzzDiffLine` が seed corpus 8 件以上でコミット、通常テストとして `go test -race -cover ./internal/intraline/...` にパス（fuzz 実行自体は §7 により手動/nightly）
- [ ] API 層プロパティテスト 17〜20 が全パス（特に 17: マルチバイト連結一致、19: オフセット非出現）
- [ ] jstests 21〜29 が `node --test internal/viewer/jstests/` で全パス
- [ ] `static/vendor/` に 7 ファイル（本体・LICENSE・SHA256×3）が揃っている
- [ ] `make vendor-verify`（または `check` 経由）が成功する
- [ ] **innerHTML 使用箇所が `setHighlighted` 1 箇所のみ**であることを次で確認する:
      ```sh
      grep -c "\.innerHTML" internal/viewer/static/js/render.js   # 1 であること
      grep -rl "\.innerHTML" internal/viewer/static/js/ | wc -l   # 1 であること（innerHTML を含むファイルが 1 個のみ）
      ```
- [ ] `grep -rn "insertAdjacentHTML\|document\.write\|outerHTML" internal/viewer/static/js/` の出力が空
- [ ] `internal/intraline` の line coverage 80% 以上
- [ ] CI ゲート全通過（基準書 §7）
- [ ] **新規 Go 依存ゼロ**（go.mod 差分なし）。highlight.js は静的アセットであり go.mod 依存ではない
- [ ] `grep -n "src=\"http\|href=\"http" internal/viewer/static/index.html` の出力が空（絶対 URL 不使用）
- [ ] del/add 行で `parts` があるとき `hljs-` クラスの `<span>` が同時出現しない（手動 DOM 確認）

## 検証コマンド

```sh
gofmt -l . && go vet ./...
golangci-lint run ./internal/intraline/... ./internal/viewer/...
go test -race -cover ./internal/intraline/... ./internal/viewer/...
govulncheck ./...

# fuzz（手動実行。§7 によりCIでは通常テストのみ）
go test -run=^$ -fuzz=FuzzDiffLine -fuzztime=30s ./internal/intraline/

make vendor-verify
node --test internal/viewer/jstests/

# innerHTML 唯一性
grep -c "\.innerHTML" internal/viewer/static/js/render.js
grep -rl "\.innerHTML" internal/viewer/static/js/ | wc -l
grep -rn "insertAdjacentHTML\|document\.write\|outerHTML" internal/viewer/static/js/

# 絶対 URL 混入チェック
grep -n "src=\"http\|href=\"http" internal/viewer/static/index.html
```

## 禁止事項（共通リスト + Issue 固有）

基準書 §5 の共通禁止事項（依存追加 / `sh -c` / `bufio.Scanner` / `math/rand` / innerHTML の 1 箇所例外を除く使用 / `http.FileServer(http.Dir(...))` / 0644 書き込み / 未検証 git 引数 / ローカル絶対パス出力 / ローカル時刻 / fmt.Sprintf での HTML・URL 組み立て）に加え、本 Issue 固有:

1. `internal/intraline` から `internal/diffparse` 以外の internal パッケージへの依存禁止
2. `Segment.Start`/`Segment.End` を JSON 応答に出力すること禁止。必ず `segmentsToParts` でテキスト片へ変換してから出力する
3. `setHighlighted` 以外での `innerHTML`/`insertAdjacentHTML`/`outerHTML` 使用禁止
4. `part.t` を `innerHTML`・属性値・URL に使うこと禁止（テキスト子ノードのみ）
5. `static/vendor/` 配下ファイルへの手動編集禁止（配布物をそのまま使う。独自スタイル上書きは `app.css` のみ）
6. highlight.js 追加言語の CDN 動的ロード禁止
7. SHA-256 照合をスキップした vendor ファイル更新（`*.SHA256` 未再生成での本体差し替え等）の禁止
8. del/add 行で `parts` が存在するとき syntax highlight を同時適用すること禁止
9. `DiffLine`/`PairLines` の戻り値仕様を呼び出し側で独自に再実装・上書きすること禁止

確定済み事項（旧未決事項。人間承認済み）:

- **`diffparse.LineKind` の named constant 名**: issue-B-parser.md の定義（`Context=' '`,
  `Add='+'`, `Del='-'`, `NoNewline='\\'`）と一致することを確認済み。本書の参照実装（`PairLines` 内の
  `diffparse.Del`/`diffparse.Add` 等）はこの確定名をそのまま使用する（旧未決事項 1、A 案で確定）。
- **`.toml`/`.tf` のマップ**: `.toml` は `ini` を採用、`.tf` は hljs common build に terraform 文法が
  無いため plaintext（マップから除外）に確定（旧未決事項 2、A/B の折衷で確定。上記「拡張子 →
  言語名マップ」節に反映済み）。

## 未決事項（あれば。A/B 選択肢つきで人間承認待ちを明示）

| # | 事項 | 選択肢 | 推奨 |
|---|---|---|---|
| 1 | `Makefile` の実際の記法・既存 target 名は Issue A の実装に依存し本 Issue からは確認できない | A: `vendor-verify` という target 名をそのまま実装してもらう（推奨） / B: Issue A 確定後に本 Issue 側が target 名を合わせる | A。命名衝突が発覚した場合のみ B |
| 2 | `hljs.highlight()` 例外時の診断ログ出力有無（本設計は無出力） | A: 無出力を維持（推奨。ユーザー向け UI に影響しないエラーでコンソールノイズを避ける） / B: `console.warn` を 1 行出す | A |
| 3 | highlight.js の具体的な採用パッチバージョンは本設計では固定できない（実装時点の最新 v11.x 方針のみ確定） | A: 実装エージェントが着手時点の最新 v11.x を採用しコミットメッセージにバージョンを記録（推奨） / B: 人間が事前に具体バージョンを指定してから着手する | A（SHA-256 照合で改変検知は担保される） |

## 参考

- 基準書: §4.5（`internal/intraline` 固定シグネチャ）、§4.6（`parts` JSON 形式・diff 応答仕様）、ADR-2（依存ゼロと highlight.js 例外）、§2（純粋層依存規則・`vendor/` レイアウト）、§5 R8（innerHTML 唯一例外）、§6（frontend enforcement 行）、§7（テスト・CI 標準・fuzz corpus 方針）、§8（Issue H の親・依存・所有パッケージ）
- 要件: `docs/requirements/product-requirements-ja.md` §6.2（syntax highlight・word-level highlight が P0）、§7（MVP 範囲）
- 関連 Issue: B（`diffparse` 型の提供元）、F（`api.go`/`handleDiff`/`lineJSON` の既存所有者。本 Issue が追記）、G（`render.js`/`dom.js`/`app.css`/`index.html` の既存所有者。本 Issue が追記）、A（`Makefile` の既存所有者）
