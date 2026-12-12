# Contributing to Axis POS

Thank you for your interest in contributing to **Axis POS**! Whether you are fixing a bug, improving performance, updating documentation, or adding a new feature, this guide will help you get set up and follow the project's conventions.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Development Setup](#development-setup)
- [Project Architecture & Conventions](#project-architecture--conventions)
- [Working with Database Schemas & Migrations](#working-with-database-schemas--migrations)
- [Working with LAN Sync](#working-with-lan-sync)
- [Verification & Testing Checklist](#verification--testing-checklist)
- [Submitting a Pull Request](#submitting-a-pull-request)

---

## Code of Conduct

Be respectful, constructive, and collaborative in issues, discussions, and code reviews. Focus feedback on the code and user impact.

---

## Development Setup

### Prerequisites

- **Node.js 22** (recommended to match `.github/workflows/main.yml`) and **npm**
- **Rust** (`stable` toolchain via [rustup](https://rustup.rs/))
- **Tauri v2 OS dependencies** — follow the [Tauri Prerequisites](https://v2.tauri.app/start/prerequisites/) for macOS, Windows, or Linux
- **Recommended IDE**: [VS Code](https://code.visualstudio.com/) with the extensions listed in `.vscode/extensions.json`:
  - `tauri-apps.tauri-vscode`
  - `rust-lang.rust-analyzer`

### Local Setup

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/chibyk1000/axis-pos.git
   cd axis-pos
   ```

2. Install Node dependencies:
   ```bash
   npm install
   ```

3. Launch the desktop app in development mode:
   ```bash
   npm run tauri dev
   ```
   Vite serves the frontend on `http://localhost:1420` (`strictPort: true` in `vite.config.ts`) and ignores changes under `src-tauri/` while Tauri watches and recompiles Rust changes automatically.

---

## Project Architecture & Conventions

### Frontend (`src/`)

- **Path Aliases**: Use `@/` to import from `src/` (configured in `tsconfig.json` and `vite.config.ts`).
- **TypeScript Strictness**: `tsconfig.json` enforces `"strict": true`, `"noUnusedLocals": true`, and `"noUnusedParameters": true`. Keep types accurate and avoid leaving unused variables or imports.
- **Routing & Permissions**:
  - Routes are defined in `src/App.tsx` and lazy-loaded where appropriate.
  - Protected routes use `<RequireAuth>`, `<RequireCustomers>`, and `<RequirePermission permission="..." />`. If you add a new page or capability, define or reuse the appropriate `PermissionId` in `src/lib/security.ts`.
- **State & Data Layer**:
  - Database queries and mutations live in controller hooks under `src/hooks/controllers/` backed by **TanStack React Query** and **Drizzle ORM** (`src/db/database.ts`).
  - UI/workflow state (cart, active payment, filters, etc.) lives in Redux Toolkit slices under `src/store/`.
- **UI Components**:
  - Built with Tailwind CSS v4 (`@tailwindcss/vite`) and shadcn/ui (`components.json`, `new-york` style, `lucide` icons).
  - Reuse existing primitives in `src/components/ui/` rather than introducing duplicate custom controls.

### Rust Backend (`src-tauri/`)

- Keep Tauri IPC commands modular under `src-tauri/src/commands/` and register new commands in `tauri::generate_handler!` inside `src-tauri/src/lib.rs`.
- Platform-specific code (such as Windows SQL Server LocalDB / `sqlcmd` handling in `src-tauri/src/commands/sql_server.rs`) must be guarded with `#[cfg(target_os = "windows")]` so macOS and Linux builds stay green.
- Add any required Tauri plugin permissions to `src-tauri/capabilities/` following the principle of least privilege.

---

## Working with Database Schemas & Migrations

Axis POS uses **Drizzle ORM** for schema definition and **Tauri's SQL plugin** (`sqlx`) to run migrations at app startup. **Both sides must stay in sync** whenever you change the database schema:

1. **Edit the Drizzle schema** in `src/db/schema/` (and export new schema modules from `src/db/schema/index.ts`).
2. **Generate the SQL migration** into `src-tauri/migrations/`:
   ```bash
   npx drizzle-kit generate
   ```
3. **Register the migration in Rust (`src-tauri/src/lib.rs`)**:
   - Add the new `(version, description, include_str!("../migrations/<file>.sql"))` tuple to `MIGRATIONS` in `src-tauri/src/lib.rs`.
   - Add a detection case for the new `version` in `migration_effect_present(...)` in `src-tauri/src/lib.rs` so startup migration reconciliation (`reconcile_sqlx_migrations`) accurately detects whether the schema change is already applied.
4. **Never edit already-shipped migration files** in `src-tauri/migrations/`. Changing a shipped SQL file alters its SHA-384 checksum and will cause `tauri-plugin-sql` migration validation to fail on existing installations. Always create a new migration instead.

---

## Working with LAN Sync

The embedded sync server (`src-tauri/src/sync_server/mod.rs`) tracks table mutations via SQLite triggers (`setup_database_triggers`) into `sync_queue` and broadcasts updates over WebSockets.

- If you add a new table that should participate in multi-terminal sync, check `src-tauri/src/sync_server/mod.rs` to ensure triggers, snapshot serialization/application, and conflict handling account for it.
- Keep `PRAGMA foreign_keys = ON` and `ON DELETE CASCADE` relationships consistent across Drizzle schemas and sync operations.

---

## Verification & Testing Checklist

Before opening a pull request, verify your changes locally:

1. **Type-check & build the frontend**:
   ```bash
   npm run build
   ```
   (`npm run build` runs `tsc && vite build`.)

2. **Check & test the Rust backend**:
   ```bash
   cd src-tauri
   cargo check
   cargo test
   ```

3. **Run the full app and smoke-test affected flows**:
   ```bash
   npm run tauri dev
   ```
   - Test both fresh startup and existing database startup if you touched migrations, auth, or initialization logic.
   - Verify no errors appear in the browser DevTools console or the Rust terminal output.

---

## Submitting a Pull Request

1. **Create a topic branch** from `main` (for example: `feat/price-tag-filters`, `fix/pos-tax-rounding`, `docs/update-readme`).
2. **Keep PRs focused**: Avoid bundling unrelated refactors or formatting changes with your fix or feature.
3. **Write a clear PR description**:
   - Summarize *what* changed and *why*.
   - List any database migrations, new settings/permissions, or OS-specific behavior.
   - Include screenshots or short screen recordings for UI changes.
   - Note which verification commands (`npm run build`, `cargo check`, `cargo test`, `npm run tauri dev`) you ran.

### Note for Maintainers (Releases)

- Releases are automated by `.github/workflows/main.yml` when pushing a `v*` tag (e.g., `git tag v2.1.2 && git push origin v2.1.2`).
- Keep the version in `src-tauri/tauri.conf.json` (and `package.json` / `src-tauri/Cargo.toml` as applicable) aligned before tagging a release so updater artifacts and `latest.json` are generated cleanly.
