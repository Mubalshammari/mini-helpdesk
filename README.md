**English** · [العربية](README.ar.md)

# Mini Helpdesk

Employees can check a request’s progress without calling IT for an update. Each ticket keeps the problem, replies and status together. Support staff can prioritize work across the company, and administrators can review who changed what.

[Try the offline preview (HTML)](https://github.com/Mubalshammari/mini-helpdesk/releases/download/preview-v1.0.0/Mini-Helpdesk-Preview.html) · [Download for Windows (x64)](https://github.com/Mubalshammari/mini-helpdesk/releases/download/preview-v1.0.0/Mini-Helpdesk-Preview-Setup-x64.exe) · [Set up the connected app](#connected-application)

<a name="film"></a>

## One printer stops. Five departments need an answer.

**[Watch the film in English · 37 seconds](https://mubalshammari.github.io/kuwait-company-atlas/docs/films/watch.html?project=helpdesk&lang=en)** · [Download MP4](https://github.com/Mubalshammari/mini-helpdesk/raw/refs/heads/main/docs/films/EN.mp4)

See how support links five reports to one incident and sends a single update. Each employee sees their own conversation. A manager can check the team’s workload and act before a response is late.

**Design preview.** The bilingual interface, shared incident updates and service deadlines belong to a new design under review. These features are unavailable in Preview 1.0.0 and in the connected app on `main`.

## Try Preview 1.0.0

![Administrator overview in Preview 1.0.0 showing workload by status, unassigned tickets and urgent requests](docs/showcase/overview.webp)

Open the downloaded HTML file in a browser. This English-language preview starts with 28 fictional tickets and needs no account or server. Use **Preview account** to see the same workspace from three perspectives. To keep your changes, reopen the same file in the same location and browser.

| Role | Try this in the offline preview |
| --- | --- |
| Employee | Submit a request with a screenshot. Open the ticket to review the image and follow the conversation. |
| IT support | Open **Urgent tickets** and choose **Claim ticket**. Select **Hand off** to pass it to a colleague with a private note. |
| Administrator | Review workload by status. Open **Audit trail** to check who changed a ticket or its assignment. |

| Support queue | Private handoff |
| --- | --- |
| [![Queue organized by priority, status and assignee](docs/showcase/queue.webp)](docs/showcase/queue.webp) | [![An agent selects a colleague and adds a private handoff note](docs/showcase/handoff.webp)](docs/showcase/handoff.webp) |

<details>
<summary>Employee view on a phone</summary>

<img src="docs/showcase/mobile.webp" width="300" alt="Employee ticket with a screenshot of a paused print queue">

</details>

**Windows preview.** The unsigned installer sets up **Mini Helpdesk Preview** for the current user. Open it from Start. Sample data stays in that Windows profile. Compare the installer’s SHA-256 hash with the [published checksum](https://github.com/Mubalshammari/mini-helpdesk/releases/download/preview-v1.0.0/SHA256SUMS.txt).

```powershell
Get-FileHash .\Mini-Helpdesk-Preview-Setup-x64.exe -Algorithm SHA256
```

[Release files](https://github.com/Mubalshammari/mini-helpdesk/releases/tag/preview-v1.0.0) · [Build the offline preview](preview/README.md)

## Connected application

The web and Windows clients share a React and Tailwind CSS interface and connect to the same Supabase project. Each user signs in with an individual account. The screenshots above show the offline preview. For the connected app, ticket claiming, staff handoffs and private notes are under review in [pull request #1](https://github.com/Mubalshammari/mini-helpdesk/pull/1).

| Access on `main` | Responsibilities |
| --- | --- |
| Employee | Choose a category and initial priority, search and filter personal tickets, edit the title and description while open, follow the status timeline and reply. |
| IT support | Search the company queue, update status and priority, respond to employees and review ticket history. |
| Administrator | Handle support requests, manage user roles and review account changes. Permanent account deletion requires confirmation. |

The interface supports light and dark themes. New tickets, updates and replies refresh through Supabase Realtime. The notification bell and distinct sounds flag new work and replies. **Refresh** works independently of live updates and shows the last refresh time.

<details>
<summary><strong>Access rules, notifications and record retention</strong></summary>

PostgreSQL enforces access through grants, row-level security, constraints, triggers and database functions. The [migrations](supabase/migrations/) define the rules.

- Employees can read their own tickets. Staff can access the company queue. Comments follow access to the parent ticket. Database checks restrict which fields each role can edit, including when the requester is also a staff member.
- `create_ticket()` allows five submissions per user in a rolling hour and rejects identical titles and descriptions within ten minutes. Replies are limited to twenty per hour. Per-user locks serialize concurrent submissions. The database checks field lengths and the form includes an automated-submission check.
- `is_staff()` and `is_admin()` distinguish support access from administration. `set_user_role()` records changes in `role_history` and prevents administrators from changing their own role. A database trigger records ticket edits in `ticket_history`. Clients cannot edit these histories.
- Database triggers select notification recipients. Users can read and mark their own notifications as read. Realtime events trigger a fresh query under the user’s permissions. Refreshing also reconciles records removed since the previous read.
- **Resolving or closing a ticket preserves it.** Permanently deleting an account also removes its tickets and replies and can remove associated ticket history. Administrators cannot delete themselves or an active administrator. An administrator must first change another administrator’s role before deleting that account. The deletion is recorded in `account_deletions`.

</details>

## Set up a company workspace

### 1. Prepare Supabase

Create a [Supabase project](https://supabase.com/). In **SQL Editor**, apply the following files in order, once each. For an existing installation, run only the outstanding migrations after checking each file’s prerequisites.

| Migration | Purpose |
| --- | --- |
| [`0001_init.sql`](supabase/migrations/0001_init.sql) | Tables, access policies, validation and history |
| [`0002_role_tiers.sql`](supabase/migrations/0002_role_tiers.sql) | Employee, IT support and administrator roles |
| [`0003_notifications.sql`](supabase/migrations/0003_notifications.sql) | Notifications and live delivery |
| [`0004_creator_priority.sql`](supabase/migrations/0004_creator_priority.sql) | Initial priority chosen by the requester |
| [`0005_live_sync.sql`](supabase/migrations/0005_live_sync.sql) | Live updates for tickets and comments |
| [`0006_account_deletion.sql`](supabase/migrations/0006_account_deletion.sql) | Account deletion and its audit record |
| [`0007_account_deletion_hardening.sql`](supabase/migrations/0007_account_deletion_hardening.sql) | Follow-up safeguards for installations using an earlier version of `0006` |

Enable **Confirm email** under **Authentication → Providers → Email**.

### 2. Configure and run the web client

```bash
git clone https://github.com/Mubalshammari/mini-helpdesk.git
cd mini-helpdesk
npm install
cp .env.example .env
```

In PowerShell, use `Copy-Item .env.example .env` for the last step. Edit your local `.env` using the [template](.env.example) and the values from your project’s API settings. Use the public anon key. Keep the `service_role` key out of client code and builds.

```dotenv
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-public-key
```

Start the app with `npm run dev`.

### 3. Set up the first administrator

Register a user and confirm the email address. Copy the user’s UUID from **Authentication → Users**, or look it up in **SQL Editor** using the account’s email address.

```sql
select id, email from auth.users where email = 'person@example.com';
```

Replace the placeholder below with that UUID. Run the update as the project owner in **SQL Editor**, then check the result.

```sql
update public.profiles set role = 'admin' where id = '<their-auth-user-uuid>';
select id, full_name, role from public.profiles where role = 'admin';
```

Sign in with this administrator account and use **Users** for subsequent role changes.

## Build and verify

| Command | Result |
| --- | --- |
| `npm run dev` | Web development server |
| `npm run dev:desktop` | Electron connected to the development server |
| `npm run lint` | ESLint checks |
| `npm run build:web` | Production web files in `dist/` |
| `npm run build:desktop` | Application icon, desktop build, Windows installer and portable executable |

**Netlify.** Import the GitHub repository and set both `VITE_` variables in the site environment. [`netlify.toml`](netlify.toml) runs `npm run build`, publishes `dist/` and routes browser requests to `index.html`.

**Windows.** On Windows x64, run `npm install` before building. The connected desktop build writes `Mini-Helpdesk-Setup-<version>.exe` and `Mini-Helpdesk-Portable-<version>.exe` to `release/`. The installer offers a per-user or all-users installation, a choice of folder, shortcuts and an uninstaller that preserves user data. The portable version runs without installation.

<details>
<summary>Desktop modes and implementation references</summary>

- The [Electron main process](electron/main.cjs) reads runtime environment variables. The default `APP_MODE=local` loads the bundled interface. For `APP_MODE=remote`, set `APP_REMOTE_URL` to the deployed application URL. Both modes need a connection to Supabase for company data.
- The [router](src/components/AppRouter.jsx) uses hash routes for bundled files and browser routes over HTTP. [Vite](vite.config.js) sets the asset base and production content policy. The desktop window uses context isolation, sandboxing and a [limited preload bridge](electron/preload.cjs). External links open in the system browser.
- Browse [pages](src/pages/), [components](src/components/), [shared state](src/context/), [data hooks](src/hooks/), [client utilities](src/lib/) and the [icon generator](scripts/generate-icon.mjs).

</details>

Before deployment, follow the [manual test checklist](TESTING.md). Verify access with separate accounts, confirm that two clients receive the same updates, and check notifications, reconnect behavior, responsive layouts and the Windows build. Use disposable test data for account deletion.

[MIT license](LICENSE)
