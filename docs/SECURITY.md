# SECURITY

Never put passwords, keys, tokens or real customer data in this repository.

## 1. What must be protected

Money records, customer name and phone, staff accounts and salary, bills and audit logs, server keys.

## 2. Access matrix

| Data | Customer / Guest | Waiter | Kitchen | Reception | Accountant | Manager | Owner |
|---|---|---|---|---|---|---|---|
| Table status | View | View | View | View | No | View | View |
| Orders | Own visit | Branch | Branch, no prices | Branch | Reports | Branch | All |
| Bills, payments | Own visit | No | No | Branch | View | Branch | All |
| Menu | View | View | Sold out only | View | No | Edit | Edit |
| Staff | No | No | No | No | No | Branch, limited | All |
| Salary (Phase 2) | No | Own | Own | Own | Branch | View | All |
| Settings | No | No | No | No | No | Limited | All |

## 3. Database rules

- Row level security on every table, no direct client policies. Access only through checked functions.
- `security definer` functions set an empty `search_path`, use full names, and revoke default execute from `public`.
- Anonymous users are `authenticated`; check membership or staff role every time.
- Role and `is_active` are read from the database on each call, never from user-editable metadata.
- Audit logs and stock or point ledgers allow insert only.
- Bills are never deleted. Corrections follow [FLOW.md](FLOW.md) section 8.3.

## 4. Guest and table QR

| Risk | Control |
|---|---|
| Guessing a guest link | Random token of at least 32 bytes; only its hash is stored |
| Token appearing in server logs | Put it after `#` in the URL; the page sends it in the request body and then removes it from the address bar |
| Old QR reused | Access ends with the visit; reissue revokes earlier links and members |
| Photo of a table QR | It only allows a request; a waiter must accept |
| Request spam | One active request per customer, expiry, rate limit |
| Anonymous account abuse | CAPTCHA and rate limits on anonymous sign-in; clean up old anonymous users |

## 5. Login

- OTP: short expiry, limited attempts, resend delay, per-number and per-IP limits, Nepal numbers only, spending alert at the SMS provider.
- SMS hook: verify the signature; never log the OTP.
- Staff: strong initial password changed at first login, attempt limits, immediate removal on disable.
- Owner and Manager: multi-factor authentication **[Proposed]**.
- Redirect after login only to paths of this site.

## 6. Money and billing integrity

- Server takes prices and rates and calculates totals.
- Discount limits by role; discounts, voids, reversals and forced closes need a reason and appear in the exceptions report.
- Registration type cannot be chosen per bill; changes are logged.
- Numbers are sequential and not reused.
- Online payment counts only after server verification, once per gateway reference.

## 7. Secrets and app

- Secret key only on the server; never in a `NEXT_PUBLIC_` variable.
- `.env*` is ignored by Git. If a secret is committed or leaked, rotate it at once.
- Validate all input on the server. Escape notes and names when displayed and printed.
- Send security headers (content security policy, no framing, HTTPS only).
- Keep dependencies updated.

## 8. Privacy

Collect only name and phone for guests, and phone optional. Show customer phone only to staff who need it. Agree with the restaurant how long customer data is kept.

## 9. Backup and incidents

- Daily backup; tested restore.
- If something goes wrong: disable the account or key, preserve logs, find affected data, restore if needed, inform the restaurant owner, record the fix.

## 10. Before going live

- [ ] Tests prove each role and branch cannot reach other data, including by direct function calls
- [ ] Anonymous user without membership can read nothing
- [ ] No table is readable with the publishable key
- [ ] Private realtime channels reject outsiders; public channels are disabled
- [ ] Production keys differ from development; no test accounts or test OTP numbers
- [ ] Restore practised
- [ ] Tax, invoicing and data-location requirements confirmed in writing

Report a security problem privately to the developer, not in a public issue.
