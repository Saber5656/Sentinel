---
title: Sentinel product rename
created: 2026-06-30
status: completed
project: Sentinel
task_id: TSK-product-rename-2026-06-30
mode: strict
repository: Saber5656/Sentinel
tags:
  - Sentinel
  - product-naming
  - CLI
  - GitHub
---

# Sentinel product rename

## Scope

| Field | Value |
|---|---|
| User request | プロダクト名を `Sentinel` に改名し、slash commandとCLI体系を定義する |
| Product name | `Sentinel` |
| Slash command | `/sentinel` |
| CLI | `sentinel diff`, `sentinel review`, `sentinel export` |
| Session directory | `.sentinel/sessions/` |
| Deep link candidate | `sentinel://session/<id>` |

## Decisions

| Item | Decision |
|---|---|
| Public product name | `Sentinel` |
| Old name handling | `SentinelDiff` は旧称・repo履歴・旧MVP参照としてだけ残す。ローカル実体パスやsymlinkとしては残さない |
| Slash command | `/sentinel` を正とする。`/diff` はCodex CLI既存コマンドとの衝突を避ける |
| CLI root | `sentinel` |
| Diff command | `sentinel diff` |
| Review command | `sentinel review` |
| Export command | `sentinel export` |
| Session storage | `.sentinel/sessions/` を正とし、旧 `.sentineldiff/sessions/` はmigration/alias対象 |

## Updated Artifacts

| Artifact | Update |
|---|---|
| `README.md` | Title changed to `Sentinel` |
| `docs/requirements/product-requirements-ja.md` | Product name, command system, storage path, slash command, and CLI requirements updated |
| `docs/research/diff-product-market-research-2026-06-29.md` | Market research wording updated from SentinelDiff to Sentinel where product-facing |
| `docs/project-management/github-issue-creation-2026-06-30.md` | GitHub issue list updated to current Sentinel repo URLs and issue titles |
| GitHub issues #1-#8 | Titles/bodies updated with `Sentinel`, `/sentinel`, `.sentinel`, and `sentinel diff/review/export` |
| Local workspace | Renamed from `<repo root>/../SentinelDiff (old name)` to `<repo root>` |
| Git remote | Updated `origin` to `https://github.com/Saber5656/Sentinel.git` |

## Notes

- Local workspace path is now `<repo root>`.
- `<repo root>/../SentinelDiff (old name)` was removed. It should not exist as a real directory or compatibility symlink.
- Git remote `origin` now points to `https://github.com/Saber5656/Sentinel.git`.
- Initial Git remote was `https://github.com/Saber5656/SentinelDiff.git`; GitHub issue URLs resolve under `https://github.com/Saber5656/Sentinel`.

## Verification: macmini path check

| Check | Result |
|---|---|
| Host | `SabernoMac-mini.local` |
| Real project path | `<repo root>` |
| Old local path | `<repo root>/../SentinelDiff (old name)` does not exist |
| Duplicate clone? | No. Only `<repo root>` remains |

## Follow-up

| Follow-up | Reason |
|---|---|
| Rename package/bin when implementation starts | Current repo only has docs in this workspace |
| Add compatibility plan for `sentineldiff` CLI and `.sentineldiff/sessions/` | Preserve old MVP sessions if migrated |
