# Deployment Analysis Report
## Web-Based SaaS Advertisement Management System

**Prepared by:** Senior Engineer Analysis  
**Target Platforms:** Render (backend + database), Vercel (frontend)  
**Analysis date:** Based on codebase as-found

---

## Summary

This is a full-stack SaaS application with:
- **Backend:** Node.js 18+ / Express API (`backend/src/server.js` → `app.js`)
- **Frontend:** React 19 + Vite 8 SPA (`frontend/`)
- **Database:** PostgreSQL hosted on **Supabase** (already live: `zldifznsngefciqfxded.supabase.co`)
- **Storage:** Supabase Storage (same project, bucket: `advertisement-images`)
- **Payments:** Chapa (Ethiopian payment gateway)
- **Email:** SMTP via Gmail (configured) / Brevo mentioned in logs

**Critical finding:** `backend/src/db/index.js` and `backend/database/migrate.js` both have **hardcoded Supabase pooler credentials** (host, user, password) instead of reading from `DATABASE_URL`. This means the database connection ignores the `DATABASE_URL` env var at runtime. You must fix this before deploying to Render, or the Render PostgreSQL service will never be used. See the fix recommendation in Section 5.

---

## Section 1 — Backend Analysis

### 1.1 Entry Point and Start Command

| Item | Value |
|------|-------|
| Entry point | `backend/src/server.js` |
| App factory | `backend/src/app.js` |
| Start command | `node src/server.js` |
| Dev command | `node --watch src/server.js` |
| Build command | None (no transpilation; plain ES modules) |
| Node.js requirement | `>=18` (from `package.json` `engines` field) |
| Module system | ESM (`"type": "module"`) |

### 1.2 All Environment Variables

Source: `backend/.env.example` + `backend/src/config/index.js` (the single place all `process.env` reads happen).

#### Server

| Variable | Default | Required in Prod | Description |
|----------|---------|:----------------:|-------------|
| `PORT` | `3000` | No | HTTP listening port. Render sets this automatically — do NOT hardcode. |
| `NODE_ENV` | `development` | Yes | Set to `production` on Render. |

#### Database

| Variable | Default | Required in Prod | Description |
|----------|---------|:----------------:|-------------|
| `DATABASE_URL` | — | **Yes** | Full PostgreSQL connection URL. On Render, this is provided automatically when you link a Render DB. Format: `postgresql://user:password@host:5432/dbname` |
| `DB_HOST` | `localhost` | If no DATABASE_URL | Individual DB host. |
| `DB_PORT` | `5432` | If no DATABASE_URL | Individual DB port. |
| `DB_NAME` | `local_discovery` | If no DATABASE_URL | Individual DB name. |
| `DB_USER` | `postgres` | If no DATABASE_URL | Individual DB user. |
| `DB_PASSWORD` | — | If no DATABASE_URL | Individual DB password. |

> **Note:** Since the project currently uses Supabase as its database, you have two options for Render deployment: (a) continue using Supabase and set `DATABASE_URL` to your Supabase pooler URL, or (b) create a Render PostgreSQL database and update `DATABASE_URL` to the Render-provided URL. Option (a) requires the fewest code changes.

#### JWT / Auth

| Variable | Default | Required in Prod | Description |
|----------|---------|:----------------:|-------------|
| `JWT_SECRET` | `change-me-in-development` | **Yes** (throws at startup if missing) | Min 64 random hex chars. Generate: `openssl rand -hex 64` |
| `JWT_EXPIRES_IN` | `7d` | No | Access token TTL. |
| `REFRESH_TOKEN_EXPIRES_IN` | `7d` | No | Refresh token TTL. |

#### CORS

| Variable | Default | Required in Prod | Description |
|----------|---------|:----------------:|-------------|
| `CORS_ORIGINS` | `http://localhost:3000,...` | **Yes** | Comma-separated list of allowed origins. In production, set to your Vercel frontend URL e.g. `https://your-app.vercel.app`. Wrong value = every browser request blocked. |

#### Email / SMTP

| Variable | Default | Required in Prod | Description |
|----------|---------|:----------------:|-------------|
| `SMTP_HOST` | `smtp.gmail.com` | Yes (for email features) | SMTP server host. |
| `SMTP_PORT` | `587` | Yes | SMTP port (587 = STARTTLS). |
| `SMTP_SECURE` | `false` | No | Set `true` for port 465. |
| `SMTP_USER` | — | Yes | Gmail address or Brevo login. |
| `SMTP_PASSWORD` | — | Yes | Gmail App Password (not your account password) or Brevo SMTP password. |
| `EMAIL_FROM` | `noreply@localdiscovery.com` | No | "From" address in sent emails. |
| `EMAIL_VERIFICATION_EXPIRES_IN` | `24h` | No | How long email verification tokens last. |
| `PASSWORD_RESET_EXPIRES_IN` | `1h` | No | How long password reset tokens last. |
| `FRONTEND_URL` | `http://localhost:5173` | **Yes** | Base URL prepended to verification and reset email links. Must be your live Vercel URL e.g. `https://your-app.vercel.app`. |

#### Chapa (Ethiopian Payment Gateway)

| Variable | Default | Required in Prod | Description |
|----------|---------|:----------------:|-------------|
| `CHAPA_SECRET_KEY` | — | **Yes** (throws at startup) | Your Chapa secret key. Sandbox: `CHASECK_test_...` / Live: `CHASECK_live_...` |
| `CHAPA_WEBHOOK_SECRET` | — | **Yes** (throws at startup) | The webhook signing secret you configured in the Chapa dashboard. |

> **Warning:** Both Chapa variables are marked `requiredInProd = true` in `config/index.js`. The server will **refuse to start** in production if either is missing. You must set them even if you're not processing live payments yet (use sandbox credentials).

#### Supabase Storage

| Variable | Default | Required in Prod | Description |
|----------|---------|:----------------:|-------------|
| `SUPABASE_URL` | — | Yes (for image uploads) | Your Supabase project URL: `https://YOUR_PROJECT_ID.supabase.co` |
| `SUPABASE_SERVICE_ROLE_KEY` | — | Yes (for image uploads) | Service role key from Supabase Dashboard → Settings → API. **Never expose to frontend.** |
| `SUPABASE_STORAGE_BUCKET` | `advertisement-images` | No | Storage bucket name. Must be created manually in Supabase Dashboard. |

### 1.3 Database Connection Details

- **Library:** `pg` (node-postgres) v8.23.0
- **Pattern:** Connection pool (`pg.Pool`) with max 10 connections
- **SSL:** Enabled (`{ rejectUnauthorized: false }`) when using Supabase pooler
- **Current setup:** The project already has a live Supabase PostgreSQL database at `aws-0-us-west-1.pooler.supabase.com` (project ID: `zldifznsngefciqfxded`)

### 1.4 Critical Code Issue — Hardcoded Credentials

**File:** `backend/src/db/index.js` (lines 22–28)  
**File:** `backend/database/migrate.js` (lines 33–38)

Both files ignore `DATABASE_URL` at the connection level and use **hardcoded** Supabase credentials:

```js
// db/index.js — THIS IS HARDCODED, NOT FROM ENV
const poolOptions = config.db.url
  ? {
      host:     'aws-0-us-west-1.pooler.supabase.com',  // ← hardcoded
      port:     5432,
      database: 'postgres',
      user:     'postgres.zldifznsngefciqfxded',         // ← hardcoded
      password: 'interProject1881!',                     // ← hardcoded in source
      ssl: { rejectUnauthorized: false },
    }
  : { ...config.db }  // individual fields only used when DATABASE_URL is absent
```

**What this means for Render deployment:**
- If you create a Render PostgreSQL database and set `DATABASE_URL`, the backend will still connect to the **hardcoded Supabase instance**, not your Render DB.
- This is also a **security risk** — the password is committed to source control.

**Recommended fix (do not implement until you decide which DB to use):**

```js
// db/index.js — corrected version
const poolOptions = config.db.url
  ? { connectionString: config.db.url, ssl: { rejectUnauthorized: false } }
  : {
      host: config.db.host,
      port: config.db.port,
      database: config.db.name,
      user: config.db.user,
      password: config.db.password,
    }
```

Apply the same fix to `database/migrate.js`.

---

## Section 2 — Frontend Analysis

### 2.1 Framework and Build

| Item | Value |
|------|-------|
| Framework | React 19 + Vite 8 (SPA — Single Page Application) |
| Build command | `npm run build` (runs `vite build`) |
| Output directory | `dist/` |
| Dev port | `5173` |
| Router | React Router DOM v7 (client-side routing) |

### 2.2 Environment Variables

Only **one** env variable is used in frontend source code (found in `src/services/apiClient.js`):

| Variable | Default Fallback | Description |
|----------|-----------------|-------------|
| `VITE_API_BASE_URL` | `/api` | The backend API base URL. In production on Vercel, set to your Render backend URL: `https://your-backend.onrender.com/api` |

All `VITE_` prefixed variables are embedded into the built JS bundle at build time by Vite. They are **not secret** and will be visible in browser source.

### 2.3 SPA Routing Requirement

React Router is used for client-side routing. Vercel handles SPAs correctly by default, but you should add a `vercel.json` to ensure all routes redirect to `index.html`:

```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

Without this, direct navigation to `/dashboard` or `/profile/slug` will return a 404 on Vercel.

### 2.4 API Proxy (Dev Only)

`vite.config.js` has a dev proxy (`/api` → `http://localhost:3000`). This is **development-only** and does nothing in the production build. In production, `VITE_API_BASE_URL` must be set to the full backend URL.

---

## Section 3 — Database Analysis

### 3.1 Database Type

**PostgreSQL** — confirmed by:
- `pg` npm package dependency
- All migrations use PostgreSQL-specific syntax (`TIMESTAMPTZ`, `gen_random_uuid()`, `DO $$ BEGIN ... END $$`)
- `gen_random_uuid()` is built-in PostgreSQL 13+ — no `uuid-ossp` extension needed
- No PostGIS or other extensions found in any migration file

### 3.2 Migration System

- **Runner:** Custom Node.js script (`backend/database/migrate.js`)
- **Tracking table:** `schema_migrations` (auto-created on first run)
- **Run command:** `node database/migrate.js` (from `backend/` directory)
- **Idempotent:** Yes — already-applied migrations are skipped
- **Transactions:** Each migration runs in a BEGIN/COMMIT transaction; fails fast with ROLLBACK on error

### 3.3 All Tables (37 migrations)

| Migration | Table(s) Created |
|-----------|-----------------|
| 001 | `users` (id, email, phone, password_hash, role, status) |
| 002 | `categories` |
| 003 | `locations` |
| 004 | `profiles` |
| 005 | `services` |
| 006 | `profile_services` |
| 007 | `business_hours` |
| 008 | `social_links` |
| 009 | `profile_images` |
| 010 | Adds email verification fields to `users` |
| 011 | `email_verification_tokens` |
| 012 | `password_reset_tokens` |
| 013 | `refresh_tokens` |
| 014 | `advertisements` |
| 015 | `advertisement_images` |
| 016 | `subscription_plans` (seeded with FREE/BASIC/PRO/BUSINESS plans) |
| 017 | `user_subscriptions` |
| 018 | `payment_records` |
| 019 | `payment_events` |
| 020 | Adds free subscription trigger |
| 021 | Extends `profiles` |
| 022 | Extends `subscription_plans` |
| 023 | `profile_products` |
| 024 | `product_images` |
| 025 | `profile_services_offered` |
| 026 | `service_images` |
| 027 | `portfolio_items` |
| 028 | `portfolio_images` |
| 029 | `profile_achievements` |
| 030 | `achievement_images` |
| 031 | `profile_posts` |
| 032 | `post_images` |
| 033 | `profile_reviews` |
| 034 | `profile_review_replies`, `notifications` |
| 035 | Alters `subscription_plans` (adds columns) |
| 036 | Extends `profiles` with verification fields |
| 037 | `verification_documents` |

---

## Section 4 — Step-by-Step Deployment Guide

---

### DECISION POINT: Which database to use on Render?

You have two options:

**Option A — Keep using your existing Supabase database (recommended for now)**
- No data migration needed
- The hardcoded credentials in `db/index.js` and `migrate.js` will actually work as-is
- You don't need to create a Render PostgreSQL service
- You just need to fix the `DATABASE_URL` check behavior or leave the hardcoded path alone

**Option B — Create a new Render PostgreSQL database**
- Requires fixing `db/index.js` and `migrate.js` to actually use `DATABASE_URL`
- Requires running all 37 migrations against the new database
- Clean start — no Supabase dependency for the DB

**This guide covers both options. Choose one before proceeding.**

---

### Step 1 — Prepare the Code (Before Deploying)

**1a. Add `vercel.json` to the frontend root** (for SPA routing):

Create `frontend/vercel.json`:
```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

**1b. If using Option B (Render PostgreSQL), fix `db/index.js`:**

Replace the hardcoded block in `backend/src/db/index.js` with:
```js
const poolOptions = config.db.url
  ? { connectionString: config.db.url, ssl: { rejectUnauthorized: false } }
  : {
      host: config.db.host,
      port: config.db.port,
      database: config.db.name,
      user: config.db.user,
      password: config.db.password,
    }
```

Apply the same fix to `backend/database/migrate.js` (lines 32–39).

**1c. Commit and push these changes to your git repository.**

---

### Step 2 — Deploy PostgreSQL Database on Render

> Skip this step if using Option A (Supabase).

1. Go to [https://render.com](https://render.com) and sign in.
2. Click **New +** → **PostgreSQL**.
3. Configure:
   - **Name:** `gebetapro-db` (or any name)
   - **Database:** `gebetapro`
   - **User:** `gebetapro_user`
   - **Region:** Choose one closest to your users (e.g., Frankfurt for Ethiopia → EU West)
   - **Plan:** Free (or Starter for production)
4. Click **Create Database**.
5. Once created, go to the database page and copy the **Internal Database URL** (looks like `postgresql://user:password@dpg-xxx.internal:5432/dbname`).
   - Use the **Internal URL** for backend connections (same Render network — free, fast)
   - The **External URL** is for connecting from your local machine

---

### Step 3 — Deploy Backend on Render (Web Service)

1. Go to [https://render.com](https://render.com).
2. Click **New +** → **Web Service**.
3. Connect your GitHub/GitLab repository.
4. Configure the service:

   | Setting | Value |
   |---------|-------|
   | **Name** | `gebetapro-backend` |
   | **Root Directory** | `backend` |
   | **Environment** | `Node` |
   | **Branch** | `main` (or your production branch) |
   | **Build Command** | `npm install` |
   | **Start Command** | `node src/server.js` |
   | **Plan** | Free (or Starter for always-on) |

5. In the **Environment Variables** section, add all variables from the table below.

6. Click **Create Web Service**.

#### Environment Variables for Render (Backend)

Set every one of these in Render Dashboard → Your Service → Environment:

```
NODE_ENV=production
PORT=10000
```
> Note: Render automatically sets `PORT`. You can leave this out and the app will use Render's assigned port. The `config/index.js` reads `process.env.PORT` with default `3000` — Render overrides it.

```
DATABASE_URL=<your database URL>
```
- **Option A (Supabase):** `postgresql://postgres.zldifznsngefciqfxded:YOUR_PASSWORD@aws-0-us-west-1.pooler.supabase.com:5432/postgres`
- **Option B (Render DB):** Copy the Internal Database URL from Step 2

```
JWT_SECRET=<generate with: openssl rand -hex 64>
JWT_EXPIRES_IN=7d
REFRESH_TOKEN_EXPIRES_IN=7d

CORS_ORIGINS=https://your-frontend.vercel.app

FRONTEND_URL=https://your-frontend.vercel.app

SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your-gmail@gmail.com
SMTP_PASSWORD=your-gmail-app-password
EMAIL_FROM=noreply@yourdomain.com

EMAIL_VERIFICATION_EXPIRES_IN=24h
PASSWORD_RESET_EXPIRES_IN=1h

CHAPA_SECRET_KEY=CHASECK_TEST-xxxx (or CHASECK_live_xxxx for production)
CHAPA_WEBHOOK_SECRET=your-webhook-secret-string

SUPABASE_URL=https://zldifznsngefciqfxded.supabase.co
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciO... (your service role key from Supabase dashboard)
SUPABASE_STORAGE_BUCKET=advertisement-images
```

> **Security:** Generate a strong `JWT_SECRET` with `openssl rand -hex 64`. Never reuse your development secret.

> **Gmail App Password:** Gmail blocks plain password auth. Go to Google Account → Security → App Passwords, generate one for "Mail". Use that 16-character password as `SMTP_PASSWORD`.

---

### Step 4 — Run Database Migrations

After the backend service is deployed and healthy:

**Option A (Supabase — migrations may already be applied):**
1. Check if your Supabase DB already has the `schema_migrations` table with all 37 entries.
2. If you've been running locally against Supabase, migrations are likely already applied.
3. To verify: connect to Supabase SQL Editor and run:
   ```sql
   SELECT filename FROM schema_migrations ORDER BY id;
   ```
4. If all 37 are present, skip migration re-run.
5. If not, run migrations from your local machine (see below).

**Option B (New Render DB) or if migrations are not applied:**

From your local machine in the `backend/` directory:
```bash
# Set the DATABASE_URL to the Render External Database URL temporarily
export DATABASE_URL="postgresql://user:password@dpg-xxx.oregon-postgres.render.com:5432/dbname"
node database/migrate.js
```

Or use Render's **Shell** tab on the Web Service to run:
```bash
node database/migrate.js
```

---

### Step 5 — Configure Chapa Webhook

After your Render backend is live:

1. Go to [https://dashboard.chapa.co](https://dashboard.chapa.co) → Developer → Webhooks.
2. Add a new webhook endpoint:
   ```
   https://gebetapro-backend.onrender.com/api/subscriptions/webhook
   ```
3. Set the **Webhook Secret** to the same value you put in `CHAPA_WEBHOOK_SECRET` on Render.
4. Save.

---

### Step 6 — Deploy Frontend on Vercel

1. Go to [https://vercel.com](https://vercel.com) and sign in.
2. Click **Add New Project** → Import your Git repository.
3. Configure the project:

   | Setting | Value |
   |---------|-------|
   | **Framework Preset** | Vite |
   | **Root Directory** | `frontend` |
   | **Build Command** | `npm run build` |
   | **Output Directory** | `dist` |
   | **Install Command** | `npm install` |

4. In **Environment Variables**, add:

#### Environment Variables for Vercel (Frontend)

```
VITE_API_BASE_URL=https://gebetapro-backend.onrender.com/api
```

> This is the only env var the frontend needs. Replace `gebetapro-backend` with your actual Render service name.

5. Click **Deploy**.

---

### Step 7 — Update CORS After Both Are Live

Once Vercel gives you the frontend URL (e.g., `https://gebetapro.vercel.app`):

1. Go to your Render backend service → Environment.
2. Update:
   ```
   CORS_ORIGINS=https://gebetapro.vercel.app
   FRONTEND_URL=https://gebetapro.vercel.app
   ```
3. Render will auto-redeploy with the new values.

---

### Step 8 — Create Admin User

After deployment and migrations are complete:

```bash
# From backend/ directory (or Render Shell)
node database/create_admin.js
```

Or connect directly to the DB and insert a user with `role = 'ADMIN'`.

---

### Step 9 — Verify Supabase Storage Bucket

In your Supabase Dashboard → Storage:

1. Confirm the bucket `advertisement-images` exists.
2. Confirm it is set to **Public** (so image URLs work without signed tokens).
3. Confirm a second bucket `verification-docs` exists (or create it) and is set to **Private** (verification documents should not be publicly accessible — signed URLs are generated server-side).

---

## Section 5 — Environment Variable Reference Summary

### Render (Backend Web Service) — Complete List

| Variable | Example Value | Notes |
|----------|--------------|-------|
| `NODE_ENV` | `production` | Required |
| `DATABASE_URL` | `postgresql://...` | Required |
| `JWT_SECRET` | 64-char hex string | Required — fails startup if missing |
| `JWT_EXPIRES_IN` | `7d` | Optional |
| `REFRESH_TOKEN_EXPIRES_IN` | `7d` | Optional |
| `CORS_ORIGINS` | `https://yourapp.vercel.app` | Required |
| `FRONTEND_URL` | `https://yourapp.vercel.app` | Required for email links |
| `SMTP_HOST` | `smtp.gmail.com` | Required for email |
| `SMTP_PORT` | `587` | Required for email |
| `SMTP_SECURE` | `false` | Optional |
| `SMTP_USER` | `you@gmail.com` | Required for email |
| `SMTP_PASSWORD` | `xxxx xxxx xxxx xxxx` | Required for email (App Password) |
| `EMAIL_FROM` | `noreply@yourdomain.com` | Optional |
| `EMAIL_VERIFICATION_EXPIRES_IN` | `24h` | Optional |
| `PASSWORD_RESET_EXPIRES_IN` | `1h` | Optional |
| `CHAPA_SECRET_KEY` | `CHASECK_TEST-...` | **Required** — fails startup if missing |
| `CHAPA_WEBHOOK_SECRET` | random string | **Required** — fails startup if missing |
| `SUPABASE_URL` | `https://xxx.supabase.co` | Required for image uploads |
| `SUPABASE_SERVICE_ROLE_KEY` | `eyJhbGci...` | Required for image uploads |
| `SUPABASE_STORAGE_BUCKET` | `advertisement-images` | Optional (has default) |

### Render (PostgreSQL Database) — Only if Option B

No env vars to set manually — Render auto-generates `DATABASE_URL` and shows it in the dashboard.

### Vercel (Frontend) — Complete List

| Variable | Example Value | Notes |
|----------|--------------|-------|
| `VITE_API_BASE_URL` | `https://yourbackend.onrender.com/api` | Required |

---

## Section 6 — Potential Issues and Recommendations

### Issue 1 — Hardcoded Database Credentials (CRITICAL)
**Files:** `backend/src/db/index.js`, `backend/database/migrate.js`  
**Problem:** Database password `interProject1881!` and project credentials are hardcoded in source code and committed to git. This is a security vulnerability and prevents `DATABASE_URL` from working properly when changed.  
**Fix:** See Section 1.4 above. Must fix before deploying to a different database.

### Issue 2 — Free Render Plan Spins Down
**Problem:** Render's free Web Service tier spins down after 15 minutes of inactivity. The first request after spin-down takes ~30 seconds.  
**Fix:** Either upgrade to a Starter plan ($7/month) for always-on, or set up a cron ping service (e.g., UptimeRobot free tier) to hit `https://yourbackend.onrender.com/api/health` every 10 minutes.

### Issue 3 — Missing vercel.json for SPA Routes
**Problem:** React Router client-side routes (`/dashboard`, `/profile/abc`) will return 404 when navigated to directly on Vercel.  
**Fix:** Create `frontend/vercel.json` with the rewrites rule from Step 1a.

### Issue 4 — Chapa in Production vs Sandbox
**Problem:** The `.env.example` has a sandbox key (`CHASECK_TEST-...`). Using this in production is fine for testing, but payments won't be real. For live payments, register at [chapa.co](https://chapa.co) and get a production key starting with `CHASECK_live_`.  
**Note:** The server startup will fail with a missing-variable error if `CHAPA_SECRET_KEY` is not set at all, even on a free-tier deployment that doesn't process payments.

### Issue 5 — SMTP Provider Choice
**Current config:** Gmail via App Password (smtp.gmail.com:587).  
**Problem:** Gmail App Passwords have sending limits (~500/day for free accounts). For a production SaaS, this will be insufficient.  
**Recommendation:** Switch to a transactional email service:
- [Brevo](https://brevo.com) — free tier: 300 emails/day (the server.js logs mention Brevo as the intended provider)
- [Resend](https://resend.com) — free tier: 3,000/month
- [SendGrid](https://sendgrid.com) — free tier: 100/day  

For Brevo, SMTP settings are: `smtp-relay.brevo.com:587`, use your Brevo account email + SMTP key.

### Issue 6 — Node.js Version on Render
**Requirement:** `>=18` (from `package.json`).  
**Render default:** Render uses Node 18 by default for new services. If you need a specific version (e.g., 20 or 22), add a `.nvmrc` file to `backend/`:
```
20
```
Or set the environment variable `NODE_VERSION=20` on Render.

### Issue 7 — Verification Documents Storage Bucket
**File:** `backend/database/migrations/037_create_verification_documents.sql`  
The migration comment says: *"The Supabase bucket for these documents should be set to PRIVATE."*  
You need to manually create a second Supabase Storage bucket named `verification-docs` and set it to **Private** before deploying.

---

## Section 7 — Quick Checklist

Before going live, confirm:

- [ ] `vercel.json` created in `frontend/` with SPA rewrite rule
- [ ] Hardcoded credentials removed from `db/index.js` and `migrate.js` (if switching databases)
- [ ] All 37 migrations applied to the production database
- [ ] Supabase Storage bucket `advertisement-images` is **Public**
- [ ] Supabase Storage bucket `verification-docs` is **Private** (create if not exists)
- [ ] `JWT_SECRET` is a fresh 64-char hex string (not the dev default)
- [ ] `CORS_ORIGINS` and `FRONTEND_URL` both point to the live Vercel URL
- [ ] `CHAPA_SECRET_KEY` and `CHAPA_WEBHOOK_SECRET` are set (sandbox keys are OK for testing)
- [ ] Chapa webhook URL configured in Chapa dashboard → Developer → Webhooks
- [ ] SMTP credentials tested (send a test registration email)
- [ ] `NODE_ENV=production` set on Render (enables startup validation for required vars)
- [ ] Admin user created via `create_admin.js` or direct DB insert

---

*End of report. All findings are based on direct code inspection of the repository.*
