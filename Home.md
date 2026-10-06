# Designs

A slide is data. `deck.json` names a layout and fills its fields. A design pack decides which layouts exist and how they look. The engine checks that data and writes one HTML file per deck.

## Read in this order

1. [How slides are generated](How-slides-are-generated) — each component, in the order it runs.
2. [Design template](Design-template) — the skeleton copied when a new pack starts.
3. [Catechism Liturgical](Catechism-Liturgical) — the only design a deck can select today.

## What is on disk

| Path | Role |
|------|------|
| `designs/_template` | Skeleton. Not a design. Any folder whose name starts with `_` is skipped by the loader. |
| `designs/catechism-liturgical` | The only registered pack. A deck selects it with `"design": "catechism-liturgical"`. |

`npm run designs` lists registered packs. `npm run new:design -- <id> "<Name>"` copies the template into `designs/<id>/`.
