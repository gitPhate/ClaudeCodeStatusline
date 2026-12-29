# Claude Code Statusline

A custom status line for [Claude Code](https://docs.claude.com/en/docs/claude-code) that replaces the default line with a single, information-dense bar covering your repo, git state, context usage, rate limits, session cost, and more — all in 24-bit truecolor.

This repository also includes a native [Codex CLI](https://developers.openai.com/codex/cli/) preset. Codex currently configures its footer with an ordered list of built-in status items, so the Codex version is a configuration preset rather than a port of the Claude stdin-driven script.

![statusline screenshot](./screenshot.png)

## What it shows

Reading left to right:

- 🤖 **Model** — display name, plus the reasoning effort level abbreviated in parentheses when set: `(L)` low, `(M)` medium, `(H)` high, `(X)` xhigh, `(MAX)` max (e.g. `Sonnet 5.5 (M)`). Unknown levels are shown as-is.
- 🪟 **Context usage** — tokens used vs. the full context window, with the percentage of that full window and a threshold emoji (e.g. `84.6k/1.0M 🟢 8%`)
- **Compact** — `(compact 77%)`, the percentage remaining before auto-compact, computed as `100 - used_percentage` (Claude Code measures `used_percentage` against the auto-compact window rather than the full window since v2.1.336). Hidden when Claude Code doesn't report a value.
- **Cache** — `cache 98%`, share of the last API call's input tokens read from cache. Gray from 90%, yellow from 50%, red below. Hidden when there is no cache usage.
- **Repo & branch** — repo name, current directory leaf (if different from the repo root), and the git branch, prefixed with 🌿
- 🌳 **Worktree** — inside a git worktree, the branch is prefixed with 🌳 instead of 🌿 and shown in light green. At the worktree root the directory leaf is hidden; in subfolders it is still shown
- **Dirty status** — counts of modified (`~`), untracked (`?`), added (`+`), and deleted (`-`) files
- **Rate limits** — 5-hour and 7-day usage percentages with an emoji threshold indicator (🟢/🚧/🔔/🔥/🚨) and a reset countdown
- ⏱️ **Session duration** — cumulative wall-clock time for the current Claude Code session. Shown as `Xm Ys`, or `Xh Ym` once it passes 60 minutes.
- 💵 **Session cost** in USD

Colors and emoji thresholds scale automatically with usage:

| Usage | Indicator | Color |
|---|---|---|
| under 20% | 🟢 | $\color{#00C850}{\textsf{green}}$ |
| 20–50% | 🚧 | $\color{#E6B414}{\textsf{yellow}}$ |
| 50–70% | 🔔 | $\color{#E68C14}{\textsf{amber}}$ |
| 70–90% | 🔥 | $\color{#E66414}{\textsf{orange}}$ |
| 90%+ | 🚨 | $\color{#DC2814}{\textsf{red}}$ |

The branch name and repo name shrink dynamically so the whole line always fits within the terminal width. Terminal width is detected from the `COLUMNS` environment variable Claude Code provides (since the script's stdout isn't a TTY, `process.stdout.columns` isn't available), falling back to parsing `mode con` on Windows when `COLUMNS` is unset, and finally a hardcoded 120 if neither is available. A fixed margin also accounts for the few columns of chrome Claude Code itself reserves around the rendered statusline row.

When the line is too long, three things shrink in order, each only kicking in once the previous one can't free up enough room on its own:

1. **The trailing cost, then the session duration, are dropped first** (single-row layout only), before any name has to shrink.
2. **The branch name shrinks second** (with a `…`), sized against the full, untruncated repo name.
3. **The repo name shrinks third** (with a `…`), against whatever budget is left once the branch is already final.

A final whole-line safety net hard-truncates the entire rendered line as a last resort, so it can never overflow and get cut off mid-segment by the terminal itself.

Below 160 columns (e.g. a non-maximized window or a split pane), the line switches to a **2-row layout** instead of shrinking everything to fit one row: model, context, and repo/branch/dirty-status on row 1; rate limits, session duration, and cost on row 2. Each row gets the full terminal width to itself, so the branch/repo name typically need less shrinking than they would squeezed onto a single wide line.

## Install

For Claude Code, run `/statusline` inside Claude Code and paste this repo's link (https://github.com/gitPhate/ClaudeCodeStatusline) — no need to clone it first.

```text
/statusline https://github.com/gitPhate/ClaudeCodeStatusline
```

### Codex CLI

Copy the `[tui]` block from [`codex-statusline.toml`](./codex-statusline.toml) into your Codex config file:

```text
%USERPROFILE%\.codex\config.toml   # Windows
~/.codex/config.toml                # macOS/Linux
```

The preset shows model/reasoning, project name, current directory, git branch, context used, token count, and the 5-hour/weekly rate limits.

You can also run `/statusline` in the Codex TUI to adjust the order interactively.

## Files

- **`statusline.ts`** — TypeScript source; `npm install && npm run build` compiles it to `statusline.js` (committed, so the command stays `node statusline.js` with no runtime TS overhead).
- **`statusline.js`** — compiled output of the above; the primary, actively maintained implementation (Node.js, no dependencies beyond built-ins). Includes rate limits, effort level, session duration, cost, and dynamic branch/repo-name shrinking to fit the terminal width.
- **`statusline.sh`** ⚠️ **obsolete** — an earlier, simpler bash/jq/awk implementation covering only the core repo/branch/context/cost/velocity/model segments. Superseded by `statusline.js`, which has since gained rate limits, effort level, session duration, dirty-status breakdown, and dynamic branch truncation that were never ported back to the bash version. Kept around for reference only; not recommended for new setups.

**AI Disclaimer:** _This repo is 100% written and maintained by Claude Code — every commit, feature, and this README included._
