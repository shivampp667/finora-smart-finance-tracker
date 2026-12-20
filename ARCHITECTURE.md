# Finora architecture

Reviewed on 2026-12-20 against the public main branch (commit 112ed3b) and deployed demo. The repository README documents the backend design; this is not a full source-code security audit.

## System boundaries

```mermaid
flowchart LR
  U[Browser user] --> UI[React and TypeScript UI]
  UI -->|Demo mode| LS[Local browser storage]
  UI -->|Account mode: HTTPS and Bearer JWT| API[Express API on Vercel]
  API --> DB[(PostgreSQL)]
  UI --> Charts[Recharts reports]
```

- Frontend: Vite, React, TypeScript, CSS, Recharts; manual INR transaction, budget and goal entry.
- API: Node.js and Express in `api/index.js`; local server in `server.js`.
- Persistence: PostgreSQL for accounts and user-owned JSONB records, according to README; demo records are local browser data.
- Authentication: bcrypt password hashing and expiring JWTs, documented by README; tokens stored in sessionStorage.
- Deploy: Vercel; frontend build output documented as `dist`, API routes via `vercel.json`. Local development uses Vite proxy and port 3001.

## Documented API contract

| Method | Path | Purpose |
|---|---|---|
| POST | /api/signup | Register |
| POST | /api/login | Authenticate |
| GET | /api/items | Retrieve account records |
| POST | /api/:kind | Create a record |
| PUT | /api/:kind/:id | Update a record |
| DELETE | /api/:kind/:id | Delete a record |

Protected routes use Bearer authentication. Confirm request schemas and authorization in source and integration tests before production use.

## Operational and security boundaries

Supply DATABASE_URL and JWT_SECRET through local environment or Vercel settings; never commit secrets. No bank integration, payment execution, email verification or password reset is documented. Validate authorization across two test users, input handling, rate limiting, session management, backup and recovery before production. Account persistence was not exercised in this review.

Evidence: [Repository and README](https://github.com/shivampp667/finora-smart-finance-tracker), [package manifest](https://github.com/shivampp667/finora-smart-finance-tracker/blob/main/package.json), [live app](https://finora-smart-finance-tracker.vercel.app/).
