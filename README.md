# NetPulse

**Windows network monitor · Design and implementation plan**

A short latency spike can disappear before a speed test starts. NetPulse is designed to compare the gateway with external targets over the same interval and preserve evidence for later review. If the gateway stays stable while multiple external targets slow down, it can flag a suspected upstream problem without assigning blame to an ISP.

## Planned experience

- Run a portable Windows utility and keep monitoring after the browser closes.
- Inspect latency, jitter, loss and observed availability in a four-card snapshot.
- Open an incident to compare affected and unaffected destinations.
- Keep measurements local and export a sanitized diagnostic log when needed.

## Repository layout

NetPulse uses a single backend process (monitoring, SQLite, loopback API, tray) and a React dashboard built into that process. Paths match [Architecture](docs/ARCHITECTURE.md).

```text
backend/
  app/
    core/         Application lifecycle, configuration and logging
    monitoring/   Target scheduling and asynchronous probes
    analysis/     Baselines, detection and classification
    database/     Models, queries and write path
    services/     Metrics, incidents, retention and settings
    api/          Versioned REST routes and schemas
    desktop/      Windows tray and native integrations
  migrations/     Alembic schema revisions
  tests/          Backend unit and integration tests
frontend/
  src/            Dashboard pages, components and client
  tests/          Frontend unit and component tests
docs/             Product, architecture, API and quality specifications
```

Tooling manifests, CI workflows and application entrypoints are added in later tasks (NP-002, NP-003, NP-007).

## Engineering documentation

| Guide | What it covers |
| --- | --- |
| [Product requirements](docs/PRD.md) | User journeys, calculation fixtures and acceptance checks |
| [Architecture](docs/ARCHITECTURE.md) | Bounded analysis, serialized writes, retention and recovery |
| [Technical stack](docs/TECH_STACK.md) | Technology choices and tradeoffs |
| [Local API](docs/API.md) | Requests, response bodies, validation and error handling |
| [Design system](docs/DESIGN_SYSTEM.md) | Visual tokens, navigation and interaction details |
| [Quality plan](docs/QUALITY.md) | Dependency policy, review gates and verification |

This package documents intended behavior. Runtime builds, installation instructions and measured performance results will follow implementation and validation.
