# Object-oriented analysis and design

How Kakcent is modelled: the objects of the problem (analysis), and how the code gives each
one a home (design). Every name below exists in the code or the database.

Contents: [How to read this](#how-to-read-this) · [Analysis](#analysis) ·
[Design](#design) · [Behaviour](#behaviour) · [Principles and patterns](#principles-and-patterns)

## How to read this

Kakcent is written in TypeScript with **types, interfaces and functions, and very few
classes**. The only classes are error types: `UnauthorizedError`, `MoneyError`,
`VaultLockedError`, `DeliveryUnavailable` and `UnreadableError`. The object-oriented ideas are still there, in
another form:

| Idea          | In Kakcent                                                                                         |
| ------------- | -------------------------------------------------------------------------------------------------- |
| Class         | A database table with its rules, or a TypeScript type with the module of functions that work on it |
| Encapsulation | A module exports its operations and keeps the rest private; database triggers protect the data     |
| Interface     | A TypeScript interface such as `EntryStore`, with several implementations                          |
| Polymorphism  | The caller holds the interface; a real store, an encrypted store or a test store is passed in      |
| Inheritance   | Not used, apart from the error types. Parts are composed instead                                   |

In the class diagrams, a box is an entity or a module. Its operations are the functions that
act on it, not methods on an object.

## Analysis

### Actors and use cases

```mermaid
flowchart LR
  G([Guest])
  U([User])
  A([Admin])
  S([Scheduler])
  subgraph Kakcent
    U1(Create account and sign in)
    U2(Record income, expense, transfer)
    U3(Snap or say a spend, then check the day)
    U4(Plan budgets, goals and bills)
    U5(Read reports and ask the assistant)
    U9(Import a statement)
    U6(Manage profile, photo and data)
    U7(Manage users and records)
    U8(Post due bills and send notifications)
  end
  G --> U1
  U --> U2 & U3 & U4 & U5 & U6 & U9
  A --> U7
  S --> U8
```

An admin is also a user. Steps for each use case are in [use-cases.md](use-cases.md).

### Finding the objects

The nouns of the requirements, and what became of each one:

| Noun                          | Object                                 | Main responsibility                                                |
| ----------------------------- | -------------------------------------- | ------------------------------------------------------------------ |
| Person                        | `Profile`                              | Preferences, role, photo, whether the account is active            |
| Cash, bank, wallet            | `Account`                              | Holds one currency and an opening balance                          |
| Spending, income              | `Transaction`                          | One change to one account                                          |
| Moving money                  | `Transfer`                             | Pairs two transactions and stores the rate                         |
| Amount                        | `Money` (a value, not a table)         | Exact amount with its currency                                     |
| Limit                         | `Budget`                               | A month, a currency, a category and an alert percentage            |
| Target                        | `SavingsGoal`, `GoalContribution`      | What is saved towards what                                         |
| Bill, salary                  | `RecurringRule`                        | When the next entry is due                                         |
| Slip                          | `TransactionReceipt`                   | Links a private picture to an entry                                |
| Capture                       | `Capture`                              | Something said or photographed that the user has not confirmed yet |
| Notice                        | `Notification`, `NotificationDelivery` | What to say, and each attempt to send it                           |
| Balance, report, health score | None: calculated                       | Worked out from the entries, so they cannot disagree               |

### Domain model

```mermaid
classDiagram
  direction LR
  class Profile {
    id
    display_name
    preferred_locale
    timezone
    display_currency
    payday_day
    role
    disabled_at
    avatar_source
  }
  class Account {
    name
    type
    currency
    opening_balance_minor
    include_in_spendable
    archived_at
  }
  class Transaction {
    kind
    amount_minor
    currency
    category
    occurred_at
    source
    idempotency_key
    deleted_at
  }
  class Transfer {
    from_amount_minor
    to_amount_minor
    fx_rate
    rate_source
  }
  class Capture {
    source
    status
    kind
    amount_minor
    currency
    category
    words
    has_picture
    captured_at
  }
  class TransactionReceipt {
    path
  }
  class Budget {
    month
    category
    amount_minor
    alert_percent
    rollover
  }
  class SavingsGoal {
    name
    target_minor
    due_on
  }
  class GoalContribution {
    amount_minor
  }
  class RecurringRule {
    name
    kind
    amount_minor
    frequency
    next_on
    end_on
    enabled
  }
  class Notification {
    kind
    payload
    read_at
  }
  class NotificationDelivery {
    channel
    status
    attempts
  }
  Profile "1" --> "*" Account : owns
  Profile "1" --> "*" Budget : sets
  Profile "1" --> "*" SavingsGoal : sets
  Profile "1" --> "*" Notification : receives
  Account "1" --> "*" Transaction : holds
  Account "1" --> "*" RecurringRule : receives entries from
  Transfer "1" *-- "2" Transaction : two sides
  Transaction "1" *-- "0..1" TransactionReceipt : slip
  Capture "1" ..> "0..1" Transaction : becomes, with the same id
  SavingsGoal "1" *-- "*" GoalContribution : collects
  Notification "1" *-- "*" NotificationDelivery : sent as
```

`Profile` stands for the user here. In the database the owner is `auth.users`, with one
profile per user.

### Rules that must always hold

| Rule                                           | Kept by                                                                           |
| ---------------------------------------------- | --------------------------------------------------------------------------------- |
| An entry has the currency of its account       | Trigger `transactions_enforce_account`                                            |
| A transfer always has both sides               | `create_transfer()` and trigger `transfer_pair`                                   |
| The same submission is saved once              | Unique `(user_id, idempotency_key)`                                               |
| Users see only their own rows                  | Row-level security                                                                |
| Users cannot change their own role             | Trigger `profiles_protect_role`                                                   |
| A rule cannot run on an archived account       | Trigger `recurring_rules_active_account`                                          |
| A capture counts nowhere until it is confirmed | It is in `captures`, not `transactions`; `confirm_captures()` moves complete ones |
| Balance corrections are not spending or income | The report functions leave out category `adjustment`                              |

## Design

### Packages

```mermaid
flowchart TB
  app["app: routes and pages"]
  features["features: one package per capability"]
  components["components: shared interface parts"]
  lib["lib, i18n, hooks: no knowledge of features"]
  app --> features --> components --> lib
  app --> lib
  features --> lib
```

Imports only go down, and ESLint fails the build otherwise. `components/shell` is the one
exception, because the frame around every page shows the profile and offline state.

Inside a feature, each file has one job:

```mermaid
flowchart LR
  C["components/: what is shown"] --> A["actions.ts: change something"]
  C --> Q["queries.ts: read something"]
  A --> S["schemas.ts: what input is valid"]
  A --> D[("Database")]
  Q --> D
  C --> L["logic files: pure calculations"]
  Q --> L
```

### Money: a value object

```mermaid
classDiagram
  class Money {
    <<value object>>
    +amountMinor
    +currency
  }
  class MoneyModule {
    <<module lib/money>>
    +money(amountMinor, currency)
    +add(a, b)
    +subtract(a, b)
    +parseAmount(input, currency)
    +convert(...)
    +impliedRate(from, to)
    +formatMoney(...)
  }
  class MoneyError {
    <<error>>
  }
  MoneyModule ..> Money : creates
  MoneyModule ..> MoneyError : throws
```

A `Money` never changes; each operation returns a new one. Adding dollars to riel throws a
`MoneyError`, so the mistake cannot reach a total.

### Offline queue: one interface, three stores

```mermaid
classDiagram
  class EntryStore {
    <<interface>>
    +list(userId)
    +put(entry)
    +remove(userId, id)
  }
  class QueuedEntry {
    id
    userId
    status
    attempts
    error
    input
  }
  class QueueCore {
    <<module>>
    +enqueue(store, userId, input)
    +replay(store, userId, send)
    +moveEntries(from, to, userId)
  }
  class plainStore {
    IndexedDB
  }
  class vaultStore {
    IndexedDB, encrypted
  }
  class createMemoryStore {
    used by the tests
  }
  EntryStore <|.. plainStore
  EntryStore <|.. vaultStore
  EntryStore <|.. createMemoryStore
  QueueCore ..> EntryStore : uses
  EntryStore ..> QueuedEntry : keeps
```

`replay` also receives the function that sends an entry. The queue rules therefore know
nothing about the browser or the server, and are tested without either.

### Notification delivery: ports and adapters

```mermaid
classDiagram
  class DeliverPending {
    <<module>>
    +deliverPending(options)
  }
  class DeliveryStore {
    <<interface>>
    +enqueue(now)
    +claim(limit, now)
    +loadContext(rows)
    +emailFor(userId)
    +removeDevices(ids)
    +touchDevices(ids, now)
    +finish(id, update)
  }
  class DeliverySenders {
    <<interface>>
    +push
    +email
  }
  class serviceStore {
    Supabase
  }
  class sendPush {
    Web Push
  }
  class sendEmail {
    Resend
  }
  DeliverPending ..> DeliveryStore
  DeliverPending ..> DeliverySenders
  DeliveryStore <|.. serviceStore
  DeliverySenders o-- sendPush
  DeliverySenders o-- sendEmail
```

A sender is `null` when its channel is not configured. The rest of the code stays the same.

### Reading a capture: one draft, three readers

```mermaid
classDiagram
  class processCaptures {
    <<module>>
    +processCaptures(options)
  }
  class CaptureDraft {
    <<value object>>
    kind
    amountMinor
    currency
    accountId
    category
    note
  }
  class OutboxItem {
    IndexedDB, on this device
    id
    words
    picture
    recording
  }
  class draftFromWords {
    phrase rules, on the device
  }
  class draftFromSlip {
    Tesseract, on the device
  }
  class draftFromAi {
    Google Gemini, optional
  }
  processCaptures ..> OutboxItem : sends
  processCaptures ..> draftFromWords
  processCaptures ..> draftFromSlip
  processCaptures ..> draftFromAi
  draftFromWords ..> CaptureDraft : creates
  draftFromSlip ..> CaptureDraft : creates
  draftFromAi ..> CaptureDraft : creates
```

Every reader returns the same `CaptureDraft`, so the list to check does not know which one was
used. Only `lib/ai/gemini.ts` calls Gemini. An unclear amount is `null`, never a guess.

### Results instead of exceptions

Every Server Action returns the same shape, `ActionResult<T>`: either `ok: true` with data, or
`ok: false` with an error **code**. The screen translates the code, so the server never needs
to know the language of the message.

### Deployment

```mermaid
flowchart LR
  subgraph Device
    B["Browser or installed app"]
    SW["Service worker"]
    IDB[("IndexedDB: offline entries, captures")]
  end
  subgraph Vercel["Vercel, Singapore"]
    N["Next.js server"]
  end
  subgraph Supabase["Supabase, Singapore"]
    AU["Auth"]
    PG[("PostgreSQL")]
    ST[("Private storage")]
    CR["Cron"]
  end
  B <--> N
  B --- IDB
  N --> AU
  N --> PG
  N --> ST
  CR -- "every 10 minutes" --> N
  N --> P["Push services"] --> SW
  N --> R["Resend"]
  N -. "only when switched on" .-> GM["Google Gemini"]
```

## Behaviour

### Record an expense

```mermaid
sequenceDiagram
  actor U as User
  participant F as Entry form
  participant A as recordTransactionAction
  participant S as recordTransactionSchema
  participant D as PostgreSQL
  U->>F: Fill in and save
  F->>A: input with idempotencyKey
  A->>A: requireUserForAction()
  A->>S: safeParse(input)
  S-->>A: typed values
  A->>D: Is the account mine, active, same currency?
  D-->>A: account
  A->>D: insert transaction
  Note over D: Row-level security and triggers check again
  alt saved
    D-->>A: id
    A->>A: revalidatePath("/")
    A-->>F: ok, id
  else same key already saved
    D-->>A: unique violation
    A->>D: read the original
    A-->>F: ok, duplicate true
  else refused
    A-->>F: error code
  end
  F-->>U: Message in Khmer or English
```

### Snap or say, then check

```mermaid
sequenceDiagram
  actor U as User
  participant S as Add screen
  participant O as Outbox on the device
  participant R as CaptureReader
  participant A as /api/captures
  participant D as PostgreSQL
  U->>S: Photo or words
  S->>O: addToOutbox(item)
  S-->>U: Got it
  Note over U: The user can leave
  R->>A: POST, when online
  A->>D: insert capture, status waiting or read
  R->>A: GET what still waits
  R->>R: read on the device, or by Gemini
  R->>A: PATCH the draft
  A->>D: status read
  U->>S: Confirm all
  S->>D: confirm_captures(ids)
  Note over D: Insert the transaction with the same id, link the picture, delete the capture
  D-->>S: ids that are entries now
```

A recording for Gemini takes one step more: it stays in the outbox until it is understood, and only
then is the capture sent.

### Record without signal

```mermaid
sequenceDiagram
  actor U as User
  participant F as Entry form
  participant Q as Offline queue
  participant A as syncQueuedEntryAction
  U->>F: Save
  F--xA: Server not reached
  F->>Q: enqueue(input)
  Q-->>U: Waiting to sync
  Note over Q: The connection returns
  Q->>A: replay, with the original key
  alt saved, or already saved
    A-->>Q: ok
    Q->>Q: remove entry
  else refused
    A-->>Q: validation, not_found or conflict
    Q-->>U: Needs attention: retry or discard
  end
```

### A budget alert

```mermaid
sequenceDiagram
  participant C as Supabase Cron
  participant J as /api/jobs/run
  participant D as PostgreSQL
  participant P as deliverPending
  participant X as Push or email
  C->>J: POST with the secret
  J->>D: run_recurring_rule() for each due rule
  J->>D: schedule_notifications()
  Note over D: spending × 100 ≥ limit × alert percent
  D-->>J: new notices, one per budget and percent
  J->>P: deliver what is due
  P->>D: claim deliveries
  P->>X: send, without amounts in a push
  P->>D: finish: sent, retry later or failed
```

### Life of a queued entry

```mermaid
stateDiagram-v2
  direction LR
  [*] --> pending: saved without signal
  pending --> [*]: accepted, or already recorded
  pending --> failed: refused, or 5 tries used
  failed --> [*]: retry accepted
  failed --> [*]: user discards
```

A temporary failure leaves the entry `pending`, up to five attempts.

### Life of a capture

```mermaid
stateDiagram-v2
  direction LR
  [*] --> outbox: kept on the device
  outbox --> waiting: sent, still to be read
  outbox --> read: sent with its draft
  waiting --> read: draft made
  read --> read: corrected by the user
  read --> [*]: confirmed, becomes a transaction
  read --> [*]: discarded with its picture
```

A capture without a clear amount and account stays `read` until the user fills them in.

### Life of a delivery

```mermaid
stateDiagram-v2
  direction LR
  [*] --> pending
  pending --> sent: accepted
  pending --> skipped: already read, too old or switched off
  pending --> failed: refused, or 5 attempts used
  sent --> [*]
  skipped --> [*]
  failed --> [*]
```

After a temporary failure the delivery stays `pending` and is tried again after 5 minutes,
30 minutes, 2 hours and 6 hours.

### Life of a recurring rule

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Active
  Active --> Paused: paused
  Paused --> Active: resumed
  Active --> [*]: deleted
  Paused --> [*]: deleted
```

While a rule is active, each due date posts one entry and moves `next_on` forward. A rule is
paused by the user, when its account is archived, or when its end date has passed.

## Principles and patterns

| Principle or pattern  | Where to see it                                                                                                                    |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Single responsibility | `schemas.ts`, `queries.ts`, `actions.ts` and logic files in each feature                                                           |
| Open for extension    | A new assistant answer is a new read intent; existing ones are not changed                                                         |
| Substitution          | Any `EntryStore` works with `replay`, which is how it is tested                                                                    |
| Small interfaces      | `EntryStore` has three operations                                                                                                  |
| Dependency inversion  | `deliverPending` depends on `DeliveryStore` and `DeliverySenders`, not on Supabase or Resend                                       |
| Value object          | `Money`                                                                                                                            |
| Adapter               | `serviceStore`, `sendPush`, `sendEmail`                                                                                            |
| Strategy              | Plain or encrypted store for the queue; local matcher or Gemini for the assistant's intent; device or Gemini for reading a capture |
| Factory function      | `createClient`, `createServiceClient`, `createMemoryStore`                                                                         |
| Result type           | `ActionResult<T>`                                                                                                                  |
| Idempotent command    | The `idempotency_key` on entries, transfers, contributions and reconciliations                                                     |
| Observer              | `subscribeQueue` tells open tabs that the queue changed                                                                            |
