# Use cases and user flows

One use case per feature, then the flows a person follows on a phone. The short table and
the five overview diagrams are in [system-overview.md](system-overview.md); this file is
the detailed version and uses the same UC numbers.

**Actors.** _Guest_: not signed in. _User_: signed in. _Admin_: a user with the admin
role. _Scheduler_: the Supabase Cron job that calls the worker every 10 minutes.

**Where things are on a phone.** The tab bar holds Home, Transactions, the raised Add
button (add entries and check them), Budgets and More. More opens a sheet with every other page. The header holds
the assistant, the notification bell and the account menu, where language and theme are.

## Use cases

### UC-01 Create an account and sign in

|                 |                                                                                                                                                                                                                     |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | Guest                                                                                                                                                                                                               |
| **Goal**        | Reach the dashboard with an account of their own                                                                                                                                                                    |
| **Starts from** | Landing page, Sign in or Create account                                                                                                                                                                             |
| **Steps**       | 1. Enter name, email and a password that passes the strength check. 2. Open the confirmation email and follow the link or type the code. 3. Sign in. The dashboard opens; an administrator lands on the admin site. |
| **Other paths** | Continue with Google; the Google photo is copied to the profile. Forgot password: request a reset link, set a new password. A wrong password or an unconfirmed email shows a message and stays put.                 |
| **Refused**     | A disabled account is sent back to sign in with a message, from every entry point. A protected page opened without a session redirects to sign in and returns after it.                                             |
| **Result**      | A session, a profile row with the chosen language, and an empty ledger                                                                                                                                              |

### UC-02 Manage profile and privacy

|                 |                                                                                                                                                                                                                                                                                                              |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Actor**       | User                                                                                                                                                                                                                                                                                                         |
| **Goal**        | Make the app speak their language and time, and stay in control of their data                                                                                                                                                                                                                                |
| **Starts from** | More, Settings                                                                                                                                                                                                                                                                                               |
| **Steps**       | 1. Upload a photo. 2. Set name, language, display currency, timezone, briefing time, evening reminder and payday. 3. Save.                                                                                                                                                                                   |
| **Other paths** | Remove the photo, or go back to the Google one. Change the password after entering the current one; a Google-only user gets a link by email instead. Set an own USD to KHR rate for estimates. Export all data as JSON. Delete the account after typing a confirmation; everything the user owns is removed. |
| **Result**      | The interface switches language at once; briefings, the allowance and "today" follow the timezone and payday. Combined totals are estimates in the display currency only                                                                                                                                     |

### UC-03 Manage money accounts

|                 |                                                                                                                                                                                              |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                                                                                                                         |
| **Goal**        | Mirror the places where their money really is                                                                                                                                                |
| **Starts from** | More, Accounts                                                                                                                                                                               |
| **Steps**       | The first time: one tap on cash in riel, in dollars or both. Otherwise: 1. New account. 2. Choose cash, bank or e-wallet, the currency (USD or KHR) and the opening balance. 3. Save.        |
| **Other paths** | Reconcile: enter the real balance; the difference is recorded as an adjustment, which does not count as spending or income. Archive an account that is no longer used, and restore it later. |
| **Rules**       | An entry's currency always equals its account's currency. USD and KHR are never added together; a combined figure is shown only as an estimate marked "≈" with the rate it used              |
| **Result**      | Balances per currency on Accounts and on the dashboard                                                                                                                                       |

### UC-04 Record an expense or income

|                 |                                                                                                                                                                                                                |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                                                                                                                                           |
| **Goal**        | Record a spend in seconds by saying it or showing it, and check it later; typing is the fallback                                                                                                               |
| **Starts from** | The raised Add button, on any page. It opens the Add screen: a large microphone button with a Khmer/English switch, Photo, Upload and Type it, and the list To check                                           |
| **Steps**       | 1. Say the entry, for example "lunch 8000 riel" (UC-14), or photograph the slip (UC-06). 2. "Got it" appears; leave, or add the next one. 3. Once a day, confirm the list To check on the same screen (UC-21). |
| **Other paths** | Type it: the keypad, currency switch and category chips, or a typed phrase such as "coffee 2.5". Switch to Income. "More options" opens the full form (date, transfer, change) with what was entered.          |
| **Afterwards**  | On Transactions: move between months, search notes, filter, edit an entry, delete it with undo. Deleting an expense also deletes the change recorded with it.                                                  |
| **Result**      | A captured item waits under To check and counts nowhere until it is confirmed. A typed entry is saved at once. A repeated submit does not create a second entry                                                |

### UC-05 Transfer between accounts

|                 |                                                                                                                                             |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                                                                        |
| **Goal**        | Move money between two of their accounts, also between USD and KHR                                                                          |
| **Starts from** | The Add screen, "Type it", then "More options"                                                                                              |
| **Steps**       | 1. Choose the two accounts. 2. Enter the amount sent. 3. For different currencies, enter the amount received. 4. Save.                      |
| **Rules**       | Both sides are written together or not at all. The stored rate is the one implied by the two amounts; a suggested rate is only a suggestion |
| **Limits**      | Needs a connection; transfers are not queued offline                                                                                        |
| **Result**      | Two linked entries and the rate that was really applied                                                                                     |

### UC-06 Capture a payment slip

|                 |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Goal**        | Turn a slip, receipt or invoice into an entry without typing it, and keep the picture with the entry                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Starts from** | The Add button, then Photo or Upload; or sharing an image to Kakcent from another app                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Steps**       | 1. Take or choose the picture. 2. "Got it" appears; the picture is kept on the device, sent to the private storage, and read in the background while Kakcent is open. 3. Confirm it under To check (UC-21).                                                                                                                                                                                                                                                                                                                |
| **Other paths** | If Kakcent is closed first, reading continues the next time it is opened. Without a connection the picture waits on the device. If AI finds no amount or does not answer, the picture is read on the phone. Open the picture later from the paperclip on the entry in Transactions                                                                                                                                                                                                                                         |
| **Rules**       | An amount that is not clear is left empty for the user, never guessed. A slip that clearly says money was received becomes income; everything else is an expense. Gemini reads for every user once the server owner enables it; otherwise the device does. What is sent then: the picture, the user's category names and currencies. Never balances, past entries or account names. The reply is checked: the amount must be exact for its currency, the category must be one the user has, an implausible date is dropped |
| **Result**      | After confirming, one entry with its picture. The picture is in a private Supabase Storage bucket, in the user's own folder. It is removed when the item is discarded or the account is deleted                                                                                                                                                                                                                                                                                                                            |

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

|                 |                                                                                                                                                                                                                                                                                               |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                                                                                                                                                                                                                          |
| **Goal**        | Know where they stand in one minute                                                                                                                                                                                                                                                           |
| **Starts from** | Home                                                                                                                                                                                                                                                                                          |
| **Sees**        | Balance per currency, the daily briefing (up to three sentences about what matters today: a budget, a bill, unusual spending, missing entries, the week or a goal), what can be spent today (with the figure until payday folded below it), today and this month per currency, recent entries |
| **Other paths** | Tap the speaker to hear the briefing. Tap through to Budgets, Bills, Reports or Notifications. Set payday when it is missing. A balance that looks wrong leads to Reconcile                                                                                                                   |
| **Result**      | No change to data; the page is a reading of what was recorded and says so                                                                                                                                                                                                                     |

### UC-09 Set budgets

|                 |                                                                                                                                                                                                     |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                                                                                                                                |
| **Goal**        | Put a monthly limit on all spending or on one category                                                                                                                                              |
| **Starts from** | Budgets tab                                                                                                                                                                                         |
| **Steps**       | 1. Choose the month, currency and category (or the overall budget). 2. Enter the amount and the alert percentage. 3. Save                                                                           |
| **Other paths** | Turn on rollover to add what was left of last month. Edit or delete a budget. Saving the same month, currency and category updates the limit                                                        |
| **Result**      | A progress bar per budget, a warning colour past the alert level, and one budget notice when the level is reached (UC-15). To hear about 100% as well, change the percentage after the first notice |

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

|                 |                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| **Goal**        | Get an answer in plain words                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Starts from** | The assistant button in the header, or More, Assistant                                                                                                                                                                                                                                                                                                                                                                                               |
| **Steps**       | 1. Tap a suggested question or type one, in English or Khmer. 2. The app matches it to one of its read tools. 3. The app calculates the answer from the user's records and shows the figures it used. 4. Go on with a short question such as "and last month?" or "what about transport?", or tap one that is offered                                                                                                                                |
| **Other paths** | With Gemini switched on by the owner, the question text goes to Google Gemini, which only names the tool to use. If it fails, the built-in matcher answers instead                                                                                                                                                                                                                                                                                   |
| **Rules**       | Gemini gets the question, today's date, the names of the user's categories and what the question before was about; it never sees records or answers and never produces an amount. A period can be a day, week, month, named month or year; for a time that cannot be shown, such as two weeks ago, the help message is given instead of figures for another time; a shop is looked up in the notes. The assistant reads; it does not change anything |
| **Result**      | An answer with its facts, or a help message listing what can be asked                                                                                                                                                                                                                                                                                                                                                                                |

### UC-14 Use voice

|                 |                                                                                                                                                                                                                                                                                                                                                           |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                                                                                                                                                                                                                                                                                      |
| **Goal**        | Speak instead of type                                                                                                                                                                                                                                                                                                                                     |
| **Starts from** | The large microphone on the Add screen; also the microphone in the assistant                                                                                                                                                                                                                                                                              |
| **Steps**       | 1. Choose Khmer or English and tap the microphone. 2. Say the entry or the question. 3. On the Add screen the words are kept at once and wait under To check, one item for each thing with its own price; in the assistant they become the question. With Gemini on, the voice is recorded and Gemini understands it, in the background on the Add screen |
| **Limits**      | Without Gemini it uses the browser's own speech service, so it depends on the device and browser. When it does not work, a message says so and the same words can be typed                                                                                                                                                                                |
| **Result**      | A captured item or a question, never a counted entry without a check                                                                                                                                                                                                                                                                                      |

### UC-15 Receive notifications

|                 |                                                                                                                                                                                                                                                                                                 |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actors**      | User, Scheduler                                                                                                                                                                                                                                                                                 |
| **Goal**        | Be told what needs attention, where the user wants to be told                                                                                                                                                                                                                                   |
| **Starts from** | Settings, Notification delivery; the bell in the header; More, Notifications                                                                                                                                                                                                                    |
| **Steps**       | 1. Keep notifications on in the profile. 2. Allow push on this device. 3. Choose in-app, push and email per kind: briefing, evening check, bills, budget alerts, recurring entries, messages from Kakcent. The evening check has its own time in Settings and is sent only when something waits |
| **Then**        | Every 10 minutes the Scheduler creates the notices that are due and sends push and email for them. The bell shows the unread count; the inbox lists them with a link to the page concerned                                                                                                      |
| **Other paths** | Mark one or all as read. Remove a device. A notice already read in the app is not sent outside. A temporary failure is retried up to five times                                                                                                                                                 |
| **Limits**      | Push and email each need their keys on the server; without them that channel says "not configured" and the inbox still works. iPhone delivers push only to the installed app                                                                                                                    |
| **Result**      | One notice per event, never a duplicate                                                                                                                                                                                                                                                         |

### UC-16 Record while offline

|                 |                                                                                                                                                                |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                                                                                           |
| **Goal**        | Not lose an entry when there is no signal                                                                                                                      |
| **Starts from** | The Add screen, Type it                                                                                                                                        |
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
| **Result**      | The category appears when adding or checking an entry, in budgets and in reports    |

### UC-18 Administer users

|                 |                                                                                                                                                                                                               |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | Admin                                                                                                                                                                                                         |
| **Goal**        | Help a user or stop misuse                                                                                                                                                                                    |
| **Starts from** | Admin site, Users                                                                                                                                                                                             |
| **Steps**       | 1. Search by name or email. 2. Open the user. 3. Change the role, fix the profile, disable or enable, reset the password, export or delete the data                                                           |
| **Rules**       | Checked in the app and again in the database. A reason is asked for and written to the audit log. A user who is not an admin is sent to the dashboard. An admin can open the normal app from the account menu |
| **Result**      | The change, and an audit record of who did it and why                                                                                                                                                         |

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

### UC-21 Check the day

|                 |                                                                                                                                                                     |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**       | User                                                                                                                                                                |
| **Goal**        | Go through the whole day's spending in about a minute                                                                                                               |
| **Starts from** | The Add button, the card on Home, or the evening reminder                                                                                                           |
| **Steps**       | 1. Look down the list; the total per currency is at the bottom. 2. Tap an item to correct it, with its picture beside the fields. 3. Confirm all                    |
| **Other paths** | An item without a clear amount or account is marked and left out of Confirm all until it is filled in. Discard removes an item and its picture                      |
| **Rules**       | Nothing here counts in balances, budgets or reports before it is confirmed. Confirming twice, or from two devices, creates one entry. Confirming needs a connection |
| **Result**      | One entry per confirmed item, dated on the day printed or said (at most 31 days back) or else when it was captured, with its picture                                |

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
  G --> H[Settings: language, payday, reminder times]
  H --> I[Allow notifications on this phone]
  I --> J([Home shows balances and the briefing])
```

### B. Add an expense from anywhere

```mermaid
flowchart LR
  A([Any page]) --> B[Tap the raised Add button]
  B --> C[Add screen]
  C --> D{How to enter?}
  D -- Speak --> F[Words or recording kept, understood in the background]
  D -- Photo or upload --> P[Picture kept, read in the background]
  D -- Type it --> E[Keypad, currency, category]
  P --> G[To check, on the same screen: correct what is unclear]
  F --> G
  G --> H[Confirm and save]
  E --> H
  H --> I{Connection?}
  I -- Yes --> J[Entry saved]
  I -- No --> K[Waiting to sync on this phone]
  K -- Back online --> J
  J --> M[Picture, if any, stored privately with the entry]
  M --> L([Lists, balances and budgets update])
```

### C. Finding a page on a phone

```mermaid
flowchart LR
  A([Tab bar]) --> B{Which?}
  B -- Home --> C[Dashboard]
  B -- Transactions --> D[Month list, search, filters]
  B -- Budgets --> E[Budgets]
  B -- Add --> K[Add entries and check them]
  B -- More --> F[Sheet with 12 pages]
  F --> G[Accounts, This week]
  F --> H[Goals, Bills, Reports, Insights]
  F --> I[Assistant, Categories, Imports, Notifications, Settings, Help]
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
  B -- Slip or invoice --> C[Add: take a photo, upload, or share the image to Kakcent]
  C --> C1([Got it: close the app])
  C --> D{Gemini on?}
  D -- Yes --> D1[Read by Google Gemini in the background]
  D -- No, or it failed --> D2[Read on the phone in the background]
  D1 --> E[To check: correct what is unclear]
  D2 --> E
  E --> F[Confirm and save]
  F --> F1[Picture stored privately with the entry]
  B -- Statement --> G[Imports: choose file and account]
  G --> H[Preview rows]
  H --> I[Tick the confirmation]
  I --> J[Import: duplicates skipped]
  F1 --> K([Entries in the ledger])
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
  C --> D{Gemini on?}
  D -- No --> F
  D -- Yes --> E[Question and the subject of the one before to Google Gemini, which names a tool]
  E -- Usable reply --> F[App reads the user's own records]
  E -- Failed or unusable --> F
  F --> G[App calculates every figure]
  G --> H([Answer with the facts behind it])
  H -- "And last month?" --> C
```

### H. No signal

```mermaid
flowchart LR
  A([Type it, no connection]) --> B[Save]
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
