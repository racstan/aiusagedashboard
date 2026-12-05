# Contributing

Report problems and ideas through the [issues](https://github.com/racstan/aiusagedashboard/issues); for code, open a pull request with tests for anything with logic.

## Your contribution and the license

aiusagedashboard is free for noncommercial use under the [PolyForm Noncommercial License](LICENSE.md), and the author also sells commercial licenses. So that this stays possible, **by submitting a contribution you agree that Rachit Asthana may use, change and license it under any terms, including commercial licenses.** You keep the right to use your own contribution however you like. Please only submit work you have the right to give on these terms.

## Development

You need Node 20 or newer.

```bash
npm install
npm run typecheck && npm test && npm run build
```

`npm run build` compiles the CLI and server to `dist/` and bundles the dashboard (React, in `src/ui/`) into `dist/ui/`. Run `node dist/cli.js --no-open` to serve your build on http://127.0.0.1:4848, or `node dist/cli.js summary` for the terminal view. `npm run dev:ui` rebuilds the dashboard on change.

## Rules the code keeps

- The only runtime dependency is `ccusage`, pinned to an exact version. Everything else is bundled or written by hand.
- The server binds 127.0.0.1 only and checks the Host header.
- The look comes from `DESIGN.md`: both themes stay vibrant, and animations stay off unless the user turns them on in Settings.
- It must work on Windows, macOS and Linux: use `node:path`, never hand-built `/` paths.
- Tests use small synthetic fixtures in `test/fixtures/`, never real usage logs.

## Pull requests

Keep each pull request to one change, and say what changed and how you tested it.
