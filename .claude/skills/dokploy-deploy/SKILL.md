---
name: dokploy-deploy
description: Deploy the Camob app on Dokploy — code pushes, Prisma migrations, env vars, and scheduled tasks (cron). Use when the user mentions "deploy", "ship to prod", "run prisma db push on prod", "add a cron", or anything Dokploy-shaped.
---

# Camob — Dokploy deployment

Camob runs on **Dokploy** on a Hetzner VPS (host: `wormhole@<host>`). Dokploy uses Docker Swarm under the hood, which has some sharp edges this skill documents.

## Branch model

- Day-to-day work on `core`.
- Prod tracks `main`.
- Ship: open/merge a PR `core → main` on GitHub, then trigger a redeploy in the Dokploy UI.

```bash
git push origin core
gh pr create --base main --head core --title "ship: <one-liner>"
gh pr merge --merge
# then: Dokploy UI → camob service → Deploy
```

The Dokploy redeploy builds from `main` automatically (configured in service settings).

## Workflow A — code-only change (no schema, no env)

1. Push to `core`, merge PR to `main`.
2. Click **Deploy** in Dokploy.
3. Watch logs until `✓ Ready` from Next.js.
4. Verify with `curl -s https://<your-domain>/api/health` → should print `ok`.

## Workflow B — Prisma schema migration

This is the one with sharp edges. Two prerequisites that are already in place:

- **Dockerfile bundles the Prisma CLI + schema in the runner stage** (see [Dockerfile](../../../Dockerfile)). Without that, `docker exec npx prisma` fails because the runner is minimal. If someone ever removes those COPY lines, db push from the running container breaks.
- **The container ID rotates** between `docker ps` and `docker exec` on Swarm. Always grab the live ID at exec time, in a single shell, with a variable.

After the code is deployed:

```bash
ssh wormhole@<host>

# Always re-grab the ID — Dokploy/Swarm rotates it on every deploy.
CID=$(docker ps --filter "name=camob-app" --format "{{.ID}}" | head -1)
docker exec -i $CID npx prisma db push
```

Expected output ends with `🚀  Your database is now in sync with your Prisma schema.`

**If exec fails with "container is not running":** the ID rotated. Re-run the `CID=...` line and try again in the same shell.

**Note**: Camob uses `prisma db push` (declarative sync), not migrations. Don't run `migrate deploy` — there are no migration files.

## Workflow C — env var changes

1. Dokploy UI → camob service → **Environment** tab.
2. Add or update vars (one per line, `KEY=value` format).
3. Save.
4. **Redeploy** — Dokploy doesn't hot-reload env into the running container.

Env vars currently in use (don't paste secrets into git):

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Internal Postgres connection string |
| `NEXTAUTH_URL` | Public base URL (also used as `appUrl` for email links) |
| `NEXTAUTH_SECRET` | NextAuth session secret |
| `ADMIN_PASSWORD_HASH` | Scrypt hash; generate with `npm run hash:password <pw>` |
| `CRON_SECRET` | Bearer token for `/api/cron/*` endpoints |
| `BOOKING_LOOKUP_SECRET` | HMAC for guest booking URLs (defaults to `NEXTAUTH_SECRET`) |
| `PAYSTACK_SECRET_KEY` | Server-side Paystack auth |
| `PAYSTACK_WEBHOOK_SECRET` | Signs incoming webhooks |
| `RESEND_API_KEY` | Transactional email (booking lifecycle + itinerary) |
| `NOTIFICATION_FROM_EMAIL` | Resend verified sender |
| `BOOKING_ALERT_EMAIL` | Admin inbox for booking alerts + (by default) the weekly brief |
| `ARGENS_API_KEY` | Argens marketplace key (LLM + agent-mail) |
| `ARGENS_BASE_URL` | **Must be** `https://api.argens.xyz/v1` (note: `.xyz`, not `.com`) |
| `ARGENS_LLM_SERVICE` | Marketplace service ID — currently `deepseek_deepseek_chat` (Anthropic on argens has a known broken Tempo channel) |
| `ARGENS_LLM_MODEL` | `deepseek-chat` |
| `ARGENS_EVENTS_SERVICE` | `brave_brave_web-search` |
| `ARGENS_MAIL_SERVICE` | `stableemail_send` |
| `ARGENS_FROM_ADDRESS` | Sender on the StableEmail relay |
| `WEEKLY_BRIEF_RECIPIENT` | Optional override; defaults to `BOOKING_ALERT_EMAIL` |

## Workflow D — add a Dokploy scheduled task (cron)

Dokploy has its own scheduler. The compose `cron` / `cron-weekly` sidecars in `docker-compose.yml` are inert in this setup — Dokploy doesn't use them. Don't try to make them work; use Dokploy's UI.

For each cron endpoint we expose, register it once in Dokploy → **Schedules**:

| Endpoint | Cron | What it does |
|---|---|---|
| `/api/cron/expire-holds` | `*/1 * * * *` (every minute) | Flips `DRAFT_HOLD` / `PENDING_PAYMENT` rows past `expiresAt` to `EXPIRED`. |
| `/api/cron/weekly-brief` | `0 8 * * 1` (Mon 08:00 UTC = 09:00 WAT) | LLM-drafted market positioning brief, emailed to admin via Argens. |

For each scheduler entry:

- **Command** (whatever in-network URL Dokploy uses — match what your expire-holds entry already uses; usually `http://app:3000`):
  ```bash
  curl -fsS -X POST -H "Authorization: Bearer $CRON_SECRET" http://app:3000/api/cron/<endpoint>
  ```
- Dokploy substitutes `$CRON_SECRET` from the service's env. If your scheduler doesn't inherit env, paste the literal value into the Authorization header.

## Workflow E — verify after deploy

| Surface | Smoke |
|---|---|
| **Health** | `curl -s https://<domain>/api/health` → `ok` |
| **Concierge** | Open `/`, click chat FAB bottom-right, ask "What time is check-in?". Then check the `AgentRun` table for a row with `agent: concierge`. |
| **Admin co-pilot** | Sign in at `/admin/sign-in`, open `/admin/copilot`, run "Pending transfers digest". Watch the network tab — only `/api/admin/copilot` should be called (no mutating PATCH). |
| **Itinerary** | Make a real Paystack test booking. Expect two emails: confirmation + itinerary, plus rows in `NotificationLog`. |
| **Weekly brief** | Dokploy → scheduler → **Run now**. Returns `{ ok: true, eventsCount: <n>, sent: true, deliveryUnverified: true }` until argens fixes StableEmail. Email lands in `BOOKING_ALERT_EMAIL` within ~30s. |

## Known issues that look scary but aren't

1. **`AgentRun` Prisma errors on first deploy after a schema bump** — they're best-effort audit writes. Calls still succeed. Run Workflow B to clear.
2. **`docker exec` says "container is not running" right after `docker ps` said it was** — Swarm task ID rotated. Re-grab `CID` in the same shell.
3. **`deliveryUnverified: true` on every weekly brief** — argens-side bug in their StableEmail MPP. The email actually delivers; argens just can't reconcile the payment. Inspect inbox to confirm.
4. **Anthropic LLM service returns `SERVICE_DISABLED` or `MARKETPLACE_UPSTREAM_FAILED`** — argens hasn't installed a Tempo channel for the Anthropic merchant. Stay on `deepseek_deepseek_chat` until argens reports a fix.
5. **Email icon doesn't render in dev** — the `argens-icon.svg` is loaded by absolute URL (`${baseUrl}/argens-icon.svg`). On localhost the recipient can't reach `http://localhost:3000`. Production is fine.

## Rollback

```bash
ssh wormhole@<host>
# In Dokploy UI → Deployments → click a previous green deploy → Redeploy
```

For a schema rollback: write the *previous* schema state into `prisma/schema.prisma` on a branch, push, then re-run Workflow B. `db push` will sync down; **review the warning about data loss** before accepting (`--accept-data-loss` only if you're sure).
