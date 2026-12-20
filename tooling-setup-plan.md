# Tooling setup plan

**Status:** Plan, 2026-12-10; updated 2026-12-20. Steps 1 to 3 are done: the app is live at
https://kakcent.vercel.app, Supabase and Google point at it, and the scheduled jobs run
(Supabase Cron, with the GitHub keep-alive as a backup). Steps 4 to 9 are not set up yet.
Free-tier limits change; check each pricing page before relying on a number here.

The app works today against the hosted Supabase project on a developer machine. This
plan takes it to a deployed app with error tracking, uptime checks, analytics, bot
protection, email and backups, using free plans only.

## Order of work

Each step depends on the ones above it. Steps 1 to 3 are needed before anything else is
useful, because the other tools all point at the deployed address.

| #   | Step                            | Why it comes here                                            |
| --- | ------------------------------- | ------------------------------------------------------------ |
| 1   | Deploy on Vercel                | Everything else needs the public address                     |
| 2   | Point Supabase and Google at it | Sign-in links and Google sign-in must return to that address |
| 3   | Turn on the scheduled jobs      | Notifications and recurring entries do not run without it    |
| 4   | Resend for email                | Supabase's built-in mailer is for testing only               |
| 5   | Cloudflare Turnstile            | Stops automated sign-ups before real users arrive            |
| 6   | Sentry                          | See errors from real devices                                 |
| 7   | UptimeRobot                     | Know when the app or database is down                        |
| 8   | PostHog                         | Learn which screens are used                                 |
| 9   | Database backups                | The free Supabase plan keeps none                            |

## Rules that apply to every tool

Kakcent holds people's financial records. These rules come from the product principles
in the requirements specification and are not optional.

- **No ledger data leaves the app.** Amounts, notes, account names, categories and email
  addresses are never sent to Sentry, PostHog or any other third party.
- **No session recording.** PostHog's replay feature stays off.
- **Keys go in environment variables**, never in the repository. Every new variable is
  added to `.env.example` with a comment.
- **A missing key means the tool is off.** The app must build and run without any of
  them, as it already does for push and email.
- **The Content Security Policy is updated with each tool** (`next.config.ts`), so the
  policy can be enforced instead of report-only once all of them are in.

## 1. Vercel (hosting)

- **Free plan limits:** the Hobby plan is for personal, non-commercial use, and its cron
  jobs run at most once a day. That is acceptable for a student or practicum project. A
  product that charges money or serves a business needs the Pro plan.
- **You do:** import `Kakcent/Kakcent` at vercel.com, and add the environment variables
  from `.env.local` (Supabase URL and keys, `CRON_SECRET`, the three VAPID values), with
  `NEXT_PUBLIC_SITE_URL` set to the deployed address and
  `NEXT_PUBLIC_GOOGLE_AUTH_ENABLED=true`.
- **Changes in the repo:** none. `vercel.json` calls `/api/jobs/run` once a day, which
  every plan accepts. The real schedule (every 10 minutes) runs inside Supabase:
  after `supabase db push`, store the two values the database job needs, once, in the
  SQL editor of the hosted project:

  ```sql
  select vault.create_secret('https://<deployed address>', 'kakcent_app_url');
  select vault.create_secret('<the app''s CRON_SECRET>', 'kakcent_cron_secret');
  ```

  Check it with `select public.scheduler_status();` or under Admin, Background jobs.
  The GitHub Actions workflow in step 3 is then only a fallback.

- **Done when:** the landing page loads at the Vercel address and email sign-in works.
- **Status (2026-12-17):** live at https://kakcent.vercel.app (Vercel project `kakcent`).
  Vercel's GitHub app is not installed on the Kakcent organisation, so
  `.github/workflows/deploy-vercel.yml` deploys `main` after every merge instead. It
  needs the `VERCEL_TOKEN` secret and the `VERCEL_ORG_ID` and `VERCEL_PROJECT_ID`
  variables. Delete that workflow if the GitHub app is connected later.

## 2. Supabase and Google (production address)

- **You do, in Supabase → Authentication → URL Configuration:** set Site URL to the
  deployed address and add `https://<address>/**` to the redirect URLs. Keep the
  `http://localhost:3000/**` entry for development.
- **You do, in Google Cloud → OAuth client:** add the deployed address to "Authorised
  JavaScript origins". The redirect URI stays the Supabase one.
- **Done when:** "Continue with Google" on the deployed site ends on the dashboard.

## 3. Scheduled jobs (GitHub Actions)

Already in the repo: `.github/workflows/run-jobs.yml` and `keep-supabase-active.yml`,
switched off until a repository variable is set.

- **You do, in GitHub → Settings → Secrets and variables → Actions:**
  - Secrets: `CRON_SECRET` (same value as in Vercel), `JOBS_URL` and `KEEP_ALIVE_URL`
    (the deployed address).
  - Variable: `KEEP_ALIVE_ENABLED` = `true` turns on `keep-supabase-active` (twice a
    week; keeps a free-tier project from pausing).
  - Variable: `SCHEDULED_JOBS_ENABLED` = `true` turns on `run-jobs`, the fallback for
    when Supabase Cron cannot be used. Leave it unset while Supabase Cron runs.
- **Cost:** `run-jobs` runs every 30 minutes, about 1,440 runs a month. A private
  repository has a monthly allowance of free minutes; if that becomes tight, lower the
  frequency in the workflow.
- **Done when:** Admin → Background jobs shows a new run every 30 minutes.

## 4. Resend (email)

Two separate uses, both through one Resend account.

- **Notification emails.** Already in the repo: set `RESEND_API_KEY` and
  `NOTIFICATIONS_EMAIL_FROM` and the email channel turns on.
- **Sign-up and password-reset emails.** These are sent by Supabase, whose built-in
  mailer allows only a few emails an hour and is meant for testing. In Supabase →
  Authentication → SMTP Settings, enter Resend's SMTP details so those emails go through
  Resend too.
- **You do:** create a Resend account, verify a sending domain (this needs a domain you
  own; the Vercel address cannot be used), create an API key.
- **Also do, in Supabase → Authentication → Email Templates:** add `{{ .Token }}` to the
  confirm-signup template so the code entry screen works.
- **Done when:** a new sign-up receives its confirmation email within a minute, and
  Settings → "Send a test" delivers an email.

## 5. Cloudflare Turnstile (bot protection)

Supabase Auth supports Turnstile directly: once enabled, sign-up, sign-in and password
reset are refused without a valid token.

- **You do:** create a Turnstile widget for the deployed address at Cloudflare, paste the
  secret key into Supabase → Authentication → Attack Protection, and give the site key as
  `NEXT_PUBLIC_TURNSTILE_SITE_KEY`.
- **Changes in the repo:** a Turnstile widget on the sign-up, sign-in and forgot-password
  forms; the token passed as `captchaToken` in the three auth actions; Cloudflare's
  script and frame hosts added to the Content Security Policy.
- **Order matters:** ship the code first, then switch it on in Supabase. Switching it on
  first locks everyone out.
- **Done when:** sign-up works in a browser and a scripted request without a token is
  refused.

## 6. Sentry (error tracking)

- **You do:** create a Sentry project of type Next.js and provide `NEXT_PUBLIC_SENTRY_DSN`.
  A `SENTRY_AUTH_TOKEN` in Vercel is optional and gives readable stack traces.
- **Changes in the repo:** the `@sentry/nextjs` package, its client and server
  configuration files, and the existing error boundary reporting to it.
- **Privacy settings, fixed in code:** no default personal data, no request bodies, no
  cookies, no session replay; the user is identified by their id only, never email. A
  filter drops anything that looks like an amount or a note from breadcrumbs.
- **Done when:** a deliberate test error from the deployed app appears in Sentry with a
  readable stack trace and no personal data.

## 7. UptimeRobot (uptime checks)

- **Free plan limits:** reported as 50 monitors at 5-minute intervals, for personal
  non-commercial use.
- **Changes in the repo:** a public `/api/health` route that answers 200 when the app can
  reach the database and reveals nothing else. The existing `/api/keep-alive` needs the
  secret and is not suitable for a public monitor.
- **You do:** add two monitors, the landing page and `/api/health`, with an email alert.
- **Bonus:** a 5-minute database check also keeps the free Supabase project from pausing
  after a week without activity.
- **Done when:** both monitors are green and a test alert reaches your inbox.

## 8. PostHog (product analytics)

- **You do:** create a PostHog project (EU or US cloud) and provide
  `NEXT_PUBLIC_POSTHOG_KEY` and `NEXT_PUBLIC_POSTHOG_HOST`.
- **Changes in the repo:** the `posthog-js` package, loaded only when the key is set; page
  views and a short list of named events (entry recorded, budget saved, goal created,
  import completed, language changed). Event properties are limited to things like
  currency, entry method and locale.
- **Privacy settings, fixed in code:** autocapture off, session recording off, text of
  inputs never captured, the user identified by id only. The privacy text in Settings is
  updated to say usage statistics are collected.
- **Done when:** events from the deployed app appear in PostHog and none of them contains
  an amount, a note or an email address.

## 9. Database backups (GitHub Actions)

The free Supabase plan keeps no backups, and a paused project can be restored for 90
days only.

- **Changes in the repo:** a weekly workflow that runs `pg_dump` against the database,
  encrypts the file and stores it as a workflow artifact for 30 days.
- **You do:** add the database connection string as the secret `SUPABASE_DB_URL` and a
  passphrase as `BACKUP_PASSPHRASE`. Keep the passphrase somewhere other than GitHub.
- **Done when:** one backup has been downloaded, decrypted and restored into a local
  database as a test.

## Protecting `main` and `develop`

GitHub refuses branch protection and rulesets on this repository ("Upgrade to GitHub Pro
or make this repository public"). Private repositories on the free plan have neither.
What is in place instead, and the ruleset to create once protection is available, is in
`git-workflow.md`.

| Option                            | Cost          | Effect                                                    |
| --------------------------------- | ------------- | --------------------------------------------------------- |
| GitHub Pro on the owner's account | paid, monthly | Real protection: pull request and passing checks required |
| Make the repository public        | free          | Real protection, but the source code becomes public       |
| CI checks and the local hook      | free          | Make a wrong merge visible; they cannot block it          |

## Before launch

- Rotate the Supabase service role key (it was shared in a chat) and update it in Vercel
  and `.env.local`.
- Enforce the Content Security Policy instead of report-only, after steps 5 to 8 have
  added their hosts.
- Move `shadcn` from `dependencies` to `devDependencies` and merge the open Dependabot
  pull requests, which clears the current `npm audit` findings.
