# Use cases and user flows

One use case per feature, then the flows a person follows on a phone. The short table and
the five overview diagrams are in [system-overview.md](system-overview.md); this file is
the detailed version and uses the same UC numbers.

**Actors.** _Guest_: not signed in. _User_: signed in. _Admin_: a user with the admin
role. _Scheduler_: the Supabase Cron job that calls the worker every 10 minutes.

**Where things are on a phone.** The tab bar holds Home, Transactions, the raised Add
button, Budgets and More. More opens a sheet with every other page. The header holds
language, theme, the assistant, the notification bell and the account menu.

## Use cases

### UC-01 Create an account and sign in

|                 |                                                                                                                                                                             |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | Guest                                                                                                                                                                       |
| **Goal**        | Reach the dashboard with an account of their own                                                                                                                            |
| **Starts from** | Landing page, Sign in or Create account                                                                                                                                     |
| **Steps**       | 1. Enter name, email and a password that passes the strength check. 2. Open the confirmation email and follow the link or type the code. 3. Sign in. The dashboard opens.   |
| **Other paths** | Sign in with Google where it is enabled. Forgot password: request a reset link, set a new password. A wrong password or an unconfirmed email shows a message and stays put. |
| **Refused**     | A disabled account is sent back to sign in with a message, from every entry point. A protected page opened without a session redirects to sign in and returns after it.     |
| **Result**      | A session, a profile row with the chosen language, and an empty ledger                                                                                                      |

### UC-02 Manage profile and privacy

|                 |                                                                                                                                                                          |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Actor**       | User                                                                                                                                                                     |
| **Goal**        | Make the app speak their language and time, and stay in control of their data                                                                                            |
| **Starts from** | More, Settings                                                                                                                                                           |
| **Steps**       | 1. Set name, language, display currency, timezone, briefing time and payday. 2. Save.                                                                                    |
| **Other paths** | Set an own USD to KHR rate for estimates. Export all data as JSON. Delete the account after typing a confirmation; everything the user owns is removed.                  |
| **Result**      | The interface switches language at once; briefings, the allowance and "today" follow the timezone and payday. Combined totals are estimates in the display currency only |

### UC-03 Manage money accounts

|                 |                                                                                                                                                                                 |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                                                                                                            |
| **Goal**        | Mirror the places where their money really is                                                                                                                                   |
| **Starts from** | More, Accounts                                                                                                                                                                  |
| **Steps**       | 1. New account. 2. Choose cash, bank or e-wallet, the currency (USD or KHR) and the opening balance. 3. Save.                                                                   |
| **Other paths** | Reconcile: enter the real balance; the difference is recorded as an adjustment entry. Archive an account that is no longer used, and restore it later.                          |
| **Rules**       | An entry's currency always equals its account's currency. USD and KHR are never added together; a combined figure is shown only as an estimate marked "≈" with the rate it used |
| **Result**      | Balances per currency on Accounts and on the dashboard                                                                                                                          |

### UC-04 Record an expense or income

|                 |                                                                                                                                                                                        |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                                                                                                                   |
| **Goal**        | Save an entry in a few taps                                                                                                                                                            |
| **Starts from** | The raised Add button, on any page                                                                                                                                                     |
| **Steps**       | 1. Quick add opens on Expense. 2. Type the amount on the keypad and pick USD or KHR. 3. Pick a category chip. 4. Save.                                                                 |
| **Other paths** | Switch to Income. Type or speak a phrase such as "coffee 2.5" and let it fill the form. Add a note. Use the detailed form for a date, another account, or an expense paid with change. |
| **Afterwards**  | On Transactions: move between months, search notes, filter, edit an entry, delete it with undo.                                                                                        |
| **Result**      | One ledger entry. Balances, budgets, the allowance and reports change with it. A repeated submit of the same form does not create a second entry                                       |

### UC-05 Transfer between accounts

|                 |                                                                                                                                             |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                                                                        |
| **Goal**        | Move money between two of their accounts, also between USD and KHR                                                                          |
| **Starts from** | Transactions, Detailed, Transfer                                                                                                            |
| **Steps**       | 1. Choose the two accounts. 2. Enter the amount sent. 3. For different currencies, enter the amount received. 4. Save.                      |
| **Rules**       | Both sides are written together or not at all. The stored rate is the one implied by the two amounts; a suggested rate is only a suggestion |
| **Limits**      | Needs a connection; transfers are not queued offline                                                                                        |
| **Result**      | Two linked entries and the rate that was really applied                                                                                     |

### UC-06 Capture a payment slip

|                 |                                                                                                                                              |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                                                                         |
| **Goal**        | Turn a bank or KHQR slip into an entry without typing it                                                                                     |
| **Starts from** | More, Capture slip; or "From slip" on Transactions; or sharing an image to Kakcent from another app                                          |
| **Steps**       | 1. Take or choose the picture. 2. The text is read on the device. 3. Check amount, currency, date, account and category. 4. Confirm and save |
| **Other paths** | Correct any field before saving, or cancel. Nothing is saved without the confirmation step                                                   |
| **Result**      | One entry. The image is not kept                                                                                                             |

### UC-07 Import a bank statement

|                 |                                                                                                                                                                |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                                                                                           |
| **Goal**        | Bring in many entries at once                                                                                                                                  |
| **Starts from** | More, Imports                                                                                                                                                  |
| **Steps**       | 1. Choose a CSV, XLSX or supported PDF (500 rows, 5 MB). 2. Choose the destination account. 3. Preview and check the rows. 4. Tick the confirmation. 5. Import |
| **Other paths** | Rows already imported are marked and skipped; importing the same file twice adds nothing                                                                       |
| **Result**      | The confirmed rows as entries, with a count of imported and skipped rows. The file is parsed in the browser; only confirmed rows are sent                      |

### UC-08 Read the daily briefing

|                 |                                                                                                                                                                                      |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Actor**       | User                                                                                                                                                                                 |
| **Goal**        | Know where they stand in one minute                                                                                                                                                  |
| **Starts from** | Home                                                                                                                                                                                 |
| **Sees**        | Balance per currency, the daily briefing (budget warnings, remaining budget, goal progress), today's allowance, days until payday, today and this month per currency, recent entries |
| **Other paths** | Tap through to Budgets, Bills, Reports or Notifications. Set payday when it is missing. A balance that looks wrong leads to Reconcile                                                |
| **Result**      | No change to data; the page is a reading of what was recorded and says so                                                                                                            |

### UC-09 Set budgets

|                 |                                                                                                                                              |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                                                                         |
| **Goal**        | Put a monthly limit on all spending or on one category                                                                                       |
| **Starts from** | Budgets tab                                                                                                                                  |
| **Steps**       | 1. Choose the month, currency and category (or the overall budget). 2. Enter the amount and the alert percentage. 3. Save                    |
| **Other paths** | Turn on rollover to add what was left of last month. Edit or delete a budget. Saving the same month, currency and category updates the limit |
| **Result**      | A progress bar per budget, a warning colour past the alert level, and a budget notice when the level is reached (UC-15)                      |

### UC-10 Save towards goals

|                 |                                                                                                                                            |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Actor**       | User                                                                                                                                       |
| **Goal**        | Follow money set aside for something                                                                                                       |
| **Starts from** | More, Goals                                                                                                                                |
| **Steps**       | 1. Enter a name, currency, target amount and an optional date. 2. Save. 3. Add contributions by typing an amount or tapping a quick amount |
| **Other paths** | Edit or delete the goal. Undo a contribution                                                                                               |
| **Rules**       | A contribution tracks savings; it does not move money or create a ledger entry                                                             |
| **Result**      | A progress ring with milestones, the amount still to save, and the pace needed when a date is set                                          |

### UC-11 Manage bills and recurring entries

|                 |                                                                                                                                                                   |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actors**      | User, Scheduler                                                                                                                                                   |
| **Goal**        | Have rent, subscriptions and salary appear by themselves                                                                                                          |
| **Starts from** | More, Bills                                                                                                                                                       |
| **Steps**       | 1. Enter a name, amount, account, category, how often and the next due date. 2. Save. 3. On the due date the Scheduler posts the entry and moves the date forward |
| **Other paths** | Pause, edit or delete a rule. "Process due entries" posts what is due now without waiting                                                                         |
| **Rules**       | Each due date is posted once, however often the worker runs. A disabled account's rules do not run                                                                |
| **Result**      | Entries marked as recurring, an upcoming-bill notice up to three days ahead, and a cash-flow timeline of what is coming                                           |

### UC-12 Review reports and insights

|                 |                                                                                                                                                       |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                                                                                  |
| **Goal**        | Understand where the money went                                                                                                                       |
| **Starts from** | More: This week, Reports, Insights                                                                                                                    |
| **Sees**        | Week view by day; month report by category with a comparison; a printable statement; health score; spending heatmap; streaks; small repeated expenses |
| **Other paths** | Export CSV. Print or save the statement as PDF. "Ask about this report" hands the period to the assistant                                             |
| **Result**      | No change to data. Every figure is per currency; a combined figure is an estimate and is labelled                                                     |

### UC-13 Ask the assistant

|                 |                                                                                                                                                                                                                        |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                                                                                                                                                   |
| **Goal**        | Get an answer in plain words                                                                                                                                                                                           |
| **Starts from** | The assistant button in the header, or More, Assistant                                                                                                                                                                 |
| **Steps**       | 1. Tap a suggested question or type one, in English or Khmer. 2. The app matches it to one of its read tools. 3. The app calculates the answer from the user's records and shows the figures it used                   |
| **Other paths** | With the AI option switched on by the owner and the consent box ticked, the question text goes to the FreeLLMAPI gateway, which only names the tool to use. If the gateway fails, the built-in matcher answers instead |
| **Rules**       | The model never sees records and never produces an amount. The assistant reads; it does not change anything                                                                                                            |
| **Result**      | An answer with its facts, or a help message listing what can be asked                                                                                                                                                  |

### UC-14 Use voice

|                 |                                                                                                                    |
| --------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Actor**       | User                                                                                                               |
| **Goal**        | Speak instead of type                                                                                              |
| **Starts from** | The microphone in quick add or in the assistant                                                                    |
| **Steps**       | 1. Tap the microphone and allow it. 2. Say the entry or the question. 3. Check what was understood. 4. Save or ask |
| **Limits**      | Uses the browser's own speech service, so it depends on the device; Khmer works where the device supports it       |
| **Result**      | A filled form or a question, never a saved entry without a check                                                   |

### UC-15 Receive notifications

|                 |                                                                                                                                                                                            |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Actors**      | User, Scheduler                                                                                                                                                                            |
| **Goal**        | Be told what needs attention, where the user wants to be told                                                                                                                              |
| **Starts from** | Settings, Notification delivery; the bell in the header; More, Notifications                                                                                                               |
| **Steps**       | 1. Keep notifications on in the profile. 2. Allow push on this device. 3. Choose in-app, push and email per kind: briefing, bills, budget alerts, recurring entries, messages from Kakcent |
| **Then**        | Every 10 minutes the Scheduler creates the notices that are due and sends push and email for them. The bell shows the unread count; the inbox lists them with a link to the page concerned |
| **Other paths** | Mark one or all as read. Remove a device. A notice already read in the app is not sent outside. A temporary failure is retried up to five times                                            |
| **Limits**      | Push and email each need their keys on the server; without them that channel says "not configured" and the inbox still works. iPhone delivers push only to the installed app               |
| **Result**      | One notice per event, never a duplicate                                                                                                                                                    |

### UC-16 Record while offline

|                 |                                                                                                                                                                |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                                                                                           |
| **Goal**        | Not lose an entry when there is no signal                                                                                                                      |
| **Starts from** | Quick add, as usual                                                                                                                                            |
| **Steps**       | 1. Save an expense or income with no connection. 2. It is kept on the device and shown as waiting to sync. 3. When the connection returns it is sent by itself |
| **Other paths** | "Sync now". An entry the server refuses is kept as "needs attention" to retry or discard. Optional passphrase encryption of the waiting entries, in Settings   |
| **Rules**       | A waiting entry is not counted in balances. It is sent once, even after a reload or from two tabs. Sign-out warns while entries are waiting                    |
| **Result**      | The same entry as UC-04, a little later                                                                                                                        |

### UC-17 Manage custom categories

|                 |                                                                                     |
| --------------- | ----------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                |
| **Goal**        | Name spending the way they think about it                                           |
| **Starts from** | More, Categories                                                                    |
| **Steps**       | 1. Add category. 2. Choose expense or income, a name, an icon and a colour. 3. Save |
| **Other paths** | Archive a category and restore it later; entries that used it keep it               |
| **Result**      | The category appears in quick add, budgets and reports                              |

### UC-18 Administer users

|                 |                                                                                                                                                       |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | Admin                                                                                                                                                 |
| **Goal**        | Help a user or stop misuse                                                                                                                            |
| **Starts from** | Account menu, Admin, Users                                                                                                                            |
| **Steps**       | 1. Search by name or email. 2. Open the user. 3. Change the role, fix the profile, disable or enable, reset the password, export or delete the data   |
| **Rules**       | Checked in the app and again in the database. A reason is asked for and written to the audit log. A user who is not an admin is sent to the dashboard |
| **Result**      | The change, and an audit record of who did it and why                                                                                                 |

### UC-19 Administer records and jobs

|                      |                                                                                                                                                                                             |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**            | Admin                                                                                                                                                                                       |
| **Goal**             | Correct data and keep the background work healthy                                                                                                                                           |
| **Starts from**      | Admin: Transactions, records, Notifications, Background jobs, Audit log                                                                                                                     |
| **Steps**            | Edit, delete or restore a user's entry, budget, goal or rule with a reason. Send an announcement. On Background jobs, read the scheduler state, the delivery counts and each run; "Run now" |
| **Scheduler states** | Running; set up and waiting for its first run; not set up (Vault values missing); switched off; the worker is not answering                                                                 |
| **Result**           | Corrected records with an audit trail, and a clear answer to "are notifications going out?"                                                                                                 |

### UC-20 Connect a bank directly

Not built. Only if a bank offers an authorized API; nothing depends on it.

## User flows

### A. First day

```mermaid
flowchart LR
  A([Open Kakcent]) --> B[Create account]
  B --> C[Confirm email]
  C --> D[Sign in]
  D --> E[Home is empty]
  E --> F[More, Accounts: add cash and bank]
  F --> G[Add button: first expense]
  G --> H[Settings: language, payday, briefing time]
  H --> I[Allow notifications on this phone]
  I --> J([Home shows balances and the briefing])
```

### B. Add an expense from anywhere

```mermaid
flowchart LR
  A([Any page]) --> B[Tap the raised Add button]
  B --> C[Quick add opens on Expense]
  C --> D{How to enter?}
  D -- Keypad --> E[Amount, currency]
  D -- Phrase or voice --> F[Form is filled from the text]
  E --> G[Pick a category chip]
  F --> G
  G --> H[Save expense]
  H --> I{Connection?}
  I -- Yes --> J[Entry saved]
  I -- No --> K[Waiting to sync on this phone]
  K -- Back online --> J
  J --> L([Lists, balances and budgets update])
```

### C. Finding a page on a phone

```mermaid
flowchart LR
  A([Tab bar]) --> B{Which?}
  B -- Home --> C[Dashboard]
  B -- Transactions --> D[Month list, search, filters]
  B -- Budgets --> E[Budgets]
  B -- More --> F[Sheet with 12 pages]
  F --> G[Accounts, This week, Capture slip]
  F --> H[Goals, Bills, Reports, Insights]
  F --> I[Assistant, Categories, Imports, Notifications, Settings]
  G --> J([Sheet closes, page opens, More stays highlighted])
  H --> J
  I --> J
```

### D. Plan the month

```mermaid
flowchart LR
  A([Budgets]) --> B[Set an overall limit and an alert level]
  B --> C[Add limits for the categories that matter]
  C --> D[Bills: add rent, internet, salary with due dates]
  D --> E[Goals: add a target]
  E --> F[During the month: Home shows what is left and today's allowance]
  F --> G{Alert level reached?}
  G -- Yes --> H[Budget notice in the bell, by push or email]
  H --> I[Open Budgets, then Reports to see why]
  G -- No --> J([Keep recording])
  I --> J
```

### E. From a slip or a statement

```mermaid
flowchart LR
  A([Have a slip or a file]) --> B{Which?}
  B -- Slip --> C[Capture slip, or share the image to Kakcent]
  C --> D[Text read on the phone]
  D --> E[Check every field]
  E --> F[Confirm and save]
  B -- Statement --> G[Imports: choose file and account]
  G --> H[Preview rows]
  H --> I[Tick the confirmation]
  I --> J[Import: duplicates skipped]
  F --> K([Entries in the ledger])
  J --> K
```

### F. A notification, end to end

```mermaid
flowchart LR
  A([Supabase Cron, every 10 minutes]) --> B[Database reads app URL and secret from Vault]
  B --> C[POST /api/jobs/run]
  C --> D{Secret valid?}
  D -- No --> E[401, shown as failing in Admin]
  D -- Yes --> F[Post due recurring entries, once each]
  F --> G[Create briefing, bill and budget notices, once each]
  G --> H{User's choice for this kind}
  H -- In app --> I[Bell count and inbox]
  H -- Push --> J[Web Push to the user's devices]
  H -- Email --> K[Email in the user's language]
  J --> L{Delivered?}
  K --> L
  L -- Temporary failure --> M[Retry later, five attempts]
  L -- Yes --> N[(Delivery recorded)]
  I --> O([User taps the notice and lands on the page concerned])
  N --> O
```

### G. Ask a question

```mermaid
flowchart LR
  A([Assistant]) --> B[Type, speak or tap a suggestion]
  B --> C[Built-in matcher picks a read tool]
  C --> D{AI option on and consent ticked?}
  D -- No --> F
  D -- Yes --> E[Question text to the FreeLLMAPI gateway, which names a tool]
  E -- Usable reply --> F[App reads the user's own records]
  E -- Failed or unusable --> F
  F --> G[App calculates every figure]
  G --> H([Answer with the facts behind it])
```

### H. No signal

```mermaid
flowchart LR
  A([Quick add, no connection]) --> B[Save]
  B --> C[Kept on this phone, shown as waiting]
  C --> D{Connection back?}
  D -- Yes --> E[Sent with its original key]
  E --> F{Server answer}
  F -- Saved or already saved --> G([In the ledger once])
  F -- Refused --> H[Needs attention: retry or discard]
  D -- Not yet --> I[Sync now, or wait]
  I --> D
```

### I. Balance looks wrong

```mermaid
flowchart LR
  A([Home or Accounts]) --> B[Open the account]
  B --> C[Reconcile: type the real balance]
  C --> D{Difference?}
  D -- None --> E[Marked as checked]
  D -- Some --> F[Adjustment entry recorded]
  E --> G([Balance trusted again])
  F --> G
```

### J. Admin checks that jobs run

```mermaid
flowchart LR
  A([Admin, Background jobs]) --> B{Scheduler state}
  B -- Running --> C[Read run history and delivery counts]
  B -- Not set up --> D[Store app URL and secret in Supabase Vault]
  B -- Not answering --> E[Check the stored URL and that the secret matches the app]
  B -- Switched off --> F[Re-enable the cron job in the database]
  D --> G[Wait for the next tick, or Run now]
  E --> G
  F --> G
  G --> C
  C --> H([Failed items are listed per run and retried])
```
