---
title: Sentinel issue #3/#8 requirements and design
created: 2026-07-01
status: draft-pending-user-decision
project: Sentinel
issues:
  - 3
  - 8
tags:
  - Sentinel
  - requirements
  - design
  - security
  - review-session
---

# Sentinel issue #3/#8 requirements and design

## Purpose

This document freezes the first design pass for implementing issue #3 and issue #8 in parallel.

Issue #3 owns the durable local review session foundation.
Issue #8 owns local-first privacy, security, and large-diff guardrails.

The goal is to keep these workstreams parallel while avoiding a split runtime, duplicated guardrails, or a security layer that is tested but not actually enforced by the product path.

## Source Issues

| Issue | Title | Status on 2026-07-01 | Role |
|---|---|---|---|
| #3 | Foundation: Capture git diffs as durable Sentinel review sessions | Open, no comments | Session capture, raw patch preservation, display model, metadata, reload |
| #8 | Hardening: Local-first privacy, security, and performance guardrails | Open, no comments | No telemetry, opt-in external calls, localhost-only assumptions, validation, escaping, secret warning, large diff policy |

## Current Worktree Findings

| Worktree | Issue | Current implementation | Verification |
|---|---|---|---|
| Codex worktree (issue #3 branch) | #3 | Python package with `sentinel diff`, session read/write, unified diff parser, schema docs | `python3 -m unittest discover -s tests` passed, 4 tests |
| Codex worktree (issue #8 branch) | #8 | Node ESM guardrail utility, local-first docs, `node --test` tests | `npm test` passed, 7 tests |

The current split is useful as exploration, but should not be published as-is.
The #8 guardrails only protect the product if they are called from the #3 capture, display, reload, viewer, and export paths.

## Draft Decision

Recommended decision:

| Decision | Recommendation | Reason |
|---|---|---|
| Runtime | Use Python as the initial canonical runtime | #3 already establishes the CLI, session I/O, parser, and tests. #8 guardrails are easier to port into Python than rebuilding #3 in Node. |
| Node guardrails | Treat as specification and test-case source, not final runtime code | The guardrail logic is valuable, but a separate Node utility creates bypass risk unless Sentinel intentionally becomes a dual-runtime app. |
| Merge order | Stabilize #3 first, then rebase/port #8 guardrails onto #3 | This avoids both branches creating competing project structure and package metadata. |
| Publication | Do not commit/push/PR either branch until the runtime decision is confirmed | Runtime selection is a design decision and affects ownership, tests, and acceptance criteria. |

This is a short-term MVP integration recommendation, not a claim that Python is the fastest or best permanent diff engine runtime.
If Sentinel's primary product bet becomes high-throughput diff parsing, single static binary distribution, or very large repository handling from day one, Go or Rust should be evaluated before publication.

Alternatives:

| Option | Meaning | Risk |
|---|---|---|
| Node canonical runtime | Rebuild #3 CLI/session/parser in Node | Higher rework; discards most #3 implementation. |
| Dual runtime | Keep Python CLI and Node guardrail subprocess/library | Requires IPC/subprocess design, version coupling, and explicit guardrail enforcement points. Not recommended for MVP. |
| Go canonical runtime | Rebuild CLI/session/parser/guardrails in Go | Strong static binary and server ergonomics; higher immediate rewrite cost than Python. |
| Rust canonical runtime | Rebuild CLI/session/parser/guardrails in Rust | Strong parsing performance, memory safety, and future WASM potential; highest immediate implementation cost. |

## Runtime Selection Rationale

| Criterion | Python | Go | Rust |
|---|---|---|---|
| Current implementation fit | Already implemented in #3 with tests | Requires rewrite | Requires rewrite |
| Guardrail integration cost | Low; port #8 utilities into `src/sentinel/guardrails` | Medium; rewrite both branches | Medium-high; rewrite both branches |
| Iteration speed for MVP | High | Medium | Medium-low |
| Startup/runtime performance | Acceptable for MVP CLI capture | Strong | Strong |
| Large diff parsing ceiling | Needs streaming discipline; not ideal for extreme cases | Strong | Strongest |
| Distribution | Python packaging/runtime required | Simple static binary | Static binary possible, more complex build |
| Best fit | First integration pass and product learning | CLI/server product with simple deployment | Long-term high-performance diff engine or WASM-friendly parser |

Python is recommended because Sentinel currently needs to converge two worktrees into one enforceable product path quickly.
For issue #3/#8, the near-term bottleneck is likely to be Git subprocess I/O, JSON/session storage, and future UI rendering rather than CPU-bound parsing.
The design still requires large-diff guardrails so that Python does not try to synchronously parse/render unbounded input.

Go or Rust should become the preferred option if the user wants Sentinel's MVP to optimize first for static binary distribution, very large diff throughput, or a parser core meant to survive as a long-term engine.

## User Decisions

| Date | Question | Decision | Status |
|---|---|---|---|
| 2026-07-02 | Q2: Secret detection default behavior | B: block by default with explicit override | Accepted |
| 2026-07-02 | Q3: Publication scope for #3/#8 | A: CLI/session/guardrails only | Accepted |
| 2026-07-02 | Q4: Unknown future schema versions | A: reject with clear error | Accepted |
| 2026-07-02 | Q1: MVP canonical runtime | Pending; user asked why Python over Go/Rust | Superseded |
| 2026-07-03 | Q1: MVP canonical runtime | **Go**（弱い推論エージェント実装者前提で再評価の上ユーザー決定）。Python/Node worktree は仕様・テスト期待値の供給源とし、コードは採用しない | Accepted |
| 2026-07-03 | Q5: OSS LICENSE | MIT | Accepted |

2026-07-03 追記: 本ドキュメントの設計は Go ランタイム前提で全面細分化され、正本は GitHub Issue #9〜#20（各Issue本文の設計書）と Epic #1 の「共通アーキテクチャ基準書」へ移行した。ローカルミラーは `docs/design/architecture-brief-2026-07-03.md` と `docs/design/issues/`。本ドキュメントの R1〜R10 要件と enforcement matrix は基準書 §5/§6 に継承済み。

Given Q2=B, secret-like findings are a blocking safety condition by default.
The CLI should provide an explicit override path for local workflows, and export/external paths must require both the override and the external opt-in gate.

Given Q3=A, localhost viewer implementation is not part of the immediate publication scope.
Viewer-facing requirements remain design constraints for later work, while CLI/session/guardrail enforcement is the current target.

Given Q4=A, session loaders must reject unknown schema versions with a clear error instead of silently accepting or auto-upgrading them.

## Requirements To Freeze

| ID | Requirement | Applies to |
|---|---|---|
| R1 | Sentinel MVP must have one canonical runtime for CLI/session/guardrail enforcement unless the user explicitly approves dual-runtime architecture. | #3, #8 |
| R2 | `.sentinel/sessions/` is the canonical new session directory. `.sentineldiff/sessions/` is a read-only legacy alias or migration source. | #3 |
| R3 | Session schema v1 must preserve raw patch data byte-for-byte separately from display/render models. | #3, #8 |
| R4 | Raw patch data must remain unescaped and applyable. Escaping belongs to display/export/viewer-facing representations. | #3, #8 |
| R5 | No telemetry is allowed by default. External AI/API/network sending must require explicit opt-in and visible runtime state. | #8 |
| R6 | Viewer/server binding defaults to localhost only. Network bind is an advanced explicit setting. | #8 |
| R7 | Session id, API paths, and static paths must reject traversal, encoded traversal, absolute file paths, and ambiguous short ids. | #8 |
| R8 | Diff content, file paths, review comments, and agent output are untrusted text and must be escaped before HTML rendering. | #8 |
| R9 | Secret-like values must be detected before display/export workflows proceed. Default behavior is block with explicit override. | #8 |
| R10 | Large diff thresholds must classify normal/warn/large cases and require streaming parse, virtualized rendering, or collapsed initial display for large inputs. | #8 |

## Target Architecture

If Python is approved as the canonical runtime, use this structure:

```text
src/sentinel/
  cli.py
  session.py
  diff_parser.py
  guardrails/
    __init__.py
    escape.py
    paths.py
    privacy.py
    secrets.py
    perf.py
```

| Module | Responsibility |
|---|---|
| `cli.py` | `sentinel diff` entrypoint, future `review` and `export` wiring |
| `session.py` | Session schema v1, `.sentinel/sessions/` storage, legacy alias loading, repo metadata |
| `diff_parser.py` | Unified diff to file/hunk/line display model |
| `guardrails.escape` | HTML escaping for untrusted display/export text |
| `guardrails.paths` | Session id and request/static/API path validation |
| `guardrails.privacy` | Telemetry off, external AI/API opt-in gate, localhost bind policy |
| `guardrails.secrets` | Secret-like finding detection without storing raw secret values in findings |
| `guardrails.perf` | Large diff classification and required handling flags |

## Guardrail Enforcement Points

| Boundary | Enforcement |
|---|---|
| Capture | Preserve raw patch locally; compute hash and size; classify diff size; detect secret-like values and store warning metadata without leaking raw secret values into finding payloads. |
| Save/reload | Validate session ids and session paths; read from `.sentinel/sessions/` first and legacy alias only as compatibility. |
| Display model | Keep raw line content for non-HTML consumers, but provide escaped/safe fields or enforce escaping at the rendering boundary. |
| Local viewer/API | Bind to localhost by default; validate all session ids and request paths before file access. |
| Export/external calls | Re-check secret warnings and require explicit opt-in before any external sending or AI/API operation. |
| Large diff | Use thresholds to switch to streaming/virtualized/collapsed behavior before rendering all content. |

## Session Schema V1 Draft

| Field | Requirement |
|---|---|
| `schemaVersion` | Starts at `1`. Unknown versions are rejected with a clear error unless a future explicit migrator is introduced. |
| `id` | Safe id generated by Sentinel; must satisfy session id validator. |
| `createdAt` | UTC ISO-8601 timestamp. |
| `source` | `stdin`, `file`, `git-diff`, `git-show`, or future explicit source. |
| `repo` | repo path, git root, remote, branch, base/head revisions, dirty state. |
| `rawPatch` | encoding, SHA-256, bytes, line count, and unmodified patch text. |
| `display` | file/hunk/line model derived from raw patch. |
| `guardrails` | secret findings, diff size classification, privacy/runtime defaults used at capture time. |
| `storage` | session path and sessions directory. |

## Parallel Work Plan

| Step | Owner | Action |
|---|---|---|
| 1 | Parent/user | Decide canonical runtime. Secret warning behavior is already decided as block-by-default with explicit override. |
| 2 | #3 branch | Keep Python CLI/session/parser as foundation; avoid viewer/export scope. |
| 3 | #8 branch | If Python is approved, port Node guardrail utility into `src/sentinel/guardrails/*`; keep docs/tests. |
| 4 | Integration | Rebase #8 onto #3 or create an integration branch after #3 stabilizes. |
| 5 | Review | Run combined Python tests, path/XSS/secret/large diff tests, and schema reload tests. |
| 6 | Publication | Commit/push/PR only after user approves publication scope. |

## Acceptance Criteria

| Area | Required evidence |
|---|---|
| #3 capture | stdin, diff file, `git diff`, and `git show` can create session JSON. |
| #3 reload | saved session reload preserves display model and raw patch hash. |
| Raw patch safety | raw patch remains byte-equivalent and applyable; display escaping does not mutate raw patch. |
| Path safety | traversal and encoded traversal are rejected for session ids and viewer paths. |
| XSS safety | diff content, file paths, comments, and agent output are escaped before HTML rendering. |
| Secret warning | common token/private-key patterns produce findings that do not include raw secret values and block the workflow unless the user explicitly overrides. |
| Privacy | telemetry and external AI/API are off by default; opt-in gate is visible and testable. |
| Performance | warn/large diff thresholds are documented and covered by tests. |
| Migration | `.sentineldiff/sessions/` is read-only compatibility or has a documented migration command. |

## Open Questions For User

| ID | Question | Options |
|---|---|---|
| Q1 | Which runtime should be canonical for MVP? | A: Python, recommended. B: Node. C: dual runtime with explicit IPC/subprocess design. |
| Q2 | How should secret detection behave by default? | Decided: B, block by default with explicit override. |
| Q3 | What is the publication scope for #3/#8? | Decided: A, CLI/session/guardrails only. |
| Q4 | How should unknown future session schema versions behave? | Decided: A, reject with clear error. |

## Claude Review Summary

Claude reviewed the issue bodies and current worktree summaries with edit tools disabled.
Its main conclusion was that the current Python/Node split is acceptable as exploration but not acceptable as the final merged design.

Key points incorporated above:

- #8 guardrails must be enforced in the actual #3 product paths.
- A single runtime should be chosen before publication.
- Python is the lower-cost canonical runtime because #3 already owns CLI/session/parser.
- Raw patch must remain unescaped; escaping belongs at display/export/viewer boundaries.
- Secret detection behavior needs a user decision before final implementation.
