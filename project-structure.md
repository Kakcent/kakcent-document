# Project structure

Where things are in the app's repository. ESLint enforces the import rules below, so
`npm run lint` fails when a layer is crossed.

## Layout

```
kakcent/
├── src/
│   ├── app/                      Routes only: pages, layouts, route handlers
│   │   ├── [locale]/(auth)/      Sign-in, sign-up, password reset
│   │   ├── [locale]/(app)/       Signed-in product pages
│   │   ├── [locale]/(admin)/     Admin site
│   │   └── api/                  Route handlers: auth, avatar, captures, export, health, jobs, keep-alive
│   ├── features/<feature>/       One folder per business capability
│   ├── components/
│   │   ├── ui/                   shadcn primitives (generic)
│   │   ├── forms/ money/ brand/ voice/ pwa/ charts/   Shared app components
│   │   └── shell/                App frame: sidebar, header, tab bar, page header
│   ├── lib/                      Framework-free helpers and infrastructure
│   │   ├── supabase/             Clients and database types
│   │   ├── auth/                 Session and admin guards
│   │   ├── money/                Exact money arithmetic and formatting
│   │   ├── fx/                   Display exchange rates
│   │   └── ai/                   Google Gemini, optional
│   ├── i18n/                     next-intl routing and request config
│   ├── hooks/                    Generic React hooks
│   └── proxy.ts                  Locale routing and session refresh
├── messages/                     en.json and km.json (kept in step by a test)
├── supabase/
│   ├── migrations/               Forward-only SQL migrations
│   └── tests/                    pgTAP: access rules and ledger rules
├── tests/
│   ├── unit/                     Cross-cutting unit tests
│   ├── benchmark/                How well phrases and slips are read (`npm run benchmark`)
│   └── e2e/                      Playwright
├── public/                       Icons, service worker and offline page
├── scripts/                      Setup and job scripts
└── .github/                      Checks, deployment, release, README images
```

## Dependency rule

Imports point one way:

```
app  ->  features  ->  components  ->  lib / i18n / hooks
```

- `lib`, `i18n`, `hooks` and `components` never import from `features` or `app`.
- `features` never import from `app`.
- `components/ui` stays generic: no shell, money or Supabase imports.
- `components/shell` is the one exception. It is the application frame, so it may
  compose features (profile, sign-out, offline state).

A feature may import another feature's **non-UI** modules (`queries`, `schemas`, pure
logic), for example the dashboard reading account balances. It should not import
another feature's `components/`. When two features need the same widget, move it to
`src/components/`.

## Inside a feature

```
features/<feature>/
├── schemas.ts        Zod input schemas and their inferred types
├── queries.ts        Server-only reads (`import "server-only"`, wrapped in `cache`)
├── actions.ts        Server Actions ("use server"): authorize, validate, write, revalidate
├── <logic>.ts        Pure domain logic, with <logic>.test.ts beside it
└── components/       Server and client components for this feature
```

Conventions:

- A page in `app/` is thin: read params, render a feature component inside `Suspense`.
- Every action re-checks the session, parses input with the feature schema and returns
  `ActionResult` from `lib/actions.ts` (an error **code**, translated on the client).
- Queries throw on database errors; they never return a fake empty or zero result.
- Money is integer minor units end to end; only `lib/money` formats or converts it.
- Calculations that matter (spendable, schedules, forecasts, parsers) are pure functions
  with unit tests, not code inside components.
- Split a file when it passes roughly 300 lines or mixes two jobs.

## Adding a feature

1. Migration in `supabase/migrations/` with RLS, plus a pgTAP test.
2. `npm run db:types` to regenerate `src/lib/supabase/database.types.ts`.
3. `features/<name>/` with `schemas.ts`, `queries.ts`, `actions.ts`, `components/`.
4. Route in `src/app/[locale]/(app)/<name>/page.tsx` and a nav entry in
   `components/shell/nav-items.ts`.
5. Messages in both `messages/en.json` and `messages/km.json`.
6. UI built from the [design system](design-system.md).

## Features

| Folder          | Capability                                               |
| --------------- | -------------------------------------------------------- |
| `accounts`      | Money accounts, balances, reconciliation                 |
| `admin`         | Admin site                                               |
| `assistant`     | Questions answered from the user's records               |
| `auth`          | Sign-up, sign-in, passwords, redirects                   |
| `captures`      | The Add screen, background reading, To check             |
| `categories`    | Built-in and custom categories                           |
| `dashboard`     | Home page, daily briefing, allowance, spendable estimate |
| `fx`            | Exchange rate for estimates                              |
| `help`          | The Help page: how figures are worked out                |
| `imports`       | Bank statements                                          |
| `insights`      | Health score, heatmap, streaks, small repeated expenses  |
| `landing`       | Public front page                                        |
| `notifications` | Inbox, preferences, push and email delivery              |
| `offline`       | Queue for entries made without signal                    |
| `planning`      | Budgets, goals, bills                                    |
| `profile`       | Preferences, photo, data export and account deletion     |
| `reports`       | Month report, week view, statement, CSV                  |
| `transactions`  | Entries, transfers, slip pictures, reading by Gemini     |

## Known debt

- `src/lib/supabase/product.types.ts` and `admin.types.ts` declare some tables and functions
  by hand, and `database.types.ts` was edited to merge them. `npm run db:types` would
  overwrite that edit. Regenerate from the local stack, then remove the hand-written types.
- `offline` and `transactions` import each other. The queue rules in `queue-core.ts` are
  already independent; only the browser wiring in `queue.ts` imports the action.
- Signed-in browser tests run in CI only when the repository variable `E2E_SUPABASE` is `true`.
  Until then they have to be run by hand.
- The reading benchmark holds only made-up slips and phrases. Real, anonymized ones are still needed.
- The Khmer sentences of the daily briefing have not been checked by a Khmer speaker yet.
