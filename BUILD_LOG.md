# Build and deployment log

Baseline: main @ 112ed3b, inspected 2026-12-20. Existing source upload and README edits are evidenced by the [commit history](https://github.com/shivampp667/finora-smart-finance-tracker/commits/main/).

## Observed

- Public deployment: https://finora-smart-finance-tracker.vercel.app/
- HTTP HEAD returned 200; the browser displayed a sign-in page and then a demo overview with balance cards, cash-flow and expense charts, example transactions and navigation.
- GitHub Actions did not display workflow runs; build logs and deployment logs were not accessed.
- A Git remote access attempt failed certificate validation; no local npm install/build or automated test result is available from this review.

## Reproduce (Node.js 22)

```sh
npm install
npm run build
npm run dev
# or use npm start once built
```

The manifest defines a Vite build and a local concurrently-run server/UI. Generate and commit package-lock.json after a successful install so CI can use npm ci. If .env.example is missing (not visible on reviewed root), create an untracked .env with DATABASE_URL and a generated JWT_SECRET for account functions. Demo mode can be explored without database credentials.

Vercel: select Vite, root ./, build npm run build, output dist, configure DATABASE_URL and JWT_SECRET privately per README. Do not expose them in logs.

## Record future build results

For each run capture date, commit SHA, environment, command, exit code, relevant log link, deployment URL and fixes. Status remains unverified until executed.
