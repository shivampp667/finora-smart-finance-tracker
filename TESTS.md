# Test report and plan

Review: 2026-12-20. Baseline 112ed3b; deployment URL https://finora-smart-finance-tracker.vercel.app/. The public deployment's exact build SHA was not independently confirmed.

## Executed checks

| ID | Procedure | Observed result | Status |
|---|---|---|---|
| S01 | HTTP HEAD to deployment root | HTTP 200 | PASS |
| S02 | Open URL in browser | Finora sign-in screen rendered | PASS |
| S03 | Click Explore demo dashboard | Demo overview rendered with local sample-data label, cards, charts and transactions | PASS |
| S04 | Review package.json and Actions | No test script or Actions workflow run visible | OBSERVED (not a functional test) |

No actual customer data was used. A Git transport certificate problem prevented cloning for local build/testing.

## Pending functional tests

| ID | Steps | Expected | Status |
|---|---|---|---|
| T01 | Add, edit, delete a fictional transaction in demo | List and balance reflect changes | NOT RUN |
| T02 | Change reporting month | Relevant month totals update | NOT RUN |
| T03 | Add budget and expense in same category | Utilization reflects expense | NOT RUN |
| T04 | Add savings goal and change manual progress | Progress updates accurately | NOT RUN |
| T05 | Search/filter transactions, export CSV | Matches and CSV correspond to records | NOT RUN |
| T06 | Change theme and reload | Theme and demo records behave as documented | NOT RUN |
| T07 | Sign up with synthetic account, sign out, sign in | Account records persist | NOT RUN |
| T08 | Use two distinct synthetic accounts | Neither can view/change other's records | NOT RUN |
| T09 | Call protected routes without a valid token | Unauthorized request rejected | NOT RUN |
| T10 | Submit invalid amounts, inputs, IDs | Safe validation errors; no unwanted mutation | NOT RUN |
| T11 | npm install, npm run build | Exit code 0, output generated | NOT RUN |
| T12 | Check mobile viewport and keyboard navigation | Core workflows remain usable | NOT RUN |

Run account tests with a dedicated test database and synthetic data. Log date, SHA, actual result and evidence for each executed test. Build-only CI is not a substitute for functional/security tests.
