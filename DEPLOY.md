# Dealo — Deploy Guide

Live site: https://dealo.yoursmarttoolkit.com/ — one Render web service
(Python/FastAPI + Uvicorn) behind Cloudflare. There is no Vercel deployment
of Dealo; Vercel hosts only the parent site yoursmarttoolkit.com.

## First deploy of the fixed code — do these in order

### 1. Back up the live data FIRST

The live database currently lives on the free service's ephemeral disk.
Download a copy before touching anything:

- Log in to the live admin panel, or: `GET https://dealo.yoursmarttoolkit.com/api/backup`
  with a valid admin token. Keep the downloaded file safe.

### 2. Set the admin password in Render

In the Render dashboard, open the `dealo` web service > Environment, and add:

| Variable | Value |
| --- | --- |
| `ADMIN_PASSWORD` | a strong password of your choice (secret — never put it in code or git) |
| `DATABASE_PATH` | `/var/data/dealo/dealo.db` (when using the persistent disk) |
| `ENABLE_DOCS` | `0` (keep API docs off in production) |
| `GEMINI_API_KEY` | your key, only if the AI features are used |

**This step is mandatory.** The old hardcoded fallback password has been
removed from the code. If `ADMIN_PASSWORD` is not set and no password is
stored in the database, **admin login stops working entirely** — that is
deliberate, so nobody can ever log in with a public default again.

> Note: the database copy baked into the current deploy may still hold
> the old stored password. `ADMIN_PASSWORD` takes precedence over the
> stored value, so setting it locks the old one out immediately — then
> step 5 (change password in the app) overwrites the stored value too.

### 3. Paid upgrade — only when the project starts earning

The site currently stays on the **free plan by choice**. When it starts
earning, upgrade in the Render dashboard:

- Change the service plan to **Starter ($7/month)** — the free plan sleeps
  after 15 minutes idle (a keep-alive ping every 10 minutes currently
  keeps it warm) and loses local files on restart.
- Add a **persistent disk, 1 GB ($0.25/month)**, mount path
  `/var/data/dealo`, and set `DATABASE_PATH=/var/data/dealo/dealo.db`.
  The app creates the database schema there on first start.
  (In `render.yaml` the disk block is commented out and marked
  "PAID-ONLY" — uncomment it when upgrading.)

## Free-tier data safety (read this while on the free plan)

**The risk:** on Render's free plan the database is a plain file on the
web service's own disk, and that disk is ephemeral — every restart,
spin-down or redeploy can reset it to the copy baked into the deploy
image. Anything entered on the live site since the last deploy (new
properties, leads, tenants, rent entries) can disappear without warning.

**Mitigation until the paid upgrade:**

1. **Download a backup after every working day.** Log in as admin and
   use `GET https://dealo.yoursmarttoolkit.com/api/backup` (admin token
   required) — save the file with the date in its name and keep it
   somewhere safe (your laptop / Google Drive). A wipe then costs at
   most one day of entries.
2. **Before every redeploy, download a backup first** (same endpoint),
   then restore it afterwards if the data is gone.
3. **Do not treat the live site as the only copy** of any important
   record — the backup file is the real copy until the persistent disk
   is attached.

### 4. Restore the data

After the first deploy with the disk attached, restore the backup from
step 1 (admin panel import, or copy the file to the disk as
`/var/data/dealo/dealo.db` via the Render Shell). Then verify on the live
site that the property count matches the backup.

### 5. Change the admin password in the app

Log in with the `ADMIN_PASSWORD` you set, then use
`/api/auth/change-password` to set the day-to-day admin password. Either
the env var or the stored password works; the env var wins if both exist.

## Local development

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
# Optional: ADMIN_PASSWORD=... ENABLE_DOCS=1 python main.py
python main.py                   # http://127.0.0.1:8000
```

- `ENABLE_DOCS=1` turns the API docs (`/docs`, `/redoc`, `/openapi.json`)
  back on for local debugging. They are off by default.
- `DATABASE_PATH` can point at a scratch copy for testing, e.g.
  `DATABASE_PATH=/tmp/dealo-test.db`.
- The admin cookie is `HttpOnly` + `Secure`, so over plain `http://`
  local dev the browser will not store it — use the `X-Admin-Token`
  header (returned by `/api/auth/login`) instead.

## Browser extension

`/api/extension/import` now requires an admin token. After the new code is
deployed, reload the extension from `dealo-extension/` in the browser, open
its popup, and paste the admin token (returned by `/api/auth/login`) into
the **Admin Token** field once. The token is stored in
`chrome.storage.local` and sent as the `X-Admin-Token` header. Tokens are
valid for 7 days — paste a fresh one when the old one expires.

## What changed (Dec 2026 audit fixes)

- `admin_pin` removed from `/api/demo-info`; hardcoded fallback password
  deleted — logins are refused when no password is configured.
- `/api/share/*` (customer, followup, rent-reminder, property) and
  `POST /api/extension/import` now require an admin token.
- Extension image downloads: host allowlist (portal image hosts + own
  domain), 5 MB cap, image content-type check.
- API docs disabled unless `ENABLE_DOCS=1`.
- Security headers (HSTS, nosniff, DENY framing, CSP, Referrer-Policy),
  CORS restricted to the live domain + localhost, admin cookie
  `HttpOnly` + `Secure` + `SameSite=lax`.
- Rate limits: login 5/minute/IP, public `/api/inquiry` and
  `/api/voice-command` 10/hour/IP (slowapi, in-memory).
- `requirements.txt` pinned; `dealo.db` untracked (`.gitignore` now
  excludes `*.db`, `.env`, `static/uploads/*`); MIT LICENSE added.
