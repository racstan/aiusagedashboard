<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.svg">
    <img src="docs/logo.svg" alt="aiusagedashboard logo: a terminal window beside a rising cost chart" width="160">
  </picture>
</p>

# aiusagedashboard

A colourful web dashboard and terminal summary of what your AI coding agents cost you: Claude Code, Codex, Gemini CLI, Antigravity and about twenty others. Everything runs locally; nothing is uploaded.

**Free for personal use.** Using it in a business, or selling, hosting or building a product on it, needs a license from the author, which may come with a fee that we agree on together: [ask for one](https://github.com/racstan/aiusagedashboard/issues/new?template=commercial_license.yml).

![Screenshots go here](docs/screenshot.png)

## Use it

```sh
npx aiusagedashboard
```

This starts the dashboard on http://127.0.0.1:4848 (the next port is tried when it is busy) and opens your browser. The first load takes a few seconds while your usage logs are read.

```sh
npx aiusagedashboard summary
```

Prints coloured tables in the terminal: today, this week, this month and all time, then cost by agent and your top five models. Add `--json` for the raw data. `NO_COLOR` is respected.

### Or install it once

```sh
npm install -g aiusagedashboard
```

Then run `aiusagedashboard` (dashboard) or `aiusagedashboard summary` (terminal) from any folder. Update with `npm install -g aiusagedashboard@latest`.

### Flags

| Flag | What it does |
| --- | --- |
| `--port <n>` | Dashboard port (default 4848) |
| `--no-open` | Do not open the browser |
| `--offline` | Use cached pricing instead of fetching it |
| `--since YYYY-MM-DD` | Only read usage from this day on |
| `--json` | (summary) Print the data as JSON |
| `-h`, `--help` / `-v`, `--version` | Help and version |

### Pages

Overview (cost, tokens, sessions, cache reads, cost over time, your Claude 5-hour limit window), Detailed usage, Sessions (sortable, CSV export, cost of the period in a sticky footer), Agents, Models and Projects. Detailed usage shows cost and tokens per hour for 1 day (since yesterday 00:00), Today, 5 or 12 hours, this week, this month or a custom time span, with the cost of the period at the bottom of the table. Hours come from Claude Code only; other agents are added from their daily totals when the window covers whole days. A filter bar on every page narrows by date, agent, model and text; the filters live in the address, so links keep them. Light and dark themes are both colourful; pick System, Light or Dark in the top bar.

The server listens on 127.0.0.1 only and rejects requests for any other host name.

## Where the data comes from

aiusagedashboard reads your local usage logs through [ccusage](https://github.com/ccusage/ccusage), which it runs as a pinned dependency. ccusage stays under its own MIT license; it is not covered by the license below. ccusage has its own anonymous telemetry; turn it off with `npx ccusage telemetry disable`.

## Develop

```sh
npm install
npm run typecheck
npm test
npm run build
node dist/cli.js --no-open
```

`npm run dev:ui` rebuilds the dashboard on change.

## Support

If aiusagedashboard saves you time, you can sponsor it: [GitHub Sponsors](https://github.com/sponsors/racstan) or [Buy Me a Coffee](https://buymeacoffee.com/rachitasthana).

## License

Copyright (C) 2026 Rachit Asthana

aiusagedashboard is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE.md).

- **Free, no need to ask:** personal use with no commercial application (your own projects, study, research, hobbies), and use by charities, schools, public research bodies and government institutions. You may use, change and share it for these.
- **Needs a commercial license from the author:** any other use. That includes using it in or for a company, for paid client work, and selling it, hosting it for others, or building a product or service on it, changed or not. A commercial license may come with a fee, which we work out together when you ask. **[Ask for a commercial license](https://github.com/racstan/aiusagedashboard/issues/new?template=commercial_license.yml).**

Without that license, commercial use is not allowed. See [LICENSE.md](LICENSE.md) for the full terms. The dashboard bundles React, which is MIT licensed: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
