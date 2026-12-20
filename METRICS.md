# Metrics — baseline and measurement plan

Snapshot on 2026-12-20, before proposed documentation/CI upload.

| Metric | Observed baseline | Evidence |
|---|---|---|
| Public repository | Yes | GitHub root |
| Total commits on main | 4 | GitHub commit history |
| Distinct calendar author dates | 1 (2026-12-06) | GitHub commit history |
| Required Markdown filenames in root | 1 / 14 | GitHub root |
| Stars / forks / watchers | 0 / 0 / 0 | GitHub root |
| Live entry and demo render | Successful in one review session | HTTP 200 and browser observation |
| CI workflow runs | None visible | GitHub Actions |
| Test script | Not present in manifest | package.json |

## Product metrics not measured

Visitors, activated users, real transactions, paying users, conversion, retention, revenue, support effort, and model inference metrics are unavailable. Dashboard numbers belong to fictional sample data, not business traction. One successful reachability check is not an uptime measurement.

## Proposed tracking definitions

- Demo activation = unique demo starters / unique landing visitors, same period.
- First transaction completion = accounts completing an initial valid transaction / new accounts.
- D7 retention = activated users returning on day 7 / activated users in cohort.
- Paid conversion = paying users / eligible active users if billing is launched.
- Reliability = successful representative requests / monitored attempts over specified interval.

Implement only privacy-respecting telemetry; define time window, event names, denominator, consent and data minimization. Export aggregates with source, date and sample size. Update repository metrics and exact commit-day count after real commits.

Sources: https://github.com/shivampp667/finora-smart-finance-tracker ; https://github.com/shivampp667/finora-smart-finance-tracker/commits/main/ ; https://finora-smart-finance-tracker.vercel.app/
