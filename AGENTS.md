# AGENTS.md

This document describes the project for developers and AI agents working on this codebase.

## Project Overview

Allah Rakha POS — restaurant billing for Allah Rakha (Family Restaurant & Sev Mamra Bhandar). Milestone 1 (the clickable product surface on sample data) is done. **Continue from [PLAN.md](PLAN.md)**: the next milestone moves the fixtures into Netlify Database, then adds Netlify Identity roles, live shared orders, direct printing, and reports.

Screens: `/` landing, `/login` owner/staff sign-in (preview PINs), `/pos` billing, `/owner` back office (owners only).

### Tech Stack

| Layer         | Technology                                          |
| ------------- | --------------------------------------------------- |
| Framework     | TanStack Start                                      |
| Frontend      | React 19, TanStack Router                           |
| Build         | Vite 8                                              |
| Styling       | Tailwind CSS 4, theme variables in `src/styles.css` |
| UI Components | shadcn/ui (Radix UI + Tailwind)                     |
| Toasts        | sonner                                              |
| Icons         | lucide-react                                        |
| Language      | TypeScript 6.0 (strict mode)                        |
| Deployment    | Netlify, via `@netlify/vite-plugin-tanstack-start`  |

## Directory Structure

```
├── public
│   ├── img/hero.png          # Generated hero photo; always serve via /.netlify/images?url=/img/hero.png&w=…&fm=webp
│   ├── icon.svg              # App icon (favicon, home-screen icon)
│   ├── manifest.webmanifest  # Installable app manifest (start_url /pos)
│   └── sw.js                 # Minimal service worker (installability only; no caching yet)
├── src
│   ├── data/fixtures.ts      # Fixed config only: counters, Sev Mamra pricing, tables, first parcel token, preview PINs
│   ├── lib/store.functions.ts # Server functions for items, stock, vendors & payments, staff & attendance, records, bills (Netlify Database)
│   ├── components
│   │   ├── app-header.tsx    # Header for signed-in screens: nav (Back office only for owners), install, sign out
│   │   ├── brand.tsx         # BrandMark / BrandName
│   │   ├── pos/              # Billing building blocks
│   │   │   ├── types.ts            # BillLine, Order, PrintedBill, BillType, totals helpers
│   │   │   ├── bill-panel.tsx      # Current bill: lines, bill type (regular/credit/complimentary/police), payment, discount, save & print
│   │   │   ├── sev-mamra-counter.tsx # Weight counter 100 g–15 kg @ ₹400/kg
│   │   │   ├── order-switcher.tsx  # Table seating board + parcel orders dialog
│   │   │   ├── receipt.tsx         # 80 mm thermal bill (preview + print); header/footer from bill slip settings
│   │   │   └── counter-icon.tsx    # Counter → lucide icon map
│   │   └── ui/               # shadcn/ui components
│   ├── lib
│   │   ├── format.ts         # formatINR, formatWeight
│   │   ├── session.ts        # Preview role session in localStorage (replace with Netlify Identity)
│   │   └── use-install-prompt.ts # Add-to-home-screen prompt
│   ├── routes
│   │   ├── __root.tsx        # HTML shell, metadata, fonts, manifest, SW registration
│   │   ├── index.tsx         # Landing page
│   │   ├── login.tsx         # Owner / Staff sign-in
│   │   ├── pos.tsx           # Billing screen; holds orders/stock state client-side
│   │   └── owner.tsx         # Back office tabs
│   └── styles.css            # Theme (emerald + saffron), fonts, print CSS for the bill printer
```

### Non-obvious decisions

- **Printing**: when a Bluetooth printer is paired (header Printer button, `src/lib/bluetooth-printer.ts`, Web Bluetooth), saved bills go straight to it as ESC/POS bytes from `src/lib/escpos.ts` (58 mm = 32 columns, 80 mm = 48). Otherwise `pos.tsx` portals `<Receipt>` into `<body>` as `.print-root` (with `data-paper`) and calls `window.print()`. Paper width (58 default, for the EX58B, or 80) is `bill_settings.paper_width`. Receipt font sizes for item names, prices, MRP and totals are the `.receipt__*` classes in `styles.css`. iPhone Safari has no Web Bluetooth and always uses the print dialog.
- **Live orders**: running table/parcel orders are rows in `running_orders`, written by `putOrder` (debounced) and polled every 3 s by `useLiveFeed` (`src/components/pos/live-feed.tsx`). Parcel tokens come from `openParcel` on the server. `saveBill` deletes the running order and, for tables, writes a `table_events` row; other devices show a "Dining ended" pop-up with table and total (the saving device shows its own straight away).
- **Reports**: back office "Reports" tab (`src/components/owner/sales-report.tsx`, `getSalesReport`) — date presets/range, bill type, payment, counter and search filters, daily breakdown, bill list with reprint and CSV export.
- **MRP**: optional `items.mrp`, copied onto bill lines and printed under the item.
- **Orders** are keyed by table id (`t1`, `f2`…) or parcel token (`P-105`). Menu lines use the item id as the line key (qty merges); Sev Mamra lines are one line per weighing with `weightGrams`.
- **Credit / complimentary / police** are bill types, not separate flows — payable is ₹0 and the party name is required. Back-office record lists should be derived from bills once persistence lands.
- **Backend**: Netlify Database (Postgres) and TanStack server functions, not Firebase/Supabase.
- **Data** lives in Netlify Database (Drizzle schema in `db/schema.ts`, migrations in `netlify/database/migrations`). There is no sample data; the owner adds items, stock, vendors, staff and records from the back-office "Add new" bar.
- **Bill slip** header (name, tagline, address, phone, GSTIN) and footer live in the single-row `bill_settings` table, edited from the back office "Bill slip" tab. No restaurant details are hardcoded; empty fields are left off the printed slip and shown as grey placeholders only in the back-office preview (`showPlaceholders`).
- **Plate sizes**: Rice and Chinese dishes (`PLATE_COUNTERS` in fixtures) can be sold as Half Plate and Full Plate. Prices live in `items.variants` (jsonb, validated by `src/lib/plates.ts`); `items.price` then holds the cheapest plate. Both sizes share the item's stock (one plate = 1). On the billing screen each size is its own bill line, keyed `<itemId>:<size>` and named `Dish · Half Plate`. Owners set sizes in "New item" or with the pencil (Edit prices) in Inventory.
- **Stock** decrements on the server only when a bill is saved (`saveBill`). Credit, police and complimentary bills also write a row to `records`; credit balances are `credit` minus `credit_payment` records, grouped by customer name. Vendor balances are `bill` minus `payment` entries; stock added with a vendor and cost adds a vendor bill.
- **Roles** are a localStorage preview (`useSession`). `/pos` and `/owner` redirect to `/login` when signed out; `/owner` shows an "Owners only" screen for staff. Replace with server-checked Netlify Identity roles.
- Fonts: Bricolage Grotesque (display), Figtree (body), JetBrains Mono (receipt, `font-receipt`).

`src/routeTree.gen.ts` is generated by the router plugin when the dev server or build runs. Don't edit it.

Shared framework skill source lives in `frameworks/tanstack-start-react/.claude/skills` in this repository, separate from the standalone starter. Consult the matching framework/Netlify skills when available in a generated app; don't assume the starter contains a `.claude` directory.

## Key Concepts

### File-Based Routing

Route files in `src/routes/` define pages and endpoints:

- `__root.tsx` wraps every page.
- `index.tsx` is `/`.
- `about.tsx` would be `/about`.
- `api.*.ts` files are server API endpoints. See the `tanstack-start-api-routes` skill.

### Theme Variables

Colors and corner radius are CSS variables in `src/styles.css` (`--background`, `--foreground`, `--primary`, `--secondary`, `--muted`, `--accent`, `--destructive`, `--border`, `--radius`, and more), with a second set under `.dark`. Tailwind exposes them as classes such as `bg-primary`, `text-muted-foreground`, and `border-border`.

Set these variables for the product before you build any page. In components, use the variable classes instead of raw colors like `bg-white` or `text-gray-600`, so the whole site changes when a variable changes.

### UI Components

Ready-made components are in `src/components/ui/`. Use them before writing your own, and restyle them through the theme variables or their variants. Add more with `npx shadcn add <name>`. Show a toast by calling `toast()` from `sonner`; the container is already mounted in `__root.tsx`. `TooltipProvider` is mounted there too, so `Tooltip` works anywhere without its own provider.

| Need               | Components                                                         |
| ------------------ | ------------------------------------------------------------------ |
| Actions and status | Button, Badge, Progress, Skeleton, Alert, Sonner                   |
| Forms              | Input, Textarea, Label, Checkbox, RadioGroup, Switch, Select, Form |
| Overlays and menus | Dialog, Sheet, Popover, DropdownMenu, Tooltip                      |
| Content and layout | Card, Tabs, Accordion, Separator, Table                            |

Use `Form` with React Hook Form and the Zod resolver. Start from `src/examples/validated-form.tsx`; it isn't mounted or connected to a backend. Its required `onSubmit` callback must reject on failure. See [the form pattern](docs/forms.md) for HTTP submission and error handling.

Use Sheet for a mobile menu and DropdownMenu for short action lists. Give Dialog and Sheet an accessible title and description. Pair Checkbox, RadioGroup, Switch, and inputs with visible labels. Reserve tables for tabular data and wrap them in their provided scroll container.

### Design Choices

Set the product's palette, heading/body fonts, and layout before building its screens. Use an explicit user design when supplied; otherwise choose defaults that fit the product. Keep Basic's placeholder until you replace it with the requested product.

- Set `--font-body` and `--font-heading` in `src/styles.css`. Use `font-display` for headings when the product needs a separate heading font.
- Use `max-w-content` for a page container and `max-w-reading` for long text. Keep consistent horizontal padding, such as `px-4 sm:px-6`, and a small repeated spacing scale, such as `gap-4`, `gap-6`, and `py-12`.
- Keep one main heading per page and a clear heading order. Use muted text for supporting copy, not essential low-contrast labels.
- Preserve focus rings. Give icon-only buttons an accessible name. Ensure actions work with a keyboard and on narrow screens.
- Use short color/opacity transitions. Add `motion-reduce:transition-none` or `motion-reduce:animate-none` when adding motion; don't make essential content depend on animation.
- Provide loading, empty, error, and success states for each data-driven screen. Skeletons should follow the shape of the content they replace.

### Routing and Server Data

Router types are registered in `src/router.tsx`, so use typed `Link` destinations and route parameters. The root route supplies the themed 404 page; the router's default error component supplies the safe retry/home page, including child-route SSR failures. Use `throw notFound()` for absent records; keep unexpected failures on the error path. See [routing conventions](src/routes/README.md).

Start with route loaders and server functions for server data. Validate server-function input with `.validator(...)`, keep secrets on the server, and handle HTTP failures before returning data. See [the data-fetching pattern](docs/data-fetching.md). Add TanStack Query only when client-side caching, mutations, or background refresh are needed.

### Browser Storage

Pages are rendered on the server first, where `window` and `localStorage` don't exist. Read `localStorage` inside `useEffect`, not during render or in a `useState` initializer, or the first render will differ from the server HTML and React will log a hydration error.

## Configuration Files

| File             | Purpose                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------ |
| `vite.config.ts` | Vite path aliases and Tailwind, Netlify, TanStack Start, React plugins                           |
| `tsconfig.json`  | Strict TypeScript, with the `@/*` alias for `src/*`                                              |
| `netlify.toml`   | Builds with `vite build`, publishes `dist/client`, dev server on port 8888 proxying Vite on 3000 |

## Development Commands

Use Node 22.13+ on the Node 22 line, Node 24, or Node 26+. The installed lint and test tools set this minimum alongside the framework.

```bash
npm run dev        # Start the Vite dev server on port 3000
npm run build      # Production build
npm run typecheck  # Type-check with tsc; the build doesn't
npm run lint       # Check TypeScript and React Hooks rules
npm run format:check # Check formatting
npm run format     # Format project files
npm test           # Run local form, control, and error page tests
npm run preview    # Preview the production build
```

## Conventions

- Components: PascalCase. Utilities and hooks: camelCase. Route files: kebab-case.
- Import from `src` with the `@/` alias.
- TypeScript fails on unused locals and parameters, so remove what you don't use.
- Use React hooks for state.
- Run the dev server or build once to generate route types before type-checking a fresh copy.
- Run build, typecheck, lint, format:check, and tests before reporting completion. Verify changed user flows locally; a passing build doesn't prove an interaction works.

## Application Name

Set the product's name and description in `src/routes/__root.tsx`:

- `siteName` is the page title and the title shown when the link is shared.
- `siteDescription` is the meta description and the description shown when the link is shared.

Then replace the placeholder heading and text in `src/routes/index.tsx`.
