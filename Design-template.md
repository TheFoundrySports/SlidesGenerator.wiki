# Design template

`designs/_template` is the skeleton for a new pack. It is not registered. No deck can set `"design": "_template"`.

```bash
npm run new:design -- my-design "My Design"
```

That copies the folder to `designs/my-design/` and replaces `__ID__` and `__NAME__`. You then fill the files below. The new folder is picked up on the next `npm run designs` because its name does not start with `_`.

## What each file is for

| File | What you do with it |
|------|---------------------|
| `design.config.ts` | Name the pack, set fonts, the six required colors (`bg`, `surface`, `fg`, `muted`, `border`, `accent`), CSS files, variants, palettes, shapes, which engine layouts are allowed, and limits. |
| `base.css` | The default look of the markup your layouts emit. Use `var(--bg)`, `var(--fg)`, and the rest. No external requests. |
| `variants/standard.css` | The only variant the skeleton ships. Add more files here and list them in `variants.options`. |
| `layouts/Title.tsx` | Opening slide. Fields: `eyebrow`, `title` (required), `subtitle`. Draws a centered kicker, a large title, and a subtitle. |
| `layouts/Statement.tsx` | One idea. Fields: `text` (required), `source`. Draws one sentence and an optional source line. |
| `layouts/index.ts` | Registers those two components under the names `title` and `statement`. Add a file, then add it to this map. |
| `rules.ts` | Empty array. Add functions that return P0, P1, or P2 issues when the pack has hard rules. |
| `GUIDE.md` | What to read before writing a deck: audience, voice, layout catalog, rhythm, images. The agent reads this. The renderer does not. |
| `DESIGN.md` | Visual rationale: atmosphere, color roles, type, what the design is not. |

After the copy, add `examples/minimal.deck.json` and `examples/full.deck.json`, then run `npm run schemas` so `schemas/<id>.schema.json` matches the layouts.

## What the skeleton already allows

| Kind | Values |
|------|--------|
| Custom layouts | `title`, `statement` |
| Engine layouts | `text-image`, `image-text`, `image-overlay`, `image-full` |
| Variant | `standard` (the default) |
| Palette | `default` (no color overrides) |
| Shapes | `landscape-16-9` only |
| Animations | `fade-lift` (default), `fade`, `steps` |
| Language | `en` |
| Slide limit | 40 |
| Motifs | None |

## What you still have to decide

The skeleton does not choose a voice, a motif set, or a lesson shape. `rules.ts` blocks nothing of its own. Core checks still run: unique slide ids, images that exist on disk, and animation budgets from the config.
