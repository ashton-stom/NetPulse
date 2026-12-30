# NetPulse Architecture

**Windows desktop utility · Local-only deployment · Design specification**

NetPulse measures network performance while the browser is closed. One Python application worker owns monitoring, analysis, local storage and the loopback API. The browser reads live snapshots and requests historical data when needed. The system tray controls the same worker.

See the [requirements](PRD.md), [technical stack](TECH_STACK.md) and [design system](DESIGN_SYSTEM.md). The defaults below describe intended behavior. Validate resource targets on the packaged build.

## 1. Component boundaries

```mermaid
flowchart TD
    Scheduler --> Probes --> Collector
    Collector --> Buffer[Rolling buffer]
    Collector --> Queue[Pending measurements]
    Buffer --> Analysis[Incident analysis]
    Analysis --> Events[Incident events]
    Events --> Notifications
    Events --> Writer[SQLite writer]
    Queue --> Writer
    Writer --> DB[(SQLite)]
    DB --> History[Historical queries]
    History --> API[Local API]
    Buffer --> API
    API --> Dashboard
```

The collector gives the same immutable sample to both consumers. Analysis never removes samples from the persistence queue. Database contention must leave the scheduler, tray and live metrics responsive.

| Repository location | Responsibility |
| --- | --- |
| `backend/app/main.py` and `core/` | Application lifecycle, configuration, logging, instance ownership and shutdown |
| `backend/app/monitoring/` | Target scheduling, asynchronous ICMP probes, sample normalization and distribution |
| `backend/app/analysis/` | Statistical functions, baseline windows, detection and evidence-based classification |
| `backend/app/database/` and `backend/migrations/` | Models, queries, serialized writes, transactions and Alembic migrations |
| `backend/app/services/` | Metrics, incidents, retention, settings, selective backups and sanitized export |
| `backend/app/api/` | Versioned routes and Pydantic request and response schemas |
| `backend/app/desktop/` | Windows tray, notifications, startup integration and native file or folder dialogs |
| `frontend/src/` | React pages, shared components, feature views, API client, types, styles and assets |
| `backend/tests/`, `frontend/tests/`, `.github/workflows/` | Unit, integration, browser and packaging checks |

Keep the modules in one deployable application. Run blocking SQLite, file and native UI operations outside the asynchronous probe loop. Dispatch tray actions through the same services used by HTTP handlers.

## 2. Startup and shutdown

1. Launch the portable PyInstaller build. Keep user data outside the executable and extraction directory. A second launch asks the current instance to open the dashboard and then exits.
2. Load bootstrap settings, open SQLite, apply migrations and recover interrupted sessions. Restore only recent persisted observations from eligible targets. Exclude stale history from the rolling baseline.
3. Bind the UI and API to `127.0.0.1`, initialize the NP tray icon and start monitoring if enabled. On first launch detect the gateway, add Cloudflare and Google DNS, and open the browser. If detection fails, prompt for the gateway in Settings. Leave the modem optional.
4. Subsequent launches start in the tray. Windows startup is opt-in. Double-click opens the dashboard. The menu provides status, dashboard, Settings, pause or resume, and Exit NetPulse.
5. Closing the browser leaves collection running. Pause closes the active monitoring interval. Resume starts a fresh interval. Treat sleep or a crash as a gap. On wake, reset stale baselines and avoid issuing catch-up probes.
6. On exit stop scheduling, finish or cancel outstanding probes, attempt a bounded flush, close the session and release database, tray and instance resources. Record any unflushed count when possible.

## 3. Timing and data flow

| Operation | Default | Behavior |
| --- | --- | --- |
| Probe | 1,000 ms interval and timeout | Warn when timeout exceeds interval. Use monotonic scheduling and elapsed time. If a probe is still outstanding, skip that slot, increment the skipped count and continue on the original schedule. Record missed slots separately from network timeouts. |
| Rolling history | 310 seconds per target | Bound by time and count. Size for the longer of five minutes or 60 scheduled intervals plus the evaluation window. Recompute limits when intervals change. |
| Dashboard | 2 seconds while visible | One combined HTTP snapshot with incremental samples. Serve the hot path from memory. |
| Incident evaluation | Every 5 seconds | Evaluate the trailing 10 seconds against the preceding baseline window using the [PRD rules](PRD.md#5-incident-behavior). |
| Database flush | Every 5 seconds | Batch approximately 25 samples at five 1 Hz targets. Use a single writer and short transactions. |
| Session heartbeat | Every 30 seconds | Persist the last confirmed monitoring activity for interruption recovery. |

Start with a 3,000-sample pending queue, roughly ten minutes at the reference workload. Drop the oldest pending measurement on overflow and count the loss. Keep settings and incident state out of this eviction path. Expose failed saves explicitly and reconcile active incidents after storage recovers.

Use UTC epoch milliseconds for stored times, integer milliseconds for configured intervals and SQLite REAL milliseconds for measured latency and jitter. Keep available precision through analysis. Failed probes have NULL latency. Count successful replies and actual timeouts in the loss denominator. Surface unreachable responses and local errors separately.

## 4. Storage model

Default root is `%LOCALAPPDATA%\\NetPulse`. Use `data/netpulse.db`, `config/config.toml`, `logs/netpulse.log` and `backups/`. Enable foreign keys, WAL journaling and NORMAL synchronization. A sudden power loss can lose recent transactions. Include journal files in storage measurements.

| Table | Key and important fields |
| --- | --- |
| targets | Integer ID, name, address, role, enabled, interval and timeout overrides, created and retired times |
| monitoring_sessions | Integer ID, start, end, heartbeat, termination reason and effective target schedule snapshot |
| measurements | Stable sample ID, target and session foreign keys, measured time, nullable latency_ms and outcome code |
| incidents | ID, classification, severity, start, nullable resolution, summary and structured evidence |
| incident_targets | Composite incident and target key, target identity at event time, baseline, peak, mean, jitter, loss and supporting counts |
| measurement_rollups | Unique target, UTC bucket start and resolution. Store mergeable statistics and boundary observations. |
| settings | Setting key, validated JSON value and updated time |

Assign sample identity before enqueueing and enforce uniqueness on retry. Index measurements by target and time, time alone for cleanup, and incidents by start time. Count distinct scheduled observations once. Keep retired targets for history. Start a new schedule interval when settings change so historical coverage uses the original sampling rate. Treat a destination address change as a new target identity.

### Historical aggregation

| Age by default | Available evidence |
| --- | --- |
| Through 7 days | Raw probes |
| Over 7 through 30 days | One-minute summaries |
| Over 30 through 90 days | One-hour summaries |
| Over 90 through 365 days | Incident summaries and per-target evidence only |

Compact complete UTC buckets in bounded batches. Upsert the destination and remove its exact source records in one transaction. Resume after interruption and avoid double counting at tier boundaries. Keep partial boundary buckets at finer resolution until complete. Label the effective range when requested edges fall inside a coarse bucket.

Store scheduled, successful, timeout and error counts, latency minimum, maximum and sum, plus jitter difference sum and eligible pair count. Keep first and last slot times, outcomes, latency and continuity information. Add a boundary difference exactly once only for consecutive successful slots in a continuous session. Weight means by sample count. Never average averages or infer exact percentiles from rollups. For mixed ranges mark exact percentiles unavailable and offer a raw-only range.

## 5. Configuration and access

All normal settings are editable in the local interface. Validate changes before applying them. Use atomic replacement for TOML. Keep invalid originals for recovery and support restoring defaults.

| Location | Settings |
| --- | --- |
| Bootstrap TOML | Port, database location and log level. Port and database moves require restart. Verify the destination before switching and preserve the original on failure. |
| SQLite | Monitoring enablement, intervals, targets, detection thresholds, retention cutoffs, notification rules and startup preferences |
| Browser local storage | Sidebar state and selected range |

Apply monitoring changes live. Confirm shorter retention before cleanup. Validate strictly ordered raw, minute and hourly cutoffs. Show database usage, estimated storage, application version, uptime and dropped samples. Use native dialogs for local path selection.

Serve the compiled UI and API from one loopback origin. Check Host and browser Origin against the configured local address. Initialize the per-launch token through the same-origin dashboard shell. Require it on all application API requests and native actions initiated by the browser. Keep it out of URLs, logs and backups. Reject untrusted origins, validate destinations and avoid shell commands built from user input. Disable production API exploration endpoints. The isolated demo cannot change settings, probe targets or invoke desktop actions. Hosting remains deferred.

## 6. REST contract

The [API contract](API.md) defines the request fields, limits, error format and response bodies. All paths are relative to `/api/v1`. Use JSON except for downloaded files. Validate time ranges, IDs and configuration. Return actionable error codes without private data. Never mutate through GET.

| Method and path | Contract |
| --- | --- |
| GET /dashboard | Accept target, range and optional cursor. Return snapshot, freshness, coverage, new samples, next cursor and any gap indication. |
| GET /metrics/history | Query targets, metric and time bounds. Return points, effective resolution and gaps. |
| GET /metrics/statistics | Return available statistics, units, sample counts and precision limitations. |
| GET /targets, POST /targets | List targets or create a validated target. |
| GET /targets/{id}, PATCH /targets/{id}, DELETE /targets/{id} | Read, update or retire a target while preserving history. |
| GET /incidents, GET /incidents/{id} | Return filtered, paginated history or one incident with evidence. |
| GET /settings, PATCH /settings | Read effective settings or validate and apply changes. Report restart requirements. |
| POST /monitoring/pause, POST /monitoring/resume | Apply the desired state idempotently. |
| GET /health | Report application, monitor and storage status independently. |
| POST /settings/reset | Confirm and restore operational defaults. |
| GET /backups, POST /backups/{id}/restore | List valid snapshots and restore a confirmed selection. |
| GET /diagnostics | Read local diagnostics and storage counters. |
| POST /diagnostics/export | Generate a sanitized local download on explicit request. |

Use a per-run sequence cursor for measurements. For incidents use a separate descending (started_at, id) cursor bound to filters. Advance it only after applying the response. Pause hidden-tab polling, refresh immediately on return and never overlap requests. Retry with bounded backoff. When a cursor expires or the process restarts, obtain a fresh snapshot, fetch missing persisted history on demand and deduplicate by sample ID. Preserve genuine gaps, filters and zoom. Seed longer ranges separately and merge new samples into the cached history.

## 7. Recovery and notifications

| Event | Response |
| --- | --- |
| Locked database or full disk | Keep bounded in-memory monitoring active. Retry after 1, 2, 4, 8, 16 then 30 seconds. Show persistence status and drops. |
| Corrupt database | Stop writes, preserve the damaged files and offer validated restore through recovery mode. Never silently replace user history. |
| API or monitoring failure | Distinguish connectivity to the application from target reachability. Retain timestamped stale readings. |
| Notification failure | Log a rate-limited error and continue monitoring. |

After successful configuration changes and incident resolution, atomically write a versioned JSON backup. Retain three validated snapshots of application settings, targets, thresholds, backend preferences, incidents and their evidence. Exclude raw samples, rollups, logs, credentials and session secrets. Validate schema, ranges and references before rotation and again before restore. Require confirmation and explain the missing history. These backups share the local disk and cannot recover a failed drive.

Enable outage, recovery and monitor-failure notifications by default. Leave severe loss, latency, jitter and sound off. Support a global switch, per-category settings and a five-minute default cooldown. Deduplicate ongoing incidents, notify recovery only for previously notified incidents and respect Windows notification preferences. Activation opens the relevant incident or monitoring status.

## 8. Logging and sanitized export

Write UTC JSON Lines locally. Default to INFO for lifecycle and settings changes. Use WARNING for interruptions and retries, ERROR for notification or persistence failures and CRITICAL for unrecoverable failures. Temporary DEBUG automatically expires. Limit the active file to 5 MB with three rotated files. Rate-limit repeated errors. Omit routine successes, credentials, tokens and full request bodies.

**Export is a separate operation from backup.** On request, build a fresh JSON Lines file from validated event records. Allow only UTC timestamp, level, known component, stable event code, approved numeric counters and a fixed description selected by event code. Never copy free text, raw exceptions, hostnames, addresses, usernames, paths, configuration, system inventories or database contents. Skip malformed or unknown records, report the skipped count and let the user choose where to save. Never transmit the file automatically.

**Release checks.** Test rotation, debug expiry and export with planted secrets in nested fields, messages, malformed lines and stack traces. Verify no planted identifiers appear in the output and approved event codes remain useful. Exercise backup restoration, database interruption, sleep and wake, single-instance launch, cursor recovery and the [resource checks](PRD.md#6-quality-and-release-checks) on Windows.
