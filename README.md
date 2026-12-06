<div align="center">

# Finora — Smart Finance Tracker

**Track smarter. Budget better. Save with purpose.**

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)
<p align="center">
  <a href="https://finora-smart-finance-tracker.vercel.app/">
    <img src="https://img.shields.io/badge/Live_Demo-Visit_Finora-7C3AED?style=for-the-badge&logo=vercel" alt="Live Demo"/>
  </a>
</p>

</div>

A responsive personal finance dashboard with React, TypeScript, Node.js, Express and PostgreSQL. Track manually entered income and expenses, monthly budgets and savings goals in INR.

## Features
- Account signup and login with bcrypt password hashing and expiring JWTs
- User-scoped transaction, budget and goal CRUD
- Monthly reporting, six-month cash flow and spending breakdown charts
- Transaction search, type filter and CSV export
- Budget utilization and manually updated savings progress
- Responsive layout, dark/light themes and local-only sample demo

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | React, TypeScript, Vite, custom CSS |
| Visualization | Recharts |
| Backend | Node.js, Express |
| Database | PostgreSQL |
| Authentication | JWT, bcrypt |
| Hosting | Vercel |

## Project structure

```text
finora-smart-finance-tracker/
├── api/index.js
├── src/main.tsx
├── src/style.css
├── server.js
├── index.html
├── package.json
├── vite.config.js
├── vercel.json
├── .env.example
└── README.md
```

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
<p align="center">
  <a href="https://finora-smart-finance-tracker.vercel.app/">
    <img src="https://img.shields.io/badge/Live_Demo-Visit_Finora-7C3AED?style=for-the-badge&logo=vercel" alt="Live Demo"/>
  </a>
</p>

## Author

**Shivam Kumar**

[GitHub](https://github.com/shivampp667) · [LinkedIn](https://www.linkedin.com/in/shivam-kumar-468743319/) · [Portfolio](https://shivam-developer-portfolio-one.vercel.app/)
