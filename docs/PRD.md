# NetPulse product requirements

**Version 1.4 · December 30, 2026 · Intermediate MVP**

NetPulse is a self-hosted network monitor that helps answer three questions after a connection problem. **When did it happen? Which destinations were affected? What does the evidence suggest?**

## 1. Product goal

A brief latency spike can interrupt a game or call and disappear before anyone opens a router dashboard. A later speed test cannot reconstruct the event. NetPulse continuously compares local and external destinations so a user can revisit the same few seconds across all monitored targets.

**The defining experience** is opening an incident, seeing two external destinations spike while the gateway stayed steady, and understanding why NetPulse suspects an upstream issue. The same view must make uncertainty visible when the measurements are incomplete.

### Scope and working assumptions

The intermediate MVP includes historical measurements, rolling baselines, multi-target correlation, incident explanations and a public synthetic demo.

| Decision | Working assumption for this draft |
| --- | --- |
| Installation | Run a single native Python application with embedded SQLite. Open the dashboard on localhost. No container runtime, separate database server or hosted service is required. |
| Demo hosting | Decide where and how to publish the synthetic demo at the end of development. Verify the demo locally in the meantime. |
| Reporting | Every incident has a readable evidence summary. CSV and a printable ISP report are stretch goals. |
| Bandwidth | Defer automated upload and download tests. Latency and packet loss cannot establish available bandwidth. |
| Configuration | Provide graphical settings for all normal operations. See the [architecture](ARCHITECTURE.md) for persistence and recovery. |
| Visual design | Follow the [design system](DESIGN_SYSTEM.md) for the snapshot, responsive navigation, brand, interaction and state treatments. |

## 2. Core user stories

| ID | User story | Success condition |
| --- | --- | --- |
| US-01 | During a lag spike, I want to see whether the problem affects my gateway as well as the internet. | I can compare current results for all targets and see when they were measured. |
| US-02 | After the connection recovers, I want to investigate the interruption. | I can select an incident and see measurements before, during and after it. |
| US-03 | Before contacting support, I want to explain what happened. | I can identify the time, duration, affected destinations, baseline and observed change without interpreting raw logs. |
| US-04 | When monitoring stops, I want to know which periods have no evidence. | I can distinguish a missing observation from a probe that timed out. |
| US-05 | I want to evaluate NetPulse before installing it. | I can inspect a simulated incident in a public browser session without signing in. |

## 3. Required behavior

All requirements in this section are release criteria. Numeric defaults in sections 3–5 are proposed starting values for validation, not measured performance claims.

### Monitoring and delivery

| ID | Requirement | Acceptance check |
| --- | --- | --- |
| FR-01 | Configure named targets, roles, probe interval and timeout. Start with a gateway and two independent external references. Support an optional responsive modem and custom destination. | An invalid interval or duplicate target ID produces an actionable configuration error. A valid configuration works without a modem. |
| FR-02 | Schedule probes independently at a default one-second interval. Record UTC measurement time, target, unique sample ID, outcome and round-trip latency when available. | A slow target cannot delay healthy targets. In a simulated 60-second run at 1 Hz, each healthy target records 60 scheduled results. |
| FR-03 | Continue probing during transient SQLite write failures. Buffer samples in memory with original IDs and timestamps. Count dropped observations. | Block writes for 60 seconds with five targets at 1 Hz. With capacity for 300 results, all 300 appear exactly once after recovery and replay. Repeat with a smaller queue and verify the drop count. |
| FR-04 | Show agent freshness separately from network health. Distinguish successful replies, timeouts, local probe errors and missing data. | An agent that stops reporting becomes stale after 15 seconds without expected measurements at the default cadence. A disconnected dashboard shows a backend connection error. Neither condition alone generates a network outage. |

### Dashboard and history

| ID | Requirement | Acceptance check |
| --- | --- | --- |
| FR-05 | Show health, monitor freshness and the last update above a 2 × 2 snapshot. Use one target selector for all four cards. Refresh live data every two seconds while visible without overlapping requests. | Switching targets updates every card and trend together. Label current latency, trailing 10-second jitter, selected-range loss and observed availability. Show a timeout explicitly and timestamp any previous result. |
| FR-06 | Offer 5 min, 15 min (default), 1 h, 6 h, 24 h, 7 days, 30 days, 90 days and custom ranges. Align trends and detail charts on the same time axis. | Switching ranges updates trends and range statistics. A one-second spike remains discoverable in a 24-hour view. Gaps stay visible. Fixed-window readings retain explicit labels. |
| FR-07 | Show minimum, mean and maximum latency, jitter, loss, availability and observation coverage for each selected target and period. | Results match section 4. Show exact P50, P95 and P99 latency for raw-only periods. Label unavailable percentiles for coarser history. Empty or insufficient samples display an explanation instead of a misleading zero. |
| FR-08 | List active and resolved incidents, newest first. Open an incident to view its timeline, duration, classification, evidence and suggested next check. | Selecting a resolved incident opens its time range with surrounding context. Returning to the list preserves the selected filters. Historical inspection stays in place during live refreshes. |

### Diagnosis and demonstration

| ID | Requirement | Acceptance check |
| --- | --- | --- |
| FR-09 | Compare recent measurements with each target's rolling baseline. Detect sustained elevated latency, jitter, loss and periods with no replies. | The reference scenarios in section 5 produce the expected results. A single spike remains visible on the graph without creating a sustained incident. |
| FR-10 | Correlate overlapping symptoms across targets. Explain the likely location, affected and unaffected targets, observed values, baseline and uncertainties. | The explanation identifies the evidence behind the finding. A missing gateway or a single failing destination cannot establish an ISP fault. |
| FR-11 | Track each incident from onset through recovery. Update an active incident while its symptoms persist. | Repeated evaluations and duplicate batches produce one incident. Recovery closes it. A later independent recurrence gets a new ID. |
| FR-12 | Provide a read-only demo with clearly labeled synthetic data, normal operation and a resolved upstream incident. | In a local preview, a visitor can explore graphs and incident evidence without login. The demo cannot access private data, accept measurements or initiate probes. Public hosting is a separate release decision. |

### Dashboard interactions

| ID | Requirement | Acceptance check |
| --- | --- | --- |
| FR-13 | Show Latency, Jitter, Packet Loss and Availability first. Keep detailed charts, target comparisons and recent incidents below the cards. | At 1920 × 1080 all four cards fit above the fold. Scrolling and activating a card reach the same metric detail. Returning to the snapshot preserves the target and range. |
| FR-14 | Support chart expansion, synchronized inspection, zoom, series selection and incident markers. | Isolate one target, zoom into an incident and open its evidence. Escape closes the expanded view and restores focus. The original filters survive. A keyboard user can inspect the same evidence. |
| FR-15 | Provide Dashboard, Analytics, Incidents and editable local Settings with a collapsible, pinnable sidebar. | A saved sidebar choice survives reload on desktop. At 390 px the drawer opens over the page and closes without losing the current selection. |
| FR-16 | Distinguish loading, warm-up, empty results, stale measurements, service failure and measured outages. | Simulate each state. The UI follows the design system, retries a failed connection and returns to fresh readings on recovery. Monitoring failures never create a false outage. |

### Desktop operation and recovery

| ID | Requirement | Acceptance check |
| --- | --- | --- |
| FR-17 | Run a standalone Windows executable with tray controls and opt-in startup. | First launch opens the dashboard. A second launch reuses the worker. Tray pause, resume, Settings and Exit work with the browser closed. Sleep and pause do not generate false outages. |
| FR-18 | Configure targets, timings, detection, retention, logging and startup through Settings. | Valid monitoring edits apply live. Reject invalid combinations. Confirm retention reductions. Flag port and database location changes for restart. Retiring a target preserves history. |
| FR-19 | Receive one snapshot and all available new readings per visible poll. | A one-second spike between polls survives in the chart. After a disconnect or tab switch recover available history once without disturbing zoom. |
| FR-20 | Retain raw measurements for 7 days, minute summaries through day 30, hourly summaries through day 90 and incident evidence through day 365 by default. | Compare weighted statistics and jitter across tier boundaries with raw fixtures. Restart during compaction without duplicating or losing data. Label resolution and expired detail. |
| FR-21 | Offer configurable Windows alerts with a global toggle and cooldown. | Respect quiet settings, suppress duplicates and notify recovery only for previously notified incidents. Verify clicking an incident notification opens its evidence. |
| FR-22 | Keep the three most recent valid selective backups. | Change settings and resolve incidents. Verify confirmed restoration of settings, targets and evidence. Reject corrupt backups, preserve damaged originals and explain that raw history and aggregates are excluded. |
| FR-23 | Provide local diagnostics, temporary debug logging and sanitized log export. | Check rotation, debug expiry and redaction with planted identifiers and secrets. Export only approved log fields into a user-selected file. Exclude configuration, system inventories and database contents. No automatic upload. |

### API and scheduling acceptance

| ID | Requirement | Acceptance check |
| --- | --- | --- |
| FR-24 | Allow 500–60,000 ms intervals and 100–10,000 ms timeouts. Warn when timeout exceeds interval. | With a 500 ms interval, hold a probe for 750 ms. The second slot is skipped and the third runs normally. One skip reduces coverage without increasing loss. Other targets continue. |
| FR-25 | Limit chart responses by available width. | Request 350 and 1,200 points per target for the same week. Both preserve extrema and indicate missing slots. Zoom refetches finer data where available. Summary values agree across widths. |
| FR-26 | Page incidents with a cursor and expandable rows. | Load 25 records, expand one and insert a newer incident. Loading more keeps the row, filters and scroll position, avoids duplicates and offers a refresh indicator. |
| FR-27 | Initialize the local browser session automatically. Use resource-specific JSON and consistent problem responses. | A fresh app launch invalidates old tokens. Check trusted and untrusted origin handling, field errors and missing-session recovery. Never replay a mutation automatically. |

## 4. Measurement definitions

Compute metrics per target over the selected time range. Store UTC timestamps and display local time with the time zone identified. Use the original measurement time when delayed samples arrive.

| Metric | Calculation |
| --- | --- |
| Latency | Round-trip time in milliseconds for successful probes only. Calculate continuous percentiles by linear interpolation between ordered values. |
| Jitter | Mean absolute difference between consecutive successful round trips. Break the sequence at a timeout, error or missing interval. Show unavailable when there are no eligible pairs. |
| Probe loss | Timeouts divided by successful replies plus timeouts. Exclude local errors and missing observations. Show unavailable when no probes have a valid outcome. |
| Observation coverage | Successful replies plus timeouts divided by scheduled probes during the target's configured monitoring period. Exclude periods before the target was configured and while intentionally paused. Count skipped overlaps as missed coverage only. |
| Observed availability | Share of valid probe outcomes that returned a reply. Show coverage alongside it and label it as target reachability. |

**Acceptance fixture.** Six scheduled probes yield 10 ms, 14 ms, timeout, 20 ms, 26 ms and one missing observation. The dashboard should show 20% loss, 83.3% coverage, 80% observed availability, 5 ms jitter and 17.5 ms mean latency. P50 is 17 ms, P95 is 25.1 ms and P99 is 25.82 ms. If all six observations are missing, coverage is 0% and latency, jitter, loss and availability are unavailable.

## 5. Incident behavior

### Proposed detection defaults

Use these defaults for deterministic tests. Validate them against local measurements before treating them as release settings.

- Evaluate a trailing 10-second window every five seconds. Require at least 80% observation coverage for a target to contribute to classification.
- At the default sampling interval use the preceding five minutes of measurements as the reference, excluding the current window. Require 60 successful probes before using relative latency or jitter thresholds. Show a warm-up state until then. At slower intervals extend the reference period to at least 60 scheduled intervals and size the bounded buffer accordingly. If a window has no eligible samples or jitter pairs, mark that metric unavailable.
- Flag high latency when the current median exceeds both twice the baseline median and the baseline median plus 30 ms. Flag jitter when it exceeds both twice baseline jitter and baseline jitter plus 10 ms.
- Flag loss at 10% or higher. Treat all valid probes timing out as no replies. Apply these rules only to targets that have previously responded. A target that has never replied remains unverified.
- Open an incident after two consecutive qualifying evaluations. Record the first qualifying window as the onset estimate. Preserve the pre-incident baseline until recovery. Resolve after two consecutive healthy evaluations. Missing evidence leaves recovery unconfirmed.

### Reference scenarios

Assume previously responsive targets and sufficient observations unless stated otherwise. Compare the same time windows across all targets.

| Scenario | Expected finding | Suggested next check |
| --- | --- | --- |
| Gateway remains at 1 ms. External A rises from 20 to 180 ms and B from 25 to 190 ms. | Suspected upstream degradation. Show the stable gateway and both increases. | Check modem status and whether the pattern recurs. |
| Gateway and both external targets degrade together. | Suspected local network degradation. A shared cause remains possible. | Compare a wired connection with Wi-Fi. |
| Only external A degrades. | Suspected destination or route-specific issue. | Compare another destination or service. |
| Gateway stops replying while both external targets remain healthy. | Limited gateway visibility. Internet access is still observed. | Check whether the gateway responds consistently to probes. |
| Both external targets stop replying while the gateway remains healthy. | Suspected external connectivity outage. | Check modem connectivity and compare another device. |
| Agent stops reporting or too few targets are eligible. | Insufficient evidence. Preserve any confirmed symptoms without assigning a cause. | Check the agent, its connection and target configuration. |

## 6. Quality and release checks

| ID | Requirement | How to verify |
| --- | --- | --- |
| NFR-01 | Keep the dashboard usable with a day of data. | Seed 432,000 observations for five targets at 1 Hz. On the documented test machine, target a usable 24-hour view within three seconds across three warm runs. Record timings and preserve visible spikes when aggregating. |
| NFR-02 | Bound local storage and document recovery limits. | Start with seven days of raw data. Verify expired samples are removed and retained incident summaries remain readable. Document that unsent in-memory results can be lost on restart. |
| NFR-03 | Keep private network data local. | Confirm the dashboard and API bind only to loopback, secrets stay out of source control, and demo fixtures contain no real hostnames, addresses from the installation or credentials. |
| NFR-04 | Make critical information accessible. | Verify keyboard navigation, visible focus, readable status labels, text alternatives for charts and usable layouts at 390 px, 1024 px, 1440 px and 1920 × 1080. Check reduced motion, keyboard focus restoration and status labels independent of color. |
| NFR-05 | Make setup reproducible. | From a clean checkout, follow the README to build and launch the portable executable, configure targets through Settings and display a real measurement. Document the tested OS, required probe permissions and how to stop monitoring. |
| NFR-06 | Keep background memory at or below 150 MB under the reference workload. | On Windows, monitor five targets at 1 Hz with the dashboard closed. After a five-minute warm-up, sample the packaged application's combined private working set across its process tree every five seconds for 24 hours. Record peak and trend, including retention cleanup with a pre-seeded database. Flag any sample over 150 MB. |
| NFR-07 | Minimize interference with foreground workloads. | Under the same conditions, target less than 1% average total system CPU attributable to NetPulse. Record disk activity and compare repeated gaming runs with monitoring on and off, including frame times and 1% lows. Report variability. |
| NFR-08 | Keep monitoring independent of dashboard activity. | Hide the tab and verify polling stops. Close the browser, trigger a controlled incident and reopen the dashboard. Confirm collection continued and the incident is visible. |
| NFR-09 | Reproduce development installs from committed lockfiles. | Verify clean installs with uv and npm. Run the relevant [quality gates](QUALITY.md) and record the revision tested. |

## 7. Delivery priorities

**First milestone.** Collect one real measurement, save it in SQLite and retrieve it through the local API for display. Verify that the gateway being measured is the intended home gateway.

**Before release**, run automated checks for metric calculations, detection, recovery, retry deduplication and demo isolation. Exercise the dashboard-to-incident path, tray controls, recovery and sanitized export on the packaged build. Record any unmet acceptance criteria and agree on scope changes before declaring the MVP complete.

**Optional enhancements.** Add CSV export for the selected interval, then a printable incident report with timestamps, baseline comparisons and evidence. Keep exported data local.

**Deferred** — automated speed tests, traceroute analysis, DNS and TCP diagnostics, bufferbloat testing, machine learning, multi-user accounts, graphical installation and a dedicated mobile app.

See [the technical stack](TECH_STACK.md) for technology choices and [API contract](API.md) for implementation details.
