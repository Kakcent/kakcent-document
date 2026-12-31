# Kakcent: Software Requirements Specification (SRS)

|                |                                                           |
| -------------- | --------------------------------------------------------- |
| **Version**    | 2.1, 28 December 2026                                     |
| **Describes**  | Kakcent 1.0.0 and the unreleased changes in the changelog |
| **Platform**   | Responsive web application, installable as a PWA          |
| **Languages**  | Khmer and English                                         |
| **Currencies** | USD and KHR                                               |

FR-01 to FR-15 are the source of truth for scope. The status line under each one says what the
code does today:

- **Built**: implemented, with automated tests.
- **Partly built**: the rest is named.
- **Not built**: no implementation.

"Built" does not mean that every acceptance criterion in [section 4](#4-release-acceptance-criteria)
has been formally signed off.

---

## 1. Introduction

### 1.1 Purpose

Kakcent is a personal finance app that helps people understand, record and manage their money with little daily effort.

The product's brand promise is:

**"Every Little Amount Matters."**

Supporting experience promise: **"One minute a day to understand your money."**

It combines money tracking, automatic bills and notifications, voice and picture entry, and a daily briefing, in two languages.

### 1.2 Objectives

1. Deliver precise, testable personal finance tracking in USD and KHR.
2. Design the main experience around a one-minute, data-grounded financial briefing.
3. Provide Khmer and English across the interface and AI/voice experiences.
4. Support manual entries, voice entries, receipt scanning and statement imports.
5. Enable reliable background processing and scheduled notifications.
6. Provide explainable, auditable financial insights.
7. Maintain strong privacy, security and financial calculation accuracy.

### 1.3 Target users

- Cambodian students managing allowances and everyday spending.
- Employees tracking salaries, bills, and savings.
- Young professionals managing multiple financial accounts.
- Individuals using both USD and KHR.

### 1.4 Product principles

- **Know:** Understand your financial position quickly.
- **Ask:** Ask questions about your recorded money.
- **Record:** Capture transactions with minimal interaction.
- **Trust:** Financial calculations must be accurate and explainable.
- **Privacy:** Financial data belongs to the user.

---

## 2. Functional Requirements

### FR-01 — Authentication and Profile

> **Status:** Built. Email and password sign-up with an emailed code or link, Google sign-in, password reset and change, profile (photo, language, display currency, timezone, briefing time, evening reminder, payday, notifications), isolation by row-level security, account deletion, JSON export of everything and CSV export of entries.

- Email/password authentication and supported OAuth login.
- Password reset and secure session management.
- User profile with language, currency, timezone, and notification preferences.
- User-specific data isolation.
- Account deletion and data export.

### FR-02 — Financial Accounts

> **Status:** Built for accounts kept by hand: cash, bank and e-wallet in USD or KHR, opening balance, archive and restore, balance freshness, reconciliation. Synchronized accounts depend on FR-15.

- Create and manage cash, bank, and e-wallet accounts.
- Support USD and KHR account currencies.
- Track opening balances and subsequent balance changes.
- Archive accounts without losing historical transactions.
- Display balance freshness and whether an account is manually maintained or synchronized.

### FR-03 — Transaction Management

> **Status:** Built. Expense, income, transfers with two sides saved together, expense with change, edit, search, filters, delete with undo, recurring entries, protection against duplicates. A typed phrase fills a form; anything said or photographed waits under To check until the user confirms it.

- Record expenses, income, and transfers.
- Edit, categorize, search, filter, and soft-delete transactions.
- Support recurring transactions.
- Store original amounts, currencies, conversion rates, timestamps, and data sources.
- Prevent duplicate submissions and imported duplicates.
- Ensure transfers affect both accounts without being counted as income or expenses.
- Confirm uncertain AI-extracted transactions before persistence.

### FR-04 — Currency Management

> **Status:** Built. Whole minor units, round-half-even conversion, the implied rate stored on transfers between currencies, and estimates from the user's own or the daily market rate ([ADR-003](decision-log.md#adr-003-usdkhr-monetary-representation)). Estimates of past periods use today's rate and say so, so the `historical` tag is not used.

- Support USD and KHR.
- Preserve original transaction currency.
- Store conversion rates used for historical calculations.
- Use integer minor units or equivalent exact decimal arithmetic.
- Apply explicit rounding rules.
- Clearly distinguish historical, configured, and live exchange rates.

### FR-05 — Daily Financial Briefing

> **Status:** Mostly built. The home page shows balances, today and this month, remaining budget, the daily allowance, spendable cash and how fresh the data is. A written briefing in Khmer or English says up to three things that matter today, such as a budget, a bill, unusual spending or missing entries, and can be read aloud ([ADR-018](decision-log.md#adr-018-daily-briefing-in-prepared-sentences)). A briefing notification arrives at the chosen time. Not built: savings progress on the home page for every goal; the briefing names one that is nearly reached, the rest is on the Goals page.

Generate a concise daily overview containing:

- Recorded available balances.
- Today's income and spending.
- Monthly spending and remaining budget.
- Upcoming financial commitments.
- Savings progress.
- Safe-to-spend estimate where sufficient data exists.
- One relevant, actionable financial insight.
- Data freshness and completeness information.

Users can configure their preferred briefing time and timezone.

If financial information is incomplete, the system must display an appropriate warning rather than presenting an unsupported estimate.

### FR-06 — Budget and Savings Management

> **Status:** Built. Monthly budgets for everything or one category, alert percentage, optional rollover, daily allowance, savings goals with contributions and milestones, a month-end forecast and a 30-day view of scheduled money.

- Monthly and category-specific budgets.
- Daily spending allowance.
- Budget threshold alerts.
- Savings goals, contributions, and progress.
- Spending forecasts.
- Distinguish budget allowance from cash-based safe-to-spend.

### FR-07 — Bills and Recurring Transactions

> **Status:** Built. Recurring income and expenses with pause, edit and end date. The scheduler posts each due date once, records failures per rule and tries again on the next run. Rules pause when their account is archived.

- Configure recurring income and expenses.
- Track due dates and upcoming bills.
- Generate due transactions through background jobs.
- Prevent duplicate processing.
- Support retries, missed schedules, and rule expiration.
- Preserve correct currency conversions.

### FR-08 — AI Financial Assistant

> **Status:** Built. A question is matched to a fixed list of read questions, and the app calculates every figure. A short follow-up such as "and last month?" keeps the subject of the question before. For a time it cannot show, it says what it can answer. Google Gemini can do the matching; it is off by default ([ADR-004](decision-log.md#adr-004-ai-model-integration)).

Users can ask questions such as:

- "How much did I spend this week?"
- "Where did most of my money go?"
- "Can I afford to spend $20 today?"
- "What bills are coming up?"
- "Compare this month's spending with last month."

The assistant must retrieve authorized financial information through validated application tools.

All monetary totals must come from deterministic financial calculations, not language-model arithmetic.

The assistant must disclose missing data and avoid presenting estimates as guaranteed financial outcomes.

### FR-09 — Bilingual Voice Assistant

> **Status:** Partly built. Voice entry (with a Khmer/English switch), spoken questions and answers read aloud use the browser's speech features, in Khmer where the device supports it. When speech fails, the user is told and can type. On the Add screen, a recording can be understood by Google Gemini instead; that is optional and off by default. The daily briefing can be read aloud with a button. Not built: an accuracy benchmark for speech. The reading of written phrases is measured ([ADR-004](decision-log.md#adr-004-ai-model-integration)).

- English speech-to-text.
- Khmer speech-to-text.
- Spoken financial questions.
- Voice-based transaction recording.
- Spoken daily briefings.
- English and Khmer text-to-speech.
- User confirmation for ambiguous transactions.
- Appropriate handling of currency, dates, and numerical expressions.

Khmer speech recognition and synthesis must pass a practical accuracy benchmark before release.

### FR-10 — Financial Data Import

> **Status:** Built for CSV, XLSX and text-based PDF statements: column mapping, checks, preview, confirmation, duplicate detection. Files are read in the browser. Not done: parsers for specific banks, tested on real anonymized statements.

- CSV statement import.
- Supported XLSX statement import.
- PDF statement import for explicitly supported layouts.
- Column mapping and format validation.
- Duplicate detection.
- Transaction preview and confirmation.
- Import status and error reporting.
- Safe re-import without duplicate financial records.

Bank-specific parsers must be tested against real, appropriately anonymized statement samples.

### FR-11 — Receipt and Payment Slip Processing

> **Status:** Built. A slip can be photographed, uploaded or shared to the installed app. It is kept at once and read on the device in the background; an unclear amount is left empty, and the user confirms the day's items together ([ADR-016](decision-log.md#adr-016-capture-first-check-later)). Accuracy is measured on made-up slips ([ADR-004](decision-log.md#adr-004-ai-model-integration)), not yet on real ones. The picture is kept privately with the entry ([ADR-012](decision-log.md#adr-012-slip-pictures-in-storage)). Reading with Google Gemini is optional and off by default. The entry gets the date printed on the slip when it is at most 31 days back, otherwise the day of capture. A slip that clearly says money was received becomes income.

- Upload receipt images and supported payment slips.
- Extract merchant, date, amount, currency, and reference where available.
- Detect uncertain fields.
- Preview extracted transaction.
- Confirm before saving.
- Avoid storing sensitive images longer than necessary.

A payment slip is evidence of a transaction, not proof that the user's bank account was synchronized.

### FR-12 — Insights and Analytics

> **Status:** Built. Month report with categories, trend and comparison, week view, printable statement, health score, spending heatmap, streaks, small repeated spending and a month-end forecast. Suggestions follow fixed rules.

- Daily, weekly, and monthly reports.
- Spending by category.
- Spending trends and comparisons.
- Recurring spending analysis.
- Unusual transaction indicators.
- Financial forecasts.
- Actionable, data-grounded recommendations.

### FR-13 — Notifications

> **Status:** Built. Inbox and bell; briefing, evening check, bill, budget and recurring notices, and messages from Kakcent; a choice of channel per kind; Web Push and email with status and retries. A push never shows an amount. Push and email need their keys on the server.

- Scheduled daily briefings.
- Upcoming bill reminders.
- Budget threshold alerts.
- Recurring payment notifications.
- User-controlled preferences.
- Notification delivery status and retry handling.

### FR-14 — Offline Support

> **Status:** Built for expenses and income. Installable, a queue that needs no setup, automatic and manual retry, safe replay, refused entries kept visible, optional encryption ([ADR-005](decision-log.md#adr-005-offline-queue)). Transfers and expense with change need a connection.

- Installable PWA.
- Offline capture of manual transactions.
- Local queue with retry support.
- Idempotent synchronization.
- Conflict detection and resolution.
- Clear distinction between locally pending and server-confirmed transactions.

### FR-15 — External Bank Integration

> **Status:** Not built. It depends on an official bank API, and nothing in the product needs it.

Official bank integrations may be added only where supported and authorized.

The release must not depend on universal Cambodian bank API availability.

No bank password scraping, PIN collection, or unauthorized transaction-history access is permitted.

---

## 3. Non-Functional Requirements

### Security

- Database Row Level Security for user-owned records.
- Authorization at API and application boundaries.
- Server-only access to privileged credentials.
- Secure upload validation.
- AI tool permission boundaries.
- Protection against cross-user access and sensitive-data leakage.

### Reliability

- Idempotent transaction creation and recurring jobs.
- Atomic updates for multi-account financial operations.
- Retry-safe imports and background tasks.
- Observable job failures.
- Backup and rollback procedures.

### Performance

- Responsive mobile-first experience.
- Fast access to the latest financial briefing.
- Efficient database queries and indexes.
- Background processing for expensive AI and import tasks.

### Localization

- Khmer and English UI.
- Correct local dates, timezones, currency formatting, and numerals.
- Consistent translated financial terminology.

### Privacy

- Minimize information sent to AI providers.
- Avoid retaining raw audio by default.
- Explicit user control over sensitive uploads.
- Defined retention and deletion policies.

### Maintainability

- Modular feature architecture.
- Typed contracts and schema validation.
- Unit, integration, and end-to-end tests.
- Database migrations under version control.
- Documented operational procedures.

---

## 4. Release Acceptance Criteria

The full release is accepted only when:

1. New Kakcent financial records are durable, correctly persisted, and reconcile to verified ledger/account calculations.
2. Authentication and user isolation pass security tests.
3. Transactions, transfers, balances, and currency calculations are accurate.
4. The daily financial briefing works with real recorded data.
5. Khmer and English UI and voice flows pass agreed quality tests.
6. AI answers are grounded in authorized user records.
7. Statement imports are previewed, validated, and deduplicated.
8. Recurring jobs and notifications operate reliably.
9. Offline transaction synchronization cannot silently lose or duplicate entries.
10. All critical defects are resolved and rollback procedures are tested.

External bank connectivity is a conditional integration capability, not a guaranteed connection to every bank.

---

## 5. Explicit Exclusions

The product does not include:

- Investment or stock trading.
- Lending or credit issuance.
- Payment initiation or money transfers through bank APIs.
- Unofficial bank scraping.
- Financial advice represented as guaranteed professional advice.
- A separate native iOS/Android application.

These may be considered in future product versions.

## 6. Scope

All of FR-01 to FR-15 stay in the baseline. Listing a requirement here does not mean it is
finished; the status lines say what exists. FR-15 stays conditional on an official, authorized
bank API. Security, exact money and privacy are release gates throughout.
