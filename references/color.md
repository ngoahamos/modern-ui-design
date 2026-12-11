# Color

## Use HSL (or OKLCH), not hex
Hex/RGB hides relationships between colors. Think in:
- **Hue** (0–360°): 0 red, 120 green, 240 blue.
- **Saturation** (0–100%): 0 = grey.
- **Lightness** (0–100%): 0 black, 50 pure hue, 100 white.

Don't confuse HSL with HSB/HSV (used by many design tools): HSB brightness 100% is white only when saturation is 0.
Modern CSS also supports `oklch()`, which is perceptually uniform — equal lightness steps *look* equal across hues. Prefer it for new palettes if browser support targets allow.

## You need more colors than a 5-swatch generator gives
Three groups:

1. **Greys — 8–10 shades.** Text, backgrounds, panels, borders, controls: most of the UI is grey. Start from a very dark grey (not pure `#000`) up to a near-white.
2. **Primary — 1–2 hues × 5–10 shades.** Buttons, links, active states. Lightest shades = tinted backgrounds (alerts, badges); darkest = text on those tints.
3. **Accents — several hues × shades.** Semantic: red (danger/destructive), amber/yellow (warning), green (success/positive), plus attention colors (teal, pink…) for "new" badges. Category-heavy UIs (charts, calendars, tags) need more.

Complex UIs commonly have ~10 hues × 5–10 shades.

## Build shades up front (100–900)
Never derive shades on the fly with `lighten()/darken()` — you end up with dozens of near-identical variants.
1. **Base (500)**: a shade that would work as a button background. Judge by eye; there's no fixed lightness.
2. **Edges**: darkest (900) good for text on tinted bg; lightest (100) good as a subtle tinted background. An alert component is a good test bed for both.
3. **Fill gaps**: pick 700 and 300 as midpoints, then 800/600/400/200. (Add 50 / 950 if needed.)
4. **Greys**: same process — darkest = your darkest text color, lightest = a subtle off-white background.
5. **Trust your eyes.** Tweak individual shades in use, but avoid adding new shades casually — a palette that keeps growing is no system.

## Keep saturation alive at the extremes
Saturation looks weaker near 0% and 100% lightness. Increase saturation for very light and very dark shades so they don't look washed out.

### Perceived brightness & hue rotation
Hues differ in perceived brightness (yellow looks lighter than blue at equal HSL lightness). Perceived brightness ≈ `sqrt(0.299·R² + 0.587·G² + 0.114·B²)`. Bright hues: ~60° (yellow), 180° (cyan), 300° (magenta). Dark hues: 0° (red), 120° (green), 240° (blue).

- To lighten a color without losing intensity, rotate hue slightly toward the nearest bright hue; to darken, toward the nearest dark hue.
- Example: yellow palette — shift darker shades toward orange so they look rich, not muddy brown.
- Keep rotation within ~20–30° or it becomes a different color. Combine with lightness changes.

## Greys with temperature
Pure 0%-saturation grey is rarely best. Tint greys:
- **Cool**: a bit of blue (hue ~210–220°) — techy, crisp (Tailwind `slate`).
- **Warm**: a bit of yellow/orange (hue ~30–40°) — friendly, editorial (Tailwind `stone`).
Increase saturation slightly on the lightest and darkest grey shades to keep temperature consistent.

## Accessible without ugly
WCAG AA: **4.5:1** for normal text (< ~18px regular / 14px bold), **3:1** for large text and UI component boundaries.

- **Flip the contrast**: white on a colored bg often forces a very dark, attention-grabbing bg. Instead use dark colored text on a light tint (`bg-emerald-50 text-emerald-800`) for secondary elements like badges and alerts.
- **Colored text on colored bg** (secondary text in a dark panel): rather than pushing toward white, rotate the hue toward a brighter hue (cyan/magenta/yellow) to gain contrast while staying colorful.
- Verify every text/background pair; don't eyeball contrast.

## Don't rely on color alone
~8% of men have some color-vision deficiency.
- Pair color with icons, text, or shape: ▲ +12% / ▼ −4% rather than green/red numbers alone.
- In charts, distinguish series by lightness contrast (light vs dark) and/or patterns, direct labels, not just distinct hues.
- Color should reinforce what the design already communicates.

## Dark mode notes (extension)
- Don't just invert. Use dark greys (not black) for surfaces; elevated surfaces get *lighter* greys (lighter = closer).
- Reduce saturation of large colored areas; keep primaries slightly lighter than in light mode for contrast.
- Shadows are less visible — rely more on surface lightness and subtle borders.
