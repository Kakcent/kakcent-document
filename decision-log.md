# Decision log

Architecture and product decisions (ADRs). The table gives the current state; the
sections below hold the reasoning for the decisions that needed one.

**Statuses.** _Accepted_: decided, and the code follows it. _Paused_: deliberately on
hold. _Open_: not decided. A new decision gets the next number and is added in the same
pull request as the code that implements it. Decisions are not deleted; a replaced one is
marked _Superseded by ADR-nnn_.

Last reviewed against the code: 2026-12-11.

| ID      | Topic                                     | Decision                                                                                                                                                                                                                                                                                                                                                                                                 | Status                                                                                            | Still open                                                                                                                 |
| ------- | ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| ADR-001 | Application architecture                  | Next.js 16 full-stack modular monolith on Supabase; no separate backend service.                                                                                                                                                                                                                                                                                                                         | Accepted, implemented                                                                             | Hosting plan and scheduler (see ADR-006)                                                                                   |
| ADR-002 | Auth and isolation                        | Supabase Auth, authorization re-checked on the server, Row Level Security on every user table.                                                                                                                                                                                                                                                                                                           | Accepted, implemented for email and password, account deletion and data export                    | Google sign-in is coded and switched off until it is verified                                                              |
| ADR-003 | USD/KHR money                             | Exact integer minor units, explicit rounding, currencies never summed; display estimates from a configured or daily market rate. [Detail](#adr-003-usdkhr-monetary-representation)                                                                                                                                                                                                                       | Accepted, implemented                                                                             | Confirm the market-rate provider (open.er-api.com) and its terms before launch                                             |
| ADR-004 | AI model integration                      | The assistant is deterministic: a local matcher maps a question to a fixed read intent and application code computes every figure. Two optional model steps go through a FreeLLMAPI gateway (owner decision, 2026-12-11), both off by default: picking the assistant's intent, and reading a spoken phrase or slip picture into a draft entry the user confirms. [Detail](#adr-004-ai-model-integration) | Accepted (owner) for the gateway; off by default                                                  | Where the gateway is hosted; privacy and retention terms of the free providers behind it; Khmer quality; evaluation method |
| ADR-005 | Offline sync                              | Zero-setup local queue for expense and income, idempotent replay, refused entries kept visible, optional passphrase encryption. [Detail](#adr-005-offline-queue)                                                                                                                                                                                                                                         | Accepted (owner), implemented                                                                     | Whether transfers should ever queue                                                                                        |
| ADR-006 | Background jobs and notification delivery | Job state in PostgreSQL, one HTTP worker (`/api/jobs/run`) called every 10 minutes by Supabase Cron (`pg_cron` + `pg_net`), Web Push with VAPID and email through Resend, each optional. [Detail](#adr-006-background-jobs-and-notification-delivery)                                                                                                                                                    | Accepted (owner), implemented; verified on the local stack, not yet applied to the hosted project | Vault values on the hosted project; amounts on the lock screen                                                             |
| ADR-007 | Brand system                              | Khmer-first identity. The blue tech pig logo was approved by the owner on 2026-12-06. On 2026-12-11 the owner asked for the same look as Finora, so the UI palette (steel blue, teal, zinc greys) and the phone navigation now follow Finora; the logo keeps its own blues. Colours are in the code as tokens ([brand-identity.md](brand-identity.md), [design-system.md](design-system.md)).            | Accepted, implemented                                                                             | Font licence check for Kantumruy Pro and Geist Mono; a vector master of the logo (only a PNG exists)                       |
| ADR-008 | Release slicing                           | FR-01 to FR-15 stay in the SRS; delivery is staged (status per requirement in the SRS).                                                                                                                                                                                                                                                                                                                  | Accepted                                                                                          | Which features make the first public release; voice benchmark; FR-15 stays conditional                                     |
| ADR-009 | Cross-currency transfer rates             | Store the rate implied by the two entered amounts. A configured or market rate may be offered as a suggestion only. [Detail](#adr-009-cross-currency-transfer-rates)                                                                                                                                                                                                                                     | Accepted, implemented                                                                             | None                                                                                                                       |
| ADR-010 | Locale routing                            | Locale is a URL prefix (`/km`, `/en`), Khmer default. [Detail](#adr-010-locale-in-the-url)                                                                                                                                                                                                                                                                                                               | Accepted, implemented                                                                             | None                                                                                                                       |
| ADR-011 | Branch model                              | `main` is production, `develop` is integration, work happens on short-lived branches merged by squash ([git-workflow.md](git-workflow.md)). Replaces the earlier single-branch GitHub Flow proposal.                                                                                                                                                                                                     | Accepted (owner)                                                                                  | Branch protection must be switched on in GitHub settings                                                                   |
| ADR-012 | Slip pictures                             | Kept with the entry in a private Supabase Storage bucket, owner only, opened through one-minute signed links. Replaces "the image is discarded after saving". [Detail](#adr-012-slip-pictures-in-storage)                                                                                                                                                                                                | Accepted (owner), implemented; not yet applied to the hosted project                              | Retention period; whether a deleted entry's picture should go at once                                                      |

## ADR-003: USD/KHR monetary representation

**Context.** FR-04 requires exact arithmetic, preserved original currency, stored conversion rates and explicit rounding. JavaScript floats and PostgreSQL `float` are unsuitable for money.

**Status.** Accepted and implemented. Open before launch: confirm the terms of the market-rate provider.

**Decision (implemented in `src/lib/money` and `supabase/migrations`).**

1. Amounts are stored as `bigint` _minor units_: **USD in cents (2 decimals), KHR in whole riel (0 decimals)**. Sub-riel input is rejected; "100.00 KHR" is accepted as 100.
2. Every transaction carries its own `currency`, which must equal the account currency (enforced by a database trigger).
3. **USD and KHR are never summed together in the ledger.** Balances, totals and dashboard figures are reported per currency. The profile's display currency is used only for the labelled estimates described in point 6.
4. Conversion uses an explicit rate (decimal string, 1 major unit of source = `rate` major units of target), an explicit rounding mode, and **round-half-even (banker's rounding) by default**. Rates are tagged `historical | configured | live | implied`.
5. Direction is carried by the transaction `kind`; amounts are always positive.
6. **Display rates (owner decision, implemented in `src/lib/fx`, `src/features/fx` and migration `20261206000040_fx_rates.sql`).** One pair exists, 1 USD = _rate_ KHR, with two sources in priority order:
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

**Status.** Provider decided by the owner on 2026-12-11: AI features go through
[FreeLLMAPI](https://github.com/tashfeenahmed/freellmapi), a self-hosted,
OpenAI-compatible router over the free tiers of many providers. The step stays off by
default; no model is called by the running application in its default configuration.

**Context.** FR-08 and FR-09 describe an assistant and voice features. The fixed rules
from the SRS are that monetary totals come from deterministic calculations and never from
model arithmetic, that the assistant only reads data the user is authorized to see, and
that data sent to a provider is minimized.

**What exists (`src/features/assistant`).**

1. `intent.ts` maps a question in English or Khmer to one of a fixed list of read intents
   (balance, spending by period or category, comparison, bills, budgets, goals, allowance,
   affordability, briefing) with keyword rules. No network call.
2. `answers.ts` and `answers-planning.ts` build the answer from the user’s own rows, read
   through the normal RLS-protected queries. Every amount is computed in application code.
3. `provider.ts` can ask a model to pick the intent. It sends one OpenAI-style chat
   completion to `ASSISTANT_AI_BASE_URL` (the FreeLLMAPI router's `/v1`), with
   `ASSISTANT_AI_API_KEY` and the model `ASSISTANT_AI_MODEL` (default `auto`, the router
   picks). It is reachable only when `ASSISTANT_EXTERNAL_AI_ENABLED` is exactly `true`,
   the URL and key are set and the user ticks the consent box for that question
   (`config.ts`). Only the question text is sent, never ledger data. The reply is
   accepted only if it names one allowed intent; a failed, rate-limited or unusable
   reply falls back to the local matcher's answer. The flag is off by default and the
   consent box is hidden while it is off.
4. Voice uses the browser’s own speech recognition and synthesis
   (`src/components/voice`); no speech provider is integrated.
5. **AI capture** (owner decision, 2026-12-11: recording should be by voice or by a
   picture of the slip or invoice, not by typing). `draftEntryWithAiAction`
   (`src/features/transactions/ai-actions.ts`) sends the transcript, or the picture
   shrunk in the browser, with the user's category names and currencies, and asks for
   one JSON draft. `parseDraftReply` (`ai-draft.ts`) trusts none of it: the amount must
   parse exactly in its currency through `lib/money`, the currency must be one the user
   has an account in, the category must be one of theirs, an implausible date is
   dropped. The draft only pre-fills the confirmation form. It needs the server switch
   and the user's own "Read with AI" switch on that device (off by default). When the
   gateway fails, the transcript is parsed on the device and a picture can be read on
   the device as before. `ASSISTANT_AI_VISION_MODEL` names the model for pictures.

**Rules.** The model never computes an amount and never sees ledger rows, balances or
account names. In the assistant it never states an amount at all. In capture it may
copy the one amount written on a slip or said in a phrase, which is then validated and
shown to the user to confirm; totals stay application code. New assistant abilities are
added as deterministic intents. No provider SDK is added:
the gateway is called with `fetch`. Do not turn the flag on in a shared environment
until the open points below are settled.

**Known limits of the gateway.** FreeLLMAPI describes itself as a tool for personal
experimentation, not production: free tiers have no service guarantee, models change
without notice and quality dips when daily caps are reached. The question text,
and with AI capture the transcript or the slip picture, is forwarded to whichever free
provider the router picks, each with its own data terms. A slip can show names and
account numbers. A
router on `localhost` cannot be reached by a deployed app; it needs its own host.

**Still to decide and record here:** where the router runs for production; which
providers are enabled in it and how long each keeps a question; how intent picking is
evaluated, especially in Khmer.

## ADR-005: Offline queue

**Context.** FR-14 asks for offline capture, a local queue with retry, idempotent synchronisation, conflict visibility and a clear line between pending and confirmed entries. The first implementation only queued after the user created a passphrase-encrypted vault in Settings, and the passphrase had to be re-entered after every reload. In practice nobody set it up, so offline entry did not work when it was needed. The older Finora app queued with no setup.

**Status.** Accepted (owner decision) and implemented.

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

**Context.** FR-13 asks for scheduled briefings, bill reminders, budget alerts, recurring-payment notices, user-controlled preferences, and delivery status with retries. The in-app inbox (`public.notifications`, written by `schedule_notifications()` and `run_recurring_rule()`) already existed; nothing left the app. The owner decided to build both push and email.

**Status.** Accepted (owner decision for both channels) and implemented. Applied to the hosted project; Supabase Cron calls the worker every 10 minutes (checked 2026-12-20). Open: whether amounts may appear on a lock screen.

**Decision (implemented in `src/features/notifications/delivery`, `src/app/api/jobs/run`, `public/sw.js`, migration `20261206000050_notification_delivery.sql`).**

1. **One worker, PostgreSQL state, scheduled by Supabase.** The scheduler is Supabase Cron: migration `20261211000060_supabase_cron.sql` enables `pg_cron` and `pg_net` and schedules `kakcent-run-jobs` every 10 minutes. Each tick runs `trigger_scheduled_jobs()`, which reads the app URL and `CRON_SECRET` from Supabase Vault (`kakcent_app_url`, `kakcent_cron_secret`) and posts to `/api/jobs/run`; with either value missing the tick does nothing. `scheduler_status()` tells an administrator whether it is configured, when it last ticked and what the worker answered, without revealing the URL or the secret. This works on every hosting plan. `vercel.json` keeps one daily call and `.github/workflows/run-jobs.yml` (off unless enabled) stays as a manual fallback; the route is idempotent, so overlapping callers do no harm. See [tooling-setup-plan.md](tooling-setup-plan.md). Each run posts recurring entries, creates notices, then delivers. No queue service: job runs, notices and deliveries are rows.
2. **Push is standard Web Push with VAPID** (`web-push`), no third-party push service. A device row (`push_subscriptions`) holds the endpoint and keys, readable only by its owner; the endpoint is unique and moves to whichever account enabled push on that device last. A 404 or 410 from the push service deletes the device.
3. **Email is Resend over its HTTPS API** with `fetch`, no SDK: one plain HTML part and one text part, in the user's language, with an idempotency key per delivery.
4. **Each channel is optional.** Missing or malformed environment values turn that channel off; the app builds and runs with neither, Settings says the channel is not configured, and the inbox is unchanged.
5. **Preferences.** `profiles.notifications_enabled` stays the master switch. Under it, `notification_preferences` holds in-app / push / email per notice kind. No row means the defaults: **in-app on, push on, email off**. Messages from Kakcent (admin announcements) cannot be hidden from the inbox.
6. **Delivery tracking and retries.** `notification_deliveries` has one row per notice and outside channel (`pending`, `sent`, `failed`, `skipped`, attempts, last error, next attempt). The worker queues rows for notices of the last two days, claims a bounded batch with `for update skip locked` and a ten-minute claim, and records every outcome. Temporary failures (network, 408, 429, 5xx) are retried after 5 min, 30 min, 2 h and 6 h, five attempts in all; other rejections fail at once. A notice that was already read in the app, is older than 48 hours, or belongs to a suspended account is skipped. Each run handles at most 50 deliveries within about 25 seconds; the rest wait for the next run.
7. **Content.** Titles and text are built on the server from the notice payload only (name, date, the amount already stored on the notice), in Khmer or English from the profile. The service worker only displays what it receives and opens the localized page.

**Consequences.** A row in a final status is never claimed again, so a normal run cannot send twice. The remaining window is a worker that dies after sending and before recording: the claim expires and the item is sent again, which the push tag (the second replaces the first on the device) and Resend's idempotency key absorb. A notice pushed to several devices counts as sent when any device accepts it, so one unreachable device does not cause repeats on the others. Per-item failures are stored on the delivery row and listed on the job run, which is then marked failed; the admin jobs page shows seven-day delivery counts. Rotating the VAPID keys disconnects every enabled device, so the key pair must be kept. iOS delivers push only to the installed app (16.4 or later). Bill and recurring notices show their amount on the lock screen; that is an open question for the owner.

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

**Context.** FR-11 treated a slip as evidence for one moment: the picture was read on the device and discarded when the entry was saved. With capture by picture as the main way to record, the owner asked on 2026-12-11 for the picture to be kept in Supabase Storage.

**Status.** Accepted (owner) and implemented. Applied to the hosted project on 2026-12-17.

**Decision (implemented in migration `20261211000070_receipts.sql`, `src/features/transactions/receipts.ts` and `receipt-actions.ts`).**

1. A private bucket `receipts`, JPEG only, 2 MB per file. The picture is shrunk in the browser (longest side 1600px) before upload.
2. Path `<user id>/<transaction id>.jpg`. Storage policies let a signed-in user read, add, replace and remove only objects under their own folder. Administrators get no policy: a slip can show names and account numbers.
3. `transaction_receipts` links one picture to one entry. A row can only be written by the owner, for an entry that is theirs, with exactly that path (a check constraint).
4. The picture is uploaded after the entry is saved, with the user's own session, so the policies decide and not application code. An entry queued offline is saved without its picture.
5. Viewing uses a signed URL that expires after 60 seconds; nothing is public.
6. Deleting an account (by the user or by an administrator) removes the files through the Storage API first, then the rows go by cascade. The data export lists the stored pictures.

**Consequences.** Kakcent now holds images that may contain personal data of the user and of the people they paid; that is a larger privacy responsibility than before and belongs in the privacy notice. A soft-deleted entry keeps its picture until the account is deleted. Storage counts against the Supabase plan (about 200 to 400 KB per picture).

## Settled planning questions

- **Migration or greenfield:** greenfield. Kakcent is a new application; nothing is migrated
  from Finora and no Finora code, schema or data is copied.
- **Stack:** Next.js and Supabase were chosen for this system (ADR-001), not inherited.
- **Logo:** the approved master is the blue tech pig PNG supplied by the owner on
  2026-12-06 (ADR-007).
- **Release acceptance:** there are no legacy records to preserve; newly recorded data must
  reconcile (SRS section 4).
