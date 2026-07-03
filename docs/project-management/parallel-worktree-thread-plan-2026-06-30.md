---
title: Sentinel parallel worktree thread plan
created: 2026-06-30
status: blocked_thread_tool_unavailable
project: Sentinel
task_id: TSK-parallel-worktree-thread-plan-2026-06-30
mode: strict
repository: Saber5656/Sentinel
tags:
  - Sentinel
  - Codex
  - worktree
  - GitHub
  - planning
---

# Sentinel parallel worktree thread plan

## Scope

| Field | Value |
|---|---|
| User request | 現在存在するissueのうち並列実行できるものをworktree付きチャットへ分解し、それぞれgoalを決め、PR作成まで進める |
| Repository | `Saber5656/Sentinel` |
| Local path | `<repo root>` |
| Required mode | Codex App worktree thread |
| Tool status | `codex_app.fork_thread` and `codex_app.list_projects` were discoverable but returned `No handler registered` |

## Dependency Analysis

| Issue | Title | Dependency status | Parallel decision |
|---|---|---|---|
| #1 | Epic: Sentinel local diff/review workspace | Epic only | Do not implement directly |
| #2 | MVP: Implement /sentinel temporary diff/review overlay UX | Should wait for #3 foundation | Not first wave |
| #3 | Foundation: Capture git diffs as durable Sentinel review sessions | Foundation | First wave |
| #4 | Review focus: Add file aggregation, hide/collapse/pin, and noise triage | Depends on #3 | Not first wave |
| #5 | Review workspace: Inline comments, review decisions, and checklist state | Depends on #3 and #4 | Not first wave |
| #6 | Codex loop: Generate fix prompts and track re-review history | Depends on #5 | Not first wave |
| #7 | Export: Produce portable Markdown review evidence for PRs and Vault notes | Depends on #5 | Not first wave |
| #8 | Hardening: Local-first privacy, security, and performance guardrails | Cross-cutting; can begin as docs/tests/guardrails | First wave |

## First Wave

| Issue | Branch | Work ownership | PR target |
|---|---|---|---|
| #3 | `codex/issue-3-review-sessions` | CLI/session schema/raw patch/session storage/tests | Ready PR to `main` |
| #8 | `codex/issue-8-hardening-guardrails` | Security/privacy/performance guardrails, docs, tests/specs; avoid rewriting #3 implementation | Ready PR to `main` |

## Later Waves

| Wave | Issues | Condition |
|---|---|---|
| 2 | #2 and #4 | After #3 is merged or at least branch-stable |
| 3 | #5 | After #3 and #4 |
| 4 | #6 and #7 | After #5 |

## Thread Creation Result

| Task | Intended tool | Result | Reason |
|---|---|---|---|
| #3 worktree thread | `fork_thread + worktree` | blocked | `No handler registered for tool: fork_thread` |
| #8 worktree thread | `fork_thread + worktree` | blocked | `No handler registered for tool: fork_thread` |
| repo project lookup | `list_projects` | blocked | `No handler registered for tool: list_projects` |

No `tmux`, `projectless`, or shell-only agent fallback was used.

## Execution Attempt: 2026-06-30

| Check | Result |
|---|---|
| GitHub open issues refreshed | Confirmed issues #1-#8 are open in `Saber5656/Sentinel` |
| `tool_search` for Codex App thread tools | Found `fork_thread`, `create_thread`, `list_projects`, `list_threads`, `send_message_to_thread`, `set_thread_title` |
| `codex_app.fork_thread` with `environment: { type: "worktree" }` | Failed: `No handler registered for tool: fork_thread` |
| `codex_app.list_projects` | Failed: `No handler registered for tool: list_projects` |
| `codex_app.list_threads` | Failed: `No handler registered for tool: list_threads` |
| Fallback behavior | Did not create shell-only `git worktree`, `tmux`, or `projectless` threads because they would not create Codex App worktree-backed chats |

User clarified that the intended action is to create worktree-backed Codex chats per issue. The current blocker is not dependency analysis or missing local git setup; it is that this Codex session cannot call the Codex App thread handlers even though the tool metadata is discoverable.

## Execution Attempt: 2026-06-30 User Clarification

| User clarification | Result |
|---|---|
| 作れないのか作らないのかを明確化 | Codex App worktree-backed chat is not creatable from this session |
| Re-ran `tool_search` | Codex App thread tools were discoverable again |
| Re-ran `codex_app.fork_thread` | Failed again with `No handler registered for tool: fork_thread` |
| Re-ran `codex_app.list_projects` | Failed again with `No handler registered for tool: list_projects` |
| Decision | Do not create local-only `git worktree` as a substitute because it would not start Codex App chats |

## Cause Clarification: Current Thread vs Git Worktree

| Question | Answer |
|---|---|
| Is the local checkout already a git worktree? | No extra issue worktrees exist; current checkout is `<repo root>` on `main` |
| Does `fork_thread + worktree` require the current chat to already be running in a worktree? | Not necessarily. It should be able to create a new worktree from a normal saved Codex project thread |
| Direct blocker observed | Codex App thread-management handlers are not registered in this session |
| Practical implication | Starting from a Codex App saved project/worktree-capable thread may make the handlers available, but the observed failure is handler registration, not a git worktree limitation |

## Execution Attempt: 2026-06-30 After Removing SentinelDiff Symlink

| Check | Result |
|---|---|
| Local canonical path | `<repo root>` |
| Old local path | `<repo root>Diff` removed; no symlink remains |
| `tool_search` | Codex App thread tools discoverable |
| `codex_app.list_projects` | Failed: `No handler registered for tool: list_projects` |
| `codex_app.fork_thread` with `environment: { type: "worktree" }` | Failed: `No handler registered for tool: fork_thread` |
| Conclusion | Removing the stale `SentinelDiff` path did not make thread handlers available in this session |

## Manual Initial Prompt: Issue #3

```markdown
このthreadは `Saber5656/Sentinel` の issue #3 用 worktree session です。

まず次のgoalをこのthreadの作業目標として設定してください。

/goal Sentinel issue #3 is complete when `sentinel diff` can capture unified diffs from stdin/file/git output into durable `.sentinel/sessions/` review sessions that preserve raw patch data separately from display models, include useful repo/branch/source metadata, can be reloaded to show the same file/hunk/line structure, and are covered by focused tests or equivalent verification. Do not broaden into overlay UI, noise triage, inline review, export, or hardening beyond what the session foundation requires. Done requires updated docs/schema notes, passing available tests or explicit verification commands, a Vault/task record update, a commit, push, and a ready PR linked to issue #3.

必ず最初に `AGENTS.md` とrepo guidanceを読んでください。存在しない場合はその事実を記録してください。

対象:
- GitHub issue: https://github.com/Saber5656/Sentinel/issues/3
- 想定branch: `codex/issue-3-review-sessions`
- 開始点: latest `origin/main` unless impossible

作業ルール:
- tmuxや外部ターミナルで別作業者を起動しない。
- 他issueへ広げない。特に #2 overlay UI、#4 noise triage、#5 inline review、#7 export は対象外。
- 旧MVP互換として `.sentineldiff/sessions/` の扱いを検討するが、新規保存先は `.sentinel/sessions/` を正とする。
- raw patch と表示用モデルを分離する。
- 実装後にcommit、push、ready PR作成まで行う。
- PR本文に `Closes #3` または `Fixes #3` を含める。
- Vault記録が必要な場合は作業開始時と完了時に記録する。

まず確認して報告すること:
1. cwd/worktree path
2. branch
3. issue #3 の理解
4. 変更予定ファイル
5. 検証コマンド
```

## Manual Initial Prompt: Issue #8

```markdown
このthreadは `Saber5656/Sentinel` の issue #8 用 worktree session です。

まず次のgoalをこのthreadの作業目標として設定してください。

/goal Sentinel issue #8 is complete when the project has explicit local-first privacy, security, and large-diff performance guardrails for diff/review sessions: no telemetry by default, explicit opt-in for external AI/API calls, localhost-only viewer assumptions, session/path validation expectations, HTML escaping expectations, secret-warning guidance, and realistic large-diff performance criteria. Implement the smallest practical code/tests/docs that make these guardrails enforceable without rewriting the #3 session foundation. Done requires updated docs, focused tests or verification where feasible, a Vault/task record update, a commit, push, and a ready PR linked to issue #8.

必ず最初に `AGENTS.md` とrepo guidanceを読んでください。存在しない場合はその事実を記録してください。

対象:
- GitHub issue: https://github.com/Saber5656/Sentinel/issues/8
- 想定branch: `codex/issue-8-hardening-guardrails`
- 開始点: latest `origin/main` unless impossible

作業ルール:
- tmuxや外部ターミナルで別作業者を起動しない。
- #3 のsession基盤実装と衝突しないよう、まず docs/security、test/spec、guardrail utilities のような独立しやすい範囲を優先する。
- 既存のHTML escapeやsession id validationがある場合はテストで固定する。ない場合は最小実装または明確な仕様化を行う。
- 外部送信やAI機能は実装しない。方針は明示opt-inとして記録する。
- 実装後にcommit、push、ready PR作成まで行う。
- PR本文に `Closes #8` または `Fixes #8` を含める。
- Vault記録が必要な場合は作業開始時と完了時に記録する。

まず確認して報告すること:
1. cwd/worktree path
2. branch
3. issue #8 の理解
4. #3 と衝突しない所有範囲
5. 検証コマンド
```

## Follow-up

Once Codex App thread tools are available, create exactly two first-wave worktree threads for #3 and #8. After #3 is merged or stable, create second-wave worktree threads for #2 and #4.

## Parallelism Reassessment: 2026-07-02

The earlier "exactly two first-wave" wording should be read as "exactly two low-conflict implementation PR tracks that can plausibly close their issues without depending on unfinished product foundations."
It should not be read as "no other issue can be worked on at all."

| Issue | Reassessment | Reason |
|---|---|---|
| #1 | Do not create an implementation worktree | It is an epic/roadmap issue. It can receive documentation updates, but it is not an implementation slice. |
| #2 | Parallelizable only as UX design, prototype, or fixture-backed overlay shell | The issue asks for the `/sentinel` overlay experience, but #3 explicitly blocks #2 for durable session-backed product behavior. A #2 branch must avoid inventing a competing session format. |
| #3 | Primary first-wave implementation | GitHub issue body says it blocks #2, #4, and #5. It owns the session schema/raw patch/display model foundation. |
| #4 | Partially parallelizable as heuristic research/spec only | Production hide/collapse/pin state depends on #3 session persistence. |
| #5 | Not a first-wave implementation track | Depends on #3 and #4. |
| #6 | Not a first-wave implementation track | Depends on #5. |
| #7 | Partially parallelizable as export format design only | Product export depends on #5 review state; guardrails from #8 also apply. |
| #8 | Primary first-wave implementation/spec track | It is cross-cutting and applies to #2, #3, #5, and #7. It must converge into #3's product path before publication. |

Recommended scheduling:

| Lane | Issues | Output |
|---|---|---|
| Foundation | #3 | Canonical session capture/reload/schema implementation. |
| Guardrails | #8 | Privacy/security/performance policy and enforceable tests, integrated into #3's runtime before publication. |
| UX spike | #2 | Optional parallel design/prototype using sample/fixture sessions only; no competing storage/runtime decisions. |
| Specs only | #4, #7 | Optional design notes and acceptance criteria; production code waits for dependencies. |

So the corrected answer is: #3 and #8 are the only safe first-wave implementation PRs under the original "close the issue with a ready PR" goal. If the goal is broader parallel progress, #2 can also start as a constrained UX spike, and #4/#7 can start as specs.
