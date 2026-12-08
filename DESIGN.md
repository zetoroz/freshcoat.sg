# FreshCoat design system

World: warm, editorial and crafted, like a paint swatch book. Cream paper, earth and sage tones, a light serif for headlines. Derived from the Oura reference (REFERENCE.md); no Oura names, logos or fonts are used.

If a skill conflicts with this file, this file wins.

## Colour

| Token | Hex | Role |
|---|---|---|
| `--canvas` | #f7f1e8 | Page ground |
| `--surface` | #ffffff | Cards, inputs |
| `--ink` | #1c1b1a | Headings and body (15.32:1) |
| `--stone` | #4a4741 | Secondary text, lead paragraphs (8.24:1) |
| `--ash` | #6b6862 | Meta, captions (4.95:1 on canvas, 5.55:1 on white) |
| `--forest` | #224228 | Primary buttons, links (cream text 9.96:1) |
| `--olive` | #5c6f5d | Eyebrows, small accents (4.81:1) |
| `--clay` | #6b443d | Price figures, highlight text (7.42:1) |
| `--gold-deep` | #7a5a12 | Text-safe gold for tags (5.67:1) |
| `--ochre` | #bc924c | Swatch decoration only. Never text |
| `--sage-pale` | #ced4b8 | Alternate section ground, swatch decoration |
| `--hairline` | #e1dcd3 | Rules and card borders |
| `--band` | #19191c | Footer ground |
| `--on-dark` | #f7f1e8 | Text on band |
| `--on-dark-muted` | #bdb8ae | Secondary text on band (8.88:1) |
| `--whatsapp` | #25d366 | WhatsApp button only, ink text |

**On `--sage-pale` grounds:** olive (3.53:1) and ash (3.63:1) fail as text there. Use `--stone` for secondary text (6.05:1) and `--forest` for eyebrows.

Swatch set (decoration, shown as paint chips in illustrations and price cards): #ced4b8, #ddbe78, #bc924c, #849671, #6b443d, #224228.

## Type

Display: **Newsreader** (300, 400, optical sizing on). Text: **Instrument Sans** (400, 500, 600). Both Google Fonts.

| Level | Desktop | Mobile (≤ 640px) | Weight | Use |
|---|---|---|---|---|
| display | 96 / 1.05 | 52 / 1.08 | 300 | Hero h1 only |
| h1 | 64 / 1.1 | 40 / 1.12 | 300 | Section headings, guide h1 |
| h2 | 40 / 1.15 | 30 / 1.2 | 400 | Guide h2, big card titles |
| title | 28 / 1.25 | 24 / 1.3 | 500 sans | Card titles, guide h3 |
| lead | 24 / 1.35 | 20 / 1.4 | 300 serif | Hero sub, guide intro |
| body | 18 / 1.6 | 17 / 1.6 | 400 | Running text |
| ui | 16 / 1.4 | 16 / 1.4 | 500 | Buttons, nav, labels |
| eyebrow | 13 / 1.2 | 13 / 1.2 | 600, +0.08em, caps | Section eyebrows only |

Guide body max width 64ch.

## Spacing

4px base. Scale: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128.
Section padding: 128 desktop, 64 mobile. Gutter 40 / 20. Content max width 1240.

## Radius

12 inputs, 24 cards, 40 large showcase panels, full pill buttons and chips.

## Shadow

Mostly flat with hairline rules.
| Level | Value | Use |
|---|---|---|
| 1 | 0 1px 2px rgba(28,27,26,.04), 0 10px 30px -12px rgba(28,27,26,.12) | Resting cards |
| 2 | 0 2px 4px rgba(28,27,26,.05), 0 24px 48px -20px rgba(28,27,26,.20) | Hero enquiry card |

## Components

- **Nav:** cream, 72px, wordmark in Newsreader, links, forest pill "Get a quote". Mobile: full-screen cream menu.
- **Hero:** big serif h1, lead, two buttons; beside it a white card with a row of 6 swatch chips and job chips (Whole flat, A few rooms, Touch-up for handover, Patch and skim coat, Mould on walls), each opening WhatsApp pre-filled. No form. Floating WhatsApp pill after the hero.
- **Price card:** white, 24 radius, a paint-chip strip on top, job name (title), price range in Newsreader clay, two lines on what changes it.
- **Buttons:** primary forest pill, cream text; secondary outline pill (1px ink); WhatsApp green pill, ink text. 48px tall.
- **Guide card:** cream on white border, eyebrow in olive, serif title, summary in stone.
- **FAQ:** hairline rows, serif questions.
- **Footer:** band ground.

## Motion

Calm and tactile, like a brush stroke. Hero h1 lines rise 16px and fade in once, 80ms apart (600ms, cubic-bezier(.16,1,.3,1)); swatch chips follow. Buttons: hover darkens and lifts 1px, press scale 0.98. Cards lift 2px. Swatch chips scale 1.06 on hover. No scroll fades. Reduced motion: all at rest.

## Changes from the reference (stage 2 review)

1. **Contrast:** reference ash #838280 (3.42:1), mute #a8a5a0 (2.19:1), gold #af751b (3.47:1) and sage #849671 (2.84:1) all failed as body text on cream. Ash darkened to #6b6862 (4.95:1); added text-safe `--gold-deep` #7a5a12; mute, ochre and sage kept for decoration only.
2. **Primary:** the reference's blue button (#2a72de) belongs to a tech product; replaced with forest #224228 so the call to action sits inside the paint palette.
3. **Type scale:** reference display sizes 80 and 68 were only 12px apart, and heading-2 and heading-3 were both 40px in different faces; merged to 96 / 64 / 40 / 28. Body-lg 20 and body 18 merged to 18; caption 13 and ui 14 merged (ui 16, eyebrow 13 caps only). Display 110 trimmed to 96 so it fits a 1240 wrap.
4. **Spacing:** reference stopped at 32px; added 48 to 128 for sections, all on the 4px base.
5. **Fonts:** proprietary Editorial New and Akkurat replaced with Newsreader + Instrument Sans.
6. **Sage grounds:** olive and ash fail on `--sage-pale` (3.53:1, 3.63:1), so that ground switches secondary text to stone and eyebrows to forest.
7. **Kept on purpose:** title 28 and lead 24 are close in size but different faces and weights (sans 500 vs serif 300), so they still read as different levels.
