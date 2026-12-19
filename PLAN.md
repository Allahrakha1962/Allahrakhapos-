# Allah Rakha POS — Product roadmap

Allah Rakha POS is the billing, inventory and records system for Allah Rakha restaurant. The product is being built in milestones, starting with the screens staff and owners use every day and then connecting them to real data, accounts and devices.

## Milestone 1 — Product surface ✅

Branded, clickable screens running on sample data from `src/data/fixtures.ts`:

- Landing page (`/`) describing the product, with an install-on-phone button.
- Sign-in (`/login`) with separate Owner and Staff roles (preview PINs, stored in the browser).
- Billing (`/pos`): counters for Chinese, dinner, rice, roti, soft drinks, water bottles, Sev Mamra and parcel; search across every counter; table seating board; dedicated parcel queue with token numbers; bill types for regular, credit, complimentary and police record; discounts; cash/UPI/card; stock checks; 80 mm printed bill with reprint.
- Sev Mamra weighing counter: 100 g – 15 kg at ₹400/kg, by slider, presets, kg or rupee amount.
- Back office (`/owner`, owners only): today's sales by counter, inventory, staff attendance, vendor payments, credit customers, police records and complimentary orders.
- Installable web app (manifest + service worker).

## Milestone 2 — Data model and persistence (partly done)

Done: sample data removed; items, Sev Mamra stock, stock-in entries, vendors with bills/payments, staff attendance, credit/police/complimentary records and bills are saved in Netlify Database, with an "Add new" bar in the back office. Still to do: shared running orders and dining tables in the database.


Move every fixture into Netlify Database (Postgres via Drizzle, schema in `db/schema.ts`):

- `counters`, `menu_items` (price, veg, counter, stock, reorder level), `sev_mamra_stock`.
- `dining_tables`, `orders` (table or parcel, token, status), `order_lines` (qty or weight in grams).
- `bills` with sequential bill numbers, bill type, payment mode, discount, party name/detail; `bill_lines` snapshot of names and prices.
- `staff`, `attendance` (date, check-in, check-out, status).
- `vendors`, `vendor_bills`, `vendor_payments`.
- `credit_accounts`, `credit_ledger` (credit bills in, settlements out).
- Police and complimentary records come from `bills` filtered by bill type, so there is one source of truth.

## Milestone 3 — Role-based accounts

- Netlify Identity with `owner` and `staff` roles replacing the preview PINs.
- Owner can invite staff, reset access and deactivate accounts.
- Server-side role checks on every server function; `/owner` and price/stock edits are owner-only.
- Optional quick-switch PIN per staff member on shared counter tablets.

## Milestone 4 — Live billing (partly done: shared running orders, live table board, dining-ended pop-ups, bill history with reprint)

- Server functions to open orders, add/remove lines, and settle bills in one transaction (bill number, stock decrement, credit ledger entry).
- Running table and parcel orders shared across devices, so a waiter's phone and the cashier's counter see the same bill.
- Bill history with search by bill number, table, customer; void/re-print with owner approval.

## Milestone 5 — Bill printer and kitchen tickets (partly done: direct Bluetooth ESC/POS printing for EX58B, 58/80 mm paper width)

- Keep browser printing (works with any installed thermal printer) and add direct ESC/POS printing over USB, Bluetooth or network printers.
- Kitchen order tickets (KOT) per counter: Chinese, dinner, rice and roti each get only their own items.
- Printer settings: paper width (58/80 mm), header/footer text, GSTIN, logo, copies.

## Milestone 6 — Inventory management

- Owner menu editor: add/edit dishes, prices, counters, availability.
- Stock-in entries linked to vendor bills; Sev Mamra stock in kg.
- Low-stock alerts on the dashboard and daily stock report.

## Milestone 7 — Staff, vendors and credit workflows

- Staff self check-in/out, monthly attendance sheet and export.
- Vendor payments with partial amounts, due dates and statements.
- Credit customer statements, partial settlements and reminders.

## Milestone 8 — Reports and closing (partly done: filtered date-range reports with CSV export)

- Daily closing: cash/UPI/card totals, counter-wise sales, Sev Mamra kg sold, credit given, complimentary and police totals.
- Date-range reports with CSV/PDF export.

## Milestone 9 — Mobile polish and offline billing

- PNG app icons and splash screens for all devices.
- Offline billing queue that syncs when the connection returns.
