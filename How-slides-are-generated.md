# How slides are generated

`npm run build <slug>` reads `decks/<slug>/deck.json`, loads the design that deck names, and writes `dist/<slug>/<slug>.html`. The HTML is a build artifact. The deck file is the source of truth.

## Quick path

1. Write `decks/<slug>/deck.json`. Add `brief.md` for research and speaker notes.
2. Set `"design"` to a registered pack id.
3. `npm run validate <slug>` — P0 blocks the build, P1 warns, P2 informs.
4. `npm run build <slug>` — one HTML file, notes sidecar, and copied images.

## Components, in the order they run

| Step | Component | What it does |
|------|-----------|--------------|
| 1 | `deck.json` | Slide ids, layout name, text fields, images, animation. This is what appears on screen. |
| 2 | `brief.md` | Intention, sources, and `## Notas` / `### <slide-id>` speaker notes. Notes are not drawn on the slide. |
| 3 | `designs/<id>/design.config.ts` | Declares the pack: fonts, color tokens, palettes, variants, allowed shapes, allowed layouts, allowed animations, rules, limits. |
| 4 | `defineDesign()` | Turns that config into one Zod schema. Each layout is one branch of the schema, so a slide can only contain the fields of its layout. |
| 5 | `layouts/*.tsx` | One component per layout. It receives the slide fields and returns the markup (title, columns, image slot, ornament). |
| 6 | `layouts/index.ts` | The map from layout name to that component. The renderer looks the slide's `layout` up here. |
| 7 | CSS | Tokens and pack CSS, then the variant stylesheet, the shape (`--stage-w` / `--stage-h`), and the animation presets. |
| 8 | `rules.ts` | Pack checks on the JSON: rhythm, voice, variant budgets. Core checks (unique ids, missing images, animation budgets) always run as well. |
| 9 | `renderDeckHtml` | One HTML document. Each slide is a `<section class="slide">` with `data-layout`, `data-slide-id`, `data-variant`, `data-palette`. |
| 10 | Runtime script | In the browser: scale the 1920×1080 canvas to the window, arrow keys, and `.is-revealed` for `animation.steps`. The PDF printer uses print CSS instead of this script. |

Speaker notes take a side path: `## Notas` becomes `dist/<slug>/<slug>.notes.json`. The presenter reads that file. It does not change the slide markup.

## What a layout component is responsible for

The component chooses the structure. CSS only paints it.

| Piece | Owns |
|-------|------|
| Layout component | Which elements exist, and in what order: kicker, title, quote, points, image. |
| Zod `content` on that layout | Which JSON fields are required, optional, or forbidden for that layout. `.describe()` becomes the field help in `schemas/<id>.schema.json`. |
| `imageSlots` | Where an image may sit (`right`, `left`, `top`, `inset`, `background`, `full`). |
| Pack CSS | Color, type, frames, spacing. It uses tokens such as `var(--fg)`, not raw colors in the deck. |
| Variant CSS | A second look for the same markup (`monastic`, `festive`, `typographic` in the catechism pack). |
| Motif map | Named SVG strings. A slide stores the name (`"cross"`). The layout component asks the design for the SVG. |
| `rules.ts` | Whether this deck is allowed to look like that. It does not draw anything. |
| `GUIDE.md` | Instructions for the person or agent writing `deck.json`. The renderer does not read it. |
| `DESIGN.md` | Why the pack looks the way it does. The renderer does not read it. |

## Engine layouts a pack may allow

These components live in `src/layouts/core.tsx`. A pack does not get them automatically. It lists the ones it wants under `layouts.core` in `design.config.ts`.

| Layout | What the component draws |
|--------|--------------------------|
| `title` | Centered kicker, title, subtitle, citation. |
| `title-body` | Title plus paragraphs. A blank line starts a new paragraph. |
| `bullets` | Title and 1–7 items. `animation.steps` reveals them one by one. |
| `quote` | A quotation and its source. |
| `two-column` | Two text columns under one title. |
| `section` | A section break: kicker and title. |
| `text-image` | Text on the left, one image in slot `right`. |
| `image-text` | One image in slot `left`, text on the right. |
| `image-overlay` | Full-bleed image in slot `background`, text panel on top. |
| `image-full` | One image in slot `full`, optional caption. |
| `free` | Text blocks and images positioned as percentages of the canvas. Used to reproduce an imported slide, not to author a lesson. |

The template allows `text-image`, `image-text`, `image-overlay`, and `image-full`. Catechism Liturgical allows those four plus `free`. The other engine layouts stay unused until a pack opts in.

## Shapes and animation presets

Shapes live in the engine (`src/shapes/`), not in the pack. The pack only lists which ones a deck may pick.

| Shape | Canvas |
|-------|--------|
| `landscape-16-9` | 1920×1080. This is the default. |
| `portrait-3-4` | 1440×1920 |
| `square-1-1` | 1440×1440 |
| `ultrawide-21-9` | 2520×1080 |

Animation presets live in `src/animations/presets.css`. The pack's `animations.allow` is the subset a deck may use. `fade-lift` is the usual enter. `steps` reveals elements marked `data-step`. `slow-zoom` is an image move, and the catechism pack budgets it to 3 slides.
