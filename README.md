<a id="readme-top"></a>

<div align="center">

<h1>Agent Hub for macOS</h1>

<p><b>A native macOS menu bar app and CLI that orchestrates Claude Code, Codex, Antigravity and OpenCode into one session and worker-job workflow.</b><br/>
Quota-aware routing, bounded worker jobs with `allowedFiles` gates, and a fail-closed masked offload pipeline for free models.</p>

<p>
  <a href="#features">Features</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Swift-F05138?logo=swift&logoColor=white" alt="Swift" />
  <img src="https://img.shields.io/badge/macOS-14%2B-000000?logo=apple&logoColor=white" alt="macOS 14 and later" />
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="License MIT" />
  <img src="https://img.shields.io/badge/status-paused-lightgrey" alt="Status paused" />
</p>

</div>

> Status: paused. No longer in the author's daily workflow.

## Highlights

- **Quota-aware routing.** Remaining quota drives five bands across 5-hour and 7-day windows, with cooldown after a 429 or quota-exceeded response and editable thresholds.
- **Bounded workers.** Jobs declare 1–24 relative `allowedFiles`, pass an argv acceptance check without a shell, and claim a checkout with `flock` or an isolated git worktree.
- **Fail-closed sandbox.** Untrusted harnesses run only `generic` jobs in a throwaway `sandbox-exec` stage; if the sandbox is unavailable the job fails instead of running unsandboxed.
- **Masked offload.** A trusted broker writes a generic brief, masked files and a local map; private paths, key patterns and personal details fail the scan before a free model sees anything.
- **No third-party dependencies.** Swift 5.10, SwiftUI and Foundation only, with regression and end-to-end receipt tests in `Tests/`.

## Features

- Interactive main sessions with Claude Code, Codex, Antigravity and OpenCode, with automatic handoff when quota runs low.
- Bounded worker jobs: explicit `allowedFiles`, an argv acceptance check, `flock` on the checkout and optional git worktree isolation.
- Usage-aware policy across 5-hour and 7-day windows, with cooldown after limit errors and editable thresholds in Settings.
- Masked offload pipeline for heavy project work on free models: broker mask, fail-closed scan, sandboxed work, decode and normal gate.
- Live feed with session/request files, app heartbeat, permission answers from the UI and an Activity tab with filters and stats.
- SwiftUI views for Dashboard, Live, Sessions, Jobs, Tree, Models, Harnesses and Settings.
- `agenthubctl` commands for status, delegate, monitor, stats, send, handoff, models, sessions, tick, cancel and hook install/uninstall.
- Build script for an ad-hoc or Developer ID signed app bundle, with an optional UDZO `.dmg`.

## How it works

```mermaid
flowchart LR
  A["Four harness hooks and CLI"] --> B["Live feed and JSON files"]
  B --> C["Engine and 30 second tick"]
  C --> D["Quota policy and bands"]
  D --> E["Main sessions and handoff"]
  D --> F["Worker job queue"]
  F --> G["Allowed files gate and flock"]
  G --> H["Sandbox and masked offload"]
  H --> I["Receipt and normal gate"]
```

Remaining quota `L` (0.0–1.0) is combined across rate-limit windows; a 429 or quota-exceeded response forces a temporary cooldown with `L = 0`. Main models are tried in `mainOrder`; thresholds, caps and order are editable in the UI and apply on the next 30-second tick, and the default model names and intelligence scores are editable placeholders rather than benchmarks. Jobs are scoped to 1–24 relative `allowedFiles`; the acceptance command runs without a shell, and a job is verified only when it passes and every change stays inside those files. For `project` implement jobs at default `hard` masked-offload size, or jobs using `--offload always`, a trusted broker masks the work for a sandboxed free worker and then decodes the result before the normal gate; `--offload never` skips the pipeline.

| Band | `L` (fraction left) | Main sessions | Workers |
|---|---|---|---|
| `healthy` | ≥ `sameHarnessMinLeft` (0.40), or unknown | `maxMainSessions` (2) | allowed (shared `maxJobs` = 4) |
| `reduced` | 0.30–0.40 | `maxMainSessions` | 1, if `L ≥ workerMinLeft` (0.15); never for its own main model |
| `single` | 0.15–0.30 | 1; extra sessions move to another harness | none |
| `wrapUp` | 0.02–0.15 | 0; finish the step and write a handoff | none |
| `exhausted` | ≤ 0.02 or cooling after a limit error | 0; automatic handoff | none |

To add a main model, use **Models → Add Main Model...** in the UI (ID, harness, name, intelligence, Main toggle and position in `mainOrder`), or call `ConfigStore.addMainModel(&config, model: ModelEntry(...))` with `isMain: true`.

## Progress

| Area / Feature | Status | Notes |
|---|---|---|
| SwiftUI app shell, menu bar and main views | ✅ Done | Dashboard, Live, Sessions, Jobs, Tree, Models, Harnesses, Settings |
| Four-harness hooks and live feed | ✅ Done | One `agenthubctl hook` handler; Notch-compatible JSON files |
| Usage bands, session caps and handoffs | ✅ Done | Thresholds and main model order editable in the UI |
| Worker gates, sandbox and masked offload | ✅ Done | Regression and end-to-end receipt tests exist |
| `agenthubctl` CLI | ✅ Done | Includes `--dry-run`, `--wait`, `--split`, `--fanout` and `--offload` |
| Build, DMG, signing and test scripts | ✅ Done | `build-app.sh`, `test.sh`, `swift.sh`, `smoke-cli.sh` |
| Coverage beyond the author's own CLI setup | ⏳ Planned | README notes rough edges outside that setup; CLIs are user-supplied |

## Quick start

Prerequisites:

- macOS 14.0 (Sonoma) or newer.
- Xcode 15+ or Command Line Tools with Swift 5.10+.
- The AI coding CLIs you plan to use: `claude`, `codex`, `agy` and/or `opencode`.

1. Build the app:

```bash
sh scripts/build-app.sh
```

Output: `build/Agent Hub.app`.

2. On first launch, right-click the app in Finder and choose **Open**, or clear quarantine with `xattr -dr com.apple.quarantine "build/Agent Hub.app"`. Then drag it into `/Applications`.

3. In the app's **Settings** view, click **Install hooks**, **Install status line** and **Install command-line tool**. Hooks register in `~/.claude/settings.json` and `~/.codex/hooks.json`; the CLI tool is linked at `~/.local/bin/agenthubctl`.

4. Or install from the command line:

```bash
"/Applications/Agent Hub.app/Contents/MacOS/agenthubctl" install-hooks --statusline
```

Remove them later with `agenthubctl uninstall-hooks`.

5. Check the setup with `agenthubctl status` and run the tests with `sh scripts/test.sh`.

Optional build variants:

- `sh scripts/build-app.sh --dmg` creates `build/AgentHub.dmg` with an `/Applications` shortcut.
- `sh scripts/build-app.sh --identity "Developer ID Application: Your Name (TEAMID)"` signs with a real identity. The `IDENTITY` environment variable works too. The default is ad-hoc signing (`-`).

<details>
<summary><b>Project structure</b></summary>

```
.
├── Sources/
│   ├── AgentHub/     # SwiftUI app: menu bar, live feed, tree, jobs, settings
│   ├── HubCore/      # Engine, policy, runner, sandbox, masking, hooks, live feed
│   └── agenthubctl/  # CLI entry point and subcommands
├── Tests/            # HubCore and AgentHub test suites
├── docs/             # Agent guide, live-feed and tree-view specs
├── scripts/          # Build, test, Swift wrapper and CLI smoke scripts
├── Resources/        # Info.plist template for the app bundle
├── SPEC.md           # Policy, sessions and handoff specification
├── Package.swift     # Package manifest: macOS 14, Swift 5.10
└── LICENSE           # MIT license
```

</details>

## Tech stack

| Layer | Technology |
|---|---|
| App | Swift 5.10 with SwiftUI and Foundation only; built with Swift Package Manager |
| Worker isolation | macOS `sandbox-exec` for untrusted workers, `flock` for checkout claims and git worktrees for parallel jobs |
| Packaging | `codesign` and `hdiutil` for the app bundle and DMG |

## Configuration

- Data lives in `~/Library/Application Support/AgentHub`; set `AGENT_HUB_HOME` to override it.
- Events are appended to `<hub home>/logs/events.jsonl`. Run `agenthubctl monitor --follow` for live events and `agenthubctl stats` for counts and timings; both support `--json`. The Activity tab shows the live log, filters and summary stats.
- Claude usage comes from the status-line hook. Without it Claude shows "Usage unknown" and is treated as healthy; Codex hooks must be approved once inside Codex. If older Python `agent-hub` hooks are installed too, uninstall one set to avoid duplicate messages.

## Testing

- `sh scripts/test.sh` builds all targets and runs the test suites (Swift Testing). Add a filter argument to run a subset, for example `sh scripts/test.sh PolicyTests`.
- `sh scripts/smoke-cli.sh` exercises the CLI.

## License

[MIT](LICENSE) © 2026 B S Siddhartha.

<p align="right"><a href="#readme-top">Back to top ↑</a></p>
