# OutreachOS Wiki

> **Privacy-first, offline-capable personal CRM for founders, researchers, and professional networkers.**

---

## Table of Contents

- [Overview](#overview)
- [Feature Status](#feature-status)
- [Architecture Overview](#architecture-overview)
- [Repository Structure](#repository-structure)
- [Tech Stack](#tech-stack)
- [Data Model](#data-model)
- [Application Routes](#application-routes)
- [Tauri Command Reference](#tauri-command-reference)
- [Error Handling](#error-handling)
- [Security Architecture](#security-architecture)
- [Email Integration](#email-integration)
- [Email Tracking System](#email-tracking-system)
- [Import Pipeline](#import-pipeline)
- [Layout & Settings Architecture](#layout--settings-architecture)
- [CI/CD Pipeline](#cicd-pipeline)
- [Local Development](#local-development)
- [Coding Conventions](#coding-conventions)
- [Bug Prevention Checklist](#bug-prevention-checklist)
- [Roadmap](#roadmap)

---

## Overview

**OutreachOS** is a native desktop application built with [Tauri 2](https://tauri.app/) (Rust backend + React/TypeScript frontend). All data is stored **locally** on the user's machine in an encrypted SQLite database — no cloud sync, no telemetry.

It follows an **Open Core** model:

| Tier | Description | License |
|---|---|---|
| **Free Desktop App** | Full-featured local CRM | MIT |
| **Paid Tracking Relay** | Cloudflare Worker for commercial-grade open/click tracking | Proprietary ($9/mo) |

Authentication and billing are managed by **Clerk**. The app targets **macOS** and **Windows**.

### Primary Use Cases

- Maintain a structured database of contacts (VCs, founders, hiring managers)
- Track pipeline status across relationships with a drag-and-drop Kanban board
- Send and track emails directly from the app via Gmail or Outlook OAuth
- Import contacts from LinkedIn CSV/XLSX exports
- Tag and segment contacts for targeted campaigns

---

## Feature Status

| Feature | Status |
|---|---|
| Contact CRUD | ✅ Complete |
| Pipeline Statuses (custom) | ✅ Complete |
| Tag System | ✅ Complete |
| CSV/XLSX Import (2-step) | ✅ Complete |
| Table View | ✅ Complete |
| Kanban View | ✅ Complete |
| Compose & Send Email | ✅ Complete |
| Schedule Email (future date) | ✅ Complete |
| Gmail OAuth Integration | ✅ Complete |
| Outlook OAuth Integration | ✅ Complete |
| Email Sync (inbox) | ✅ Complete |
| Manual Contact Summary | ✅ Complete |
| Email Templates (mail merge) | ✅ Complete |
| Command Palette (⌘K) | ✅ Complete |
| Theme (Light / Dark / System) | ✅ Complete |
| Export Data (JSON) | ✅ Complete |
| Error Boundary (crash recovery) | ✅ Complete |
| Centralized Error Handling | ✅ Complete |
| Dashboard (stats/analytics) | 🔶 Partially scaffolded |
| Email Open/Click Tracking | 🔶 Partially Completed |
| Notes Page | 🔴 Placeholder only |
| Tasks Page | 🔴 Placeholder only |
| Emails Page | 🔴 Placeholder only |

---

## Architecture Overview

```
┌─────────────────────────────────────────────────┐
│              React + TypeScript (Vite)           │  ← Frontend UI
│   Tailwind CSS · Shadcn UI · react-router-dom   │
└───────────────────────┬─────────────────────────┘
                        │  Tauri IPC (invoke)
┌───────────────────────▼─────────────────────────┐
│               src-tauri  (Rust)                  │  ← Tauri Command Layer
│   lib.rs · error.rs · AppError enum             │
└───────────────────────┬─────────────────────────┘
                        │  Rust function calls
┌───────────────────────▼─────────────────────────┐
│           outreach-core  (Rust crate)            │  ← Business Logic
│   SQLx · OAuth2 · reqwest · calamine/csv        │
└───────────────────────┬─────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────┐
│    SQLCipher-encrypted SQLite  (outreach.db)     │  ← Local Database
│   ~/.outreachos/ · OS Keychain for master key   │
└─────────────────────────────────────────────────┘
```

---

## Repository Structure

```
Personal_CRM/
├── src/                        # React + TypeScript frontend
│   ├── App.tsx                 # Root component — Router + ErrorBoundary + Toaster
│   ├── components/
│   │   ├── contacts/           # AddContactDialog, EditContactDialog, StatusPicker, EmailHistoryTab
│   │   ├── email/              # ComposeEmailDialog
│   │   ├── templates/          # EditTemplateDialog
│   │   ├── error-boundary/     # ErrorBoundary.tsx (class component, crash recovery)
│   │   ├── import/             # ImportDialog (Map → Duplicate Check 2-step flow)
│   │   ├── kanban/             # KanbanBoard, KanbanColumn, KanbanCard (dnd-kit)
│   │   ├── layout/             # AppLayout, AppSidebar, CommandPalette, PageHeader
│   │   ├── providers/          # ThemeProvider, Providers wrapper
│   │   ├── settings/           # EmailSettingsTab
│   │   ├── tags/               # ManageTagsDialog
│   │   └── ui/                 # Shadcn base components
│   ├── hooks/
│   │   ├── use-errors.ts       # Centralized error handler (sonner toasts)
│   │   ├── use-settings.ts     # Reads/writes app settings via Tauri invoke
│   │   ├── use-statuses.ts     # Fetches and caches pipeline statuses
│   │   └── use-tags.ts         # Fetches tags, assignTag, unassignTag
│   ├── pages/
│   │   ├── ContactsPage.tsx    # Main contacts list (table + kanban), filtering, bulk actions
│   │   ├── ContactDetailPage.tsx # Full contact view — Summary, Emails, History tabs
│   │   ├── DashboardPage.tsx   # Stats overview (partially scaffolded)
│   │   ├── TemplatesPage.tsx   # Reusable email templates with mail merge
│   │   └── SettingsPage.tsx    # Appearance, Email, Pipeline, Data tabs
│   ├── types/crm.ts            # TypeScript interfaces: Contact, Status, Tag, etc.
│   └── lib/utils.ts            # cn(), getInitials(), getColorHex()
│
├── src-tauri/                  # Tauri (Rust) backend
│   ├── src/
│   │   ├── lib.rs              # All Tauri commands (~1194 lines), app setup, DB init
│   │   ├── error.rs            # AppError enum (thiserror + serde)
│   │   └── main.rs             # Binary entry point
│   ├── Cargo.toml
│   ├── tauri.conf.json         # App config (name, version, window, bundle targets)
│   └── capabilities/           # Tauri v2 permissions config
│
├── src-core/                   # Rust core library (outreach-core crate)
│   ├── src/                    # Business logic: models, email clients, import, tracking
│   ├── migrations/             # SQLite migration SQL files (14 migrations)
│   └── Cargo.toml
│
└── .github/workflows/
    ├── build.yml               # CI: builds on push to main
    └── release.yml             # CD: packages .dmg + .exe on tag push (v*)
```

---

## Tech Stack

### Frontend

| Technology | Version | Purpose |
|---|---|---|
| React | 19.1 | UI framework |
| TypeScript | ~5.8 | Type safety |
| Vite | 7.x | Build tool / dev server |
| Tailwind CSS | 3.4 | Utility-first styling |
| Shadcn UI (via Radix) | latest | Accessible pre-built components |
| react-router-dom | 7.x | Client-side routing |
| sonner | 2.x | Toast notifications |
| lucide-react | 0.562 | Icon set |
| Clerk | — | Auth & Billing |
| cmdk | 1.1 | Command palette (⌘K) |
| @dnd-kit | 6+10 | Drag-and-drop (Kanban) |
| date-fns | 4.1 | Date formatting |
| @tauri-apps/api | 2 | Tauri IPC bridge |
| @tauri-apps/plugin-dialog | 2 | Native file dialogs |

### Backend — Tauri App (`src-tauri`)

| Technology | Purpose |
|---|---|
| Tauri 2 | Desktop shell, native IPC |
| Rust (Edition 2021) | All backend logic |
| sqlx 0.8.6 (SQLite) | Async database access |
| thiserror | Structured error types |
| serde + serde_json | Frontend serialization |
| uuid | Contact/entity ID generation |
| chrono | DateTime handling |
| dirs | Locate `~/.outreachos` config dir |
| keyring | OS keychain integration |
| tauri-plugin-deep-link | `outreachos://` protocol handling |
| tauri-plugin-dialog | Native file picker dialogs |
| tauri-plugin-opener | Open files/URLs natively |

### Backend — Core Library (`src-core`)

| Technology | Purpose |
|---|---|
| sqlx | DB models + migrations (14 files) |
| oauth2 | Gmail and Outlook OAuth 2.0 with PKCE |
| reqwest | HTTP client for Gmail/Outlook API |
| calamine | `.xlsx` file parsing |
| csv | `.csv` file parsing |
| aes-gcm | AES-256-GCM token/field encryption |
| sqlx (SQLCipher) | Full encrypted SQLite database (v4) |
| pbkdf2 + sha2 | PIN hashing (100k iterations) |
| keyring | OS-level keychain management |

---

## Data Model

### `contacts`

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT PK | UUID v4 |
| `first_name` | TEXT NOT NULL | |
| `last_name` | TEXT NOT NULL | |
| `email` | TEXT | Nullable |
| `linkedin_url` | TEXT | Nullable |
| `title` | TEXT | Nullable |
| `company` | TEXT | Nullable |
| `location` | TEXT | Nullable |
| `company_website` | TEXT | Nullable |
| `status` | TEXT | Legacy field (kept for backward compat) |
| `status_id` | TEXT | FK → `statuses.id` |
| `last_contacted_date` | DATETIME | Nullable |
| `next_contact_date` | DATETIME | Nullable |
| `cadence_stage` | INTEGER | Nullable |
| `intelligence_summary` | TEXT | Manual text summary, user-editable |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP |
| `updated_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP |

### `statuses`

| Column | Type |
|---|---|
| `id` | TEXT PK |
| `label` | TEXT NOT NULL |
| `color` | TEXT NOT NULL (hex) |
| `position` | INTEGER |
| `is_default` | BOOLEAN |

**Built-in seed statuses:**

| ID | Label | Color |
|---|---|---|
| `stat-new` | New | `#3b82f6` |
| `stat-contacted` | Contacted | `#eab308` |
| `stat-replied` | Replied | `#a855f7` |
| `stat-interested` | Interested | `#22c55e` |
| `stat-not-interested` | Not Interested | `#ef4444` |

### `tags` / `contact_tags`

`tags` stores `id`, `name`, `color`, `created_at`. The `contact_tags` junction table maps `contact_id ↔ tag_id` with a composite primary key.

### `email_accounts` / `email_messages`

Managed by `outreach-core::EmailService`. `email_accounts` stores OAuth tokens (AES-256-GCM encrypted) for connected Gmail/Outlook accounts. `email_messages` is synced from connected accounts and linked to contacts by email address matching.

### `settings` (key-value store)

```
key     TEXT PRIMARY KEY
value   TEXT
```

Known keys: `theme_mode`, `accent_color`, `tracking_secret`, `tracking_server_url`.

---

## Application Routes

| Route | Page | Status |
|---|---|---|
| `/` | DashboardPage | 🔶 Partial |
| `/contacts` | ContactsPage (table + kanban) | ✅ |
| `/contact/:id` | ContactDetailPage | ✅ |
| `/emails` | EmailsPage | 🔴 Placeholder |
| `/notes` | NotesPage | 🔴 Placeholder |
| `/tasks` | TasksPage | 🔴 Placeholder |
| `/templates` | TemplatesPage | ✅ |
| `/settings/:tab` | SettingsPage | ✅ |

All pages (except Settings) share an `AppLayout` wrapper with a persistent sidebar (`AppSidebar`) and a `PageHeader` containing the ⌘K command palette. Pages communicate via `useOutletContext`:

- `setCommandOpen(open)` — toggles command palette
- `setAddContactOpen(open)` — opens Add Contact dialog
- `setImportOpen(open)` — opens Import dialog
- `refreshTrigger: number` — increments to signal re-fetch

---

## Tauri Command Reference

All commands are registered in `src-tauri/src/lib.rs` and called from the frontend via `invoke("command_name", { args })`.

> ⚠️ **Naming rule:** Command names are always `snake_case` in both Rust and `invoke()` calls. Never use camelCase.

### Contact Commands

| Command | Key Args | Returns |
|---|---|---|
| `get_contacts` | — | `ContactWithTags[]` |
| `get_contact_by_id` | `id` | `ContactWithTags` |
| `add_contact` | `first_name, last_name, email?, ...` | `String` (new ID) |
| `update_contact` | `id, first_name?, last_name?, status_id?, intelligence_summary?, ...` | `()` |
| `delete_contact` | `id` | `()` |
| `delete_contacts_bulk` | `ids: String[]` | `u64` (deleted count) |
| `update_contacts_status_bulk` | `ids: String[], status_id` | `u64` |
| `fix_orphan_contacts` | — | `String` (seeds default statuses) |

### Contact Event Commands

| Command | Key Args | Returns |
|---|---|---|
| `get_contact_events` | `contact_id` | `ContactEvent[]` |
| `create_contact_event` | `contact_id, title, description?, event_date?, event_type?` | `String` (ID) |
| `update_contact_event` | `id, title, ...` | `()` |
| `delete_contact_event` | `id` | `()` |

### Status & Tag Commands

| Command | Key Args | Returns |
|---|---|---|
| `get_statuses` | — | `Status[]` |
| `create_status` | `label, color` | `String` |
| `update_status` | `id, label, color` | `()` |
| `delete_status` | `id` | `()` (NULLs contacts using this status) |
| `get_tags` | — | `Tag[]` |
| `create_tag` | `name, color` | `String` |
| `assign_tag` | `contact_id, tag_id` | `()` (INSERT OR IGNORE) |
| `unassign_tag` | `contact_id, tag_id` | `()` |

### Email / Account Commands

| Command | Key Args | Returns |
|---|---|---|
| `get_email_accounts` | — | `EmailAccount[]` |
| `gmail_connect` | — | `String` (starts OAuth PKCE) |
| `outlook_connect` | — | `String` (starts OAuth PKCE) |
| `email_send` | `account_id, to, subject, body` | `String` |
| `email_schedule` | `account_id, contact_id, subject, body, scheduled_at: i64` | `String` |
| `get_emails_for_contact` | `contact_id` | `EmailMessage[]` |
| `sync_email_accounts` | — | `SyncResult[]` |
| `sync_email_account` | `account_id` | `SyncResult` |
| `reset_email_sync_state` | `account_id?` | `()` |
| `check_email_credentials` | — | `{ gmail_configured, outlook_configured }` |
| `save_email_credentials` | `provider, client_id, client_secret` | `()` |

### Email Template Commands

| Command | Key Args | Returns |
|---|---|---|
| `get_email_templates` | — | `EmailTemplate[]` (ordered by name ASC) |
| `upsert_email_template` | `id?, name, subject?, body?` | `String` (ID) |
| `delete_email_template` | `id` | `()` |

### Import Commands

| Command | Key Args | Returns |
|---|---|---|
| `get_import_headers` | `file_path` | `ImportPreview` |
| `analyze_import` | `file_path, mapping: ColumnMapping` | `ImportAnalysis { total_detected, new_count, duplicate_count }` |
| `import_contacts` | `file_path, mapping, mode: "skip"\|"merge"\|"none"` | `usize` (imported count) |

### Settings & Security Commands

| Command | Key Args | Returns |
|---|---|---|
| `get_settings` | — | `HashMap<String, String>` |
| `save_setting` | `key, value` | `()` |
| `set_lock_pin` | `pin` | `()` |
| `verify_lock_pin` | `pin` | `bool` |
| `has_lock_pin` | — | `bool` |
| `remove_lock_pin` | `current_pin` | `()` |
| `export_all_data` | — | `String` (JSON) |
| `clear_all_data` | — | `()` |

---

## Error Handling

### Backend (`src-tauri/src/error.rs`)

All commands return `Result<T, AppError>`. Errors are serialized to JSON and sent to the frontend:

```json
{ "code": "DATABASE", "message": "no rows returned" }
```

`AppError` variants:

| Variant | Code |
|---|---|
| `Database(sqlx::Error)` | `DATABASE` |
| `Network(String)` | `NETWORK` |
| `Io(std::io::Error)` | `IO` |
| `Validation(String)` | `VALIDATION` |
| `Serialization(serde_json::Error)` | `SERIALIZATION` |
| `Internal(String)` | `INTERNAL` |

### Frontend (`src/hooks/use-errors.ts`)

All components call `const { handleError } = useErrors()` — never `toast.error()` or `alert()` directly. The hook detects structured `AppError` objects and formats them as `CODE: message`. Success messages use `toast.success()` directly from `sonner`.

---

## Security Architecture

OutreachOS is built with a **Privacy-First** mandate. Security is implemented natively in the Rust core.

### Data Encryption at Rest

| Layer | Mechanism |
|---|---|
| **Full database** | SQLCipher — entire `outreach.db` encrypted with a 256-bit key stored in the OS Keychain |
| **Sensitive fields** | AES-256-GCM applied to OAuth tokens and API keys *before* writing to the DB |
| **Master key** | Generated locally on first run, persisted in macOS Keychain / Windows Credential Manager via `keyring` crate |

### PIN Lock

The optional app lock screen uses **PBKDF2-HMAC-SHA256** with **100,000 iterations** and a 16-byte random salt. These parameters are **immutable** — changing them makes existing databases permanently unreadable.

### Application Hardening

- **Strict CSP**: The Tauri webview enforces a rigorous Content Security Policy. External communication is whitelisted strictly to required APIs (Clerk, Google, Microsoft).
- **Process Isolation**: The frontend has zero direct filesystem access. All operations must go through the typed, audited Rust command bridge.
- Deep link handling (`outreachos://`) is registered in Rust before the main window is created, ensuring no OAuth callback events are missed on cold launch.

---

## Email Integration

OutreachOS supports Gmail and Outlook via OAuth 2.0 with PKCE. Credentials are stored in:

```
~/.outreachos/credentials.json       # Gmail
~/.outreachos/ms_credentials.json    # Outlook
```

**Format (both files):**

```json
{
  "installed": {
    "client_id": "YOUR_CLIENT_ID",
    "client_secret": "YOUR_CLIENT_SECRET"
  }
}
```

Configure these in **Settings → Email Integration** before connecting an account. After OAuth, tokens are stored in the `email_accounts` table encrypted with AES-256-GCM.

---

## Email Tracking System

OutreachOS supports two tracking modes:

**1. Commercial Relay (default)** — Uses the `*.outreachos.io` Cloudflare Worker. Authenticated via Clerk.

**2. Legacy Self-Hosted** — Users provide their own base URL and secret (stored in `tracking_secret` settings key).

**How it works:**

1. When an email is sent, its HTML body is pre-processed to embed:
   - A 1×1 tracking pixel: `https://{relay_url}/track/open/{tracking_id}.png`
   - Redirect links: `https://{relay_url}/track/click/{tracking_id}?url={encoded_url}`
2. `poll_email_tracking` calls the relay with the Clerk token to retrieve new events.
3. Events are stored locally and surfaced in the contact profile.

---

## Import Pipeline

The import flow is a **2-step UI workflow** replacing a former 3-step process.

**Step 1 — Column Mapping**

1. User selects a `.csv` or `.xlsx` file via the native file dialog.
2. `get_import_headers` reads column names without loading all rows.
3. User assigns each column to a contact field (`first_name`, `last_name`, `email`, `linkedin_url`, `company`, `title`).

**Step 2 — Duplicate Check**

1. `analyze_import` runs a dry-run to return `{ total_detected, new_count, duplicate_count }`.
2. User selects a deduplication mode:
   - **Skip** — Import only new contacts.
   - **Merge** — Fill missing fields on duplicates without overwriting existing data.
   - **Import All** — Insert everything without deduplication.
3. `import_contacts` executes the final import.

**Deduplication logic (in order of priority):**

1. Exact email match (case-insensitive)
2. LinkedIn URL slug match (e.g., `/in/john-doe`)
3. First name + last name + company (case-insensitive fuzzy match)

---

## Layout & Settings Architecture

### AppLayout

All pages (except Settings) are wrapped in `AppLayout`, which renders:
- `AppSidebar` — collapsible navigation
- `PageHeader` — top bar with ⌘K command palette and quick-action buttons
- Outlet context with `setCommandOpen`, `setAddContactOpen`, `setImportOpen`, `refreshTrigger`

### Settings Tabs

| Tab | Description |
|---|---|
| **Appearance** | Theme mode (Light/Dark/System), Accent Color (6 presets) |
| **Email Integration** | Connect Gmail/Outlook, manage accounts, sync controls, tracking config |
| **Pipeline** | Create, rename, recolor, and delete pipeline statuses |
| **Data** | Export data as JSON, clear all data |

---

## CI/CD Pipeline

Managed via GitHub Actions at `Gitter09/outreach-os`.

| Workflow | Trigger | Output |
|---|---|---|
| `build.yml` | Push to `main` | Build validation |
| `release.yml` | Tag push matching `v*` | `.dmg` (macOS) + `.exe` (Windows NSIS) |

**To trigger a new release:**

```sh
git tag v0.x.x && git push origin v0.x.x
```

Current version: **v0.1.3** · Latest release: `v0.1.3`

---

## Local Development

### Prerequisites

- Node.js + Bun (frontend)
- Rust toolchain (stable)
- Tauri CLI v2

### Commands

```sh
# Install frontend dependencies
bun install

# Full Tauri dev with hot-reload
bun run tauri dev

# Frontend only (Vite dev server)
npm run dev

# Production build
bun run tauri build

# TypeScript + build verification only
bun run build
```

### Database Locations

| OS | Path |
|---|---|
| macOS | `~/Library/Application Support/com.outreachos.app/outreach.db` |
| Windows | `C:\Users\<user>\AppData\Roaming\com.outreachos.app\outreach.db` |

Migrations (14 total) are applied automatically by `outreach-core` at startup via SQLx.

### Clerk + Tauri Production Protocol Fix

Tauri production builds serve from `tauri://localhost`. Clerk's production instance may block non-HTTP origins, causing a black screen on launch.

**Fix:** Add `tauri://localhost` to **Authorized Origins** in the Clerk Dashboard.

---

## Coding Conventions

### Tauri IPC — Critical Naming Rules

This is the single most common source of silent runtime bugs in this stack.

```
✅ CORRECT:  invoke("get_contact_by_id", { id })
❌ WRONG:    invoke("getContactById", { id })
```

- **All command names are `snake_case`** in both Rust and every `invoke()` call.
- **All Rust structs crossing the IPC boundary must have `#[serde(rename_all = "camelCase")]`.**
- **TypeScript interfaces must use camelCase field names** to mirror the serde output.
- Never rename a command in `lib.rs` without searching for all `invoke()` usages across the codebase.

### Matched Pairs Rule

Rust structs and TypeScript interfaces are **matched pairs** — always changed together.

1. Write the Rust struct with serde derives first.
2. Then write the matching TypeScript interface in `src/types/crm.ts`.
3. Never the reverse.

### Optional Fields — Null Safety

Every `Option<T>` in Rust maps to `field?: Type` in TypeScript. The following contact fields are nullable and must always use optional chaining (`?.`) on the frontend: `email`, `linkedin_url`, `intelligence_summary`, `title`, `company`, `location`, `company_website`, `last_contacted_date`, `next_contact_date`.

### Frontend Rules

- Use `const { handleError } = useErrors()` for all errors. Never `alert()` or `toast.error()` directly.
- Always trigger a re-fetch after mutations — never update local state as a substitute.
- All Dialog components must reset form state in their `onOpenChange` handler when closed.
- Never create additional browser windows. All secondary UI must use Dialog components.

### Backend (Rust) Rules

- All Tauri commands return `Result<T, AppError>`.
- Generate IDs with `uuid::Uuid::new_v4().to_string()`.
- Access pool via `db.pool()`. Never create a secondary connection pool.
- All commands must be registered in `tauri::generate_handler![...]` in the `run()` function.
- Never use `std::fs` inside async Tauri commands — use `tokio::fs`.
- Never leave unguarded `println!` in production code — wrap in `#[cfg(debug_assertions)]`.

### SQLx / Database Rules

- **No `SELECT *` — ever.** Always name columns explicitly.
- **Migrations are append-only and sequential.** Current count: 14. Next migration: `015_*.sql`. Never edit existing migration files.
- **Use compile-time `query!` macros** wherever possible. Runtime `query()` strings are only acceptable for dynamic `WHERE` clauses.
- **Wrap multi-step writes in transactions.** All bulk operations must use `BEGIN`/`COMMIT`.

---

## Bug Prevention Checklist

Before writing any code, run through this checklist:

- [ ] Read the current state of every file you plan to modify — do not rely on memory.
- [ ] Search for all existing usages of any function, command, or type you are changing.
- [ ] If adding a Tauri command: confirm exact name in `generate_handler![]` before writing `invoke()`.
- [ ] If touching the database: read the relevant migration file(s) to confirm the current schema.
- [ ] If spanning Rust + TypeScript: write the Rust struct first, then the TypeScript interface.
- [ ] If adding a new window: ensure it has a `label` and is added to `capabilities/default.json`.
- [ ] If adding a new `tauri-plugin-*`: update capabilities in the same change.
- [ ] Run `cargo check` from `src-tauri/` before declaring any task complete.

---

## Roadmap

### Immediate (Pre-Launch)
1. **Clerk Integration** — Auth and billing bridge via deep links.
2. **Proprietary Tracking Relay** — Cloudflare Worker event logic.
3. **Bundle Stability** — Final switch to `com.outreachos.desktop` identifier.
4. **Launch Assets** — Marketing site and pricing setup.

### Post-Launch
- Notes and Tasks pages
- Email Scheduling background worker
- Dashboard Analytics
- Tag Filtering in ContactsPage

### Phase 2 — Engagement & Intelligence
- Automated contact enrichment (periodic background checking)
- AI email drafting based on contact history (opt-in)

### Phase 3 — Scaling & Polish
- Team/multi-user collaboration
- Mobile client (Tauri for iOS/Android)

---

*OutreachOS · All Rights Reserved · [License](https://github.com/Gitter09/outreach-os/wiki/License) · [github.com/Gitter09/outreach-os](https://github.com/Gitter09/outreach-os)*
