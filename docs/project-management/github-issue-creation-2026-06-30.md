---
title: Sentinel GitHub issue creation
created: 2026-06-30
status: completed
project: Sentinel
task_id: TSK-github-issue-creation-2026-06-30
mode: strict
repository: Saber5656/Sentinel
tags:
  - Sentinel
  - GitHub
  - issues
  - planning
---

# Sentinel GitHub issue creation

## Scope

| Field | Value |
|---|---|
| User request | GitHub連携しているなら必要なissueを作成する |
| Repository | `Saber5656/Sentinel` |
| Remote at creation time | `https://github.com/Saber5656/SentinelDiff.git` |
| Current GitHub URL | `https://github.com/Saber5656/Sentinel` |
| Duplicate check | Open issue search returned no existing matching issues |

## Created Issues

| Issue | Title | Purpose |
|---|---|---|
| [#1](https://github.com/Saber5656/Sentinel/issues/1) | Epic: Sentinel local diff/review workspace | Sentinel全体の方向性とロードマップ |
| [#2](https://github.com/Saber5656/Sentinel/issues/2) | MVP: Implement /sentinel temporary diff/review overlay UX | `/sentinel` で開き、広く見て、Escで閉じるMVP体験 |
| [#3](https://github.com/Saber5656/Sentinel/issues/3) | Foundation: Capture git diffs as durable Sentinel review sessions | raw patchとmetadataを保持するreview session基盤 |
| [#4](https://github.com/Saber5656/Sentinel/issues/4) | Review focus: Add file aggregation, hide/collapse/pin, and noise triage | file単位の集約、非表示、pin、ノイズ制御 |
| [#5](https://github.com/Saber5656/Sentinel/issues/5) | Review workspace: Inline comments, review decisions, and checklist state | inline review、review decision、checklist状態 |
| [#6](https://github.com/Saber5656/Sentinel/issues/6) | Codex loop: Generate fix prompts and track re-review history | Codexへの修正依頼と再レビュー履歴 |
| [#7](https://github.com/Saber5656/Sentinel/issues/7) | Export: Produce portable Markdown review evidence for PRs and Vault notes | PR/Vault向けMarkdown evidence export |
| [#8](https://github.com/Saber5656/Sentinel/issues/8) | Hardening: Local-first privacy, security, and performance guardrails | local-first、security、large diff性能のガードレール |

## Issue Structure

| Layer | Issues |
|---|---|
| Strategy | #1 |
| MVP UX | #2 |
| Data foundation | #3 |
| Review focus | #4 |
| Review workspace | #5 |
| Codex loop | #6 |
| Evidence export | #7 |
| Cross-cutting hardening | #8 |

## Notes

- Labels and milestones were not applied because the connector-created issues do not require them and repo label availability was not confirmed.
- Issues reference `Parent: #1` and dependencies in body text instead of using GitHub project/sub-issue features.
- The issue set intentionally separates MVP usability from the final review-workspace product shape.
- 2026-06-30 update: product naming was changed from `SentinelDiff` to `Sentinel`; issue titles and bodies were updated with `gh issue edit`.

## Follow-up

Recommended next implementation issue is [#3](https://github.com/Saber5656/Sentinel/issues/3), because durable review sessions are the foundation for overlay state, review decisions, and export.
