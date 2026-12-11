# Eeman High School V2.0 | Phase 7 — Release candidate

**Status: source complete; live activation and acceptance testing required.** This archive retains Phases 1–6: public site, four role portals, school administration, examination and report-card workflows, announcements, calendar, attendance, timetable, manual finance, library, assignments, learning materials and CMS. No SmartPay, online payment integrations, or two-factor authentication are included. The original Phase 6 archive is unchanged.

## Start here (Windows / VS Code)

1. Extract the entire ZIP to a new folder. Open `eeman-v2-phase7` in VS Code. Install Node.js 22 if needed; check `node --version` in Terminal. Install the Live Server extension if you use it for local previews.
2. If you have already activated Phase 6, **back up** your existing Eeman Supabase project; create a separate staging project for tests. Open SQL Editor in the correct project. Run all of `database/13-phase7.sql` **once** after the previous six phases are installed. Then run `database/14-check-phase7.sql` (read-only). Review all outputs, especially policy definitions and any failed checks.
3. In `assets/config.js`, replace the two placeholders with the project's HTTPS URL and **publishable** key (starts `sb_publishable_`). Obtain them from your Supabase project's Connect / API Keys screen. Do not put a secret, legacy service-role key, database password or personal data in this repository. Never use the example configuration for real records.
4. Retain/deploy the `ehs-create-account` Supabase Edge Function. Set `EHS_ALLOWED_ORIGINS` to exact permitted origins, including the actual Live Server origin during testing; use only your actual production origin after release. See `database/PHASE-3-SETUP.md`. The function validates an Auth token and active-admin role internally; its legacy gateway JWT check is disabled only for that function. Do not disable internal authentication.
5. Open `index.html` with Live Server, choose Portals and use your existing school account. For a fresh project, follow the setup below. Run the live acceptance tests in `docs/LIVE-ACCEPTANCE.md` before using any real student data.
6. Build the public deploy folder: `node scripts/validate.mjs` then `node scripts/build.mjs`. Only `dist/` is for publication. **Never upload the whole source folder to a public host.**

## Fresh database installation (if you have never set up Supabase)

Create a dedicated Supabase project, preferably a separate staging project first. Disable public user signups and anonymous sign-ins in Auth. Open each file, copy its entire SQL into a separate SQL Editor query and run in this order. Do not run `01-schema.sql` on a project already containing the EHS tables. No synthetic student records are seeded by these scripts.

| Order | File | Purpose |
|---|---|---|
| 1 | `01-schema.sql` | Initial schema and six classes |
| 2 | `02-first-admin.sql` | Create a first Auth user in the dashboard first, then edit the placeholder email and run this script |
| 3 | `05-phase3.sql` | Administration and account provisioning |
| 4 | `07-phase4.sql` | Academic management |
| 5 | `09-phase5.sql` | Portal communication and profiles |
| 6 | `11-phase6.sql` | Advanced modules |
| 7 | `13-phase7.sql` | Final security hardening and indexes |
| 8 | `14-check-phase7.sql` | Read-only release checks |

Files `03-account-template.sql` and even-numbered check scripts from earlier phases are optional templates/checks; they are not part of the migration sequence. Earlier detailed setup guides are in `database/PHASE-2-SETUP.md` through `PHASE-6-SETUP.md`. For a partially installed project, first identify which migrations have been applied; never blindly repeat them. A project owner must resolve any SQL errors before continuing.

Create your first administrator through Auth → Users (verified school email, strong unique password), then assign the school profile using the edited `02-first-admin.sql`. Do not register admins through the public website. The admin creates teacher, student and parent accounts through the portal and server-side account function. Verify email ownership before account creation; deliver initial passwords privately. Users can change passwords in Profile. First-login password change is not enforced. Password recovery is handled by the trusted project owner; there is no public reset form.

## Deploy to GitHub and Netlify

Follow **[DEPLOYMENT.md](docs/DEPLOYMENT.md)** for GitHub upload, automatic Netlify deployment, public environment variables, domain/HTTPS setup and rollback. The included `netlify.toml`, `_headers`, build script and GitHub validation workflow are ready to use. The website is plain HTML/CSS/JS and does not need npm install. Supabase is hosted separately. Do not place a database dump or real data in GitHub, including a private repository.

## Release documentation

- [SECURITY-AUDIT.md](docs/SECURITY-AUDIT.md): actual source changes, residual risks, and test scope.
- [LIVE-ACCEPTANCE.md](docs/LIVE-ACCEPTANCE.md): end-to-end verification with fictional accounts, access denial tests and launch gates.
- [BACKUP-RECOVERY.md](docs/BACKUP-RECOVERY.md): backups, restoration rehearsals and rollback.
- [OPERATIONS.md](docs/OPERATIONS.md): practical school workflow and troubleshooting.
- `database/14-check-phase7.sql`: read-only verification of all 25 tables, grants, provisioning RPC, policy definitions and selected data integrity rules.

## Local tests

From the project root:

```sh
node scripts/validate.mjs
node scripts/build.mjs
```

Optional offline browser tests: install Python 3, `python -m pip install playwright`, then `python -m playwright install chromium`. Existing tests default to `/usr/bin/chromium` (Linux); on Windows set the `CHROMIUM` environment variable to the full path of your installed Chrome/Chromium executable, or use the bundled Playwright executable via the updated default in these test scripts. Run each `tests/*smoke.py` file. These tests use synthetic adapters and do not enforce PostgreSQL RLS. No live school project was selected or altered. Live authorization, concurrency, migration execution, account function deployment, performance under school-sized loads and actual Netlify deployment remain acceptance requirements.

## Email-code login upgrade
This package includes a passwordless email-code portal. Follow [docs/EMAIL-CODE-SETUP.md](docs/EMAIL-CODE-SETUP.md) after the original Phase 7 setup. The earlier password-login instructions and tests describe the previous release; the new email-code guide takes precedence for authentication and account creation.
