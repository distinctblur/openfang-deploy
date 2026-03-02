# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This project deploys [OpenFang](https://github.com/RightNow-AI/openfang) — an open-source Agent Operating System written in Rust (~137K LOC, 14 crates, single ~32MB binary) — to **Fly.io** for cloud-hosted 24/7 operation. Development happens locally on macOS, deployed via the Fly.io CLI.

- **Source repo**: `openfang/` (cloned from https://github.com/RightNow-AI/openfang)
- **Upstream CLAUDE.md**: `openfang/CLAUDE.md` contains maintainer-level build/test guidance (Windows-oriented)
- **Hosting**: Fly.io (Docker-based deployment)
- **Primary LLM provider**: Anthropic (Claude)
- **Remote access**: Tailscale on devices (no router-level VPN)
- **Dashboard**: `https://<fly-app-name>.fly.dev` (port 4200, behind `api_key` auth)
- **Version**: v0.1.0 (February 2026) — pin to specific commits; breaking changes possible before v1.0

## Toolchain Reference

Commands used throughout this project and what they do:

| Command | What it is |
|---|---|
| `brew` | Homebrew — macOS package manager. Preferred installation method for all tools. |
| `rustup` | Rust toolchain manager — installs and updates `cargo`, `rustc`, `clippy`, `rustfmt`. Installed via `brew install rustup`. |
| `cargo` | Rust's build tool and package manager — compiles code, runs tests, manages dependencies (like `npm` for Rust). |
| `rustc` | The Rust compiler itself — invoked by `cargo`, rarely called directly. |
| `clippy` | Rust linter — catches common mistakes and enforces idioms. Run via `cargo clippy`. |
| `rustfmt` | Rust code formatter — enforces consistent style. Run via `cargo fmt`. |
| `fly` / `flyctl` | Fly.io CLI — deploys Docker containers to Fly.io's cloud, manages secrets, streams logs. Installed via `brew install flyctl`. |
| `docker` | Docker Desktop — builds and runs containers. Fly.io uses it to build the OpenFang image before deployment. Installed via `brew install --cask docker`. |
| `git` | Version control. The OpenFang source lives in the `openfang/` subdirectory. |
| `curl` | HTTP client — used for testing API endpoints and health checks. |
| `openfang` | The OpenFang binary itself — starts the agent daemon, manages Hands, initializes config. |
| `tailscale` | Tailscale VPN client — creates encrypted tunnels between devices. Installed via `brew install --cask tailscale`. |

## Development Workflow

### Local development

All `cargo` commands run from inside the `openfang/` directory.

```bash
cd openfang/

# Compile all library crates in the workspace (use --lib to avoid locking the binary if the daemon is running)
cargo build --workspace --lib

# Run the full test suite (~1,744+ tests)
cargo test --workspace

# Lint — zero warnings policy enforced; -D warnings makes any warning a compile error
cargo clippy --workspace --all-targets -- -D warnings

# Check code formatting without modifying files (fails if formatting is off)
cargo fmt --all -- --check

# Build the release binary (optimized, used for running the daemon)
cargo build --release -p openfang-cli

# Run locally — starts the daemon on http://localhost:4200
openfang init    # creates ~/.openfang/config.toml from defaults
openfang start   # starts the daemon (NOT "daemon" — the command is "start")
```

### Live integration testing (from upstream CLAUDE.md)

After implementing endpoints or wiring changes, unit tests alone are not enough. Run the daemon and hit endpoints with `curl`:

```bash
# Start the daemon with your Anthropic key
ANTHROPIC_API_KEY=sk-ant-... cargo run --release -p openfang-cli -- start &
sleep 6

# Health check
curl -s http://127.0.0.1:4200/api/health

# List agents
curl -s http://127.0.0.1:4200/api/agents

# Send a message (triggers actual LLM call)
curl -s -X POST "http://127.0.0.1:4200/api/agents/<id>/message" \
  -H "Content-Type: application/json" \
  -d '{"message": "Say hello in 5 words."}'
```

Key API endpoints: `/api/health`, `/api/agents`, `/api/agents/{id}/message`, `/api/budget`, `/api/budget/agents`, `/api/network/status`, `/api/peers`.

### Fly.io deployment

```bash
# Authenticate with Fly.io (opens browser, one-time)
fly auth login

# Initialize the Fly.io app — reads the Dockerfile, provisions a VM, creates fly.toml
fly launch

# Push all secrets from your local .env file to Fly.io (encrypted at rest)
fly secrets import < .env

# Build the Docker image and deploy it to Fly.io
fly deploy

# Verify secrets are set (values are redacted in output)
fly secrets list

# Stream live logs from the running container
fly logs

# Open an SSH shell inside the running container
fly ssh console

# Check app health, VM status, and deployment info
fly status
```

### Secrets management

All secrets live in a local `.env` file and are pushed to Fly.io via `fly secrets import`. Never stored in `config.toml` — OpenFang references env var names only.

```bash
# .env (local only — MUST be in .gitignore)
ANTHROPIC_API_KEY=sk-ant-...
OPENFANG_API_KEY=<strong-random-key>
```

```toml
# config.toml — references env var names, not actual values
[default_model]
provider = "anthropic"
api_key_env = "ANTHROPIC_API_KEY"
```

## Architecture: 14-Crate Workspace

| Crate | Role |
|---|---|
| `openfang-kernel` | Orchestration, workflows, RBAC, scheduler, metering |
| `openfang-runtime` | Agent loop, 3 LLM drivers, 53 tools, WASM sandbox |
| `openfang-api` | 140+ REST/WS/SSE endpoints (OpenAI-compatible at `/v1/`) |
| `openfang-channels` | 40 messaging channel adapters |
| `openfang-memory` | SQLite persistence with vector embeddings |
| `openfang-hands` | 7 pre-built autonomous capability packages (Hands) |

The kernel boots first, then the runtime loads agents. Agents run in a WASM dual-metered sandbox (fuel metering + epoch interruption).

Key architectural notes (from upstream CLAUDE.md):
- `KernelHandle` trait avoids circular deps between runtime and kernel
- `AppState` in `server.rs` bridges kernel to API routes
- New routes must be registered in `server.rs` router AND implemented in `routes.rs`
- Dashboard is an Alpine.js SPA in `static/index_body.html`
- Config fields need: struct field + `#[serde(default)]` + Default impl entry

## Cloud Configuration (`config.toml`)

```toml
# Cloud deployment — accept connections from Fly.io's proxy
api_listen = "0.0.0.0:4200"

# REQUIRED — empty means unauthenticated
api_key = ""  # Set via OPENFANG_API_KEY env var on Fly.io

[network]
# No clustering — single instance
mdns_enabled = false

[default_model]
provider = "anthropic"
model = "claude-sonnet-4-20250514"
api_key_env = "ANTHROPIC_API_KEY"
```

**Note on `api_listen`**: In cloud deployment, `0.0.0.0` is safe because Fly.io's edge proxy handles TLS termination and the VM is not directly addressable. The `api_key` provides authentication. This differs from a home network deployment where `127.0.0.1` is the correct default.

## Security Model

16 defense-in-depth layers. The most operationally relevant for cloud deployment:
- **Rate limiter**: 500 tokens/min per IP (GCRA) — protects against abuse from the public internet
- **Capability gates**: Agents only get explicitly-granted permissions
- **Prompt injection scanner**: Detects override/exfiltration attempts in skill prompts
- **Secret zeroization**: API keys zeroed in memory on drop
- **SSRF protection**: Blocks requests to localhost, link-local, and RFC-1918 ranges
- **Ed25519 manifest signing**: Agent manifests are cryptographically signed

## 7 Bundled Hands (Autonomous Agents)

`Clip`, `Lead`, `Collector`, `Predictor`, `Researcher`, `Twitter`, `Browser`

```bash
# Activate a Hand — enables it to run on its configured schedule
openfang hand activate researcher

# Pause a Hand — stops scheduled runs without removing config
openfang hand pause lead

# List all Hands and their current status
openfang hand list

# Show detailed status for a specific Hand
openfang hand status researcher
```

## Access Patterns

| Situation | How to reach OpenFang |
|---|---|
| Home network | HTTPS to `<app>.fly.dev` — works without VPN |
| Corporate VPN active on phone | HTTPS to `<app>.fly.dev` — no VPN conflict (just HTTPS traffic) |
| Extra privacy / direct access | Tailscale on device + Fly.io VM |
| Local development | `http://localhost:4200` |

Tailscale is installed on individual devices (phone, laptop). The UniFi Cloud Gateway Max does not run Tailscale directly — it stays as a standard home network gateway.

## Future: Home Assistant Integration (Separate Project)

Home Assistant will be a **separate project** deployed on local hardware when ready. The integration path:

```
OpenFang (Fly.io cloud) ──Tailscale──▶ Home Assistant (local) ──HomeKit bridge──▶ Apple Home
                                              │
                                     HA MCP server at /api/mcp
                                     HA REST API at :8123
                                     HA CalDAV → iCloud shared calendars (read-only)
```

Key decisions already made for that future project:
- HA runs natively on local hardware (not Docker) to retain the add-on store
- OpenFang connects to HA via MCP server (HA 2025.2+) or REST API over Tailscale
- Calendar access via HA's CalDAV integration to shared iCloud calendars — not Apple Family Sharing
- Reminders via HA's native todo integration — not iCloud Reminders (Apple's API is too locked down)
- A dedicated "Assistant" calendar for agent writes, gated behind confirmation messages
- **Do not create an Apple ID for the AI** — ToS violation, unnecessary, exposes family location via Find My

## Estimated Running Costs

| Item | Cost |
|---|---|
| Fly.io (1 vCPU, 1GB RAM, persistent volume) | ~$7/month |
| Anthropic API (light development use) | ~$5–15/month |
| Tailscale (personal, up to 3 users) | Free |
| **Total during development** | **~$12–22/month** |
