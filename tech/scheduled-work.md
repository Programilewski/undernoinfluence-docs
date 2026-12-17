---
description: "Every scheduled command and the queue worker, and what each one does."
version: 1.1
owner: Paweł Milewski
updated: 2026-12-17
status: active — read from `routes/console.php` on 17.12.2026. Runs on the home server; production is not deployed yet
---

# Scheduled and queued work

**What this is.** Everything this application expects a machine to run for it without being asked: fourteen scheduled entries and one queue worker. Asked for on 21.09 because the answer was in three places and nowhere as one page — the schedule itself in `routes/console.php`, the requirement in [`../ops/deploy-checklist.md`](../ops/deploy-checklist.md) rows A1 and A2, and the consequences scattered across the journals.

**The one fact that matters most.** The application serves every page perfectly while none of this runs, which is the whole reason this page exists. On the PC nothing runs it (there is no crontab, on purpose); on a server the playbook installs both halves.

## What the server needs

Two things, and only two.

**The cron line** — one entry, which runs Laravel's scheduler every minute and lets it decide what is due:

```
* * * * * www-data umask 0002; cd /var/www/undernoinfluence/current && php artisan schedule:run >> /dev/null 2>&1
```

*Updated 29.09:* this is the `/etc/cron.d/uni` form the Ansible playbook writes (`roles/worker`), so it carries a user field — `www-data`, the same user as PHP-FPM and the worker — and the inline `umask 0002` from the every-process-that-writes-the-log-shares-a-umask record. It runs from `current/`, the symlink Deployer switches. Nobody installs it by hand any more.

**The queue worker** — two processes of `queue:work database`, autostarted and autorestarting, under supervisor as `www-data` with `umask=0002`. `QUEUE_CONNECTION=database`, so the queue is a table and needs no Redis. *Updated 29.09:* the config is no longer `supervisor/uni-worker.conf` in the repository but the playbook's template `ansible/roles/worker/templates/uni-worker.conf.j2`, which runs `current/artisan` and logs to `shared/storage/logs/worker.log` — the old file hard-coded the pre-Deployer layout and would have failed silently on a fresh box.

## The schedule, as it stands today

| When | Command | What it does | What is untrue while it does not run |
|---|---|---|---|
| every 5 min | `uni:heartbeat` | Writes the timestamp the admin dashboard's `SchedulerHeartbeatWidget` reads, red after fifteen minutes | **This is the alarm for everything else on this page.** Without cron it never writes, and the dashboard says so — it is the only row whose failure is visible from inside the product |
| every 5 min | `PingExternalHealthcheck` (queued job) | Pings an outside service, so a dead box, worker or database is noticed from outside. Inert until `UNI_HEALTHCHECK_PING_URL` is set (P41) | The heartbeat above can only be read on the machine it watches. This is the half that survives the machine going down |
| every 5 min | `uni:prune-expired-cache` | Deletes expired rows of the cache table | A rate limiter's key is made from a visitor's IP address. Without this a one-time visitor's row stays in the table and the backups for good |
| hourly | `uni:check-offer-freshness` | Repairs `offer_updated_at` drift left by raw queries and bulk operations | `offer_updated_at` is what the freshness pill on every venue page is computed from, so a day of drift is a day of a badge stating something false — see [`freshness-and-verification.md`](freshness-and-verification.md) and `what-the-badges-claim` |
| 03:10 | `analytics:roll-up` | Summarises the last three days of raw events (17.12: a night the server was down is filled by the next) into `venue_stats`, `venue_category_stats`, `search_stats` | The owner dashboard's monthly views and every count an owner is shown stop advancing. Raw events are kept, so nothing is lost — it is recoverable by running the rollup late |
| 00:00 | `uni:anonymise-expired-data` | Nulls `venue_offer_logs.user_id` and `audit_logs.actor_id` at 24 months; empties `venue_claims` and `venue_inaccuracy_reports` contact fields 12 months after the decision. **Rows are kept** | **The privacy policy becomes untrue.** Four retention windows are enforced by this command and by nothing else. Since 17.12 it also empties the text of contact messages and report notes after twelve months, answered or not, and the notes of a rejected erasure request — [`../compliance/ropa.md`](../compliance/ropa.md), `personal-data-expires-rows-do-not` |
| 08:00 | `uni:remind-waiting-claims` | E-mails the admins about owner requests that have waited more than 14 days, each request once | A request sits forever and nobody is told. Nothing is rejected automatically, by decision — `a-waiting-request-is-flagged-never-rejected-automatically` |
| 09:00, production | `uni:check-certificates` | E-mails the admins when the certificate of the site or the admin host is close to its end | The browser refuses the site on the day it ends, with no earlier sign |
| 00:00 | `queue:prune-failed --hours=720` | Drops failed jobs older than 30 days | A failed mail job keeps the recipient's address in its payload and `failed_jobs` is otherwise never emptied, so addresses accumulate with no retention |
| 01:00 | `backup:clean` | Rotates to 7 daily + 4 weekly, before the new archive is written | The bucket grows without limit |
| 01:30 | `backup:run` | Database and uploaded files, AES-256 encrypted, to Scaleway in production. Runs after the midnight anonymisation so an archive never carries a field the live database has let go | **There are no backups.** Art. 32(1)(d) asks for a restore that has been tested; deploy checklist A6 tracks the server half |
| 07:00 | `backup:monitor` | Mails if the newest archive is over a day old | `UNI_BACKUP_PING_URL` (17.12) is the same alarm from outside: a successful backup pings it, so it works without mail. This is the alarm for the two rows above — an expired Scaleway key or a broken crontab is otherwise silent |
| 04:30 | `QueueMenuRefreshes` (queued job) | Fetches again the approved venues' menus that are due, a batch a day; a changed menu waits for approval | Menus on the site grow old and nobody is told which |
| 05:00 | `QueueVenueSiteRetries` (queued job) | Searches again for a place whose own site did not answer, after 3 and 10 days | Those places stay without a site for good |

**Deliberately not scheduled.** `analytics:prune-events` exists as a command and is never run by the scheduler: raw events hold no identifier and are kept indefinitely (`raw-events-are-kept-not-pruned`). `model:prune` is gone with it. **Nothing in this application deletes a row to satisfy a retention rule** — retention here is anonymisation, which is what `uni:anonymise-expired-data` does. If `analytics:prune-events` is ever scheduled it belongs strictly *after* the rollup, so that lowering retention cannot silently delete a day that was never summarised.

## What depends on the queue rather than the schedule

Every notification in the application implements `ShouldQueue`. With no worker they are not sent. They wait in the `jobs` table and go out when a worker starts (corrected 17.12: this said they were lost), so for as long as it is down nobody gets a claim approval, an owner invite, a password reset, an erasure response. The registry lookup's retries and `PingExternalHealthcheck` are queued too.

This is why `UNI_OWNER_ACCESS` cannot open before the home-server session. The owner check is a mail path and a lookup path, and on a machine with no worker **it sends nothing and looks up nothing while appearing to work**: the form submits, the record is written, and no one is told until a worker runs.

## How to prove it on a new machine

In order, and none of it takes long:

1. `php artisan schedule:list` — fourteen entries, with next-due times.
2. Install the cron line, wait five minutes, open `/admin` and read the scheduler widget. Green means the whole page above is live.
3. `supervisorctl status uni-worker:*` — two processes running. Reboot the box and check again; `autostart=true` is the thing being tested.
4. `php artisan uni:remind-waiting-claims` by hand — it writes only when a request has actually waited over 14 days, so it is safe to run.
5. `php artisan backup:run` once by hand and watch the archive arrive in the bucket, then restore it into an empty scratch database — never into staging (`staging-is-seeded-never-copied`).

## Keeping this true

A new `Schedule::` line in `routes/console.php` adds a row here in the same commit, with what is untrue while it does not run. That last column is the point of the page: a schedule anyone can read off the code, and a consequence nobody can.

---

*See also: [`../ops/deploy-checklist.md`](../ops/deploy-checklist.md) A1–A3 and A6 · [`going-to-production.md`](../ops/going-to-production.md) · [`../compliance/ropa.md`](../compliance/ropa.md) · the schema map, now at `database/schema.md` in the application repository*
