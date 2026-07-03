---
title: Sentinel issue breakdown and per-issue design
created: 2026-07-03
status: completed
project: Sentinel
task_id: TSK-issue-breakdown-and-design-2026-07-02
mode: strict
repository: Saber5656/Sentinel
tags:
  - Sentinel
  - GitHub
  - issues
  - design
---

# Sentinel issue breakdown and per-issue design

要件（`docs/requirements/product-requirements-ja.md`）を実装可能な単位へ細分化し、GitHub Issue #9〜#20 を新規作成、既存 #1〜#8 へ設計を追記した。全設計は「推論が弱い実装エージェントが実装しても高品質・セキュアな成果物になる」詳細度（固定API・参照実装・攻撃ケース込みテスト表・DoD）で記述されている。

## 決定事項

| ID | 決定 | 日付 |
|---|---|---|
| Q1 | 正式ランタイム = Go（stdlib のみ・依存ゼロ） | 2026-07-03 |
| Q2 | secret 検出 = デフォルト block + `--allow-secrets` override | 既決継承 |
| Q3 | 初回公開範囲 = CLI/session/guardrails | 既決継承 |
| Q4 | 未知 schemaVersion = reject | 既決継承 |
| Q5 | LICENSE = MIT | 2026-07-03 |

## Issue マップ

| Issue | 内容 | Wave | 依存 |
|---|---|---|---|
| [#9](https://github.com/Saber5656/Sentinel/issues/9) | Go scaffolding / CI / AGENTS.md / LICENSE | 0 | なし |
| [#10](https://github.com/Saber5656/Sentinel/issues/10) | unified diff parser | 1 | #9 |
| [#11](https://github.com/Saber5656/Sentinel/issues/11) | guardrails 5パッケージ | 1 | #9 |
| [#12](https://github.com/Saber5656/Sentinel/issues/12) | session schema v1 / store / legacy | 2 | #9 #11 |
| [#13](https://github.com/Saber5656/Sentinel/issues/13) | noise / risk 検出エンジン | 2 | #9 #10 |
| [#14](https://github.com/Saber5656/Sentinel/issues/14) | `sentinel diff` capture CLI + gitio | 3 | #10 #12 #11 #13 |
| [#15](https://github.com/Saber5656/Sentinel/issues/15) | localhost viewer server + API | 3 | #10 #12 #11 |
| [#16](https://github.com/Saber5656/Sentinel/issues/16) | viewer frontend MVP | 4 | #15 |
| [#17](https://github.com/Saber5656/Sentinel/issues/17) | review state model + 永続化 API | 4 | #12 #15 |
| [#18](https://github.com/Saber5656/Sentinel/issues/18) | syntax + word-level highlight | 5 | #10 #16 |
| [#19](https://github.com/Saber5656/Sentinel/issues/19) | /sentinel 起動導線（Codex 連携） | 5 | #14 #15 |
| [#20](https://github.com/Saber5656/Sentinel/issues/20) | Codex/Claude agent 出力アダプタ | 6 | #14 |

既存 Issue の更新: #1 = Issue ツリー + 共通アーキテクチャ基準書を追記（正本）/ #2 = overlay UX 仕様（キーマスターマップ・Esc セマンティクス・受け入れシナリオ）/ #3・#8 = umbrella 化（子Issue と enforcement matrix）/ #4・#5・#6・#7 = 完全設計を追記。

## 実装順（Wave）

Wave 0: #9 → Wave 1: #10, #11（並列可）→ Wave 2: #12, #13 → Wave 3: #14, #15 → Wave 4: #16, #17 → Wave 5: #18, #19, #7 → Wave 6: #4, #5, #6, #20。

## 品質担保の方法

| 手段 | 内容 |
|---|---|
| 共通アーキテクチャ基準書 | 全Issue が従う契約（schema v1・パッケージAPI・R1〜R10・CI ゲート・禁止事項）。Epic #1 本文とローカル `docs/design/architecture-brief-2026-07-03.md` |
| 設計レビュー | ドラフト17本を3グループでレビューし、契約不整合（op payload 形状、JSON スキーマ、List シグネチャ、キーマップ等）を修正済み |
| 機械検査 | 私的パス・曖昧語（適宜等）・プレースホルダ残存のチェック全通過 |
| enforcement matrix | guardrail が「テストされるが呼ばれない」状態を防ぐため、各境界の必須呼び出しを担当Issueの DoD に配賦（#8 参照） |

## ローカルミラー

- `docs/design/architecture-brief-2026-07-03.md` — 共通アーキテクチャ基準書
- `docs/design/issues/` — 全Issue本文のスナップショット（正本は GitHub）。ファイル名はテーマ名（Issueクローズ後の参照性を優先）。`docs/design/issues/INDEX.md` に Issue番号との対応表あり

## 残存する軽微な未決事項

各Issue本文の「未決事項」節に A/B 選択肢付きで記載（例: #10 の `h/l` キー将来割当、#12 の perm 警告出力先）。いずれも実装をブロックしない・実装時にコメントで確認する運用。
