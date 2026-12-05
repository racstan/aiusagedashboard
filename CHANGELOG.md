# Changelog

All notable changes to aiusagedashboard.

## 0.1.0 · First release

- **A local web dashboard of what your AI coding agents cost.** `npx aiusagewebdashboard` starts it on `127.0.0.1:4848` (the next free port if that one is busy) and opens your browser. It covers every agent ccusage detects: Claude Code, Codex, Gemini CLI, OpenCode, Antigravity and others.
- **Pages:**
  - **Overview:** cost, tokens, sessions and cache-read share, each compared with the previous period; cost over time by day, week or month, stacked by agent or model; top models and projects.
  - **Detailed usage:** cost and tokens hour by hour for 1 day (from 00:00 yesterday, the default), Today, 5 hours, 12 hours, This week, This month or a custom span, with the cost of the period at the foot of the table.
  - **Sessions:** every session, sortable on every column, with a minimum-cost filter, paging, CSV export and the period's total.
  - **Agents, Models and Projects:** share of cost and a sortable breakdown table.
  - **Settings:** theme, animations (off by default) and the optional Claude 5-hour limit window card.
- **Filters on every page** for date range, agents, models and text. They live in the address, so links keep them.
- **Terminal summary:** `aiusagedashboard summary` prints cost and tokens for today, this week, this month and all time, by agent and top models. `--json` prints the data.
- **Docker image:** `rachitasthana/aiusagedashboard` on Docker Hub; mount your agents' usage folders read-only.
- **Flags:** `--port`, `--no-open`, `--host` (for Docker), `--offline` (ccusage's cached prices), `--since YYYY-MM-DD`, `--demo` (made-up sample data).
- **Looks:** a vibrant light theme and a near-black dark theme, both in violet, pink, orange and teal.
- **Local and private:** listens on `127.0.0.1` only, rejects other host names, writes no files and has no telemetry of its own.
- **License:** PolyForm Noncommercial 1.0.0, free for personal and other noncommercial use; use in or for a business needs a commercial license from the author.
