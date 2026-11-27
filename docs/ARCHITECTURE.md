# ARCHITECTURE

All choices here are **[Proposed]** until recorded as accepted in [DECISIONS.md](DECISIONS.md).

## 1. Overview

```mermaid
flowchart LR
    D[Browser on phone or computer] --> N[Next.js app]
    D --> S[Supabase API and Auth]
    D <--> R[Supabase Realtime]
    N --> S
    S --> P[(PostgreSQL)]
    P --> R
    S --> H[Send SMS hook in Next.js]
    H --> M[SMS provider]
```

## 2. Stack

| Part | Choice |
|---|---|
| App | Next.js 16 (App Router), TypeScript, latest patched release |
| Package manager | pnpm |
| Database, auth, realtime, files | Supabase |
| Styling | Plain CSS with one theme file |
| Validation | Zod |
| Tests | Vitest for logic, database tests for rules, Playwright for key flows |
| App hosting | Vercel (use a plan that permits commercial use) |

Server region: the closest available to Nepal. **Confirm data-location rules before creating the production project** (see DECISIONS, open items). The database stays standard PostgreSQL with SQL migrations so it can be moved.

## 3. Principles

1. **The server decides.** Prices, totals, status changes and permissions are enforced in the database.
2. **All data goes through database functions.** Client roles have no direct table access. See [API.md](API.md).
3. **One change, one transaction**, including its audit log.
4. **Every screen can refetch.** Realtime only says that something changed.
5. **Safe to repeat.** Order sending carries a `client_request_id`.
6. **Features are switchable.** Each function checks the module setting, not only the screen.

## 4. Identities

| Identity | Sign-in | Linked by |
|---|---|---|
| Staff | Username and password. The server maps the username to an internal email. | `staff` |
| Customer | Google, or phone OTP | `profiles` |
| Guest | Supabase anonymous sign-in, then `claim_guest_visit` | `visit_members` |

Anonymous users hold the `authenticated` database role. So "signed in" never means "allowed": every function checks staff role or visit membership.

Staff accounts are created by a server action using the secret key, after checking that the caller may manage that branch.

## 5. Authorization

- Row level security is enabled on every table, with no policy for `anon` or `authenticated`.
- Public functions are `security definer`, set an empty `search_path`, check the caller first, and are granted only to the roles that need them.
- Helper functions live in a `private` schema that the API does not expose: `require_staff(branch, roles)`, `require_visit_member(visit)`, `require_module(branch, key)`.

## 6. Realtime

Broadcast from the database on **private** channels. Triggers send only the event name and ids.

| Topic | Who may listen | Sent when |
|---|---|---|
| `branch:<id>:staff` | Staff of the branch, Owner | Visits, orders, items, bills, payments, menu or settings change |
| `branch:<id>:tables` | Any signed-in user | A table status changes |
| `visit:<id>` | Members of the visit | Its visit, items or bill change |

Access is controlled by policies on `realtime.messages`. On an event, on reconnect and when the tab becomes visible, the screen refetches. While disconnected it shows a banner and retries; it also refetches every 15 seconds as a fallback.

## 7. Concurrency

| Risk | Protection |
|---|---|
| Two bookings of one table | Unique index on active `visit_tables` |
| Cancel against Accept | Update only where status is still `pending`; report rows not changed |
| Duplicate order | Unique `client_request_id` |
| Duplicate bill numbers | Counter row locked inside the bill transaction |
| Two receptionists billing one visit | Lock the visit row in billing functions |
| Overpayment | Lock the bill, compare paid total |

Booking expiry is checked whenever a table is read or requested, so it does not depend only on a scheduled job.

## 8. Folder structure

```
app/
  (public)/t/[code]/      table QR
  (public)/g/             guest QR
  (public)/login/
  (customer)/visit/[id]/
  staff/login/
  waiter/  kitchen/  reception/
  admin/                  branches, tables, menu, staff, settings, reports
  api/hooks/send-sms/
  auth/callback/
components/
lib/        supabase clients, money, dates, validation
styles/     theme.css, base.css
proxy.ts    session refresh and route guard
supabase/
  migrations/   seed.sql   tests/
tests/e2e/
docs/
```

## 9. Environments

| | Development | Production |
|---|---|---|
| Supabase project | Separate, fake data only | Separate |
| Secrets | `.env.local`, never committed | Hosting settings |
| SMS | Test numbers | Real provider |

Variables: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY`, `NEXT_PUBLIC_APP_URL`, `SEND_SMS_HOOK_SECRET`, `SMS_API_KEY`. Use publishable and secret keys, not the legacy `anon` and `service_role` keys.

Schema changes are made only through migration files. No Docker is assumed: migrations are pushed to the hosted development project.

## 10. Operations

- Daily database backup; practise a restore before the pilot and then every few months.
- Log server errors without tokens, OTPs or phone numbers.
- Release to production only after tests pass on development.
- Apply framework security releases promptly.
- If the internet fails, the restaurant uses its paper fallback until Phase 5, and also afterwards for anything offline mode does not cover.

## 11. Later phases

- **Online payment:** server starts the payment and verifies it with the gateway; the return page alone is never trusted. Gateway secrets stay on the server.
- **Accounting:** database functions post balanced journal entries in the same transaction as the source.
- **Offline:** installable web app; menu and open tables cached; orders queued in IndexedDB and sent with the same `client_request_id`.
- **CBMS:** a separate sender with a queue and retry, built from the IRD's current technical document.
