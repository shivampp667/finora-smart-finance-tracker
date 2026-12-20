# Retrospective — evidence-based review

Date: 2026-12-20. This is a reviewer assessment, not a claim about the developer's undocumented experience.

## What is working

A public project and working demo are available. The demo presents a useful overview and navigation for spending, budgets and savings. The README describes setup, API boundaries and prototype limitations. Providing local sample data reduces the initial barrier to exploring the interface.

## Gaps observed

- Required submission documentation was absent apart from README.
- No GitHub Actions workflow runs or test script were visible; a successful build or full test suite cannot be asserted.
- Git history provides one day of commits and generic upload messages, limiting reconstruction of development decisions.
- No customer interviews, pricing validation, real-user analytics or billing records were supplied.
- Authentication, isolation and live database persistence remain unverified.
- README mentions .env.example, but it was not visible at the repository root.

## Next iteration (proposed)

1. Add a lockfile, CI and repeatable smoke tests.
2. Validate input handling and account isolation on a test database.
3. Conduct consented user sessions with the proposed target cohort.
4. Document actual operating expenses and usage before setting pricing.
5. Use small, descriptive commits as genuine work happens; do not backdate or manufacture history.

Evidence: [repository](https://github.com/shivampp667/finora-smart-finance-tracker), [demo](https://finora-smart-finance-tracker.vercel.app/).
