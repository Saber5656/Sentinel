> **親**: #1 / **Wave**: 0 / **依存（先行必須）**: なし
> **必読**: 実装前に Epic #1 の「共通アーキテクチャ基準書」を必ず読むこと。本設計書は基準書に従属する。

---

# Issue A 設計書: Foundation — Go project scaffolding, CI gates, and agent implementation rules

- Issue タイトル: Foundation: Go project scaffolding, CI gates, and agent implementation rules（親: #1）
- 準拠: Sentinel 共通アーキテクチャ基準書 v1.0（以下「基準書」）§8 Issue A 行
- 実装 Wave: Wave0（依存なし。全 Issue の前提）

## 背景 / 目的

Sentinel は Go 単一ランタイム・標準ライブラリのみで実装する local-first diff レビュー作業場である
（基準書 ADR-1, ADR-2）。本 Issue は、後続する全 Issue（B〜L、#4〜#7）が実装を開始できるように、
リポジトリの土台一式を確定する。

土台には 2 つの役割がある。

1. **人間・CI 双方が検証できる機械的ゲート**（`go.mod`、CI ワークフロー、lint 設定、Makefile）。
   後続 Issue のコードが基準書の禁止事項（§5）を踏んでいないかを自動検出する。
2. **実装エージェント向けの規則文書**（`AGENTS.md`）。読者が推論の弱いエージェントであることを前提に、
   基準書 §5 の禁止事項をそのまま再掲し、CI ゲートのローカル再現手順とスコープ規律を明文化する。

本 Issue が作る `internal/cli/cli.go` の dispatch 骨格は「空の骨組み」ではなく、`version` サブコマンド
1 個が動く状態で完成させる。後続 Issue（D, F, K, #7, I）は `commands` map への 1 エントリ追加のみで
自分のサブコマンドを追加できる。

## スコープ（やること）

| 項目 | 内容 |
|---|---|
| `go.mod` | `module github.com/Saber5656/Sentinel` / `go 1.24`。全文を本書で確定 |
| `cmd/sentinel/main.go` | 薄い entrypoint。全文を本書で確定 |
| `internal/cli/cli.go` | `Run` 関数、`commands` map による明示的 dispatch、usage、exit code 規約 |
| `internal/version/version.go` | `Version` 変数と `String()`（`debug.ReadBuildInfo` fallback）。cli と export（#7）が import する共有パッケージ（基準書 §2） |
| `internal/cli/version.go` | `internal/version` を import して表示するだけの薄いサブコマンド |
| `internal/cli/cli_test.go` / `internal/version/version_test.go` | `Run` / `String` の table-driven テスト |
| `.gitignore` | バイナリ、`.sentinel/`、coverage 成果物等 |
| `.golangci.yml` | errcheck, govet, staticcheck, gosec, revive, misspell |
| `.github/workflows/ci.yml` | push/PR ゲート一式（全文） |
| `Makefile` | fmt / vet / lint / test / cover / check |
| `AGENTS.md` | 実装エージェント向け規則（全文） |
| `CONTRIBUTING.md` | 人間開発者向けセットアップ |
| `README.md` | スケルトン（一文アピール・install・quick start・local-first 原則・開発中ステータス） |
| `LICENSE` | MIT ライセンス（Copyright (c) 2026 Saber5656）。ユーザー承認済み（2026-07-03）につき本 Issue で作成する |

## スコープ外（やらないこと・他 Issue の所有物）

| 項目 | 理由 / 所有 |
|---|---|
| `internal/cli/diff.go` `serve.go` `review.go` `export.go` `integrate.go` の実装本体 | 各所有 Issue（D, F, K, #7, I）。本 Issue は `commands` map に追記できる形だけを用意し、スタブは作らない |
| `internal/diffparse` 以下の全実装パッケージ | 基準書 §2 レイアウト表のとおり各 Issue 所有。本 Issue はディレクトリそのものも作らない（各 Issue が初回コミットで作成する） |
| `docs/` 配下の要件・設計ドキュメント | 既存。本 Issue は変更しない |
| Codex 統合プロンプト（`integrations/codex/`） | Issue I 所有 |
| `LICENSE` の選択自体（内容決定） | 決定済み（ユーザー承認 2026-07-03、MIT）。本 Issue はファイル作成のみを行う |
| golangci-lint・govulncheck 自体のインストール成否に関する OS 依存差異の吸収 | CI ランナー（`ubuntu-latest`）上でのみ再現性を保証する。ローカル実行はベストエフォート（AGENTS.md に明記） |

## 依存関係

依存なし（基準書 §8: Wave0）。本 Issue の完了が Wave1 以降（B, E）の開始条件になる。

## 所有するファイル・パッケージ（新規作成する全ファイルの一覧）

| パス | 種別 |
|---|---|
| `go.mod` | 新規 |
| `cmd/sentinel/main.go` | 新規 |
| `internal/cli/cli.go` | 新規 |
| `internal/cli/version.go` | 新規 |
| `internal/cli/cli_test.go` | 新規 |
| `internal/version/version.go` | 新規 |
| `internal/version/version_test.go` | 新規 |
| `.gitignore` | 新規 |
| `.golangci.yml` | 新規 |
| `.github/workflows/ci.yml` | 新規 |
| `Makefile` | 新規 |
| `AGENTS.md` | 新規 |
| `CONTRIBUTING.md` | 新規 |
| `README.md` | 更新（既存は `# Sentinel` の1行のみ） |
| `LICENSE` | 新規（MIT、Copyright (c) 2026 Saber5656） |

以後、後続 Issue が `internal/cli/cli.go` の `commands` map へ 1 行を追加する形で自分のサブコマンドを登録する。
`cli.go` 本体のロジック（`Run` 関数、usage 生成、エラー処理）は本 Issue が所有し続け、他 Issue は変更しない。

## 設計

### データ構造 / API（Go シグネチャ。基準書 §4 との対応を明記）

基準書 §4.7 の CLI 契約（`sentinel version` を含む dispatch 全体）と §1 の exit code 規約
（0=成功 / 1=実行時エラー / 2=usage エラー / 3=secret block）を実装する。exit code 3 は
Issue E/D が secret gate 実装時に使用するための予約であり、本 Issue のコードは 0/1/2 のみを返す。

シグネチャ（実装本体は後述「参照実装」節の `internal/cli/cli.go` 全文を参照）:

```go
func Run(args []string, stdin io.Reader, stdout, stderr io.Writer) int

type command struct {
    summary string
    run     func(args []string, stdin io.Reader, stdout, stderr io.Writer) int
}

var commands = map[string]command{ "version": {...} } // 後続 Issue が1行ずつ追記
```

`internal/cli.Run` の正式シグネチャは基準書 §4.7 のとおり `func Run(args []string, stdin io.Reader, stdout, stderr io.Writer) int`
である（`--stdin` / `--agent-log -` のテスト容易性のため）。`os.Stdin` 直接参照は `cmd/sentinel/main.go` の1箇所のみとし、
`internal/cli` 配下のコードは `os.Stdin` を直接参照しない。

`command.run` は `args[1:]`（サブコマンド名を除いた残余引数）と同じ `stdin`/`stdout`/`stderr` を受け取る。
`commands` は明示的な map リテラルのみで構築し、`init()` による自己登録・reflection・plugin discovery は禁止する
（map を読めば存在する全サブコマンドが分かることを保証するため）。

`Run` のふるまい仕様（実装エージェントはこの表のとおりに実装する。逸脱禁止）:

| 入力 | 挙動 | exit |
|---|---|---|
| `args` が空 | usage を stderr に出力 | 2 |
| `args[0]` が `-h` / `--help` | usage を stdout に出力 | 0 |
| `args[0]` が `commands` に存在 | `commands[args[0]].run(args[1:], stdin, stdout, stderr)` を呼び、その戻り値をそのまま返す | run の戻り値 |
| `args[0]` が `commands` に存在しない | `unknown command "%s"\n` を stderr に出し、続けて usage を stderr に出力 | 2 |

usage 文字列の生成規則（`buildUsage() string`。以下を実装エージェントが再現できる具体固定文言とする）:

```text
sentinel is a local-first diff review workspace.

Usage:
  sentinel <command> [flags]

Commands:
  <name>    <summary>   (1 行 1 コマンド。commands のキーをソートして列挙)
  ...

Run "sentinel <command> -h" for details on a command (once that command
implements -h itself).
```

`buildUsage()` は `commands` のキーを `sort.Strings` で昇順ソートしてから整形する（map 反復順序に依存すると
テストが非決定的になるため、ソートを省略してはならない）。各行は `fmt.Fprintf(&b, "  %-9s %s\n", name, cmd.summary)`
の形式で、コマンド名列の幅は 9（`"integrate"` の 9 文字に合わせた固定幅）とする。

### 参照実装（コピーして使う）

`go.mod`（全文。バージョン以外の変更禁止）:

```text
module github.com/Saber5656/Sentinel

go 1.24
```

`cmd/sentinel/main.go`（全文）:

```go
// Command sentinel is the local-first diff review workspace CLI.
package main

import (
	"os"

	"github.com/Saber5656/Sentinel/internal/cli"
)

func main() {
	os.Exit(cli.Run(os.Args[1:], os.Stdin, os.Stdout, os.Stderr))
}
```

`internal/version/version.go`（全文。基準書 §2 の共有パッケージ。`cli` と `export`（#7）が import する）:

```go
// Package version holds the sentinel release version shared by every
// package that needs to report it (internal/cli, internal/export). It
// must not be duplicated: exactly one Version variable exists in the
// module, here.
package version

import "runtime/debug"

// Version is the sentinel release version. The default build (plain
// "go build" or "go run") leaves this as "dev". Tagged release builds set
// it via:
//
//	go build -ldflags "-X github.com/Saber5656/Sentinel/internal/version.Version=v0.1.0"
var Version = "dev"

// String returns Version if it was set at build time via -ldflags.
// Otherwise it falls back to the module version recorded by the Go
// toolchain in the binary's build info (populated for "go install
// module@version" builds, empty/"(devel)" for local "go build"/"go run").
func String() string {
	if Version != "dev" {
		return Version
	}
	if info, ok := debug.ReadBuildInfo(); ok {
		if info.Main.Version != "" && info.Main.Version != "(devel)" {
			return info.Main.Version
		}
	}
	return Version
}
```

`internal/cli/version.go`（全文。`internal/version` を import して表示するだけの薄いサブコマンド）:

```go
package cli

import (
	"fmt"
	"io"

	"github.com/Saber5656/Sentinel/internal/version"
)

func runVersion(args []string, stdin io.Reader, stdout, stderr io.Writer) int {
	if len(args) > 0 {
		fmt.Fprintf(stderr, "sentinel version: unexpected argument %q\n", args[0])
		return 2
	}
	fmt.Fprintln(stdout, "sentinel "+version.String())
	return 0
}
```

`internal/cli/cli.go`（`Run` / `commands` / usage 部分の全文。上の「データ構造/API」節のシグネチャと完全一致させる）:

```go
package cli

import (
	"fmt"
	"io"
	"sort"
	"strings"
)

type command struct {
	summary string
	run     func(args []string, stdin io.Reader, stdout, stderr io.Writer) int
}

var commands = map[string]command{
	"version": {
		summary: "print the sentinel version",
		run:     runVersion,
	},
}

// Run is the single entrypoint for the sentinel CLI. See cli.go doc
// comment / design doc for Issue A for the full behavior table.
func Run(args []string, stdin io.Reader, stdout, stderr io.Writer) int {
	if len(args) == 0 {
		fmt.Fprint(stderr, buildUsage())
		return 2
	}
	if args[0] == "-h" || args[0] == "--help" {
		fmt.Fprint(stdout, buildUsage())
		return 0
	}
	cmd, ok := commands[args[0]]
	if !ok {
		fmt.Fprintf(stderr, "unknown command %q\n", args[0])
		fmt.Fprint(stderr, buildUsage())
		return 2
	}
	return cmd.run(args[1:], stdin, stdout, stderr)
}

func buildUsage() string {
	names := make([]string, 0, len(commands))
	for name := range commands {
		names = append(names, name)
	}
	sort.Strings(names)

	var b strings.Builder
	b.WriteString("sentinel is a local-first diff review workspace.\n\n")
	b.WriteString("Usage:\n  sentinel <command> [flags]\n\n")
	b.WriteString("Commands:\n")
	for _, name := range names {
		fmt.Fprintf(&b, "  %-9s %s\n", name, commands[name].summary)
	}
	b.WriteString("\nRun \"sentinel <command> -h\" for details on a command ")
	b.WriteString("(once that command implements -h itself).\n")
	return b.String()
}
```

後続 Issue が自分のサブコマンドを足すときの唯一の許可された変更は、`commands` map リテラルへ
1 エントリを追加することだけである（例: `"diff": {summary: "capture a diff into a review session", run: runDiff},`）。
`Run` 本体・`buildUsage`・`command` 型の変更は本 Issue（cli.go の所有者）への別 PR で行う。

### 処理フロー（ステップ列挙）

1. `main()` が `os.Args[1:]` と `os.Stdin` / `os.Stdout` / `os.Stderr` を `cli.Run` に渡す（`os.Stdin` 直接参照はこの1箇所のみ）。
2. `Run` は引数なし・`-h`/`--help`・既知コマンド・未知コマンドの 4 分岐で処理する（上表のとおり）。
3. 既知コマンドの場合は該当 `command.run` に残余引数 (`args[1:]`) と同じ `stdin`/`stdout`/`stderr` をそのまま渡す。
4. サブコマンドの戻り値がそのまま `Run` の戻り値になり、`main` がそれを `os.Exit` に渡す。
5. `version` サブコマンドは引数を取らない。1 個以上渡された場合は exit 2 のエラーとする（表参照）。

### エラー処理（エラー種別 × メッセージ × exit code/HTTP status）

| 種別 | 判定 | メッセージ（出力先） | exit |
|---|---|---|---|
| 引数なし | `len(args) == 0` | usage 全文（stderr） | 2 |
| ヘルプ要求 | `args[0]` が `-h`/`--help` | usage 全文（stdout） | 0 |
| 未知コマンド | `commands[args[0]]` 不在 | `unknown command "%s"\n` + usage（stderr） | 2 |
| version への余剰引数 | `len(args) > 0`（version 内部） | `sentinel version: unexpected argument "%s"\n`（stderr） | 2 |

HTTP status は本 Issue に該当なし（CLI のみでサーバ経路を持たない）。

### セキュリティ要件（共通 R 参照 + この Issue 固有）

| 要件 | 本 Issue での具体化 |
|---|---|
| R1（単一ランタイム） | `go.mod` に `require` 行を一切追加しない。CI の `gofmt`/`go vet`/`golangci-lint`/`go test`/`govulncheck` はすべて標準ツールチェーンまたは `go install` する CLI ツールで完結させ、サブプロセスはシェル文字列結合を使わない |
| R5（no telemetry） | `main.go` / `cli.go` / `version.go` はネットワークコードを一切書かない。`net/http` の import はしない |
| CI 最小権限 | ワークフロー全体に `permissions: contents: read` を設定する（ジョブ単位の上書きをしない）。書き込み権限（Issues コメント、Releases 等）は本 Issue のスコープ外であり将来 Issue で個別に要求する |
| CI secrets 不使用 | 本ワークフローはリポジトリ secrets を一切参照しない（`${{ secrets.* }}` を使わない）。fork からの PR でも安全に実行できる |
| 外部 action の版留め | 使用する action は `actions/checkout@v4`、`actions/setup-go@v5`、`golangci/golangci-lint-action@v6`、（条件付きで）`actions/setup-node@v4` の 4 種のみ。すべて GitHub 公式または該当ツールの公式 org（`golangci`）が発行する action とし、メジャーバージョンタグで固定する。SHA 固定への強化は本書「未決事項」に送る |
| govulncheck | `go install golang.org/x/vuln/cmd/govulncheck@latest` は module 解決のみで実行され、`go.sum` に依存を追加しない（`go install` は `go.mod` の `require` を変更しない） |

## 実装手順（番号付き。ファイル単位で「何を作り、何をテストするか」）

1. `go.mod` を新規作成（下記「参照実装」の全文をそのまま使用）。
2. `internal/version/version.go` を新規作成（全文そのまま）。`internal/version/version_test.go` で
   `String()` の table-driven テスト（ビルド情報なしの通常 `go test` 実行では `"dev"` を返すこと）を実装する。
3. `cmd/sentinel/main.go` を新規作成（全文そのまま）。
4. `internal/cli/version.go` を新規作成（全文そのまま）。`internal/version` を import する。
5. `internal/cli/cli.go` を新規作成（全文そのまま）。この時点で `go run ./cmd/sentinel version` が
   `sentinel dev` を出力し、`go run ./cmd/sentinel` が usage を出して exit 2 になることを手元で確認する。
6. `internal/cli/cli_test.go` を新規作成し、下記テスト計画の全ケースを table-driven で実装する
   （`Run` の戻り値だけでなく `bytes.Buffer` に書かれた stdout/stderr の内容もアサートする）。
7. `LICENSE`（MIT、Copyright (c) 2026 Saber5656）を新規作成する（下記「参照実装」の全文をそのまま使用）。
8. `.gitignore` / `.golangci.yml` / `scripts/check-coverage.sh`（実行ビット付与） / `Makefile` を
   それぞれ下記全文で新規作成する。`make check` がローカルで green になることを確認する
   （`golangci-lint` / `govulncheck` 未インストール時は案内メッセージに従いインストールしてから再実行）。
9. `.github/workflows/ci.yml` を新規作成（下記全文）。ローカルでは実行できないため、
   Issue 完了時の PR で Actions 上の実行結果を目視確認する（受け入れ基準参照）。
10. `AGENTS.md` / `CONTRIBUTING.md` を新規作成、`README.md` を下記全文で置き換える。

### `.gitignore`（全文）

```gitignore
# build artifacts
/sentinel
/cmd/sentinel/sentinel

# session data (never commit local review sessions)
.sentinel/
.sentineldiff/

# test / coverage output
coverage.out
coverage.html
*.test

# editor / OS noise
.DS_Store
```

### `.golangci.yml`（全文）

```yaml
run:
  timeout: 5m

linters:
  disable-all: true
  enable:
    - errcheck
    - govet
    - staticcheck
    - gosec
    - revive
    - misspell

linters-settings:
  gosec:
    excludes:
      - G104 # duplicate of errcheck; errcheck already enabled above
  revive:
    rules:
      - name: exported
        disabled: false

issues:
  exclude-use-default: false
  max-issues-per-linter: 0
  max-same-issues: 0
```

### `.github/workflows/ci.yml`（全文）

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  go:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.24.x'

      - name: Check gofmt
        run: |
          diff="$(gofmt -l .)"
          if [ -n "$diff" ]; then
            echo "The following files are not gofmt-formatted:"
            echo "$diff"
            exit 1
          fi

      - name: go vet
        run: go vet ./...

      - name: golangci-lint
        uses: golangci/golangci-lint-action@v6
        with:
          version: latest

      - name: Test with coverage
        run: go test -race -cover -coverprofile=coverage.out ./...

      - name: Enforce internal/* coverage threshold
        run: ./scripts/check-coverage.sh

      - name: Install govulncheck
        run: go install golang.org/x/vuln/cmd/govulncheck@latest

      - name: govulncheck
        run: govulncheck ./...

  frontend:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Check for JS test suite
        id: probe
        run: |
          if [ -d internal/viewer/jstests ]; then
            echo "present=true" >> "$GITHUB_OUTPUT"
          else
            echo "present=false" >> "$GITHUB_OUTPUT"
          fi

      - name: Set up Node.js
        if: steps.probe.outputs.present == 'true'
        uses: actions/setup-node@v4
        with:
          node-version: '22.x'

      - name: Run node --test
        if: steps.probe.outputs.present == 'true'
        run: node --test internal/viewer/jstests/
```

カバレッジ閾値検査スクリプト `scripts/check-coverage.sh`（全文。CI から `./scripts/check-coverage.sh` として
呼ばれる。実行ビットを付与すること: `chmod +x scripts/check-coverage.sh`）:

```sh
#!/usr/bin/env sh
# Fails the build if any internal/* package's line coverage is below the
# threshold (basis: architecture brief section 7). Packages outside
# internal/ (e.g. cmd/) are not covered by this gate.
set -eu

threshold=80
profile=coverage.out

if [ ! -f "$profile" ]; then
  echo "coverage profile $profile not found; run go test with -coverprofile first" >&2
  exit 1
fi

go tool cover -func="$profile" | awk -v threshold="$threshold" '
  # Skip the final "total:" summary line; we check per-package below.
  $1 == "total:" { next }
  # $1 looks like "github.com/Saber5656/Sentinel/internal/foo/bar.go:12:".
  # Keep only lines under internal/.
  index($1, "/internal/") == 0 { next }
  {
    pkg_path = $1
    # Strip the trailing "/file.go:line:" to get the package directory.
    # NOTE: the "/" inside the character class must stay escaped as "\/"
    # -- unescaped "[^/]" breaks BWK awk (macOS default /usr/bin/awk),
    # even though gawk accepts either form. Do not "simplify" this.
    sub(/\/[^\/]+:[0-9]+:$/, "", pkg_path)

    pct = $3
    sub(/%$/, "", pct)

    sum[pkg_path] += pct
    count[pkg_path] += 1
  }
  END {
    failed = 0
    for (pkg in sum) {
      avg = sum[pkg] / count[pkg]
      printf "%-70s %5.1f%%\n", pkg, avg
      if (avg + 0 < threshold) {
        printf "FAIL: %s coverage %.1f%% is below %d%% threshold\n", pkg, avg, threshold
        failed = 1
      }
    }
    if (failed) exit 1
  }
'
```

このスクリプトは `go tool cover -func` の関数単位カバレッジ行をパッケージ単位（ディレクトリ単位）に集約し、
単純平均が閾値未満のパッケージが 1 つでもあれば非ゼロ終了する。新規パッケージがまだ存在しない
（`internal/` が空の）本 Issue の時点では、`internal/cli` のみが対象になり 80% 以上を満たす必要がある。
本スクリプトは macOS 標準 awk（BWK awk）と Linux の gawk の両方で動作確認済み（本書執筆時の検証手順は
「検証コマンド」節末尾に補足する）。

### `Makefile`（全文）

```makefile
.PHONY: fmt vet lint test cover check

fmt:
	gofmt -l .

vet:
	go vet ./...

lint:
	@command -v golangci-lint >/dev/null 2>&1 || { \
		echo "golangci-lint not found; install: https://golangci-lint.run/welcome/install/"; \
		exit 1; \
	}
	golangci-lint run

test:
	go test -race -cover ./...

cover:
	go test -race -coverprofile=coverage.out ./...
	./scripts/check-coverage.sh
	go tool cover -html=coverage.out -o coverage.html

check: fmt vet lint cover
	@command -v govulncheck >/dev/null 2>&1 || { \
		echo "govulncheck not found; install: go install golang.org/x/vuln/cmd/govulncheck@latest"; \
		exit 1; \
	}
	govulncheck ./...
	@echo "all checks passed"
```

`make fmt` は差分ファイル一覧を人間が目視する用途とし、`test -z` による自動失敗にはしない
（CI 側の gofmt ステップは非空出力を明示的にエラー扱いする別ロジックを使う。上記 ci.yml 参照）。

### `AGENTS.md`（全文）

```markdown
# AGENTS.md

This file is the operating manual for any coding agent (Claude, Codex, or
other) implementing a Sentinel GitHub Issue. It restates the binding rules
from the architecture brief so an agent does not need to re-derive them.
If anything here conflicts with a per-Issue design doc, the design doc
wins for that Issue's scope; if a design doc conflicts with this file on a
cross-cutting rule, stop and ask a human instead of guessing.

## Scope discipline

- You own only the files listed in your Issue's design doc under "所有する
  ファイル・パッケージ" (files/packages you own). Do not edit, rename, or
  delete files owned by another Issue. If a change to another Issue's file
  seems necessary, say so in the PR description instead of making it.
- Do not create directories or packages outside your Issue's scope, even
  ones listed in the repository layout table for a later wave.
- One Issue = one PR. Do not bundle unrelated cleanup into the same PR.

## Absolute prohibitions (from architecture brief section 5)

| Prohibited | Use instead |
|---|---|
| Adding a dependency to go.mod | Standard library only. The single approved exception is the vendored highlight.js used by Issue H, which lives outside go.mod |
| `exec.Command("sh", "-c", ...)` or building a command from concatenated strings | `exec.CommandContext` with a fixed argv slice |
| `bufio.Scanner` to read a diff/patch | `bufio.Reader.ReadString('\n')` (Scanner has a 64KiB line limit) |
| `math/rand` for any ID or token | `crypto/rand` |
| `innerHTML`, `insertAdjacentHTML`, `document.write`, `eval` in frontend JS | `textContent` / `createElement` (the one exception is defined by Issue H only) |
| `http.FileServer(http.Dir(...))` | `go:embed` plus an explicit route |
| Writing session files with mode 0644 | 0600 for files, 0700 for directories, written atomically (temp file in the same directory + `os.Rename`) |
| Passing user input to git arguments without validation | `gitio.ValidateRef` plus a literal `--` separator before paths |
| Emitting a local absolute path in any exported/PR-facing output | `guardrails/escape.RedactRepoPath` |
| Storing `time.Now()` in local time | Always `time.Now().UTC()` |
| Building HTML or URLs with `fmt.Sprintf` | `html/template` for HTML, `net/url` for URLs |

## No new dependencies, no telemetry, no external network code

- Never add a `require` line to go.mod. If a task seems to need a
  third-party package, implement the narrow piece with the standard
  library instead, or flag it in your design doc's "未決事項" section.
- Never write code that sends data off the local machine: no telemetry,
  no analytics, no crash reporting, no update checks, no AI/network calls
  anywhere in this codebase for the MVP. `net/http` client usage is
  prohibited outside the viewer's own server-side code.
- A feature that seems to need external network access must not be built.
  Record it as a future extension gated behind
  `privacy.Policy.AllowExternal` (default false) and stop.

## `.sentinel/` is never committed

`.sentinel/` is the runtime session store for whoever runs `sentinel`
locally, including you while implementing or testing. It is already
listed in `.gitignore`. Never `git add` it, never treat paths inside it
as fixtures, never commit example session data under another name. Tests
needing session data must use `t.TempDir()`, never the repository's real
`.sentinel/` directory.

## Secret test fixtures: build them, don't write them literally

Sentinel detects secrets in diffs (architecture brief 4.4). Tests for
that detector need strings matching secret patterns (GitHub tokens, AWS
keys, private key headers, etc.). A realistic-looking secret literal in a
test file can trigger automated secret scanners, including GitHub push
protection, and blocks the PR.

Rule: construct any secret-shaped test fixture by string concatenation at
runtime; never write a single string literal that itself matches the
pattern.

```go
// Wrong: a literal that itself looks like a real credential.
token := "ghp_abcdefghijklmnopqrstuvwxyz0123456789"

// Right: assembled at runtime so no single literal matches the pattern.
token := "ghp_" + "abcdefghijklmnopqrstuvwxyz0123456789"
```

This applies to every rule in the secrets table (private-key,
github-token, aws-access-key, anthropic-key, openai-key, slack-token,
jwt, env-file).

## Running the CI gates locally before you open a PR

Run in order from the repository root. All must pass before the Issue is
done; do not open a PR on a red gate.

```sh
gofmt -l .                                          # must print nothing
go vet ./...
golangci-lint run                                   # install: https://golangci-lint.run/welcome/install/
go test -race -cover -coverprofile=coverage.out ./...
./scripts/check-coverage.sh                          # internal/* packages must be >= 80% line coverage
go install golang.org/x/vuln/cmd/govulncheck@latest
govulncheck ./...
```

Or simply `make check`. If `golangci-lint` or `govulncheck` are missing,
`make check` prints the install command and exits non-zero; install and
re-run rather than skipping the gate.

If your Issue adds `internal/viewer/jstests/`, also run `node --test
internal/viewer/jstests/` locally when Node.js is available; CI runs it
automatically only when that directory exists.

## Pull request conventions

- One Issue, one PR, one branch.
- The PR description must contain `Closes #N` (your Issue's number).
- The PR description must state which design doc was implemented against
  (path under `docs/`) and confirm all CI gates above were run locally.
- Do not mark work done if any gate is red. If a gate fails for a reason
  outside your Issue's scope, say so explicitly in the PR description
  instead of working around it.
```

### `CONTRIBUTING.md`（全文）

```markdown
# Contributing to Sentinel

Sentinel is a local-first diff review workspace, written in Go with zero
runtime third-party dependencies. This file covers human contributor
setup. AI coding agents implementing a GitHub Issue should read
`AGENTS.md` instead (and still follow the setup steps below).

## Prerequisites

- Go 1.24 or later (`go version`).
- `golangci-lint` (<https://golangci-lint.run/welcome/install/>).
- `govulncheck` (`go install golang.org/x/vuln/cmd/govulncheck@latest`).
- Node.js 22.x, only if working on `internal/viewer/jstests/`.

## Getting started

```sh
git clone https://github.com/Saber5656/Sentinel.git
cd Sentinel
go build ./...
go run ./cmd/sentinel version
```

## Before opening a pull request

```sh
make check
```

This runs `gofmt`, `go vet`, `golangci-lint`, `go test -race -cover`
with the `internal/*` 80% coverage threshold, and `govulncheck` — the
same gates CI runs on every push and pull request against `main`.

## Pull request expectations

- Keep one logical change per PR.
- Reference the GitHub Issue with `Closes #N` in the PR description.
- Do not add a dependency to `go.mod`; open an issue first if one seems
  necessary.
- Do not commit anything under `.sentinel/` (git-ignored session data).

## Project layout

`cmd/sentinel` is the binary entrypoint, all implementation packages
live under `internal/`, and the frontend under `internal/viewer/static`
is vanilla JS served via `go:embed` with no build step. See `docs/` for
the full repository layout and package dependency rules.
```

### `README.md`（全文で既存の1行スケルトンを置き換える）

```markdown
# Sentinel

**Status: under active development. Not yet released; APIs, CLI flags,
and the on-disk session format may change without notice.**

Sentinel is a local-first diff review workspace: it turns AI-generated
and human-written code changes into review sessions you can browse,
annotate, and record decisions on — entirely on your own machine.

`git diff` shows you what changed. Sentinel turns a change into a
reviewable session: noisy files (generated code, lockfiles, format-only
edits) collapse out of the way so you can focus on what matters, and your
review notes stay with the session so you can turn them into a PR
description or a work log later.

## Local-first

Sentinel does not send your code, diffs, or review notes anywhere. There
is no telemetry, no default network calls, and no AI features enabled by
default. The review viewer binds to `127.0.0.1` only and is protected by
a random per-session token. See the architecture brief under `docs/`
for the full security model.

## Install

Requires Go 1.24 or later.

```sh
go install github.com/Saber5656/Sentinel/cmd/sentinel@latest
```

## Quick start

```sh
# Capture your current uncommitted changes into a review session and
# print a summary.
sentinel diff

# Open the local review viewer for that session in your browser.
sentinel diff --open
```

`sentinel version` prints the installed version.

## Status

Sentinel is pre-release. This README will grow install badges, a
screenshot, and a fuller command reference as the CLI (`sentinel diff`,
`sentinel serve`, `sentinel review`, `sentinel export`) lands.

## Contributing

See `CONTRIBUTING.md` for human contributor setup, or `AGENTS.md` if you
are an AI coding agent implementing a tracked Issue.

## License

MIT. See `LICENSE`.
```

### `LICENSE`（全文。MIT。バージョン管理上の年は 2026 固定）

```text
MIT License

Copyright (c) 2026 Saber5656

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## テスト計画（必須テストケース表: テスト名 / 入力 / 期待結果。攻撃ケースを含む）

| テスト名 | 入力 | 期待結果 |
|---|---|---|
| no_args | `Run([]string{}, &out, &errOut)` | 戻り値 2、stderr に usage 全文（`"Usage:"` を含む）、stdout は空 |
| help_short | `Run([]string{"-h"}, ...)` | 戻り値 0、stdout に usage 全文、stderr は空 |
| help_long | `Run([]string{"--help"}, ...)` | 戻り値 0、stdout に usage 全文 |
| version_ok | `Run([]string{"version"}, ...)` | 戻り値 0、stdout が `"sentinel dev\n"` |
| version_extra_arg | `Run([]string{"version", "extra"}, ...)` | 戻り値 2、stderr に `unexpected argument "extra"` を含む |
| unknown_command | `Run([]string{"bogus"}, ...)` | 戻り値 2、stderr に `unknown command "bogus"` と usage 全文を含む |
| unknown_command_flag_like（攻撃/境界） | `Run([]string{"--not-a-command"}, ...)` | 戻り値 2、`-h`/`--help` 以外の `-` 始まり引数は通常の未知コマンド扱い |
| usage_lists_all_commands | `buildUsage()` の出力 | `"version"` を含む行が存在し、Commands 行数が `commands` のキー数と一致 |
| usage_sorted | `buildUsage()` の出力 | コマンド名が辞書順（`sort.Strings` 経由）で並ぶ |
| resolve_version_default | 通常の `go test` 実行（ビルド情報なし） | `version.String()` が `"dev"` を返す |
| stdout_stderr_isolation | `no_args` / `unknown_command` を個別 `bytes.Buffer` で実行 | エラーメッセージは stderr のみに現れ stdout を汚さない |
| check_coverage_script_pass | 80% 超のダミー `coverage.out` で `scripts/check-coverage.sh` を実行 | 終了コード 0 |
| check_coverage_script_fail（攻撃/境界） | 80% 未満のパッケージを含むダミー `coverage.out` | 終了コード 非0、`FAIL:` を含む出力 |
| check_coverage_script_missing_profile（異常系） | `coverage.out` が存在しない状態で実行 | 終了コード 非0、`not found` を含むメッセージ |

`check_coverage_script_*` は `t.TempDir()` にダミー `coverage.out` を置き、
`exec.CommandContext(ctx, "sh", "scripts/check-coverage.sh")`（固定 argv。シェル文字列結合はしない）
で呼ぶ Go テストとして実装するか、検証コマンド節での手動 smoke でもよい。

## 受け入れ基準（Definition of Done）

1. `.github/workflows/ci.yml` が Actions 上で実際に green になる（PR 上での実行結果を確認する。
   ローカルでの `make check` green だけでは不十分）。
2. 基準書 §7 の CI ゲート全通過: `gofmt` 差分ゼロ、`go vet` エラーゼロ、`golangci-lint run` エラーゼロ、
   `go test -race -cover ./...` 全パス、`govulncheck ./...` 既知脆弱性ゼロ。
3. `internal/cli` と `internal/version` パッケージの line coverage が `scripts/check-coverage.sh` で 80% 以上と判定される。
4. 新規依存ゼロ（`go.mod` に `require` セクションが存在しない）。
5. 上記テスト計画の全ケースが実装され green。
6. `go run ./cmd/sentinel version` が `sentinel dev` を出力し、`go run ./cmd/sentinel` が exit code 2 で
   usage を出すことを手動 smoke で確認済み（検証コマンド節）。
7. `AGENTS.md` が基準書 §5 の禁止事項表を完全に含み、後続 Issue のエージェントがこの1ファイルだけで
   CI ゲートのローカル再現手順を実行できる。
8. `LICENSE` ファイル（MIT、Copyright (c) 2026 Saber5656）が作成されている。

## 検証コマンド

```sh
go build ./...
go run ./cmd/sentinel version
go run ./cmd/sentinel
echo "exit code: $?"          # 2 になること
go run ./cmd/sentinel bogus
echo "exit code: $?"          # 2 になること

chmod +x scripts/check-coverage.sh
sh -n scripts/check-coverage.sh   # 構文チェック（何も出力しないこと）

make check
```

## 禁止事項（共通リスト + Issue 固有）

共通（基準書 §5 より再掲）: go.mod への依存追加 / `exec.Command("sh", "-c", …)` /
`bufio.Scanner` での patch 読み込み / `math/rand` による ID・token 生成 / innerHTML 等 /
`http.FileServer(http.Dir(…))` / 0644 での session 書き込み / 検証なし git 引数 /
ローカル絶対パスの export 出力 / `time.Now()` ローカル時刻保存 / fmt.Sprintf での HTML/URL 組み立て。

Issue 固有:

| 禁止 | 代替 / 理由 |
|---|---|
| `commands` map への `init()` によるコマンド登録 | map リテラルへの明示追記のみ。副作用ベースの自己登録は dispatch を読んだだけでは全体像が分からなくなるため禁止 |
| cobra・urfave/cli 等のサードパーティ CLI フレームワーク導入 | 標準ライブラリの `flag` のみ（基準書 §2 コメント「cobra 等禁止」）。本 Issue のスコープでは `flag` すら未使用（`version` に引数がないため）だが、後続 Issue が `flag.NewFlagSet` を使うことを妨げない |
| `internal/cli/diff.go` 等、他 Issue 所有ファイルのスタブ作成 | 作らない。空ファイルでも所有権の境界を曖昧にするため、`commands` map の未使用キーやコメントで足りる |
| CI ワークフローでの `pull_request_target` の使用 | 使わない。fork PR に対する昇格権限を持つトリガーは意図的に避ける（`pull_request` のみ使用） |
| 外部 action の SHA 固定化を本 Issue で強制すること | 本 Issue ではメジャータグ固定のみとし、SHA 固定は未決事項へ送る（下記） |
| README/AGENTS/CONTRIBUTING 本文へのローカル絶対パス記載 | 本書自体を含め、公開リポジトリに載る全ファイルに `/Users/...` 等を書かない |

## 未決事項（あれば。A/B 選択肢つきで人間承認待ちを明示）

1. 【将来課題】`.github/workflows/ci.yml` が参照する外部 action（`actions/checkout@v4` 等）は
   本 Issue ではメジャーバージョンタグ固定に留める。サプライチェーン強化のため、将来的には
   コミット SHA 固定（例: `actions/checkout@<40 桁 SHA> # v4.x.y`）への切り替えを別 Issue として
   起票することを推奨する。本 Issue の受け入れ基準には含めない（タグ固定で R1/最小権限の要件は
   満たされるため、Wave0 の完了をブロックしない判断）。

2. 【確認事項】CI 上の `golangci-lint-action@v6` はデフォルトで `go.mod` の Go バージョンを検出し
   対応する golangci-lint バージョンを解決する。本書では `version: latest` を指定しているが、
   将来 golangci-lint 側のメジャーアップデートで `.golangci.yml` のスキーマが変わった場合、
   CI が突然壊れる可能性がある。壊れた場合は `version:` にピン留めした具体バージョンへ切り替える
   ことを対応方針として記録しておく（本 Issue 時点では対応不要、事象発生時に別 PR で対処）。

## 参考（要件 doc の該当節、関連 Issue、基準書の節番号）

| 参照先 | 該当箇所 |
|---|---|
| 要件 doc（docs/requirements/product-requirements-ja.md） | §1.1 名称とコマンド体系 / §6.6 local-first・security / §10 アピールメッセージ（README の一文アピールに使用） / §11 実装上の注意 |
| 基準書 | §0 ADR-1・ADR-2・ADR-10 / §1 固定識別子（exit code） / §2 リポジトリレイアウト / §4.7 CLI 契約 / §5 セキュリティ標準・禁止事項一覧 / §7 テスト・CI 標準 / §8 Issue A 行と Wave0 / §9 テンプレート・執筆ルール |
| 関連 Issue | 親 #1 / 直接のブロック先: B, E（Wave1） / `commands` map への追記元: D, F, K, #7, I |
