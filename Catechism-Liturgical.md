# Catechism Liturgical

This is the only registered design. A deck uses it with `"design": "catechism-liturgical"`.

It is a catechism page, not a pitch deck: one oxblood ink on parchment, serif type, and a small set of sacred-geometry ornaments. The audience is adults in a room or a chapel. The authoring language is Spanish. Quotations use «angular quotes». Catechism references are `CEC N`, never `CCC`.

The renderer reads `design.config.ts`, the layout components, and the CSS. Read `designs/catechism-liturgical/GUIDE.md` before writing a deck, and `DESIGN.md` for the visual rationale.

## Files and what each one does

| File | Role in generation |
|------|--------------------|
| `design.config.ts` | Fonts, tokens, palettes, variants, shapes, allowed layouts, animation budget, motif map, limits. |
| `tokens.css` | Publishes the color tokens as CSS variables. |
| `base.css` | The monastic page: type scale, frames, columns, the image plate, the inset image. |
| `variants/monastic.css` | Default. Quiet single frame. |
| `variants/festive.css` | Double gold frame. At most 2 slides per deck. |
| `variants/typographic.css` | Type-led, almost no ornament. At most 1 slide per deck. |
| `layouts/*.tsx` | The nine lesson layouts below. Each file is one component and its fields. |
| `layouts/index.ts` | Registers those nine names. |
| `layouts/shared.tsx` | Shared pieces the layouts call: ornament, citation, image frame, title class. |
| `motifs/index.ts` | SVG strings keyed by name. A slide stores the name, not the SVG. |
| `rules.ts` | Rhythm, variant pairing, voice, emoji, point budgets. |
| `examples/minimal.deck.json` | Short known-good deck. |
| `examples/full.deck.json` | One slide of every layout. |
| `GUIDE.md` | Authoring contract. Not rendered. |
| `DESIGN.md` | Visual rationale. Not rendered. |

## Color tokens

| Token | Hex | Used for |
|-------|-----|----------|
| `bg` | `#F5EBD9` | Parchment canvas |
| `surface` | `#EFE3CC` | Callout well |
| `fg` | `#5C1A1B` | All text |
| `muted` | `#8A7560` | Captions and references |
| `border` | `#B5A285` | Hairline rules |
| `accent` | `#73201D` | The single accent |
| `gold` | `#A8915C` | Ornament strokes only |

Display type is Cormorant Garamond. Body type is EB Garamond. Labels and citations are JetBrains Mono.

## Palettes

One palette per deck, set with `"palette"`. Each option overrides `fg` and `gold`. `ordinary` keeps the tokens above.

| Palette | When |
|---------|------|
| `ordinary` | Default. |
| `advent-lent` | Purple ink. |
| `christmas-easter` | Gold-brown ink. |
| `pentecost` | Deeper red ink. |
| `marian` | Blue ink. |

## Layouts

These are the components that turn a slide's fields into markup. Prefer them. The pack also allows the engine layouts `text-image`, `image-text`, `image-overlay`, `image-full`, and `free` when a slide cannot be one of these.

| Layout | What the component draws | Required fields | Image slots |
|--------|--------------------------|-----------------|-------------|
| `cover` | Ornament, eyebrow, title, subtitle, optional invocation. Opens the deck. | `title` | none |
| `scripture` | One biblical passage is the slide. Optional framed image. | `reference`, `text` | `right`, `left`, `top` |
| `doctrine` | A teaching: kicker, title, quote, then either points or 2–3 columns. | `title` | `right`, `left`, `top`, `inset` |
| `triptych` | Header, then three zones: teaching text, image, short aside. | `title`, `aside`, one image | `right` (drawn in the centre) |
| `reflection` | One meditative sentence and an attribution. | `text` | none |
| `prayer` | The prayer text, closed by «Amén.» | `title`, `text` | none |
| `summary` | Three to six numbered takeaways. | `title`, `items` | none |
| `divider` | Section mark: large ornament, kicker, title, one subtitle line. | `title` | none |
| `closing` | Blessing or final line, ending with «Amén.» | `text` | none |

Every slide also has `id` (stable; notes attach to it), `layout`, and `label` (short name for the presenter).

`doctrine` and `scripture` take `imageFrame`: `framed` (the default plate) or `bare` (no border, for a transparent PNG). On `doctrine`, slot `inset` places that image inside the text column, after the quote.

A lesson usually runs `cover → scripture → doctrine → reflection → summary → closing`. Dividers and prayers are the joints. Three slides of the same layout in a row is a P1 warning.

## Variant pairings

| Layout | Allowed variants |
|--------|------------------|
| `cover`, `prayer`, `divider`, `closing` | `monastic`, `festive` |
| `scripture`, `reflection` | `monastic`, `typographic` |
| `doctrine`, `summary`, `triptych` | `monastic` only |

## Motifs

The layout draws an ornament only when the slide sets `motif` to one of these names. The SVG uses `currentColor`, so the pack CSS decides ink or gold. At most 2 motifs per slide.

`cross`, `compass`, `trinity`, `ichthys`, `alpha-omega`, `rule-and-dot`, `dove`, `chi-rho`, `heart`, `crown`, `rays-up`, `rays-down`, `flame`.

## What the rules check

| Severity | Rule |
|----------|------|
| P0 | Emoji other than a single `✝` in the whole deck. Placeholder text (`lorem ipsum`, "Feature One"). Raw CSS or HTML in text fields. More than 2 motifs. An image without `alt`. |
| P1 | Three identical layouts in a row. Variant used on a layout that does not allow it. More than 2 `festive` or 1 `typographic` slides. Exclamation marks. `CCC` instead of `CEC`. Six or more points on one doctrine slide. `points` and `columns` on the same slide. More than one image. |

Images are framed sacred art in `decks/<slug>/assets/`. One image per slide, with `alt` and, when known, `credit`. No remote URLs.

## Animations this pack allows

| Field | Values |
|-------|--------|
| `enter` | `fade-lift` (default), `fade`, `none` |
| `image` | `slow-zoom`, at most 3 slides |
| `steps` | `true` reveals points or summary items one at a time |
