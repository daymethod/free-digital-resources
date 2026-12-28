# Free Digital Resources for Developers

A short, verified list of free tiers that are actually useful — with the real limits, not the marketing headline. Checked and updated weekly by Day Method. Limits change often, so always confirm on the provider's own page before you build on a number.

Last checked: 2026-12-28

## Hosting

- [Cloudflare Pages](https://www.cloudflare.com/) — Free static hosting: 500 builds/month (1 at a time, 20-minute timeout), 20,000 files per site, 25 MiB per file, unlimited static requests. Dynamic Pages Functions count against the Workers Free allowance of 100,000 requests/day.

## Databases

- [Turso](https://turso.tech/pricing) — SQLite-compatible cloud database. Free: 100 databases, 5 GB storage, 500 million rows read/month, 10 million rows written/month, 3 GB syncs, 1-day point-in-time restore. Crossing any free limit blocks the databases until you upgrade or the month resets.
- [Neon](https://neon.com/docs/introduction/plans) — Serverless Postgres. Free: up to 100 projects, each with 100 CU-hours/month, 1 GB storage per project (20 GB account total), 5 GB public network transfer per project, 10 branches per project. A project that uses up its compute is suspended until the next period.
- [Supabase](https://supabase.com/pricing) — Postgres backend with auth and storage. Free: 2 active projects, 500 MB database per project, 50,000 monthly active users, 1 GB file storage (50 MB per upload), 5 GB egress. Free projects pause after 1 week of inactivity and there are no automatic backups.
- [MongoDB Atlas](https://www.mongodb.com/pricing) — Free M0 cluster: 512 MB storage (uncompressed data plus indexes), shared CPU/RAM, up to 100 operations/second, 500 connections, 10 GB in and 10 GB out per rolling 7 days, one free cluster per project. Paused after 30 days with no connections.

## Email

- [Resend](https://resend.com/pricing) — Transactional email API. Free: 3,000 emails/month with a hard cap of 100/day, 3 custom domains, 1 webhook endpoint, 30-day data retention. No pay-as-you-go overage on Free, so sends past the cap fail instead of billing.

## Error tracking

- [Sentry](https://sentry.io/pricing/) — Developer plan is free for 1 user: 5,000 errors/month, 5 million spans, 50 session replays, 5 GB logs, 30-day retention. Events past the quota are dropped, not billed.

## Domains

- [js.org](https://github.com/js-org/js.org) — Free `yourproject.js.org` subdomain for JavaScript-ecosystem sites (npm packages, JS tools, docs), added by pull request. Not for personal portfolios or placeholder pages; the site must contain substantive, JavaScript-related content.

## How to use this list

1. Pick by the limit that hits you first (builds, storage, rows, emails/day), not by the biggest headline number.
2. Note what happens at the limit: pause, block, drop, or bill — they are very different.
3. Keep an export/backup path from day one, especially where the free tier has no automatic backups.

More free resources every day: https://t.me/day_method
