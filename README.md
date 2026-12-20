# Finora · Smart Finance Tracker

A responsive personal finance dashboard with React, TypeScript, Node.js, Express and PostgreSQL. Track manually entered income and expenses, monthly budgets and savings goals in INR.

## Features
- Account signup and login with bcrypt password hashing and expiring JWTs
- User-scoped transaction, budget and goal CRUD
- Monthly reporting, six-month cash flow and spending breakdown charts
- Transaction search, type filter and CSV export
- Budget utilization and manually updated savings progress
- Responsive layout, dark/light themes and local-only sample demo

## Run locally
1. Install Node.js 22 and create a PostgreSQL database (Neon or local PostgreSQL).
2. Copy `.env.example` to `.env`. Set `DATABASE_URL` and `JWT_SECRET` (at least 32 characters; generate with `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`). Never commit `.env`.
3. Run `npm install`, then `npm run dev`. Open http://localhost:5173. The API runs on port 3001; Vite proxies `/api`.
4. For production locally, run `npm run build` then `npm start`.

## Deploy to Vercel
Upload the contents of this folder to a GitHub repository. Import it in Vercel, select Vite, root `./`, build `npm run build`, output `dist`. Add `DATABASE_URL` (a PostgreSQL connection string, preferably pooled for serverless) and `JWT_SECRET` in Environment Variables. Deploy. The API creates its tables on first request; the database role needs CREATE permission. The included `vercel.json` routes API requests to the Express function. Demo mode needs no database, but account features do.

## Architecture
`src/` contains the React UI; `api/index.js` contains the Express API and database initialization; `server.js` runs the API and built frontend locally. PostgreSQL stores users and user-owned JSONB records. API routes: POST `/api/signup`, POST `/api/login`, GET `/api/items`, POST `/api/:kind`, PUT/DELETE `/api/:kind/:id`. Protected routes use Bearer tokens.

## Limitations
Portfolio prototype, not a bank or production financial service. No bank sync, payment processing, email verification, password reset, or production-grade rate limiting. Tokens are stored in sessionStorage; harden authentication and security before real-world use. Demo records are fictional and stored separately in localStorage. Savings goals are manual, not transfers. Currency is INR only. Live deployment and database integration require testing with your own credentials.

## Suggested smoke test
Open demo, add/edit/delete a transaction, change reporting month, create a budget and goal, export CSV, toggle theme. With a configured database, sign up, sign out, sign in and verify persistence; use a second account to confirm isolation.
