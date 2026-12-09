# Brand identity — កាក់សេន (Kakcent)

**Official Khmer name:** កាក់សេន

**Latin spelling:** Kakcent (used in current planning; final brand approval pending)

**Brand philosophy:** Every Little Amount Matters.

**Supporting product promise:** One minute a day to understand your money.

## Meaning and positioning

Kakcent helps Cambodian users recognize that small expenses, savings, and financial decisions matter. It supports daily financial awareness, smarter budgeting, and long-term financial habits through an AI-powered personal finance assistant.

## Audience and languages

Cambodian students, young professionals, employees, and everyday USD/KHR users. Khmer-first identity with Khmer and English product experiences.

## Colour

One blue family with a small cyan spark, in the same proportions as the logo (navy
ground, white mark, a touch of cyan). Implemented as tokens in `src/app/globals.css`.

- Brand Blue: `#005191` (primary in light mode)
- Sky Blue: `#6FB8F5` (primary in dark mode: the same hue, lifted for contrast)
- Deep Blue: `#05335F`
- Spark Cyan: `#26C0CF` (second chart series only)
- White: `#FFFFFF`

Every tint (secondary, accent, muted, sidebar, borders) sits on the same blue hue.
Cyan is never a surface or a button: used that way it read as a second, unrelated
brand colour next to the blue. Changed on 2026-12-10 from the earlier Logo Blue
`#085D8E` with cyan tints and a cyan dark-mode primary.

## Logo

The approved mark is the blue tech pig (white outline pig with cyan circuit lines on a
deep blue rounded square), supplied by the product owner on 2026-12-06.

- Source artwork: `docs/brand/kakcent-logo-source.png` (1254px, white background). Kept out of
  `public/` so the 1.6 MB original is not served by the app.
- Exports generated from it: `public/brand/kakcent-mark.png` (in-app mark),
  `public/icons/icon-192.png`, `icon-512.png`, `icon-maskable-512.png` (PWA),
  `src/app/icon.png` (favicon) and `src/app/apple-icon.png`.
- In code use `BrandMark` / `BrandLockup` from `src/components/brand/brand-mark.tsx`.

## Naming and assets

Use កាក់សេន / Kakcent consistently in the new product. No prior repository history, database identifiers, or financial data need to be migrated.
