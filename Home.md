# OutreachOS — Developer Wiki
 
> Built by a student who got tired of paying for CRMs. If you're reading this, you probably get it.
 
This wiki is for developers who want to understand how OutreachOS is built, contribute to it, or fork it for their own use. If you're a regular user looking for setup help, the [user guide](https://docs.outreach-os.app) is a better starting point.
 
---
 
## Table of Contents
 
- [Why This Exists](#why-this-exists)
- [Contributing](#contributing)
- [Architecture Overview](#architecture-overview)
- [Repository Structure](#repository-structure)
- [Tech Stack](#tech-stack)
- [Data Model](#data-model)
- [Application Routes](#application-routes)
- [Tauri Command Reference](#tauri-command-reference)
- [Error Handling](#error-handling)
- [Security Architecture](#security-architecture)
- [Email Integration](#email-integration)
- [Import Pipeline](#import-pipeline)
- [Layout & Settings Architecture](#layout--settings-architecture)
- [CI/CD Pipeline](#cicd-pipeline)
- [Local Development](#local-development)
- [Coding Conventions](#coding-conventions)
- [Bug Prevention Checklist](#bug-prevention-checklist)
- [Feature Status & Roadmap](#feature-status--roadmap)
 
---
 
## Why This Exists
 
Streak's free trial expired. I didn't want to pay ₹3000/month for features I knew I could build. So I built them.
 
OutreachOS is a privacy-first, offline-capable personal CRM for students and professionals doing systematic relationship outreach — job searches, VC research, professional networking. All data lives on your machine in an encrypted SQLite database. No cloud. No telemetry. No subscription.
 
It's a personal project I'm sharing openly. The codebase is intentional, not enterprise-grade — but it's clean, well-structured, and built to last.
 
---
 
## Contributing
 
OutreachOS is open source and genuinely welcomes contributions. Here's what that looks like in practice.
 
### What I'd love help with
 
- **Bug reports** — If something crashes or behaves weirdly, open an issue with your OS, app version, and what you were doing. Even "it just stopped working" is helpful.
- **UI/UX improvements** — The app is functional but some flows are rough. If you notice something that feels off, tell me or send a PR.
- **Feature contributions** — Check the roadmap section before starting. If something is marked 🟡 Soon, I'm actively thinking about how to build it — ping me before investing time so we can discuss the right approach.
- **Windows testing** — I develop on macOS. Windows builds ship via CI but I can't catch every Windows-specific issue myself. If you're on Windows and something breaks, please report it.
- **Documentation fixes** — If something in this wiki is wrong or out of date, a PR fixing it is one of the most useful contributions you can make.
 
### What to expect from me
 
I'll try to respond to issues and PRs within a few days. I'm a student, so response time may vary during exams. I'll always explain my reasoning if I decline a contribution — nothing gets silently closed.
 
### How to open a good issue
 
```
**What happened:** [describe the bug]
**What I expected:** [what should have happened]
**Steps to reproduce:** [numbered steps]
**Environment:** macOS/Windows, app version (found in Settings → About)
```
 
For feature requests, just describe the problem you're trying to solve — not the specific implementation. I'll take it from there.
 
### First-time contributors
 
The codebase is Tauri 2 (Rust backend + React/TypeScript frontend). If you're comfortable with either side of that stack, you can contribute without knowing both. Frontend-only changes (UI, interactions, layout) rarely require touching Rust. Read the [Coding Conventions](#coding-conventions) section before writing any code — the IPC naming rules in particular will save you a lot of silent debugging.
 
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
 
The frontend never touches the filesystem directly. Everything goes through the typed Rust command bridge. This is intentional — it keeps the security boundary clean and makes it easy to audit what the app can actually do.
 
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
│   │   └── SettingsPage.tsx    # Appearance, Email, Pipeline, Security, Data tabs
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
| `status` | TEXT | Legacy field — kept for backward compat, do not use |
| `status_id` | TEXT | FK → `statuses.id` |
| `last_contacted_date` | DATETIME | Nullable |
| `next_contact_date` | DATETIME | Nullable |
| `cadence_stage` | INTEGER | Nullable |
| `intelligence_summary` | TEXT | Manual freeform summary, user-editable |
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
 
**Seed statuses** (created by `fix_orphan_contacts` on first run):
 
| ID | Label | Color |
|---|---|---|
| `stat-new` | New | `#3b82f6` |
| `stat-contacted` | Contacted | `#eab308` |
| `stat-replied` | Replied | `#a855f7` |
| `stat-interested` | Interested | `#22c55e` |
| `stat-not-interested` | Not Interested | `#ef4444` |
 
### `tags` / `contact_tags`
 
`tags` stores `id`, `name`, `color`, `created_at`. The `contact_tags` junction table maps `contact_id ↔ tag_id` with a composite primary key (`INSERT OR IGNORE` prevents duplicates).
 
### `email_accounts` / `email_messages`
 
Managed by `outreach-core::EmailService`. `email_accounts` stores OAuth tokens encrypted with AES-256-GCM before hitting the DB. `email_messages` is synced from connected accounts and linked to contacts by email address matching.
 
### `settings` (key-value store)
 
```
key     TEXT PRIMARY KEY
value   TEXT
```
 
Known keys: `theme_mode`, `tracking_secret`, `tracking_server_url`.
 
> Note: `accent_color` exists in the DB as a legacy key but is no longer surfaced in the UI. Theme is dark/light/system only.
 
---
 
## Application Routes
 
| Route | Page | Status |
|---|---|---|
| `/` | DashboardPage | 🔶 Partially scaffolded |
| `/contacts` | ContactsPage (table + kanban) | ✅ |
| `/contact/:id` | ContactDetailPage | ✅ |
| `/emails` | EmailsPage | 🔴 Placeholder |
| `/notes` | NotesPage | 🔴 Placeholder |
| `/tasks` | TasksPage | 🔴 Placeholder |
| `/templates` | TemplatesPage | ✅ |
| `/settings/:tab` | SettingsPage | ✅ |
 
All pages except Settings share an `AppLayout` wrapper that renders `AppSidebar`, a `PageHeader` with ⌘K, and an outlet context with:
 
- `setCommandOpen(open)` — toggles command palette
- `setAddContactOpen(open)` — opens Add Contact dialog
- `setImportOpen(open)` — opens Import dialog
- `refreshTrigger: number` — increments to signal pages to re-fetch
 
---
 
## Tauri Command Reference
 
All commands are registered in `src-tauri/src/lib.rs` and called from the frontend via `invoke("command_name", { args })`.
 
> ⚠️ **Critical naming rule:** Command names are always `snake_case` in both Rust and every `invoke()` call. Never camelCase. This is the single most common source of silent bugs in this stack.
 
### Contact Commands
 
| Command | Key Args | Returns |
|---|---|---|
| `get_contacts` | — | `ContactWithTags[]` |
| `get_contact_by_id` | `id` | `ContactWithTags` |
| `add_contact` | `first_name, last_name, email?, title?, company?, location?, linkedin_url?, status_id?, company_website?` | `String` (new ID) |
| `update_contact` | `id, first_name?, last_name?, email?, status_id?, intelligence_summary?, ...` | `()` |
| `delete_contact` | `id` | `()` |
| `delete_contacts_bulk` | `ids: String[]` | `u64` (deleted count) |
| `update_contacts_status_bulk` | `ids: String[], status_id` | `u64` |
| `fix_orphan_contacts` | — | `String` (seeds default statuses, fixes NULL status_ids) |
 
### Contact Event Commands
 
| Command | Key Args | Returns |
|---|---|---|
| `get_contact_events` | `contact_id` | `ContactEvent[]` |
| `create_contact_event` | `contact_id, title, description?, event_date?, event_type?` | `String` (ID) |
| `update_contact_event` | `id, title, description?, event_date?, event_type?` | `()` |
| `delete_contact_event` | `id` | `()` |
 
### Status & Tag Commands
 
| Command | Key Args | Returns |
|---|---|---|
| `get_statuses` | — | `Status[]` |
| `create_status` | `label, color` | `String` (new ID) |
| `update_status` | `id, label, color` | `()` |
| `delete_status` | `id` | `()` — also NULLs all contacts using this status |
| `get_tags` | — | `Tag[]` |
| `create_tag` | `name, color` | `String` (new ID) |
| `update_tag` | `id, name, color` | `()` |
| `delete_tag` | `id` | `()` |
| `assign_tag` | `contact_id, tag_id` | `()` — INSERT OR IGNORE |
| `unassign_tag` | `contact_id, tag_id` | `()` |
 
### Email / Account Commands
 
| Command | Key Args | Returns |
|---|---|---|
| `get_email_accounts` | — | `EmailAccount[]` |
| `gmail_connect` | — | `String` (starts OAuth PKCE, opens browser) |
| `outlook_connect` | — | `String` (starts OAuth PKCE, opens browser) |
| `email_send` | `account_id, to, subject, body` | `String` |
| `email_schedule` | `account_id, contact_id, subject, body, scheduled_at: i64` | `String` |
| `get_emails_for_contact` | `contact_id` | `EmailMessage[]` |
| `delete_email_account` | `account_id` | `()` |
| `sync_email_accounts` | — | `SyncResult[]` (all accounts) |
| `sync_email_account` | `account_id` | `SyncResult` (single account) |
| `reset_email_sync_state` | `account_id?` | `()` — clears `last_synced_at` to force full re-sync |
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
 
All commands return `Result<T, AppError>`. Errors are serialized to JSON before hitting the frontend:
 
```json
{ "code": "DATABASE", "message": "no rows returned" }
```
 
| Variant | Code |
|---|---|
| `Database(sqlx::Error)` | `DATABASE` |
| `Network(String)` | `NETWORK` |
| `Io(std::io::Error)` | `IO` |
| `Validation(String)` | `VALIDATION` |
| `Serialization(serde_json::Error)` | `SERIALIZATION` |
| `Internal(String)` | `INTERNAL` |
 
`AppError` also implements `From<anyhow::Error>` and `From<String>` for easy conversion from legacy string errors.
 
### Frontend (`src/hooks/use-errors.ts`)
 
All components call `const { handleError } = useErrors()`. Never use `toast.error()` or `alert()` directly. The hook detects structured `AppError` objects and formats them as readable messages. Success messages use `toast.success()` from `sonner` directly.
 
---
 
## Security Architecture
 
Privacy-first is a real constraint here, not a marketing claim. Security is implemented natively in Rust.
 
### Encryption at Rest
 
| Layer | Mechanism |
|---|---|
| **Full database** | SQLCipher — entire `outreach.db` encrypted with a 256-bit key stored in the OS Keychain |
| **Sensitive fields** | AES-256-GCM applied to OAuth tokens and API keys *before* writing to the DB |
| **Master key** | Generated locally on first run, persisted in macOS Keychain / Windows Credential Manager via `keyring` crate |
 
### PIN Lock
 
The optional app lock screen uses **PBKDF2-HMAC-SHA256** with **100,000 iterations** and a 16-byte random salt. These parameters are **frozen** — changing them makes existing databases permanently unreadable. Key derivation logic lives in exactly one function; never duplicate or inline it.
 
### Application Hardening
 
- **Strict CSP**: The Tauri webview enforces a Content Security Policy. External communication is whitelisted only to required APIs (Google, Microsoft).
- **Process isolation**: The frontend has zero direct filesystem access. Everything goes through the typed, audited Rust command bridge.
- **Deep link handling** (`outreachos://`) is registered in Rust before the main window is created. This ensures OAuth callbacks are never missed on cold launch — a common gotcha when handling this in React.
 
---
 
## Email Integration
 
OutreachOS supports Gmail and Outlook via OAuth 2.0 with PKCE. OAuth credentials are stored at:
 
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
 
These are configured via **Settings → Email Integration** before connecting an account. After the OAuth flow completes, tokens are stored in `email_accounts` encrypted with AES-256-GCM. They are never written to disk in plaintext.
 
---
 
## Import Pipeline
 
The import flow is a **2-step UI workflow** (replaced a former 3-step process in v0.1.2).
 
**Step 1 — Column Mapping**
 
1. User selects a `.csv` or `.xlsx` file via native file dialog.
2. `get_import_headers` reads column names without loading all rows.
3. User maps each column to a contact field (`first_name`, `last_name`, `email`, `linkedin_url`, `company`, `title`).
 
**Step 2 — Duplicate Check**
 
1. `analyze_import` runs a dry-run returning `{ total_detected, new_count, duplicate_count }`.
2. User picks a dedup mode: **Skip** (new contacts only), **Merge** (fill missing fields on duplicates, never overwrite), or **Import All** (no dedup).
3. `import_contacts` executes.
 
**Deduplication order:**
 
1. Exact email match (case-insensitive)
2. LinkedIn URL slug match (e.g. `/in/john-doe`)
3. First name + last name + company (case-insensitive fuzzy match)
 
---
 
## Layout & Settings Architecture
 
### AppLayout
 
All pages except Settings are wrapped in `AppLayout`, which renders the collapsible `AppSidebar`, a `PageHeader` with ⌘K, and quick-action buttons. Pages communicate via `useOutletContext`:
 
- `setCommandOpen(open)` — toggles command palette
- `setAddContactOpen(open)` — opens Add Contact dialog
- `setImportOpen(open)` — opens Import dialog
- `refreshTrigger: number` — increments to trigger re-fetch after mutations
 
### Settings Tabs
 
| Tab | What's there |
|---|---|
| **Appearance** | Theme mode (Light/Dark/System) |
| **Email Integration** | Connect Gmail/Outlook, manage accounts, sync controls |
| **Pipeline** | Create, rename, recolor, and delete pipeline statuses |
| **Security** | App lock (PIN), encryption info, local storage details |
| **Data** | Export data as JSON, clear all data |
 
---
 
## CI/CD Pipeline
 
Managed via GitHub Actions at `Gitter09/outreach-os`.
 
| Workflow | Trigger | Output |
|---|---|---|
| `build.yml` | Push to `main` | Build validation |
| `release.yml` | Tag push matching `v*` | `.dmg` (macOS) + `.exe` (Windows NSIS) |
 
**To trigger a release:**
 
```sh
git tag v0.x.x && git push origin v0.x.x
```
 
Current version: **v0.1.3**
 
---
 
## Local Development
 
### Prerequisites
 
- Node.js + Bun
- Rust toolchain (stable)
- Tauri CLI v2
 
### Commands
 
```sh
# Install frontend dependencies
bun install
 
# Full Tauri dev with hot-reload
bun run tauri dev
 
# Frontend only (Vite dev server, no Rust)
npm run dev
 
# Production build
bun run tauri build
 
# TypeScript check only
bun run build
```
 
### Database Locations
 
| OS | Path |
|---|---|
| macOS | `~/Library/Application Support/com.outreachos.app/outreach.db` |
| Windows | `C:\Users\<user>\AppData\Roaming\com.outreachos.app\outreach.db` |
 
SQLx applies all 14 migrations automatically on startup. No manual migration step needed.
 
### Known Quirk — Tauri + macOS Focus
 
Never leave unguarded `println!` or `eprintln!` in production Rust code. On macOS, printing to stdout/stderr can cause the app to associate with the launching terminal, which may focus the terminal instead of the app window when launched from `/Applications`. Wrap debug logs in `#[cfg(debug_assertions)]`.
 
---
 
## Coding Conventions
 
### The IPC Naming Rule (read this twice)
 
This is the single most common source of silent runtime bugs in this stack. There is no compiler error when you get it wrong — it just fails at runtime.
 
```
✅ CORRECT:  invoke("get_contact_by_id", { id })
❌ WRONG:    invoke("getContactById", { id })
```
 
- **All command names are `snake_case`** in both Rust and every `invoke()` call. Always.
- **All Rust structs crossing the IPC boundary must have `#[serde(rename_all = "camelCase")]`.**
- **TypeScript interfaces use camelCase field names** — mirroring the serde output, not the Rust source.
- Before writing any `invoke()` call, verify the exact command name in `generate_handler![]` in `lib.rs`. Do not guess.
- When renaming a command: search the entire codebase and update all usages in the same change. Never rename in isolation.
 
### Matched Pairs Rule
 
Rust structs and TypeScript interfaces are matched pairs. Always change them together.
 
1. Write the Rust struct with serde derives first.
2. Then write the matching TypeScript interface in `src/types/crm.ts`.
3. Never the reverse.
 
### Optional Fields — Null Safety
 
Every `Option<T>` in Rust maps to `field?: Type` in TypeScript. The following contact fields are nullable and must always use optional chaining (`?.`) on the frontend:
 
`email`, `linkedin_url`, `intelligence_summary`, `title`, `company`, `location`, `company_website`, `last_contacted_date`, `next_contact_date`
 
### Frontend Rules
 
- Use `const { handleError } = useErrors()` for all errors. Never `alert()` or `toast.error()` directly.
- Always re-fetch from the database after mutations — never update local state as a substitute. For ContactsPage mutations: increment `refreshTrigger` via the outlet context.
- All Dialog components must reset form state in their `onOpenChange` handler when `open` changes to `false`.
- OutreachOS is a single-window application. Never create additional browser windows. All secondary UI uses Dialog components.
 
### Backend (Rust) Rules
 
- All Tauri commands return `Result<T, AppError>`.
- Generate IDs with `uuid::Uuid::new_v4().to_string()`.
- Access the pool via `db.pool()`. Never create a secondary connection pool.
- All commands must be registered in `tauri::generate_handler![...]` inside `run()`.
- Never use `std::fs` inside async Tauri commands — use `tokio::fs`.
- CPU-heavy operations (CSV parsing, XLSX parsing, bulk imports) must be spawned with `tokio::task::spawn_blocking` to avoid blocking the executor.
 
### SQLx / Database Rules
 
- **No `SELECT *` — ever.** Name every column explicitly. `SELECT *` breaks silently when migrations add or reorder columns.
- **Migrations are append-only and sequential.** Current count: 14. Next migration: `015_*.sql`. Never edit an existing migration file.
- **Use compile-time `query!` macros** wherever possible. Runtime `query()` strings bypass the compiler and fail silently at runtime. Only acceptable for dynamic `WHERE` clauses.
- **Wrap multi-step writes in transactions.** All bulk operations must use `BEGIN`/`COMMIT`.
 
### Tauri v2 Capabilities
 
Any new command that accesses filesystem paths outside the app data dir, makes network requests, uses the clipboard, or opens URLs needs a corresponding entry in `src-tauri/capabilities/`. Missing capabilities cause silent permission denials at runtime — no compiler error. Add them in the same change as the feature, not as a follow-up.
 
---
 
## Bug Prevention Checklist
 
Before writing any code:
 
- [ ] Read the current state of every file you plan to modify. Do not rely on memory.
- [ ] Search for all existing usages of any function, command, or type you are changing.
- [ ] If adding a Tauri command: confirm its exact name in `generate_handler![]` before writing `invoke()`.
- [ ] If touching the database: read the relevant migration file(s) to confirm the current schema.
- [ ] If spanning Rust + TypeScript: write the Rust struct first, then the TypeScript interface.
- [ ] If adding a new window: give it a `label` and add it to `capabilities/default.json`.
- [ ] If adding a new `tauri-plugin-*`: update capabilities in the same change.
- [ ] Run `cargo check` from `src-tauri/` before declaring anything done. If it fails, fix it. Don't ship a solution that doesn't compile.
 
---
 
## Feature Status & Roadmap
 
### What's working in v0.1.3
 
| Feature | Status |
|---|---|
| Contact CRUD | ✅ Complete |
| Pipeline statuses (custom) | ✅ Complete |
| Tag system | ✅ Complete |
| CSV/XLSX import (2-step) | ✅ Complete |
| Table view | ✅ Complete |
| Kanban view | ✅ Complete |
| Compose & send email | ✅ Complete |
| Schedule email (future date) | ✅ Complete |
| Gmail OAuth integration | ✅ Complete |
| Outlook OAuth integration | ✅ Complete |
| Email sync (inbox threads) | ✅ Complete |
| Manual contact summary | ✅ Complete |
| Email templates (mail merge) | ✅ Complete |
| Command palette (⌘K) | ✅ Complete |
| Theme (light/dark/system) | ✅ Complete |
| App lock (PIN + encryption) | ✅ Complete |
| Export data (JSON) | ✅ Complete |
| Error boundary (crash recovery) | ✅ Complete |
| Dashboard | 🔶 Partially scaffolded |
| Activity timeline | 🔶 Hardcoded — dynamic events not yet wired |
| Notes page | 🔴 Placeholder only |
| Tasks page | 🔴 Placeholder only |
| Emails page | 🔴 Placeholder only |
 
### What's coming next
 
These are the things I'm actively working toward, roughly in order:
 
1. Dynamic activity timeline — status changes, sent emails, and replies should appear automatically
2. Bulk status update UI — the backend command already exists, frontend just isn't wired up yet
3. Full pipeline configuration UI — create, reorder, color, delete custom stages
4. Tag filtering on the contacts page
5. Multi-step email campaigns — the core Streak feature that kicked this whole project off
6. Email open/click tracking — once campaigns are in, tracking comes with it
7. Polished dashboard with real data
8. Keyboard shortcut system (full set, not just ⌘K)
9. Onboarding flow for first-time users
10. Unified emails page (lightweight inbox view)
11. Tasks page (job-search to-do list, tied to contacts)
 
### What's been deliberately dropped
 
A few things from earlier plans that aren't happening:
 
- Paid tier / subscription model — free forever, no Clerk, no billing
- Browser extension for LinkedIn — CSV import covers this well enough
- AI email drafting — out of scope for now, may revisit as an opt-in feature later
- Multi-user/team features — single-user app, not a SaaS product
- Mobile app — desktop only for the foreseeable future
 
---
 
*OutreachOS is built and maintained by [Harshit Singh](https://harshit-portfolio.me). Questions, issues, and PRs are welcome.*