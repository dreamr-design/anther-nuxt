# Anther Flower Studio: design DNA

Anther Flower Studio, a fictional five-person editorial flower studio in a former print works in Kensington, Philadelphia. It sells weekly and fortnightly subscriptions (the Posy, the Armful, the Statement, and the Studio plan for offices and events), weddings and events, and small workshops, all from fourteen farms within sixty miles. The site is dressed as the studio's weekly magazine, "Anther Weekly, No. 39".

This file is for whoever extends the site next, a person or an AI assistant. Read it before adding a page or a section, then match the voice below instead of inventing a new one.

## Identity

- Business: Anther Flower Studio
- Niche: An editorial flower studio: weekly subscriptions, events, and workshops
- Voice: real copy, specific numbers, no filler. Never lorem ipsum.

## Palette

Gallery white and ink, with one saturated blue taken from delphinium and hydrangea and a chartreuse highlighter. The flower photos supply every other colour.

| Token | Hex | Use |
|---|---|---|
| `--paper` | `#f2f1ed` | Page background, cool gallery white |
| `--paper-2` | `#e6e4dd` | Letter, workshop, comparison and masthead bands |
| `--card` | `#fbfaf7` | Plan cards, avatar centres, stem hover |
| `--line` | `#cfccc4` | Hairlines |
| `--ink` | `#121212` | Text, rules, dark bands (subscriptions, delivery week, numbers), footer |
| `--ink-2` | `#55534e` | Secondary text |
| `--mist` / `--line-dark` | `#a9a7a0` / `#34332f` | Secondary text and rules on ink, the ghost footer wordmark |
| `--delph` | `#2433c9` | Delphinium ultramarine: primary buttons, accent italics, featured plan, events card, closing band |
| `--delph-deep` | `#18228f` | Button hover |
| `--delph-soft` | `#dadcf6` | Featured table column, secondary text on the featured plan |
| `--pollen` | `#dceb5a` | Chartreuse: the selected stem row, seat tags, buttons and italics on dark or blue grounds, focus ring on dark |
| `--pollen-deep` | `#c3d43a` | Petal avatar tint |

Every text pair clears 4.5:1 (lowest: `--ink-2` on `--delph-soft` at 5.69).

Accent (`.btn`, the chat button): `#2433c9`, the delphinium blue. `.btn` is the solid blue button; `.btn--line` is the ink outline, `.btn--pollen` the chartreuse button on dark or blue grounds, `.btn--ghost-light` the pale outline on them.

## Type

Noto Serif Display, a high-contrast Didone served with its width axis, is set at 62.5% width for the masthead, h1s, prices, dates and numerals, and 78% for h2 and h3. Its italic carries every accent phrase. Familjen Grotesk handles body copy, buttons, and the tracked uppercase labels and running heads. There is no monospace anywhere: labels are the grotesk, tracked. Fluid `clamp()` scale on `:root`, `--step--1` to `--step-5`, plus `--masthead`.

Families loaded: Familjen Grotesk, Noto Serif Display.

## Scale and spacing

- `--step--1`: `clamp(0.8rem, 0.78rem + 0.1vw, 0.875rem)`
- `--step-0`: `clamp(1rem, 0.96rem + 0.2vw, 1.125rem)`
- `--step-1`: `clamp(1.25rem, 1.1rem + 0.6vw, 1.6rem)`
- `--step-2`: `clamp(1.6rem, 1.3rem + 1.2vw, 2.4rem)`
- `--step-3`: `clamp(2.3rem, 1.6rem + 2.8vw, 4.2rem)`
- `--step-4`: `clamp(3rem, 1.9rem + 4.6vw, 6.6rem)`
- `--step-5`: `clamp(3.4rem, 1.6rem + 7.6vw, 9.6rem)`

## Signature moves

1. **The cover.** The home hero is a magazine cover. An issue line (No. 39, week of, place) sits above a giant condensed "Anther" masthead that the portrait cover photo slides under. The masthead uses `mix-blend-mode: difference`, so it prints ink on the paper and inverts to pale where it crosses the flowers. The cover lines carry page numbers, and a CSS barcode sits in the corner.
2. **Pages, not sections.** Every section opens with a running head ("Anther Weekly, No. 39 / *In season* / p. 04"). The editor's letter has a drop cap, two text columns and a sign-off beside an "In this issue" contents list. Letters get a huge italic pull quote, and the About team is "The masthead".
3. **The market report.** The in-season section is a numbered stem index (variety, farm, miles, vase life). Each row is a toggle button that swaps the sticky photo beside it, and the selected row is highlighted in chartreuse. Workshops are a "What's on" listings grid with big condensed dates and seat tags.
4. **Reply-card pricing.** The plans are dashed-border subscription cards under a "Cut along the line" scissor rule. The Armful is inverted to delphinium with a "Most kept" tag. A weekly/fortnightly toggle rewrites every price and cadence line, and a four-day "Cut Monday, yours by Wednesday" band explains the week. The About page adds flower-shaped avatars (eight radial-gradient petals around the initials) and a line-drawn SVG dahlia in chartreuse that closes every page.

## Page anatomy

Each page is one `<main>` of sections, in this order:

- **index**: `.cover`, `.section`, `.section`, `.section`, `.section`, `.section`, `.section`, `.section`
- **pricing**: `.pagehead`, `.section`, `.section`, `.section`, `.section`, `.section`
- **about**: `.pagehead`, `.section`, `.section`, `.section`, `.section`, `.section`, `.section`
- **contact**: `.pagehead`, `.section` with the `.reply` card (a dashed reply-paid postcard holding the form, its stamp in the corner) beside the `.visit` details, a `.section` of `.values` naming who reads what, the closing `.cta`
- **blog**: `.pagehead`, `.section` with six `.post-card`s a page (department in serif italic, date, cover, title, excerpt; the middle column drops like the subscription spread) and the `.pagination` bar, newer and older as chartreuse pills, the closing `.cta`
- **blog-post**: an `<article class="post">` with a `.pagehead` head (running head, title, deck, meta line), the cover as a plate centred in a wide ink `.post__lead` band, one `.post-body` of prose at 66ch (drop cap on the first paragraph, ruled pull quote, blue list markers, the writer's `.signoff`), a back link, the closing `.cta`
- **posts**: seven notes in `posts/`, each signed by one of the masthead, each with its own cover in `img/blog/`: a line drawing in chartreuse over delphinium shapes on an ink plate, framed by a hairline, in the manner of the closing dahlia

Shared across pages: the header (skip link, logo, five nav links, one primary button; the menu folds below 1100px) and the footer (logo, link columns, copyright).

## Motion

No keyframes. Every animation stops under `prefers-reduced-motion: reduce`.

## Rules

- One `h1` per page, headings in order, every image with meaningful `alt`.
- Text contrast at least 4.5:1 on every ground.
- No horizontal scroll from 360px to 1440px wide.
- No em dashes anywhere. Use a comma, a colon, parentheses or a new sentence.
- Behavior lives in `assets/js/main.js`, never inline in HTML or SVG.
- New sections reuse the existing tokens and class patterns before adding any.

## References

- Magazine-cover logic (masthead behind the subject, cover lines, issue numbers) from fashion and design titles such as Vogue and Kinfolk covers.
- Portfolio-led, editorial florist sites surveyed via round-ups ([Colorlib](https://colorlib.com/wp/florist-websites/), [Zarla](https://www.zarla.com/guides/florist-website-examples)). Gypsy Floral's overlapping images inspired the events card that overlaps its photo, and Violette Fleurs' editorial portfolio layout inspired the spread of three staggered subscription photos.
- Weekly subscription florists that publish what is in the box each week inspired the market report and the "we never promise a specific stem" FAQ.

Photos: Unsplash (flowers and arrangements only, no people), downloaded into `assets/img/` at 1600px wide or less, so the theme makes no image request outside itself.
