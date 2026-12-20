# ABC Bank -> ABC Insure: conversion notes (Phase 1)

Approach: map, don't rebuild. The loan workflow *is* the policy workflow; tables, endpoints, state machine, ledger,
auth and error handling are unchanged. Internal names still say "loan" (Phase 3 can rename); every user-facing label
now says "policy" (see `frontend/js/terms.js`).

## Mapping
| Bank | Insurance |
|---|---|
| loan application / loan | policy application / policy |
| requested/approved amount | sum insured |
| interest rate | annual premium rate (% of sum insured) |
| EMI | monthly premium (flat, not amortised) |
| guarantor | nominee |
| accept (disburse) | **pay first premium & activate** (customer wallet -> premium pool) |
| repay | pay next premium |
| ACTIVE / CLOSED | In force / Completed |

## Backend changes
- `services/loan_engine.py`: new flat-premium maths + rules (same function names/shapes). Base 2.00% p.a., floor 1.00%.
  Rules: LOW_INCOME, PREMIUM_TOO_HIGH (>10% of income), COVER_EXCEEDS_LIMIT (>120x monthly income),
  TOO_MANY_ACTIVE_POLICIES (>=5), NOMINEE_SAME_AS_APPLICANT. Discounts: income-fit, nominee, long-term (inverted), renewal.
- `services/loan_service.py`: `accept()` now debits the first premium (LOAN_REPAYMENT) instead of paying the customer;
  notification copy; cover range up to 1,00,00,000; no `total_interest`; product label "Health Cover".
- `services/health_service.py`: integrity check I6 now asserts schedule total == total premium (was: principal == loan amount).
- `schema.sql`: loan amount CHECK widened. `db.py`: isolation statement made portable (MySQL 8 and MariaDB 10).
- `ledger.py`/`init_db.py`/dashboard promo: names and copy.
- Self-checks: `selfcheck_loans.py` re-derived for premiums (105/105). Others unchanged except the seed e-mail domain.

## Frontend changes
- `js/terms.js` (new): status, transaction, rejection-reason, discount, step and product labels.
- All pages relabelled; Send Money removed from the Home tiles (page and API remain).
- New design system in `css/style.css`: tokens, dark theme, tinted badges, bottom tab bar on phones, skeleton loaders,
  sign-in split layout, Home with hero / wallet / product tiles. New logo, favicon, hero artwork, product icons.

## Known gaps / next
- Phase 2: more products (Life, Motor, Travel are "Coming soon"), claims, multiple nominees.
- Auth still trusts the `X-User-Id` header: fine for a demo, not for real KYC data.
- On MariaDB, `selfcheck_db`/`selfcheck_api` have MySQL-specific assertions (error 3819, `ALTER ... CHECK ... ENFORCED`)
  that fail identically before and after this conversion; `selfcheck_txn` reversal checks also fail identically.

## Performance pass (measured, not guessed)
Profiling showed the app's own logic is cheap (premium schedule for 36 months: ~0.19 ms) but every database call was
expensive, and almost all CPU sat in the pure-Python MySQL driver. So C went where the time actually was.

| Change | Where | Effect |
|---|---|---|
| Session setup once per connection (was: 2 `SET`s + a session reset on **every** query) | `backend/db.py` | pooled call 0.95 -> 0.34 ms; SQL statements per request down 70-85% (dashboard 49 -> 7, one loan 35 -> 5, admin overview 77 -> 11) |
| **C database driver** (`mysqlclient`), compiled by `start.sh` | `backend/db.py`, `start.sh`, `backend/requirements-native.txt` | pooled call 0.34 -> 0.06 ms; single-row query 4x, 36-row fetch 3x faster |
| One safe retry for reads on a stale pooled connection | `backend/db.py` | server restart no longer fails the first request |

Load test, 8 concurrent clients, mixed read endpoints (Flask dev server):

| | req/s | p50 | p95 |
|---|---|---|---|
| original | 98 | 74 ms | 146 ms |
| + connection fixes (pure Python) | 144 | 50 ms | 101 ms |
| + C driver | **172** | **45 ms** | **72 ms** |

Deliberately **not** rewritten in C: the premium/schedule maths (0.19 ms per activation vs ~5 ms per request) and JSON/serialisation
(under 2% of request time). After this pass the biggest remaining cost is MariaDB executing queries (about 40% of request time) plus
the single-process Flask dev server; the next step would be a multi-worker WSGI server (e.g. gunicorn), not more C.

### Install / fallback behaviour
`./start.sh` checks for gcc, pkg-config, Python headers and the MariaDB client headers, installs only what is missing
(apt or pacman), compiles `mysqlclient` into `.venv`, and logs `database driver: mysqlclient (C)` at startup.
If the build fails it records `.venv/.native_failed`, falls back to the pure-Python driver (all self-checks identical), and does not
retry on every start. `./start.sh --rebuild-native` retries; `./start.sh --no-native` or `ABC_DB_DRIVER=pure` forces the fallback.
Both drivers raise `mysql.connector` exception classes with `.errno`, so no other module changed.
