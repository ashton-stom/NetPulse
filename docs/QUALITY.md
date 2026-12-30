# Development And Release Checks

This is the verification plan. The application and automation are still in development. Report only checks actually run against the stated revision.

## Local workflow

Use short-lived branches off current main and squash completed pull requests. Use Conventional Commits. Choose feature/, fix/, refactor/, test/, docs/, chore/ or ci/ followed by the work item and short name. Keep main protected where supported. Require a pull request, passing checks and resolved discussions. Disable force pushes and branch deletion on main. Do not require self-approval on a solo repository. Delete merged feature branches after confirming the merge.

Target 100–200 reviewable changed lines, including tests and deletions. Split along working boundaries. Report generated files separately and verify why they changed. Review schema changes even when generated. Require advance approval at 500 reviewable lines.

## Reproducible builds

The following commands are the intended interface after project scaffolding. Run them from the indicated directories. Keep tooling versions compatible with the checked-in lockfiles.

| Directory | Commands |
| --- | --- |
| backend | `uv sync --locked`, `uv run --locked ruff check .`, `uv run --locked ruff format --check .`, `uv run --locked pyright`, `uv run --locked pytest --cov=app --cov-report=json` |
| frontend | `npm ci`, `npm run lint`, `npm run format:check`, `npm run typecheck`, `npm run test:coverage`, `npm run build` |

Test migrations on empty and previously populated disposable SQLite files. Compare generated OpenAPI with the reviewed API contract, including camelCase, nulls, status codes and error shapes. Never use the real AppData directory in automated tests.

## Balanced CI policy

| Trigger | Required evidence |
| --- | --- |
| Pull request | Run applicable lint, formatting, types, unit and integration tests, migration verification, coverage, build, API compatibility, secret and dependency checks and a browser smoke journey. |
| Main after merge | Run the full browser suite and a Windows executable build. Retain logs and artifact identity. |
| Release candidate | Validate packaged startup, storage, offline behavior, selective recovery, benchmark results and current documentation. |
| Manual stability run | Capture the PRD's 24-hour packaged memory and CPU workload and compare repeatable game frame times with monitoring on and off. |

Always start a gate that decides which jobs apply. Require an explicit result for each relevant job. A failed or unexpectedly skipped job blocks the gate. Documentation-only changes validate Markdown and links plus applicable secret checks. Shared contract changes exercise both stacks. Label unimplemented checks as pending during bootstrap.

## Line coverage

| Area | Floor |
| --- | ---: |
| Statistics, detection and classification, each | 95% |
| Scheduler | 90% |
| Persistence, API and configuration, each | 85% |
| Frontend logic | 80% |
| UI components | 70% |
| Overall | 80% |

Apply each floor as its component becomes functional. Compute overall coverage from summed covered and executable lines, not a mean of percentages. For partial runs reuse the unchanged side's base report on the same revision lineage or run both suites. Compare with the target branch using identical inclusion rules. Block regressions in overall and applicable areas. Establish the first baseline from reviewed passing reports. Document exclusions for generated code. A passing percentage never excuses a missing failure test.

## Dependencies

Use the standard library or existing packages where sufficient. Require review of each new library, license, maintenance, compatibility, cost and transitive footprint. Commit manifest and lockfile changes together. Use Dependabot for grouped weekly patch reviews, grouped monthly minor reviews and individual major reviews. Triage security fixes promptly regardless of cadence. If separate cadences require manual scheduling, document the review calendar. Disable automatic merging. Run the same applicable checks as application changes.
