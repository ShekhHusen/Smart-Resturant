# DESIGN: Screens and interface rules

Clickable prototype: [design/prototype.html](../design/prototype.html). Download it and open it in a browser; the bar at the top switches between Customer, Guest, Waiter, Kitchen, Reception, Owner settings and Bill print. It uses fake data and is not the product code.

## 1. Rules **[Proposed]**

- English only.
- Simple, fast screens. Small, readable text; no unnecessary bold or sub-headings.
- Three colours and one font combination, all changed from `styles/theme.css`.
- Works on phone, tablet and computer.
- Never show status by colour alone; always show the word too.

## 2. Theme

| Variable | Use |
|---|---|
| `--color-text` | Text and borders |
| `--color-background` | Page and cards |
| `--color-accent` | Buttons, links, active and booked states |
| `--font-body`, `--font-heading` | Font combination |

Tints are made from these three with `color-mix`. Text size: 14px base, inputs 16px so phones do not zoom. Touch targets at least 44px.

| Width | Layout |
|---|---|
| Under 600px | One column, bottom action bar, popups full screen; 3 table tiles per row |
| 600 to 1024px | 4 to 5 tiles per row |
| Over 1024px | 6 or more tiles, popup centred |

## 3. Table tile (shared)

| Status | Look | Text |
|---|---|---|
| Available | Plain with thin border | "Available" |
| Requested | Dashed accent border | "Requested" |
| Booked | Accent fill | "Booked" |

Tile shows the table label. Staff tiles add role details: waiter (name, ready count), kitchen (pending count, waiting minutes), reception (amount, bill state). A toggle filters the grid by status.

## 4. Screens

| Route | User | Content | Main actions |
|---|---|---|---|
| `/login` | Customer | Google, phone and OTP | Log in |
| `/t/<code>` | Customer | Table name, status | Request table, withdraw |
| `/g` | Guest | Opens the visit | none |
| `/visit/<id>` | Member | Menu, cart, order summary with item status, bill | Order, cancel pending |
| `/staff/login` | Staff | Username, password | Log in |
| `/waiter` | Waiter | Table grid, booking requests, ready items | Accept, decline, book, show QR, order, served, release |
| `/kitchen` | Kitchen | Table grid, popup | Accept, accept all, reject, ready, sold out |
| `/reception` | Reception | Table summary, billing popup | Discount, split, create bill, pay, print, close, change, merge |
| `/admin/branches` | Owner | Branch list (multi-branch on) | Add, edit, deactivate |
| `/admin/tables` | Owner, Manager | Tables | Add, edit, print QR |
| `/admin/menu` | Owner, Manager | Categories, items | Add, edit, sold out, copy |
| `/admin/staff` | Owner, Manager | Staff and roles | Add, disable, reset password |
| `/admin/settings` | Owner, Manager | All settings | Turn on or off, configure |
| `/admin/reports` | Owner, Manager, Accountant | Sales and exceptions | Filter, print, export |

A branch selector shows in the header only when multi-branch is on and the user has more than one branch.

Later phases add `/admin/employees`, `/admin/attendance`, `/admin/salary`, `/admin/inventory`, `/admin/accounts`, `/admin/reservations`, `/delivery`.

## 5. Popups

- **Waiter:** guest details, then token number and a large QR.
- **Kitchen:** items grouped by status, note under each item, large Accept button.
- **Reception:** items (quantity, rate, amount), discount, service charge, VAT, total, payments, balance.
- Destructive actions (cancel, reject, void, release, close) ask for confirmation; reason where the rule needs it.

## 6. Every screen handles

| State | Show |
|---|---|
| Loading | Skeleton, keeps layout |
| Empty | One line saying what to do next |
| Error | Plain message and Retry |
| Disconnected | Banner "Reconnecting"; actions that need the server are disabled |
| Saving | Button disabled until the reply |

## 7. Wording

Use the same words everywhere: Available, Requested, Booked, Pending, Preparing, Ready, Served, Cancelled, Rejected, Voided. Money as `Rs. 1,118.70` with Nepali digit grouping for large amounts (`Rs. 1,00,000.00`).

## 8. Print

- Table QR card: restaurant, table label, QR, "Scan to book this table".
- Bill: 80mm by default, also 58mm and A4. Shows seller, tax number, number, AD and BS date, table, items, totals, payment.
- While official invoicing is off, **"ESTIMATE - Not a tax invoice"** is printed at top and bottom.
- Official invoice layout must follow the current IRD format; confirm before enabling.
