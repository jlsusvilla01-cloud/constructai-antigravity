# ConstructAI

Projects, costs, progress billings, purchasing and payroll for Philippine contractors.

**Live:** https://constructai-erp.vercel.app

## The app: [`erp/`](erp/)

The production app is in [`erp/`](erp/). See [`erp/README.md`](erp/README.md) for the full feature list, the code map and how to run it.

- **Next.js (App Router) + React + TypeScript**. All writes go through server actions.
- **Supabase** (Postgres, Auth). Every record belongs to a company, and **row-level security** keeps each company's data apart. Owner and staff roles are enforced in the database, not just hidden in the UI.
- **Contractor maths in code and tested:** progress billing with retention and downpayment recoupment, budget vs. actual per BOQ line, committed cost from open purchase orders, and daily-rate payroll with overtime at 125%.
- **CI:** GitHub Actions runs type-check, lint, build and the database checks on every pull request that touches `erp/`.
- **Deploys to Vercel**, with a daily cron that keeps the free Supabase project awake.

## The prototype (repo root)

The single-file `index.html` at the root is the first clickable prototype: vanilla JS, no build step. It was built in Google Antigravity to test 18 modules with contractors before the real app was written. It is kept for reference.

## Built by

Engr. Juone Susvilla: licensed civil engineer and builder of business software. Built with Claude Code and Google Antigravity, and every change is engineer-reviewed.
https://engineerjsusvilla.vercel.app
