# TASKS

Do one task at a time, in order. A task is finished only when screen, database, permissions and tests work together, and **you** have done the check. Rules: [AGENT.md](AGENT.md). `AT` numbers are the acceptance tests in [PRD.md](PRD.md) section 12.

## Phase 0: Setup

| Done | ID | Build | You check |
|---|---|---|---|
| [ ] | T0.1 | Next.js project, pnpm, lint, type check, test runner, `.env.example` | App opens locally; test command passes |
| [ ] | T0.2 | Hosted Supabase development project, migration workflow, seed with fake data, new API keys | Migration applies; no real data |
| [ ] | T0.3 | Theme file, base layout, shared button, popup, table tile, state screens | Change a colour in one file; check phone and computer widths |
| [ ] | T0.4 | `private` helpers, audit log, number counters, money and BS date helpers with tests | Date and money tests pass, including fiscal year boundary |

## Phase 1: Core restaurant

| Done | ID | Build | You check | Needs |
|---|---|---|---|---|
| [ ] | T1.1 | Business, first branch, owner seed, staff login, role routing | Each role lands on its screen; wrong role is refused | Q7 |
| [ ] | T1.2 | Staff management | Disabled staff lose access at once; Manager cannot make an Owner | |
| [ ] | T1.3 | Settings framework and module check | Turning a module off hides it and blocks the function (AT12) | |
| [ ] | T1.4 | Multi-branch and branch isolation | AT7, AT9 | |
| [ ] | T1.5 | Tables and printable table QR | QR opens the right table; new code disables the old | |
| [ ] | T1.6 | Menu per branch, sold out, copy menu | Branch menus differ; sold-out item cannot be ordered | |
| [ ] | T1.7 | Table board with private realtime channels | Change appears on a second device without refresh; outsider cannot listen | |
| [ ] | T1.8 | Guest booking, token, QR, claim, reissue | AT3; old QR fails after Replace QR | |
| [ ] | T1.9 | Customer Google login | Returns to the scanned table | |
| [ ] | T1.10 | Phone OTP with Send SMS hook | OTP arrives; repeated requests are limited | Q4 |
| [ ] | T1.11 | Self-booking request, accept, decline, withdraw, expiry | AT1, AT2 | |
| [ ] | T1.12 | Customer and guest menu, cart, order, summary | AT4, AT6; double tap makes one order | |
| [ ] | T1.13 | Waiter order and served | Waiter orders for a table; served shows everywhere | |
| [ ] | T1.14 | Cancel pending item | AT5; cancel and accept at once gives one result | Q8 |
| [ ] | T1.15 | Kitchen screen: accept, accept all, ready, reject, sold out | No prices visible; new order sounds and shows | |
| [ ] | T1.16 | Reception board, billing popup, void, release empty table | Totals match orders | |
| [ ] | T1.17 | Registration setting, bill calculation, estimate | AT10; the example in FLOW 8.2 gives 1,118.70 | Q1, Q6 |
| [ ] | T1.18 | Discounts and service charge | Over-limit discount refused | |
| [ ] | T1.19 | Payments, print, close table, cancel estimate | AT8, AT11 | Q5 |
| [ ] | T1.20 | Split bill | Item cannot be billed twice; part payments add up | |
| [ ] | T1.21 | Table change and merge | Orders and QR follow the visit | |
| [ ] | T1.22 | Official invoice mode, numbering, copy label, credit note | Test on development only; numbers have no gaps; **stays off in production** until permitted | Q1, Q2 |
| [ ] | T1.23 | Sales and exceptions reports | Totals match a hand count of a test day | |
| [ ] | T1.24 | Security checklist and all Phase 1 acceptance tests | SECURITY section 10; AT1 to AT12 pass | |
| [ ] | T1.25 | Production project, backup and restore, staff guide, pilot in one branch | A full service day runs; then other branches | Q3, Q13, Q14 |

## Phase 2: Employees, attendance, salary

Needs Q9. Write detailed fields and functions first.

| Done | ID | Build | You check |
|---|---|---|---|
| [ ] | T2.1 | Employee profiles and salary parts | Only permitted roles see salary |
| [ ] | T2.2 | Attendance and leave | One record per person per day |
| [ ] | T2.3 | Advances | Balance reduces correctly |
| [ ] | T2.4 | Salary generate, review, approve | Matches a hand calculation; approved month is locked |
| [ ] | T2.5 | Salary payment, slip, reports | Slip and totals match |

## Phase 3: Inventory and accounting

Needs Q10.

| Done | ID | Build | You check |
|---|---|---|---|
| [ ] | T3.1 | Stock items, suppliers, purchases | Stock rises correctly |
| [ ] | T3.2 | Recipes, sale deduction, wastage, count | Stock matches a manual example |
| [ ] | T3.3 | Low-stock alert and stock reports | Alert appears at the level |
| [ ] | T3.4 | Chart of accounts, opening balances, import | Opening balances balance |
| [ ] | T3.5 | Automatic posting from sales, payments, purchases, salary | Every entry balances; reversals post |
| [ ] | T3.6 | Expenses, day book, day-end matching | Cash and bank match |
| [ ] | T3.7 | Ledgers, trial balance, profit and loss, balance sheet, VAT registers | Accountant verifies a test month |

## Phase 4: Online payment, delivery, reservations, loyalty

Needs Q11, Q12.

| Done | ID | Build | You check |
|---|---|---|---|
| [ ] | T4.1 | First payment gateway in test mode | Fake success link does not mark paid; repeat callback counts once |
| [ ] | T4.2 | Further gateways and reconciliation report | Gateway and system totals match |
| [ ] | T4.3 | Delivery orders | Full status flow works |
| [ ] | T4.4 | Reservations | No double reservation of a slot |
| [ ] | T4.5 | Loyalty points | Cancel reverses points; cannot redeem more than balance |

## Phase 5: Offline mode

| Done | ID | Build | You check |
|---|---|---|---|
| [ ] | T5.1 | Installable app and cached menu and tables | Screen opens with network off |
| [ ] | T5.2 | Offline order queue and sync | AT13 |
| [ ] | T5.3 | Refused-order handling and branch test | Closed table order is shown, not lost |

## Separate work: IRD listing and CBMS

| Done | ID | Work |
|---|---|---|
| [ ] | I.1 | Confirm current requirement, format and applicant with the tax office and auditor |
| [ ] | I.2 | Build CBMS sender from the current IRD technical document and test it |
| [ ] | I.3 | Submit listing documents; apply for the restaurant's permission |
| [ ] | I.4 | Enable official invoicing after written approval |
