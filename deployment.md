# Deployment

How to put Kakcent online and keep it running. Everything here works on free plans, but plan
limits change, so check the providers' pricing pages.

## What is needed

| Service        | For                                           | Needed   |
| -------------- | --------------------------------------------- | -------- |
| Supabase       | Database, sign-in, private storage, scheduler | Yes      |
| Vercel         | Hosting the app                               | Yes      |
| Google Cloud   | "Continue with Google"                        | Optional |
| VAPID key pair | Push notifications                            | Optional |
| Resend         | Email notifications and sign-in email         | Optional |
| Google Gemini  | Reading entries and matching questions        | Optional |

A missing optional setting switches that feature off. The app still builds and runs. Every
variable is explained in the app's `.env.example`.

## 1. Supabase

1. Create a project in the region closest to the users. The live app uses Singapore.
2. Apply the schema:

   ```bash
   npx supabase link --project-ref <your-project-ref>
   npx supabase db push
   ```

   This also creates the private storage buckets `receipts` and `avatars`.

3. Under **Authentication → URL Configuration**, set the Site URL to the app's address and add
   `https://<address>/**` to the redirect URLs.
4. Under **Authentication → Rate Limits**, switch on **IP address forwarding**. It needs a
   secret key in the new format (`sb_secret_…`).
5. For the code entry screen, add `{{ .Token }}` to the confirm-signup email template.
6. For real sign-ups, set a custom SMTP server. The built-in mailer allows only a few messages
   an hour.

## 2. Vercel

1. Import the repository and add the environment variables:

   | Variable                               | Value                                                                                                                |
   | -------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
   | `NEXT_PUBLIC_SUPABASE_URL`             | The project URL                                                                                                      |
   | `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | The publishable key                                                                                                  |
   | `SUPABASE_SECRET_KEY`                  | The secret key (`sb_secret_…`). Server only. An older `service_role` key goes in `SUPABASE_SERVICE_ROLE_KEY` instead |
   | `SUPABASE_FORWARD_CLIENT_IP`           | `true`, once step 1.4 is done                                                                                        |
   | `NEXT_PUBLIC_SITE_URL`                 | The app's public address                                                                                             |
   | `CRON_SECRET`                          | A long random value: `openssl rand -hex 32`                                                                          |

2. `vercel.json` runs the functions in Singapore (`sin1`). Change it if your database is
   elsewhere: a page makes several database calls, so distance is what users feel most.
3. Deploy, then open the address and sign in.

The live app is deployed by GitHub Actions (`deploy-vercel.yml`) after the checks pass on
`main`. That workflow needs the secret `VERCEL_TOKEN` and the variables `VERCEL_ORG_ID` and
`VERCEL_PROJECT_ID`. With the secret `SUPABASE_ACCESS_TOKEN` and the variable
`SUPABASE_PROJECT_REF`, it also stops when a migration has not been applied.

## 3. Scheduler

Supabase Cron calls `/api/jobs/run` every 10 minutes. It does nothing until two values are
stored in Supabase Vault. Run this once in the SQL editor:

```sql
select vault.create_secret('https://<address>', 'kakcent_app_url');
select vault.create_secret('<the CRON_SECRET>', 'kakcent_cron_secret');
```

Check it under **Admin → Background jobs**. Each run posts due bills, creates and sends
notifications, and refreshes the exchange rate once a day. Repeating a run is safe.

`vercel.json` also calls it once a day, and `run-jobs.yml` is a fallback that is off by default.

**Keeping a free Supabase project awake.** Supabase pauses a free project after about a week
with little activity. Two schedulers that do not depend on each other prevent that:

- Supabase Cron, whose runs read and write the database every 10 minutes.
- Vercel, which calls `/api/jobs/run` and `/api/keep-alive` once a day each.

`keep-supabase-active.yml` is a third, optional one. It runs only when the repository variable
`KEEP_ALIVE_ENABLED` is `true`. Supabase does not guarantee that activity prevents a pause;
only a paid plan does. It sends a warning email first, so read mail from Supabase.

**Clean-up.** Each run also deletes job logs older than 30 days and notifications older than
90 days. Transactions and the admin audit log are never deleted this way.

### Monitoring

Point an uptime monitor at both
pages, every 5 minutes. They need no sign-in and show only `ok` or `unavailable`.

| Page               | Answers 503 when                                  |
| ------------------ | ------------------------------------------------- |
| `/api/health`      | The app cannot reach its database                 |
| `/api/health/jobs` | No scheduled run has ended in the last 30 minutes |

When a run has problems, every administrator also gets a notification, at most once a day. The
details are under **Admin → Background jobs**.

## 4. Optional features

- **Google sign-in:** create an OAuth client, enter it in Supabase, and set
  `NEXT_PUBLIC_GOOGLE_AUTH_ENABLED=true`.
- **Push:** run `npx web-push generate-vapid-keys` once and set the three `VAPID` variables.
  Changing the keys later disconnects every device.
- **Email:** set `RESEND_API_KEY` and `NOTIFICATIONS_EMAIL_FROM`, from a domain verified in
  Resend.
- **AI:** set `GEMINI_ENABLED=true` and `GEMINI_API_KEY`; `GEMINI_MODEL` is optional. A key alone
  enables nothing. Keep it off on the public site while the key is on the free tier. Read [ADR-004](decision-log.md#adr-004-ai-model-integration)
  first: slips can show names and account numbers, and the free tier forbids personal data.

## 5. The first administrator

```sql
update public.profiles set role = 'admin' where email = 'you@example.com';
```

## Releasing an update

1. Apply new migrations before the code goes live: `npx supabase db push`.
2. Merge `develop` into `main`. The checks run, then the app is deployed.
3. If the version is new, a git tag and GitHub release are created. See
   [git-workflow.md](git-workflow.md#releases).

**Going back:** promote the previous deployment in Vercel. Migrations only go forward, so undo
a schema change with a new migration.

## Not set up

- **Backups.** The free Supabase plan keeps none. Use a paid plan, or a scheduled, encrypted
  `pg_dump`, before relying on the app for important records.
- **Error tracking and usage statistics.** If added, amounts, notes, names and
  email addresses must never be sent to them.
