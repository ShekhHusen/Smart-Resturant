# FLOW: How the restaurant works in the system

Requirements are in [PRD.md](PRD.md). Function names refer to [API.md](API.md). Items marked **[Proposed]** need client confirmation.

## 1. Entry points

| Who | Starts at | Lands on |
|---|---|---|
| Logged-in customer | Scans table QR (`/t/<table-code>`) | Login if needed, then booking request |
| Guest | Scans the waiter's QR (`/g#<token>`) | Own table, no login |
| Staff | `/staff/login` | Screen of their role |

## 2. Table and visit

A **visit** is one sitting, from booking to closing. The table colour comes from its active visit.

| Visit status | Table shows |
|---|---|
| none | Available |
| requested | Requested |
| open, billing | Booked |

```mermaid
stateDiagram-v2
    [*] --> requested: customer scans table QR
    [*] --> open: waiter books for guest
    requested --> open: waiter accepts
    requested --> declined: waiter declines
    requested --> cancelled: customer withdraws
    requested --> expired: no answer in time
    open --> billing: reception creates bill
    billing --> open: unpaid bill cancelled
    billing --> closed: paid and closed
    open --> closed: manager closes unpaid
    billing --> closed: manager closes unpaid
    open --> cancelled: released with nothing to bill
```

## 3. Self-booking by a logged-in customer

1. Customer scans the table QR.
2. If not logged in, logs in with Google or phone OTP and returns to the same table.
3. `request_booking` creates a visit in `requested`. All waiters of the branch see it.
4. A waiter taps the table and chooses **Accept** (`accept_booking`) or **Decline** (`decline_booking`).
5. On accept, the customer's screen opens the menu without refresh.

| Case | Result |
|---|---|
| Table already requested or booked | "This table is not available" |
| Two scans at the same moment | One succeeds; the other gets the message above |
| Customer already has an active visit in this branch | Taken to that visit |
| Customer changes mind | `withdraw_booking`; table is Available |
| No answer within the expiry time | Visit expires; customer can request again |
| Self-booking is off | "Please ask a waiter to book this table" |

## 4. Guest booking by a waiter

1. Waiter taps an Available table.
2. Enters name (required) and phone (optional). **[Proposed]**
3. `create_guest_visit` books the table and returns a token number and a QR.
4. Guest scans the QR. `claim_guest_visit` links that phone to this visit only.
5. Other people at the same table can scan the same QR and join. **[Proposed]**

- **Show QR again** (another person wants to join): `reissue_guest_link` without revoking. Earlier devices keep access.
- **Replace QR** (a stranger got it): `reissue_guest_link` with revoking. The old QR and the devices that joined with it lose access.

## 5. Ordering

1. User opens the menu of the branch. Sold-out items cannot be added.
2. Adds items, quantity and an optional note to the cart.
3. `place_order` sends it. The server takes the price from the menu, not from the phone.
4. Items appear as **Pending** on the table, kitchen and reception.
5. More orders can be added while the visit is `open`.

A waiter orders the same way after tapping a table. If the table is Available, the waiter books it first (section 4); the customer does not have to scan the QR.

If an item sold out while it was in the cart, nothing is sent and the item is named so the user can remove it.

## 6. Order item status

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> preparing: kitchen accepts
    pending --> cancelled: customer or staff cancels
    pending --> rejected: kitchen rejects
    preparing --> ready: kitchen
    ready --> served: waiter
    preparing --> voided: manager
    ready --> voided: manager
    served --> voided: manager
```

| Action | Customer / Guest | Waiter | Kitchen | Reception | Manager / Owner |
|---|---|---|---|---|---|
| Cancel pending | Own visit | Yes **[Proposed]** | No | Yes **[Proposed]** | Yes |
| Accept | No | No | Yes | No | Yes |
| Reject pending | No | No | Yes | No | Yes |
| Mark ready | No | No | Yes | No | Yes |
| Mark served | No | Yes | No | No | Yes |
| Void accepted | No | No | No | No | Yes |

If Cancel and Accept happen together, the first one saved wins. The other user sees the current status and a short message.

Billable items are `preparing`, `ready` and `served`.

## 7. Kitchen

1. Table grid. A table with pending items is highlighted and shows the count and waiting time.
2. Tap a table: popup with items grouped as Pending, Preparing, Ready, Served. No prices.
3. **Accept** one item, or **Accept all pending**.
4. **Reject** asks for a reason. The customer and waiter see it.
5. **Ready** tells the waiter. The waiter marks **Served**.

A sound plays for a new order. **[Proposed]**

## 8. Billing and payment

1. Reception taps a table: popup with items, rates and running total.
2. Pending items must be accepted, cancelled or rejected first.
3. Reception adds a discount if allowed. Service charge applies if on.
4. `create_bill` saves the bill and moves the visit to `billing`. No new orders are accepted.
5. Reception prints it and records payment with `record_payment`. Part payments need split by amount to be on.
6. When all billable items are billed and all bills are paid, `close_visit` frees the table and ends guest access.

### 8.1 Which document is printed

| Branch setting | Printed |
|---|---|
| Official invoicing off | Estimate marked "Not a tax invoice". Official bill comes from the permitted method; its number can be noted on the estimate. |
| On, VAT registered | Tax invoice with VAT |
| On, PAN only | Invoice without VAT |

### 8.2 Calculation

| Step | Example |
|---|---|
| Items | 1,000.00 |
| Less discount | 100.00 |
| After discount | 900.00 |
| Service charge 10% (if on) | 90.00 |
| Taxable amount | 990.00 |
| VAT 13% (VAT registered only) | 128.70 |
| Total | 1,118.70 |

Each of service charge and VAT is rounded half-up to the paisa. No cash round-off in Phase 1. **[Proposed]**

### 8.3 Corrections

| Case | Steps |
|---|---|
| Wrong estimate, no payment | Reception cancels it with a reason; visit returns to `open` |
| Wrong estimate with payment | Reverse the payment, then cancel |
| Wrong official invoice | Manager issues a credit note with a reason, records any refund, then a new invoice is made if needed |
| Reprint | Printed as "Copy" with the copy number |
| Customer leaves without paying | Manager closes with a reason; it shows in reports |

## 9. Split bill, change and merge

- **By item:** reception selects items or quantities for each bill. The visit closes when all are billed and paid.
- **By amount:** one bill, several payments.
- **Change table:** `change_table` moves the visit to an Available table. Orders and guest QR stay.
- **Merge:** `merge_visits` moves the orders and tables of one visit into another. Both tables stay Booked until the visit closes. Not allowed if either visit has an active bill. People from the merged visit join the target visit. **[Proposed]**

## 10. Releasing an empty table

If nothing is billable and nothing is pending (customer left before ordering), a waiter uses `release_visit` with a reason.

## 11. Setup and settings

1. Owner logs in, enters business and first branch.
2. Sets registration type and tax number.
3. Adds tables and prints one QR per table.
4. Adds menu categories and items.
5. Creates staff and gives each a role and branch.
6. Turns features on or off.

**Multi-branch:** Owner turns it on, adds a branch, sets it up as above (the menu can be copied), then changes it independently. To turn it off, deactivate the other branches first; they must have no active visit.

## 12. Phase 2: employees, attendance, salary

1. Manager adds employee details and salary parts.
2. Daily attendance is marked present, absent or leave. **[Proposed]**
3. Employee requests leave; Manager approves or rejects.
4. At month end the Accountant generates salary, checks it, adjusts advances and deductions.
5. Owner approves. Approved salary is locked.
6. Payment is recorded and the salary slip printed.

## 13. Phase 3: inventory and accounting

- Purchase: supplier, items, quantity, rate. Stock increases; accounts post.
- Sale: when an item is accepted by the kitchen, its recipe reduces stock; a void asks whether stock was used. **[Proposed]**
- Count: staff enter counted stock; the difference is posted with a reason.
- Sales, payments, purchases and salary post to accounts automatically. Manual entries need a reason.
- Day end: cash and bank balances are matched with the day book.

## 14. Phase 4: online payment, delivery, reservations, loyalty

- **Online payment:** customer chooses a gateway, pays, returns; the server checks with the gateway before marking paid.
- **Delivery:** order with address, accept, prepare, assign staff, out for delivery, delivered, payment.
- **Reservation:** request, staff confirms with table and time, arrival becomes a visit, or no-show.
- **Loyalty:** logged-in customer earns on a paid bill, redeems on a later bill; cancellation reverses points.

## 15. Phase 5: offline

1. Staff device loses internet and shows an **Offline** banner.
2. Waiter saves an order; it is marked **Not sent**, and the waiter informs the kitchen directly.
3. On reconnection each saved order is sent once.
4. If refused (table closed, item sold out), it stays listed with the reason until the waiter resolves it.
