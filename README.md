# Sixora Technologies

Static HTML, CSS, and vanilla JavaScript website with a Supabase-backed customer and founder platform. Netlify publishes the static site; Supabase provides authentication, database, storage, realtime, and the portfolio Edge Function.

## Technology and runtime

- Node.js 20 or later and npm are required for setup, local development, syntax checks, and builds.
- No Java runtime or frontend framework is required.
- There are no npm package dependencies. The Supabase JavaScript SDK v2.49.1 is loaded from jsDelivr by the browser.
- Supabase Edge Functions use Deno on Supabase. Deno and the Supabase CLI are only needed for local Edge Function or database development.

## First-time setup

1. Install Git and Node.js 20+ (use a currently supported Node.js LTS release).
2. Clone the repository:

   ```sh
   git clone <repository-url>
   cd <repository-directory>
   ```

3. Install from the committed npm lockfile:

   ```sh
   npm ci
   ```

4. Create local configuration. This command creates `.env` from `.env.example` only when `.env` does not already exist:

   ```sh
   npm run setup
   ```

5. Edit `.env` and set `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` for an authorized development or staging Supabase project. These are public browser values, not secrets. Never use a service-role key or secret key here.
6. Start the local HTTP server:

   ```sh
   npm run dev
   ```

7. Open the URL printed by the server (default `http://127.0.0.1:4173`).

The development server requires both public Supabase variables. It serves the browser config from memory and does not write those values into tracked source files. Do not open the site using `file://`; browser storage, origin rules, root-relative paths, and API requests require HTTP.

## Daily development and team workflow

Start work from an up-to-date `main` branch, then create a feature branch:

```sh
git switch main
git pull --ff-only
git switch -c feature/short-description
npm run dev
```

Before committing:

```sh
npm run check
npm test
npm run check:routes
npm run build
git status
git add <reviewed-files>
git commit -m "Describe the change"
git push -u origin feature/short-description
```

Open a pull request for review. To bring later `main` updates into the feature branch:

```sh
git fetch origin
git rebase origin/main
```

Do not commit `.env`, credentials, generated `dist/` output, database exports, or customer data. Review staged files before every commit.

## Commands

| Command | Purpose |
|---|---|
| `npm ci` | Install using `package-lock.json` (there are currently no third-party npm packages). |
| `npm run setup` | Create `.env` without replacing an existing file. |
| `npm run dev` | Serve the site over local HTTP using `.env` Supabase configuration. |
| `npm run check` | Check application and setup-script JavaScript syntax. |
| `npm test` | Run dependency-free Node.js tests for configuration, setup-file preservation, and route checking. |
| `npm run check:routes` | Check local HTML asset references and, when present, built output references including path case. |
| `npm run build` | Create `dist/` for Netlify and validate its local HTML asset references. |

`npm run build` uses `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` from the process environment or `.env` when provided. If neither is configured, it preserves the existing checked-in public Supabase configuration for compatibility. If one variable is supplied without the other, the build fails instead of producing a partially configured site.

## Environment and secret handling

`.env.example` contains placeholders only. The frontend variables are:

| Variable | Use | Safe to publish? |
|---|---|---|
| `SUPABASE_URL` | Supabase project endpoint | Yes |
| `SUPABASE_PUBLISHABLE_KEY` | Browser Supabase client key | Yes; database access must still be protected by RLS |

Set these variables in the protected Netlify site environment when using a different or dedicated deployment project. Values injected into a static build become browser-visible; only publishable configuration belongs there.

Server-side secrets must stay out of `.env` used for frontend builds, source files, and Netlify-published output. In particular:

- `SIXORA_GITHUB_TOKEN` belongs only in Supabase Edge Function secrets.
- SMTP passwords, database passwords, Supabase service-role/secret keys, and private API keys must never be exposed to the browser or committed.
- Never share `.env` contents in issues, pull requests, screenshots, or logs.

`.gitignore` excludes local environment files and common private-key/database-export formats. This does not remove secrets already committed to Git history; rotate any credential that may have been exposed.

## Project structure

- `index.html`, `styles.css`, `script.js` — public website
- `data/portfolio.json`, `team/` — public portfolio content and profiles
- `customer/` — customer authentication and portal
- `founder/` — founder workspace
- `supabase/migrations/` — database schema and policy changes
- `supabase/functions/` — Supabase Edge Functions
- `scripts/` — local setup, development server, build, and route checks
- `netlify.toml` — Netlify build and response security headers

The public `admin.html` contains shortcuts; it is not the protected founder administration system. Founder authorization is enforced through Supabase membership checks and database policies.

## Supabase and authentication setup

The customer and founder features need a configured Supabase project with the required migrations, Auth settings, storage buckets, policies, and Edge Function secrets. Follow:

- [Supabase setup](docs/SUPABASE_SETUP.md)
- [Authentication setup](docs/AUTHENTICATION_SETUP.md)
- [Database architecture](docs/DATABASE_ARCHITECTURE.md)
- [Founder onboarding](docs/FOUNDER_ONBOARDING.md)

For signup/recovery OTP flows, configure the email templates, OTP length, Site URL, redirect allowlist, and verified SMTP sender as described in the authentication guide. Add the exact localhost origin printed by `npm run dev` to the authorized development redirect URLs when required. SMTP configuration and delivery must be tested in the Supabase/provider dashboards.

Do not apply migrations to a shared or production database until the migration history has been compared with the remote project. Never run `db reset` against production.

## Netlify production build

Netlify is configured in `netlify.toml` to run `npm run build` and publish `dist/`. The build copies the static site and checks local HTML references. The Supabase Edge Function source is not published as part of the static site.

Configure `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` in Netlify for the intended deployment environment. They are public values in the generated site; do not put server secrets in build variables that can be copied into static output. Keep the Supabase Auth Site URL and redirect allowlist aligned with the actual deployment domain. If the configured Supabase project changes, update the `connect-src` Supabase origins in `netlify.toml` to match; otherwise the production Content Security Policy will block requests to the new project.

The app and deploy have not been verified from a clean clone in this workspace. Before release, run the commands above and test signup, OTP delivery, login/recovery, customer data isolation, founder authorization, file uploads, and production routes with approved test accounts.
