# Project Issues Log

This file records all mistakes, failures, and corrections.

Format:
- Date
- Issue
- Root Cause
- Fix
- Prevention

This file is mandatory and must be updated when issues occur.

## 2026-01-02 — Build failed due to leftover DB tooling

Issue:
`npm run build` failed because the build pipeline attempted to run `db:migrate` via drizzle-kit.

Root Cause:
The ixartz boilerplate included database tooling and build hooks that were not removed during template stripping.

Fix:
Removed all database-related scripts and dependencies from `package.json`.

Prevention:
Ensure all non-essential tooling (DBs, migrations, tests, CI) are removed from templates unless explicitly required.
