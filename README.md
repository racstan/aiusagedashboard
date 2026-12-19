<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/racstan/aiusagedashboard/main/docs/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/racstan/aiusagedashboard/main/docs/logo.svg" alt="aiusagedashboard logo: a terminal window beside a rising cost chart" width="160">
  </picture>
</p>

# aiusagedashboard

A colourful web dashboard and terminal summary of what your AI coding agents cost you: Claude Code, Codex, Gemini CLI, Antigravity and about twenty others.

**Free for personal use.** Using it in a business, or selling, hosting or building a product on it, needs a license from the author, which may come with a fee that we agree on together: [ask for one](https://github.com/racstan/aiusagedashboard/issues/new?template=commercial_license.yml).

![A tour of the dashboard: cost over time, detailed usage, sessions and the dark theme](https://raw.githubusercontent.com/racstan/aiusagedashboard/main/docs/media/tour.gif)

*All screenshots here show made-up sample data (`--demo`), not real usage.*

## Quick start

```sh
npx aiusagewebdashboard
```

Starts the dashboard on http://127.0.0.1:4848 (the next port is tried when it is busy) and opens your browser. The first load takes a few seconds while your usage logs are read.

```sh
npx aiusagewebdashboard summary
```

Prints coloured tables in the terminal. Add `--json` for the raw data; `NO_COLOR` is respected.

Install it once with `npm install -g aiusagewebdashboard`, then run `aiusagedashboard` (or `aiusagewebdashboard`) and `aiusagedashboard summary` from any folder.

### With Python

```sh
uvx aiusagewebdashboard
```

or `pipx install aiusagewebdashboard`. The Python package brings its own Node.js, so you do not need Node installed. It gives the same two commands, `aiusagedashboard` and `aiusagewebdashboard`.

The npm and PyPI packages are called `aiusagewebdashboard` because both registries keep `aiusagedashboard` for being too close to another package's name.

No usage logs yet, or want to look around first? `npx aiusagewebdashboard --demo` shows made-up sample data.

### With Docker

The image is `rachitasthana/aiusagedashboard` on Docker Hub, also `ghcr.io/racstan/aiusagedashboard` on the GitHub Container Registry (Intel/AMD and ARM).

```sh
docker run --rm -p 127.0.0.1:4848:4848 \
  -v "$HOME/.claude:/home/node/.claude:ro" \
  -v "$HOME/.codex:/home/node/.codex:ro" \
  rachitasthana/aiusagedashboard
```

Then open http://localhost:4848. On Windows PowerShell, use `$env:USERPROFILE` in place of `$HOME`, and `` ` `` in place of `\` at the line ends.

Mount the usage folder of each agent you use, read-only, under `/home/node`. The common ones are:
- Claude Code: `.claude`
- Codex: `.codex`
- Gemini CLI: `.gemini`
- Qwen Code: `.qwen`
- GitHub Copilot CLI: `.copilot`
- Amp: `.local/share/amp`

To turn off ccusage's telemetry in the container, add `-e CCUSAGE_TELEMETRY_DISABLED=1`.

Anything else after the image name replaces the default arguments, so keep `--host 0.0.0.0 --no-open`:
- `docker run --rm -p 127.0.0.1:4848:4848 rachitasthana/aiusagedashboard --host 0.0.0.0 --no-open --demo` shows sample data;
- `docker run --rm -v "$HOME/.claude:/home/node/.claude:ro" rachitasthana/aiusagedashboard summary` prints the terminal summary.

## What you get

- **Overview**: cost, tokens, sessions and cache reads for the period, cost over time by day, week or month (stacked by agent or model), and, if you turn it on in Settings, your Claude 5-hour limit window.
- **Detailed usage**: cost and tokens per hour for 1 day, today, 5 or 12 hours, this week, this month or a custom span, with the cost of the period at the bottom. Hours come from Claude Code only.
- **Sessions**: every session, sortable, with CSV export and the cost of the period in a sticky footer.
- **Agents, Models and Projects**: cost share and a table for each.
- **Filters** on every page by date, agent, model and text; they live in the address, so links keep them.
- **Light and dark themes**, a phone layout, and a terminal summary.

| | |
| --- | --- |
| ![Overview, light theme](https://raw.githubusercontent.com/racstan/aiusagedashboard/main/docs/media/overview-light.png) | ![Overview, dark theme](https://raw.githubusercontent.com/racstan/aiusagedashboard/main/docs/media/overview-dark.png) |
| ![Detailed usage](https://raw.githubusercontent.com/racstan/aiusagedashboard/main/docs/media/detailed.png) | ![Sessions sorted by cost](https://raw.githubusercontent.com/racstan/aiusagedashboard/main/docs/media/sessions.png) |
| ![Cost share by model](https://raw.githubusercontent.com/racstan/aiusagedashboard/main/docs/media/models.png) | ![Settings](https://raw.githubusercontent.com/racstan/aiusagedashboard/main/docs/media/settings.png) |

<p align="center">
  <img src="https://raw.githubusercontent.com/racstan/aiusagedashboard/main/docs/media/phone.png" alt="The Overview on a phone" width="260">
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/racstan/aiusagedashboard/main/docs/media/summary.png" alt="aiusagedashboard summary in a terminal" width="560">
</p>

## Flags

| Flag | What it does |
| --- | --- |
| `--port <n>` | Dashboard port (default 4848) |
| `--no-open` | Do not open the browser |
| `--host <address>` | Address to listen on (default 127.0.0.1; `0.0.0.0` inside Docker). The page still only answers to localhost |
| `--offline` | Use cached pricing instead of fetching it |
| `--since YYYY-MM-DD` | Only read usage from this day on |
| `--json` | (summary) Print the data as JSON |
| `--demo` | Show made-up sample data (for screenshots and trying it out) |
| `-h`, `--help` / `-v`, `--version` | Help and version |

## Privacy

aiusagedashboard runs on your computer. The server listens on 127.0.0.1 only (unless you pass `--host`, as the Docker image does inside its container) and rejects requests for any other host name. It reads the local data ccusage reads from your agents' usage logs, and aiusagedashboard itself uploads nothing. Settings (theme, animations) are saved in your browser only.

## Where the data comes from

aiusagedashboard reads your local usage logs through [ccusage](https://github.com/ccusage/ccusage), which it runs as a pinned dependency. ccusage stays under its own MIT license; it is not covered by the license below. ccusage has its own anonymous telemetry; turn it off with `npx ccusage telemetry disable`. With `--demo`, ccusage is not run at all.

## Develop

```sh
npm install
npm run typecheck
npm test
npm run build
node dist/cli.js --no-open
```

`npm run dev:ui` rebuilds the dashboard on change, and `npm run media` regenerates the images in `docs/media` (needs Edge or Chrome, and ffmpeg for the GIF). See [CONTRIBUTING.md](CONTRIBUTING.md).

## Support

If aiusagedashboard saves you time, you can sponsor it: [GitHub Sponsors](https://github.com/sponsors/racstan) or [Buy Me a Coffee](https://buymeacoffee.com/rachitasthana).

## License

Copyright (C) 2026 Rachit Asthana

aiusagedashboard is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE.md).

- **Free, no need to ask:** personal use with no commercial application (your own projects, study, research, hobbies), and use by charities, schools, public research bodies and government institutions. You may use, change and share it for these.
- **Needs a commercial license from the author:** any other use. That includes using it in or for a company, for paid client work, and selling it, hosting it for others, or building a product or service on it, changed or not. A commercial license may come with a fee, which we work out together when you ask. **[Ask for a commercial license](https://github.com/racstan/aiusagedashboard/issues/new?template=commercial_license.yml).**

Without that license, commercial use is not allowed. See [LICENSE.md](LICENSE.md) for the full terms. The dashboard bundles React, which is MIT licensed: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
