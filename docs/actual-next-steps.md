# Pulse — actual next steps

Written 20th December 2026, after a full review of the codebase and a long
conversation about where Pulse is going. This is the reference for building it
from here.

**Where it is now:** MVP complete. Angular 21 frontend, FastAPI + SQLite
backend, three features (tasks, habits, journal), 115 passing tests (67
backend, 48 frontend), production build clean (~89 kB). Runs on `localhost`
only: both programs must be running, no deployment, no offline, no mobile
layout.

**Where it's going:** my single "system for life" — a desktop app on my
laptops and an app on my phone — with an in-depth habit tracker, a calendar of
upcoming events, and a to-do list, then more modules later. Once it's worked
for me for a couple of weeks and does what I want, **market it as a product.**

> **Relationship to the older plans.** `everything-app-plan.md` (22nd Sept) is
> still worth reading for its reasoning, and much of it still stands (see
> [What still stands from everything-app-plan.md](#what-still-stands-from-everything-app-planmd)).
> Where the two disagree, **this file wins** — the main changes are Electron
> instead of a desktop PWA, local-first in the Obsidian style, a "dumb" sync
> server, and home Wi-Fi instead of Tailscale.

---

## The decisions

| Decision | Choice | Why | Revisit when |
|---|---|---|---|
| **Overall model** | **Local-first, copying Obsidian** | Every device holds its full copy of the data and works on its own with no server. Sync is optional. Costs nothing per user, no dependency on anyone, and makes "free + own everything + sellable" possible at once | — (this is the foundation) |
| **Desktop app** | **Electron** | Ships its own Chromium, so it looks and behaves identically on Windows, macOS and Linux. Same as Notion, Obsidian, Slack, VS Code. Wraps the existing Angular app — not a rewrite | — |
| **Not Tauri** | Rejected | Smaller downloads, but uses each OS's own browser engine (different on each, weakest on Linux), so "flawless everywhere" means testing for differences | Only if download size ever matters more than consistency |
| **Phone app** | **Capacitor if the Mac arrives before Phase 3; otherwise a PWA first, then Capacitor once the Mac arrives** | Capacitor wraps the same Angular app in a real native iPhone app — reliable reminders, widgets, Face ID, App Store. A PWA is the free, no-Mac stepping stone, and almost all of its work carries over | Decide when I reach Phase 3 — see [Phase 3](#phase-3--the-phone-35-sessions) |
| **Frontend framework** | **Keep Angular** | Modern, stable, and I understand it now. Switching buys little and costs a rewrite | — |
| **Sync server** | **A "dumb" relay** — my FastAPI app on the old Ubuntu laptop | Stores and hands out change records without understanding them. Devices do all the merging. Makes later encryption a small change, and new features need no server changes | — |
| **Network** | **Home Wi-Fi only. No Tailscale** | Local-first means the phone works fine offline; it just catches up when I'm home. Zero extra tools, zero dependencies, server never exposed to the internet | When waiting until I'm home gets annoying → WireGuard directly or Headscale (both fully self-owned) |
| **Hosted services** | **None.** Supabase, PowerSync, Dexie Cloud dropped | I want to own everything; no third party that can change terms or add costs. Harder, and I accept that | — |
| **Open-source libraries** | **Allowed** | I keep a copy and can fork if a project dies — that's still owning it. Check licences and that nothing I need is behind a paid plugin | — |
| **End-to-end encryption** | **Not now** | Just me, home Wi-Fi, server is my own laptop in my own house — low risk. **But** the dumb-server design keeps the door open | Before anyone else uses Pulse — it becomes a selling point ("even we can't read your data") |
| **Encrypted local database** | **Not now** | Disk encryption covers a stolen laptop for a single user | With E2EE, before selling |
| **Cost** | **Free while it's just me** — except the $99/year Apple account if I go native on the phone | Old laptop, home network, open-source everything | Selling — see [Costs I accept later](#costs-i-accept-later) |
| **Mac** | **Later** | I'll buy one in the future and set up/test macOS builds then. Not a blocker | When I get the Mac |
| **Database (server)** | **SQLite, staying** | One user (and one file per user later). Scale is not the problem | Only if a hosted multi-user sync service needs concurrent writers |

---

## How it fits together

```
 Windows laptop (Electron)        iPhone (Capacitor or PWA)
 ┌───────────────────────┐        ┌───────────────────────┐
 │ Angular app           │        │ Angular app           │
 │ Local database        │        │ Local database        │
 │ Works with no server  │        │ Works with no server  │
 └──────────┬────────────┘        └──────────┬────────────┘
            │     change records (home Wi-Fi only)    │
            └───────────────┬─────────────────────────┘
                   ┌────────▼─────────┐
                   │ Sync relay       │  ← stores & hands out changes,
                   │ FastAPI + SQLite │     never interprets them
                   │ (Ubuntu laptop)  │
                   └──────────────────┘
```

**The key idea:** a server is needed to *sync*, never to *use*. If the Ubuntu
laptop is off, both apps keep working; they just don't see each other's
changes until it's back. Someone who downloads the `.exe` later gets a fully
working app with no server at all — exactly like Obsidian with no account.

**This is the opposite of today**, where the frontend shows nothing unless the
backend is running and the server owns the data.

**What happens to the code I already have:**
- **Angular app** — stays. Pages, signals, theming, the error-state thinking all carry over. Services stop calling `HttpClient` and read/write the local database instead.
- **FastAPI + SQLite** — stays, but changes job: from a CRUD API with `tasks`/`habits`/`journal_entries` tables to a sync relay that stores opaque change records. The current CRUD endpoints get retired.
- **Python** — stays, for the sync server.
- **Tests** — the patterns stay; what they test changes.
- **The "backend schemas must mirror frontend models" rule in `CLAUDE.md`** — goes away once the server stops knowing about tasks and habits. The frontend models become the single source of truth for data shapes.

---

## Security

"100% secure" doesn't exist; the goal is that wherever an attacker is most
likely to get in, there's nothing readable to take.

| Threat | Defence | When |
|---|---|---|
| Someone gets into the **sync server** | Not exposed to the internet (home Wi-Fi only). Later: end-to-end encryption so it only ever holds scrambled data | Now / before selling |
| Someone **watches the network** | Home network only; HTTPS on the LAN (needed for the PWA anyway) | Now |
| Someone **steals a laptop or phone** | **Disk encryption** (BitLocker on Windows, LUKS on Ubuntu, FileVault on Mac); phone passcode. Later: encrypted local DB + app passcode | Now / before selling |
| **Malicious code** in the app (bad npm package, fake update) | Few dependencies, lockfiles, review what I add, Electron hardening, signed updates | Now / before selling |
| **Losing my own data** (dead disk, mistake) | Automatic backups off the machine; soft deletes; delete confirmation/undo | Now |

**Rules for the project, from day one:**
1. **Never invent my own encryption.** When the time comes, use libsodium or the Web Crypto API.
2. **Turn on disk encryption** on every machine. Free, and the biggest single protection.
3. **Harden Electron:** follow Electron's official security checklist — `contextIsolation` on, `nodeIntegration` off, sandbox on, a Content Security Policy, never load remote websites in the app, validate everything crossing IPC.
4. **Keep dependencies few** and lockfiles committed.
5. **Never expose a server with no login to the internet.** Today's backend has no auth at all — fine on localhost, fatal if public.
6. **Backups that leave the house get encrypted.**
7. **Design sync so the server never needs to read the data** (the dumb relay) — that's what makes E2EE a small change later rather than a redesign.

**When E2EE arrives (before selling):** each change is encrypted on the device
with a key only the user has, before it's sent. Lost password = lost data,
because nobody else has the key — so set up a recovery key (a long code written
down) at first launch. This is what Obsidian Sync, Standard Notes and Signal do.

---

## The plan, in order

Each phase leaves the app working. The ordering rule from the old plan still
holds: **don't build feature four until local-first sync exists.**

### Phase 0 — Clean-up and quick fixes (~1–2 sessions)

Bugs found in the review:
- [ ] **Explicit `null` crashes the API with a 500** (verified). PATCH `{"title": null}`, `{"priority": null}`, `{"completed": null}` on a task, or `{"content": null}` on a journal entry, passes validation (`backend/main.py` `TaskUpdate`, `JournalEntryUpdate`) and hits a `NOT NULL` column.
- [ ] **Empty / all-spaces titles and habit names are accepted by the API** — only the frontend guards against them.
- [ ] **Stale dates when the app stays open past midnight.** `today` is captured once in `app.ts`, `dashboard.ts` (date + greeting) and `habit-tracker.ts` (`today`, `recentDays`). In a desktop app left open all day, ticking "today" after midnight ticks yesterday.
- [ ] **Dashboard "Try again" only reloads tasks** (`dashboard.ts` `retryLoad`). Habits/journal tiles say "Unavailable" with no way to retry.
- [ ] **Frontend can't clear a task's group.** Backend clears it with `group: null`; the frontend `TaskUpdate` type doesn't allow `null`.

Stale or confusing things:
- [ ] **Root `CLAUDE.md` is out of date** — says data persists to localStorage, doesn't mention the backend. Update it to describe the real architecture (and, as Phase 1 lands, the local-first one).
- [ ] **`.claude/skills/ng-component/SKILL.md` tells Claude to sync new state to localStorage** with an `effect()`. Fix before using the skill again.
- [ ] `docs/tracker.md` links to `next-time.md` and `visual.md`, which don't exist.
- [ ] `frontend/README.md` is untouched Angular CLI boilerplate — delete or replace.
- [ ] Theme-dot colours in `app.css` are raw hex values, against the "tokens only" rule.
- [ ] Comments that narrate history ("no longer localStorage", the deleted-tests note at the bottom of `task.service.spec.ts`) — move the history to `tracker.md`/git and let comments describe what the code does now.
- [ ] Unused imports (`CommonModule`, `RouterModule` in `to-do-list.ts`).

Note: some of these (e.g. the API validation bugs) live in code that Phase 2 retires. Fix the ones that affect daily use now; don't polish what's about to be replaced.

### Phase 1 — Local data + Electron: Pulse on my laptop with no servers (~4–6 sessions)

The quick win that gets Pulse into daily use: a real desktop app on the
Windows laptop that needs nothing else running.

- [ ] **Pick the local database** (see [Open decisions](#open-decisions)). Leaning: **one storage code path for both Electron and the phone** — IndexedDB (which works in both) through an open-source library, rather than SQLite in Electron and something else on the phone.
- [ ] **Base fields on every record:** `id`, `createdAt`, `updatedAt`, `deletedAt`. Needed for sync later; put them in now.
- [ ] **Ids are generated on the device** (UUIDs), not by the server. A real change to the "server owns ids" comments in the services.
- [ ] **Soft deletes:** deleting sets `deletedAt` instead of removing the row. Required before sync — a hard delete gets resurrected by the next sync from another device. Also gives undo for free.
- [ ] **Versioned local schema / migrations** from the start, so adding a field to a database with real data in it just works.
- [ ] **Rewrite the three services** to read/write the local database. Writes become instant (no more waiting on the server), so the pessimistic POST-then-update pattern and most of the server-failure UI go away.
- [ ] **One-off import** of my existing data from `backend/pulse.db` into the local database.
- [ ] **Wrap in Electron**, hardened per the security rules above. Build the Windows installer (and Linux, for the Ubuntu laptop).
- [ ] **Backups** of the local data, automatic, to somewhere that isn't the same disk.
- [ ] **Turn on BitLocker.**

**Done when:** Pulse is an app in my Start menu, I use it every day, and no
dev server or backend is running.

### Phase 2 — Sync over home Wi-Fi (~the big one, many sessions)

The hardest part of the project. Worth splitting across many sittings, and
it's fine if it takes a while.

- [ ] **Write the conflict policy down before writing code.** What happens when the same thing is edited on the phone and the laptop before they sync? Last-write-wins is simple and defensible for one user, but it silently loses one edit — decide deliberately (maybe last-write-wins *per field* rather than per record; journal entries may need more care).
- [ ] **Outbox on each device:** every local write also records a change to be sent.
- [ ] **The dumb sync relay:** FastAPI on the Ubuntu laptop with roughly two endpoints — push my changes, pull changes since X. It stores change records without interpreting them. Retire the current CRUD endpoints.
- [ ] **Merging happens on the devices**, using the conflict policy.
- [ ] **Sync only on home Wi-Fi.** Each app syncs when it can reach the relay, and is otherwise silent and fully usable.
- [ ] **Run the relay as a systemd service** on Ubuntu so it survives reboots and crashes. Check the laptop doesn't suspend on idle or lid-close.
- [ ] **Backups of the relay database:** never `cp` a live SQLite file — use `sqlite3 pulse.db ".backup out.db"` or `VACUUM INTO`. Keep several days, not one rolling copy.
- [ ] **Two environments:** develop against a local relay with test data; the Ubuntu laptop is production. Copy production down for realistic testing, never the other way.
- [ ] **Design it so encryption can be bolted on later:** the relay must never need to read a change's contents.

**Done when:** I tick a habit on the phone in aeroplane mode, get home, and it
appears on the laptop — with nothing lost.

### Phase 3 — The phone (~3–5 sessions)

**First, the fork in the road — do I have the Mac yet?**

- **Yes → go straight to Capacitor** (if I'm happy paying $99/year from then on). Skip the PWA entirely, and with it the HTTPS-on-the-home-network certificate step: a native app is allowed to talk to a server on the local network without it.
- **No → PWA first, Capacitor when the Mac arrives.** Very little is lost in the switch: the mobile layout, local database and sync logic all carry over unchanged.

Sync (Phase 2) is the longest stretch of the project, so there's a decent chance the Mac arrives before I get here.

**Route A — Capacitor (native iPhone app):**
- [ ] Add Capacitor to the Angular project and generate the iOS project; build and sign in Xcode on the Mac.
- [ ] **Apple Developer Program ($99/year).** With a free Apple account, an app installed on my own phone stops working after 7 days and has to be reinstalled from the Mac. The paid account gives TestFlight, so it stays installed.
- [ ] **Local notifications** for habit reminders and calendar alerts, scheduled on the phone itself — no server, works with home-Wi-Fi-only sync.
- [ ] **Face ID lock** (fits the security goals).
- [ ] Later: **home screen widgets** (today's habits, next event) — note the widget itself must be written in Swift, even with Capacitor. Share sheet ("share to Pulse") and Siri shortcuts.

**Route B — PWA (stepping stone):**
- [ ] **Make it a PWA** (`ng add @angular/pwa`, manifest, icons, theme colour).
- [ ] **Serve it over HTTPS on the home network.** PWAs require a secure context — `http://192.168.x.x` won't install. Needs a certificate the iPhone trusts (e.g. a local certificate authority installed on the phone). Expect some fiddling.
- [ ] **Install from Safari** on the iPhone (Share → Add to Home Screen; Chrome on iOS can't do it).
- [ ] Known limits: no reminders it can schedule itself (only server-sent pushes, which clash with home-Wi-Fi-only), no widgets, iOS may clear its stored data — the phone's copy must always be re-syncable from the relay.

**Either route:**
- [ ] **Mobile layout:** the 218px fixed sidebar has no mobile version.
- [ ] **No hover-only controls:** Edit/Delete only appear on mouse hover (`.row-actions`, `.habit-actions`) — invisible on touch.
- [ ] **Phone-first capture:** adding a task, ticking a habit, a quick journal line — fast, one-handed, big targets. Planning and review stay PC-first. Everything must *work* everywhere; capture must be *pleasant* on the phone.

**Done when:** I've used Pulse for a week on both devices without starting a
dev server.

### Phase 4 — Make the features match the goal

Only now does feature work start again in earnest.

**To-do list**
- [ ] Due dates (and optional times) — needed for the calendar.
- [ ] Projects/tags instead of the hard-coded `fun`/`personal`/`work` groups (currently baked into the model, the template, and CSS tokens).
- [ ] Notes on a task, `completedAt`, recurring tasks.

**Habit tracker (in depth)**
- [ ] Schedules: daily, specific weekdays, "3× a week".
- [ ] Targets/counts (e.g. 8 glasses of water), not just done/not done.
- [ ] Full history (heatmap), not just the last 7 days; stats and streaks over any period.
- [ ] Archive instead of delete, so history isn't lost.
- [ ] Notes per completion.

**Calendar**
- [ ] An events model: start/end, all-day, location, notes.
- [ ] **Recurrence** (the genuinely hard part — use the standard RRULE format and an open-source library, don't invent it).
- [ ] **Time zones** for events (habits can stay as local dates).
- [ ] The calendar is mostly a **view over everything**: tasks due, events, habits scheduled — not just its own table.
- [ ] Open question: standalone, or sync with Google Calendar? (Google sync is a third-party dependency — conflicts with "own everything"; importing `.ics` files is a self-owned middle ground.)

**Across the app**
- [ ] Delete confirmation or undo (soft deletes make undo easy).
- [ ] Typed text survives a failed save (known gap — mostly disappears with local writes).
- [ ] A settings page: my name (instead of the hard-coded "Good Morning, Jake"), theme, sync status.
- [ ] Dates that update while the app is open (see Phase 0).
- [ ] Component tests (none exist yet; only services and endpoints are tested).

**Then the further modules** (from `everything-app-plan.md`): notes, gym,
calories, finance — each cheaper once the local-first spine exists.

### Phase 5 — Turning it into a product (later)

Not now. Listed so today's choices don't block it.

- [ ] **End-to-end encryption** for sync, with a recovery key.
- [ ] **Encrypted local database** + optional app passcode (key kept in the OS's secure storage via Electron's `safeStorage`).
- [ ] **Code signing:** Apple Developer Program (macOS notarization — unsigned Mac apps get blocked), Windows code signing (unsigned shows "Windows protected your PC").
- [ ] **Signed auto-updates.**
- [ ] **macOS builds and testing** on my own Mac.
- [ ] **Build all three installers automatically** with GitHub Actions (free Windows/macOS/Linux build machines), using electron-builder or similar.
- [ ] **Sync for customers:** a hosted, encrypted relay I run (a paid plan covers the server cost), and/or let people self-host the relay. Customers don't use my home network.
- [ ] **Remote sync for me:** if wanted, WireGuard or Headscale (self-owned), not Tailscale.
- [ ] **Accounts** — only needed for the hosted sync plan. The app itself works without one.
- [ ] **Payments** (e.g. Stripe or Paddle), a website and a domain.
- [ ] **App Store release** of the Capacitor iPhone app (if Phase 3 went the PWA route, switch to Capacitor first).
- [ ] **Android version** if wanted: Capacitor builds it from Windows or Linux, one-off $25 Google Play fee.

**Build with other users in mind even now:** no hard-coded name, no
hard-coded task groups, settings instead of constants.

---

## Costs I accept later

None of these are needed while it's just me.

| What | Why | Rough cost |
|---|---|---|
| Apple Developer Program | macOS notarization; any native iPhone app. **Needed from Phase 3 if the phone goes Capacitor**, even just for me | $99/year |
| Google Play | Only if I ship an Android version | $25 one-off |
| Windows code signing | Avoid "Windows protected your PC" for customers | A few hundred a year for a certificate; cheaper subscription services exist |
| Domain | Website to sell it from | ~£10/year |
| Payments | Taking money | % per sale, nothing upfront |
| A Mac | Building and testing macOS | One-off — planned anyway |
| Hosting for customer sync | Only if I offer hosted sync | Paid for by that plan's subscribers |

---

## Explained along the way

**Why not a PWA on desktop?** It works — Edge/Chrome can install a site as an
app with its own window — but no installer, no tray icon, no global hotkeys,
no launch-at-startup. Electron gives a real `.exe` like Notion.

**Does a `.exe` work on Mac and Linux?** No — `.exe` is Windows only. Electron
builds all three from the same code: `.exe`/`.msi` (Windows), `.dmg`/`.app`
(macOS), `.AppImage`/`.deb`/`.rpm` (Linux). Each must be built on its own OS
(or on GitHub Actions' machines).

**Why not a proper app on the phone straight away?** The PWA was chosen
when the constraints were "no Mac, free, one codebase". A proper iPhone app
needs a Mac to build and sign, and $99/year to stay installed (free accounts
expire apps after 7 days). Capacitor is the route — the same idea as Electron,
for phones — because it reuses the Angular app; React Native, Flutter or Swift
would all mean rewriting the interface (NativeScript supports Angular but still
means rebuilding the UI). Now that a Mac is coming and costs are acceptable,
Capacitor is the target and the PWA is just the fallback if I reach the phone
phase first. What native buys: reminders scheduled on the phone, widgets,
Face ID, storage iOS won't clear, App Store presence, share sheet/Siri.

**What is Tailscale, and why aren't I using it?** It solves one problem: the
phone, *away from home*, reaching the sync server *at home*. The router blocks
incoming connections (good). Port forwarding would open the server to the
whole internet (bad). Tailscale builds a private encrypted network between
only my devices instead. But with local-first, the phone works offline anyway
and syncs when home — so for now it isn't needed at all. If it ever is,
WireGuard directly or Headscale do the same job with nothing owned by anyone
else.

**Why does the phone need a server, and does someone downloading the `.exe`?**
Neither needs a server to *use* Pulse. The phone can't *be* a server (iPhones
don't allow apps to run in the background like that), so to *sync* the phone
and laptop, something always-on in the house relays changes — the Ubuntu
laptop. Someone downloading the `.exe` needs no server unless they want sync.

**What does Obsidian Sync do?** End-to-end encryption by default: notes are
encrypted on the device, Obsidian's servers store data they can't read, and
devices handle merging. It also offers a "standard encryption" option where
Obsidian holds the key (so it can help with a forgotten password). Pulse
copies the model: local-first, optional sync, encryption before selling.

**Why a "dumb" server?** If the server understands the data (like today's
tables of tasks and habits), adding encryption later means redesigning it,
because an encrypted server can't read anything. If it only ever stores and
hands out opaque change records, encryption is a small change: encrypt before
sending, decrypt after receiving. Bonus: new features need no server changes.

---

## Open decisions

- **Which local database library?** Options to try in a one-session spike:
  - **RxDB** — local database with Angular signal support and a replication protocol for a custom backend. Core is open source; some plugins are paid — check the ones I'd need are free.
  - **Dexie.js** — open-source wrapper around IndexedDB (note: Dexie.js the library is free and open source; *Dexie Cloud*, the hosted service, is what was dropped). I'd write the sync myself on top.
  - **Plain IndexedDB / hand-rolled** — most work, most learning.
  - Leaning: one storage code path for Electron and the phone.
- **The conflict policy** for sync (write it down before coding Phase 2).
- **Calendar:** standalone, `.ics` import, or Google Calendar sync?
- **Notes and journal:** one feature or two? (Journal is arguably dated notes.)
- **Calories:** which food database, or manual entry?
- **Finance:** manual, CSV import, or bank integration? (Bank integration is a paid third-party dependency.)
- **"My own Notion"** — decided in spirit: typed tables for tasks, habits, events, notes with rich text. **Not** arbitrary nested pages/blocks like real Notion, which needs a very different (shared-document) design. Revisit only deliberately.

---

## What still stands from everything-app-plan.md

- **Don't build feature four until sync exists.**
- **Schema migrations before data matters** (B1) — now on the device database too.
- **Base fields + soft deletes** (B2), **client-generated ids** (B3), **local store** (B4), **outbox** (B5), **conflict policy written down first** (B6).
- **Cross-feature links** via one generic mechanism (B7), before feature four.
- **Capture inbox, global search, composable dashboard** (B8).
- **What not to build:** a universal `Entity` table with JSON payloads. Share base fields, the sync layer and UI primitives; keep `Task`, `Habit`, `Event` etc. as distinct, properly typed models.
- **Backups:** never `cp` a live SQLite file; a backup on the same disk isn't a backup; keep several days.
- **Two environments:** never develop against production data.

**Superseded:** desktop as a PWA (→ Electron), Tailscale (→ home Wi-Fi,
WireGuard/Headscale later), the server owning ids and reading the data (→
dumb relay), building sync with no library considered (→ spike the open-source
options first).

---

## Things that will bite (keep this list handy)

- **A PWA needs HTTPS**, even on home Wi-Fi — plan for the certificate step (Capacitor avoids this).
- **iOS PWA:** install via Safari only; no background work while the app is closed; it may clear website storage — the phone's local copy must always be re-syncable from the relay.
- **Free Apple accounts expire sideloaded apps after 7 days** — a native app for daily use means the $99/year account.
- **Widgets need Swift**, even in a Capacitor app.
- **Service workers cache hard** (PWA route) — after an update the phone can keep running the old build. Test the update path once on purpose.
- **Never `cp` a live SQLite file** — use `.backup` or `VACUUM INTO`.
- **A backup on the same disk isn't a backup.**
- **Hard deletes break sync** — the other device brings the row back. Soft deletes only.
- **Developing against production data** will eventually destroy something real.
- **A server with no login must never be reachable from the internet.**
- **Lost encryption key = lost data** (once E2EE exists) — recovery key at first launch.
- **Sync is genuinely hard.** Companies exist to solve it. It isn't me if it takes a while.
