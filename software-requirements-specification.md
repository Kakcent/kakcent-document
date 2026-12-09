# Kakcent: Software Requirements Specification (SRS)

|                      |                                                                                                                                                                                          |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Version**          | 1.2                                                                                                                                                                                      |
| **Status**           | Requirements baseline. FR-01 to FR-15 are the source of truth for scope. Implementation is under way; each requirement below carries a status line that reflects the code on 2026-12-06. |
| **Product**          | កាក់សេន (Kakcent), a new standalone application (no legacy migration)                                                                                                                    |
| **Platform**         | Responsive web application / Progressive Web App                                                                                                                                         |
| **Languages**        | Khmer and English                                                                                                                                                                        |
| **Currencies**       | USD and KHR                                                                                                                                                                              |
| **Brand philosophy** | Every Little Amount Matters.                                                                                                                                                             |

How to read the status lines:

- **Built**: implemented and covered by automated tests in this repository.
- **Partly built**: the listed parts exist; the rest is named.
- **Not built**: no implementation.

"Built" means the code exists and its checks pass. It does not mean the release
acceptance criteria in section 4 have been met: nothing has been verified on a hosted
environment yet, and four database migrations have not been run against any database
(see [database.md](database.md)). Requirement wording is changed only through the change
control in [CONTRIBUTING.md](../CONTRIBUTING.md#requirements-and-scope-changes).

---

## 1. Introduction

### 1.1 Purpose

Kakcent is an AI-powered personal financial intelligence assistant that helps users understand, record, and manage their finances with minimal daily effort.

The product's brand promise is:

**"Every Little Amount Matters."**

Supporting experience promise: **"One minute a day to understand your money."**

The system combines financial tracking, automated processing, AI-assisted interactions, bilingual voice capabilities, and daily financial briefings.

### 1.2 Greenfield product objectives

1. Build a new, independent Kakcent application with no Finora data migration.
2. Deliver precise, testable personal finance tracking in USD and KHR.
3. Design the main experience around a one-minute, data-grounded financial briefing.
4. Provide Khmer and English across the interface and AI/voice experiences.
5. Support manual entries, voice entries, receipt scanning and statement imports.
6. Enable reliable background processing and scheduled notifications.
7. Provide explainable, auditable financial insights.
8. Maintain strong privacy, security and financial calculation accuracy.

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

> **Status (2026-12-06):** Built, except OAuth is unverified. Email and password sign-up with an emailed code or link, sign-in, sign-out, password reset, profile (language, display currency, timezone, briefing time, payday, notifications), per-user isolation by RLS, account deletion, and JSON and CSV export. Google sign-in is coded but switched off and has never run against a real Google client ([google-sign-in.md](google-sign-in.md)).

- Email/password authentication and supported OAuth login.
- Password reset and secure session management.
- User profile with language, currency, timezone, and notification preferences.
- User-specific data isolation.
- Account deletion and data export.

### FR-02 — Financial Accounts

> **Status (2026-12-06):** Built for manually maintained accounts: cash, bank and e-wallet in USD or KHR, opening balance, archive and restore, balance freshness, cash reconciliation. Every account is labelled manual; synchronized accounts depend on FR-15.

- Create and manage cash, bank, and e-wallet accounts.
- Support USD and KHR account currencies.
- Track opening balances and subsequent balance changes.
- Archive accounts without losing historical transactions.
- Display balance freshness and whether an account is manually maintained or synchronized.

### FR-03 — Transaction Management

> **Status (2026-12-06):** Built. Expense, income and atomic two-leg transfers; edit, category, search, filters, soft delete; recurring rules; idempotency keys on every write; duplicate detection on import. No AI extraction exists: entries parsed from text, voice or a slip always open in a form the user confirms.

- Record expenses, income, and transfers.
- Edit, categorize, search, filter, and soft-delete transactions.
- Support recurring transactions.
- Store original amounts, currencies, conversion rates, timestamps, and data sources.
- Prevent duplicate submissions and imported duplicates.
- Ensure transfers affect both accounts without being counted as income or expenses.
- Confirm uncertain AI-extracted transactions before persistence.

### FR-04 — Currency Management

> **Status (2026-12-06):** Built. Integer minor units, explicit round-half-even conversion, the implied rate stored on cross-currency transfers, and display estimates from a user-set or daily market rate (ADR-003). The `historical` rate tag is not used: estimates of past periods use the current rate and say so. The exchange-rate tables are in a migration that has not been applied yet.

- Support USD and KHR.
- Preserve original transaction currency.
- Store conversion rates used for historical calculations.
- Use integer minor units or equivalent exact decimal arithmetic.
- Apply explicit rounding rules.
- Clearly distinguish historical, configured, and live exchange rates.

### FR-05 — Daily Financial Briefing

> **Status (2026-12-06):** Partly built. The dashboard shows per-currency balances, today and this month, remaining budget, upcoming bills, goal progress, a daily allowance, spendable cash and data freshness, and a daily briefing notice is created at the time the user chose. Not built: a generated written or spoken briefing, and a single chosen insight on the dashboard (insights have their own page).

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

> **Status (2026-12-06):** Built. Monthly budgets for all spending or one category with an alert threshold, optional rollover of last month’s unspent amount, daily allowance, savings goals with contributions and milestones, a month-end spending forecast and a 30-day cash-flow projection. Budget allowance and cash-based spendable are shown separately. Rollover and custom categories are in a migration that has not been applied yet.

- Monthly and category-specific budgets.
- Daily spending allowance.
- Budget threshold alerts.
- Savings goals, contributions, and progress.
- Spending forecasts.
- Distinguish budget allowance from cash-based safe-to-spend.

### FR-07 — Bills and Recurring Transactions

> **Status (2026-12-06):** Built. Recurring income and expense rules with due dates, pause, edit and an end date; a scheduled worker posts due entries once (idempotent), records failures per rule and retries them on the next run. Upcoming bills appear on the bills page and the cash-flow timeline.

- Configure recurring income and expenses.
- Track due dates and upcoming bills.
- Generate due transactions through background jobs.
- Prevent duplicate processing.
- Support retries, missed schedules, and rule expiration.
- Preserve correct currency conversions.

### FR-08 — AI Financial Assistant

> **Status (2026-12-06):** Partly built. A deterministic assistant answers the listed questions from the user’s own records: questions are matched to a fixed set of read intents and every figure comes from application code. No language model is in use. An optional OpenAI step that only picks the intent exists behind `ASSISTANT_EXTERNAL_AI_ENABLED` (off). All AI-model integration is paused while the owner researches it (ADR-004).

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

> **Status (2026-12-06):** Partly built. Voice entry and spoken questions use the browser’s speech recognition, and assistant answers can be read aloud with the browser’s speech synthesis, in English and in Khmer where the device provides a Khmer voice. Parsed entries are always confirmed by the user. Not built: a dedicated Khmer speech provider, spoken daily briefings, and the accuracy benchmark this requirement demands before release.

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

> **Status (2026-12-06):** Built for CSV, XLSX and text-based PDF statements: column mapping, validation, preview, confirmation, duplicate detection and safe re-import. Files are parsed in the browser. Not done: bank-specific parsers tested against real anonymized statements.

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

> **Status (2026-12-06):** Built. A slip can be photographed, chosen from the device or shared to the installed app; text is read on the device (Tesseract, English and Khmer), amount, currency, merchant, reference and issuing-bank hints are extracted (the date is not), and the user confirms the entry. Images are not uploaded or stored on the server. OCR confidence is shown for the whole image, not per field.

- Upload receipt images and supported payment slips.
- Extract merchant, date, amount, currency, and reference where available.
- Detect uncertain fields.
- Preview extracted transaction.
- Confirm before saving.
- Avoid storing sensitive images longer than necessary.

A payment slip is evidence of a transaction, not proof that the user's bank account was synchronized.

### FR-12 — Insights and Analytics

> **Status (2026-12-06):** Built. Month report with category breakdown, trend and comparison, week view, printable statement, insights page (health score, spending heatmap, logging streaks, repeated small spending), month-end forecast and a weekly summary. Recommendations are rule-based and come from the same calculations.

- Daily, weekly, and monthly reports.
- Spending by category.
- Spending trends and comparisons.
- Recurring spending analysis.
- Unusual transaction indicators.
- Financial forecasts.
- Actionable, data-grounded recommendations.

### FR-13 — Notifications

> **Status (2026-12-06):** Built. In-app inbox and bell, daily briefing, bill, budget and recurring notices, per-kind and per-channel preferences, Web Push and email delivery with status and retries. Push and email need their environment variables and a migration that has not been applied yet; without them the inbox works on its own.

- Scheduled daily briefings.
- Upcoming bill reminders.
- Budget threshold alerts.
- Recurring payment notifications.
- User-controlled preferences.
- Notification delivery status and retry handling.

### FR-14 — Offline Support

> **Status (2026-12-06):** Built for expense and income. Installable PWA, an offline queue that needs no setup, automatic and manual retry, idempotent replay, refused entries kept visible, pending entries shown apart from confirmed ones, and an optional passphrase-encrypted mode (ADR-005). Transfers and expense-with-change stay online-only.

- Installable PWA.
- Offline capture of manual transactions.
- Local queue with retry support.
- Idempotent synchronization.
- Conflict detection and resolution.
- Clear distinction between locally pending and server-confirmed transactions.

### FR-15 — External Bank Integration

> **Status (2026-12-06):** Not built. Conditional on an official, authorized bank API; nothing in the product depends on it.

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

## 6. Scope interpretation and staging

All of FR-01 to FR-15 remain in the requirements baseline. A requirement being listed
here does not mean it is implemented or released; the status lines above and
[roadmap.md](roadmap.md) say what exists. FR-15 remains conditional on official bank
availability and authorization. Security, monetary accuracy and privacy are release gates
throughout.
