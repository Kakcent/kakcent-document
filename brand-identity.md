# Brand identity

|            |                                                                                  |
| ---------- | -------------------------------------------------------------------------------- |
| Khmer name | កាក់សេន                                                                          |
| Latin name | Kakcent                                                                          |
| Philosophy | Every little amount matters.                                                     |
| Promise    | One minute a day to understand your money.                                       |
| Audience   | Students, employees and young professionals in Cambodia who use dollars and riel |
| Voice      | Calm, plain and exact. Khmer comes first                                         |

## Logo

A pig drawn in white with cyan circuit lines, on a deep blue rounded square.

- Source artwork: [`brand/kakcent-logo-source.png`](brand/kakcent-logo-source.png), 1254 px.
- In the app: `public/brand/kakcent-mark.png`, `public/icons/`, `src/app/icon.png` and
  `src/app/apple-icon.png`.
- In code, use `BrandMark` or `BrandLockup` from `src/components/brand/brand-mark.tsx`.

The logo has its own colours: Ocean `#005191`, Steel `#05335F` and Cyan `#26C0CF`. Use them
for the mark and illustrations only, not for buttons or surfaces.

## Interface colours

| Colour  | Light     | Dark      | For                      |
| ------- | --------- | --------- | ------------------------ |
| Primary | `#1B4D72` | `#64B3C2` | Main action, active page |
| Page    | `#F8FAFC` | `#090E15` | Background               |
| Income  | `#047857` | `#34D399` | Money in                 |
| Expense | `#E11D48` | `#FB7185` | Money out                |
| Warning | `#F59E0B` | `#FBBF24` | Needs attention soon     |

They are tokens in `src/app/globals.css`. How to use them is in the
[design system](design-system.md).

## Typeface

Kantumruy Pro for Khmer and Latin, so mixed text stays even. Geist Mono for references and IDs.
