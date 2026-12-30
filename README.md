# KHATMA · ختمة

A complete Quran khatma platform: plan a personal khatma with automatic daily portions, read the full Mushaf (114 surahs, 30 ajza', 604 pages), and organise group khatmas with live updates, invitations and conflict-free portion assignment.

Free, no ads, Arabic (RTL) / English / French, light & dark appearance and four complete colour themes — Emerald, Sapphire, Plum and Terracotta — each re-theming the whole interface (backgrounds, cards, borders, accents, hero panels, patterns and dark mode), responsive from mobile to desktop.

---

## Feature overview

| Area | What is included |
| --- | --- |
| **Personal khatma** | 30/60-day or custom duration, daily-page division, automatic start page per day, one-tap “Mark as read”, undo, resume from the exact page |
| **Group khatma** | Public or private, Juz / Hizb / Surah division, invite link + 8-character code, claim / release / owner assignment (the claimant’s name is written on the claimed portion), announcements, activity feed |
| **Delete khatmas** | Owners can delete a khatma from its detail page or straight from the My Khatmas list card (with confirmation); the khatma, portions, members and announcements are removed and other members are notified |
| **Realtime** | Server-Sent Events (local mode) or Supabase Realtime (production mode) refresh the khatma, members, announcements, notifications and bell live across tabs and devices |
| **Mushaf reader** | Madinah-Mushaf-inspired page-by-page reading (604 pages, one full sheet at a time): ornate double gold frame with corner rosettes, paper grain, Surah cartouche and Basmala band, eight-point rosette ayah markers with Arabic-Indic numbers, running Juz/Hizb/Surah header and page medallion, light & dark reading modes. Uthmani script (Hafs ‘an ‘Asim) with exact verse order/diacritics, adjustable font size, swipe / arrow-key paging, copy verse, page bookmarks, verse bookmarks, favourite Surah, last-read position and autosaved page position. Surah view (114), Juz view (30) |
| **Quran audio player** | Global, verse-by-verse recitation player that keeps playing while you turn Mushaf pages or browse the app: 10 reciters (Mishary Rashid Alafasy, Abdul Rahman Al-Sudais, Saud Al-Shuraim, Maher Al-Muaiqly, Yasser Al-Dosari, Abdul Basit Abdus Samad, Mahmoud Khalil Al-Husary, Muhammad Siddiq Al-Minshawi, Hani Ar-Rifai, Nasser Al-Qatami) with geometric monogram medallions, 114-Surah selector, play/pause/resume/stop, previous/next verse, repeat verse or whole Surah, progress bar with seeking, 0.75×–2× speed, persistent mini player + expandable sheet, remembered reciter/speed/repeat and last ayah, auto-advance, loading/error state with retry, OS Media Session controls. Start from the hub banner, a Surah card, the Surah/Juz/Mushaf headers, or by tapping any verse on the Mushaf page (the reciting ayah glows) |
| **Search** | Instant search across all 6,236 verses and 114 surah names, result deep-links to the exact page and verse |
| **Tracking & stats** | Reading history grouped by day, total pages read, current & best streak, weekly chart, 15 achievements, dashboard with continue-reading card |
| **Notifications** | Member joined/left, portion claimed/completed, assignments, announcements, ownership transfer, khatma deleted, daily reading reminder (local time, configurable, optional browser notification) |
| **Account** | Email + password auth, **Continue with Google** (OAuth 2.0) and **Continue as guest**, profile name, avatar colour, language, appearance (light / dark / system), colour theme (Emerald, Sapphire, Plum, Terracotta — a full palette: page background, cards, borders, text, accents, hero panels, logo and dark mode), daily reminder, sign out. Appearance, colour theme and language are saved to the profile and applied before first paint |
| **Data integrity** | Quran text is never generated or paraphrased; all 6,236 ayahs, page numbers, Juz and Hizb boundaries come from the verified Hafs dataset bundled in `src/data/quran.json`. Recitation audio streams from verified, legitimate Quran audio libraries (EveryAyah primary, AlQuran Cloud CDN fallback) — no generated or guessed links, and no Quran text is stored in the audio layer |
| **Design** | Premium Islamic visual language: dark forest green, cream and gold palette, Islamic geometric patterns, Amiri / Amiri Quran / Cormorant Garamond typography, smooth transitions, full RTL (Arabic) / LTR (English, French), responsive mobile and desktop layouts |

---

## Quick start (local mode — no configuration)

Requirements: **Node.js 22.5+** (uses the built-in `node:sqlite`; tested on Node 26) and npm.

```bash
npm install
npm run build
npm start
# → http://localhost:8787
```

`npm start` runs `server/index.mjs` with `NODE_ENV=production`: it serves the production build from `dist/` and the local API/SSE backend on the same port. Data is stored in `server/data/khatma.db` (SQLite) and survives restarts. Set `PORT` to change the port and `KHATMA_DATA_DIR` to relocate the database.

For development with hot reload (API on `:8787`, Vite on `:5173` with `/api` proxied):

```bash
npm run dev
# → http://localhost:5173
```

### Stable public URL (recommended): Vercel + Supabase (free)

The srv.us link below depends on this PC being switched on. For a **permanent 24/7 URL** that does not depend on this machine, deploy the static frontend to **Vercel** and use a free **Supabase** project for accounts, database and realtime:

1. **Create the Supabase project** (free): [supabase.com/dashboard](https://supabase.com/dashboard) → *New project*. Choose a name, a database password and the region closest to your users (e.g. Frankfurt `eu-central-1`).
2. **Create the tables and functions**: open *SQL Editor* and run these files from `supabase/` in order (paste the whole file, click *Run*):
   1. `migrations/0001_schema.sql`
   2. `migrations/0002_rpc.sql`
   3. `migrations/0003_guest_google.sql`
   4. `migrations/0004_page_bookmarks.sql`
   (`seed.sql` is optional: the Quran divisions are already seeded by `0002_rpc.sql`.)
3. **Enable guest access**: *Authentication → Sign In / Providers → Anonymous sign-ins* → ON (the “Continue as guest” button uses it).
4. **Copy the public keys**: *Project Settings → API* → copy the **Project URL** and the **anon / publishable** key (never the `service_role` key).
5. **Deploy to Vercel** (free Hobby plan):
   - Push this folder to a GitHub repository (see `.gitignore` — `dist/`, `.env`, `node_modules` are excluded), then in Vercel: *Add New → Project* → import the repository (Vite is detected, `vercel.json` already sets the SPA fallback and security headers).
   - Add the environment variables for *Production* (and *Preview*): `VITE_SUPABASE_URL` = your Project URL, `VITE_SUPABASE_ANON_KEY` = your anon key. Then *Deploy*.
   - Or with the CLI: `npx vercel --prod` after `npx vercel env add VITE_SUPABASE_URL production` and `npx vercel env add VITE_SUPABASE_ANON_KEY production`.
6. **Allow your URL in Supabase Auth**: *Authentication → URL Configuration* → set **Site URL** to `https://<your-project>.vercel.app`, and add `https://<your-project>.vercel.app/**` to **Redirect URLs** (plus any preview URL you use).
   - Optional: *Authentication → Sign In / Providers → Email* → turn **Confirm email** off if you want instant sign-in without clicking an email link (Supabase's built-in mailer is rate-limited). With confirmation on, users must confirm their address first.
   - Optional Google sign-in: enable the Google provider in Supabase with your Google OAuth client ID/secret and add `https://<your-project>.vercel.app/dashboard` to the allowed redirect URLs.
7. **Updates**: every `git push` to the production branch triggers a new Vercel deployment and **the URL stays the same**. Environment variable changes require a redeploy (*Deployments → … → Redeploy*).

Check that the deployment is wired correctly with:

```bash
VITE_SUPABASE_URL=https://<ref>.supabase.co VITE_SUPABASE_ANON_KEY=<anon-key> node scripts/verify-supabase.mjs
```

It checks that the schema, RPCs, divisions seed and guest sign-in are reachable with the anon key. A `vercel.json` at the project root configures the SPA fallback (`/khatmas/...`, `/quran/...` deep links work on reload), long-term asset caching, the CSP (including Supabase, `everyayah.com` and `cdn.islamic.network`) and the other security headers.

> The app uses the Supabase backend automatically when `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` are present **at build time**; otherwise it falls back to the local Node/SQLite backend. Keep the local mode as a development and fallback option.

**Vercel build checklist (if a deployment fails):**

- The project is TypeScript + React (`.tsx`/`.ts` in `src/`). `tsconfig.json` includes `src` and `vite.config.ts`; `npm run build` runs `tsc --noEmit && vite build`.
- `TS18003: No inputs were found in config file .../tsconfig.json (include: ["src"])` means the files Vercel checked out did not contain the `src/` folder (an incomplete/partial GitHub upload, a different branch/repository, or a wrong **Root Directory**). Push the complete repository, and in Vercel set **Root Directory** to the repository root (leave it empty / `./`), **Framework Preset** = Vite, **Install Command** = `npm ci`, **Build Command** = `npm run build`, **Output Directory** = `dist`.
- `npm warn Unknown env config "cache-dir"` is not caused by this repository (there is no `.npmrc`); it is produced when an environment variable such as `NPM_CONFIG_CACHE_DIR` is set in the Vercel project. The valid npm variable is `NPM_CONFIG_CACHE` (no `_DIR`), or simply remove it — the warning is harmless.
- `npm warn install-scripts: esbuild@... has an install script not yet covered by allowScripts` is resolved in `package.json` via the `allowScripts` field (pinned to the esbuild version in `package-lock.json`). If esbuild is upgraded later, run `npm install-scripts approve esbuild` to re-approve it.

### Temporary local link via srv.us (legacy — depends on this PC)

This machine publishes the production build at a fixed public URL:

**https://pqjaw6shz6a4vfjjsd6wzinil4.srv.us**

`ops/keep-online.ps1` is a watchdog that keeps the production server and the `srv.us` SSH tunnel alive. The hostname is derived from the SSH key in `ops/srvus_key`, so it stays identical across tunnel reconnects and restarts. The watchdog serves the app on port `9347` (another app on this PC, `rigbuilder-api`, listens on `8787`); the public URL is unaffected. Start it with `ops/start-khatma.vbs` (no window) or `ops/start-khatma.cmd`. It also starts at Windows logon via the Startup folder and is re-checked every 5 minutes by the `KhatmaWatchdog` scheduled task (single instance via a named mutex). Logs: `%TEMP%\opencode\khatma-watchdog.log`, `khatma-server.log`, `khatma-tunnel.*.log`. This link works as long as this PC is on and connected to the internet; a link that outlives this PC requires deploying to a host (see *Production mode with Supabase*).

### Environment variables

Copy `.env.example` to `.env` only if you need to override defaults:

| Variable | Used by | Purpose |
| --- | --- | --- |
| `VITE_SUPABASE_URL` | Vite client | Supabase project URL. When set together with the anon key, the app switches to Supabase mode. |
| `VITE_SUPABASE_ANON_KEY` | Vite client | Supabase **anon / publishable** key. Never use the `service_role` key in the client. |
| `PORT` | Local server | Port for `server/index.mjs` (default `8787`). |
| `KHATMA_DATA_DIR` | Local server | Directory for `khatma.db` (default `server/data`). |
| `NODE_ENV` | Local server | `production` serves `dist/` + SPA fallback. |
| `GOOGLE_CLIENT_ID` | Local server | Google OAuth 2.0 Web client ID. Enables “Continue with Google” together with the secret. |
| `GOOGLE_CLIENT_SECRET` | Local server | Google OAuth 2.0 client secret (server-side only, never shipped to the browser). |
| `GOOGLE_REDIRECT_URI` | Local server | Optional authorized redirect URI override, e.g. `https://your-domain/api/auth/google/callback` (auto-derived from the request host otherwise). |
| `APP_URL` | Local server | Optional public origin (e.g. `https://your-domain`) used when redirecting back after Google OAuth, when the API runs behind a proxy. |

### Sign-in options: Google & guest

Both the Login and Register pages show **Continue with Google** and **Continue as guest** above the email/password form.

- **Guest access** works with zero configuration in local mode. It creates a real, session-backed account (no email or password) with a random avatar colour, the current interface language and the usual profile/preferences; the 30-day `HttpOnly` session cookie keeps the guest signed in on that device, and every feature (personal/group khatmas, reader, bookmarks, stats, reminders) works normally. Profile and menu show “Guest account” instead of a synthetic email. Guests are normal rows in `users` (`is_guest = 1`, synthetic `@guest.khatma.local` address that cannot be used to log in). In Supabase mode, guest access uses Supabase **Anonymous Sign-ins** — enable it under *Authentication → Sign In / Providers*.
- **Google sign-in** (local mode) is enabled by setting `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` — either in the process environment or in a `.env` file at the project root (read automatically by `server/index.mjs` on start, e.g. via `npm start`; the watchdog in `ops/` runs `npm start`, so restarting the server picks it up) — and restarting the server:
  1. In Google Cloud Console → *APIs & Services → Credentials*, create an **OAuth 2.0 Client ID** of type **Web application**.
  2. Add an authorized redirect URI: `http://localhost:8787/api/auth/google/callback` (and `https://<your-public-host>/api/auth/google/callback` for the hosted link). Behind a proxy or custom domain set `APP_URL` / `GOOGLE_REDIRECT_URI` (for the always-on link above: `APP_URL=https://pqjaw6shz6a4vfjjsd6wzinil4.srv.us` and `GOOGLE_REDIRECT_URI=https://pqjaw6shz6a4vfjjsd6wzinil4.srv.us/api/auth/google/callback`).
  3. Put the client ID and secret in the environment (never in Vite `VITE_*` variables).
  The server runs the authorization-code flow (`/api/auth/google` → Google consent → `/api/auth/google/callback`), validates a single-use `state` cookie, exchanges the code server-side, reads the Google profile, requires a verified email, then links the Google identity to an existing account with that verified email (or creates a new account with the language chosen on the sign-in page) and starts a normal session. Returning Google users reuse the same account. Until the two variables are set, `GET /api/auth/providers` reports `{ "google": false, "guest": true }` and clicking the Google button explains exactly what to configure instead of failing silently. On this PC, `ops\set-google-oauth.cmd` (or `ops\set-google-oauth.ps1 -ClientId … -ClientSecret …`) writes the four values to `.env`, restarts only the local server and verifies `/api/auth/providers` locally and on the public URL; the tunnel and public hostname are untouched.
- **Google sign-in** (Supabase mode) uses `supabase.auth.signInWithOAuth({ provider: 'google' })`: enable the Google provider in *Authentication → Providers* with your Google client ID/secret, add your site URL and `redirectTo` URLs in *Authentication → URL Configuration*, and apply migration `0003_guest_google.sql`.

---

## Production mode with Supabase

The client automatically uses Supabase when **both** `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` are present at build time; otherwise it uses the local backend at `/api`.

1. **Create a Supabase project** (PostgreSQL 15+).
2. **Apply the schema and RPCs**, in order, in the SQL editor (or with the Supabase CLI):
   - `supabase/migrations/0001_schema.sql` — tables, constraints, indexes, auth trigger (`auth.users` → `profiles`), Row Level Security policies on every table, realtime publication.
   - `supabase/migrations/0002_rpc.sql` — all security-definer RPCs (`create_khatma`, `join_khatma_by_code`, `join_public_khatma`, `leave_khatma`, `remove_member`, `transfer_ownership`, `claim_part`, `release_part`, `assign_part`, `complete_part`, `uncomplete_part`, `post_announcement`, `delete_announcement`, `delete_khatma`, `update_khatma`, `get_khatma_members`, `get_invite_preview`, `explore_khatmas`, `get_user_stats`, `ensure_daily_reminder`, …) and the seeded `quran_divisions` rows (30 Juz, 60 Hizb, 114 Surahs).
   - `supabase/migrations/0003_guest_google.sql` — `profiles.is_guest` for guest/anonymous sign-ins and an updated sign-up trigger (reads `is_guest` and `full_name` from Google/Guest metadata).
   - `supabase/migrations/0004_page_bookmarks.sql` — `bookmarks.kind` (`verse` / `surah` / `page`), backfill of existing Surah favourites, and per-kind partial unique indexes (ayah, Surah favourite, one page bookmark per Mushaf page).
   - `supabase/seed.sql` (optional, idempotent) — the same division seed alone, for `supabase db reset` / `psql`.
3. **Set the client environment** (e.g. `.env.production` or your host's build env):
   ```env
   VITE_SUPABASE_URL=https://<project-ref>.supabase.co
   VITE_SUPABASE_ANON_KEY=<anon-key>
   ```
4. **Build and deploy** the static `dist/` folder to any static host with SPA fallback to `index.html`. The local Node server is not needed in this mode.
5. **Auth settings**: add your production URL to *Authentication → URL Configuration*. If email confirmation is enabled, users must confirm their address before signing in. For **Continue with Google**, enable the Google provider under *Authentication → Providers* (paste your Google OAuth Web client ID and secret, and add your production `/dashboard` URL to the provider's allowed redirect URLs) and add `<your-app-origin>/dashboard` to *Redirect URLs*. For **Continue as guest**, enable *Anonymous Sign-ins* under *Authentication → Sign In / Providers*.

`supabase/seed.sql` and the seed block inside `0002_rpc.sql` are generated from the verified Quran dataset with `npm run seed:supabase`.

> **Upgrading an existing Supabase project** created before interface colour themes / guest access / page bookmarks were added: run
> `alter table public.profiles add column if not exists palette text not null default 'emerald' check (palette in ('emerald', 'sapphire', 'plum', 'terracotta'));`
> `alter table public.profiles add column if not exists is_guest boolean not null default false;`
> re-run `supabase/migrations/0003_guest_google.sql` (updates the sign-up trigger) and apply `supabase/migrations/0004_page_bookmarks.sql` (bookmark kinds + partial unique indexes; existing rows keep their meaning). The local SQLite backend adds `palette`, `is_guest`, `google_id` and the bookmark `kind` migration automatically on start-up, backfilling existing rows without touching accounts, progress or bookmarks.

### Security model

- The `service_role` key is never used or referenced by the client; only the anon key is shipped, and every table is protected by RLS.
- Profiles, reading progress, bookmarks, reading log, notifications and achievements are owner-only.
- Khatmas are visible to their members; public group khatmas are additionally listed in Explore and previewable by signed-in users. Private khatmas and invite details require membership (or the invite code for the join preview).
- All mutations go through RPCs that re-check ownership/membership/assignment rules server-side (no client-trusted role checks).
- Local mode additionally applies in-memory rate limiting on login/register/guest/OAuth and write endpoints; in Supabase mode, abuse protection comes from Supabase Auth rate limits and your project's settings.
- Google OAuth in local mode keeps the client secret server-side, validates a random `state` cookie, only accepts verified Google emails, and refuses to attach a different Google identity to an email that is already linked. Guest rows carry synthetic non-routable emails and no password hash, so they cannot be used for password login. Guest sessions are full accounts stored in the database (not shared demo accounts).

---

## Verification

All suites run offline against the code in this repository:

| Command | What it verifies | Result |
| --- | --- | --- |
| `npm run test:api` | Local backend HTTP API: auth, validation, rate limits, personal & group flows, assignment conflicts, invites, ownership transfer, cascade delete, SSE realtime, guest sessions, the unconfigured Google redirect for browsers vs JSON for API callers, and the full mocked Google OAuth flow (state, sign-up, reuse, linking, unverified email, open-redirect guard), plus verse/Surah/page bookmarks (kind defaults, page dedupe, validation) (spins up a real server on a free port with a temp DB) | 31 passed |
| `npm run test:sql` | Executes the real `0001_schema.sql`, `0002_rpc.sql`, `0003_guest_google.sql`, `0004_page_bookmarks.sql` and `seed.sql` in PGlite (embedded Postgres): seed idempotency, auth trigger incl. guest/Google metadata, RLS for every table, bookmark kinds/constraints, every RPC, personal & group flows, stats, achievements, daily reminder | 29 passed |
| `npm run test:e2e` | Playwright (Chromium) against the production build served by `server/index.mjs`: 3 concurrent browser contexts (owner + 2 members), registration/login, personal khatma, ornate Mushaf reader & autosave, page bookmarks (add, persist across reload, Pages tab, open, remove), Juz/Surah readers, search, verse/Surah bookmarks, history, group khatma with realtime across contexts, claimed-by names, Explore/join, announcements, editing, invite, notifications, profile (appearance, colour theme persisted across reload, language, reminder), Arabic RTL, mobile layouts incl. Arabic mobile audio bar/sheet, delete from the list, logout/auth guard, Google sign-in through a mock OAuth provider (account reuse), unconfigured Google click staying inline (no raw JSON page), guest access on mobile, landing in dark mode. The audio step intercepts EveryAyah/fallback MP3 URLs with deterministic WAV clips and verifies all 10 reciters, surah selection, play/pause, previous/next verse, reciter switching, seek, speed, repeat verse/Surah, auto-advance, error + retry, remembered prefs across reload, tap-a-verse-to-recite, ayah glow, and playback surviving client-side page/Surah navigation. Screenshots are written to `tests/screenshots/`. | 29 passed |
| `npm run build` | TypeScript type-check (`tsc --noEmit`) + Vite production build | passes |

The E2E script allocates its own port and temporary database, so it never touches `server/data`. Note that Playwright reports aborted in-flight requests caused by navigation completion and SSE stream teardown; these are expected and excluded from failure checks.

---

## Project structure

```
src/
  data/            quran.json (verified 6,236 ayahs + page/juz/hizb metadata), surah metadata,
                   reciters.ts (10 verified reciters + EveryAyah/fallback URL builders),
                   landing verses, French transliterations
  i18n/            ar.ts, en.ts, fr.ts + typed translator, RTL/LTR switching
  lib/             backend interface, local (fetch) + Supabase adapters, auth-aware helpers,
                   Quran helpers (page → surah/juz/hizb, khatma day calculation), formatters
  context/         AuthContext, ThemeContext, NotificationContext (SSE + polling fallback),
                   AudioContext (global recitation engine, persisted preferences)
  components/      layout (AppShell, AuthLayout, Controls, notifications bell, language menu)
                   audio/GlobalAudioPlayer (persistent mini player + expanded reciter sheet)
                   quran/AyahView (verse cards) + useBookmarks (verse/Surah/page kinds)
                   auth/AuthOptions (Continue with Google + Continue as guest)
                   ui (Basics, Modal, Toast, …)
  pages/           Landing, Login, Register, Join, Dashboard, Khatmas, CreateKhatma, KhatmaDetail,
                   Explore, QuranHub, PageReader, SurahReader, JuzReader, Search, Bookmarks,
                   History, Notifications, Profile, NotFound
server/
  index.mjs        entry: PORT, NODE_ENV, static serving of dist/
  app.mjs          local REST API, session auth (scrypt + HttpOnly cookie), guest sessions,
                   Google OAuth (auth-code + state cookie), SSE realtime, rate limiting, daily-reminder job
  db.mjs           node:sqlite schema + helpers (+ auto-migrations for palette/is_guest/google_id and bookmark kinds)
  quran-data.mjs   loads the bundled verified Quran dataset for the API
supabase/
  migrations/      0001_schema.sql, 0002_rpc.sql, 0003_guest_google.sql, 0004_page_bookmarks.sql
  seed.sql
scripts/
  fetch-quran.mjs          rebuilds src/data/quran.json from api.alquran.cloud (Hafs 'an 'Asim)
  build-surah-meta.mjs     builds surah metadata
  build-supabase-seed.mjs  regenerates supabase seed / injects division seed into 0002_rpc.sql
tests/
  api.test.mjs, sql.test.mjs, e2e.test.mjs
ops/
  keep-online.ps1         server + fixed-URL tunnel watchdog (single instance)
  srvus_key / srvus_key.pub  SSH key that fixes the public hostname — keep it
  start-khatma.vbs / .cmd hidden launcher
  set-google-oauth.ps1 / .cmd writes .env + restarts server to enable Google sign-in
ops/known_hosts           pinned SSH host key for srv.us
```

---

## Quran data & attribution

- Arabic text (Uthmani, Hafs ‘an ‘Asim), verse numbering, page numbers, Juz and Hizb boundaries come from the Tanzil dataset served by [api.alquran.cloud](https://alquran.cloud). The leading Basmala of surahs 2–114 (except 9) is stored separately and rendered as a surah header, exactly as in the Mushaf.
- The text is never paraphrased, generated or modified at runtime. Regenerate the dataset at any time with `npm run fetch:quran`.
- The local backend serves the same bundled dataset directly from `src/data/quran.json`; in Supabase mode the browser loads the identical dataset from the same bundle.
- **Recitation audio**: verse-by-verse Hafs murattal MP3s from [EveryAyah](https://everyayah.com) (`https://everyayah.com/data/{reciter_dir}/{SSS}{AAA}.mp3`) for all ten reciters, with the [AlQuran Cloud CDN](https://cdn.islamic.network/quran/audio) as a second source for the eight reciters published there (Yasser Al-Dosari and Nasser Al-Qatami are EveryAyah-only). Every primary directory was verified end-to-end (first and last ayah of all 114 Surahs × 10 reciters = 2,280 URLs, all valid MP3s). No reciter photographs are bundled because no portrait licence is granted; each reciter is represented by an original geometric monogram medallion. The app stores only reciter metadata and builds URLs at runtime — it never generates, rewrites or proxies audio. The server CSP allows media/connections to `everyayah.com` and `cdn.islamic.network`.

## Notes

- The Quran dataset is loaded as a separate chunk (~2.5 MB before gzip, ~590 KB gzipped) on first reader/search use; the rest of the app ships independently.
- The daily reminder materialises once the server clock (local mode: the Node server's time zone; Supabase mode: the database session time zone, UTC by default) passes the reminder time stored in the user's profile. Set `TZ` on the Node server, or the database time zone in Supabase, if your audience is concentrated in one time zone.
- Reading progress is autosaved per page/khatma context; local session cookies are `HttpOnly`, `SameSite=Lax`, and `Secure` when served over HTTPS.
- Audio preferences (`khatma.audio.reciter`, `khatma.audio.speed`, `khatma.audio.repeat`, `khatma.audio.last`) are stored in `localStorage`; playback itself uses a single in-memory `<audio>` element owned by the global `AudioProvider`, so it is intentionally not restored automatically after a full page reload. The Mushaf page sheet matches the selected light/dark reading mode (`.mushaf-page` / `.dark` styles in `src/index.css`).
