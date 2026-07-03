---
title: Sentinel MVP release plan and issue sequencing
created: 2026-07-03
status: active
project: Sentinel
task_id: TSK-issue-breakdown-and-design-2026-07-02
mode: strict
repository: Saber5656/Sentinel
tags:
  - Sentinel
  - project-management
  - roadmap
---

# Sentinel MVP release plan and issue sequencing

## MVP クリティカルパス（P0機能のみ。review/export/agent adapterは含まない）

| Wave | Issue | 内容 | 並列可否 |
|---|---|---|---|
| 0 | [#9](https://github.com/Saber5656/Sentinel/issues/9) | Go scaffolding / CI / LICENSE | 単独（起点） |
| 1 | [#10](https://github.com/Saber5656/Sentinel/issues/10) [#11](https://github.com/Saber5656/Sentinel/issues/11) | diff parser / guardrails | 並列可（互いに非依存、#9のみ依存） |
| 2 | [#12](https://github.com/Saber5656/Sentinel/issues/12) [#13](https://github.com/Saber5656/Sentinel/issues/13) | session store / noise engine | 並列可（#12→#11、#13→#10。相互非依存） |
| 3 | [#14](https://github.com/Saber5656/Sentinel/issues/14) [#15](https://github.com/Saber5656/Sentinel/issues/15) | capture CLI / viewer server | 並列可（#14は#10,#12,#11,#13必須。#15は#10,#12,#11のみ） |
| 4 | [#16](https://github.com/Saber5656/Sentinel/issues/16) | viewer frontend | 単独（#15必須） |
| 5 | [#18](https://github.com/Saber5656/Sentinel/issues/18) [#19](https://github.com/Saber5656/Sentinel/issues/19) | highlight / /sentinel起動導線 | 並列可（#18→#10,#16。#19→#14,#15） |

最短6 Wave。各Waveの並列上限はそのWaveのIssue数。

**重要な依存**: capture CLI（#14）は設計レビューでの裁定により noise engine（#13）を必須依存とした（capture パイプラインが常に `noise.LabelAll` を呼ぶ）。noise triage **UI**（#4）はv0.2だが、noise **エンジン自体**はMVP依存グラフに含まれる。

## MVP範囲外（後回し可能）

| Issue | 内容 | 段階 | 備考 |
|---|---|---|---|
| [#17](https://github.com/Saber5656/Sentinel/issues/17) | review state model | v0.3 | Wave3以降、MVPと並行着手可 |
| [#20](https://github.com/Saber5656/Sentinel/issues/20) | agent adapter | P1 | `--stdin` で代替可。Wave3以降並行着手可 |
| #4 | noise triage UI | v0.2 | #13,#16,#17依存 |
| #5 | review workspace UI | v0.3 | #17,#16依存 |
| #6 | Codex fix loop | v0.4 | #17,#14依存 |
| #7 | export | v1.0 | #12,#11依存。review反映は#17後 |

## フルプロダクト(v1.0)全体Wave

| Wave | MVP必須 | 追加 |
|---|---|---|
| 0 | #9 | — |
| 1 | #10, #11 | — |
| 2 | #12, #13 | — |
| 3 | #14, #15 | #20 |
| 4 | #16 | #17 |
| 5 | #18, #19 | #7 |
| 6 | — | #4, #5, #6 |

## 実行上の注意

- worktree/並列スレッドは同一Wave内のIssue同士でのみ作成する（異Wave並列は依存未完のまま進行し手戻りリスク）
- 依存Issueは**マージ済み**を確認してから次Waveへ（ブランチ段階は基準書の型・APIが変わる可能性があり不十分）
- 各Issue本文の「未決事項」節（A/B選択肢付き）は着手前に確認し、実装エージェントが独断で選ばないこと
