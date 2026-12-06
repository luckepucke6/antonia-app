# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

"Antonias dagbok <3" — a private health-tracking PWA built for one person's
iPhone. Installed via Safari "Add to Home Screen",
runs offline. **IndexedDB on the phone is the source of truth**; when she is
logged in, data also syncs to a Supabase project (`antonia-dagbok`, region
Stockholm) as backup and for a second device. The JSON export/import in
Settings still works as a manual backup.

UI text is in Swedish; keep it that way.

## Constraints (deliberate, don't "modernize" away)

- **Vanilla HTML/CSS/JS, no frameworks, no build step.** The app must open by
  serving the folder statically. Do not introduce npm dependencies, bundlers,
  TypeScript, or a framework.
- `index.html` is intentionally self-contained: CSS lives in one `<style>`
  block and all app JS in one `<script>` block. `sw.js` and `manifest.json`
  must stay separate files (service workers can't be inline; the manifest is
  linked). `vendor/supabase.js` is supabase-js 2.119.0 (UMD), vendored and
  precached so nothing is loaded from a CDN at runtime.

## Architecture

Everything of substance is in `index.html`, organized into four labeled JS
sections:

- **(a) Navigation** — `showView(name, title)` toggles `.active` on
  `<section class="view">` elements and the matching `.tab` button, and updates
  the sticky header. The bottom tab bar uses event delegation on `#tabbar`;
  each `.tab` carries `data-view` and `data-title`. No router.
- **(b) IndexedDB module** — DB `antonia-dagbok`, three object stores created in
  `onupgradeneeded`:
  - `mood` — `keyPath: "date"` (YYYY-MM-DD); one row per day, `put` is an upsert.
  - `medication` — `keyPath: "id", autoIncrement: true` (multiple doses/day).
  - `bleeding` — `keyPath: "id", autoIncrement: true` (multiple entries/day).
  Generic helpers `addRecord / getRecord / getAll / clearStore` wrap an `_tx()`
  transaction helper. **Views should call these helpers rather than touching
  IndexedDB directly.** They're also exposed as `window.db` for console testing.
- **(c) Export / Import** — export reads all stores into
  `{ app, version, exportedAt, mood[], medication[], bleeding[] }` and downloads
  JSON; import **replaces** all data (clears then refills each store after a
  `confirm`). This backup format is the migration path between phones, so keep
  it backward-compatible.
- **(d) Service worker registration** — registers `sw.js` on load.

`sw.js` is cache-first with network fallback over a static precache list
(`CACHE_NAME`). User data is never in the cache (it's in IndexedDB).

There is a fourth store, `courses` (`keyPath: "omgangId"`), for medication
courses. Later sections in the script: (e) Mående, (f) Medicin, (g) Blödningar,
(h) Idag (incl. the "Läget just nu" card with the support fold for heavy periods), (i) Sync, (j) Mönster
(month calendar coloured by a chosen metric, bar statistics built on the share
of "heavy days" — see `dayClass` — and a printable report). There is also a fifth
store, `notes` (`keyPath: "key"`). Settings is opened from the gear in the header.

Idag order (`renderIdag`): greeting + date -> status chips (`buildIdagChips`:
medicine, pause only during a pill break, bleeding; a tap logs today's dose or
opens Medicin/Blödningar) -> scale card (all four scales always visible, "Klart
för idag" row when all are filled) -> (on a heavy period the collapsed support
row `<details class="support-fold">`, state in `supportFoldOpen`) -> signal card
-> avoid -> support row (collapsed, at the bottom when it is not a heavy period).
Support content is never shown expanded by default.

Things that live in existing stores rather than their own:

- `mood` records may carry `tags` (ids from `MOOD_TAGS`, the "Snabbval" chips)
  and `estimated: true` (scores entered afterwards from her old notes; shown
  as such, excluded from the comparisons, cleared when she saves the day).
- `notes` keys: `helps` (support card), `avoid` (the "Undvik" list on Idag) and
  `ppiller:YYYY-MM-DD` (one per started contraceptive pill pack).
  `ppaus:YYYY-MM-DD` (one per pill break: `{ key, start, end }`; `start` = first
  day without pills, `end` = day she started again, `null` while ongoing).
- `bleeding` types: `mellanblodning`, `framslappt` and `bortfall` (withdrawal
  bleed during a pill break). Insights and comparisons keep `bortfall` apart
  from intermenstrual bleeding.
- Mönster (section j) is ordered: calendar -> insight card ("Det här syns just
  nu", `buildInsight`, estimated days excluded) -> collapsible "Mer statistik"
  (`<details>`) -> doctor report. Comparisons need `MIN_LOGGED_DAYS = 14` logged
  days (and `MIN_GROUP = 5` per group); ⓘ buttons explain how numbers are counted.
- The AI check (`daglig-koll`) now also receives bleedings, pill-pack starts and
  pill breaks.
- Scales where a high value means more trouble are drawn mirrored in the
  Mående view so the positive end is always on the right. Only the display is
  flipped; stored values keep their meaning.
- Idag order: greeting -> status chips -> "Hur är det idag?" -> "Läget just nu" -> Undvik.
  The check-in has a "Kort | Lång" switch (`localStorage` `idag-variant`, `idagKeys()`):
  short = the four `QUICK_KEYS`, long = the whole Mående tab: all `MOOD_METRICS` grouped by area,
  sleep hours (`#idag-sleep`, before the sleep scale), Snabbval chips (`data-idag-tag`) and Övrigt
  (`#idag-note`, saved on `change`). Every save goes through `idagPatch(mutate, changedField)`, which
  merges into today's record and syncs only the changed field into the Mående view.
  The check-in collapses to a summary of her four faces once all scales of the chosen variant are
  filled (`quickEdit` = date string, "Ändra"/"Klar" toggles it, only valid for today).
  `buildLage` is one card that is always shown: AI signal (`daglig-koll`, "Känner du igen
  det här?") > heavy period > nothing logged in 3 days > calm. "Tyngre period" is
  rule-based (`isLowPeriod`: today heavy or 2 of the last 3 days), the signal is AI.
  The support content (`buildSupportFold`, `<details class="support-fold">`) sits inside
  the card, always collapsed by default (`supportFoldOpen`/`supportFoldDay`).
- Settings has two imports: "Importera" **replaces** everything, "Lägg till
  från fil" (`mergeAll`) only adds what is missing and never overwrites.

## Fas 3: egna snabbval, delning, förslag, guide

- `notes` key `tags` = `{ hidden: [id…], custom: [{ id, label, removed? }] }`
  (`tagSettings`, `allTags()`, `visibleTags()`). `MOOD_TAGS` är oförändrad och id:n
  ändras aldrig; borttagna egna val behåller sin etikett (`removed: true`) så gamla
  dagar visar rätt text. Inställningar har kortet "Snabbval".
- `notes` key `helps-share` = `{ on, text }`: delning av "Det här hjälper mig" med
  partnern (kortet "Dela med Lucas"). `partner_overview()` returnerar fältet `helps`
  (sträng eller null); partnervyn visar det bara vid tyngre period.
- Tabellen `feedback` (+ RPC `feedback_done`) skapas av `supabase/fas3.sql`. Hennes
  förslag ligger lokalt i `localStorage` `feedback` (`lsKey`) och skickas av
  `flushFeedback()`; partnern läser dem i `checkPartner()` och markerar dem klara.
  Förslag exporteras inte.
- Partnern kan arkivera förslag (öppna eller fixade): kolumnen `archived_at` + RPC
  `feedback_archive(p_id, p_archived)` från `supabase/feedback-arkiv.sql` (måste köras
  innan appen läser kolumnen). Arkiverade visas i en egen fällbar lista med "Återställ";
  hennes egen lista påverkas inte.
- Kortet "Så funkar appen" (guide) i Inställningar: håll texten i takt med koden
  (t.ex. `MIN_LOGGED_DAYS`, `MIN_GROUP`, 7-dagarsregeln för bortfall, AI-kollens fönster 21–23).

## Fas 4: Fråga din dagbok

- Kort längst ner i Mönster (section k, `#ask-content`, `renderAsk()`), utanför
  `#monster-content` så att chatten inte nollställs när `renderMonster()` ritar om vid synk.
- Chatten finns bara i minnet (`askMessages`, `askToday`, `askBusy`); den sparas aldrig i
  IndexedDB/localStorage och exporteras inte. Frågeknapparna visas bara när chatten är tom;
  "Ny chatt" nollställer. Högst 20 meddelanden (serverns gräns).
- Skickas via `sb.functions.invoke("fraga-dagboken", { body: { today, messages } })` till Edge
  Function `supabase/functions/fraga-dagboken` (svar `{ reply, crisis }`, fel `{ error, message }`).
- Grindar före nätanrop, i ordning: demoläge, partnerläge, offline, ej inloggad. Vid fel ligger
  frågan kvar ("Försök igen").
- Demoläge: svaren är riktiga. Klienten skickar `demo: true` och `rows` byggda från demo-IndexedDB
  (påhittad data; mood, courses, bleeding, snabbval/kartstarter/uppehåll). Servern validerar
  raderna (`validateDemoRows`), hoppar över partnerkollen och läser aldrig databasen. Inloggning
  krävs (utanför demoläget), annars visas en notis. Demoläget synkar/kör checkPartner/pushar
  fortfarande aldrig.
- Guiden "Så funkar appen" har en mening om Fråga din dagbok: håll den i takt med koden.

## Sync (section i)

- Server: one generic table `records (user_id, store, key, data jsonb,
  updated_at, deleted_at)` plus `shares (owner, viewer)` for read-only access.
  Schema and RLS policies live in `supabase/schema.sql`. Sign-ups are disabled;
  app logins are created by hand in the Supabase dashboard.
- `addRecord` stamps `updatedAt`, `dirty = 1` and (medication/bleeding) a `uid`.
  `deleteRecord` is a **soft delete** (`deletedAt` tombstone); `getAll` /
  `getRecord` hide tombstones. Use `_getAllRaw` / `_putRaw` only in sync code.
- Sync key per store: `mood` → `date`, `courses` → `omgangId`,
  `medication`/`bleeding` → `uid` (the local autoIncrement `id` differs per
  device and is never sent).
- `sync()` pulls rows newer than the cursor (server `updated_at`), then pushes
  dirty records. Conflict rule: latest `updatedAt` wins. State lives in
  `localStorage` (`sync-user`, `sync-cursor`, `sync-last`).
- Only the publishable key (`sb_publishable_…`) may be in the repo. Never commit
  a secret key, access token or exported backup.
- Dates: always use `todayISO()` / `isoFromDate()` (local time). Never
  `toISOString().slice(0, 10)` — it is UTC and gives the wrong day in Sweden.

## Notifications, signal and partner mode

Setup steps (VAPID keys, Edge Function, schedule) are in
`supabase/NOTISER-UPPSATTNING.md`.

- The local "Dags att ta escitalopram" notification on app open (`maybeNotifyMorning`) is
  skipped in partner mode.
- **Web Push**: Settings has a "Notiser" card. The constant `VAPID_PUBLIC_KEY`
  in `index.html` is empty until push is set up (the card then says so); only
  the public key may live in the repo. Subscriptions are upserted into the
  `push_subscriptions` table (endpoint, p256dh, auth); logging out removes the
  device's subscription. `sw.js` has `push` and `notificationclick` handlers;
  the payload is JSON `{ title, body, view }`, and a click focuses the app and
  posts `{type: "open-view", view}` (or opens `./#view`), handled by
  `openViewByName`. On iPhone push only works from the home-screen app.
- **Signal**: `notes` key `signal` = `{ date, dags, sakerhet, liknar, text,
  text_partner }`, written server-side by the Edge Function
  `supabase/functions/daglig-koll` and synced down like any note. Idag shows
  the signal ("Känner du igen det här?") inside the "Läget just nu" card
  (`buildLage`) when it is at most two
  days old, no course is active and "Inte nu" has not been pressed
  (`localStorage` `signal-dismissed`).
- **Partner mode**: if the logged-in user is a `viewer` in `shares`,
  `checkPartner()` fetches a limited overview via the RPC `partner_overview()`
  (a level per day, medication days, courses, `text_partner`) — never notes,
  tags or individual scores. The partner view itself now shows only: a short
  "Idag" card ("Loggat idag ✓" + today's level: heavier / okay / good; or "Inte
  loggat idag än." + the last logged day before today and its level; an ⓘ on
  the status line shows timestamps: `last_mood` = {date, logged_at (her
  `updatedAt`), synced_at (server `updated_at`)} from `partner_overview()`
  (`supabase/partner-tid.sql`) and `fetchedAt` set by `checkPartner()`),
  a "Tabletten" card (`courseRhythm()`: ongoing course day N, or days since the last
  course, the usual gap and "om ungefär N dagar"/"nu brukar det vara dags", plus the latest
  AI check when the signal card is not shown), the
  signal card (`text_partner`) and the shared "helps" card (heavier period only),
  plus her feedback. Medicine, 7-day trend/bars and the month calendar were removed
  from the UI; the RPC still returns them (trimming `partner_overview()` is a
  possible later SQL change). Body class `partner` swaps the tab bar for one
  "Översikt" tab (`view-partner`, `renderPartner`). Nothing goes into
  IndexedDB; the "helps" card has "Arkivera", which hides it on his device until
  her text changes (`localStorage` `partner-helps-hidden` = the hidden text). The
  signal push to the partner already exists in `daglig-koll` (`viewersOf`); it only
  needs his push subscription. The overview is cached in `localStorage` (`partner-user`,
  `partner-cache`) for offline use, and `sync()` is skipped while in partner mode.

## Demo mode (developer)

- `localStorage` `dev-demo` = `"1"` turns on demo mode (`DEMO_MODE`). It uses a
  **separate IndexedDB** (`antonia-dagbok-demo`) filled by `seedDemo()` with ~60
  days of made-up data, never syncs (`sync()`/`scheduleSync()` return early),
  never runs `checkPartner()` (so `body.partner` is never applied), and does
  not subscribe to push. A banner "Demoläge – påhittad data" with "Avsluta" is
  shown (`body.demo`).
- Settings has an "Utvecklare" card (visible in partner mode or demo mode) with
  "Visa hennes app (demo)", "Avsluta demo" and "Återställ demodata".
- `partner_overview()` also returns `areas7` = `{ kanslor, kropp, somn, logged }`:
  aggregated 7-day averages per area (1–5 heaviness scale, one decimal, null if
  none) and the number of logged days. Never per-day area values (that would leak
  single ratings). The partner view no longer displays them (kept in the RPC only).
- The Edge Function `daglig-koll` runs `claude-sonnet-5-5` at effort medium.

## Critical gotchas

- **Bump `CACHE_NAME` in `sw.js`** (`-v1` → `-v2` …) on *every* change to a
  precached file, or the old cached version keeps being served.
- **iOS requires a secure context** (https or localhost) for the service worker
  to activate. Over plain LAN `http://192.168.x.x` the app still installs and
  IndexedDB works, but offline caching does not. Test real offline via an https
  tunnel (`npx cloudflared tunnel --url http://localhost:8000`) or a static host.
- When bumping DB schema, increment `DB_VERSION` and add stores/indexes inside
  `onupgradeneeded` (guard with `objectStoreNames.contains`).

## Commands

```bash
# Serve locally (service worker works on localhost)
python3 -m http.server 8000      # then open http://localhost:8000

# Regenerate app icons (pure stdlib, no deps) into ./icons
python3 gen_icons.py
```

There is no test suite or linter. Manual verification: DevTools → Application
(manifest loaded, service worker "activated", DB `antonia-dagbok` has 4 stores),
then exercise export/import in the Settings (Inställningar) view.
