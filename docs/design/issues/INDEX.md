---
title: Sentinel design notes index (Issue-to-theme mapping)
created: 2026-07-03
project: Sentinel
tags:
  - Sentinel
  - design
  - index
---

# Design notes index

このディレクトリのファイルはテーマ名で管理する（Issueクローズ後も参照しやすくするため）。
GitHub Issue 本文が正本、ここはスナップショット。作成当時の Issue 番号は下表で追える。

| ファイル | 当時の Issue | 内容 |
|---|---|---|
| [scaffold.md](scaffold.md) | #9 | Go project scaffolding, CI gates, agent implementation rules |
| [diff-parser.md](diff-parser.md) | #10 | Unified diff parser (file/hunk/line display model) |
| [guardrails.md](guardrails.md) | #11 | escape / paths / privacy / secrets / perf packages |
| [session-store.md](session-store.md) | #12 | Session schema v1, durable store, legacy migration |
| [noise-engine.md](noise-engine.md) | #13 | Noise and risk detection engine |
| [capture-cli.md](capture-cli.md) | #14 | `sentinel diff` capture CLI with git integration |
| [viewer-server.md](viewer-server.md) | #15 | Localhost-only HTTP server and session API |
| [viewer-frontend.md](viewer-frontend.md) | #16 | Frontend MVP (file list, diff pane, keyboard navigation) |
| [review-state.md](review-state.md) | #17 | Review state model and persistence API |
| [highlight.md](highlight.md) | #18 | Syntax highlighting and word-level diff emphasis |
| [sentinel-launcher.md](sentinel-launcher.md) | #19 | `/sentinel` launcher and Codex integration flow |
| [agent-adapter.md](agent-adapter.md) | #20 | Codex/Claude agent output adapter |
| [epic-overview-and-architecture-brief.md](epic-overview-and-architecture-brief.md) | #1 | Epic overview, issue tree, common architecture brief (正本) |
| [overlay-ux-spec.md](overlay-ux-spec.md) | #2 | `/sentinel` overlay UX spec (keyboard master map, Esc semantics) |
| [foundation-umbrella.md](foundation-umbrella.md) | #3 | Foundation umbrella (session capture lane) |
| [hardening-umbrella.md](hardening-umbrella.md) | #8 | Hardening umbrella (privacy/security/perf enforcement matrix) |
| [noise-triage-ui.md](noise-triage-ui.md) | #4 | Noise triage UI (hide/collapse/pin/filter) |
| [review-workspace-ui.md](review-workspace-ui.md) | #5 | Review workspace UI (comments, decisions, checklist) |
| [codex-fix-loop.md](codex-fix-loop.md) | #6 | Codex fix-prompt loop and re-review history |
| [markdown-export.md](markdown-export.md) | #7 | Markdown export for PR/Vault evidence |

関連: [../architecture-brief-2026-07-03.md](../architecture-brief-2026-07-03.md)（共通アーキテクチャ基準書）、
[../../project-management/issue-breakdown-2026-07-03.md](../../project-management/issue-breakdown-2026-07-03.md)（Wave別実装順）、
[../../project-management/mvp-release-plan-2026-07-03.md](../../project-management/mvp-release-plan-2026-07-03.md)（MVPリリース計画）。
