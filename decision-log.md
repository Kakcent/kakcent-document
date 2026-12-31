# Decision log

Architecture and product decisions (ADRs). The table gives the current state; the
sections below hold the reasoning for the decisions that needed one.

**Statuses.** _Accepted_: decided, and the code follows it. _Paused_: deliberately on
hold. _Open_: not decided. A new decision gets the next number and is added in the same
pull request as the code that implements it. Decisions are not deleted; a replaced one is
marked _Superseded by ADR-nnn_.

Last reviewed against the code: 28 December 2026 (version 1.0.0 and the changes after it).

| ID      | Topic                        | Decision                                                                                                                                                                                                      | Status   | Still open                                       |
| ------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ------------------------------------------------ |
| ADR-001 | Application architecture     | One Next.js application on Supabase; no separate backend service.                                                                                                                                             | Accepted | None                                             |
| ADR-002 | Sign-in and isolation        | Supabase Auth with email and password or Google. Access is checked on the server and again by row-level security on every user table.                                                                         | Accepted | None                                             |
| ADR-003 | USD and KHR                  | Exact whole minor units; currencies are never summed; estimates use the user's own or a daily market rate. [Detail](#adr-003-usdkhr-monetary-representation)                                                  | Accepted | Terms of the market-rate provider                |
| ADR-004 | AI                           | The app calculates every figure. Two optional Google Gemini steps, both off by default: choosing which question was asked, and reading a phrase or slip into a draft. [Detail](#adr-004-ai-model-integration) | Accepted | Khmer quality, paid tier for real users          |
| ADR-005 | Offline entries              | A queue that needs no setup, for expenses and income, with safe replay and optional encryption. [Detail](#adr-005-offline-queue)                                                                              | Accepted | Whether transfers should queue                   |
| ADR-006 | Background jobs              | One worker called every 10 minutes by Supabase Cron; Web Push and Resend, each optional. [Detail](#adr-006-background-jobs-and-notification-delivery)                                                         | Accepted | How long to keep old notifications and job logs  |
| ADR-007 | Brand                        | Khmer-first identity, blue pig logo, steel blue and teal interface. [Brand identity](brand-identity.md)                                                                                                       | Accepted | A vector version of the logo                     |
| ADR-008 | Scope                        | FR-01 to FR-15 stay in the specification, and are delivered in stages.                                                                                                                                        | Accepted | Voice benchmark                                  |
| ADR-009 | Transfers between currencies | Store the rate implied by the two amounts entered. [Detail](#adr-009-cross-currency-transfer-rates)                                                                                                           | Accepted | None                                             |
| ADR-010 | Language in the address      | `/km` and `/en`, Khmer by default. [Detail](#adr-010-locale-in-the-url)                                                                                                                                       | Accepted | None                                             |
| ADR-011 | Branches                     | `main` is live, `develop` is integration. [Git workflow](git-workflow.md)                                                                                                                                     | Accepted | A GitHub ruleset to enforce it                   |
| ADR-012 | Slip pictures                | Kept with the entry in a private bucket, visible to the owner only. [Detail](#adr-012-slip-pictures-in-storage)                                                                                               | Accepted | How long to keep them                            |
| ADR-013 | Profile photos               | One private file per user, uploaded or copied from Google. [Detail](#adr-013-profile-photos)                                                                                                                  | Accepted | None                                             |
| ADR-014 | Speed between pages          | Reuse visited pages for up to three minutes and run next to the database. [Detail](#adr-014-speed-between-pages)                                                                                              | Accepted | None                                             |
| ADR-015 | What counts as spending      | Corrections do not count; future entries wait; deleting an expense deletes its change. [Detail](#adr-015-what-counts-as-spending)                                                                             | Accepted | None                                             |
| ADR-016 | Capture first, check later   | Photos and spoken words are kept at once, read in the background and confirmed together. [Detail](#adr-016-capture-first-check-later)                                                                         | Accepted | Accuracy on real slips and voices; a paid reader |
| ADR-017 | One Add screen               | Entries are added and checked on `/capture` only; other pages link to it. [Detail](#adr-017-one-screen-to-add-and-check)                                                                                      |
| ADR-018 | Daily briefing               | Fixed rules choose what matters and the app fills in the figures of sentences written in advance; no model is called. [Detail](#adr-018-daily-briefing-in-prepared-sentences)                                 |

## ADR-003: USD/KHR monetary representation

**Context.** FR-04 requires exact arithmetic, preserved original currency, stored conversion rates and explicit rounding. JavaScript floats and PostgreSQL `float` are unsuitable for money.

**Status.** Accepted and implemented.

**Decision (implemented in `src/lib/money` and `supabase/migrations`).**

1. Amounts are stored as `bigint` _minor units_: **USD in cents (2 decimals), KHR in whole riel (0 decimals)**. Sub-riel input is rejected; "100.00 KHR" is accepted as 100.
2. Every transaction carries its own `currency`, which must equal the account currency (enforced by a database trigger).
3. **USD and KHR are never summed together in the ledger.** Balances, totals and dashboard figures are reported per currency. The profile's display currency is used only for the labelled estimates described in point 6.
4. Conversion uses an explicit rate (decimal string, 1 major unit of source = `rate` major units of target), an explicit rounding mode, and **round-half-even (banker's rounding) by default**. Rates are tagged `historical | configured | live | implied`.
5. Direction is carried by the transaction `kind`; amounts are always positive.
6. **Display rates (implemented in `src/lib/fx`, `src/features/fx` and migration `20261206000040_fx_rates.sql`).** One pair exists, 1 USD = _rate_ KHR, with two sources in priority order:
   - `configured`: a rate the user sets in Settings (`fx_user_rates`, bounded 1,000 to 20,000).
   - `live`: the latest daily market rate, fetched server-side by the scheduled worker (`/api/jobs/run`, at most one successful fetch per UTC day, upsert per pair and day into `fx_rates`) from the free, key-less endpoint `https://open.er-api.com/v6/latest/USD` (`rates.KHR`), overridable with `FX_RATE_URL`. The answer is validated with Zod and the same sanity bounds. A market rate older than 3 days is flagged as old; older than 30 days it is not used.
   - No rate available, or the migration not applied: per-currency totals only, exactly as before.

   A display rate only produces _estimates_ in the display currency (net worth on Accounts and the dashboard, a combined month total in Reports, a combined year of spending in Insights). Every converted figure shows "≈" with the rate, its source and its date, and is computed in exact minor units with `decimal.js` and round-half-even (KHR to USD divides by the rate). Per-currency figures stay primary, the ledger is never converted, and stored transfer rates (`implied`, ADR-009) are untouched.

| Rate tag     | Meaning                                                       | Status                                                                    |
| ------------ | ------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `implied`    | Derived from the two amounts of a transfer and stored with it | Implemented (ADR-009)                                                     |
| `configured` | Set by the user in Settings; wins over `live`                 | Implemented                                                               |
| `live`       | Daily market rate from the provider                           | Implemented                                                               |
| `historical` | A past rate applied to a past period                          | Not used: period estimates convert at the current display rate and say so |

**Consequences.** No floating point in storage or totals; formatting is the only place a float appears, derived from the integer. Introducing a third currency requires only a new entry in the currency table and enum, plus a rate pair. The app depends on a third-party endpoint with no service guarantee, so a failed fetch is recorded in the job run, retried at most hourly, and the last stored rate keeps being used (and aged) meanwhile. Estimates of past periods use today's rate, so they move when the rate moves.

## ADR-004: AI model integration

**Status.** Google Gemini is the only AI service since 2026-12-28. It replaces the generic
OpenAI-compatible gateway (FreeLLMAPI) chosen on 2026-12-11. It stays off by default; no model
is called by the running application in its default configuration.

**Context.** FR-08 and FR-09 describe an assistant and voice features. The fixed rules
from the SRS are that monetary totals come from deterministic calculations and never from
model arithmetic, that the assistant only reads data the user is authorized to see, and
that data sent to a provider is minimized.

**What exists (`src/features/assistant`).**

1. `intent.ts` maps a question in English or Khmer to a request: one of a fixed list of read intents
   (balance, spending, category, search, comparison, bills, budgets, goals, allowance,
   affordability, briefing and others), with a period, a category or words to look for in the notes.
   A period is today, yesterday, this or last week, month or year, or a named month; "week" is the
   last seven days. Keyword rules, no network call. `follow-up.ts` reads a question that leans on
   the one before (see "Follow-up questions" below).
2. `answers.ts` and `answers-planning.ts` build the answer from the user’s own rows, read
   through the normal RLS-protected queries. Every amount is computed in application code.
3. `classify.ts` can ask Gemini to fill in the same request, through `src/lib/ai/gemini.ts`, the one file
   that calls it. It runs only when `GEMINI_ENABLED` is exactly `true` and `GEMINI_API_KEY` is
   set, then for every user without asking (see "Automatic" below). The question, today's date and the names of
   the user's expense categories are sent, and for a follow-up what the question before was about, never ledger data. The reply is accepted only if the intent and period are
   allowed, the category is the user's and the words to search are in the question; a failed,
   rate-limited or unusable reply, or none within 8 seconds, falls back to the local matcher.
4. Voice uses the browser’s own speech recognition and synthesis (`src/components/voice`), except
   while Gemini is on (see "Voice with Gemini" below).
5. **AI capture**, so that recording can be by voice or by a picture instead of typing.
   `readEntryWithAiAction` (`src/features/transactions/ai-actions.ts`) sends a phrase, a recording
   or a picture shrunk in the browser, with the user's category names and currencies, and asks for
   one JSON draft for a picture, or up to ten for words. `parseDraftReply` and `parseDraftReplies`
   (`ai-draft.ts`) trust none of it: the amount must parse
   exactly in its currency through `lib/money`, the currency must be one the user has an account
   in, the category must be one of theirs, an implausible date is dropped. The draft only fills an
   item under To check. It needs only the server switch. When Gemini fails, words and pictures are read on the device.

**Rules.** The model never computes an amount and never sees ledger rows, balances or
account names. In the assistant it never states an amount at all. In capture it may
copy an amount written on a slip or said in a phrase, which is then validated and
shown to the user to confirm; totals stay application code. New assistant abilities are
added as deterministic intents. No provider SDK is added:
Gemini is called with `fetch`.

**Voice with Gemini.** With Gemini on, the Add screen records up to 20 seconds instead of
using the browser's speech service. The recording stays on the device until Gemini has understood
it, then it is deleted; only the words and the draft are stored. While Gemini is busy or over its
limit it is tried again later, and after a day it is handed to the user. In the assistant the recording becomes the text of the question; when that fails, the browser's speech service is used from then on.

`gemini-3.1-flash-lite` listens: with the app's instructions it understood all four Khmer and mixed test phrases (computer-made voices) in about 1.5 seconds. When it is busy or over its limit, `gemini-3.6-flash` stands in. The free tier allows that second model only 20 requests a day for the whole app, seen in December 2026.

**Automatic (December 2026).** The first version asked each user with a checkbox on the Add screen and
in the assistant. It was removed: people should only have to use the app. The Help page says what is
sent and that Google may use it. The cost of this choice is that the server owner alone decides, so
Gemini must stay off on a public site while the key is on the free tier, whose terms forbid personal
data.

**Reading instructions.** Pictures, phrases and recordings each have their own rules
(`ai-draft.ts`), and the reply must follow a schema that holds only the user's own currencies and
categories. Receipts: the final total, never a subtotal, tax, cash received or change; a total
that is cut off is left empty. Notes are cleaned of phone, account and transaction numbers.

**Models and first measurements (2026-12-28).** All on made-up samples, far too few to state an
accuracy; real slips and voices still have to be tested.

| Task                 | Model                   | Result                                                                                                                                                      |
| -------------------- | ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pictures and phrases | `gemini-3.5-flash-lite` | Amount and date right on 10 of 10 receipts and invoices (9 of 10 with the earlier instructions); about 1 second. Khmer shop names were sometimes misspelled |
| Voice                | `gemini-3.6-flash`      | Both Khmer phrases word for word, about 15 seconds. The faster model misheard one of them                                                                   |

**Questions and several entries (2026-12-28).** `gemini-3.5-flash-lite` read all 8 test questions and
all 4 test phrases as intended, in English and Khmer, in 1 to 5 seconds. Made-up samples again.

**Follow-up questions (2026-12-31).** "And last month?", "what about transport?" or "ចុះខែមុនវិញ?" keep
what the question before was about and change only what they name. The browser sends back how that
question was read (tool, category or shop, period) and the server checks it like any other input.
Gemini gets the same, never the answer or an amount. Without Gemini the app reads follow-ups itself.
In a check with 12 made-up follow-ups, `gemini-3.5-flash-lite` read 11 as intended, mostly in 1 to 4
seconds. For "the week before that" it chose the wrong week, which led to the next rule.

**A time that cannot be shown (2026-12-31).** Some times are not a period the app can answer for: two
weeks ago, the last 7 days, a weekday, a date, next month. The answer is then the help text, also when
Gemini picked a period (`onlyForItsTime` in `intent.ts`). No figures are better than figures for
another time.

**Reading benchmark (2026-12-31).** `tests/benchmark` holds 70 phrases in Khmer, English and both, and
20 pictures of 10 made-up slips, each clean and as a photo. `npm run benchmark` scores the app's own
reader and costs nothing. `npm run benchmark:gemini` uses the key and keeps the answers, so a second
run asks only what is missing. A wrong amount counts as worse than an empty one, because an empty one
is noticed. The report never fails a build.

| Reader                           | Amount right    | Amount wrong | Nothing to correct |
| -------------------------------- | --------------- | ------------ | ------------------ |
| Own reader, phrases              | 99% (69 of 70)  | 0%           | 84%                |
| Own reader, slips                | 90% (18 of 20)  | 0%           | 80%                |
| `gemini-3.5-flash-lite`, phrases | 100% (69 of 69) | 0%           | 91%                |
| `gemini-3.5-flash-lite`, slips   | 100% (20 of 20) | 0%           | 95%                |

Gemini gave no answer to one phrase, which is not counted. These scores flatter the app's own reader:
its weak spots were found and fixed with the same set, and every sample is made up. They show whether a
change makes reading better or worse, not how accurate it is for real users.

**Limits of the free tier.** Google may use what is sent to improve its products, and people may
read it. Its terms forbid personal data on the unpaid service and forbid use in apps likely to be
used by people under 18. So the free key is for demonstrations and tests with made-up data, and
Gemini stays off on the public site. Real users would need the paid tier and a review of the age
rule.

**Still to do:** measure real slips and real voices, especially in Khmer, and measure the choice of
the assistant's tool with a larger fixed set of questions.

## ADR-005: Offline queue

**Context.** FR-14 asks for offline capture, a local queue with retry, idempotent synchronisation, conflict visibility and a clear line between pending and confirmed entries. The first implementation only queued after the user created a passphrase-encrypted vault in Settings, and the passphrase had to be re-entered after every reload. In practice nobody set it up, so offline entry did not work when it was needed.

**Status.** Accepted and implemented.

**Decision (implemented in `src/features/offline`).**

1. **Default, no setup.** For every signed-in user, an expense or income entry that cannot reach the server (device offline, or the request fails at the network level) is saved to IndexedDB (`kakcent-queue-v1`) and sent automatically on app start, when the connection returns, and on "Sync now".
2. **Idempotent replay.** A queued entry is stored under the idempotency key generated when the form opened and is always sent with it. The server answers a repeat with `duplicate`, which the queue treats as success, so a lost response or two tabs replaying can never record an entry twice.
3. **Refused entries are parked, not dropped.** `validation`, `not_found` and `conflict` answers mark the entry "needs attention"; it is never retried automatically and stays until the user retries or discards it. Temporary server failures are retried on later runs and parked after 5 attempts. A network failure or a missing session stops the run and leaves entries pending.
4. **Per user, per device.** Every entry carries the user id. Reads and replays filter on it, and the sync action (`syncQueuedEntryAction`) refuses to write unless the session belongs to that same user, so another account on the same device can neither see nor send them. The queue is not synchronised between devices.
5. **Sign-out.** Sign-out is held back with a warning while entries are waiting; the user either cancels and syncs, or confirms and the entries are deleted. Sign-out is refused while offline. Account deletion and "Clear offline data" remove everything.
6. **Optional encryption ("extra protection").** The passphrase vault (AES-GCM, key derived with PBKDF2, key held in memory only) remains as a setting. Turning it on or off moves the queued entries between the two stores, writing to the target before removing from the source, so a switch cannot lose an entry. While the vault is locked, entries cannot be queued or synced and the user is told so.
7. **Scope.** Transfers and expense-with-change entries write two ledger rows atomically and stay online-only, with a clear message. Pending entries are shown apart from confirmed ones and are not counted in balances or totals.

**Privacy trade-off.** The default queue stores pending entries (amount, category, note, date) and the user's account names **unencrypted** in the browser's storage. Anyone with access to the unlocked device and browser profile can read them. This was accepted because the alternative was an offline feature that needed setup before the moment it was needed; the exposure is limited to entries not yet synced, on one device, and ends at sync or sign-out. The Settings panel states this in plain words and offers the encrypted mode. A shared device is the case where the trade-off is worst; the mitigation is the sign-out rule and the encrypted mode, not secrecy.

**Consequences.** Offline entry works on first use. The queue rules are pure functions (`queue-core.ts`) tested without a browser; IndexedDB and the vault are thin adapters. The standalone offline page (`public/offline.html`) writes the same database through `public/offline-store.js`, so the database name, version and store names are a contract between that script and `plain-store.ts`.

## ADR-006: Background jobs and notification delivery

**Context.** FR-13 asks for scheduled briefings, bill reminders, budget alerts, recurring-payment notices, user-controlled preferences, and delivery status with retries. The in-app inbox (`public.notifications`, written by `schedule_notifications()` and `run_recurring_rule()`) already existed; nothing left the app. Both push and email were wanted.

**Status.** Accepted and implemented.

**Decision (implemented in `src/features/notifications/delivery`, `src/app/api/jobs/run`, `public/sw.js`, migration `20261206000050_notification_delivery.sql`).**

1. **One worker, PostgreSQL state, scheduled by Supabase.** The scheduler is Supabase Cron: migration `20261211000060_supabase_cron.sql` enables `pg_cron` and `pg_net` and schedules `kakcent-run-jobs` every 10 minutes. Each tick runs `trigger_scheduled_jobs()`, which reads the app URL and `CRON_SECRET` from Supabase Vault (`kakcent_app_url`, `kakcent_cron_secret`) and posts to `/api/jobs/run`; with either value missing the tick does nothing. `scheduler_status()` tells an administrator whether it is configured, when it last ticked and what the worker answered, without revealing the URL or the secret. This works on every hosting plan. `vercel.json` keeps one daily call and `.github/workflows/run-jobs.yml` (off unless enabled) stays as a manual fallback; the route is idempotent, so overlapping callers do no harm. See [deployment.md](deployment.md#3-scheduler). Each run posts recurring entries, creates notices, then delivers. No queue service: job runs, notices and deliveries are rows.
2. **Push is standard Web Push with VAPID** (`web-push`), no third-party push service. A device row (`push_subscriptions`) holds the endpoint and keys, readable only by its owner; the endpoint is unique and moves to whichever account enabled push on that device last. A 404 or 410 from the push service deletes the device.
3. **Email is Resend over its HTTPS API** with `fetch`, no SDK: one plain HTML part and one text part, in the user's language, with an idempotency key per delivery.
4. **Each channel is optional.** Missing or malformed environment values turn that channel off; the app builds and runs with neither, Settings says the channel is not configured, and the inbox is unchanged.
5. **Preferences.** `profiles.notifications_enabled` stays the master switch. Under it, `notification_preferences` holds in-app / push / email per notice kind. No row means the defaults: **in-app on, push on, email off**. Messages from Kakcent (admin announcements) cannot be hidden from the inbox.
6. **Delivery tracking and retries.** `notification_deliveries` has one row per notice and outside channel (`pending`, `sent`, `failed`, `skipped`, attempts, last error, next attempt). The worker queues rows for notices of the last two days, claims a bounded batch with `for update skip locked` and a ten-minute claim, and records every outcome. Temporary failures (network, 408, 429, 5xx) are retried after 5 min, 30 min, 2 h and 6 h, five attempts in all; other rejections fail at once. A notice that was already read in the app, is older than 48 hours, or belongs to a suspended account is skipped. A run handles deliveries in batches of 25, up to 1,000 or 45 seconds; the rest wait for the next run.
7. **Content.** Titles and text are built on the server from the notice payload only, in Khmer or English from the profile. An email may state the amount; a push never does, because it can appear on a locked screen. The service worker only displays what it receives and opens the localized page.

**Consequences.** A row in a final status is never claimed again, so a normal run cannot send twice. The remaining window is a worker that dies after sending and before recording: the claim expires and the item is sent again, which the push tag (the second replaces the first on the device) and Resend's idempotency key absorb. A notice pushed to several devices counts as sent when any device accepts it, so one unreachable device does not cause repeats on the others. Per-item failures are stored on the delivery row and listed on the job run, which is then marked failed; the admin jobs page shows seven-day delivery counts. Rotating the VAPID keys disconnects every enabled device, so the key pair must be kept. iOS delivers push only to the installed app (16.4 or later).

## ADR-009: Cross-currency transfer rates

**Status.** Accepted and implemented.

**Context.** Users move money between USD and KHR accounts at whatever rate the bank, exchange booth or wallet actually applied. That rate often differs from any published one.

**Decision (implemented in `public.create_transfer()`).** For a transfer between accounts of different currencies the user enters **both** the amount sent and the amount received. The database derives `fx_rate = received_major / sent_major`, stores it on the transfer with `rate_source = 'implied'`, and writes both legs atomically. Same-currency transfers must move equal amounts and store no rate. A caller may pass an explicit rate and source instead; the implied rate is the default.

**Consequences.** Historical calculations always have the true rate that was applied, satisfying FR-04 "store conversion rates used for historical calculations". The transfer form offers the current configured or live rate (ADR-003) as a suggestion beside the last-used rate; the user-confirmed amounts stay authoritative and the stored rate is still the implied one.

## ADR-010: Locale in the URL

**Context.** The app is Khmer-first and bilingual (FR localization). Next.js 16 Cache Components prerender a static shell per route; anything that reads cookies or headers must stream behind Suspense and cannot be part of that shell.

**Status.** Accepted and implemented.

**Decision (implemented in `src/i18n`, `src/app/[locale]`, `src/proxy.ts`).** Every page lives under a `[locale]` root segment with values `km` and `en`; `km` is the default. The proxy redirects prefix-less requests using the saved locale cookie or `Accept-Language`, and the cookie is only a preference hint. Pages read the locale from `next/root-params`, so layouts and shells prerender fully for both locales.

**Consequences.** Links are shareable in a specific language, both locales are statically prerendered, and no layout blocks on request data. The profile's preferred language is applied by redirecting to the matching prefix after login or when it is changed in settings. The cost is a prefix on every URL, including the default locale.

## ADR-012: Slip pictures in storage

**Context.** FR-11 treated a slip as evidence for one moment: the picture was read on the device and discarded when the entry was saved. With capture by picture as the main way to record, the picture became worth keeping.

**Status.** Accepted and implemented.

**Decision (implemented in migration `20261211000070_receipts.sql`, `src/features/transactions/receipts.ts` and `receipt-actions.ts`).**

1. A private bucket `receipts`, JPEG only, 2 MB per file. The picture is shrunk in the browser (longest side 1600px) before upload.
2. Path `<user id>/<transaction id>.jpg`. Storage policies let a signed-in user read, add, replace and remove only objects under their own folder. Administrators get no policy: a slip can show names and account numbers.
3. `transaction_receipts` links one picture to one entry. A row can only be written by the owner, for an entry that is theirs, with exactly that path (a check constraint).
4. The picture is uploaded with the user's own session, so the policies decide and not application code. Since [ADR-016](#adr-016-capture-first-check-later) it is uploaded with the capture, before the entry exists, and the capture's id becomes the entry's id. Without a connection it waits on the device.
5. Viewing uses a signed URL that expires after 60 seconds; nothing is public.
6. Deleting an account (by the user or by an administrator) removes the files through the Storage API first, then the rows go by cascade. The data export lists the stored pictures.

**Consequences.** Kakcent now holds images that may contain personal data of the user and of the people they paid; that is a larger privacy responsibility than before and belongs in the privacy notice. A soft-deleted entry keeps its picture until the account is deleted. Storage counts against the Supabase plan (about 200 to 400 KB per picture).

## ADR-013: Profile photos

**Context.** People asked for a photo on their profile, and Google users already have one.

**Decision (migration `20261224000090_avatars.sql`, `src/features/profile/avatar.ts`).**

1. A private bucket `avatars` with one file per user, `<user id>/avatar`, 512 KB at most. The
   picture is cropped and shrunk in the browser first.
2. Each user manages only their own file. Administrators can see photos, to recognise people in
   the user list. Photos are served by `/api/avatar/[id]` after a session check.
3. A Google photo is copied by the server at each Google sign-in, unless the user uploaded or
   removed one. Only Google's own picture addresses are accepted. Visitors never load a picture
   from Google.

**Consequences.** Without the migration the app still works and shows initials.

## ADR-014: Speed between pages

**Context.** Every switch between pages loaded again, and each page makes several database
calls. The app ran in the United States while the database is in Singapore.

**Decision.** `vercel.json` runs the app in Singapore. `staleTimes` in `next.config.ts` lets the
browser reuse a visited page for up to 180 seconds, and every action that changes data clears
those copies at once.

**Consequences.** Returning to a page is immediate. A change made on another device, or by the
scheduler, can take up to three minutes to appear.

## ADR-015: What counts as spending

**Decision.**

- A reconciliation adjustment changes the balance, and is left out of spending, income, budgets
  and reports.
- An entry dated after today does not change today's balance.
- Deleting an expense that was paid with change also deletes the change, and undo brings both
  back.

**Consequences.** Reports can differ from the change in balance by the size of the corrections.

## ADR-016: Capture first, check later

**Context.** The main use of Kakcent is to snap a slip or say a spend in seconds and to check the
whole day in one minute. The first version made the user wait for the reading and complete a form
for every entry. There is no budget for a paid reading service.

**Decision (migration `20261225000110_captures.sql`, `src/features/captures`).**

1. A photo or phrase becomes a row in `captures`, separate from `transactions`, so nothing counts
   in a balance, budget or report before the user confirms it.
2. It is written to the device first, then sent. Its id is made on the device and becomes the id of
   the entry, so sending or confirming twice changes nothing and the picture never has to move.
3. Pictures are read by Tesseract on the device while Kakcent is open, one at a time, for at most
   60 seconds each. A browser cannot do this after the app is closed; reading continues at the next
   visit.
4. **A doubtful amount is left empty.** A total must be labelled or be the only sum of money, and
   two readings of the picture must agree. The user types it with the picture beside the field.
5. Voice uses the browser's speech service, or Gemini when it is on. Every attempt ends in words or in a message, and the
   same words can be typed.
6. The scheduler sends an evening reminder, at the user's own time, only when something waits.
7. The reading step has one interface (`draft.ts`), which the optional Gemini reader also uses, so
   the reader can change without changing the screens or the database.
8. **One phrase can hold several entries.** Each is a row in `captures` of its own. The ids of the
   others are worked out from the id of the first (`entries.ts`), so sending or reading again
   creates nothing twice. A phrase with two prices that cannot be told apart is one item without an
   amount. A picture is always one entry.
9. **The date that was read is used** at the time of day of the capture, when it is before the
   capture and at most 31 days back. An older or future date is more likely a misreading, so the
   day of capture stays.

**Consequences.** There is no running cost. Free reading will leave some amounts for the user, and
its accuracy has so far been measured only on made-up slips, not on real ones ([ADR-004](#adr-004-ai-model-integration), "Reading benchmark"). The device's reader takes a slip for income only when
it clearly says that money came in; that wording has not been tried on real bank slips. Browser speech in
Khmer depends on the phone. Items that are never confirmed stay under To check.

## ADR-017: One screen to add and check

**Context.** An entry could be started from "Quick add", "Detailed", "From slip" and "Snap or
speak", in different places, with two microphones that behaved differently. Checking had a page of
its own. Users felt they had two pages for one task.

**Decision.** `/capture` is the only place to add an entry, and the list to check is on the same
page. Every other page links there with one "Add entry" button. The keypad and the full form
open as dialogs on that page only. `/check` and `/transactions?add=` redirect, because reminders and
installed shortcuts already point to them. The rule is in [design-system.md](design-system.md),
section 7.

**Consequences.** Typing from Home on a computer takes one more click than before. The installed
"Add expense" shortcut still opens the keypad directly.

## ADR-018: Daily briefing in prepared sentences

**Context.** FR-05 asks for a concise daily overview with a relevant insight, and FR-09 for one that can
be heard. A language model could write it each morning, but it would need the user's figures, could
state a wrong one, would cost money or need the free tier that forbids personal data, and would fail
whenever the service is busy.

**Decision (`src/features/dashboard/briefing.ts`).**

1. Fixed rules over the recorded figures find what matters and rank it: a budget that is over or will
   not last, a bill, no entries for some days, an unusually large entry, a week with much higher or
   lower spending, and a savings goal that is nearly reached. At most three are shown, one of each kind.
2. Each has three wordings in Khmer and in English in the message files. The app fills in every name
   and figure.
3. The sentences were drafted once with Gemini from made-up situations (`scripts/draft-briefing.mjs`)
   and edited by hand. The running app calls no model for the briefing and sends nothing.
4. A button reads it aloud with the browser's speech service.

**Consequences.** It costs nothing, works without Gemini and never states a figure the app did not
calculate. It can only say what a rule exists for; a new kind of insight is a new rule and new
sentences. The Khmer sentences still have to be checked by a Khmer speaker, and Khmer speech depends on
the device.
