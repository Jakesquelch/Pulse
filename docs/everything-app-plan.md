# Pulse — the everything-app plan

> **Superseded by [actual-next-steps.md](./actual-next-steps.md)** (20th Dec
> 2026) where the two disagree — Electron instead of a desktop PWA,
> local-first in the Obsidian style with a "dumb" sync relay, and home Wi-Fi
> instead of Tailscale. Much of the reasoning below still stands; that file
> lists exactly which parts.

Written 22nd September 2026, after a scoping conversation. State when written:
MVP complete. Three features (tasks, habits, journal), all backend-backed by
SQLite through the FastAPI API. Runs on `localhost` only — `npm start` on
4200, `uvicorn` on 8000. No deployment, no auth, no offline, desktop browser
only.

**The goal:** Pulse becomes the single place all organisation and tracking
happens — installed on the PC and the iPhone, usable away from the desk,
eventually working without a network. Eight modules eventually: tasks,
habits, journal, notes, gym, calories, calendar, finance.

Three phases, and the ordering is the most important thing in this document.
Each phase leaves the app working.

---

## The decisions behind this plan

| Question | Decision | Why |
|---|---|---|
| Where does it run? | The old Ubuntu laptop | Real filesystem, free, already set up, and it teaches the most |
| How do devices reach it? | Tailscale | Already on the phone. Private network, no port forwarding, backend never public |
| Database | SQLite, staying | One user. Scale is not the problem and won't be. `storage.py` is already the seam if that changes |
| Auth | None for now | On a private tailnet the devices *are* the auth. A login screen would be theatre |
| Native apps | No — PWA | No Mac, so no iOS build is possible. A PWA needs neither Mac, $99/yr, nor App Store review |
| Offline | Yes, but not first | Wanted properly, eventually. All-or-nothing — no read-only halfway house |
| Mobile weighting | 60% PC / 40% phone | Capture flows designed phone-first; review and planning stay PC-first |

### The ordering rule

> **Do not build feature four until offline sync exists.**

Every feature built on the current server-is-truth architecture has to be
rewritten when offline arrives. Inverting three features is work. Inverting
eight is a slog that kills projects. Three is the cheapest this will ever be.

Phase A still comes first — not because it's technically required, but because
a long stretch of invisible plumbing with no reward is how a solo project
stalls. Phase A gets Pulse into daily use in a handful of sessions; Phase B is
then work on something that is actually yours.

---

## Phase A — Pulse on your devices (~4–6 sessions, plus the mobile pass)

Goal: Pulse installed on the PC and the iPhone, served from the laptop,
reachable anywhere over Tailscale. Still online-only. Still three features.

### A1 — Serve both halves from the laptop

`uvicorn` under a systemd unit so it survives reboots and crashes, and the
built Angular app served as static files.

**Serve the frontend from the same origin as the API.** Do that and CORS
disappears: the middleware in `main.py` becomes unnecessary and the frontend
can call `/tasks` instead of a hostname. Two options — Caddy in front of both
(it also handles certificates), or FastAPI's `StaticFiles` serving the build
directly. Caddy is the more standard shape; `StaticFiles` is fewer moving
parts.

Check the laptop doesn't suspend on idle as well as on lid-close.

**Done when:** the laptop reboots and Pulse comes back on its own.

### A2 — HTTPS over Tailscale

PWA installation requires a secure context — plain `http://100.x.x.x` will not
do. Tailscale can issue a real certificate for a `*.ts.net` hostname
(`tailscale cert`, or Tailscale Serve), which gives valid HTTPS with no domain
name and no public IP.

**Done when:** the phone loads Pulse over `https://` from outside the house.

### A3 — The production environment file

`environment.ts` already anticipates this — its comment describes exactly the
`environment.production.ts` + `fileReplacements` split needed now. Dev points
at `localhost:8000`; production points at the tailnet host (or a relative
path, if A1 went same-origin).

### A4 — Two databases, not one

The moment the laptop holds real data, developing against it means a
half-written feature can corrupt a real journal. Local backend plus local
`pulse.db` for development; the laptop is production. Occasionally copy
production down to dev so you're testing against realistic data — never the
other way.

### A5 — Make it a PWA

`ng add @angular/pwa`, then a manifest, icons and a theme colour. Install from
Chrome or Edge on the PC (Start menu entry, its own window) and from **Safari**
on the iPhone (Share → Add to Home Screen — Chrome on iOS cannot do it).

Be clear about what this does and doesn't give you: the service worker caches
the *app shell*, so Pulse will **open** without a network. It does nothing for
your **data** — the lists stay empty until Phase B. Two separate pieces of
work, and conflating them is the classic confusion here.

**Done when:** Pulse is an icon on the home screen, launching fullscreen with
no Safari chrome.

### A6 — The deploy loop

Even just a documented script: `git pull && npm run build && sudo systemctl
restart pulse`. The point is that "how do I ship a change" has an answer, or
the project stalls on friction.

**Watch out:** service workers cache aggressively. After a deploy the phone
can happily keep running last week's build. Angular's service worker versions
itself properly, but test the update path deliberately once, or you'll lose an
evening debugging a bug you already fixed.

### A7 — Backups (do not skip — data becomes precious here)

A copy of `pulse.db` on the same laptop is not a backup. It survives "I deleted
the wrong row" and dies with the disk — and the disk is the actual worry.
Manually moving files elsewhere won't survive a busy month.

Tailscale already solves this: a nightly cron job on the laptop pushing the
backup to the PC. Automatic, off-device, free, no third party.

Two details that matter:

- **Never `cp` a live SQLite file** — a copy taken mid-write can be corrupt.
  Use `sqlite3 pulse.db ".backup /path/out.db"` or `VACUUM INTO`, both of which
  take a consistent snapshot safely.
- **Keep several days.** One rolling backup will faithfully overwrite the good
  copy with a corrupted one.

**Done when:** the PC has last night's copy without anyone having done
anything.

### A8 — The mobile capture pass (~2–4 sessions)

Pulse has never been opened on a phone. Expect the first attempt to be grim.

At 60/40 the job isn't "make everything responsive" — it's split by activity:

- **Phone-first:** adding a task, ticking a habit, a quick journal line. Fast,
  one-handed, few taps, big targets.
- **PC-first:** weekly review, planning, long journal entries, anything with a
  table.

Everything has to *work* everywhere; only capture has to be genuinely pleasant
on a phone.

**Phase A is done when:** you've used Pulse for a week, on both devices,
without starting a dev server.

---

## Phase B — the spine (the big one, ~12–20 sessions)

The largest body of work in the project — bigger than the whole backend
migration was. Worth splitting across several sittings.

It does two jobs at once, and they turn out to be the same job: offline sync
needs `updatedAt` and soft deletes on every record, and so does a codebase
with eight modules in it. Building them together is the lucky part of this
plan.

### B1 — Schema migrations (first, before anything else)

`storage.py:101` creates tables with `CREATE TABLE IF NOT EXISTS`. Perfect for
a fresh clone; silently useless against a database that already exists. Add a
column to a model, update the `CREATE_` constant, restart — and nothing
happens. Then inserts fail against a column that isn't there, on the laptop,
with real data in it.

This costs nothing today because `pulse.db` is disposable. After Phase A it
isn't, and "everything app" means many schema changes ahead.

The small honest version, which fits the seam `storage.py` already is: SQLite's
built-in `PRAGMA user_version`, a `backend/migrations/` folder of numbered
`.sql` files, and `init_db` applying any numbered higher than the stored
version. Alembic is the industry-standard alternative and is more machinery
than this needs.

**Done when:** a schema change lands on a database with data in it, with no
data lost and no manual SQL.

### B2 — Base fields on every record

The first migration: `createdAt`, `updatedAt`, `deletedAt` on tasks, habits,
`habit_completions` and journal entries, mirrored in the frontend models per
the CLAUDE.md contract rule.

Deletes become soft. `storage.py`'s `DELETE` becomes an `UPDATE`, and every
read learns to filter tombstones. This is required before sync: hard-delete a
row locally and the next sync from another device cheerfully resurrects it.

### B3 — Ids move to the client

`main.py` currently generates `uuid.uuid4()` on create. Offline you have to be
able to create a task with no server present, so the client mints the UUID and
the server accepts it. A real change to the API contract, and to the "server
owns id generation" comments in `task.service.ts`.

### B4 — A local store

IndexedDB, most likely via Dexie. This is the inversion: the **device** becomes
the source of truth and the server demotes to a relay that reconciles devices.
Reads come from local and are instant. The signals in each service stop being a
cache of what the server last said and become a view of local data.

### B5 — Writes become an outbox

Write to local → return immediately → queue for sync → flush when online.

The pessimistic POST-then-update pattern in every service goes away, and with
it most of the error handling built on 13th August. Some of that work is about
to be undone — that's the plan working, same as the localStorage tests in
August.

### B6 — Sync endpoints and a conflict policy

`GET /sync?since=<timestamp>` and a batched `POST /sync`, alongside or instead
of the CRUD verbs.

**Write the conflict policy down before writing the code.** One user with
several devices makes last-write-wins defensible — but it silently loses data
when the same journal entry is edited on the phone and the laptop on the same
day. Decide that deliberately; don't default into it.

Worth knowing: offline sync is a genuinely hard problem that companies exist to
solve (PowerSync, ElectricSQL, Replicache). Building it yourself is the right
call *here* because learning is the point — but it isn't a small thing, and it
isn't you if it takes a while.

### B7 — Cross-feature links

A journal entry referencing yesterday's gym session; a task spawned from a
note. One generic linking mechanism, because eight features wired directly to
each other is N² foreign keys.

Schema-level, so it belongs before feature four even if nothing uses it yet.

### B8 — Capture inbox, search, composable dashboard

Not strictly required before feature four, but needed well before eight:

- **One capture inbox** — brain-dump now, file later. This is the piece that
  matches the signal-versus-noise purpose written into the dashboard on 9th
  August: the point isn't a longer list, it's catching the 10% that moves the
  needle and letting the rest go.
- **Global search** across everything.
- **A dashboard that composes widgets** features register, rather than the
  hardcoded page it is now.

### What not to build

A universal `Entity` model — one generic table where everything is rows with a
JSON payload. It's the obvious move at eight modules and it's a trap: every
feature ends up fighting the abstraction, and the types go soft, which is
exactly what the CLAUDE.md rule about not loosening contracts exists to stop.

Share the **base fields**, the **sync layer** and the **UI primitives**. Keep
`Task`, `GymSession` and `Meal` as distinct, properly-typed models with their
own tables.

**Phase B is done when:** the phone goes into aeroplane mode, tasks get added
and habits ticked, and it's all on the PC afterwards.

---

## Phase C — the other five modules

Each is now much cheaper, because the hard parts exist. Suggested order:

**1. Notes** — the easiest, and it shares most of journal's shape. Decide up
front whether notes and journal are one feature with a date filter or two
genuinely different things. (Journal is arguably just dated notes.)

**2. Gym tracker** — the real test of the phone-first capture work from A8.
Logging sets between exercises is thirty seconds, one-handed, sweaty. If that
flow is good, the mobile design is right.

**3. Calendar** — **not a ninth feature folder with its own table.** It's a
*view* over everything else: tasks due Thursday, gym sessions planned, habits
outstanding today. Build it once there are enough things to show on it. Open
question: does it sync with Google Calendar, or only ever stand alone? Two very
different projects.

**4. Calorie tracking** — bigger than its name. It needs a food database or it
means typing macros by hand forever. Open Food Facts is free and workable; the
polished ones are paid. Decide before starting.

**5. Finance** — also bigger than its name. Bank integration via Open Banking
(TrueLayer, Plaid) is expensive and compliance-heavy, so realistically manual
entry or CSV import. Decide before starting.

Notice the shape underneath most of these: **a dated entry, belonging to a
stream, with a type-specific payload.** Habits, journal, gym, calories and
finance are all that pattern. Tasks and notes are the exceptions; calendar is a
view. Seeing that is what makes B2 and B7 worth doing properly.

---

## Decisions still open

- Does the calendar sync with Google Calendar, or stand alone?
- Which food database for calories — or manual entry?
- Finance: manual, CSV import, or bank integration?
- Are notes and journal one feature or two?
- The exact conflict policy for B6.

## Things that will bite (keep this list handy)

- **Stale PWA after a deploy** — service workers cache hard; test the update path.
- **`CREATE TABLE IF NOT EXISTS` is a no-op** on an existing database. B1 exists for this.
- **Never `cp` a live SQLite file** — use `.backup` or `VACUUM INTO`.
- **A backup on the same disk isn't a backup.**
- **iOS:** install via Safari only; no background work while closed; web push needs iOS 16.4+ *and* an installed PWA; iOS may evict web storage, which starts mattering in Phase B.
- **Developing against production data** will eventually destroy something real. A4 exists for this.

## Explicitly not doing

- **Postgres** — SQLite is right for one user, probably for years. Revisit only
  if Pulse is ever sold (multi-tenant means concurrent writers, and SQLite locks
  the whole file on write). `storage.py` keeps that a one-file change.
- **Multi-user auth** — the tailnet is the boundary. This flips the day the API
  is ever port-forwarded to the public internet: then a shared token is needed
  on day one, not later. Note the deferred cost — real accounts later means a
  `user_id` column on every table, every query scoped to it, and every test
  updated, and that bill grows with each feature added.
- **Capacitor, App Store, native apps** — no Mac, and a PWA covers what's
  actually needed. Not a dead end: Capacitor wraps the same Angular build later
  if widgets, background reminders or store distribution ever become the point.
- **Vercel / Fly / Railway** — serverless has no persistent filesystem, which
  kills SQLite. The laptop is a better fit, and free.
