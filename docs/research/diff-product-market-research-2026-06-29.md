---
title: Sentinel diff product market research
created: 2026-06-29
status: completed
project: Sentinel
task_id: TSK-diff-market-research-2026-06-29
mode: strict
source_repo: "."
tags:
  - Sentinel
  - product-research
  - diff-tools
---

# Sentinel diff product market research

## Scope

| Field | Value |
|---|---|
| User request | 差分検出系OSS・公開プロダクトを調べ、強い領域と Sentinel に好ましい要件を整理する |
| Context | `git diff` がターミナル上で見にくい課題を解決したい |
| Research date | 2026-06-29 JST |
| Repo state | 調査時点では旧称 `SentinelDiff` のローカル作業コピーは `README.md` のみ。以後 `Sentinel` へ改名済み |

## Executive Conclusion

「ターミナルで `git diff` を見やすくする」領域は既に強いOSSがある。

特に `delta` は見た目・pager体験、`difftastic` は構文理解、`diffnav` はファイルツリー付きTUIで直接競合になる。

Sentinel が勝ち筋を作るなら、単なる pretty diff ではなく、次の方向がよい。

| Direction | Why |
|---|---|
| Review intelligence | 差分を読むだけでなく、変更意図・リスク・確認観点を整理する |
| Terminal-first review workspace | `git diff` の置き換えではなく、PR前のローカルレビュー作業場にする |
| Structured/noise-aware diff | format-only、generated、lockfile、JSON/YAML並び替えなどを扱う |
| Local-first trust | OSS開発者が安心して使えるよう、デフォルトはローカル完結・no telemetry |

## Competitive Map

| Tool / Product | Type | Strong area | Sentinel implication | Source |
|---|---|---|---|---|
| `delta` | OSS CLI pager | Syntax highlight, word-level highlight, side-by-side, line numbers, navigation, merge conflict display, blame/grep support | pure renderer/pagerでは強敵。最低品質の基準になる | https://github.com/dandavison/delta |
| `difftastic` | OSS CLI structural diff | tree-sitterによるsyntax-aware diff、format変更のノイズ抑制、Git連携 | 構文理解だけで勝つのは難しい。parse失敗時の保守的fallbackが重要 | https://difftastic.wilfred.me.uk/ |
| `diffnav` | OSS TUI diff pager | deltaベースの表示に、GitHub風ファイルツリー、side-by-side/unified切替、watch modeを追加 | terminal TUI差分閲覧ではかなり近い競合。file treeだけでは差別化しにくい | https://github.com/dlvhdr/diffnav |
| `diff-so-fancy` | OSS diff post-processor | `git diff` を人間向けに整形。導入が軽い | lightweightな見やすさ改善は既にある | https://github.com/so-fancy/diff-so-fancy |
| `ydiff` / `icdiff` / `diff-highlight` | OSS CLI diff enhancers | side-by-side、色付き表示、行内差分などの基本改善 | 基本的なterminal readability要件はコモディティ化している | https://github.com/ymattw/ydiff / https://github.com/jeffkaufman/icdiff / https://github.com/git/git/tree/master/contrib/diff-highlight |
| `lazygit` | OSS terminal Git UI | Git操作全体のTUI、diff表示、staging、commit、branchなど | full git client化すると巨大競合に入る。diff専用の深さで勝つべき | https://github.com/jesseduffield/lazygit |
| `GitUI` | OSS terminal Git UI | fast Rust TUI、stage/unstage/revert/reset、log/diff、large repo performance訴求 | 高速terminal Git UI需要は大きいが、Git全機能は範囲外にすべき | https://github.com/gitui-org/gitui |
| `tig` | OSS ncurses Git browser | repository browser、chunk-level staging、Git command pager | 軽量・伝統的なGit閲覧UIとして根強い | https://github.com/jonas/tig |
| Meld / KDiff3 | OSS GUI diff/merge | 2-way/3-way file/folder comparison、merge conflict解決、VCS連携 | GUI merge領域は別市場。mergeを主目的にしないなら競合度は低い | https://meldmerge.org/ / https://kdiff3.sourceforge.net/ |
| Beyond Compare | Commercial GUI | folders, text, images, tables, sync, merge, scripting, command line automation | cross-format比較・同期では商用が強い。terminal code diffに絞るなら直接競合ではない | https://www.scootersoftware.com/ |
| Kaleidoscope | Commercial GUI | Git統合、file history、changeset review、3-way merge、text/image/folder compare | Mac向け高品質UXの参考。review context設計が強い | https://kaleidoscope.app/ |
| Sublime Merge | Commercial Git client | side-by-side diffs, syntax highlighting, character diffs, hunk context manipulation, precise staging | fast native Git client枠。SentinelはCLI/TUI集中がよい | https://www.sublimemerge.com/ |
| GitKraken Desktop | Commercial Git client | commit graph, diff view, conflict detection, AI summary, PR/worktree/agent workflow | AI summaryやagent worktree管理まで拡張している。terminal-localに絞る余地はある | https://www.gitkraken.com/git-client |

## Strong Areas Already Covered

| Area | Already strong tools | What is already expected |
|---|---|---|
| Pretty terminal diff | `delta`, `diff-so-fancy`, `ydiff`, `icdiff` | syntax highlight, word diff, side-by-side, line numbers, colors, themes |
| Syntax-aware diff | `difftastic` | formatter noise suppression, tree-sitter parsing, fallback when parse fails |
| TUI navigation | `diffnav`, `lazygit`, `GitUI`, `tig` | file tree, next/prev file/hunk, search, staging, responsive terminal UI |
| Merge/conflict GUI | Meld, KDiff3, Beyond Compare, Kaleidoscope, GitKraken | 3-way merge, conflict UI, file/folder comparison |
| Git workflow GUI | GitKraken, Sublime Merge, Kaleidoscope, Fork/Tower class tools | commit graph, staging, blame, file history, PR workflows |
| Cross-format comparison | Beyond Compare, Kaleidoscope | folders, images, tables, binary/specialized viewers |

## Opportunity Gaps

| Gap | Product opportunity |
|---|---|
| Diffs show text, not review intent | Group changes by intent, risk, affected area, and review checklist |
| Large diffs are navigable but still cognitively heavy | Collapse generated/format-only/lockfile changes, show "review this first" order |
| Syntax-aware tools can be confusing or slow on large changes | Hybrid mode: fast line diff first, optional structural overlay per file |
| AI review tools are often PR/web-first | Local terminal-first AI summary with explicit file/hunk citations and opt-in API usage |
| Structured data diffs are often ad hoc | First-class JSON/YAML/TOML/Markdown/package-lock handling with stable normalization |
| Existing TUI tools are Git clients or pagers | A focused pre-commit/pre-PR diff review workspace can be simpler and deeper |

## Recommended Requirements

### Must Have

| Requirement | Acceptance idea |
|---|---|
| Work as a Git-aware standalone command | `git diff | sentinel diff`, `git show | sentinel diff`, and `sentinel diff` inside a repo all work |
| Unified and side-by-side views | toggle without restarting; width-aware wrapping; raw unified view remains available |
| File tree and fast navigation | next/previous file, next/previous hunk, fuzzy file search, changed-file stats |
| Readability baseline comparable to `delta` | syntax highlighting, word-level changed spans, line numbers, theme support |
| Noise controls | hide whitespace-only, format-only, generated files, lockfiles, vendored files |
| Large diff performance | stream/virtualize output; first screen appears quickly; no full UI freeze on large repos |
| Patch safety | never lose original patch; copy/export raw patch; human display can differ from applyable diff |
| Local-first privacy | no telemetry by default; no remote AI calls unless explicitly configured |
| Robust fallback | if syntax parsing fails, fall back to line diff and label the mode clearly |
| Accessibility fallback | works without Nerd Fonts; ASCII icons; colorblind-friendly themes |

### Should Have

| Requirement | Acceptance idea |
|---|---|
| Review summary | summarize changed files, high-risk hunks, likely intent, and suggested review order |
| Optional AI mode | user-provided provider/key; output cites file/hunk; no silent network calls |
| Structured data mode | JSON/YAML/TOML sort/normalize options; semantic key-level diff |
| Watch mode | auto-refresh unstaged/staged/branch diff while editing |
| Pre-PR checklist export | produce Markdown summary for PR description or local task note |
| GitHub/GitLab diff input | accept `.diff`/`.patch` URLs or files; optional `gh pr diff` integration |
| Staged/unstaged split | show staged and working tree changes separately |
| Config profiles | repo-local config for generated paths, lockfile handling, parser choices |

### Could Have

| Requirement | Why it can wait |
|---|---|
| Interactive staging | Competes with `lazygit`/`GitUI`; valuable but expands scope |
| 3-way merge/conflict editor | GUI/merge tools are mature; hard to implement well |
| Image/PDF/table visual diff | Useful for broad diff product, but not needed for terminal Git MVP |
| Full Git client features | Branch/log/push/stash would dilute the diff-focused positioning |
| CI/test impact prediction | Good later differentiator after local review model is stable |

## Recommended MVP Positioning

Sentinel v0.1 should be:

> A terminal-first local diff/review workspace that makes large Git diffs easier to understand, prioritize, review, and summarize before commit or PR.

Avoid positioning as:

| Avoid | Reason |
|---|---|
| "A prettier git diff" | `delta` and `diff-so-fancy` already own this well |
| "A syntax-aware diff replacement" | `difftastic` is strong and has years of edge-case learning |
| "A full terminal Git client" | `lazygit`, `GitUI`, and `tig` are mature |
| "A merge conflict solver" | separate hard problem with different success criteria |

## Suggested MVP Feature Set

| Priority | Feature |
|---|---|
| P0 | Parse unified diff from stdin and `git diff` command |
| P0 | TUI file tree, hunk navigation, search, unified/side-by-side toggle |
| P0 | Syntax/word highlighting and line numbers |
| P0 | Collapse/label generated, lockfile, whitespace-only, and format-heavy files |
| P0 | Raw patch view/copy/export |
| P1 | Review summary panel: changed areas, risk hints, review order |
| P1 | Watch mode for current working tree |
| P1 | Repo config for ignored/generated paths and structured data normalization |
| P2 | Optional AI summary with hunk citations and local-first privacy defaults |
| P2 | JSON/YAML/TOML semantic diff overlays |

## Open Questions

| Question | Why it matters |
|---|---|
| Is Sentinel primarily for individual pre-commit review or team PR review? | Determines whether export/PR integration is central |
| Should AI be core or optional? | Affects privacy, cost, trust, and OSS adoption |
| Is the product CLI-only, TUI, or both? | Pager compatibility and interactive review have different UX constraints |
| Which languages/data formats matter first? | Determines whether tree-sitter and structured parsers are MVP or later |

## Final Recommendation

Build the first version around local terminal review, not around the diff algorithm itself.

The best wedge is:

1. Be as comfortable as `delta` for reading.
2. Be as navigable as `diffnav` for moving through files.
3. Add something competitors do not center: review intent, noise triage, and exportable summaries.

## Evidence Notes

| Source | Observed evidence |
|---|---|
| https://github.com/dandavison/delta | Describes syntax highlighting, word-level highlighting, side-by-side view, line numbers, navigation, merge conflict display, blame/grep support; GitHub page showed 31.3k stars and latest release 0.19.2 on 2026-03-28 |
| https://difftastic.wilfred.me.uk/ | Describes structural diff based on syntax, tree-sitter parsing, formatting-noise handling, real line numbers, Git integration, open source |
| https://github.com/Wilfred/difftastic | README notes supported languages, fallback behavior, performance/robustness limitations, non-goals around patching and merging; GitHub page showed 25.6k stars and latest release 0.69.0 on 2026-04-30 |
| https://github.com/dlvhdr/diffnav | Describes delta-based diff pager with file tree, side-by-side/unified flags, watch mode, configurable UI and keybindings; GitHub page showed 1.4k stars and latest release v0.11.0 on 2026-03-21 |
| https://github.com/so-fancy/diff-so-fancy | Describes human-readable diffs, Git/diff piping, options to simplify headers and strip leading symbols; GitHub page showed 18.1k stars |
| https://github.com/ymattw/ydiff | Describes colored incremental diffs from VCS workspace or stdin, side-by-side/unified mode, auto pager |
| https://github.com/jeffkaufman/icdiff | Describes two-column improved colored diff, recursive mode, line numbers, whitespace options |
| https://github.com/git/git/tree/master/contrib/diff-highlight | Describes line-oriented diff post-processing to highlight differing segments inside similar removed/added lines |
| https://github.com/jesseduffield/lazygit | Describes simple terminal UI for Git commands; GitHub page showed 79.8k stars and latest release v0.62.2 on 2026-06-04 |
| https://github.com/gitui-org/gitui | Describes fast terminal Git UI with staging, committing, stashing, branch/log/diff operations and large-repo performance motivation |
| https://github.com/jonas/tig | Describes ncurses Git repository browser, chunk-level staging, and pager use for Git command output |
| https://meldmerge.org/ | Describes visual file/folder/VCS diff and merge, 2-way/3-way comparison, conflict handling |
| https://kdiff3.sourceforge.net/ | Describes 2-way/3-way file/directory compare/merge, line/character differences, automatic merge, conflict editor |
| https://www.scootersoftware.com/ | Describes Beyond Compare for folders, text, images, tables, merge, sync, scripting and command line automation |
| https://kaleidoscope.app/ | Describes Git integration, file history, 3-way merge, changeset review, text/image/folder compare |
| https://www.sublimemerge.com/ | Describes side-by-side diffs, syntax highlighting, character diffs, hunk context manipulation, precise staging |
| https://www.gitkraken.com/git-client | Describes commit graph, diff view, conflict detection/merge tool, AI summaries, PR/worktree/agent workflows |

## Handoff

Next useful step is to choose the product wedge:

| Option | Meaning |
|---|---|
| A | `delta` replacement quality plus file-tree TUI |
| B | local pre-PR review workspace with summary/risk/noise triage |
| C | syntax/structured diff engine focused on JSON/YAML/code semantics |

Recommendation: choose B as the main wedge, with A as the required UX baseline and C as later differentiation.
