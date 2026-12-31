# User guide

How to use Kakcent, and what every part of it does. The screenshots show the real app with
made-up people and amounts.

Contents: [Your first five minutes](#your-first-five-minutes) · [How do I…](#how-do-i) ·
[Every feature](#every-feature)

![The landing page in English on a laptop and in Khmer on a phone](images/landing.png)

## Your first five minutes

1. Open [kakcent.vercel.app](https://kakcent.vercel.app) and choose **Create account**, or
   continue with Google. With email, open the confirmation message and follow the link.
2. Choose your cash: riel, dollars or both, in one tap. For a bank or e-wallet, open
   **Accounts → New account**. Add one account for each place you keep money, with its
   currency and what is in it now.
3. Press the **+** button. Say the expense or photograph the slip, and leave. Or choose
   **Type it**.
4. Once a day, press **+** again, correct what is unclear under **To check** and press **Confirm all**.
5. Open **Settings** and set your language, payday and reminder times.
6. Under **Settings → Notifications**, allow push on this device.

To install it, open the browser menu and choose **Install app** or **Add to Home Screen**.
On an iPhone, push works only in the installed app.

## How do I…

| I want to…                         | Do this                                                                |
| ---------------------------------- | ---------------------------------------------------------------------- |
| Check what I snapped or said today | The **+** button, then **To check**                                    |
| Change the evening reminder        | **Settings → Notifications → Evening reminder**                        |
| Move money between accounts        | The **+** button, **Type it**, then **More options**                   |
| Fix or delete an entry             | **Transactions**, then **⋯** on the row. A deleted entry can be undone |
| Be warned before I overspend       | **Budgets → New budget**, then set the alert percentage                |
| Record rent or salary by itself    | **Bills → New rule**                                                   |
| Save for something                 | **Goals → New goal**, then add contributions                           |
| Bring in a bank statement          | **Imports**, choose the file and account, check the rows, confirm      |
| Correct a balance that looks off   | **Accounts → ⋯ → Reconcile**, then enter the real balance              |
| See where the money went           | **Reports**, then choose the month                                     |
| Change language or theme           | The account menu, top right                                            |
| Change my photo or password        | **Settings → Profile**                                                 |
| Get a copy of my data              | **Settings → Data**                                                    |
| See how a figure is worked out     | **Help**                                                               |

On a phone, pages that are not in the bottom bar are under **More**.

## Every feature

### Record money

![Adding an entry, the transaction list and the accounts page on a phone](images/record.png)

| Feature                 | What it does                                                                                                                                    |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Type it**             | A keypad, or a phrase such as `coffee 2.5` or `lunch 8000 riel`. **More options** adds a date, a transfer or change                             |
| **Voice**               | Say the entry in Khmer or English, where the browser supports speech. Say several at once: "coffee 2 dollars and lunch 3 dollars"               |
| **Payment slips**       | Photograph, upload or share a slip and leave. It is read on your device in the background, and the picture is kept with the entry               |
| **To check**            | Everything you snapped or said, in one list. Nothing counts until you confirm it. An unclear amount is left for you, with the picture beside it |
| **Transfers**           | Between your own accounts, also dollars to riel. The rate you really got is stored                                                              |
| **Expense with change** | Pay in one account and get change back in another                                                                                               |
| **Accounts**            | Cash, bank and e-wallet accounts, with archive, and reconcile to match the real balance                                                         |
| **Statement import**    | CSV, XLSX or a supported PDF, with a preview. Rows already imported are skipped                                                                 |
| **Categories**          | A built-in list plus your own, with an icon and colour                                                                                          |
| **Offline**             | Without signal, expenses and income wait on the device and are sent once you are back online                                                    |

### Plan

![Budgets on a laptop and a phone](images/plan.png)

- **Budgets** for the whole month or one category, with optional rollover.
- **Spending alerts.** Choose a percentage of the budget (80% at first). When spending
  reaches it, Kakcent notifies you in the app and, if you turned them on, by push or email.
- **You can spend today:** what is left of today's share of your budget. Open the line below it
  for the figure from your balances until payday.

![Savings goals, bills and the week view on a phone](images/bills.png)

- **Savings goals** with progress, milestones and the amount to save each week.
- **Bills and recurring entries** that post themselves on the due date, with a reminder up
  to three days before.

### Understand

![Reports on a laptop and insights on a phone](images/reports.png)

- **Reports** by month and category, compared with the month before, with a forecast, a
  printable statement and CSV export.
- **This week**, day by day, compared with the same days of last week.
- **Insights:** a health score, a year of spending as a heatmap, logging streaks and small
  repeated expenses.
- **Daily briefing** on Home: up to three sentences about what matters today, such as a budget that
  will not last or a bill that is due. Tap the speaker to hear it. A notice comes at the time you
  choose, and an **evening reminder** when something waits to be checked.

![The assistant, statement import and settings on a phone](images/assistant.png)

- **Assistant.** Ask "How much did I spend this week?", "How much on food in November?" or
  "What did I spend at Brown Coffee last month?" in Khmer or English. The app
  calculates every figure from your own records. Go on with a short question: "And last month?",
  "What about transport?" or "ចុះខែមុនវិញ?".

### Khmer, English, light and dark

![The app in Khmer, with a Khmer calendar](images/khmer.png)

![The app in dark mode on a laptop and a phone](images/dark.png)

- Switch language and theme from the account menu. The theme can follow your device.
- Install it on a phone or laptop like an app (PWA).
- Notifications in the app, by push or by email, chosen per kind. Push messages never show
  amounts, because they can appear on a locked screen.

### Your account

- Sign in with email and password, or Google.
- A profile photo, uploaded or taken from your Google account. Change or remove it any time.
- Change your password, export everything as JSON, or delete your account and its data.

### Admin site

![The admin overview on a laptop and the user list on a phone](images/admin.png)

Administrators land here after signing in. They can manage users and roles, correct
records, send announcements and watch the background jobs. Changes are written to an
audit log.

The overview starts with anything that needs attention, then shows how many entries were
added each day and how: by voice, from a receipt or typed. In a list, open **⋯** on a row to
edit, delete or restore it, and give the reason in the same window. **New notice** on the
Notifications page writes to every user.
