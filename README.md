# Axis POS

**Axis POS** is a cross-platform, local-first desktop Point of Sale (POS) and retail back-office management application built with **Tauri v2**, **React**, **TypeScript**, and **SQLite**.

It combines a fast cashier checkout experience with inventory management, supplier & customer tracking, financial reporting, granular role-based permissions, and peer-to-peer LAN synchronization across multiple store terminals.

---

## Key Features

### Point of Sale & Register Operations
- **POS Checkout (`/pos`) & Payments (`/payment`)**: Fast product search, barcode support, customer assignment, promotions/discounts, and multi-tender payment processing.
- **Open Sales & Sales History (`/open-sales`, `/sales-history`)**: Hold/resume open orders, review completed transactions, and process refunds.
- **Cash Drawer & End of Day (`/cash-in-out`, `/end-of-day`)**: Track cash-in/cash-out movements and perform end-of-day register reconciliations.
- **Credit Payments (`/credit-payments`)**: Manage and settle customer credit balances.

### Back-Office & Inventory Management (`/dashboard`)
- **Products & Price Lists (`/dashboard/products`, `/dashboard/price-lists`)**: Organize products in hierarchical groups, manage barcodes, print price tags (`/price-tags`), calculate moving average prices (`/moving-average-price`), and sort catalog layouts (`/sorting`).
- **Stock & Documents (`/dashboard/stocks`, `/dashboard/documents`, `/documents`)**: Track stock quantities, stock logs, adjustments, write-offs, receiving, and commercial documents with customizable PDF generation (`@react-pdf/renderer`, `jspdf`).
- **Customers, Suppliers & Promotions (`/dashboard/customer-supplies`, `/dashboard/promotions`)**: Manage customer/supplier directories, CSV/Excel imports, and promotional rules.
- **Reporting & Analytics (`/dashboard/reporting`)**: Interactive charts (`recharts`) and exportable reports (`xlsx`, PDF).
- **Users, Security & Activity Logs (`/dashboard/users-security`, `/dashboard/activity-log`)**: Role-based access control (`accessLevel` & fine-grained permissions) and audit logging across actions.
- **Store Configuration**: Company profile (`/dashboard/company`), tax rates (`/dashboard/tax-rates`), payment types (`/dashboard/payment-types`), countries (`/dashboard/countries`), and application settings (`/settings`).

### Local-First Architecture, LAN Sync & Data Portability
- **Embedded SQLite with Drizzle ORM**: Stores data locally in `data.db` (`WAL` mode, foreign keys enforced) via `tauri-plugin-sql` and `drizzle-orm/sqlite-proxy`, with automatic migration reconciliation on startup.
- **Multi-Terminal LAN Sync**: Built-in Rust sync server (`axum` HTTP + WebSockets) with automatic local network discovery (`mdns-sd`) and SQLite trigger-based change tracking (`sync_queue`) so multiple cashier terminals can sync with a host terminal over LAN without requiring cloud connectivity.
- **Database Backup**: Consistent live database export via SQLite `VACUUM INTO`.
- **Aronium `.bak` Import (Windows)**: Built-in helper to restore and migrate data from Aronium SQL Server `.bak` backups using SQL Server LocalDB / `sqlcmd`.
- **Auto-Updates**: Integrated `tauri-plugin-updater` checking GitHub Releases for signed updates.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Desktop Shell & Backend** | Tauri v2, Rust, `rusqlite`, `axum` (HTTP + WebSocket), `tokio`, `mdns-sd` |
| **Frontend** | React 19, TypeScript, Vite 7, React Router v7 |
| **UI & Styling** | Tailwind CSS v4, Radix UI / Base UI / shadcn/ui, Lucide Icons, Recharts |
| **State & Data Fetching** | Redux Toolkit, TanStack React Query, Formik |
| **Database & ORM** | SQLite (`tauri-plugin-sql`), Drizzle ORM, Drizzle Kit |
| **Documents & Export** | `@react-pdf/renderer`, `jspdf`, `jspdf-autotable`, `xlsx` |

---

## Prerequisites

Before running or building Axis POS locally, make sure you have:

1. **Node.js** (v22 recommended, matching CI) and **npm**
2. **Rust** (stable toolchain via [rustup](https://rustup.rs/))
3. **Tauri v2 system dependencies** for your OS — see the [Tauri Prerequisites Guide](https://v2.tauri.app/start/prerequisites/) (Xcode Command Line Tools on macOS; Microsoft C++ Build Tools & WebView2 on Windows; `webkit2gtk` and build essentials on Linux)
4. *(Optional, Windows only)* **SQL Server LocalDB / `sqlcmd`** if testing Aronium `.bak` database imports

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/chibyk1000/axis-pos.git
   cd axis-pos
   ```

2. **Install frontend dependencies**
   ```bash
   npm install
   ```

3. **Run in development mode**
   ```bash
   npm run tauri dev
   ```
   This starts the Vite dev server on `http://localhost:1420` and launches the Tauri desktop window.

   > To run only the Vite frontend (without the Tauri native runtime), use `npm run dev`. Note that database and Rust Tauri commands require the Tauri shell (`npm run tauri dev`).

4. **Type-check and build the frontend**
   ```bash
   npm run build
   ```

5. **Build a production desktop bundle**
   ```bash
   npm run tauri build
   ```

---

## Project Structure

```text
axis-pos/
├── .github/workflows/       # GitHub Actions release build (macOS & Windows)
├── public/                  # Static public assets
├── src/
│   ├── components/          # UI primitives (ui/), product drawers, settings, sync status
│   ├── db/
│   │   ├── database.ts      # Tauri SQLite connection, PRAGMAs, and Drizzle instance
│   │   ├── migrate.ts       # Database migration helpers
│   │   └── schema/          # Drizzle SQLite table definitions
│   ├── helpers/             # Image handling, updater, DB reset, Aronium importer
│   ├── hooks/               # Custom hooks, Redux hooks, sync hook, data controllers
│   ├── layouts/             # Dashboard layout shell
│   ├── lib/                 # Auth, security/permissions, activity log, PDF branding, utils
│   ├── pages/               # POS views and back-office dashboard routes
│   ├── providers/           # Auth, Redux, and Theme context providers
│   ├── store/               # Redux Toolkit slices
│   ├── App.tsx              # Route definitions, permission guards, and app startup
│   └── main.tsx             # React entry point
├── src-tauri/
│   ├── capabilities/        # Tauri v2 capability permissions
│   ├── icons/               # App icons for desktop & mobile targets
│   ├── migrations/          # SQLite migration files generated via Drizzle Kit
│   ├── src/
│   │   ├── commands/        # Tauri commands (backup export, SQL Server / .bak import, greet)
│   │   ├── sync_server/     # Embedded Axum HTTP/WS server, mDNS, and SQLite sync triggers
│   │   ├── lib.rs           # Tauri builder, plugin setup, migration registration & repair
│   │   └── main.rs          # Desktop binary entry point
│   ├── Cargo.toml           # Rust dependencies
│   └── tauri.conf.json      # Tauri config, bundle settings, and updater config
├── drizzle.config.ts        # Drizzle Kit config (schema -> src-tauri/migrations)
├── package.json             # Scripts and frontend dependencies
├── tsconfig.json            # TypeScript configuration
└── vite.config.ts           # Vite configuration (port 1420 for Tauri)
```

---

## Database & Migrations

- Schema definitions live in `src/db/schema/` and are configured in `drizzle.config.ts` (`dialect: "sqlite"`, output directory `src-tauri/migrations/`).
- Migrations are embedded into the Rust binary in `src-tauri/src/lib.rs` (`MIGRATIONS`) and executed via `tauri-plugin-sql` against `sqlite:data.db`.
- On startup, `reconcile_sqlx_migrations` in `src-tauri/src/lib.rs` repairs `_sqlx_migrations` metadata if needed and `setup_database_triggers` ensures LAN sync triggers are attached.

---

## Releases & CI

Tagging a commit with `v*` (e.g., `v2.1.1`) triggers `.github/workflows/main.yml`, which builds signed Tauri release artifacts and generates `latest.json` for the in-app updater on **macOS** and **Windows**.

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for development setup instructions, database migration rules, code conventions, and pull request guidelines.
