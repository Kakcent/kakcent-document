# Kakcent system overview

Kakcent (កាក់សេន) is a Khmer-first personal finance web app for people who use both US dollars and riel. This document shows who uses it, what they can do, how they move through it, and how the data is stored.

Contents: [Overview](#overview) · [Actors](#actors) · [Use cases](#use-cases) · [User flows](#user-flows) · [Database ERD](#database-erd) · [Data rules](#data-rules)

## Overview

Target users are Cambodian students, employees and young professionals who track allowances, salaries, bills and savings across cash, bank and e-wallet accounts. The app works in Khmer and English, on a phone first, and can be installed and used without signal.

|            |                                              |
| ---------- | -------------------------------------------- |
| Platform   | Installable web app (PWA)                    |
| Front end  | Next.js 16, React 19, Tailwind, shadcn/ui    |
| Back end   | Supabase: Postgres, Auth, row-level security |
| Sign-in    | Email and password, Google                   |
| Currencies | USD and KHR, never mixed in one total        |
| Languages  | Khmer and English                            |

## Actors

| Actor             | Role                                                                                                                                     |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Guest             | Sees the landing page. Can sign up, sign in or reset a password.                                                                         |
| User              | Records money, plans budgets, goals and bills, reads reports, manages their own data.                                                    |
| Admin             | A user with the admin role. Lands on the admin site after signing in and manages users and records; changes are written to an audit log. |
| Scheduler         | A timed job that posts recurring entries, creates notifications, delivers them and refreshes the exchange rate.                          |
| External services | Supabase Auth, Google sign-in, Web Push, an email provider, a public exchange-rate source and, when switched on, Google Gemini.          |

## Use cases

The detailed version of each use case, with more user flows, is in [use-cases.md](use-cases.md).

They follow the functional requirements in the [specification](software-requirements-specification.md).

| ID    | Use case                           | Actor           | What happens                                                                                                                                                                        | Status    |
| ----- | ---------------------------------- | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| UC-01 | Create an account and sign in      | Guest           | Signs up with email and password or Google, confirms the email by link or code, signs in, resets a forgotten password.                                                              | Built     |
| UC-02 | Manage profile and privacy         | User            | Sets a photo, language, display currency, timezone, reminder times and payday. Changes the password, exports all data or deletes the account.                                       | Built     |
| UC-03 | Manage money accounts              | User            | Adds cash, bank and e-wallet accounts in USD or KHR with an opening balance; archives, restores and reconciles them.                                                                | Built     |
| UC-04 | Record an expense or income        | User            | Says or photographs it and checks later, or types it. Edits, searches, filters and deletes entries, with undo.                                                                      | Built     |
| UC-05 | Transfer between accounts          | User            | Moves money between two accounts, including USD to KHR. Both sides are saved together and the rate used is stored.                                                                  | Built     |
| UC-06 | Capture a payment slip             | User            | Photographs or shares a slip and leaves. The picture is kept privately and read in the background; an unclear amount is left for the user.                                          | Built     |
| UC-07 | Import a bank statement            | User            | Uploads CSV, XLSX or a supported PDF, maps columns, previews rows and confirms. Duplicates are skipped.                                                                             | Built     |
| UC-08 | Read the daily briefing            | User            | Opens the dashboard: balances per currency, today and this month, remaining budget, today's allowance, and up to three sentences about what matters today, which can be read aloud. | Built     |
| UC-09 | Set budgets                        | User            | Sets a monthly limit for all spending or one category, with an alert threshold and optional rollover.                                                                               | Built     |
| UC-10 | Save towards goals                 | User            | Creates a savings goal with a target and date, adds contributions and follows progress.                                                                                             | Built     |
| UC-11 | Manage bills and recurring entries | User, Scheduler | Creates recurring income or expense rules; pauses, edits or ends them. The scheduler posts each due entry once.                                                                     | Built     |
| UC-12 | Review reports and insights        | User            | Reads the week view, month report, printable statement, health score, spending heatmap and streaks; exports CSV.                                                                    | Built     |
| UC-13 | Ask the assistant                  | User            | Asks a question such as "How much did I spend this week?" and goes on with "and last month?". Answers are calculated by the app from the user's own records.                        | Built     |
| UC-14 | Use voice                          | User            | Speaks an entry or a question and can have answers read aloud, in English and in Khmer where the device supports it.                                                                | Built     |
| UC-15 | Receive notifications              | User, Scheduler | Gets briefing, bill and budget notices in the app, by push or by email, and chooses which kinds go to which channel.                                                                | Built     |
| UC-16 | Record while offline               | User            | Adds an expense or income without signal. It waits in a queue on the device and is sent once when the connection returns.                                                           | Built     |
| UC-17 | Manage custom categories           | User            | Adds own categories with a name, icon and colour, next to the built-in list; archives and restores them.                                                                            | Built     |
| UC-18 | Administer users                   | Admin           | Searches and creates users, changes roles, disables accounts, resets passwords, exports or deletes a user's data.                                                                   | Built     |
| UC-19 | Administer records and jobs        | Admin           | Browses and corrects any user's entries, budgets, goals and rules, sends announcements, checks job runs and reads the audit log.                                                    | Built     |
| UC-20 | Connect a bank directly            | User            | Sync balances from an official bank API. Only if a bank offers an authorized API; nothing depends on it.                                                                            | Not built |
| UC-21 | Check the day                      | User            | Goes through everything captured, corrects what is unclear and confirms all at once.                                                                                                | Built     |

## User flows

### 1. Sign up and sign in

A guest reaches the dashboard by email and password or by Google. A disabled account is refused at every door.

```mermaid
flowchart LR
  A([Landing page]) --> B{Has an account?}
  B -- No --> C[Sign up form]
  B -- Yes --> D[Sign in form]
  C --> E[Check email: link or code]
  E --> G{Account active?}
  D --> F{Email and password, or Google}
  F -- Password --> G
  F -- Google --> H[Google account chooser]
  H --> I[Auth callback]
  I --> G
  G -- Yes, user --> J([Dashboard])
  G -- Yes, admin --> O([Admin site])
  G -- No --> K[Back to sign in with a message]
  D --> L[Forgot password]
  L --> M[Reset link by email]
  M --> N[Set new password]
  N --> J

```

### 2. Record money

The most frequent task. One Add screen for every way in; only statements have their own page. What is said or photographed on the Add screen is kept at once and checked later, together; nothing counts before it is confirmed.

```mermaid
flowchart LR
  A([Add screen]) --> B{How?}
  B -- "Type it" --> C[Keypad or typed phrase]
  C -- "More options" --> D[Full form: expense, income, transfer]
  B -- "Photo, upload or voice" --> E[Kept as a capture, read in the background]
  B -- Statement --> F[Upload file, map columns, preview]
  C --> G[Check amount, account, category]
  D --> G
  E --> M[To check, on the same screen, once a day]
  M --> I
  F --> G
  G --> H{Online?}
  H -- Yes --> I[Save entry]
  H -- No --> J[Keep in offline queue]
  J --> K[Send once when back online]
  K --> I
  I --> L([Balances, budgets and reports update])

```

### 3. The daily loop

What a returning user does in one minute, and where they go when something needs attention.

```mermaid
flowchart LR
  A([Open app]) --> B[Dashboard: balances and daily briefing]
  B --> C{Anything to act on?}
  C -- Budget near limit --> D[Budgets]
  C -- Bill due soon --> E[Bills and recurring]
  C -- Goal behind --> F[Savings goals]
  C -- Balance looks wrong --> G[Reconcile account]
  C -- Nothing --> H[Record today's spending]
  D --> I[Reports and insights]
  E --> I
  F --> I
  G --> B
  H --> B
  I --> J([Ask the assistant a question])

```

### 4. Admin

Access is checked in the app and again in the database. A reason is attached to changes and stored in the audit log.

```mermaid
flowchart LR
  A([Admin signs in]) --> B[Admin overview: counts only]
  B --> C[Users]
  B --> D[Transactions and records]
  B --> E[Notifications]
  B --> F[Background jobs]
  C --> G[Open a user]
  G --> H[Change role, disable, reset password, export or delete data]
  D --> I[Edit, delete or restore an entry with a reason]
  E --> J[Send an announcement]
  F --> K[See run history or run now]
  H --> L[(Audit log)]
  I --> L
  J --> L
  K --> L

```

### 5. Scheduler

Supabase Cron calls the worker every 10 minutes with a shared secret kept in Supabase Vault. Each step is safe to repeat, so a retry never creates a second entry or a second notice.

```mermaid
flowchart LR
  A([Supabase Cron calls the jobs route]) --> B{Secret valid?}
  B -- No --> C[Refuse]
  B -- Yes --> D[Post due recurring entries]
  D --> E[Create briefing, evening check, bill and budget notices]
  E --> F[Deliver by push and email, retry failures]
  F --> G[Refresh the USD to KHR rate once a day]
  G --> H[(Record the job run)]

```

## Database ERD

22 tables in Postgres, plus `auth.users`, which Supabase Auth owns. Every user-owned table carries `user_id` and is protected by row-level security. Main columns are shown; timestamps such as `created_at` are left out.

```mermaid
erDiagram
  AUTH_USERS ||--|| PROFILES : has
  AUTH_USERS ||--o{ ACCOUNTS : owns
  AUTH_USERS ||--o{ CATEGORIES : defines
  AUTH_USERS ||--o{ BUDGETS : sets
  AUTH_USERS ||--o{ SAVINGS_GOALS : sets
  AUTH_USERS ||--o{ NOTIFICATIONS : receives
  AUTH_USERS ||--o{ NOTIFICATION_PREFERENCES : chooses
  AUTH_USERS ||--o{ PUSH_SUBSCRIPTIONS : registers
  AUTH_USERS ||--o| FX_USER_RATES : sets
  AUTH_USERS ||--o{ ADMIN_AUDIT_LOG : "acts as admin"
  AUTH_USERS ||--o{ CAPTURES : "to check"
  ACCOUNTS ||--o{ TRANSACTIONS : holds
  ACCOUNTS ||--o{ TRANSFERS : "from and to"
  ACCOUNTS ||--o{ RECURRING_RULES : "posts to"
  ACCOUNTS ||--o{ IMPORT_BATCHES : "imported into"
  ACCOUNTS ||--o{ ACCOUNT_RECONCILIATIONS : "checked by"
  TRANSFERS ||--o{ TRANSACTIONS : "two legs"
  TRANSACTIONS ||--o| TRANSACTION_RECEIPTS : "slip picture"
  SAVINGS_GOALS ||--o{ GOAL_CONTRIBUTIONS : collects
  NOTIFICATIONS ||--o{ NOTIFICATION_DELIVERIES : "sent as"

  AUTH_USERS {
    uuid id PK
    text email
  }
  PROFILES {
    uuid id PK
    text display_name
    text preferred_locale
    text timezone
    text display_currency
    time briefing_time
    time review_time
    smallint payday_day
    user_role role
    timestamptz disabled_at
    text avatar_source
    timestamptz avatar_updated_at
  }
  ACCOUNTS {
    uuid id PK
    uuid user_id FK
    text name
    account_type type
    currency_code currency
    bigint opening_balance_minor
    boolean include_in_spendable
    timestamptz archived_at
  }
  TRANSACTIONS {
    uuid id PK
    uuid user_id FK
    uuid account_id FK
    uuid transfer_id FK
    transaction_kind kind
    bigint amount_minor
    currency_code currency
    text category
    entry_source source
    timestamptz occurred_at
    text idempotency_key
    timestamptz deleted_at
  }
  TRANSFERS {
    uuid id PK
    uuid user_id FK
    uuid from_account_id FK
    uuid to_account_id FK
    bigint from_amount_minor
    bigint to_amount_minor
    numeric fx_rate
    rate_source rate_source
    text idempotency_key
    timestamptz deleted_at
  }
  CAPTURES {
    uuid id PK "becomes the transaction id"
    uuid user_id FK
    text source
    text status "waiting or read"
    bigint amount_minor "empty when unclear"
    uuid account_id FK
    text words
    boolean has_picture
    timestamptz captured_at
  }
  TRANSACTION_RECEIPTS {
    uuid user_id FK
    uuid transaction_id FK
    text path
  }
  CATEGORIES {
    uuid id PK
    uuid user_id FK
    text name
    transaction_kind kind
    text icon
    text color
    timestamptz archived_at
  }
  BUDGETS {
    uuid id PK
    uuid user_id FK
    date month
    currency_code currency
    text category
    bigint amount_minor
    integer alert_percent
    boolean rollover
  }
  SAVINGS_GOALS {
    uuid id PK
    uuid user_id FK
    text name
    currency_code currency
    bigint target_minor
    date due_on
  }
  GOAL_CONTRIBUTIONS {
    uuid id PK
    uuid user_id FK
    uuid goal_id FK
    bigint amount_minor
    text idempotency_key
  }
  RECURRING_RULES {
    uuid id PK
    uuid user_id FK
    uuid account_id FK
    text name
    transaction_kind kind
    bigint amount_minor
    text frequency
    date next_on
    date end_on
    boolean enabled
  }
  IMPORT_BATCHES {
    uuid id PK
    uuid user_id FK
    uuid account_id FK
    text filename
    integer inserted_count
    integer duplicate_count
  }
  ACCOUNT_RECONCILIATIONS {
    uuid user_id FK
    uuid account_id FK
    bigint actual_minor
    bigint adjustment_minor
    text idempotency_key
  }
  NOTIFICATIONS {
    uuid id PK
    uuid user_id FK
    text kind
    jsonb payload
    text dedup_key
    timestamptz read_at
  }
  NOTIFICATION_DELIVERIES {
    uuid id PK
    uuid notification_id FK
    uuid user_id FK
    text channel
    text status
    integer attempts
    timestamptz sent_at
  }
  NOTIFICATION_PREFERENCES {
    uuid user_id FK
    text kind
    boolean in_app
    boolean push
    boolean email
  }
  PUSH_SUBSCRIPTIONS {
    uuid id PK
    uuid user_id FK
    text endpoint
    timestamptz last_used_at
  }
  FX_USER_RATES {
    uuid user_id PK
    numeric usd_khr_rate
  }
  FX_RATES {
    uuid id PK
    currency_code base
    currency_code quote
    numeric rate
    date as_of
  }
  ADMIN_AUDIT_LOG {
    uuid id PK
    uuid admin_id FK
    uuid target_user_id FK
    text action
    text target_table
    jsonb details
  }
  RATE_LIMITS {
    text key PK
    integer hits
    timestamptz resets_at
  }
  JOB_RUNS {
    uuid id PK
    timestamptz finished_at
    jsonb errors
  }

```

### Tables by purpose

| Area           | Tables                                                                                       | Purpose                                                                                                            |
| -------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Identity       | `auth.users`, `profiles`                                                                     | Supabase Auth owns the login. A trigger creates one profile per user holding preferences, role and disabled state. |
| Ledger         | `accounts`, `transactions`, `transfers`, `transaction_receipts`, `account_reconciliations`   | Where money is and every change to it. A transfer is one row plus two transaction legs.                            |
| Capture        | `captures`                                                                                   | What was said or photographed and is not confirmed yet. Confirming turns a row into a transaction and deletes it.  |
| Planning       | `budgets`, `savings_goals`, `goal_contributions`, `recurring_rules`, `categories`            | Limits, targets, scheduled entries and the user's own categories.                                                  |
| Import         | `import_batches`                                                                             | One row per statement file, with inserted and duplicate counts.                                                    |
| Notifications  | `notifications`, `notification_deliveries`, `notification_preferences`, `push_subscriptions` | The in-app inbox, each push or email attempt, per-channel choices and registered devices.                          |
| Exchange rates | `fx_rates`, `fx_user_rates`                                                                  | Daily market rate for estimates, and a rate the user sets themselves.                                              |
| Operations     | `admin_audit_log`, `job_runs`, `rate_limits`                                                 | Who changed what as an admin, the result of each scheduler run, and counters that limit sign-in attempts.          |

### Enumerated types

| Type               | Values                                     |
| ------------------ | ------------------------------------------ |
| `currency_code`    | USD, KHR                                   |
| `account_type`     | cash, bank, ewallet                        |
| `transaction_kind` | expense, income, transfer_out, transfer_in |
| `entry_source`     | manual, voice, receipt, import, recurring  |
| `rate_source`      | historical, configured, live, implied      |
| `balance_source`   | manual, synced                             |
| `user_role`        | user, admin                                |

## Data rules

- **Money is exact.** Amounts are whole numbers of minor units: cents for USD, whole riel for KHR. No floating-point totals.
- **Currencies stay separate.** Each account has one currency. A converted figure is always labelled as an estimate and shows the rate used.
- **Users see only their own rows.** Row-level security on every user table checks `user_id` against the signed-in user. Admin access is a separate policy.
- **Nothing is saved twice.** Entries, transfers, contributions and reconciliations carry an `idempotency_key`, so a retry, an offline replay or a re-import cannot create a duplicate.
- **Deletes can be undone.** Transactions and transfers are soft-deleted with `deleted_at`; accounts and categories are archived.
- **Roles are protected in the database.** A trigger stops users changing their own role or re-enabling a disabled account.
- **Corrections are not spending.** A reconciliation adjustment changes the balance but is left out of spending, income, budgets and reports.
- **Future entries wait.** An entry dated after today does not change today's balance.
- **Profile photos are private too.** One file per user in the `avatars` bucket, visible to its owner and to administrators.
- **Slip pictures are private.** A picture is kept in a private storage bucket, in the owner's folder, and opens only through a link that expires after a minute. With Gemini on it is also sent to Google Gemini to be read.
- **Recordings are not kept.** A recording for Gemini waits on the device until it is understood, then it is deleted. Only the words are stored.

The schema itself is in `supabase/migrations`.
