# API

Database functions called with `supabase.rpc()`. Data fields are defined in [FIELDS.md](FIELDS.md).

## Conventions

- Names are `snake_case`; parameters are prefixed `p_` in SQL.
- Branch is taken from the record whenever possible, never trusted from the client.
- Every function: check sign-in, check role or membership, check module setting, validate input, lock if needed, change, audit.
- Owner may do everything a Manager may, in every branch. Manager is limited to own branch.
- Errors are raised with a code from the table at the end. The app shows an English message for each.
- Short names: **O** owner, **M** manager, **W** waiter, **K** kitchen, **R** reception, **A** accountant, **D** delivery, **Member** customer or guest of that visit.

## Session and reading

| Function | Who | Input | Returns / rules |
|---|---|---|---|
| `get_me` | Signed in | | Staff roles and branches, or customer's active visits |
| `get_table_board` | Signed in | branch_id | Tables with status. Staff also get visit summary by role. Others get status and their own visit only |
| `get_menu` | Staff of branch, Member | branch_id | Active categories and items |
| `get_table_by_code` | Signed in | table_code | Branch, table label, status, caller's own visit |
| `get_visit` | Member, O M W R | visit_id | Visit and items. Bills only for Member, O M R |
| `get_kitchen_board` | O M K | branch_id | Tables, items, notes, waiting time. **No prices, no customer phone** |
| `get_reception_board` | O M R | branch_id | Table-wise totals and bill state |

## Booking

| Function | Who | Input | Rules | Errors |
|---|---|---|---|---|
| `request_booking` | Non-anonymous customer | table_code | Self-booking on. Returns own active visit if one exists | TABLE_NOT_AVAILABLE, MODULE_OFF |
| `withdraw_booking` | Member | visit_id | Only `requested` | INVALID_STATE |
| `accept_booking` | O M W | visit_id | `requested` and not expired | INVALID_STATE, EXPIRED |
| `decline_booking` | O M W | visit_id, reason? | Only `requested` | INVALID_STATE |
| `create_guest_visit` | O M W | table_id, guest_name, guest_phone? | Returns visit_id, token_no, guest_token (shown once) | TABLE_NOT_AVAILABLE |
| `claim_guest_visit` | Any signed in, incl. anonymous | guest_token | Link not revoked, visit active. Adds membership | LINK_INVALID |
| `reissue_guest_link` | O M W | visit_id, revoke_old | Returns a new token. If `revoke_old`, earlier links and their members lose access | INVALID_STATE |
| `release_visit` | O M W | visit_id, reason | No pending or billable items | HAS_ITEMS |

## Ordering and items

| Function | Who | Input | Rules | Errors |
|---|---|---|---|---|
| `place_order` | Member (visit `open`), O M W R | visit_id, items[{menu_item_id, quantity, note?}], client_request_id, note? | 1 to 50 lines. Server copies name and price. All or nothing | INVALID_STATE, ITEM_UNAVAILABLE |
| `cancel_item` | Member, O M W R | item_id | Only `pending` | NOT_PENDING |
| `accept_items` | O M K | item_ids[] | Changes only `pending`; returns changed and skipped ids | |
| `reject_item` | O M K | item_id, reason | Only `pending` | NOT_PENDING |
| `mark_items_ready` | O M K | item_ids[] | Only `preparing` | |
| `mark_items_served` | O M W | item_ids[] | Only `ready` | |
| `void_item` | O M | item_id, reason | `preparing`, `ready` or `served`, not on an active bill | ALREADY_BILLED |

## Billing

| Function | Who | Input | Rules | Errors |
|---|---|---|---|---|
| `preview_bill` | O M R | visit_id, lines?, discount? | Calculation only | |
| `create_bill` | O M R | visit_id, lines?, discount?{type, value, reason}, buyer?, external_bill_ref? | Visit `open` or `billing`; a `closed` visit only for O M after a credit note. No pending items. Kind, rate and number set by server. Discount within role limit. Partial lines need split by item | PENDING_ITEMS, NOTHING_TO_BILL, DISCOUNT_LIMIT, MODULE_OFF |
| `mark_bill_printed` | O M R | bill_id | Returns copy number | |
| `record_payment` | O M R | bill_id, method, amount_paisa, reference?, client_request_id | Method enabled; not above balance. Unless split by amount is on, the amount must equal the balance | OVERPAYMENT, MODULE_OFF |
| `reverse_payment` | O M | payment_id, reason | Not after visit closed, except by credit note flow | INVALID_STATE |
| `cancel_bill` | O M R | bill_id, reason | Estimate only, no active payment. Visit returns to `open` if no other active bill | HAS_PAYMENT, USE_CREDIT_NOTE |
| `issue_credit_note` | O M | bill_id, reason, refund?{method, amount_paisa} | Invoice only, once | INVALID_STATE |
| `close_visit` | O M R | visit_id, force_reason? | All billable items billed and bills paid; `force_reason` for O M only, which also cancels pending items. Releases tables and guest access | UNPAID |

A repeated `client_request_id` in `record_payment` records one payment.

## Tables

| Function | Who | Input | Rules |
|---|---|---|---|
| `change_table` | Roles in setting | visit_id, from_table_id, to_table_id | Target available, same branch |
| `merge_visits` | Roles in setting | source_visit_id, target_visit_id | Both `open`, no active bill. Source ends as `cancelled` with reason "merged" |

## Administration

| Function | Who | Rules |
|---|---|---|
| `save_branch` | O | Adding a second branch needs multi-branch on |
| `set_branch_active` | O | No active visit to deactivate; one branch stays active |
| `set_multi_branch` | O | Off only when one branch is active |
| `set_billing_registration` | O | branch_id, type, tax_number, vat_rate. Applies to new bills |
| `set_official_invoicing` | O | Enabling needs tax_number and permission_reference. Enable only after IRD listing and tax office permission |
| `save_setting` | O; M for permitted branch keys | Validates config per key. Manager keys: self_booking, printer, table_change_merge **[Proposed]** |
| `save_table`, `regenerate_table_code` | O M | New code makes the printed QR useless |
| `save_menu_category`, `save_menu_item` | O M | |
| `set_item_availability` | O M K | Sold out / available |
| `copy_menu` | O | Into an empty menu only |
| `save_staff_roles`, `set_staff_active` | O M | Manager cannot grant owner or manager, or touch other branches |

Server actions (need the secret key): `createStaff`, `resetStaffPassword`. They check the caller with the same rules.

## Reports

| Function | Who | Input |
|---|---|---|
| `report_sales` | O M A | branch_id or all (O), from, to, group_by (`day`, `item`, `staff`, `method`) |
| `report_exceptions` | O M A | Cancelled, rejected, voided, discounts, forced closes, reversed payments |

## HTTP routes

| Route | Purpose | Security |
|---|---|---|
| `POST /api/hooks/send-sms` | Supabase Send SMS hook to the Nepal SMS provider | Verify hook signature; Nepal numbers only; rate limit |
| `GET /auth/callback` | Google sign-in return | Allow only same-site return paths |
| `POST /api/payments/<gateway>` (Phase 4) | Gateway callback | Verify with the gateway; idempotent |

## Later phases

| Phase | Functions |
|---|---|
| 2 | `save_employee`, `mark_attendance`, `request_leave`, `decide_leave`, `save_advance`, `generate_salary`, `approve_salary`, `pay_salary` |
| 3 | `save_stock_item`, `save_supplier`, `record_purchase`, `record_wastage`, `record_stock_count`, `save_recipe`, `record_expense`, `post_journal`, accounting reports |
| 4 | `start_online_payment`, `confirm_online_payment` (server only), `create_delivery_order`, `update_delivery`, `request_reservation`, `decide_reservation`, `redeem_points` |
| 5 | No new order function; `place_order` with the saved `client_request_id` |

Document each one fully here before building it.

## Error codes

`NOT_SIGNED_IN`, `FORBIDDEN`, `NOT_FOUND`, `VALIDATION`, `MODULE_OFF`, `INVALID_STATE`, `TABLE_NOT_AVAILABLE`, `EXPIRED`, `LINK_INVALID`, `ITEM_UNAVAILABLE`, `NOT_PENDING`, `HAS_ITEMS`, `ALREADY_BILLED`, `PENDING_ITEMS`, `NOTHING_TO_BILL`, `DISCOUNT_LIMIT`, `OVERPAYMENT`, `HAS_PAYMENT`, `USE_CREDIT_NOTE`, `UNPAID`, `RATE_LIMITED`
