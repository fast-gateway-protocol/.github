# Fast Gateway Protocol (FGP)

**Daemon-based architecture replacing slow MCP stdio servers with persistent UNIX socket daemons.**

## Why FGP?

LLM agents make many sequential tool calls. MCP stdio servers spawn a new process for each call (~2.3s overhead). FGP keeps daemons warm and ready.

| Integration | MCP Stdio | FGP Daemon | Speedup |
|-------------|-----------|------------|---------|
| Browser navigate | 2,300ms | 8ms | **292x** |
| Gmail list | 2,400ms | 35ms | **69x** |
| GitHub issues | 2,100ms | 28ms | **75x** |

## Ecosystem

### Core

| Repository | Description | Status |
|------------|-------------|--------|
| [daemon](https://github.com/fast-gateway-protocol/daemon) | Rust SDK for building FGP daemons | Stable |
| [daemon-py](https://github.com/fast-gateway-protocol/daemon-py) | Python SDK for building FGP daemons | Stable |
| [protocol](https://github.com/fast-gateway-protocol/protocol) | FGP protocol specification (NDJSON over UNIX sockets) | Stable |
| [cli](https://github.com/fast-gateway-protocol/cli) | CLI for managing FGP daemons | Beta |

### Service Daemons

| Repository | Integration | Status |
|------------|-------------|--------|
| [browser](https://github.com/fast-gateway-protocol/browser) | Chrome DevTools Protocol | Production |
| [gmail](https://github.com/fast-gateway-protocol/gmail) | Gmail API | Beta |
| [calendar](https://github.com/fast-gateway-protocol/calendar) | Google Calendar API | Beta |
| [github](https://github.com/fast-gateway-protocol/github) | GitHub GraphQL + REST | Beta |
| [fly](https://github.com/fast-gateway-protocol/fly) | Fly.io deployments | Alpha |
| [neon](https://github.com/fast-gateway-protocol/neon) | Neon Postgres | Alpha |
| [vercel](https://github.com/fast-gateway-protocol/vercel) | Vercel deployments | Alpha |

## Quick Start

```bash
# Install a daemon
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

## License

MIT

