# JobDex — Developer Wiki

> Built by a student who got tired of paying for CRMs. If you're reading this, you probably get it.

This wiki is for developers who want to understand how JobDex is built, contribute to it, or fork it for their own use. If you're a regular user looking for setup help, the [user guide](https://docs.jobdex.tech) is a better starting point.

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
- [Scheduler & Background Service](#scheduler--background-service)
- [Import Pipeline](#import-pipeline)
- [Data Backup & Restore](#data-backup--restore)
- [Layout & Settings Architecture](#layout--settings-architecture)
- [CI/CD Pipeline](#cicd-pipeline)
- [Local Development](#local-development)
- [Coding Conventions](#coding-conventions)
- [Bug Prevention Checklist](#bug-prevention-checklist)
- [Feature Status & Roadmap](#feature-status--roadmap)

---

## Why This Exists

Streak's free trial expired. I didn't want to pay for features I knew I could build. So I built them.

JobDex is a privacy-first, offline-capable personal CRM for students and professionals doing systematic relationship outreach — job searches, VC research, professional networking. All data lives on your machine in an encrypted SQLite database. No cloud. No telemetry. No subscription.

It's a personal project I'm sharing openly. The codebase is intentional, not enterprise-grade — but it's clean, well-structured, and built to last.

---

## Contributing

JobDex is open source and genuinely welcomes contributions. Here's what that looks like in practice.

### What I'd love help with

- **Bug reports** — If something crashes or behaves weirdly, open an issue with your OS, app version, and what you were doing. Even "it just stopped working" is helpful.
- **UI/UX improvements** — The app is functional but some flows are rough. If you notice something that feels off, tell me or send a PR.
- **Feature contributions** — Check the roadmap section before starting. If something is marked 🟡 Soon, I'm actively thinking about how to build it — ping me before investing time so we can discuss the right approach.
- **Windows & Linux testing** — I develop on macOS. Windows and Linux builds ship via CI but I can't catch every platform-specific issue myself. If you're on either and something breaks, please report it.
- **Documentation fixes** — If something in this wiki is wrong or out of date, a PR fixing it is one of the most useful contributions you can make.

### What to expect from me

I'll try to respond to issues and PRs within a few days. I'm a student, so response time may vary during exams. I'll always explain my reasoning if I decline a contribution — nothing gets silently closed.

### How to open a good issue

```
**What happened:** [describe the bug]
**What I expected:** [what should have happened]
**Steps to reproduce:** [numbered steps]
**Environment:** macOS/Windows/Linux, app version (found in Settings → About)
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
│   TipTap rich-text editor · DOMPurify           │
└───────────────────────┬─────────────────────────┘
                        │  Tauri IPC (invoke)
┌───────────────────────▼─────────────────────────┐
│               src-tauri  (Rust)                  │  ← Tauri Command Layer
│   lib.rs · error.rs · scheduler.rs              │
│   launchagent.rs · tray.rs · AppError enum      │
└───────────────────────┬─────────────────────────┘
                        │  Rust function calls
┌───────────────────────▼─────────────────────────┐
│            jobdex-core  (Rust crate)             │  ← Business Logic
│   SQLx · OAuth2 · reqwest · calamine/csv        │
│   email_service · crypto · import · settings    │
└───────────────────────┬─────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────┐
│    SQLCipher-encrypted SQLite  (jobdex.db)       │  ← Local Database
│   App data dir · OS Keychain for master key     │
└─────────────────────────────────────────────────┘
```

The frontend never touches the filesystem directly. Everything goes through the typed Rust command bridge. This is intentional — it keeps the security boundary clean and makes it easy to audit what the app can actually do.

A separate background task (the [scheduler](#scheduler--background-service)) runs alongside the Tauri command layer, polling the `scheduled_emails` table every 60 seconds to send queued messages at their scheduled time.

---

## Repository Structure

```
JobDex/
├── src/                        # React + TypeScript frontend
│   ├── App.tsx                 # Root component — Router + ErrorBoundary + Providers
│   ├── components/
│   │   ├── contacts/           # AddContactDialog, EditContactDialog, StatusPicker,
│   │   │                       #   EmailHistoryTab, AddContactDropdown
│   │   ├── email/              # ComposeEmailDialog, EmailBody (DOMPurify-sanitised),
│   │   │                       #   RichTextEditor (TipTap)
│   │   ├── templates/          # EditTemplateDialog
│   │   ├── error-boundary/     # ErrorBoundary (class component, crash recovery)
│   │   ├── import/             # ImportDialog (Map → Duplicate Check 2-step flow)
│   │   ├── kanban/             # KanbanBoard, KanbanColumn, KanbanCard (dnd-kit)
│   │   ├── layout/             # AppLayout, AppSidebar, CommandPalette, TopCommandBar,
│   │   │                       #   PageHeader, LockScreen, ShortcutHelpDialog
│   │   ├── onboarding/         # OnboardingFlow (first-launch wizard)
│   │   ├── providers/          # ThemeProvider, SettingsProvider
│   │   ├── settings/           # EmailSettingsTab, PipelineSettingsTab,
│   │   │                       #   SecuritySettingsTab, KeyboardSettingsTab,
│   │   │                       #   AboutTab, EditSignatureDialog, EditStatusDialog
│   │   ├── tags/               # ManageTagsDialog
│   │   ├── ui/                 # Shadcn/Radix base components
│   │   └── whats-new-modal.tsx # Version upgrade changelog modal
│   ├── hooks/
│   │   ├── use-errors.ts       # Centralized error handler (sonner toasts)
│   │   ├── use-settings.ts     # Re-exports SettingsProvider context
│   │   ├── use-statuses.ts     # Pipeline status CRUD
│   │   ├── use-tags.ts         # Tag CRUD + assign/unassign
│   │   └── use-keyboard-shortcuts.ts  # Global keybinding dispatcher
│   ├── pages/
│   │   ├── DashboardPage.tsx       # Contact counts by pipeline stage
│   │   ├── ContactsPage.tsx        # Main contacts list (table + kanban), bulk actions
│   │   ├── ContactDetailPage.tsx   # Full contact view — edit, tags, emails, events, files
│   │   ├── EmailsPage.tsx          # Inbox + Scheduled tabs
│   │   ├── TemplatesPage.tsx       # Email templates with mail merge + attachments
│   │   ├── SettingsPage.tsx        # 7 tabs (see Layout & Settings Architecture)
│   │   ├── NotesPage.tsx           # Placeholder
│   │   └── TasksPage.tsx           # Placeholder
│   ├── types/crm.ts            # TypeScript interfaces: Contact, Status, Tag,
│   │                           #   EmailAccount, EmailMessage, EmailAttachment,
│   │                           #   ContactEvent, EmailTemplate, ContactFile,
│   │                           #   EmailSignature, ImportSummary, ScheduledEmail
│   ├── changelog.ts            # Release notes array (About tab + What's New modal)
│   └── lib/utils.ts            # cn(), getInitials(), getColorHex()
│
├── src-tauri/                  # Tauri (Rust) backend
│   ├── src/
│   │   ├── lib.rs              # All Tauri commands (~63), app setup, DB init
│   │   ├── error.rs            # AppError enum (thiserror + serde)
│   │   ├── scheduler.rs        # Background email scheduler (60s poll loop)
│   │   ├── launchagent.rs      # macOS launch agent (background service autostart)
│   │   ├── tray.rs             # System tray icon handling
│   │   ├── utils.rs            # Shared helpers (open_external_url, etc.)
│   │   └── main.rs             # Binary entry point
│   ├── Cargo.toml
│   ├── tauri.conf.json         # App config (name, version, window, bundle targets)
│   └── capabilities/           # Tauri v2 permissions config
│
├── src-core/                   # Rust core library (jobdex-core crate)
│   ├── src/
│   │   ├── lib.rs              # Crate entry, public exports
│   │   ├── db.rs               # SQLCipher init, plaintext→encrypted migration, models
│   │   ├── crypto.rs           # Master key generation, PIN hashing
│   │   ├── email_service.rs    # EmailService (OAuth, sync, send, refresh, attachments)
│   │   ├── gmail.rs            # Gmail API client
│   │   ├── outlook.rs          # Outlook (Microsoft Graph) API client
│   │   ├── import.rs           # CSV/XLSX import, dedup logic
│   │   ├── settings.rs         # Settings key-value helpers
│   │   ├── oauth_html.rs       # OAuth callback HTML pages
│   │   └── bin/                # Auxiliary binaries
│   ├── migrations/             # 21 SQLite migration files (ISO timestamp naming)
│   └── Cargo.toml
│
└── .github/workflows/
    ├── build.yml               # CI: builds on push to main (macOS, Windows, Linux)
    └── release.yml             # CD: 3-platform release on tag push (v*)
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
| @dnd-kit | 6+10 | Drag-and-drop (Kanban + pipeline reordering) |
| date-fns | 4.1 | Date formatting |
| react-day-picker | 9.x | Calendar picker (schedule email dialog) |
| @tiptap/react | 3.22 | Rich-text editor (email composer, templates) |
| @tiptap/starter-kit | 3.22 | TipTap base extensions |
| dompurify | 3.3 | HTML sanitisation (rendered email bodies) |
| @tauri-apps/api | 2.10.1 | Tauri IPC bridge |
| @tauri-apps/plugin-dialog | 2.7 | Native file dialogs |

### Backend — Tauri App (`src-tauri`)

| Technology | Version | Purpose |
|---|---|---|
| Tauri | 2.10.3 | Desktop shell, native IPC, tray-icon feature |
| Rust (Edition 2021) | stable | All backend logic |
| sqlx (SQLite) | 0.8.6 | Async database access |
| tokio | 1.49 | Async runtime |
| thiserror | latest | Structured error types |
| serde + serde_json | 1.x | Frontend serialization |
| uuid | 1.19 | Entity ID generation |
| chrono | 0.4 | DateTime handling |
| dirs | 5.x | Locate app data dir |
| keyring | 3.6 | OS keychain integration |
| reqwest | 0.12 | HTTP client (update checker) |
| tauri-plugin-dialog | 2 | Native file picker dialogs |
| tauri-plugin-opener | 2 | Open files/URLs (restricted allowlist) |

### Backend — Core Library (`src-core`)

| Technology | Version | Purpose |
|---|---|---|
| sqlx | 0.8.6 | DB models + compile-time queries + 21 migrations |
| oauth2 | 5.x | Gmail and Outlook OAuth 2.0 with PKCE |
| reqwest | 0.12 | HTTP client for Gmail/Graph API |
| calamine | 0.26 | `.xlsx` file parsing |
| csv | 1.3 | `.csv` file parsing |
| mail-parser | 0.9 | Email header + MIME parsing |
| aes-gcm | 0.10 | AES-256-GCM (crypto helpers) |
| pbkdf2 | 0.12 | Key derivation (PIN lock) |
| sha2 | 0.10 | SHA-256 / SHA-512 hashing |
| hex | 0.4 | Hex encoding (SQLCipher key format) |
| keyring | 3.x | OS-level keychain management |
| tokio | 1.49 | Async runtime |
| chrono | 0.4 | DateTime with serde support |
| tracing | 0.1 | Structured logging |

**SQLCipher is a hard requirement.** Builds set `SQLX_SQLITE_USE_SQLCIPHER=1` and link against a platform-native SQLCipher install. See [Local Development](#local-development) for setup steps.

---

## Data Model

The database lives at `jobdex.db` inside the app data directory (see [Local Development](#local-development) for platform-specific paths). All tables are SQLCipher-encrypted; there is no plaintext fallback on disk.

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
| `status` | TEXT | Legacy free-text field — kept for back-compat, do not use |
| `status_id` | TEXT | FK → `statuses.id` |
| `intelligence_summary` | TEXT | Legacy free-text summary — kept for back-compat |
| `last_interaction_at` | DATETIME | Nullable — most recent activity |
| `last_contacted_date` | DATETIME | Nullable — explicit outreach date |
| `next_contact_date` | DATETIME | Nullable — manual next-touch date |
| `next_contact_event` | TEXT | Nullable — derived from soonest upcoming `contact_events` row |
| `cadence_stage` | INTEGER | Nullable |
| `ai_talking_points` | TEXT | **Legacy** — AI features removed in v0.1.1; column retained for back-compat |
| `ai_company_intel` | TEXT | **Legacy** — same |
| `ai_last_analyzed` | DATETIME | **Legacy** — same |
| `ai_profile_version` | INTEGER | **Legacy** — same |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP |
| `updated_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP |

### `statuses`

| Column | Type |
|---|---|
| `id` | TEXT PK |
| `label` | TEXT NOT NULL UNIQUE |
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

`tags` stores `id`, `name`, `color`, `created_at`. The `contact_tags` junction table maps `contact_id ↔ tag_id` with a composite primary key and `ON DELETE CASCADE` on both FKs.

### `email_accounts`

Stores OAuth-connected Gmail and Outlook accounts. `access_token` and `refresh_token` columns are serde-skipped at the frontend boundary but live inside the encrypted DB. `last_synced_at` drives incremental sync.

### `email_threads` / `email_messages` / `email_attachments`

Three-table structure for synced mail:
- `email_threads` — groups messages by conversation, links to a contact and account
- `email_messages` — individual messages with `from_email`, `to_email`, `subject`, `body`, `html_body`, `sent_at`, `status` (`received`/`sent`/`draft`), `provider_message_id` (unique dedup index), `manually_assigned`
- `email_attachments` — per-message attachments with `filename`, `content_type`, `file_size`, `file_path` (absolute path inside app data dir)

### `scheduled_emails`

The queue polled by the [scheduler](#scheduler--background-service).

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT PK | |
| `contact_id` | TEXT NOT NULL | FK → contacts, CASCADE |
| `account_id` | TEXT NOT NULL | FK → email_accounts, CASCADE |
| `subject` | TEXT NOT NULL | |
| `body` | TEXT NOT NULL | |
| `scheduled_at` | DATETIME NOT NULL | When to send |
| `status` | TEXT | `pending` / `sent` / `failed` |
| `error_message` | TEXT | Last send error, if any |
| `attachment_paths` | TEXT | JSON array of absolute file paths |
| `created_at` | DATETIME | |

### `email_templates`

| Column | Type |
|---|---|
| `id` | TEXT PK |
| `name` | TEXT NOT NULL |
| `subject` | TEXT |
| `body` | TEXT |
| `attachment_paths` | TEXT (JSON array) |
| `created_at` / `updated_at` | DATETIME |

Variable chips (`{{first_name}}`, `{{company}}`, etc.) are substituted at compose time in both subject and body.

### `email_signatures`

Per-signature rows with `id`, `name`, `content` (HTML), timestamps. Signatures are pickable at compose time.

### `contact_events`

Unified table for both user-created events and auto-logged activity. `event_type` discriminates:
- `user_event` — meetings, calls, manual reminders
- `activity` — system-logged status changes, email sends, tag assignments

Columns: `id`, `contact_id` (FK, CASCADE), `title`, `description`, `event_at`, `event_type`, `created_at`, `updated_at`. Indexed on `contact_id` and `event_at`.

### `contact_files`

Per-contact file attachments (resumes, cover letters, anything). Columns: `id`, `contact_id` (FK, CASCADE), `filename`, `file_path` (absolute, inside `app_data_dir/files/`), `created_at`. Files are copied on attach and stored with a UUID prefix to avoid collisions.

### `settings` (key-value store)

```
key         TEXT PRIMARY KEY
value       TEXT NOT NULL
updated_at  DATETIME DEFAULT CURRENT_TIMESTAMP
```

Known keys include `theme_mode`, `lock_pin_hash`, `lock_pin_salt`, `background_service_enabled`, `last_seen_version`, and `shortcut.*` (keyboard remappings). Legacy keys like `ai_provider`, `ai_model`, `tracking_secret`, and `tracking_server_url` remain in the schema but are no longer read or written by the current UI.

### Dropped tables (as of migration 21)

`companies`, `applications`, `campaigns`, `interactions` — scaffolded early, never wired up to any command, and dropped in `20260407000002_drop_dead_tables.sql`.

---

## Application Routes

| Route | Page | Status |
|---|---|---|
| `/` | DashboardPage | ✅ Contact counts by pipeline stage |
| `/people` | ContactsPage (table + kanban) | ✅ |
| `/people/:id` | ContactDetailPage | ✅ |
| `/emails` | EmailsPage (Inbox + Scheduled tabs) | ✅ |
| `/templates` | TemplatesPage | ✅ |
| `/settings` → `/settings/:tab` | SettingsPage | ✅ |
| `/notes` | NotesPage | 🔴 Placeholder |
| `/tasks` | TasksPage | 🔴 Placeholder |

All pages share an `AppLayout` wrapper that renders `AppSidebar`, a command bar with ⌘K, and an outlet context exposing dialog triggers and a refresh counter (see [Layout & Settings Architecture](#layout--settings-architecture)).

---

## Tauri Command Reference

All commands are registered in `tauri::generate_handler![...]` inside `src-tauri/src/lib.rs` and called from the frontend via `invoke("command_name", { args })`.

> ⚠️ **Critical naming rule:** Command names are always `snake_case` in both Rust and every `invoke()` call. Never camelCase. This is the single most common source of silent bugs in this stack.

### Contact Commands

| Command | Key Args | Returns |
|---|---|---|
| `get_contacts` | — | `ContactWithTags[]` |
| `get_contact_by_id` | `id` | `ContactWithTags` |
| `add_contact` | `args: { firstName, lastName, email?, linkedinUrl?, statusId?, title?, company?, location?, companyWebsite? }` | `String` (new ID) |
| `update_contact` | `args: { id, ...partial fields }` | `()` — COALESCE-style partial update |
| `delete_contact` | `id` | `()` |
| `clear_contact_next_date` | `id` | `()` |
| `delete_contacts_bulk` | `ids: String[]` | `u64` (deleted count) |
| `update_contacts_status_bulk` | `ids: String[], status_id` | `()` |
| `fix_orphan_contacts` | — | `String` (seeds default statuses, fixes NULL status_ids) |

### Contact Events & Activity

| Command | Key Args | Returns |
|---|---|---|
| `get_contact_events` | `contact_id` | `ContactEvent[]` — user-created events only |
| `get_contact_activity` | `contact_id` | `ContactEvent[]` — system-generated activity log |
| `create_contact_event` | `args: { contactId, title, description?, eventAt }` | `String` (ID) |
| `update_contact_event` | `args: { id, title?, description?, eventAt? }` | `()` |
| `delete_contact_event` | `id` | `()` |

### Status & Tag Commands

| Command | Key Args | Returns |
|---|---|---|
| `get_statuses` | — | `Status[]` |
| `create_status` | `label, color` | `String` (new ID) |
| `update_status` | `id, label, color` | `()` |
| `delete_status` | `id` | `()` — also NULLs all contacts using this status |
| `reorder_statuses` | `positions: { id, position }[]` | `()` |
| `get_tags` | — | `Tag[]` |
| `create_tag` | `name, color` | `String` (new ID) |
| `update_tag` | `id, name, color` | `()` |
| `delete_tag` | `id` | `()` |
| `assign_tag` | `contact_id, tag_id` | `()` — also writes activity event |
| `unassign_tag` | `contact_id, tag_id` | `()` — also writes activity event |

### Email / Account Commands

| Command | Key Args | Returns |
|---|---|---|
| `get_email_accounts` | — | `EmailAccount[]` |
| `gmail_connect` | — | `String` — opens browser, OAuth PKCE via ephemeral localhost port |
| `outlook_connect` | — | `String` — same flow for Microsoft Graph |
| `email_send` | `account_id, contact_id?, to, subject, body, attachment_paths: String[]` | `String` |
| `email_schedule` | `account_id, contact_id, subject, body, scheduled_at: i64, attachment_paths: String[]` | `String` |
| `get_emails_for_contact` | `contact_id` | `EmailMessage[]` |
| `get_all_emails` | `status_filter?, limit?, offset?` | `EmailMessage[]` (default limit 100) |
| `get_attachments_for_message` | `message_id` | `EmailAttachment[]` |
| `open_attachment` | `file_path` | `()` |
| `delete_email_account` | `account_id` | `()` |
| `sync_email_accounts` | — | `SyncResult[]` |
| `sync_email_account` | `account_id` | `SyncResult` |
| `reset_email_sync_state` | `account_id?` | `()` — clears `last_synced_at` |
| `check_email_credentials` | — | `{ gmailConfigured, outlookConfigured }` |
| `save_email_credentials` | `provider, client_id, client_secret` | `()` — stored in OS keychain |

### Email Template Commands

| Command | Key Args | Returns |
|---|---|---|
| `get_email_templates` | — | `EmailTemplate[]` (ordered by name ASC, with parsed attachment paths) |
| `upsert_email_template` | `id?, name, subject?, body?, attachment_paths?` | `String` (ID) |
| `delete_email_template` | `id` | `()` |

### Email Signature Commands

| Command | Key Args | Returns |
|---|---|---|
| `get_signatures` | — | `EmailSignature[]` |
| `upsert_signature` | `id?, account_id, name, signature` | `String` (ID) |
| `delete_signature` | `id` | `()` |

### Scheduled Email Commands

| Command | Key Args | Returns |
|---|---|---|
| `get_scheduled_emails` | `contact_id?` | `ScheduledEmail[]` (joined with contact name) |
| `cancel_scheduled_email` | `id` | `()` |
| `update_scheduled_email` | `id, subject, body, scheduled_at: i64` | `()` |

### Contact File Commands

| Command | Key Args | Returns |
|---|---|---|
| `get_contact_files` | `contact_id` | `ContactFile[]` |
| `attach_file` | `contact_id, src_path` | `ContactFile` — copies into `app_data_dir/files/` |
| `delete_contact_file` | `id` | `()` |
| `open_contact_file` | `id` | `()` |

### Import Commands

| Command | Key Args | Returns |
|---|---|---|
| `get_import_headers` | `file_path` | `ImportPreview` |
| `analyze_import` | `file_path, mapping: ColumnMapping` | `ImportAnalysis { totalDetected, newCount, duplicateCount }` |
| `import_contacts` | `file_path, mapping, mode: "skip" \| "merge" \| "none"` | `ImportResult { imported, skipped, merged, failed, errors }` |

### Backup / Restore Commands

| Command | Key Args | Returns |
|---|---|---|
| `export_all_data` | — | `String` (JSON, v1.2 format) |
| `export_all_data_to_path` | `file_path` | `()` — traversal-validated |
| `import_all_data` | `file_path` | `ImportSummary` — accepts v1.0 / v1.1 / v1.2; merge semantics |

### Settings & Security Commands

| Command | Key Args | Returns |
|---|---|---|
| `get_settings` | — | `HashMap<String, String>` |
| `save_setting` | `key, value` | `()` |
| `save_api_key` | `service, key` | `()` |
| `set_lock_pin` | `pin` | `()` — PBKDF2-hashed |
| `verify_lock_pin` | `pin` | `bool` |
| `has_lock_pin` | — | `bool` |
| `remove_lock_pin` | — | `()` |
| `clear_all_data` | — | `()` |

### Background Service Commands

| Command | Key Args | Returns |
|---|---|---|
| `enable_background_service` | — | `()` — installs macOS launch agent |
| `disable_background_service` | — | `()` |
| `is_background_service_enabled` | — | `bool` |

### Update Checker

| Command | Key Args | Returns |
|---|---|---|
| `check_for_update` | — | `String` — queries GitHub releases, 1-hour cache |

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

All components call `const { handleError } = useErrors()`. Never use `toast.error()`, `alert()`, or `console.error()` directly. The hook detects structured `AppError` objects, formats them as readable messages, and offers a copy-to-clipboard action. Success messages use `toast.success()` from `sonner` directly.

---

## Security Architecture

Privacy-first is a real constraint here, not a marketing claim. Security is implemented natively in Rust across two independent layers.

### Layer 1 — Full Database Encryption (SQLCipher)

The entire `jobdex.db` file is encrypted at the page level by SQLCipher 4. Parameters (explicit, set via PRAGMA in `src-core/src/db.rs`):

| Parameter | Value |
|---|---|
| Cipher | SQLCipher 4 default (AES-256-CBC with HMAC) |
| `cipher_page_size` | `4096` |
| `kdf_iter` | `256000` |
| `cipher_kdf_algorithm` | `PBKDF2_HMAC_SHA512` |
| `cipher_hmac_algorithm` | `HMAC_SHA512` |
| Master key | 256-bit, stored in OS keychain via `keyring` crate |

The master key is generated locally on first run and persisted in macOS Keychain / Windows Credential Manager / Linux Secret Service. It is never written to disk in plaintext. If a legacy plaintext database is detected, `migrate_plaintext_to_encrypted` re-encrypts it in place using SQLCipher's `sqlcipher_export()` function.

Because the database itself is encrypted, OAuth tokens, email bodies, and every other sensitive field live inside an already-encrypted container. **There is no second field-level encryption layer** — that complexity was removed in favor of a single, auditable cryptographic boundary.

### Layer 2 — PIN Lock (optional)

The optional app lock screen uses a separate hash chain so that the PIN cannot be used to derive the DB master key:

| Parameter | Value |
|---|---|
| Algorithm | `PBKDF2-HMAC-SHA256` |
| Iterations | `100000` |
| Salt | 16-byte random, per install |
| Hash + salt storage | `settings` table (inside the encrypted DB) |

These parameters are **frozen** — changing them breaks existing PIN-locked installs. Key derivation logic lives in exactly one function (`src-core/src/crypto.rs`). Never duplicate or inline it.

### Application Hardening

- **Strict CSP**: The Tauri webview enforces a Content Security Policy. External communication is whitelisted only to required hosts: `accounts.google.com`, `oauth2.googleapis.com`, `gmail.googleapis.com`, `login.microsoftonline.com`, `graph.microsoft.com`, `www.googleapis.com`, `api.github.com` (update check), plus Google Fonts.
- **Capability allowlist**: `src-tauri/capabilities/default.json` restricts `opener:allow-open-url` to Google, Microsoft, GitHub, and LinkedIn hosts. Any new outbound protocol needs an explicit entry.
- **Process isolation**: The frontend has zero direct filesystem access. Everything goes through the typed, audited Rust command bridge.
- **HTML email sanitisation**: Rendered `html_body` content from synced inboxes is sanitised through DOMPurify before mounting in the React tree.
- **OAuth callback via ephemeral port**: Gmail and Outlook OAuth flows spin up a short-lived localhost listener and complete before the main window is touched. The legacy `outreachos://` deep-link handler was removed because the ephemeral-port approach eliminates cold-launch callback races.

---

## Email Integration

JobDex supports Gmail and Outlook via OAuth 2.0 with PKCE. The flow:

1. The user pastes their OAuth client ID and secret into **Settings → Email Integration** and clicks *Save*. Credentials are written to the OS keychain via `save_email_credentials` — **no more `credentials.json` files on disk**.
2. The user clicks *Connect Gmail* or *Connect Outlook*. `gmail_connect` / `outlook_connect` spawns a PKCE OAuth flow, opens the provider consent page in the default browser, and awaits the callback on an ephemeral localhost port.
3. The access + refresh tokens land in `email_accounts` inside the encrypted DB. Token refresh happens transparently in `EmailService`.

### What's wired up

- **Multi-account support** — connect multiple Gmail *and* Outlook accounts simultaneously
- **Incremental sync** — `sync_email_accounts` uses `last_synced_at` per account; `reset_email_sync_state` forces a full re-sync when needed
- **Compose** — TipTap rich-text editor, variable chips (`{{first_name}}`, `{{company}}`) in subject *and* body, attachment picker, template picker, signature picker
- **Send** — `email_send` supports optional `contact_id` to auto-link the sent message and write a timeline activity event
- **Schedule** — `email_schedule` queues a message into `scheduled_emails` with attachments and a Unix-timestamp send target (see [Scheduler & Background Service](#scheduler--background-service))
- **Templates** — stored in `email_templates`, including attachment paths
- **Signatures** — per-account signatures in `email_signatures`, pickable at compose time
- **Inbox** — `get_all_emails` with `received`/`sent` filters, rendered on the Emails page with sanitised HTML bodies via the `EmailBody` component
- **Attachments** — three independent attachment pathways (per-contact files, email message attachments, scheduled/template attachment lists) all copy into `app_data_dir/files/` with UUID-prefixed names

---

## Scheduler & Background Service

### In-process scheduler (`src-tauri/src/scheduler.rs`)

On app boot, `start_email_scheduler(app_handle, db)` spawns a tokio task that loops forever until a `SHUTDOWN_FLAG` atomic is set on app close. Each tick:

1. Sleep 60 seconds (`Duration::from_secs(60)`).
2. Query `scheduled_emails` for rows with `status = 'pending' AND datetime(scheduled_at) <= CURRENT_TIMESTAMP`, joined with `contacts` to pull the recipient address.
3. For each row, call `EmailService::send_email()` with the stored subject, body, and attachments.
4. On success → update the row to `status = 'sent'`.
5. On failure → leave `status = 'pending'` for the next tick **and** emit an `email_schedule_failed` event to the frontend with `{ email_id, to_email, subject, error }` so the Emails page can show a banner.

### Background service (optional, macOS)

When the user enables the background service in Settings → Appearance, `enable_background_service` installs a macOS launch agent (`src-tauri/src/launchagent.rs`). This lets scheduled emails fire on time even when the main JobDex window isn't open — the Tauri app launches headlessly into the tray, runs the scheduler, and exits. `disable_background_service` removes the launch agent; `is_background_service_enabled` reports current state.

Windows / Linux support for this flow is planned but not yet wired up.

---

## Import Pipeline

The import flow is a **2-step UI workflow**.

**Step 1 — Column Mapping**

1. User selects a `.csv` or `.xlsx` file via native file dialog.
2. `get_import_headers` reads column names without loading all rows (path is traversal-validated).
3. User maps each column to a contact field (`first_name`, `last_name`, `email`, `linkedin_url`, `company`, `title`, `company_website`). The CSV mapper auto-suggests a `company_website` mapping when the header matches.

**Step 2 — Duplicate Check**

1. `analyze_import` runs a dry-run returning `{ totalDetected, newCount, duplicateCount }`.
2. User picks a dedup mode: **Skip** (new contacts only), **Merge** (fill missing fields on duplicates, never overwrite), or **Import All** (no dedup).
3. `import_contacts` executes and returns `{ imported, skipped, merged, failed, errors }`.

**Deduplication order:**

1. Exact email match (case-insensitive)
2. LinkedIn URL slug match (e.g. `/in/john-doe`)
3. First name + last name + company (case-insensitive fuzzy match)

---

## Data Backup & Restore

Full JSON backups are independent of the CSV import pipeline and round-trip everything.

### Export

- `export_all_data` returns a JSON string (v1.2 format) containing: contacts, statuses, tags, contact_tags, contact_events, contact_files metadata, email_accounts (token fields scrubbed), email_messages, email_templates, email_signatures, scheduled_emails, settings.
- `export_all_data_to_path` writes the same payload to a user-chosen path (the path is validated to prevent traversal outside the user's chosen directory).

### Restore

- `import_all_data` accepts **v1.0**, **v1.1**, or **v1.2** backup formats — older versions are upgraded in memory.
- The restore is a **merge**, not an overwrite: contacts are matched by ID and updated-in-place if they exist, inserted if they don't. Statuses and tags are merged by ID. Events, templates, signatures, and scheduled emails are restored additively.
- Returns an `ImportSummary` with counts for each entity type restored.

> Restore is intentionally non-destructive so importing an old backup on top of a newer local database won't silently nuke recent work.

---

## Layout & Settings Architecture

### AppLayout

All non-settings pages are wrapped in `AppLayout` (`src/components/layout/app-layout.tsx`), which renders the collapsible `AppSidebar`, a command bar with ⌘K, the compose email dialog, the shortcut help dialog, the What's New modal, and the onboarding flow. Pages communicate via `useOutletContext`:

```ts
{
  commandOpen: boolean;
  setCommandOpen: (open: boolean) => void;
  addContactOpen: boolean;
  setAddContactOpen: (open: boolean) => void;
  importOpen: boolean;
  setImportOpen: (open: boolean) => void;
  refreshTrigger: number;           // incremented to signal re-fetch
  handleRefresh: () => void;        // convenience wrapper that increments refreshTrigger
  setNewContactStatusId: (id?: string) => void;  // pre-select status when opening Add Contact
}
```

The compose email dialog is now local state inside `AppLayout` and is no longer exposed via outlet context.

### Settings Tabs

`SettingsPage` at `/settings/:tab` renders one of seven tabs. Default is `appearance` when no tab is supplied.

| Tab | Component | What's there |
|---|---|---|
| **Appearance** | inline | Theme mode (Light/Dark/System), background service toggle |
| **Email Integration** | `EmailSettingsTab` | Connect Gmail/Outlook, manage accounts, sync controls, client ID/secret entry |
| **Pipeline** | `PipelineSettingsTab` | Create, rename, recolor, drag-to-reorder, and delete pipeline statuses |
| **Security** | `SecuritySettingsTab` | App lock PIN set/change/remove, encryption info, audit log |
| **Shortcuts** | `KeyboardSettingsTab` | Remap any keyboard shortcut, live key capture, reset individual or all |
| **Data** | inline | Export JSON backup, restore from backup file, clear all data |
| **About** | `AboutTab` | App version, credits, GitHub/LinkedIn links, release notes |

---

## CI/CD Pipeline

Managed via GitHub Actions at `Gitter09/jobdex`.

| Workflow | Trigger | Output |
|---|---|---|
| `build.yml` | Push to `main`/`develop`, PR to `main` | Build validation on macOS, Windows, Linux + `cargo test` + `cargo fmt --check` + `cargo clippy -- -D warnings` |
| `release.yml` | Tag push matching `v*` | `.dmg` (macOS, native bundler), `.exe` NSIS (Windows), `.deb` + `.AppImage` + `.rpm` (Linux) — all uploaded as a draft GitHub Release |

Both workflows set `SQLX_SQLITE_USE_SQLCIPHER=1` and install SQLCipher per platform (`brew install sqlcipher` on macOS, `apt install libsqlcipher-dev` on Ubuntu, `vcpkg install sqlcipher:x64-windows-static-md` on Windows).

The release workflow includes a **changelog verification step** that fails the build if the version in `src/changelog.ts` doesn't match the git tag — add a new entry to `src/changelog.ts` before tagging a release, or CD will reject the build.

**To trigger a release:**

```sh
git tag v0.x.x && git push origin v0.x.x
```

Current version: **v0.2.0**

---

## Local Development

### Prerequisites

- Node.js 20+ and [Bun](https://bun.sh)
- Rust toolchain (stable)
- Tauri CLI v2
- **SQLCipher** — platform-specific:
  - macOS: `brew install sqlcipher`
  - Ubuntu/Debian: `sudo apt install libsqlcipher-dev`
  - Windows: `vcpkg install sqlcipher:x64-windows-static-md`
- `SQLX_SQLITE_USE_SQLCIPHER=1` — set in your shell or the build will link against the wrong SQLite

### Commands

```sh
# Install frontend dependencies
bun install

# Full Tauri dev with hot-reload
npm run tauri dev

# Frontend only (Vite dev server, no Rust)
bun run dev

# TypeScript + Vite production build (no Rust)
bun run build

# Rust type check (from src-tauri/)
cd src-tauri && cargo check

# Production app build (.dmg / .exe / .deb / etc.)
npm run tauri build
```

### Database Locations

| OS | Path |
|---|---|
| macOS | `~/Library/Application Support/com.jobdex.desktop/jobdex.db` |
| Windows | `C:\Users\<user>\AppData\Roaming\jobdex\jobdex.db` |
| Linux | `~/.config/jobdex/jobdex.db` |

SQLx applies all 21 migrations automatically on startup. No manual migration step needed. Attached contact files live under `files/` inside the same directory.

### Known Quirk — Tauri + macOS Focus

Never leave unguarded `println!` or `eprintln!` in production Rust code. On macOS, printing to stdout/stderr can cause the app to associate with the launching terminal, which may focus the terminal instead of the app window when launched from `/Applications`. Wrap debug logs in `#[cfg(debug_assertions)]` or use the `tracing` crate.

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

`email`, `linkedin_url`, `intelligence_summary`, `title`, `company`, `location`, `company_website`, `last_contacted_date`, `next_contact_date`, `next_contact_event`, `cadence_stage`

### Frontend Rules

- Use `const { handleError } = useErrors()` for all errors. Never `alert()`, `toast.error()`, or `console.error()` in catch blocks.
- Always re-fetch from the database after mutations — never update local state as a substitute. For pages wrapped in `AppLayout`: call `handleRefresh()` from the outlet context.
- All Dialog components must reset form state in their `onOpenChange` handler when `open` changes to `false`.
- JobDex is a single-window application. Never create additional browser windows. All secondary UI uses Dialog components.
- Any HTML email body must render through the `EmailBody` component (DOMPurify-sanitised) — never `dangerouslySetInnerHTML` raw provider content.

### Backend (Rust) Rules

- All Tauri commands return `Result<T, AppError>`. Never `Result<T, String>`.
- Generate IDs with `uuid::Uuid::new_v4().to_string()`.
- Access the pool via `db.pool()`. Never create a secondary connection pool.
- All commands must be registered in `tauri::generate_handler![...]` inside `run()`.
- Never use `std::fs` inside async Tauri commands — use `tokio::fs`.
- CPU-heavy operations (CSV parsing, XLSX parsing, bulk imports) must be spawned with `tokio::task::spawn_blocking` to avoid blocking the executor.

### SQLx / Database Rules

- **No `SELECT *` — ever.** Name every column explicitly. `SELECT *` breaks silently when migrations add or reorder columns.
- **Migrations are append-only and sequential.** Current count: **21**. Use **ISO timestamp naming**: `YYYYMMDDHHMMSS_description.sql` (e.g. `20260407000002_drop_dead_tables.sql`). Never edit an existing migration file.
- **Use compile-time `query!` / `query_as!` macros** wherever possible. Runtime `query()` strings bypass the compiler and fail silently at runtime. Only acceptable for dynamic `WHERE` clauses.
- **Wrap multi-step writes in transactions.** All bulk operations must use `BEGIN`/`COMMIT`.

### Tauri v2 Capabilities

Any new command that accesses filesystem paths outside the app data dir, makes network requests, uses the clipboard, or opens URLs needs a corresponding entry in `src-tauri/capabilities/default.json`. Missing capabilities cause silent permission denials at runtime — no compiler error. Add them in the same change as the feature, not as a follow-up.

---

## Bug Prevention Checklist

Before writing any code:

- [ ] Read the current state of every file you plan to modify. Do not rely on memory.
- [ ] Search for all existing usages of any function, command, or type you are changing.
- [ ] If adding a Tauri command: confirm its exact name in `generate_handler![]` before writing `invoke()`.
- [ ] If touching the database: read the relevant migration file(s) to confirm the current schema. Current count: 21.
- [ ] If spanning Rust + TypeScript: write the Rust struct first, then the TypeScript interface.
- [ ] If adding a new window: give it a `label` and add it to `capabilities/default.json`. (JobDex is single-window — this should rarely be needed.)
- [ ] If adding a new `tauri-plugin-*`: update capabilities in the same change.
- [ ] Run `cargo check` from `src-tauri/` before declaring anything done. If it fails, fix it. Don't ship a solution that doesn't compile.

---

## Feature Status & Roadmap

### What's working in v0.2.0

| Feature | Status |
|---|---|
| Contact CRUD | ✅ Complete |
| Pipeline statuses (custom + drag-to-reorder) | ✅ Complete |
| Tag system | ✅ Complete |
| Tag filtering on contacts list | ✅ Complete |
| Bulk status update | ✅ Complete |
| Bulk delete / bulk tag | ✅ Complete |
| CSV/XLSX import (2-step) | ✅ Complete |
| Table view | ✅ Complete |
| Kanban view | ✅ Complete |
| Compose & send email (rich text) | ✅ Complete |
| Schedule email (future date) | ✅ Complete |
| Scheduled email queue UI | ✅ Complete |
| Gmail OAuth integration | ✅ Complete |
| Outlook OAuth integration | ✅ Complete |
| Multi-account email | ✅ Complete |
| Email inbox sync (Inbox tab) | ✅ Complete |
| Email templates (mail merge + attachments) | ✅ Complete |
| Email signatures | ✅ Complete |
| Per-contact file attachments | ✅ Complete |
| Activity timeline (auto-logged) | ✅ Complete |
| User-created contact events | ✅ Complete |
| Background email scheduler | ✅ Complete |
| macOS launch agent (background service) | ✅ Complete |
| Command palette (⌘K) | ✅ Complete |
| Keyboard shortcuts + remapping UI | ✅ Complete |
| Theme (light/dark/system) | ✅ Complete |
| App lock (PIN + encryption) | ✅ Complete |
| Export data (JSON) | ✅ Complete |
| Restore from backup (merge) | ✅ Complete |
| Update checker (GitHub releases) | ✅ Complete |
| Onboarding flow (first launch) | ✅ Complete |
| What's New modal (on upgrade) | ✅ Complete |
| Error boundary (crash recovery) | ✅ Complete |
| Dashboard (status breakdown) | ✅ Complete |
| Notes page | 🔴 Placeholder only |
| Tasks page | 🔴 Placeholder only |

### What's coming next

These are the things I'm actively working toward, roughly in order:

1. **Multi-step email campaigns** — the core Streak feature that kicked this whole project off, still not shipped
2. **Scheduled email retry policy** — right now a failed send stays `pending` and retries forever; needs exponential backoff + a dead-letter state
3. **Notes page backend** — real freeform notes storage, not the stub
4. **Tasks page backend** — job-search to-do list tied to contacts
5. **Background service on Windows + Linux** — the macOS launch agent is the only platform wired up today
6. **Email open/click tracking** — reimplementation after campaigns land (the old approach was decommissioned)
7. **Polished dashboard with real data** — not just status counts; pipeline velocity, response rates, etc.
8. **Expanded keyboard shortcut surface** — more commands wired into the shortcut system

### What's been deliberately dropped

A few things from earlier plans that aren't happening:

- **Paid tier / subscription model** — free forever, no Clerk, no billing
- **Browser extension for LinkedIn** — CSV import covers this well enough
- **AI features** — removed in v0.1.1. The `ai_talking_points`, `ai_company_intel`, `ai_last_analyzed`, and `ai_profile_version` columns remain on `contacts` for back-compat but have no UI and no backend. May revisit as an opt-in feature later.
- **Email open/click tracking (legacy implementation)** — the original tracking pixel + webhook approach was decommissioned. A reimplementation is TBD after multi-step campaigns are in place.
- **Deep-link OAuth callbacks (`outreachos://`)** — replaced by ephemeral localhost port OAuth flow, which sidesteps cold-launch callback races.
- **Multi-user / team features** — single-user app, not a SaaS product
- **Mobile app** — desktop only for the foreseeable future

---

*JobDex is built and maintained by [Harshit Singh](https://harshit-portfolio.me). Questions, issues, and PRs are welcome at [Gitter09/jobdex](https://github.com/Gitter09/jobdex).*
