# Project Pulse (`project-pulse` / `pp`)

[![CI](https://github.com/mcrescenzo/project-pulse/actions/workflows/ci.yml/badge.svg)](https://github.com/mcrescenzo/project-pulse/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**A high-level product roadmap that lives in your repository, built for developers and AI coding agents.**

Planning tends to end up either buried in granular task trackers or in a hand-maintained `ROADMAP.md` that quickly goes stale. Project Pulse keeps milestones and features as small Markdown files under `.project-pulse/`, and regenerates a deterministic `ROADMAP.md` on every change. You can work with the same roadmap through:

- a CLI (`pp`)
- an MCP server for agents (`pp mcp`)
- a live browser dashboard (`pp view`)
- a mouse-friendly terminal dashboard (`pp view --tui`)

![Roadmap ledger of the Project Pulse dashboard: features grouped by milestone with status, criteria, dependencies and latest updates](docs/images/dashboard-roadmap.png)

<table>
  <tr>
    <td><img src="docs/images/dashboard-graph.png" alt="Dependency graph, fitted to the window" /></td>
    <td><img src="docs/images/dashboard-activity.png" alt="Activity view: what changed, grouped by day" /></td>
  </tr>
  <tr>
    <td><img src="docs/images/tui-roadmap.png" alt="Terminal dashboard: Roadmap ledger at 120 columns" /></td>
    <td><img src="docs/images/tui-graph.png" alt="Terminal dashboard: dependency graph with upstream and downstream tracing at 100% zoom" /></td>
  </tr>
</table>

## Features

- **Repo-native store:** one Markdown + YAML file per milestone and per feature. Changes merge cleanly, diff nicely, and need no server. Values are written with round-trip-verified YAML, so titles that look like numbers, booleans, or dates — or end in a colon — survive add, reload, and `pp check` byte-exact on every supported runtime (Node.js 24+, Bun 1.3+).
- **Generated `ROADMAP.md`:** deterministic, always in sync, and `pp check` validates it.
- **Altitude guardrails:** only milestones and features, with 2–6 outcome-level ship criteria each. Granular tasks belong in your issue tracker.
- **Agent-ready:** token-lean `pp summary`, machine-readable `--json` on data commands, a stdio MCP server, and optional repo-local agent guidance through `pp init`.
- **Read-first dashboards:** a multi-project local hub whose views answer where the project is, what's at risk, what's blocked and what changed: a **Roadmap** ledger, a fitted dependency **Graph**, and **Activity** (dated changes, uncommitted edits first). Live reload, quick edits that never fail silently, and a matching TUI for SSH and tmux.
- **Reporting:** `pp digest` for recent activity, `pp changelog` for release notes, and `pp export --html` for a self-contained offline snapshot.
- **Optional [Beads](https://github.com/steveyegge/beads) integration:** link features to `bd:<id>` issues to see their live status and detect drift. Read-only, and entirely optional.

## Install

Project Pulse runs on **Node.js 24+** or **[Bun](https://bun.sh/) 1.3+** — one built-in SQLite engine on either runtime, no native dependencies, no install-time downloads.

```bash
# Run once, no global install
npx project-pulse@latest summary

# Install globally (installs both `pp` and `project-pulse`)
npm install -g project-pulse
pp --version

# Bun-only environments: bunx executes the installed artifact with Bun
bunx --bun project-pulse@latest --version
```

`project-pulse` and `pp` are the same CLI. Plain `bunx project-pulse` also works (it honors the artifact's Node shebang); `bunx --bun` is for hosts where you want Bun to execute it.

<details>
<summary>Run from a source checkout instead of npm</summary>

```bash
git clone https://github.com/mcrescenzo/project-pulse.git
cd project-pulse
bun install        # dev/test dependencies only; the CLI has no runtime dependencies
bun link           # puts `pp` and `project-pulse` on your PATH
pp --version
```

You can also skip linking and run it in place with `bun run /path/to/project-pulse/src/cli.ts <command>` (Bun) or `bun run build && node dist/cli.js <command>` (Node).
</details>

## Quick start

From the root of any repository:

```bash
pp init
pp milestone add v0.1 --title "v0.1 — Core Foundation" --status active --target "2026-Q4"
pp feature add offline-sync --title "Offline-First Sync" --milestone v0.1 --area Core \
  --criterion "Queue local changes offline" \
  --criterion "Reconcile cleanly on reconnect"

pp summary                                   # orient
pp feature check offline-sync 1              # tick a ship criterion
pp feature note offline-sync "Queue landed"  # log progress
pp view                                      # open the live dashboard
```

In a terminal, `pp init` asks for project metadata and offers three independent agent integrations. It previews the selected file changes before asking for confirmation. Use `pp init --dry-run` to stop at the preview, or `pp init --non-interactive --name "My Project" --summary "High-level roadmap."` to set up just the roadmap from a script.

`pp init` won't overwrite an existing hand-written `ROADMAP.md`. Move it aside, or pass `--force` to replace it. `--force` does not bypass interactive confirmation or overwrite custom agent files.

Concurrent `pp` processes serialize writes through a local SQLite sidecar, `.project-pulse/.store-lock.sqlite` — coordination state, never source. Ignore it in consumer repos: `.project-pulse/.store-lock.sqlite*`. A mutation waits up to 10s for the lock (override with `PP_LOCK_TIMEOUT_MS`), then fails with a retryable conflict.

## Commands

| Command | Description |
| :--- | :--- |
| `pp` | Runs `summary` if the repo is initialized, otherwise shows help (with `--json`: `{"ok":true,"initialized":false}` plus a next-step message). |
| `pp init [--name <name>] [--summary <text>] [--with-agents] [--with-mcp] [--with-skill] [--non-interactive] [--dry-run] [--agents-snippet] [--force]` | Initializes the roadmap and installs only the selected repo-local agent integrations. |
| `pp summary [--milestone <id>] [--status <s>] [--json]` | Token-lean overview of milestones, features, criteria progress, and latest notes. |
| `pp show <feature-id> [--beads \| --no-beads] [--json]` | One feature in full: description, criteria, dependencies, update log, linked issues. |
| `pp milestone add\|update\|remove <id> ...` | Manage release milestones. |
| `pp feature add\|update\|remove <id> ...` | Manage features (`--add-criterion`, `--remove-criterion`, `--depends-on`, `--add-ref`, …). |
| `pp feature check <feature-id> <criterion> [--done\|--undone]` | Toggles or sets a ship criterion. |
| `pp feature note <feature-id> "<message>"` | Appends a timestamped progress note. |
| `pp digest [--since <date\|7d\|git-ref>] [--milestone <id>]` | Recent progress: shipped features, status changes, criteria, notes. |
| `pp changelog [<milestone-id>] [--all]` | Markdown release notes for one milestone or the whole roadmap. |
| `pp export --html [--out <path\|->] [--beads]` | Self-contained, zero-network HTML snapshot. |
| `pp check [--beads] [--json]` | Validates schema, dependency DAG, `ROADMAP.md` sync, and optionally Beads drift. |
| `pp render` | Regenerates `ROADMAP.md`. |
| `pp view [--port <n>] [--standalone] [--no-open]` | Starts or joins the local multi-project dashboard hub. |
| `pp view --tui [--no-beads]` | Interactive terminal dashboard. |
| `pp mcp` | Stdio MCP server. |

Every command accepts `--root <dir>`. `pp init` defaults to the current directory; other commands look for the nearest parent containing `.project-pulse/`. Every command that prints roadmap data also accepts `--json` for machine-readable output. The exceptions are the interactive servers: `pp view` prints human-readable startup text, and `pp mcp` speaks JSON-RPC over stdio — for both, `--json` (a CLI data-output flag, not a protocol switch) does not apply and is rejected.

Flag values that would look like options are passed with `=` syntax (for example `--title=--json`). A value given as a separate argument must not be an option token, and numeric flags reject blank values instead of silently coercing them to `0`; negative numbers such as `--order -5` stay valid.

## Browser dashboard (`pp view`)

`pp view` starts a local hub on `http://127.0.0.1:4310`, or joins one that's already running, and opens your project at `/p/<repo>`. Run it in several repositories and they all appear on the hub's overview page. `--standalone` runs a single-project server instead.

The hub runs in the foreground of the terminal that started it. `pp view` in another repository joins that hub and exits at once, printing the owner's PID. Ctrl-C in the owning terminal stops every project's dashboard; the hub's overview page says which process owns it.

```text
$ pp view
Dashboard: http://127.0.0.1:4310/p/my-app
Hub runs in this terminal (PID 81234); Ctrl-C stops all project dashboards.
```

The dashboard is protected by an **access token**:
- When `pp view` opens your browser, it hands the browser the tokenized link (`…?t=<token>`) and prints only the short address, so the token never lands in your scrollback.
- With `--no-open`, it prints the short address and then the complete authenticated overview link (`http://127.0.0.1:4310/?t=<token>`) whole on its own line; copy that line into a browser. `--standalone` prints its own tokenized dashboard link.
- Your browser exchanges that token for a session cookie, so bookmarks keep working afterwards. Opening the bare address without the token shows the access-required page until the cookie is set.
- The token is stored at `~/.config/project-pulse/access-token` (mode 0600); set `PROJECT_PULSE_HOME` to move it. To rotate it, stop all dashboard processes, delete that file, and start `pp view` again: the restart mints and persists a fresh token, and old `?t=` links and cookies stop working. A server running while the file is deleted captured the token at startup, so it keeps honoring old links and cookies until it exits; restarting without deleting preserves the token.

See [SECURITY.md](SECURITY.md) for the full model.

## Terminal dashboard (`pp view --tui`)

```bash
pp view --tui [--no-beads]
```

- **Views:** press `1` (Roadmap), `2` (Graph) or `3` (Activity), or click the tabs. Entering a view selects its first item; `j`/`k` move and `Enter` opens.
  - **Roadmap** is one row per feature under its milestone: status mark, title, `n/m` criteria and the first dependency, plus id, area and latest update from 120 columns.
  - **Activity** lists what changed, grouped by day, with uncommitted edits first; `w` switches between 7 and 30 days.
- **Filters:** click a count in the status line under the header, press `s`, `a` or `M` for the status, area or milestone filter, `/` for live search, and `c` to clear.
- **Graph:** a top-to-bottom dependency DAG that fits the terminal on entry and after every filter change; each edge keeps its own channel and arrowhead.
  - Three densities: mouse wheel, `+`/`-`, `0` (actual size), `f` (fit). Drag or arrows pan. When nothing fits, a cue says so and `j`/`k` reveal every node.
  - Hovering traces upstream dependencies in amber and downstream ones in green; clicking opens the drawer. Press `h` to switch to click-to-trace.
- **Detail drawer:** a split pane at 120+ columns, a modal below.
  - `Tab` moves between the status pills and the criteria; `←`/`→` and `Enter` set the status, `Space` toggles a criterion, `n` types a note.
  - Saves are acknowledged on the control that changed; a failure stays until you press `x`. When the roadmap has errors that block saving, the drawer says so up front and `e` opens Health.
  - Shipping with open criteria asks first: mark them done in the same write, ship anyway, or cancel.
- **SSH ergonomics:**
  - `m` toggles mouse capture, so you can select text natively.
  - `y` copies the feature id via OSC 52.
  - `?` shows the shortcuts; the footer always shows the current mode's keys and ends with `? Help · q Quit`.
  - `q` quits and restores your terminal.

## AI agents and MCP

Select integrations during `pp init`, or enable them explicitly without prompts:

```bash
pp init --non-interactive --with-agents --with-mcp --with-skill
```

- `--with-agents` adds or refreshes a managed `AGENTS.md` block. To print the guidance for copy/paste instead, use `pp init --agents-snippet`; it doesn't write agent files unless you also select them.
- `--with-skill` installs `.agents/skills/project-pulse/SKILL.md`.
- `--with-mcp` adds an entry to the repo-root `.mcp.json`. The client must support that file and its `mcpServers` format; otherwise configure `pp mcp` in the client yourself.

On an initialized repo, selecting integrations leaves the roadmap untouched unless you also pass `--name`, `--summary`, or `--force`. Preview an integration refresh with `--dry-run`. If an existing file conflicts, resolve it or omit that integration; `pp init` won't replace custom guidance or a custom server entry.

For manual MCP configuration:

```json
{
  "mcpServers": {
    "project-pulse": { "command": "pp", "args": ["mcp"] }
  }
}
```

If `pp` isn't on your PATH, point `command` at the absolute built CLI, e.g. `"command": "node", "args": ["/path/to/project-pulse/dist/cli.js", "mcp"]` (or `"command": "bun", "args": ["run", "/path/to/project-pulse/src/cli.ts", "mcp"]`).

MCP tools: `roadmap_summary`, `roadmap_show_feature`, `roadmap_upsert_milestone`, `roadmap_upsert_feature`, `roadmap_log_pulse`, `roadmap_check`.

## Beads integration (optional)

If you track tasks with [Beads](https://github.com/steveyegge/beads), add refs such as `--add-ref bd:proj-42` to a feature. The `pp show`, `pp check --beads`, and dashboard views then show each issue's live status and flag drift, for example a shipped feature with open issues. Project Pulse only reads from `bd` and never writes to it. Without Beads installed, everything else works the same. To turn the integration off, set `integrations.beads.enabled: false` in `.project-pulse/config.yaml`.

`pp init` generates Beads-specific guidance only when the selected repo has a regular `.beads/config.yaml`, `.beads/metadata.json`, or `.beads/redirect` marker and the integration is enabled. Use Project Pulse for milestones, features, and acceptance criteria; use Beads for issues, bugs, and blockers. Closing a linked issue does not ship a feature.

## Documentation

- [Architecture and store schema](docs/architecture.md)
- [Security policy](SECURITY.md) and the [v0.5 security audit](docs/security-audit.md)
- [Contributing](CONTRIBUTING.md)
- [Changelog](CHANGELOG.md), plus this project's own roadmap: [ROADMAP.md](ROADMAP.md)

## Development

```bash
bun install
bun run typecheck
bun test
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for the browser UI test setup and project conventions.

## License

[MIT](LICENSE) © 2026 Michael Crescenzo
