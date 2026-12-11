# Typography

## Type scale
Too many sizes → inconsistency and slow work. Modular (ratio-based) scales produce fractional values and too few useful UI sizes; for interfaces a **hand-picked scale** works better:

```
12  14  16  18  20  24  30  36  48  60  72   (px)
```

(= Tailwind `xs sm base lg xl 2xl 3xl 4xl 5xl 6xl 7xl`.)

- Define in `px` or `rem`. **Don't use `em` for the scale** — nested elements compute off-scale sizes (1.25em inside 1.25em ≠ a scale value).

## Choosing fonts
- **Safe default**: neutral sans-serif, or the system stack:
  `ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Noto Sans", Ubuntu, Cantarell, "Helvetica Neue", Arial, sans-serif`
- **Filter for quality**: families with ≥ 5 weights (≥ 10 styles incl. italics) are usually more carefully crafted.
- **Legibility**: for body/UI text avoid condensed faces and short x-heights (those are headline faces).
- **Popularity is a signal**: sort font directories by popularity, especially for serif/display choices.
- **Learn from good teams**: inspect sites you admire to see what they use.
- Good modern UI picks: Inter, Geist, IBM Plex Sans, Source Sans 3, Manrope, Figtree, DM Sans; serif accents: Source Serif, Fraunces, Lora.
- Usually 1 family (maybe 2: one display + one text).

## Line length
- Paragraphs: **45–75 characters per line**. `max-width: 65ch` (or 20–35em).
- When a content column must be wide (images, tables), still cap paragraphs' width inside it.

## Baseline alignment
When mixing font sizes on one line (big card title + small actions), align by **baseline**, not vertical center: `flex items-baseline`.

## Line height
- Inversely proportional to font size: small text needs more, large text less.
  - body 14–18px: `1.5–1.75`
  - subheads 20–30px: `1.25–1.35`
  - display 36px+: `1–1.15`
- Proportional to line length: narrow columns can use ~1.5; very wide text may need up to ~2.

## Links
- In prose, links must be clearly distinguishable (color and/or underline).
- In link-dense UI (nav, tables, cards), don't make everything colored; use font weight or darker color. Ancillary links can reveal underline/color only on hover.

## Alignment
- Left-align (in LTR languages) by default.
- Center only headlines and short blocks (≤ 2–3 lines). If one centered block is too long, shorten the copy instead.
- **Right-align numbers** in tables and use `font-variant-numeric: tabular-nums` so decimals line up.
- Justified text only with hyphenation (`text-align: justify; hyphens: auto;`) and only for a deliberately print-like look.

## Letter-spacing
- Generally trust the typeface designer.
- **Tighten large headlines** set in a text-oriented family: `tracking-tight` (-0.025em) / `-0.02em`.
- Don't do the reverse (headline fonts at small sizes rarely work).
- **Loosen all-caps** text: `uppercase tracking-wide` (0.025–0.1em) — uppercase letters lack the shape variety of lowercase.
