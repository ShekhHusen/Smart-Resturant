# PRD: Smart Restaurant

Status: Draft 3, waiting for client approval
Date: 2026-11-27

Items marked **[Proposed]** were not in the client's requirements. Confirm them with the client before building.

## 1. Goal

One live system that runs the restaurant: customers, waiters, kitchen and reception work from the same table view, and billing, employees, stock and accounts are managed in the same place.

## 2. Scale and platform

- 2 to 3 branches, about 30 tables and 7 staff per branch.
- Works smoothly on desktop, laptop and phone in a web browser.
- Waiters can use their own phones.
- English only.
- Works online, with a limited offline mode (see 10.7).

## 3. Users

| User | How they enter | What they can do |
|---|---|---|
| Customer (logged in) | Google, or phone number with OTP | Request a table by QR, order, view own order and bill, cancel pending items |
| Guest customer | Scans the QR given by a waiter, no login | Order, view own order and bill, cancel pending items, for that visit only |
| Waiter | Staff login | Accept booking requests, book tables for guests, create the QR, send orders, mark items served |
| Kitchen | Staff login | View tables and order summaries, accept items, update status |
| Reception | Staff login | Table summaries, billing, payments, close tables |
| Owner / Manager **[Proposed]** | Staff login | Manage settings, branches, tables, menu, staff and reports (see section 8) |
| Accountant **[Proposed]** | Staff login | Accounts, salary, purchases and tax reports |
| Delivery staff **[Proposed]** | Staff login | View assigned deliveries and update their status |

Staff and customers see only their own branch data. The Owner sees all branches.

## 4. Table view (shared main page)

Customers, guests, waiters, kitchen and reception start from a simple grid of the branch's tables showing **Available**, **Requested** or **Booked**. What opens on a tap depends on the user.

| User | Booked table shows |
|---|---|
| Customer / Guest | Own table: order summary. Other tables: status only |
| Waiter | Customer name, order and item status |
| Kitchen | Popup with the order summary and an **Accept** button for pending items. No prices **[Proposed]** |
| Reception | Order summary and amount; tap opens a popup with full billing details |

A customer never sees another customer's name, order or bill.

## 5. Flows

### 5.1 Logged-in customer
1. Logs in with Google or phone OTP.
2. Scans the QR on the table. The table shows **Requested**.
3. A waiter accepts the request. The table becomes **Booked**. If the waiter declines, it becomes Available.
4. Customer opens the menu and places the order.
5. The order summary appears on the table. Kitchen and reception receive it at once.
6. The customer can add more items during the same visit.

**[Proposed]** A request not answered within 5 minutes expires. The time is a setting.

### 5.2 Guest customer
1. Waiter selects an available table and enters the customer's details (**[Proposed]** name required, phone optional).
2. The system books the table and instantly creates a token number and a QR.
3. The customer scans the QR and uses the menu and order screens without logging in.

### 5.3 Waiter order
1. Waiter selects a table, collects the order and enters it.
2. The order goes to kitchen and reception together.

### 5.4 Kitchen
1. The kitchen screen shows the table grid and marks tables with pending items.
2. Tapping a table opens the order summary popup: pending, preparing, ready and served items.
3. Kitchen presses **Accept** to take pending items. They become **Preparing**.
4. **[Proposed]** Kitchen marks items **Ready**. The waiter marks them **Served**.

### 5.5 Reception and payment
1. Reception sees a summary for every booked table.
2. Tapping a table opens the billing popup: items, quantity, rate, discount, service charge, VAT where it applies, and total.
3. Reception records the payment (cash, card, QR or online), creates the bill and closes the table.

## 6. Order item status

`Pending -> (kitchen accepts) Preparing -> Ready -> Served`, or `Pending -> Cancelled`

**[Proposed]** Also `Pending -> Rejected` by the kitchen, and `Preparing / Ready / Served -> Voided` by a Manager with a reason.

## 7. Rules

| No. | Rule |
|---|---|
| R1 | One table can have only one active request or visit. If two people scan at the same moment, only one request succeeds. |
| R2 | A customer or guest can cancel an item only while it is Pending. |
| R3 | After the kitchen accepts an item, it cannot be cancelled by the customer. The server enforces this, even if the screen is out of date. |
| R4 | Status is tracked per item, so one order can hold served and pending items. |
| R5 | Online screens update automatically, without refreshing. |
| R6 | The token number is for people to read. QR access uses a separate, hard-to-guess code. |
| R7 | A guest QR stops working when the table is closed. |
| R8 | A logged-in customer can order only after a waiter accepts the booking. A static table QR alone gives no ordering access. |
| R9 | **[Proposed]** Prices and tax rate are saved with each order and bill, so later changes do not alter old records. |
| R10 | **[Proposed]** Kitchen can reject a Pending item (for example, out of stock) with a reason. |
| R11 | **[Proposed]** A table with unpaid items can be closed only by a Manager, with a reason. |
| R12 | **[Proposed]** Cancellations, rejections, discounts, payments, bill changes and setting changes record who did them and when. |
| R13 | **[Proposed]** Only a Manager or Owner can void an accepted item, before it is billed, with a reason. |
| R14 | **[Proposed]** A bill cannot be created while the visit has Pending items. They must be accepted, cancelled or rejected first. |
| R15 | **[Proposed]** Split by item makes separate bills. Split by amount takes several payments against one bill. |

## 8. Management

- Add and edit branches and tables.
- Each branch has its own menu: categories, items, price, available or sold out. **[Proposed]** A menu can be copied from another branch.
- Employee management (see 10.3).
- **[Proposed]** Sales reports by branch, item, employee and payment method.

### 8.1 Multi-branch

Settings has an **Enable multi-branch** option, and each branch has its own settings.

| Multi-branch | Behaviour |
|---|---|
| Off **[Proposed default]** | The restaurant works as one branch. Branch selection and branch management are hidden. |
| On | Branches can be added. Each has separate settings, menu, tables, staff, orders and reports. The Owner can switch between branches. |

**Access [Proposed]:** only the Owner can turn multi-branch on or off and add branches. A Manager can change permitted settings of their own branch.

**Turning it off [Proposed]:** allowed only when one branch is active. Other branches must first be deactivated, with no open tables. Their data is kept.

### 8.2 Settings configuration

All optional features are configured in Settings. When a feature is off, its screens and buttons are hidden and the server rejects its actions. Turning it off keeps old data.

| Setting | Configuration **[Proposed details]** | Level |
|---|---|---|
| Branch profile | Name, address, phone, PAN/VAT number, tables | Branch |
| Billing and tax | Registration type, VAT rate, invoice numbering, printer size | Branch |
| Discounts | On/off, percent or amount, limit per role | Branch |
| Service charge | On/off, rate, order types it applies to | Branch |
| Split bill | On/off, by item or amount | Branch |
| Table change and merge | On/off, roles allowed | Branch |
| Self-booking | On/off, request expiry time | Branch |
| Login methods | Google, phone OTP, SMS provider | Business |
| Payments | Cash, card, QR, online gateways | Branch |
| Inventory | On/off, units, low-stock level | Branch |
| Employees and salary | Attendance, leave, salary parts, deductions | Branch |
| Accounting | On/off, fiscal year, opening balances | Business |
| Delivery | On/off, areas and charges | Branch |
| Reservations | On/off, time slots, advance amount | Branch |
| Loyalty points | On/off, earning, redemption, expiry | Business |
| Offline mode | On/off | Branch |

## 9. Billing and tax

Settings offers both billing types:

| Registration type in Settings | Bill produced |
|---|---|
| VAT registered | VAT / tax invoice with 13% VAT |
| PAN only | Normal invoice without VAT |

- The type follows the business's actual registration. It is **not** a choice made on each bill.
- **[Proposed]** Only the Owner can change it. The change is logged and applies to new bills only.
- **[Proposed]** Calculation order: items, less discount, plus service charge, then VAT. Confirm with the auditor.
- **[Proposed]** Bill numbers run in sequence per fiscal year. Issued bills cannot be edited or deleted. Corrections use cancellation or a credit note with a reason. Reprints are marked as copies.
- **[Proposed]** Bills show BS and AD dates.

### 9.1 Official invoicing and IRD

- Official invoices stay **disabled** until the software is listed with the IRD as required and the restaurant has its tax office's permission.
- Until then the system prints only an estimate marked "Not a tax invoice", and the official bill comes from the restaurant's permitted method.
- IRD listing and CBMS connection are a separate work item. Their approval and timing cannot be guaranteed.

## 10. Modules

All modules below are in scope, each with an on/off setting. Details are **[Proposed]**.

### 10.1 Online payment
Payment through gateways such as eSewa, Khalti or Fonepay, using the restaurant's own merchant accounts. A bill is marked paid only after the server verifies the payment.

### 10.2 Inventory
Items, units, suppliers, purchases, stock in and out, wastage, recipes that reduce stock on sale, low-stock alerts and stock reports.

### 10.3 Employee management, attendance and salary
Employee profiles, roles and branch, daily attendance, leave requests and approval, monthly salary calculation, allowances, deductions, advances, optional SSF/PF/TDS, salary approval, payment record and salary slip.

### 10.4 Accounting
Chart of accounts, day book, cash and bank, expenses, supplier and customer ledgers, trial balance, profit and loss, balance sheet and VAT registers. Sales, purchases and salary post automatically.

### 10.5 Delivery
Delivery orders with customer address, delivery charge, assigned staff, status tracking and payment on delivery or online.

### 10.6 Advance reservations and loyalty points
- Reservations: date, time, number of people, staff confirmation, optional advance, no-show handling.
- Loyalty: points earned on paid bills, redemption, expiry and history. Points are reversed if a bill is cancelled.

### 10.7 Offline mode
- For staff devices only. Orders entered while offline are saved on the device, clearly marked **Not sent**, and sent once when the connection returns.
- Kitchen and reception do not receive an order until it is sent. The waiter must inform them directly.
- Booking requests, OTP login, online payment and official invoicing need internet.

## 11. Quality targets **[Proposed]**

- A new order appears on kitchen and reception screens within 3 seconds on a working connection.
- Customer screens work on a small phone without zooming.
- Supports at least 90 tables in use at the same time.
- Daily automatic backup, with a tested restore.
- Permissions are enforced on the server for every role and branch.

## 12. Acceptance tests

1. Two phones scan the same table together: only one request succeeds.
2. A logged-in customer cannot order before the waiter accepts.
3. A guest scans the QR and orders without logging in.
4. A new order shows in kitchen and reception without refresh.
5. A Pending item can be cancelled; an accepted item cannot.
6. A customer cannot open another table's order, even with a direct link.
7. Staff of one branch cannot see another branch's data.
8. After payment, the table is Available and the old guest QR no longer works.
9. With multi-branch off, no branch options appear. After turning it on, a second branch can be added, and changing its settings or menu does not change the first.
10. A VAT-registered branch calculates 13% VAT; a PAN-only branch adds none. Reception cannot switch this on a bill.
11. With official invoicing disabled, every printout says "Not a tax invoice".
12. Turning off a module hides it and blocks its actions without deleting data.
13. An order saved offline is sent exactly once after reconnecting.

Each module also gets its own detailed tests before it is built.

## 13. Decisions and open questions

### 13.1 Decided by the client

| Topic | Decision |
|---|---|
| Customer login | Google and phone OTP |
| Self-booking | Table QR scan, then waiter acceptance |
| Kitchen | Screen with tables, order summary popup and Accept button |
| Billing features | Configured in Settings |
| Menu | Each branch can have its own |
| Language | English only |
| Current billing software | None |

### 13.2 Open

1. Is the business VAT registered or PAN only? Do all branches share one registration? Auditor to confirm what is required.
2. Who will apply for IRD listing, and where must data and backups be kept?
3. Which payment gateways, and does the restaurant have merchant accounts?
4. Which SMS provider will send OTPs?
5. Receipt printer type and size? Is a kitchen ticket printer also needed?
6. How is attendance marked and how is salary calculated now?
7. Rules for reservations, delivery and loyalty points?
8. Opening stock and account balances, and from which date?
9. Are menu prices before VAT (assumed) or inclusive of VAT?
10. How should staff log in: username and password (assumed) or phone OTP?
11. May waiters and reception cancel a Pending item for a customer (assumed yes)?
12. Is a paper bill book used until official invoicing is enabled?

## 14. Delivery phases **[Proposed]**

| Phase | Content | Client check |
|---|---|---|
| 1 | Logins, settings, multi-branch, menu, booking, ordering, kitchen, reception, billing, discounts, service charge, split and merge, sales reports | Pilot in one branch, then others |
| 2 | Employee management, attendance, salary | One month's salary checked |
| 3 | Inventory and accounting | Stock count and accounts matched |
| 4 | Online payment, reservations, delivery, loyalty | Test payments and demo |
| 5 | Offline mode | Network-off test in a branch |

IRD listing and CBMS connection run separately once Phase 1 billing is complete.
