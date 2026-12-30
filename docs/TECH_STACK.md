# NetPulse technical stack

**MVP design · December 30, 2026**

NetPulse helps a home user investigate intermittent network problems. It compares latency, jitter and packet loss across the local gateway, an optional responsive modem and external destinations. The dashboard shows when a problem occurred, which targets were affected and how strongly the measurements support a diagnosis.

**Local runtime.** Run one native Python process on the monitored computer. It collects measurements, evaluates incidents, writes to SQLite and serves a local dashboard. Monitoring continues with the browser closed. The local installation requires no hosted service.

## System boundaries

| Component | Responsibility | Boundary |
| --- | --- | --- |
| Monitoring module | Probe configured targets concurrently and queue results in memory. | Pass samples directly to the local writer without HTTP or a separate daemon. |
| Analysis and FastAPI modules | Evaluate incidents in the background and expose history to the dashboard. | Serve the built frontend and versioned REST API on loopback only. |
| SQLite | Store targets, measurements and incidents in a local file. | Serialize writes and keep reads bounded. |
| React dashboard | Display current status, historical trends and evidence. | Poll every two seconds while visible. Resume with a fresh read. |
| Portfolio demo | Show synthetic incidents using the same dashboard. | Isolate from local data and probes. Decide how to host it at the end of development. |

## Desktop Integration

| Choice | Responsibility |
| --- | --- |
| PyInstaller | Ship a portable Windows executable with the built frontend. Keep persistent data under `%LOCALAPPDATA%\NetPulse`. Measure the whole packaged process tree. |
| pystray and Pillow | Provide the NP tray icon and native menu. Keep Windows notification delivery behind a separate adapter. Verify activation and quiet-mode behavior in the packaged build. |
| TOML, SQLite and browser storage | Store startup settings, operational preferences and per-browser display state separately. Expose changes through the local UI. |
| Python logging and JSON Lines | Rotate local logs, expire debug sessions and generate sanitized exports using an allowlist. Keep selective JSON backups separate. |

See [Architecture](ARCHITECTURE.md) for the seven-table storage model, REST routes, lifecycle and recovery policies.

## Collection and backend

| Choice | Why it fits NetPulse |
| --- | --- |
| **Python** | The agent spends most of its time waiting for replies, so Python lets us prioritize development speed and share data models with the API. PyInstaller bundles the interpreter for distribution on Windows. |
| **asyncio** | Schedule independent probes with per-target deadlines so a slow target cannot hold up healthy ones. A thread pool would work for blocking calls, but asynchronous I/O keeps scheduling and cancellation together. |
| **FastAPI** | Serve the built dashboard and typed read endpoints in the background process. Generated OpenAPI documentation keeps the frontend contract easy to inspect. |
| **Pydantic** | Validate incoming timestamps, identifiers, probe outcomes and latency values at the API boundary. Compared with hand-written validation, shared schemas make it easier to keep error responses and documentation consistent. |

### Data and persistence

| Choice | Why it fits NetPulse |
| --- | --- |
| **SQLite** | Five samples per second and a single writer fit an embedded database. SQLite removes the separate database server and its idle overhead. Revisit the choice if concurrent writers or remote clients become necessary. |
| **SQLAlchemy** | Map ordinary reads and writes to Python models and use explicit SQL expressions for aggregation. This reduces repetitive mapping code compared with raw SQL throughout the application while keeping expensive queries open to inspection. |
| **Alembic** | Keep schema changes in ordered, reviewable migrations alongside the models. Compared with manual setup scripts, migrations give existing installations a repeatable upgrade path as the schema evolves. |

**Storage example.** Five targets sampled once per second produce 432,000 rows per day, or 3,024,000 over seven days. Start with an index on `(target_id, measured_at)` and bounded time-range queries. Default to seven days of raw data, minute summaries through day 30, hourly summaries through day 90 and incident evidence through day 365. Measure disk use including indexes and journal files. Keep incident summaries readable after raw samples expire.

## Dashboard

| Choice | Why it fits NetPulse |
| --- | --- |
| **React** | Reuse components for target cards, charts, time filters and incident details. Vue would also fit, but React supports reusable controls and chart wrappers without a server-rendering layer. |
| **TypeScript** | Strict typing makes the UI handle missing latency, unknown diagnoses and changes to API response shapes explicitly. Plain JavaScript would leave more of these mistakes to runtime tests. |
| **Vite** | Build a client-rendered dashboard and serve static assets in production. Next.js would add server-side capabilities we have little reason to maintain alongside FastAPI. |
| **Tailwind CSS** | Use utility classes and a small set of shared React components for layout, typography, colors and focus states. The MVP needs few controls, so native buttons, selects and tables cover the core interactions without bringing in shadcn/ui or another component kit. |
| **Heroicons Outline** | Import individual SVG components from `@heroicons/react/24/outline`. Use the approved 1.75 stroke and accessible wrappers for icon buttons. |
| **Local fonts and branding** | Bundle Inter 400/600/700 and DM Mono 400/500 with their licenses. Use a transparent NP monogram SVG and Inter Bold wordmark. Keep the brand distinct from navigation icons. |
| **Apache ECharts** | Let users zoom into a latency spike and compare synchronized target series over the same time window. D3 would offer finer control but require more custom interaction code. |

**Snapshot and details.** Follow the [design system](DESIGN_SYSTEM.md). Use shared Tailwind tokens for spacing, color, type, elevation and motion. Feed four lightweight trend previews from the selected target and range. Each card links to its own detail section. Initialize detailed ECharts views near the viewport or on direct navigation. Resize after sidebar transitions and release unused chart instances and listeners.

**Interaction state.** Share target, range, series visibility and zoom across relevant views. Keep the sidebar preference in local storage. Support reduced motion and immediate data updates. Avoid refetching the entire history on each refresh.

**UI convention.** Pair color with text labels for incident severity. Show timeouts as gaps with an explicit outcome and provide a text summary alongside the chart. Reserve zero milliseconds for genuine numeric readings.

## Dependency management

Use uv in `backend/` with `pyproject.toml`, `uv.lock` and `.python-version`. Use npm in `frontend/` with `package.json` and `package-lock.json`. Commit both lockfiles. Pin compatible Python and Node versions in project metadata and CI during scaffolding. Exclude virtual environments, installed packages and local data. End users need only the packaged application.

Prefer existing dependencies and the standard library. Review new packages for maintenance, licensing, transitive dependencies and packaged size. Follow [quality gates](QUALITY.md) for updates. Validate Pydantic input aliases and JSON output against [API.md](API.md). Keep snake_case internally and camelCase on the wire.

## Testing and code quality

| Tool | What it verifies and why |
| --- | --- |
| **Pytest** | Run one classification test against a table of network conditions and expected outcomes. Parameterized cases keep the diagnostic rules easier to review than repeated test methods in unittest. |
| **Vitest** | Test formatting, missing-data behavior and frontend transformations. Reusing Vite configuration reduces separate setup compared with Jest. |
| **Playwright** | Exercise the full path from opening the dashboard to inspecting an incident in a browser. Built-in waiting for interactive controls reduces the need for manual wait logic common in Selenium suites. |
| **Ruff** | Lint and format Python with one configuration. This covers the project's basic needs without maintaining separate Black, isort and Flake8 configurations. |
| **Pyright** | Catch incompatible types and unchecked optional values before running the agent. Mypy is also viable, but using one checker keeps local and CI results consistent. |
| **ESLint** | Check React hook usage and TypeScript code patterns. The React-specific rules are the main reason to choose it over a smaller general-purpose linter. |
| **Prettier** | Format frontend files consistently across contributors. Keeping layout decisions out of ESLint leaves lint findings focused on code behavior. |

Use pytest-cov for Python line coverage and React Testing Library for behavior-focused component tests. Use a compatible Vitest coverage provider. Confirm tool versions at setup.

## Delivery and operations

| Choice | Why it fits NetPulse |
| --- | --- |
| **Docker and Compose** | Optional for development and CI. Test the installed application natively so probes and resource measurements reflect the host environment. |
| **Native startup** | Start a single application worker with automatic reload disabled. Serve compiled frontend assets without a separate Node.js runtime. |
| **Git and GitHub** | Use a branch per feature, review diffs in pull requests and keep the stack document in version control. GitLab would support a similar workflow, but GitHub keeps the portfolio and chosen CI system together. |
| **GitHub Actions** | Run checks on pull requests and build the deployable application after merge. This avoids maintaining a separate CI server such as Jenkins. |
| **Demo hosting** | Deferred until the end of development. Validate the synthetic experience locally before selecting a provider or deployment model. |

## Engineering decisions and limits

- **Live analysis.** Fan out immutable observations to a 310-second rolling buffer and a separate 3,000-sample writer queue by default. Analyze from memory. Use SQLite WAL with NORMAL synchronization and REAL milliseconds. Round only for display.

- **Process lifecycle.** Start one monitoring loop with the application. Closing a tab stops browser work only. On shutdown, stop probes and flush pending measurements where possible.
- **REST and polling.** Use predictable endpoints for measurements, summaries and incidents. Poll one combined snapshot every two seconds while visible. Use a continuation cursor, prevent overlap and fetch historical gaps on demand.
- **Local writes.** Use a bounded queue and one writer off the probe loop. Batch transactions every five seconds by default. Keep sample IDs unique in SQLite, retry transient write failures and count dropped observations. An unexpected exit can lose uncommitted samples.
- **Explainable incident rules.** Compare recent measurements with a rolling baseline per target. Show the observations behind every classification and return “insufficient evidence” when the baseline is incomplete. Defer machine learning until representative labeled incidents exist.
- **Scope control.** Defer Redis, Kafka, Celery, dedicated time-series storage, Terraform and additional services until measurements or deployment requirements justify them. Cut report exports before cutting the end-to-end demo or failure tests.

### Background performance

Target at most **150 MB** of background memory under the PRD workload. Use asynchronous probes without launching a process per ping, bounded rolling windows, indexed queries, incremental cleanup and rotating logs. Downsample long chart series while preserving spikes and gaps. Compute statistics from original observations, independently of chart resolution. See PRD NFR-06 for the benchmark.

### Example diagnostic checks

| Observations in the same time window | Expected interpretation |
| --- | --- |
| Gateway and multiple external targets degrade together | Suspected local issue. Show the correlated change. |
| Gateway stays healthy while multiple external targets degrade | Suspected upstream issue. The measurements alone cannot establish ISP fault. |
| Only one external target degrades | Suspected destination or route-specific issue. |
| Gateway ignores probes while external targets remain healthy | Flag limited gateway visibility. Avoid declaring an outage. |
| Agent stops reporting | Show stale data. Missing observations do not establish packet loss. |

## Implementation handoff

1. **Prove the data path first.** Collect a real sample, persist it in SQLite, retrieve it over the local API and display it in the browser.
2. **Verify failure behavior.** Test slow targets, queue overflow, replayed batches, insufficient baselines and incident recovery with deterministic fixtures.
3. **Review before merging.** Run lint, formatting, type checks, backend and frontend tests, a production build and a Playwright smoke test. Inspect migrations and any change to the API contract.
4. **Verify demo isolation.** Run the demo locally with synthetic data and confirm it cannot accept measurements or initiate probes.

**Setup decisions still open.** Select compatible package versions and commit lockfiles during scaffolding. Confirm the host probe method, buffer capacity and incident thresholds with local measurements. Record changes to the stack and their rationale in the repository.
