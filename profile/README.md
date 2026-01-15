# Fast Gateway Protocol (FGP)

<p align="center">
  <img src="https://raw.githubusercontent.com/fast-gateway-protocol/fgp/master/docs/assets/benchmark-headline.svg" alt="292x faster than MCP" width="500">
</p>

<p align="center">
  <strong>Daemon-based architecture replacing slow MCP stdio servers with persistent UNIX socket daemons.</strong>
</p>

<p align="center">
  <a href="https://github.com/fast-gateway-protocol/fgp">Main Repo</a> •
  <a href="https://fast-gateway-protocol.github.io/fgp/">Docs</a> •
  <a href="https://github.com/fast-gateway-protocol/fgp#quick-start">Quick Start</a>
</p>

---

## Why FGP?

LLM agents make many sequential tool calls. MCP stdio servers spawn a new process for each call (~2.3s overhead). FGP keeps daemons warm and ready.

<p align="center">
  <img src="https://raw.githubusercontent.com/fast-gateway-protocol/fgp/master/docs/assets/benchmark-browser.svg" alt="Browser Benchmark" width="700">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/fast-gateway-protocol/fgp/master/docs/assets/benchmark-overhead.svg" alt="Overhead Compounds" width="700">
</p>

## Ecosystem

### Core

| Repository | Description | Status |
|------------|-------------|--------|
| [fgp](https://github.com/fast-gateway-protocol/fgp) | **Monorepo with all daemons and docs** | ⭐ Start here |
| [daemon](https://github.com/fast-gateway-protocol/daemon) | Rust SDK for building FGP daemons | Stable |
| [daemon-py](https://github.com/fast-gateway-protocol/daemon-py) | Python SDK for building FGP daemons | Stable |
| [protocol](https://github.com/fast-gateway-protocol/protocol) | FGP protocol specification | Stable |
| [cli](https://github.com/fast-gateway-protocol/cli) | CLI for managing FGP daemons | Beta |

### Service Daemons

| Repository | Integration | Speedup vs MCP |
|------------|-------------|----------------|
| [browser](https://github.com/fast-gateway-protocol/browser) | Chrome DevTools Protocol | **292x** |
| [gmail](https://github.com/fast-gateway-protocol/gmail) | Gmail API | **69x** |
| [calendar](https://github.com/fast-gateway-protocol/calendar) | Google Calendar API | Beta |
| [github](https://github.com/fast-gateway-protocol/github) | GitHub GraphQL + REST | **75x** |
| [fly](https://github.com/fast-gateway-protocol/fly) | Fly.io deployments | Alpha |
| [neon](https://github.com/fast-gateway-protocol/neon) | Neon Postgres | Alpha |

## Quick Start

```bash
# One-liner install
curl -fsSL https://raw.githubusercontent.com/fast-gateway-protocol/fgp/master/install.sh | bash

# Or install specific daemon
cargo install fgp-browser

# Start daemon (stays warm)
browser-gateway start

# Use it (sub-10ms responses)
browser-gateway open "https://example.com"
browser-gateway snapshot  # Get ARIA tree
```

## Architecture

```
┌─────────────┐     UNIX Socket      ┌──────────────┐
│  AI Agent   │ ◄──────────────────► │  FGP Daemon  │
│ (Claude,    │    NDJSON protocol   │  (browser,   │
│  Cursor,    │    ~10-50ms latency  │   gmail,     │
│  etc.)      │                      │   etc.)      │
└─────────────┘                      └──────────────┘
```

**Key design decisions:**
- **UNIX sockets** — Zero network overhead, file-based permissions
- **NDJSON protocol** — Human-readable, streaming-friendly
- **Per-service daemons** — Independent scaling, fault isolation
- **Rust core** — Sub-millisecond latency, ~10MB memory per daemon

## License

MIT
