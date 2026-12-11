# Layout & Spacing

## Start with too much whitespace
Adding space "until it stops looking cramped" gives the minimum, not the best. Instead, start generous and remove space until it feels right. What feels like slightly too much on one element is usually right in the full page.

Dense UIs (dashboards, data tools) are legitimate — but make density a decision, not an accident.

## Spacing & sizing scale
A linear scale (multiples of 4) doesn't help choose between 120 and 125. Relative difference matters: 12→16 is +33%, 500→520 is +4%. Keep adjacent steps ≥ ~25% apart, tight at the small end, wide at the large end.

Base 16px. Practical scale (px):

```
4  8  12  16  24  32  48  64  96  128  192  256  384  512  640  768
```

(Tailwind equivalents: `1 2 3 4 6 8 12 16 24 32 48 64 96 128 160 192`.)
Use it for padding, margin, gap, widths, heights, icon/avatar sizes. Not enough? Take the next step — don't nudge by a few pixels.

## Don't fill the whole screen
- If content needs 600px, use 600px. Over-wide layouts are harder to read.
- Sections don't have to be full-width just because the nav is.
- Give each element the width it needs; don't make one worse to match another.
- **Shrink the canvas**: design the ~400px mobile layout first, then adapt to larger screens — less changes than expected.
- **Columns instead of stretching**: a narrow form in a wide page → put helper text/description in a side column (`grid md:grid-cols-3`, form spans 2).
- Conversely, if something truly needs a lot of space, use it.

## Grids are a tool, not a law
- Not everything should be fluid. Sidebars, nav rails, cards with optimal widths → fixed width (`w-64`, `shrink-0`); main area flexes (`flex-1 min-w-0`).
- Don't use percentages unless you want it to scale.
- Use `max-width` (e.g. login card `max-w-md w-full mx-auto`) so components only shrink when the viewport is smaller than their ideal size — avoids "card is bigger on medium screens than on large".

## Relative sizing doesn't scale
- Don't lock headings to `2.5em` of body. Large elements must shrink faster than small ones on mobile (e.g. 45px desktop headline → 20–24px mobile while body goes 18 → 14/16). Set sizes per breakpoint: `text-2xl md:text-4xl lg:text-5xl`.
- Within components, don't derive padding from font-size via `em`. Large buttons deserve disproportionately more padding; small buttons disproportionately less:

```
sm: text-sm  px-3 py-1.5
md: text-sm  px-4 py-2
lg: text-base px-6 py-3
xl: text-lg  px-8 py-4
```

## Avoid ambiguous spacing
When grouping relies on space (no borders/backgrounds), **the space between groups must clearly exceed the space within a group**.
- Forms: label → input gap small (`mt-1`/`mt-2`), field → field gap larger (`space-y-6`).
- Articles: more space above a heading than below it (`mt-10 mb-4`).
- Lists: gap between bullets larger than line spacing within a bullet if items wrap.
- Horizontal groups too: items in a cluster tight (`gap-2`), clusters apart (`gap-8`).
