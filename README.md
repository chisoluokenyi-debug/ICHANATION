# Tanphat Watch & Earn

A Node.js and PostgreSQL video rewards application.

## Routes
- `/` — public landing page and account registration/login
- `/dashboard` — member dashboard, video feed, wallet and withdrawal requests
- `/admin` — administrator dashboard
- `/privacy` and `/terms` — policy pages
- `/health` — database-backed health check

## Required environment variables
- `DATABASE_URL` — PostgreSQL connection string
- `SESSION_SECRET` — long, random secret used to sign sessions
- `ADMIN_EMAIL` — administrator email
- `ADMIN_PASSWORD` — administrator password (set privately in the hosting dashboard; use at least 12 characters)

The app creates its tables and initial settings on startup. The administrator account is bootstrapped from the environment variables.

## Local development
1. Install Node.js 20+ and PostgreSQL.
2. Set the environment variables above.
3. Run `npm install`.
4. Run `npm start`.

## Rewards and withdrawals
- Rewards are configured by an administrator and should only be credited when supported by genuine, funded revenue.
- The minimum withdrawal is USD 100 converted using the available USD/NGN exchange rate.
- Nigerian bank withdrawal requests are reviewed and paid manually by an administrator.
- No payout is guaranteed; users must be shown clear reward rules and funding availability.

## Video sources
Administrators can add video URLs they have permission to distribute. Public Facebook or TikTok profile links do not grant permission to import videos automatically. Automatic imports require the platform's official APIs and the relevant account permissions.

## Production warning
Do not use a temporary/free database for real wallet balances or payout records. Configure durable PostgreSQL backups, monitoring, HTTPS, a strong administrator password, and anti-fraud review before accepting real users or money.
