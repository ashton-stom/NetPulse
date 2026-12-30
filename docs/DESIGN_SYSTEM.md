# NetPulse Design System

**Version 1.1 · Dark theme · Snapshot dashboard**

Use this document for visual decisions and the [PRD](PRD.md) for required behavior. Define reusable color and type tokens in Tailwind. Keep chart colors in sync with the same palette.

## Typography

Use **Inter** for interface text and **DM Mono** for measurements, timestamps and IP addresses. Bundle the fonts locally. Use the actual DM Mono Medium face for weight 500.

| Element | Family | Weight | Size |
| --- | --- | ---: | ---: |
| Page heading | Inter | 700 | 28px |
| Section heading | Inter | 700 | 22px |
| Card heading | Inter | 700 | 16px |
| Primary metric | DM Mono | 500 | 32px |
| Secondary metric | DM Mono | 500 | 20px |
| Body and descriptions | Inter | 400 | 14px |
| Buttons | Inter | 600 | 14px |
| Timestamps | DM Mono | 400 | 13px |

- **Headings** use bold Title Case. Capitalize every word, including short words. Examples include “Network Overview,” “Packet Loss” and “Time Of Last Incident.”
- **Descriptions, notifications and buttons** use sentence case. Examples include “Latency increased on two targets.” and “View history.”
- Preserve technical capitalization such as DNS, IPv6, NetPulse and ms. Write the intended casing directly in the text.
- Keep live values aligned with fixed-width digits and space for units. A missing observation must remain distinguishable from zero.

## Interface Colors

| Token | Hex | Use |
| --- | --- | --- |
| background | `#221D28` | Page canvas |
| sidebar | `#2B2431` | Navigation rail and drawer |
| surface | `#382F40` | Cards and chart panels |
| surface-elevated | `#403548` | Popovers and dialogs |
| surface-secondary | `#473A52` | Secondary controls and selection backgrounds |
| surface-hover | `#50435C` | Hovered surfaces |
| border | `#564961` | Decorative separators and grid lines |
| text | `#F6F3F8` | Headings, values and body text |
| text-secondary | `#C5BECF` | Units and supporting labels |
| text-muted | `#B4A9C0` | Lower-priority details on dark surfaces |
| accent | `#92D5FF` | Primary actions, links and active navigation |
| accent-hover | `#ADE0FF` | Hovered primary actions |
| accent-pressed | `#70BDEB` | Pressed primary actions |
| focus | `#C2E8FF` | Visible keyboard focus against a dark surface |
| on-accent | `#2E2634` | Dark label on a filled blue button |

## Status And Chart Colors

| Status | Hex | Chart series | Hex |
| --- | --- | --- | --- |
| Healthy | `#7EE2B8` | External target 1 | `#92D5FF` |
| Warning | `#FFD087` | External target 2 | `#C4AAFF` |
| Critical | `#FF999F` | Gateway | `#D2CED8` |
| Informational | `#92D5FF` | Modem | `#74DCD6` |
| Unknown | `#B4A9C0` | Custom target | `#EEA9DC` |

Keep series colors stable when a target changes status. Use text labels for health, distinguish lines with patterns or markers and show missing samples as gaps. Check contrast on the actual surface, including hover and focus states.

## Branding And Icons

Use the interlocking **NP** monogram with a shared stem. The ice-blue N (`#92D5FF`) meets a lavender P (`#C4AAFF`). Use flat fills on a transparent SVG canvas. Pair it with the white `NetPulse` wordmark in Inter Bold on the expanded sidebar. Use the monogram alone in the collapsed rail, favicon and any tray icon. Check the silhouette at 16 × 16 px.

Use Heroicons Outline from `@heroicons/react` with a 1.75 stroke width. Navigation and metric icons are 20 px. Button and status icons are 16 px. Use secondary text color by default, accent blue for active navigation and primary text color on hover. Give icon-only controls accessible names and tooltips on focus and hover. Hide decorative icons from assistive technology.

## Dashboard Hierarchy

The first screen answers “How is my connection doing?” Keep detailed comparisons below the snapshot.

1. **Network Snapshot** shows network health, monitoring freshness, last update with time zone, target selector and time range. Label synthetic mode clearly.
2. **Four linked cards** form a 2 × 2 grid. Latency and Jitter occupy the first row, Packet Loss and Availability the second. Each card shows its value, units, measurement window, a miniature trend, a supporting statistic and a “View details” cue. Make the entire card one focusable link.
3. **Metric Details** begins below the cards. Provide a separate anchored section for each metric in reading order, followed by target comparisons and recent incidents. Move focus to the chosen heading when navigating by keyboard. The Dashboard link returns to the snapshot.
4. **Expanded charts** isolate one metric with statistics, target comparisons and the selected incident evidence. Keep the time range, visible series and zoom when opening. Provide a close control and Escape. Restore scroll position and focus on return.

Use the 32 px primary metric as the base size. On roomy desktop snapshot cards, allow the larger display treatment from the approved mockup, up to 66 px. Keep the units smaller and prevent clipping at narrow widths.

## Layout And Navigation

Use a 4 px spacing scale. Default page padding is 24 px, card padding 20 px, card gap 16 px, section separation 32 px and label-to-value gap 8 px. Use 8 px vertical and 16 px horizontal button padding. Table rows and navigation items are 44 px high. Reduce gutters on narrow screens before reducing text size.

| Viewport | Sidebar default | Content |
| --- | --- | --- |
| 1280 px and wider | Expanded, 240 px | At 1920 × 1080 show all four cards and the start of Metric Details. |
| 768–1279 px | Collapsed, 64 px | Retain the two-column snapshot and give charts the available width. |
| Below 768 px | Hidden, opened as an overlay | Wrap controls, keep two compact cards per row where readable and stack details vertically. |

Order the navigation as Dashboard, Analytics, Incidents and Settings. Settings is editable locally and read-only in the synthetic demo. Use 6 px navigation corners. Save the pinned or collapsed preference locally on desktop and tablet. Mobile starts closed regardless of that preference. Restore focus to the menu trigger when dismissing the drawer.

## Borders And Elevation

Use a 1 px solid `#564961` border on cards and outlined controls. Use a 2 px solid `#C2E8FF` keyboard focus outline with a 2 px offset. Provide other visible cues when a subtle border alone would obscure a control.

| Component | Radius | Shadow |
| --- | ---: | --- |
| Card | 10 px | `0 2px 4px rgba(0,0,0,0.12)` |
| Interactive card on hover | 10 px | `0 4px 8px rgba(0,0,0,0.18)` |
| Button or input | 6 px | None |
| Dropdown | 6 px | `0 4px 12px rgba(0,0,0,0.25)` |
| Modal | 12 px | `0 8px 24px rgba(0,0,0,0.35)` |
| Tooltip | 4 px | `0 2px 8px rgba(0,0,0,0.20)` |
| Badge | 4 px | None |

## Chart Behavior

- Use 2 px unsmoothed lines, subtle horizontal gridlines and a dashed vertical crosshair. Hide point markers until inspection. Label units and provide a text summary. Optional area fills must preserve visibility of all series.
- Offer 5 min, 15 min (default), 1 h, 6 h, 24 h, 7 days, 30 days, 90 days and custom ranges. Synchronize timestamps across visible detail charts. Hover or tap to inspect a point, including miniature trends. Provide keyboard-accessible equivalents.
- Drag to zoom and double-click to reset. Provide explicit range and reset controls. Toggle a series through its legend and isolate it with Shift-click or an accessible isolate action.
- Mark incidents with translucent severity bands and labeled markers that open the evidence. Preserve isolated peaks and gaps when reducing points. Distinguish a timed-out probe from a missing sample.

## Motion And Feedback

| Action | Feedback | Duration |
| --- | --- | ---: |
| Interactive card or button hover | Accent border on card, lighter fill on button | 150 ms |
| Press | Darken the surface | 100 ms |
| Sidebar toggle | Transition width | 200 ms |
| Dropdown or tooltip | Fade in | 100 ms |
| Chart expansion | Fade with subtle scale | 150 ms |
| Card navigation | Scroll to detail heading | 300 ms |
| Live readings | Replace values and chart points immediately | 0 ms |

Respect reduced motion by skipping transitions and smooth scrolling. Avoid continuous pulses, animated counters and background effects. Keep focus visible throughout.

## Data States

| Condition | Display |
| --- | --- |
| Initial request | Static skeletons matching the final layout |
| No samples | “Waiting for monitoring data” |
| Baseline incomplete | “Collecting baseline data” alongside available measurements |
| Stale monitoring | Last known values, timestamp and an explicit stale warning |
| Backend unavailable | Connection warning and automatic retry while visible |
| Observed outage | Critical status, affected targets and elapsed duration |
| Missing samples | Visible gaps and unavailable values |
| No incidents | “No incidents detected” |

Reserve outage status for measured failures. A stale monitor or failed API request cannot establish a network outage.

## Settings And Diagnostics

Group controls under Monitoring, Network Targets, Incident Detection, Notifications, Storage and Application. Show field errors inline, mark restart requirements and confirm shorter retention or restoration. Distinguish paused, stale and actively monitoring states.

Show version, uptime, database size, estimated storage and dropped measurements. Provide Open data folder, Open log folder, timed debug logging and Export sanitized logs. Explain what is excluded before saving. Keep backup restoration separate and show the backup date and scope before confirmation.

Label chart resolution and expired raw data. Display snapshot latency to the nearest millisecond at 10 ms and above, otherwise one decimal place. Use two decimals for jitter and percentages, with additional precision in detailed analysis. Preserve meaningful sub-millisecond readings with a less-than label if rounding would imply zero. Show unavailable values explicitly.

## Historical Inspection

Request a point budget per target close to the plot width in CSS pixels, clamped to 100–2,000. Refetch on zoom and settled resize. Preserve the peak and minimum, show mixed resolution and flag missing coverage. Keep statistics independent of rendering width.

Use expandable incident rows, newest first. Show 25 initially. “Load more” appends results without collapsing rows or moving focus. Offer a “New incidents available” action instead of inserting rows above the current position. Expose expansion state to assistive technology.

Show an inline warning when timeout exceeds interval. Explain that overlapping probes are skipped and reduce coverage. For validation errors, focus the first invalid field and preserve unsaved edits. After session expiry refresh read access and ask before resubmitting edits.
