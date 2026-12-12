# Changelog

Notable changes per release. Versions follow [SemVer](https://semver.org). Dates are UTC.

The format is loosely based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.1.5] - 2026-12-12

- Requires `hai-agents` 1.8.4+ (`hai-agent-runtime` 0.1.41).

## [1.1.4] - 2026-12-09

- Requires `hai-agents` 1.8.3+ (`hai-agent-runtime` 0.1.41).

## [1.1.3] - 2026-12-04

- Requires `hai-agents` 1.8.1+ (`hai-agent-runtime` 0.1.40).

## [1.1.2] - 2026-11-24

- Requires `hai-agents` 1.5.8+ (`hai-agent-runtime` 0.1.34).

## [1.1.1] - 2026-10-29

- Requires `hai-agents` 1.4.1+ (`hai-agent-runtime` 0.1.23).

## [1.1.0] - 2026-10-27

- `holo-desktop-cli` now only installs the `holo` CLI from [`hai-agents`](https://github.com/hcompai/hai-agents-python) 1.4.0+ (`hai-agents[cli,workstation]`). See the README for the command mapping.
- Removed `holo guard`, `holo install`, `holo stop`, and the `holo_desktop` MCP tool. Use `Esc` twice, `holo mcp install`, `holo local stop`, and `run_agent`.
- The installer removes the old `holo guard` login item.

## [1.0.4] - 2026-10-23

- Requires `hai-agents` 1.3.0+ (`hai-agent-runtime` 0.1.22).

## [1.0.3] - 2026-10-21

- Requires `hai-agents` 1.2.7+ (`hai-agent-runtime` 0.1.20).

## [1.0.2] - 2026-10-15

- Requires `hai-agents` 1.2.6+ (`hai-agent-runtime` 0.1.18).

## [1.0.1] - 2026-10-15

- Requires `hai-agents` 1.2.4+ (`hai-agent-runtime` 0.1.17, `hai-drivers` 0.1.13).
- A self-hosted `--base-url` run with `--model holo4-35b-a3b` now gets the Holo4 harness.

## [1.0.0] - 2026-10-08

- Removed `holo acp` and `holo serve` (A2A). Agent hosts reach Holo through `holo mcp`; wire one with `holo install`.
- `holo` is now a thin shell over the `hai-agents` SDK local mode (1.2.2+). The SDK owns the runtime, sign-in, and kill switch.
- `holo login` saves the key to `~/.config/hai/.env`, shared with the `hai` CLI; a key in `~/.holo/.env` still works. Added `holo logout` and `holo login --key`.
- `--fast` now only disables model reasoning.
- One agent drives the desktop at a time: a second `holo run` fails fast with a pointer to `holo stop`, and parallel `holo mcp` calls queue.
- `holo install` wires Claude Code at user scope, so Holo is available in every project.
- `holo install codex` works with only the Codex desktop app installed.
- A self-hosted `--base-url` now needs `--model`, the Holo version your server serves.
- A self-hosted `--base-url` run gets its own runtime, so it never collides with a hosted `holo mcp`.
- On Windows and Linux, log out and back in after upgrading so the kill switch restarts on the new version.
- Removed `holo agent-api`, `holo stop --force`, and the `holo run` flags `--port`, `--runs-dir`, `--fake`, and `--profile`.
- Removed the expense-report example.
- Removed the NemoClaw host integration.
- Removed the live e2e harness and its workflows; agent evals run in agent-tasks.

## [0.0.6] - 2026-09-22

- Fixed `holo run` requiring `HAI_API_KEY` when a runtime base URL is configured through the environment.
- Pinned `mcp<2` so fresh installs keep a working `holo mcp`.
- Pinned `hai-agent-runtime` 0.1.12: self-hosted endpoints work without `HAI_API_KEY`, a wrong base URL fails immediately, desktop actions wait 1 s before the next one, screenshots are sent in full on every request (no `image_cache_miss` round-trip on the hosted API, multi-step runs work on llama.cpp), and `win`/`escape`/`return`/`pageup` key names work in hotkeys.
- `holo run` names the fix (`holo login --force`) when the hosted gateway rejects the API key.
- `holo stop --force` only kills pids that still belong to a `hai-agent-runtime` process.
- `holo mcp` reports the CLI version as its server version.

## [0.0.5] - 2026-07-28

- Added native Windows ARM64 installation with the managed `hai-agent-runtime` 0.1.10 binary.
- Added a release-built Windows ARM64 `cryptography` wheel, native installer smoke coverage, and desktop readiness for full end-to-end evaluation.

## [0.0.4] - 2026-07-22

- Fixed the Windows installer incorrectly rejecting x86_64 systems when PSReadLine shadows .NET's architecture information type.

## [0.0.3] - 2026-07-21

- Added managed Linux x86_64 runtime installation, installer support, and Linux end-to-end coverage.
- Added Grok Build (xAI) to the supported `holo install` hosts.

## [0.0.2] - 2026-07-09

- Added consumer install scripts with a managed Python and uv toolchain for macOS Apple Silicon and Windows x86_64.
- Added the release pipeline that publishes versioned installer assets to GitHub Releases and the public installer CDN.

## [0.0.1] - 2026-06-22

Initial public release.

`holo-desktop-cli` is an Apache-2.0-licensed thin client for [Holo3](https://huggingface.co/Hcompany/Holo3-35B-A3B): it launches H Company's closed `hai-agent-runtime` binary on loopback and drives it over the open [`hai-agent-api`](https://pypi.org/project/hai-agent-api/) HTTP contract.

- **Four surfaces.** `holo run` (one-shot CLI), `holo serve` (A2A on `127.0.0.1`), `holo mcp`, and `holo acp` — every surface speaks the same agent API.
- **Download-on-first-run.** When `hai-agent-runtime` is not on `PATH`, the client streams the pinned version to `~/.holo/runtime/<version>/`, sha256-verified and atomically installed.
- **Host wiring.** `holo install` wires Holo into supported MCP/ACP hosts (Claude Code, Cursor, Codex, Hermes, OpenClaw, OpenCode, ...), with SKILL.md auto-load where supported.
- **Kill switch.** Double-`Esc` (or `holo stop`) pauses then cancels the running turn; `holo guard` provides an always-on listener for headless hosts.
- **Models.** Hosted [H Company Models API](https://hcompany.ai/holo-models-api) by default (`holo login`), or `--base-url` to point at a self-hosted OpenAI-compatible server.
- macOS (Apple Silicon) and Windows ship managed runtime artifacts; macOS Intel and Linux work with a `hai-agent-runtime` on `PATH`.

[0.0.1]: https://github.com/hcompai/holo-desktop-cli/releases/tag/v0.0.1
[0.0.2]: https://github.com/hcompai/holo-desktop-cli/releases/tag/v0.0.2
[0.0.3]: https://github.com/hcompai/holo-desktop-cli/releases/tag/v0.0.3
[0.0.4]: https://github.com/hcompai/holo-desktop-cli/releases/tag/v0.0.4
[0.0.5]: https://github.com/hcompai/holo-desktop-cli/releases/tag/v0.0.5
