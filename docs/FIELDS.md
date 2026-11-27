# FIELDS: Data model

PostgreSQL. This file defines what to store; SQL migrations implement it.

## Conventions

- Every table has `id uuid` primary key and `created_at timestamptz` unless a different key is shown. Editable tables also have `updated_at`.
- Money: `bigint` in **paisa**, column name ends in `_paisa`. Never floating point.
- Rates: `numeric(5,2)` percent. Quantities of sold items: positive integer.
- Time: `timestamptz` in UTC, shown in Asia/Kathmandu. Business date is the Kathmandu date.
- Branch data carries `branch_id`.
- Records used by history are deactivated, not deleted.
- `?` after a name means optional.
- Fixed values are enforced with check constraints or enums.

## Phase 1

### businesses (one row)
| Field | Type | Rule |
|---|---|---|
| name | text | |
| multi_branch_enabled | boolean | default false |

### branches
| Field | Type | Rule |
|---|---|---|
| business_id | uuid | |
| name | text | unique in business |
| address?, phone? | text | |
| is_active | boolean | |
| registration_type | `vat` / `pan` | |
| tax_number? | text | required before official invoicing |
| vat_rate | numeric(5,2) | default 13.00; used only when `vat` |
| official_invoicing_enabled | boolean | default false |
| permission_reference? | text | required to enable official invoicing |

### module_settings
| Field | Type | Rule |
|---|---|---|
| branch_id? | uuid | null for business-level keys |
| key | text | see table below |
| enabled | boolean | |
| config | jsonb | validated by `save_setting` |

Unique on (`branch_id`, `key`), including the null branch.

| Key | Level | Config | Default | Phase |
|---|---|---|---|---|
| self_booking | branch | `expiry_minutes` | on, 5 | 1 |
| discounts | branch | `max_percent` per role | off | 1 |
| service_charge | branch | `rate`, `order_types` | off | 1 |
| split_bill | branch | `by_item`, `by_amount` | off | 1 |
| table_change_merge | branch | `roles` | off | 1 |
| payments | branch | `cash`, `card`, `qr` | cash on | 1 |
| printer | branch | `width` (`58mm`, `80mm`, `A4`) | 80mm | 1 |
| login_methods | business | `google`, `phone_otp`, `sms_provider` | both on | 1 |
| employees | branch | attendance, leave, salary parts, deductions | off | 2 |
| inventory | branch | units, low-stock level | off | 3 |
| accounting | business | fiscal year, opening date | off | 3 |
| online_payment | branch | gateways (no secrets) | off | 4 |
| delivery | branch | areas, charges | off | 4 |
| reservations | branch | time slots, advance | off | 4 |
| loyalty | business | earn rate, redeem rate, expiry | off | 4 |
| offline_mode | branch | none | off | 5 |

### profiles (customers)
| Field | Type | Rule |
|---|---|---|
| user_id | uuid | primary key, auth user |
| display_name? | text | |
| phone?, email? | text | |

### staff
| Field | Type | Rule |
|---|---|---|
| user_id | uuid | unique, auth user |
| full_name | text | |
| username | text | unique, lower case |
| phone? | text | |
| is_active | boolean | inactive staff lose access at once |

### staff_roles
| Field | Type | Rule |
|---|---|---|
| staff_id | uuid | |
| role | `owner`, `manager`, `waiter`, `kitchen`, `reception`, `accountant`, `delivery` | |
| branch_id? | uuid | null only for `owner` |

Unique on (`staff_id`, `role`, `branch_id`). At least one active owner must remain.

### dining_tables
| Field | Type | Rule |
|---|---|---|
| branch_id | uuid | |
| label | text | unique in branch |
| seats? | int | |
| public_code | text | unique random, printed in the table QR |
| sort_order | int | |
| is_active | boolean | cannot deactivate while in a visit |

### menu_categories
`branch_id`, `name` (unique in branch), `sort_order`, `is_active`.

### menu_items
| Field | Type | Rule |
|---|---|---|
| branch_id | uuid | |
| category_id | uuid | same branch |
| name | text | |
| description?, photo_path? | text | |
| price_paisa | bigint | >= 0, before VAT |
| is_available | boolean | false = sold out |
| is_active | boolean | |
| sort_order | int | |

### visits
| Field | Type | Rule |
|---|---|---|
| branch_id | uuid | |
| order_type | `dine_in`, `delivery` | delivery from Phase 4 |
| status | `requested`, `open`, `billing`, `closed`, `declined`, `expired`, `cancelled` | |
| source | `customer`, `waiter` | |
| token_no | int | per branch per business date |
| business_date | date | |
| customer_user_id? | uuid | logged-in customer |
| guest_name?, guest_phone? | text | |
| expires_at? | timestamptz | for `requested` |
| accepted_by?, accepted_at? | | staff |
| closed_by?, closed_at?, close_reason? | | |

### visit_tables
| Field | Type | Rule |
|---|---|---|
| visit_id, table_id | uuid | same branch |
| attached_at | timestamptz | |
| released_at? | timestamptz | set on change or visit end |

Unique index on `table_id` where `released_at is null`. This enforces one active visit per table.

### guest_links
`visit_id`, `token_hash` (unique; the token itself is never stored), `created_by`, `revoked_at?`.

### visit_members
| Field | Type | Rule |
|---|---|---|
| visit_id, user_id | uuid | unique pair |
| via | `owner`, `guest_link` | |
| guest_link_id? | uuid | access ends if the link is revoked |
| revoked_at? | timestamptz | |

Access is allowed only while the visit is `requested`, `open` or `billing`.

### orders
| Field | Type | Rule |
|---|---|---|
| visit_id, branch_id | uuid | |
| placed_by | uuid | auth user |
| placed_as | `customer`, `guest`, `staff` | |
| client_request_id | uuid | unique; a repeat returns the first order |
| note? | text | |

### order_items
| Field | Type | Rule |
|---|---|---|
| order_id, visit_id, branch_id | uuid | |
| menu_item_id | uuid | |
| item_name | text | copied at order time |
| unit_price_paisa | bigint | copied at order time |
| quantity | int | 1 to 99 |
| note? | text | up to 200 characters |
| status | `pending`, `preparing`, `ready`, `served`, `cancelled`, `rejected`, `voided` | |
| accepted_by?, accepted_at? | | |
| ready_at?, served_at?, served_by? | | |
| ended_by?, ended_at?, end_reason? | | cancel, reject, void |

### bills
| Field | Type | Rule |
|---|---|---|
| branch_id, visit_id | uuid | |
| kind | `estimate`, `invoice` | decided by the server |
| fiscal_year | text | e.g. `2083/84` |
| number | int | unique per branch, kind, fiscal year |
| status | `issued`, `paid`, `cancelled`, `credited` | |
| registration_type, vat_rate, service_charge_rate | | copied |
| seller_name, seller_address, seller_tax_number? | text | copied |
| buyer_name?, buyer_tax_number? | text | |
| subtotal_paisa, discount_paisa, service_charge_paisa, taxable_paisa, vat_paisa, total_paisa | bigint | calculated by the server |
| discount_reason? | text | |
| external_bill_ref? | text | paper bill number while official invoicing is off |
| bill_date_ad | date | |
| bill_date_bs | text | |
| issued_by | uuid | |
| print_count | int | |
| cancelled_by?, cancelled_at?, cancel_reason? | | |

Amounts and copied fields never change after insert.

### bill_lines
`bill_id`, `order_item_id`, `item_name`, `quantity`, `unit_price_paisa`, `line_total_paisa`. Across bills that are not cancelled or credited, billed quantity cannot exceed ordered quantity.

### credit_notes
`bill_id` (unique), `branch_id`, `fiscal_year`, `number`, `total_paisa`, `reason`, `issued_by`.

### payments
| Field | Type | Rule |
|---|---|---|
| bill_id, branch_id | uuid | |
| method | `cash`, `card`, `qr`, `online` | |
| amount_paisa | bigint | > 0; total cannot exceed the bill |
| reference? | text | no card numbers |
| client_request_id | uuid | unique; a repeat returns the first payment |
| received_by | uuid | |
| reversed_by?, reversed_at?, reverse_reason? | | reversed rows stay |

### number_counters
Key (`branch_id`, `scope`, `period`), `last_number`. Scope: `token` (period = date), `estimate`, `invoice`, `credit_note` (period = fiscal year). Updated under a row lock in the same transaction.

### audit_logs
`branch_id?`, `actor_user_id`, `action`, `entity`, `entity_id`, `before?` jsonb, `after?` jsonb, `created_at`. Insert only.

### bs_months
Key (`bs_year`, `bs_month`), `ad_start_date`, `days`. Used for BS dates and fiscal year. Load verified data and test the boundaries.

## Phase 2

| Table | Main fields |
|---|---|
| employee_profiles | staff_id, join_date, end_date?, designation, basic_salary_paisa, ssf, pf, tds settings |
| salary_components | staff_id, name, type (`allowance`, `deduction`), amount or percent |
| attendance | staff_id, branch_id, date, status (`present`, `absent`, `leave`), marked_by; unique per staff and date |
| leave_requests | staff_id, from_date, to_date, reason, status, decided_by |
| advances | staff_id, date, amount_paisa, balance_paisa |
| salary_runs | branch_id, bs_year, bs_month, status (`draft`, `approved`, `paid`), approved_by |
| salary_lines | run_id, staff_id, days, gross, allowances, deductions, advance, net, paid_at |

## Phase 3

| Table | Main fields |
|---|---|
| stock_items | branch_id, name, unit, low_level, is_active |
| suppliers | name, tax_number?, phone? |
| purchases, purchase_lines | supplier_id, date, bill_ref; item, quantity numeric(12,3), rate |
| stock_movements | item_id, quantity (+/-), reason (`purchase`, `sale`, `wastage`, `count`, `void`), source id; insert only |
| recipes | menu_item_id, stock_item_id, quantity |
| accounts | code, name, type, parent?, is_system |
| journal_entries, journal_lines | date, source, narration; account, debit, credit; each entry balances |
| expenses | branch_id, account_id, amount, paid_from, note |

## Phase 4

| Table | Main fields |
|---|---|
| online_payments | bill_id, gateway, gateway_ref (unique), amount, status, verified_at |
| delivery_orders | visit_id, name, phone, address, charge, assigned_to, status |
| reservations | branch_id, customer, time, people, table_id?, status, advance |
| loyalty_entries | customer_user_id, bill_id?, points (+/-), expires_at?; insert only |
