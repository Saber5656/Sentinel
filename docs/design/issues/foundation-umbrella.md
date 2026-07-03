## 背景

Sentinelはdiffを一時表示するだけでなく、review sessionとして保存し、あとから判断履歴やレビュー結果を再利用できる必要がある。

## スコープ

- `stdin`、diff file、`git diff`、`git show` から `sentinel diff` で差分をcaptureする
- raw patchを必ず保持する
- 表示用モデルとapply可能なraw patchを分離する
- session metadataを拡張する
- 新規sessionは `.sentinel/sessions/` に保存する
- 旧 `.sentineldiff/sessions/` はmigrationまたはalias対象にする

## session metadata候補

- repo path
- git remote
- current branch
- base/head revision
- diff scope: unstaged / staged / uncommitted / branch / last-turn
- createdAt
- source: cli / codex / claude / manual
- agent/thread/task id if available

## 完了条件

- raw patchを失わずsession JSONに保存できる
- file / hunk / lineの表示モデルを生成できる
- sessionを再読み込みして同じdiffを表示できる
- schema拡張方針がdocsに残っている

Parent: #1
Blocks: #2, #4, #5

---

## 細分化と設計の確定 (2026-07-03)

本 Issue は foundation レーンの umbrella とし、実装は次の子 Issue に分割した。各子 Issue の本文に詳細設計（データ構造・API・処理フロー・テスト計画・DoD）がある。

| 子 Issue | 内容 | Wave |
|---|---|---|
| #10 | unified diff parser（`internal/diffparse`。file/hunk/line 表示モデル、rename/binary/submodule、堅牢パース） | 1 |
| #12 | session schema v1 + store（`internal/session`・`internal/config`。raw.patch 分離保存、原子的書き込み、legacy 読み取り） | 2 |
| #14 | `sentinel diff` capture CLI + git 統合（`internal/gitio`・`internal/cli/diff.go`） | 3 |
| #20 | Codex/Claude agent 出力アダプタ（`internal/agentlog`） | 6 |

### 本 Issue 由来の確定事項

| 決定 | 内容 |
|---|---|
| ランタイム | Go（Q1、人間承認済み）。この worktree で探索済みの Python 実装は仕様・テストケースの供給源とし、コードは採用しない |
| raw patch | session JSON に埋め込まず `raw.patch` 別ファイルにバイト列そのまま保存（byte-for-byte 保全） |
| 表示モデル | 永続化せず、ロード時に raw.patch から再計算（parser を唯一の真実とする） |
| session ディレクトリ | `.sentinel/sessions/<id>/`（新規）。`.sentineldiff/sessions/` は読み取り専用互換 |
| schema | v1。未知バージョンは明確なエラーで reject（Q4） |

### 完了条件（umbrella としての再定義）

- [ ] #10 #12 #14 が close（#20 は P1 で任意）
- [ ] stdin / diff file / `git diff` / `git show` の capture が session として保存・再表示できる（各子 Issue の DoD で担保）
- [ ] schema 拡張方針が Epic #1 の共通アーキテクチャ基準書に記録済み（済）
