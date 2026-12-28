# Design system — កាក់សេន (Kakcent)

In force for all interface code. The logo has its own colours
([brand-identity.md](brand-identity.md)). A rebrand changes only the token values in
`src/app/globals.css`, never the component code.

**Source of truth:** `src/app/globals.css` (tokens) and `src/components/` (components).
This file explains how to use them. If the two disagree, the code is right and this
file needs a fix.

## 1. Principles

1. **Tokens, not values.** Components use semantic classes (`bg-card`, `text-muted-foreground`,
   `text-expense`). No hex codes, no Tailwind palette colours (`text-red-500`), no
   arbitrary sizes (`text-[11px]`) in feature code.
2. **Khmer first.** Every screen must read well in Khmer: taller line height, no
   negative letter spacing, no uppercase styling on Khmer text, room for labels that
   are longer than their English version.
3. **Phone first.** Layouts start at 360px wide with a bottom tab bar and grow into
   the sidebar layout at `md`. Touch targets are at least 44px tall on phones.
4. **Money is exact and calm.** Amounts use `MoneyText`, tabular digits, and colour
   only when direction matters (income / expense). Currencies are never mixed in one
   total.
5. **Both themes always.** Every token has a light and a dark value. Never style
   for one theme only.

## 2. Colour tokens

Use the Tailwind class built from the token name: `bg-primary`, `text-primary-foreground`,
`border-border`, `ring-ring`.

### Surfaces and text

| Token                            | Use for                                            |
| -------------------------------- | -------------------------------------------------- |
| `background` / `foreground`      | Page background and default text                   |
| `card` / `card-foreground`       | Cards and raised panels                            |
| `popover` / `popover-foreground` | Menus, selects, dialogs, sheets                    |
| `muted` / `muted-foreground`     | Quiet backgrounds; secondary text, hints, metadata |
| `border`, `input`, `ring`        | Dividers, form control borders, focus ring         |
| `sidebar-*`                      | Sidebar only                                       |

### Brand and actions

| Token                                      | Use for                                                                                                                                     |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `primary` / `primary-foreground`           | The one main action per view; active nav item; links                                                                                        |
| `secondary` / `secondary-foreground`       | Supporting actions                                                                                                                          |
| `accent` / `accent-foreground`             | Soft highlight: icon tiles, hover and selected rows. It is a **background**; pair it with `text-accent-foreground`, never use `text-accent` |
| `emphasis` / `emphasis-foreground`         | The filled card behind a page's headline balance. Brand blue in both themes                                                                 |
| `brand-ocean`, `brand-steel`, `brand-cyan` | Logo and illustration only. Do not build UI surfaces with these                                                                             |

Primary is a steel blue (`#1b4d72`) in light mode and its teal (`#64b3c2`) in dark
mode, where the blue is too dark to read as text or an active state. `accent` and the
sidebar tints are the blue at low strength; `secondary`, `muted` and borders are neutral
zinc greys on a slate page (`#f8fafc`, dark `#090e15`). Teal is also the second chart
series. Income is emerald, expense is rose, warning is amber.

### Meaning

| Token                 | Use for                                                    |
| --------------------- | ---------------------------------------------------------- |
| `income`              | Money in: positive amounts, income totals                  |
| `expense`             | Money out, when direction needs emphasis                   |
| `success`             | A completed or healthy state (goal reached, reconciled)    |
| `warning`             | Needs attention soon, as a **fill or tint**: bars, panels  |
| `warning-strong`      | The same meaning as **text or an icon** on a plain surface |
| `destructive`         | Errors and irreversible actions (delete, remove user)      |
| `chart-1` … `chart-5` | Data series, in that order                                 |

Rules:

- Colour is never the only signal. Pair it with a sign (`+` / `−`), an icon or a label.
- `expense` is not `destructive`. Spending money is normal; deleting data is dangerous.
- Tinted panels use the token with opacity: `border-warning/40 bg-warning/10`.
- `text-warning` fails contrast on white. Use `text-warning-strong` for words and icons.
- A native `<progress>` is styled from tokens in `globals.css`. Its fill is the text
  colour: `text-warning-strong` for a budget that reached its alert, `text-expense` only for one
  that is over its limit (`budgetTone`).
- `expense` and `warning-strong` keep at least 4.5:1 as text on the page, cards, `muted` and
  `accent`. Check all four before changing either.

## 3. Typography

One family for Khmer and Latin: **Kantumruy Pro** (`font-sans`, also `font-heading`).
**Geist Mono** (`font-mono`) is for references, IDs and audit data only.

| Role                 | Classes                                                         | Where                                           |
| -------------------- | --------------------------------------------------------------- | ----------------------------------------------- |
| Page title           | `font-heading text-xl font-semibold tracking-tight md:text-2xl` | `PageHeader`                                    |
| Hero amount          | `text-2xl` or `text-3xl font-semibold tabular`                  | Dashboard spendable, account total              |
| Section / card title | `font-heading text-base font-medium`                            | `CardTitle`, `EmptyState`                       |
| Body                 | `text-sm`                                                       | Default for almost everything                   |
| Secondary            | `text-sm text-muted-foreground`                                 | Descriptions                                    |
| Caption              | `text-xs text-muted-foreground`                                 | Hints, timestamps, field errors                 |
| Micro                | `text-2xs` (11px)                                               | Tab-bar labels, audit metadata. Nothing smaller |

- Weights: `font-medium` for emphasis, `font-semibold` for titles and totals. No `font-bold`.
- Khmer text gets `line-height: 1.7` automatically through `:lang(km)`. Do not set a
  tight `leading-*` on text that can be Khmer, and do not apply `uppercase` or
  `tracking-*` to it.
- Mark Khmer text inside an English screen with `lang="km"`.

## 4. Spacing and layout

Tailwind's 4px scale. The steps actually used:

| Step                  | Use                                      |
| --------------------- | ---------------------------------------- |
| `gap-1` / `gap-1.5`   | Icon to label, inside a control          |
| `gap-2`               | Items in a row (buttons, chips)          |
| `gap-3` / `space-y-3` | Rows in a list, fields in a compact form |
| `space-y-4`           | Fields in a form, content inside a card  |
| `space-y-6`           | Sections of a page                       |

- Page container: `mx-auto w-full max-w-5xl px-4 md:px-6` (set once in the app layout;
  pages do not add their own outer padding).
- Cards own their padding through `--card-spacing` (16px, or 12px with `size="sm"`).
- Breakpoints: design for phone, then `sm` (640) for two-column forms, `md` (768) for
  the sidebar layout. Avoid `lg` and up unless a table truly needs it. Home is the exception: two
  columns from `lg`, where they fit beside the sidebar.
- Fixed bars respect the device edges with `pb-safe` / `pt-safe`. Page content keeps
  `pb-24` on phones so the tab bar never covers the last row.

## 5. Shape, elevation and motion

| Token                          | Value  | Use                         |
| ------------------------------ | ------ | --------------------------- |
| `rounded-md`                   | 9.6px  | Small controls, menu items  |
| `rounded-lg`                   | 12px   | Buttons, inputs, icon tiles |
| `rounded-xl`                   | 16.8px | Dialogs, empty states       |
| `rounded-2xl`                  | 21.6px | Cards, launcher tiles       |
| `rounded-full` / `rounded-4xl` | pill   | Avatars, badges             |

All radii derive from `--radius` (0.75rem); change that one value to restyle the app.

- **Elevation:** cards have a hairline (`ring-1 ring-foreground/8`) and the faintest
  shadow (`shadow-xs`). Shadows are for things that float above the page: `shadow-md` for menus and
  popovers, `shadow-lg` for dialogs and sheets.
- **Motion:** `duration-100` for hover and press, `duration-200` for overlays entering,
  with `ease-standard`. Animate opacity and transform only. Reduced-motion preference is
  honoured globally; do not add motion that carries meaning on its own.
- **Focus:** every interactive element shows the `ring-ring/50` focus ring. Never remove
  an outline without replacing it.

## 6. Components

Three levels. Reach for the lowest one that fits before writing a new one.

### Primitives — `src/components/ui/`

shadcn/ui (style `base-nova`, on Base UI). Add new ones with `npx shadcn add <name>`;
do not hand-write a primitive that shadcn provides, and do not put app or domain logic
in this folder.

Available: `alert-dialog`, `badge`, `button`, `card`, `dialog`, `dropdown-menu`, `input`,
`label`, `popover`, `separator`, `sheet`, `sidebar`, `skeleton`, `sonner`, `tabs`, `tooltip`.

**Button**

| Variant       | Use when                                   |
| ------------- | ------------------------------------------ |
| `default`     | The single main action of a view or dialog |
| `outline`     | Secondary actions next to a main one       |
| `secondary`   | A filled but quiet action                  |
| `ghost`       | Toolbar and icon buttons                   |
| `destructive` | Delete, remove, sign out everywhere        |
| `link`        | Inline navigation inside text              |

Sizes `xs`, `sm`, `default`, `lg` and the matching `icon-*`. On touch devices
(`pointer-coarse`) every size grows by itself: `sm`, `default` and the icon sizes to
40px, `lg` to 44px, inputs, selects and tab lists to 44px. Do not add your own `h-11` for phones. Use `lg` for the primary
action of a form. Icon-only buttons need an `aria-label`. Links that look
like buttons use `render={<Link href="…" />}`; `Button` detects this and sets Base UI's
`nativeButton` itself.

### App components — `src/components/`

| Component                   | Folder   | Use                                                                                                                             |
| --------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `PageHeader`                | `shell/` | Title, description and actions at the top of every page                                                                         |
| `EmptyState`                | `shell/` | A list with nothing in it: icon, one sentence, one action                                                                       |
| `Explainer`                 | `shell/` | One folded line. Home only: the rate behind the estimates, and the payday figure                                                |
| `Field`                     | `forms/` | Label + control + hint or error for every form control                                                                          |
| `SubmitButton`              | `forms/` | Submit with pending state                                                                                                       |
| `NativeSelect`, `Textarea`  | `forms/` | Form controls styled to match `Input`                                                                                           |
| `DatePicker`, `MonthPicker` | `forms/` | Dates and months. Do not use `type="date"` or `type="month"`: browsers draw those in the language of the device, not of the app |
| `UserAvatar`                | `shell/` | A person's photo, with their initial behind it. Next to a page title, pass it as `media` to `PageHeader`                        |
| `MoneyText`                 | `money/` | **Every** amount shown to the user                                                                                              |
| `BrandMark`, `BrandLockup`  | `brand/` | Logo                                                                                                                            |
| `VoiceInput`                | `voice/` | Speech-to-text button; the large form has a Khmer/English switch                                                                |

### Feature components — `src/features/<feature>/components/`

Screens and domain widgets (`AccountCard`, `EntryForm`, `SpendableCard`). They compose
the two levels above and are not shared across features. If two features need the same
widget, move it down into `src/components/`.

## 7. Patterns

- **Page:** `PageHeader`, then sections separated by `space-y-6`. Data sections sit in a
  `Suspense` boundary with a `Skeleton` that matches the final height.
- **List row:** icon tile (`size-9 rounded-lg bg-accent text-accent-foreground`), title
  and caption on the left, `MoneyText` on the right. An entry's title is its note, or its
  category without one; the caption is time, category, account, so what is cut off on a phone
  matters least.
- **Say it once.** A list and its forecast, or a chart and its legend, never repeat the same rows:
  fold the second one or leave it out. A chart with one value is not drawn.
- **An action appears when it can do something.** A button for waiting items is hidden when nothing waits.
- **One icon, one meaning.** `Bot` is the assistant, `Sparkles` is Insights.
- **One answer per question.** A screen gives one main figure for one question. A second way to
  work it out is folded below, never a second card with another number.
- **Compare like with like.** A period that is not over is compared with as many days of the one
  before, and the label says so.
- **Forms:** one column on phones. Validate with the feature's Zod schema; show field
  errors through `Field`, and action failures as a toast translated from the error code
  (`useActionErrorMessage`). Buttons stay enabled; the submit shows pending state.
- **Create / edit:** `Dialog` on desktop-sized content, `Sheet` for longer flows on
  phones. Destructive confirmation always uses `AlertDialog` and names what is deleted.
  A page whose subject is a list (budgets, goals, bills) shows the list; its create
  form opens from a "New" button at the top (`PlanningFormDialog`), and Edit opens the
  same dialog filled in. Never leave an empty create form open under a list.
- **Long settings pages:** group sections into `Tabs` that follow the URL hash
  (`/settings#notifications`), so other pages can link straight to a section. Keep
  panels mounted so a half-filled form survives a tab switch.
- **One place to add.** `/capture` ("Add entry") is the only screen where an entry starts, and
  the list to check is on it. The rules:
  1. Other pages link there with one `default` button named `nav.add`. They never open an
     entry form or show a second Add button.
  2. A new way to add (a new file type, a new form) becomes a choice on the Add screen, not
     a page, a menu item or a button elsewhere.
  3. Order of the choices: voice, then the tiles Photo, Upload and Type it. There is one form
     for typing; the less common fields (date, transfer, change) open inside it with
     "More options" and keep what was entered. Text and voice exist once per screen.
  4. One name for one thing, in both languages: "Add entry", "To check", "Type it". Do not
     bring back "Quick add", "From slip", "Detailed" or "Check today".
  5. Only one filled button in view: "Confirm all" when something is ready, otherwise the
     microphone.
  6. When a page moves, its old address redirects: reminders and installed shortcuts keep it.
- **Feedback:** `sonner` toast for the result of an action; an inline tinted panel for a
  condition that persists (stale balance, offline, budget warning).
- **Phone navigation:** on the Add screen the centre button is shown as selected, not filled.
  The tab bar holds two destinations either side of a raised
  centre Add button that opens the Add screen. More opens a bottom sheet with every other
  page as a three-column launcher grid, within reach of the thumb; the sidebar is a
  desktop pattern and is not used on phones. The header shows the brand on phones.
- **No "how it works" text on ordinary screens.** Explanations of how a figure is
  calculated go on the Help page (`help.topics` in the message files), in both languages.
  Pages have a title and no descriptive subtitle; the admin site is the exception.
  Keep on the screen: errors and warnings, what is deleted or cannot be undone, "≈" with its rate, source and date (or one tap away), an
  "Estimate" badge on projected figures, and a field hint only when it prevents a mistake.
- **AI is automatic.** No switch, checkbox or note asks people about AI or tells them which service
  reads an entry. It works when it can, the app reads by itself when it cannot, and the Help page
  says what is sent.
- **Row actions:** list rows and item cards put edit, delete and any other per-item
  action in one `⋯` menu (`DropdownMenu`; `ItemActions` on planning cards), so the
  title and figures keep their width on a phone.
- **Admin lists** use one set of parts (`features/admin/components/`): `FilterPanel` keeps the
  search in view and folds the other filters under "More filters"; `RowMenu` holds a row's
  actions; `ConfirmDialog` asks before a change and takes the reason in the same dialog;
  `EmptyState` when nothing is found. A form that sends or creates opens from the page's button.
  The overview starts with what needs attention, then figures.
- **Control height:** `Input`, `NativeSelect`, `DatePicker` and the default `Button` share one
  height (`h-8`, `h-11` for fields on touch), so a row of fields lines up.
- **Reference tables:** long day-by-day or audit tables fold into a collapsible card,
  closed by default, and scroll with the page rather than inside a box of their own.
- **No account yet:** `FirstAccount` (`accounts/`) is the one empty state for it, with one-tap cash
  accounts. A page that needs an account shows it in place; do not send the user elsewhere.
- **Loading and empty:** every list has a skeleton and an `EmptyState`. Never show a
  zero balance as a stand-in for "failed to load".
- **Copy:** all text comes from `messages/en.json` and `messages/km.json`. No string
  literals in components; both languages are added in the same change.

## 8. Accessibility baseline

- Text contrast at least 4.5:1 (3:1 for large text and icons) in both themes.
- Everything works with the keyboard; dialogs trap and return focus (Base UI does this,
  so use the primitives).
- Inputs have a visible `Label`; errors use `role="alert"` (built into `Field`).
- Decorative icons get `aria-hidden="true"`.
- A chart is a picture: it is hidden from assistive technology and not focusable
  (`accessibilityLayer={false}`), with its figures in a list or table beside it.
- An area that scrolls sideways without buttons in it gets `tabIndex={0}`, a label and the focus ring.
- `html lang` follows the locale so screen readers pick the right voice.

## 9. Changing the system

- **New colour or size:** add a token in `globals.css` (light and dark), map it in
  `@theme inline`, document it here. Do not add a one-off value in a component.
- **New shared component:** build it in the feature first; move it to `src/components/`
  when a second feature needs it.
- **Rebrand:** edit the `:root` and `.dark` blocks only, then update the three hex
  values that cannot read CSS variables: `themeColor` in `src/app/[locale]/layout.tsx`,
  and `theme_color` / `background_color` in `src/app/manifest.ts`.
