# DECISIONS

Add a row when something is decided. Do not rewrite old decisions; add a new row that replaces one.

## Decided by the client (2026-11-27)

| ID | Decision |
|---|---|
| C1 | Customer, waiter, kitchen and reception share a table view |
| C2 | Logged-in customers book by table QR; a waiter must accept |
| C3 | Guests are booked by a waiter and order through a QR without login |
| C4 | Items can be cancelled while pending, not after the kitchen starts |
| C5 | Customer login: Google and phone OTP |
| C6 | Kitchen screen: tables, order summary popup, Accept button |
| C7 | Settings offers VAT invoice (13%) and invoice without VAT |
| C8 | Online payment, inventory, accounting, delivery, reservations, loyalty and offline mode are in scope, with settings |
| C9 | Employee management is in scope |
| C10 | Multi-branch can be enabled in Settings; each branch has own settings and may have its own menu |
| C11 | Features such as discounts, service charge, split and merge are configurable |
| C12 | English only |
| C13 | No billing software is used now |

## Proposed by the developer (accept or change before building)

| ID | Proposal | Reason |
|---|---|---|
| P1 | Next.js, Supabase, pnpm | One database with auth and realtime; quick to build |
| P2 | All data through database functions | Rules enforced in one place |
| P3 | Money as integer paisa | No rounding errors |
| P4 | Official invoicing disabled until listing and permission | Avoid issuing invoices that are not permitted |
| P5 | VAT choice follows registration, not each bill | Prevents wrong or evasive billing |
| P6 | Menu prices are before VAT | Needs confirmation |
| P7 | Staff use username and password | No SMS cost for staff |
| P8 | Split by item = several bills; by amount = several payments | Keeps invoices valid |
| P9 | Phased delivery, Phase 1 first | Restaurant gets value early |
| P10 | Offline mode covers staff order entry only | Devices cannot share orders without a connection |
| P11 | Three-colour theme in one file | Easy to change look |

## Open

| ID | Question | Blocks |
|---|---|---|
| Q1 | VAT or PAN? One registration for all branches? | T1.17, T1.22 |
| Q2 | Is IRD listing required; who applies; invoice format; CBMS? | T1.22, official invoicing |
| Q3 | Where must data and backups be kept? | T1.25 |
| Q4 | Which SMS provider? | T1.10 |
| Q5 | Receipt printer type and size; kitchen printer? | T1.19 |
| Q6 | Prices before or after VAT? | T1.17 |
| Q7 | Staff login method acceptable? | T1.1 |
| Q8 | May waiter and reception cancel pending items? | T1.14 |
| Q9 | Attendance and salary rules | Phase 2 |
| Q10 | Opening stock and balances; accounting depth | Phase 3 |
| Q11 | Payment gateways and merchant accounts | Phase 4 |
| Q12 | Reservation, delivery and loyalty rules | Phase 4 |
| Q13 | Is a paper bill book used until official invoicing? | Pilot |
| Q14 | How long is customer data kept? | T1.25 |
