# NetPulse Local API v1

**Design contract** · HTTP REST · `http://127.0.0.1:8765/api/v1` by default. The port is configurable. Paths below are relative to this prefix. See [Architecture](ARCHITECTURE.md) for lifecycle and [PRD](PRD.md) for calculations.

## Shared contract

- Serve the dashboard and API on the same loopback origin. Issue a fresh random per-launch token through the local, non-cacheable HTML shell. Hold it in page memory. Require `X-NetPulse-Session` on API calls. Validate Host, reject foreign origins and require the exact Origin on browser writes. Never log tokens or put them in URLs. This protects browser interactions and does not authenticate other software running under the same local account.
- After 401, reload the trusted shell once for read access. Preserve pending edits for review. Never automatically replay a mutation. Disable live routes and desktop actions in demo mode.
- Send JSON with camelCase fields and query parameters. Python and SQLite use snake_case. Use shared Pydantic aliases. Reject unknown write fields. PATCH updates supplied properties atomically. Omission retains the previous value. Accept null only where explicitly permitted.
- IDs are positive integers except opaque strings for sample IDs, cursors and backup IDs. Times are integer UTC epoch milliseconds. Ranges are half-open [start, end). Percentages are 0–100. Durations are milliseconds. Measurement values retain precision. Unavailable numbers are null. No fabricated zeros.
- Unless specified, success is 200 with a resource, named result or collection. No universal success wrapper. A 204 has no body. Use `application/problem+json` for errors. The 20 operations below are the baseline for generated OpenAPI and TypeScript contract tests.

## Operations

| Method | Path | Inputs | Result |
| --- | --- | --- | --- |
| GET | /dashboard | targetId, range selector, optional cursor | Snapshot and incremental samples |
| GET | /metrics/history | repeated targetId, metric, range selector, maxPoints | Series with bucket metadata |
| GET | /metrics/statistics | targetId and range selector | Statistics |
| GET | /health | None | Health |
| GET | /targets | includeRetired boolean, default false | `{items: Target[]}` |
| POST | /targets | Target fields except id, retiredAt | 201 Target with Location |
| GET | /targets/{id} | Target ID | Target including retired entries |
| PATCH | /targets/{id} | Mutable target fields | Updated Target. Address replacement returns the successor ID. |
| DELETE | /targets/{id} | Target ID | 204 soft retirement. Preserve history. |
| GET | /incidents | Filters, limit and optional cursor | Incident page |
| GET | /incidents/{id} | Incident ID | Incident with evidence |
| GET | /settings | None | Settings with effective defaults |
| PATCH | /settings | Partial settings groups and optional confirmRetentionReduction | Effective Settings with restartRequired |
| POST | /settings/reset | `{"confirm":true}` | Defaults for preferences. Preserve targets and history. Confirm shorter retention separately. |
| POST | /monitoring/pause | Empty body | Health. Idempotent. |
| POST | /monitoring/resume | Empty body | Health. Idempotent. |
| GET | /backups | None | `{items: Backup[]}`, newest first |
| POST | /backups/{id}/restore | `{"confirm":true}` | `{restoredAt, restartRequired}` after validation |
| GET | /diagnostics | None | Diagnostics |
| POST | /diagnostics/export | Empty body | Sanitized JSON Lines attachment, `application/x-ndjson` |

## Snapshot and history

A range selector is either `range=5m|15m|1h|6h|24h|7d|30d|90d` (default 15m) or both `start` and `end`. Reject mixed selectors, reversed bounds and unbounded requests. Report actual available coverage. Historical inspection remains anchored during live polling.

**Example** — `GET /dashboard?targetId=1&range=15m&cursor=run7-18`

```json
{
  "targetId": 1,
  "generatedAt": 1800000002000,
  "monitoringStatus": "active",
  "networkStatus": "healthy",
  "lastMeasurementAt": 1800000001000,
  "metrics": {"latencyMs": 25.12, "jitterMs": 1.102, "packetLossPct": 0.6666666666666666, "availabilityPct": 99.33333333333333, "coveragePct": 100},
  "statistics": {"minLatencyMs": 18.42, "maxLatencyMs": 182.34, "avgLatencyMs": 26.89, "successfulProbes": 894, "timeouts": 6},
  "measurements": [
    {"sampleId":"s19","measuredAt":1800000000000,"latencyMs":24.91,"outcome":"success"},
    {"sampleId":"s20","measuredAt":1800000001000,"latencyMs":25.12,"outcome":"success"}
  ],
  "activeIncidentCount": 0,
  "nextCursor": "run7-20",
  "gap": false
}
```

Initial read returns the same keys, an empty measurements array and a cursor. Seed charts separately through history, then merge by sample ID or bucket boundary. Scope the cursor to the run and target. Reset on target or range change. Every two seconds while visible, request samples after the last applied cursor. A valid quiet poll returns an empty array. Expired or previous-run cursors return a current snapshot with gap true and a fresh cursor. Refill persisted gaps separately. Malformed cursors return 400. Bound retries, suspend hidden tabs and avoid overlapping requests.

Outcomes are success, timeout, unreachable, probeError and permissionError. Only success has numeric latency. Count skipped slots as gaps. A dashboard without any enabled target may omit targetId and receive null targetId, readings and cursor with empty measurements. Health has monitoringStatus (active, paused, stale or stopped), networkStatus (healthy, degraded, outage or unknown), storageStatus (ready, retrying or recovery) and nullable lastMeasurementAt.

**History** accepts one to ten target IDs and metric latency, jitter, packetLoss or availability. Use a maxPoints integer per target between 100 and 2,000, default 1,000. Select resolution from plot width, time span and stored tiers. Refetch after zoom. Return the metric, requested and effective times, and a series per target. Each bucket has a time span, valid sample count, coverage and gap indicator. Values use ms or percent according to metric. For latency retain real extrema. For derived metrics report null extrema if unavailable. Never interpolate gaps.

```json
{
  "metric":"latency","start":1800000000000,"end":1800000060000,
  "effectiveStart":1800000000000,"effectiveEnd":1800000060000,
  "series":[{"targetId":1,"points":[
    {"bucketStart":1800000000000,"resolutionMs":60000,"source":"minute","min":18.4,"value":26.8,"max":182.3,"sampleCount":60,"coveragePct":100,"hasGap":false}
  ]}]
}
```

Source is raw, minute, hour or mixed. Value is the metric calculated over the bucket using sufficient counts and sums. Statistics are independent of maxPoints. Return targetId, effectiveStart, effectiveEnd, minLatencyMs, avgLatencyMs, maxLatencyMs, p50Ms, p95Ms, p99Ms, jitterMs, packetLossPct, availabilityPct, coveragePct, successfulProbes, timeouts, skippedCount and percentilesAvailable. Exact percentiles require a raw-only range with successful samples.

## Targets and settings

A Target has id, name, address, role (gateway, modem, external or custom), enabled, nullable intervalMs and timeoutMs overrides, and nullable retiredAt. Require a nonblank name, valid host or IP and role on create. Default enabled to true. Null overrides inherit global settings. Reject duplicate active destinations. Preserve target identity in historical evidence.

| Field | Minimum | Default | Maximum |
| --- | ---: | ---: | ---: |
| intervalMs | 500 | 1000 | 60000 |
| timeoutMs | 100 | 1000 | 10000 |
| Active targets while monitoring | 1 | 3 | 10 |
| rawDays | 1 | 7 | 30 |
| minuteDays | 2 | 30 | 90 |
| hourlyDays | 3 | 90 | 365 |
| incidentDays | 7 | 365 | 730 |
| cooldownMinutes | 1 | 5 | 60 |
| maxPoints | 100 | 1000 | 2000 |
| limit | 1 | 25 | 100 |

Require rawDays < minuteDays < hourlyDays. Incident evidence has an independent lifetime. Confirm shorter retention before saving. A longer timeout than interval is valid. Warn that an unfinished probe causes the next slot to be skipped. Pause before disabling the last target.

**Settings response** — patch nested subsets. restartRequired and databaseLocationLabel are read-only. The folder picker supplies an opaque local selection ID as databaseLocationId. Validate and apply port or folder changes on restart. Keep filesystem paths out of browser errors.

```json
{
  "monitoring":{"intervalMs":1000,"timeoutMs":1000,"startOnLaunch":true},
  "detection":{"latencyDeltaMs":30,"jitterDeltaMs":10,"multiplier":2,"lossPct":10,"windowMs":10000,"recoveryChecks":2},
  "storage":{"rawDays":7,"minuteDays":30,"hourlyDays":90,"incidentDays":365},
  "notifications":{"enabled":true,"outage":true,"recovery":true,"monitorFailure":true,"loss":false,"latency":false,"jitter":false,"sound":false,"cooldownMinutes":5},
  "application":{"port":8765,"databaseLocationLabel":"Default","logLevel":"INFO","debugMinutes":15,"launchAtStartup":false},
  "restartRequired":[]
}
```

Validate positive durations and thresholds, a multiplier above one, bounded percentages and integer counts. Reject impossible combinations before applying changes. The temporary debug period of 15 minutes is a suggested default. Desktop folder selection and folder opening use native controls. The hosted demonstration has no live settings or native actions.

## Incident history

Optional filters are severity, classification, targetId, start and end. Sort by startedAt DESC, id DESC. Use a separate opaque cursor scoped to the filters and ordered pair. Fetch limit plus one, return at most limit and issue a cursor after the final returned item only when more remain. Reset when filters change. Never inject new rows above a reader.

```json
{
  "items":[{"id":42,"classification":"upstreamDegradation","severity":"warning","startedAt":1800000000000,"resolvedAt":1800000054000,"durationMs":54000,"summary":"Two external targets slowed while the gateway stayed stable."}],
  "pagination":{"hasMore":false,"nextCursor":null}
}
```

Severity is warning or critical. Classification values include localDegradation, upstreamDegradation, destinationDegradation, gatewayVisibility, externalOutage and insufficientEvidence. Active incidents have null resolvedAt and elapsed durationMs. The detail response adds nextCheck, evidenceAvailable and a targets array with targetId, name, affected, baselineLatencyMs, peakLatencyMs, avgLatencyMs, jitterMs, packetLossPct and coveragePct. Preserve unaffected comparisons after raw history expires.

## Diagnostics and errors

Backup has id, createdAt and schemaVersion. Restore only a validated local backup identified by ID, never a client-supplied path. Diagnostics has version, uptimeMs, databaseBytes, estimatedStorageBytes, droppedMeasurements, skippedProbes, logLevel and nullable debugUntil. The [export policy](ARCHITECTURE.md#8-logging-and-sanitized-export) applies to every line. No raw file download.

Use RFC 9457 Problem Details with a stable code and optional field errors. Never embed request secrets, input payloads, internal paths or exception text.

```json
{
  "type":"urn:netpulse:error:validation",
  "title":"Invalid monitoring configuration",
  "status":422,
  "detail":"Choose an interval from 500 to 60000 milliseconds.",
  "instance":"/api/v1/settings",
  "code":"INVALID_MONITORING_INTERVAL",
  "errors":[{"field":"monitoring.intervalMs","message":"Minimum is 500 ms."}]
}
```

| Status | Example code | Client behavior |
| --- | --- | --- |
| 400 | INVALID_CURSOR | Reset invalid pagination after notifying the user. |
| 401 | SESSION_REQUIRED | Reinitialize the local session once. |
| 403 | ORIGIN_DENIED | Stop and show the connection warning. |
| 404 | RESOURCE_NOT_FOUND | Refresh the affected listing. |
| 409 | DUPLICATE_TARGET | Preserve edits and identify the conflict. |
| 422 | INVALID_MONITORING_INTERVAL | Highlight fields using the errors array. |
| 500 | INTERNAL_ERROR | Show a generic failure and log a safe event. |
| 503 | STORAGE_UNAVAILABLE | Preserve stale data. Back off on reads. |
