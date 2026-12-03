# Backup & Disaster Recovery Runbook

**System:** Training Management System (TMS)
**Database:** **Neon PostgreSQL (Free)** primary since Wave J cutover; production runs Mongo-less since Wave K activation (see `plans/260612-2042-postgresql-migration/cutover-checklist.md`)
**Hosting:** Render (API server), GitHub (source code + backup automation)
**Last reviewed:** 2026-07-09 (Wave K activation verified — `MONGO_URI` removed from Render)

> **Current-state note:** PostgreSQL/Neon is the live production database.
> `MONGO_URI` has been removed from Render and prod readiness verifies
> `backend=postgres`. Mongo/Atlas sections below are historical/legacy cleanup
> references only until Atlas is cancelled and retired code is deleted.

---

## 1. Overview

This runbook covers the backup strategy and disaster recovery procedures for the TMS application.

### What is backed up automatically

| Asset | Backup mechanism | Retention |
|---|---|---|
| **PostgreSQL data (post-cutover)** | Neon point-in-time history | **~6 hours** (Free tier) |
| **PostgreSQL data (post-cutover)** | Daily encrypted `pg_dump` → Actions artifact in the **private `ConCho2-backups` repo** (18:00 UTC, restore-verified on every run — see §3.A) | **30 days** |
| **PostgreSQL data (post-cutover)** | Monthly offline copy: owner downloads the 1st-of-month artifact to their machine (Time-Machine covered) | Owner-managed |
| MongoDB data (legacy only) | Atlas daily snapshots until owner cancels Atlas | 2 days (M0 limit) |
| Application source code | GitHub repository | Full history |

### What is NOT backed up automatically

| Asset | Risk | Mitigation |
|---|---|---|
| Environment variables (Render) | Lost if Render project is deleted or recreated | Screenshot / export manually — see Section 4 |
| Render service configuration (build command, start command, region) | Lost if service is deleted | Document manually — see Section 4 |
| Atlas / Neon connection string | Changes if cluster/project is replaced | Stored in Render env vars; re-enter after restore |
| **GitHub Actions secrets** (`NEON_PG_URL`, `BACKUP_PASSPHRASE`) | Not exportable; a lost `BACKUP_PASSPHRASE` makes every dump artifact **permanently unreadable** | `BACKUP_PASSPHRASE` MUST also live in the owner's password manager — see Section 4.4 |

---

## 2. RTO / RPO Targets

| Metric | Target | Rationale |
|---|---|---|
| **RPO** (Recovery Point Objective) | **≤6 h** if the incident is caught inside Neon's history window (Time Travel / branch restore); **≤24 h** otherwise (latest daily pg_dump artifact). Pre-cutover: 24 h (Atlas daily snapshot) | Two-tier: Neon Free keeps ~6 h of point-in-time history; our own daily dump covers everything older |
| **RTO** (Recovery Time Objective) | **4 hours** | Time to restore (Neon branch or pg_restore into a fresh branch), update env vars, redeploy, and verify |

These targets are appropriate for an internal training management system with non-critical uptime requirements.

---

## 3. What the database providers back up

### 3.A PostgreSQL — Neon Free + our pg_dump layer (primary from Wave J)

**Neon provides:** ~6 hours of point-in-time history on the Free tier. Within
that window you can restore via the Neon console (**Branches → Restore /
Time Travel**) without touching any dump. There are no scheduled snapshots
beyond it — which is exactly why the pg_dump layer exists.

**Our pg_dump layer** — the `pg-backup.yml` workflow in the **PRIVATE
`FinanceBullkk/ConCho2-backups` repo**. Never place dumps or employee source
data in this application repository, regardless of its current visibility;
PII artifacts, even encrypted, require an access-controlled backup location
(decided 2026-07-08, reinforced by the 2026-07-22 source-data incident):
- Daily at 18:00 UTC (01:00 ICT) — the cron block ships commented-out and is
  enabled at Wave-J step 8 (before secrets exist it would only spam red runs);
  on-demand any time via *Run workflow*.
- Checks out the public ConCho2 repo for `server/scripts/verify-pg-backup.js`,
  then `pg_dump --format=custom --no-owner --no-privileges` of the whole
  database (including `knex_migrations` — required for a working restore).
- Encrypted with AES-256 (`BACKUP_PASSPHRASE` secret) as defense-in-depth even
  inside the private repo; uploaded as an artifact, **30-day retention**
  (private-repo storage quota ~500MB fits 30×~10MB comfortably).
- A `counts.json` manifest (key-table row counts) is written at dump time.
- A second job restores the artifact into a throwaway `postgres:17` service
  and runs `verify-pg-backup.js --counts=counts.json` — every dump is
  restore-verified the moment it is taken. In `--counts` mode the 90-day
  "most recent `users` row" check only reports (a quiet DB is not a backup
  defect); run without `--counts` (monthly drill) it still fails. A red
  scheduled run emails the repo owner (GitHub default).
- Actions minutes: the job is ~3 min/day ≈ 90 min/month — well inside the
  2,000 free monthly minutes for private repos.

**Ops caveats:**
- GitHub disables cron workflows after **60 days of repo inactivity** — the
  monthly drill (Section 6) checks the workflow is still green.
- The pg_dump client major version must be ≥ the Neon server major (workflow
  pins `postgresql-client-17`; re-check at ETL dry-run via `SELECT version()`).
- Neon Free autosuspends after ~5 min idle. The cron-pinger keep-warm cadence
  must be **≤4 min** during work hours to actually prevent cold starts, and
  the ping target must execute a PG query (`/ready` gains a PG check at
  cutover — the current `/api/cron/health` GET does zero DB queries).

### 3.B MongoDB — Atlas M0 automatic snapshots (legacy until Atlas cancellation)

- Atlas M0 clusters receive **daily snapshots** taken automatically.
- Retention is **2 days** (the two most recent daily snapshots are kept).
- Snapshots are managed by Atlas and cannot be triggered manually on M0.

Accessing snapshots in the Atlas UI:

1. Log in at [https://cloud.mongodb.com](https://cloud.mongodb.com).
2. Navigate to your **Project** → **Clusters**.
3. Click the cluster name → **Backup** tab (left sidebar).
4. The **Snapshots** list shows available restore points with timestamps.

> **Note:** On M0, Atlas provides basic backup. Point-in-time recovery (PITR) is not available. The restore granularity is one snapshot per day.

---

## 4. Non-Database Assets

### 4.1 Environment variables (Render)

Render does not export env vars via API on free/starter plans. Protect them manually:

1. Log in to [https://dashboard.render.com](https://dashboard.render.com).
2. Open the TMS API service → **Environment** tab.
3. **Screenshot** all key-value pairs (mask sensitive values when sharing).
4. Store the screenshot in a secure location (e.g., encrypted password manager, Google Drive with restricted access).

Critical env vars to document:

| Variable | Description |
|---|---|
| `MONGO_URI` | Removed from Render at Wave K activation; only legacy scripts/parity lanes should use it |
| `PG_URL` | Neon connection string (primary database) |
| `DB_BACKEND` | `postgres` in production |
| `JWT_SECRET` | JWT signing secret |
| `JWT_EXPIRE` | Session TTL — `1d` in production (DOCS-003) |
| `IMPORT_DEFAULT_PASSWORD` | **Boot-required in production** — server refuses to start without it (envValidator) |
| `CRON_TOKEN` | Cron endpoint auth token — must be ≥ 16 characters |
| `GOOGLE_SERVICE_ACCOUNT_KEY_JSON` | Service account credentials as a JSON string — **use this in Render** |
| `GOOGLE_SERVICE_ACCOUNT_KEY` | Path to service account JSON file — local dev only; leave unset in Render |
| `GOOGLE_CALENDAR_IMPERSONATE` | Email of the Google Workspace user the service account impersonates as calendar organiser |
| `TMS_TIMEZONE` | IANA timezone for calendar events (optional; defaults to `Asia/Ho_Chi_Minh`) |
| `SENTRY_DSN` | Sentry error reporting DSN |
| `MFA_ISSUER` | TOTP issuer label shown in authenticator apps |
| `MFA_REQUIRED_ROLES` | Comma-separated roles forced to enroll MFA (e.g. `Admin`) |
| `CORS_ORIGINS` | Comma-separated allowed CORS origins (e.g. `https://tms-v2.onrender.com`) |
| `CLIENT_ORIGIN` | Base URL used in password-reset email links (e.g. `https://tms-v2.onrender.com`) |
| `NODE_ENV` | `production` |
| `NODE_VERSION` | `22.x` — pin to the CI Node major (npm 10); Render's rolling default npm rejects our lockfiles (2026-06-12 deploy failure). Belt to repo-root `.node-version` |
| `SMTP_HOST` | SMTP server hostname (e.g. `smtp.gmail.com`) |
| `SMTP_PORT` | SMTP port — `587` (STARTTLS) or `465` (SSL) |
| `SMTP_USER` | SMTP username / sender address |
| `SMTP_PASS` | SMTP password or app password |
| `EMAIL_FROM` | Sender display address (optional, defaults to `SMTP_USER`) |

### 4.2 Source code (GitHub)

- Repository: [https://github.com/FinanceBullkk/ConCho2](https://github.com/FinanceBullkk/ConCho2) (update URL if different)
- All application code, migrations, and scripts are version-controlled.
- No additional action needed — GitHub is the source of truth for code.

### 4.3 Render service configuration

Document these values in a secure note in case the service must be recreated:

| Setting | Value |
|---|---|
| Build command | `npm run build` |
| Start command | `npm start` |
| Region | (note your current region, e.g., Singapore) |
| Node version | (check Render → Environment → Node version) |

### 4.4 GitHub Actions secrets (pg-backup workflow — set in the PRIVATE `ConCho2-backups` repo)

| Secret | Description | Custody rule |
|---|---|---|
| `NEON_PG_URL` | Full Neon connection string used by the nightly dump | Re-enter if the Neon project is recreated |
| `BACKUP_PASSPHRASE` | AES-256 key for the dump artifacts | **MUST also live in the owner's password manager.** GitHub secrets are write-only; if this value is lost, every existing backup artifact is permanently unreadable |

> Both secrets belong to `FinanceBullkk/ConCho2-backups` (Settings → Secrets →
> Actions), NOT this repo — the public ConCho2 repo must never hold them.

---

## 5. Restore Procedure

Use this procedure when data loss is confirmed or when restoring to a new cluster is required.

### 5.A PostgreSQL restore (primary from Wave J)

**Path 1 — incident caught within ~6 h (Neon history window):**

1. Neon console → project → **Restore** (Time Travel): pick the timestamp
   just before the incident; restore into a new branch.
2. Point Render's `PG_URL` at the restored branch (**Environment** tab →
   save → auto-redeploy), or promote the branch in Neon.
3. Verify: `GET /ready`, then
   `PG_URL="<restored-url>" node server/scripts/verify-pg-backup.js`,
   then the UI smoke test (login / classes / schedules / attendance).

**Path 2 — older than the history window (dump restore):**

1. GitHub → Actions → **pg-backup** → pick the newest green run → download
   the artifact (`tms-<stamp>.dump.enc` + `counts.json`).
2. Decrypt: `openssl enc -d -aes-256-cbc -pbkdf2 -pass env:BACKUP_PASSPHRASE -in tms-<stamp>.dump.enc -out tms.dump`
   (passphrase from the owner's password manager).
3. Create a fresh Neon branch/database, then:
   `pg_restore --no-owner --no-privileges -d "<new-branch-url>" tms.dump`
4. Verify the restore BEFORE flipping traffic:
   `PG_URL="<new-branch-url>" node server/scripts/verify-pg-backup.js --counts=counts.json`
5. Update `PG_URL` on Render → redeploy → `/ready` + UI smoke test.
6. Document the incident (Section 9). Data written after the dump timestamp
   is lost — notify affected users (≤24 h window).

**Local rehearsal (no Neon needed):** restore into a throwaway docker PG —
```bash
docker run --rm -d --name pg-verify -e POSTGRES_PASSWORD=verify -p 5544:5432 postgres:17
pg_restore --no-owner --no-privileges -d "postgresql://postgres:verify@localhost:5544/postgres" tms.dump
PG_URL="postgresql://postgres:verify@localhost:5544/postgres" node server/scripts/verify-pg-backup.js
docker rm -f pg-verify
```

### 5.B MongoDB restore (legacy reference only)

### Prerequisites

- Access to MongoDB Atlas (project Owner or Cluster Admin role)
- Access to Render dashboard (Owner role)
- The TMS GitHub repository

### Steps

#### Step 1 — Assess the situation

- Confirm whether the issue is data corruption, accidental deletion, or cluster failure.
- Identify the last known-good snapshot date from Atlas (see Section 3).

#### Step 2 — Initiate Atlas restore

1. Log in to [https://cloud.mongodb.com](https://cloud.mongodb.com).
2. Navigate to **Project** → **Clusters** → click cluster name → **Backup** tab.
3. In the **Snapshots** list, identify the target snapshot by date/time.
4. Click **Restore** next to the chosen snapshot.
5. Choose restore target:
   - **Restore to same cluster** — overwrites existing data. Use when the cluster itself is healthy but data needs rolling back.
   - **Restore to new cluster** — creates a fresh cluster from the snapshot. Use when the original cluster is corrupted or deleted.
6. Confirm the restore. Atlas will show progress; M0 restores typically complete in 10–30 minutes.

#### Step 3 — Update MONGO_URI (new cluster only)

If you restored to a **new cluster**:

1. In Atlas, go to **Clusters** → **Connect** → **Connect your application**.
2. Copy the new connection string (replace `<password>` with the actual DB user password).
3. In Render dashboard → TMS service → **Environment** tab:
   - Update `MONGO_URI` with the new connection string.
   - Click **Save Changes** (Render will auto-redeploy).

If you restored to the **same cluster**, the connection string does not change — skip this step.

#### Step 4 — Verify application health

1. Wait for Render to finish deploying (check **Deploys** tab).
2. Run the health check:
   ```
   GET https://<your-render-url>/ready
   ```
   Expected `200 OK` body:
   ```json
   { "status": "ready", "db": "connected", "backend": "postgres", "uptime": <n>, "timestamp": "..." }
   ```
   A `503` with `{ "status": "not_ready", "backend": "postgres", "reason": "<pg error>" }` means Postgres is unreachable — wait and retry before proceeding.
3. Run the backup verification script to confirm data integrity:
   ```bash
   MONGO_URI="<atlas-connection-string>" node server/scripts/verify-backup.js
   ```
4. Log in to the TMS UI and perform a quick smoke test:
   - Can you log in?
   - Are classes and schedules visible?
   - Can you view attendance records?

#### Step 5 — Post-restore actions

- Document the incident: what happened, which snapshot was used, time to restore.
- Notify affected users if data from the last 24 h was lost.
- Update the incident log in this runbook (append to Section 8 below).

---

## 6. Backup Verification Drills

### 6.1 Monthly backup health check

Run this checklist on the **first Monday of each month**.

**PostgreSQL items (from Wave J — the automated verify job replaces the manual count-check):**

- [ ] **pg-backup workflow green** — GitHub → Actions → pg-backup: every
  scheduled run in the last month green (each run IS a restore-verify).
- [ ] **Download the 1st-of-month artifact offline** — decrypt-test it with
  the password-manager passphrase, keep the copy on the owner's machine.
- [ ] **Spot-run the verify script against live Neon**
  ```bash
  PG_URL="<neon-connection-string>" node server/scripts/verify-pg-backup.js
  ```
  Confirm exit code 0.

**MongoDB items (legacy only until Atlas cancellation):**

- [ ] **Optional historical snapshot check before cancelling Atlas**
  ```bash
  MONGO_URI="<atlas-connection-string>" node server/scripts/verify-backup.js
  ```
  Confirm exit code 0 if you need one final archive confidence check.

- [ ] **Check Atlas backup status**
  - Log in to Atlas → Clusters → Backup tab.
  - Confirm at least one snapshot is listed within the last 24 hours.
  - Note the snapshot timestamp in the drill log below.

- [ ] **Confirm env vars are documented**
  - Verify that all variables in Section 4.1 are captured in the secure note / screenshot.
  - Update the screenshot if any variables have changed since the last drill.

- [ ] **Verify Render service config is documented**
  - Check that Section 4.3 values match current Render settings.

- [ ] **Test health endpoint**
  ```
  GET https://<your-render-url>/ready
  ```
  Confirm `200 OK` with `{ "status": "ready", "db": "connected" }`.

### Monthly drill log

| Date | Run by | Snapshot timestamp confirmed | verify-backup result | Notes |
|---|---|---|---|---|
| 2026-06-11 | audit phase 05 (OPS-009) | not checked — Atlas UI is owner-side | 9/10 vs dev cluster `tms2` (`attendances` empty — young dev DB, check working as designed) | First-ever run. Script env path fixed (was repo-root `.env`, now `server/.env`; `VERIFY_BACKUP_ENV_PATH` override added for staging drills). Prod-URI run + Atlas snapshot check still owed by owner. If your network DNS refuses SRV lookups (`querySrv ECONNREFUSED`), run via `node -e "require('dns').setServers(['8.8.8.8']); require('./server/scripts/verify-backup.js')"` |

---

### 6.2 Quarterly dry-run restore on staging

Run this checklist **once per quarter** to verify the full restore path end-to-end before you need it in an incident. This drill targets a **staging** environment so production is never touched.

> **From Wave J** the quarterly drill becomes the PG dump-restore rehearsal:
> run Section 5.A **Path 2** against a throwaway docker PG (or a Neon staging
> branch + the staging Render service), using the latest workflow artifact.
> Record the result in the quarterly drill log below. The Atlas steps that
> follow are legacy-only after Wave K activation and retire fully once Atlas is
> cancelled.

#### Prerequisites

- A staging Atlas cluster (separate free M0 is sufficient; cluster name e.g. `tms-staging`)
- A staging Render service (`tms-v2-staging` or similar) with the same env vars as production **except**:
  - `MONGO_URI` → staging Atlas connection string
  - `NODE_ENV` → `staging` (or `production` — either works for functionality testing)
  - `CRON_TOKEN` → a different value from production

#### Steps

- [ ] **Restore production snapshot to staging cluster**
  - In Atlas, go to your production cluster → **Backup** tab.
  - Click **Restore** → choose **Restore to different cluster** → select the staging cluster.
  - Wait for restore to complete (typically 10–30 min on M0).

- [ ] **Redeploy staging Render service**
  - In Render, trigger a manual deploy on the staging service (same git commit as production).
  - Wait for deploy to succeed.

- [ ] **Health check on staging**
  ```
  GET https://<staging-render-url>/ready
  ```
  Confirm `200 OK` with `{ "status": "ready", "db": "connected" }`.

- [ ] **Run verify-backup script against staging**
  ```bash
  MONGO_URI="<staging-atlas-connection-string>" node server/scripts/verify-backup.js
  ```
  Confirm exit code 0 and that collection document counts match expectations.

- [ ] **Smoke test staging UI**
  - Log in with a known user account.
  - Confirm classes and schedules are visible.
  - Confirm attendance records are accessible.

- [ ] **Record result in drill log below**

#### Pass criteria

| Check | Pass condition |
|---|---|
| `/ready` response | `200` with `{ "status": "ready", "db": "connected" }` |
| verify-backup.js | Exit code `0`, no `FAIL` lines |
| UI smoke test | Login, classes, schedules, and attendance all load |

#### Quarterly drill log

| Date | Run by | Staging cluster | Snapshot used | verify-backup result | Smoke test | Notes |
|---|---|---|---|---|---|---|
| <!-- fill in --> | <!-- fill in --> | <!-- fill in --> | <!-- fill in --> | <!-- fill in --> | pass/fail | |

---

## 7. Incident Playbook

### P1 — Data loss or complete outage

**Definition:** Database is inaccessible, data has been corrupted or deleted, or the application returns 5xx errors for all requests.

**RTO target: 4 hours**

**Steps:**

1. Confirm the outage via health endpoint (`GET /ready`) and the database provider status page (post-cutover: [https://neonstatus.com](https://neonstatus.com); pre-cutover: Atlas cluster status).
2. Check provider status — if the cluster/project is down, wait for auto-recovery or escalate to provider support.
3. If data loss is confirmed, begin the restore procedure (Section 5.A for PG — Path 1 if within ~6 h, else Path 2; Section 5.B for Mongo) immediately.
4. Notify team lead / system owner within 30 minutes of detection.
5. Post status updates every 30 minutes until resolved.
6. After restore, run `MONGO_URI="<connection-string>" node server/scripts/verify-backup.js` and complete smoke test.
7. Write post-mortem within 48 hours.

**Contacts:** See Section 8.

---

### P2 — Partial degradation

**Definition:** Some features are unavailable (e.g., schedule creation fails, attendance submission errors), but login and read operations work.

**Steps:**

1. Check Render deploy logs for recent errors.
2. Check Sentry (if configured) for error spikes.
3. Check MongoDB Atlas metrics — connection count, CPU, disk IOPS.
4. If a recent deployment caused the issue, roll back via Render: **Deploys** → select previous deploy → **Rollback**.
5. If database-related, check for schema issues or missing indexes.
6. If unresolved within 1 hour, escalate to P1.

---

### P3 — Slow performance

**Definition:** Application is functional but noticeably slow (page loads >3s, API responses >2s consistently).

**Steps:**

1. Check Render metrics (CPU, memory) — free tier has limited resources.
2. Check database metrics for slow queries (Neon console → Monitoring; Atlas metrics pre-cutover).
3. Review recent code changes for missing `await`, N+1 queries, or missing indexes.
4. Check Render logs for connection errors (`MongooseError: buffering timed out` pre-cutover; PG `connection terminated`/timeout post-cutover).
5. Connection-pool exhaustion: Atlas M0 → reduce Mongoose `maxPoolSize`; Neon Free → use the **pooled** connection string and mind the Free-tier connection cap.
6. **Neon-specific:** first request after ~5 min idle pays an autosuspend cold start (seconds). If users report "slow first load", check the cron-pinger is running at ≤4-min cadence during work hours and actually executing a PG query (see Section 3.A caveats).
7. Document findings; address in next sprint if non-critical.

---

## 8. Contacts & Escalation

| Role | Name | Contact | Notes |
|---|---|---|---|
| System Owner / Admin | <!-- name --> | <!-- email / phone --> | Primary decision-maker for P1 incidents |
| Developer on call | <!-- name --> | <!-- email / phone --> | Handles technical restore steps |
| Neon support | Neon support portal | [https://neon.tech/docs/introduction/support](https://neon.tech/docs/introduction/support) + [https://neonstatus.com](https://neonstatus.com) | Primary DB from Wave J (Free = community support) |
| MongoDB Atlas support | Atlas support portal | [https://support.mongodb.com](https://support.mongodb.com) | Legacy only until owner cancels Atlas (M0 = community support only) |
| Render support | Render support portal | [https://render.com/support](https://render.com/support) | For hosting/deployment issues |

---

## 9. Incident Log

| Date | Severity | Description | Resolution | Downtime |
|---|---|---|---|---|
| 2026-07-21 | P2 | Local Jest suite TRUNCATEd production Neon (test lane shared the live `PG_URL`; ad-hoc URL string-guard fooled by Neon pooler vs direct hostname). Lost data was seed/demo only — no real user data. | Fail-closed guard: test mode connects to loopback-only; re-seed instead of Time Travel. See [incidents/2026-07-21-production-truncate.md](incidents/2026-07-21-production-truncate.md). Commit `a91e048`. | None (pre-launch) |
