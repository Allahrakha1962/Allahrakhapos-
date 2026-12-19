# Allah Rakha POS

Restaurant billing system for **Allah Rakha — Family Restaurant & Sev Mamra Bhandar**. One screen bills every counter (Chinese, dinner, rice, roti, soft drinks, water bottles, Sev Mamra by weight and parcels), handles table seating and parcel orders, and prints bills for 80 mm thermal printers. Owners also get a back office for inventory, staff attendance, vendor payments, credit customers, police records and complimentary orders.

## Screens

| Path | What it does |
| --- | --- |
| `/` | Product landing page with install-on-phone button |
| `/login` | Owner / Staff sign-in (preview PINs: owner `1234`, staff `0000`) |
| `/pos` | Billing: counters, search (`/` shortcut), tables, parcels, Sev Mamra weighing counter, bill types, print |
| `/owner` | Back office (owners only): sales, inventory, attendance, vendors, credit, police & complimentary |

Sev Mamra is billed by weight from 100 g to 15 kg at ₹400 per kg.

## Tech

- TanStack Start (React 19, TanStack Router) on Netlify
- Tailwind CSS 4 + shadcn/ui components, lucide icons
- Installable web app (web manifest + service worker)
- Netlify Image CDN for the hero image

All data currently comes from `src/data/fixtures.ts` and lives in the browser while you use it.

## Run locally

```bash
pnpm install
netlify dev        # or: pnpm dev
```

## Roadmap

See [PLAN.md](PLAN.md). Next up: storing menu, orders, bills, staff, vendors and credit in Netlify Database, then real Owner/Staff accounts, shared live orders across devices, direct thermal printing with kitchen tickets, and reports.
