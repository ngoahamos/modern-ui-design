---
name: modern-ui-design
description: Practical visual-design rules for building and reviewing modern web/app interfaces (hierarchy, spacing, typography, color, depth, images, polish). Use whenever creating or restyling UI — pages, components, dashboards, forms, landing pages, Tailwind/CSS styling — or when asked to make an interface "look better", "more modern", "more polished", or to review/critique a UI design.
---

# Modern UI Design

A developer-oriented design system for producing interfaces that look deliberately designed. The principles are distilled from the ideas popularized by *Refactoring UI* (Adam Wathan & Steve Schoger), rewritten as actionable rules for code.

## How to use this skill

**When building new UI**, follow the workflow below, then apply the core rules.
**When improving / reviewing UI**, run through `references/review-checklist.md` and fix the highest-impact issues first (hierarchy → spacing → typography → color → depth → polish).

Load a reference file only when the task touches that topic:

| Topic | File |
|---|---|
| Process, personality, design systems | `references/process-and-systems.md` |
| Visual hierarchy, labels, buttons | `references/hierarchy.md` |
| Whitespace, spacing scale, layout, grids | `references/layout-and-spacing.md` |
| Type scale, fonts, line length/height, alignment | `references/typography.md` |
| Palettes, shades, greys, contrast, accessibility | `references/color.md` |
| Shadows, elevation, light, flat depth, layering | `references/depth.md` |
| Photos, text on images, icons, user uploads | `references/images.md` |
| Accent borders, backgrounds, empty states, fewer borders | `references/finishing-touches.md` |
| Audit checklist | `references/review-checklist.md` |
| Ready-made design tokens (CSS variables + Tailwind notes) | `assets/tokens.css` |

## Workflow

1. **Start with a feature, not the shell.** Design the core piece of functionality (e.g. "search flights" form) before nav bars, sidebars, or footers. The shell is decided once real features exist.
2. **Pick a personality up front** (serious / neutral / playful). It decides font, primary hue, border radius, and copy tone. Stay consistent with it.
3. **Use the system, never arbitrary values.** Pull every size, space, color, radius, and shadow from a predefined scale (`assets/tokens.css` or the project's existing tokens/Tailwind config). If the project already has a design system, use it and don't invent a parallel one.
4. **Establish hierarchy in greyscale first.** Get importance right with size, weight, and grey shades before adding color.
5. **Design the smallest shippable version.** Don't render UI for features that don't exist yet.
6. **Cover real states**: empty, loading, error, long content, many items, one item.
7. **Polish last**: accent colors, depth, decorative backgrounds, custom controls.

## Core rules (apply always)

### Hierarchy
- Every screen has one primary focus. Decide what matters most, second, and third, and style accordingly.
- Express importance with **weight and color before size**. Don't make primary text huge or secondary text tiny.
- Use ~3 text colors: dark (primary), mid grey (secondary), light grey (tertiary). Use 2 weights for UI: normal (400–500) and bold (600–700). Avoid weights below 400 for UI text.
- **Emphasize by de-emphasizing**: if the main thing doesn't stand out, quiet everything that competes with it.
- **Avoid `label: value` layouts.** Let format or context speak (`12 left in stock`, `3 bedrooms`). When labels are needed, make them smaller/lighter than the value.
- Heading tags are semantics, not sizes. An `h1` page title in an app can be small; section titles often act like labels.
- Buttons follow a hierarchy: **primary** = solid, high contrast (one per view); **secondary** = outline or soft fill; **tertiary** = link style. Destructive actions are not automatically big and red — make them red-and-bold only in the confirmation step.
- On colored backgrounds, never use grey text or white-with-opacity; pick a lighter/darker tint of the background hue.
- Heavy elements (solid icons) get softer colors; thin, faint elements (1px borders) can get more width instead of more darkness.

### Spacing & layout
- **Start with too much whitespace, then remove.** Density is a deliberate choice (dashboards), not a default.
- Use a non-linear spacing scale (4, 8, 12, 16, 24, 32, 48, 64, 96, 128, 192, 256…). Adjacent values should differ by ≥ ~25%.
- **Space around a group > space inside a group.** Ambiguous spacing is a bug (form label closer to its input than to the previous input; heading closer to the section below than above).
- Don't fill the screen because it's there. Give elements the width they need (`max-width`), and split into columns rather than stretching.
- Fixed widths for things like sidebars; fluid for main content. Use `max-width` instead of grid-percentage widths for cards/forms so they only shrink when necessary.
- Design mobile (~400px) first, then adapt.
- Don't scale everything proportionally: large elements shrink faster on small screens; button padding grows disproportionately for large buttons and tightens for small ones.

### Typography
- Hand-picked type scale, in `px`/`rem` (never nested `em`): 12, 14, 16, 18, 20, 24, 30, 36, 48, 60, 72.
- Default to a neutral sans or the system font stack; choose families with many weights (≥ 5).
- Body paragraphs: 45–75 characters per line (`max-width: 65ch` or 20–35em), even if the container is wider.
- Line height is inversely proportional to font size: ~1.5–1.75 for body, ~1.25 for subheads, ~1–1.15 for large headings. Wider text needs taller line height.
- Align mixed font sizes on one line by **baseline** (`items-baseline`), not center.
- Left-align text; center only short (≤ 2–3 lines) blocks. Right-align numbers in tables (and use `tabular-nums`).
- Tighten letter-spacing on large headlines (`-0.01em` to `-0.025em`); widen it on small all-caps labels (`0.05em`+).
- In link-heavy UI, don't make every link blue; use weight/darker color, or reveal underline on hover for ancillary links.

### Color
- Think in HSL (or OKLCH): hue, saturation, lightness.
- A real palette needs **8–10 greys**, **5–10 shades of each primary**, and shades for accents (red/danger, amber/warning, green/success, plus extras for categories). Define them up front (100–900); never generate shades ad hoc with `lighten()`/`darken()`.
- Don't use pure black; darkest grey is very dark, slightly tinted.
- Raise saturation as shades move away from mid-lightness so they don't look washed out. Shift hue slightly (≤ 20–30°) toward brighter hues for lighter shades, darker hues for darker shades.
- Tint greys cool (blue) or warm (yellow/orange) to match the personality.
- Meet WCAG contrast: 4.5:1 for normal text, 3:1 for large text. If white-on-color needs a too-dark background, **flip it**: dark colored text on a light tint.
- Never rely on color alone (add icons, text, or lightness differences).

### Depth
- Light comes from above: raised elements get a lighter top edge and a shadow below; inset elements (inputs, wells) get a shadow at the top inside.
- Shadows encode elevation, chosen from a fixed set of ~5: small (buttons/cards) → medium (dropdowns/popovers) → large (modals).
- Good shadows have two layers: a large soft ambient one + a tight darker one; the tight one fades out at higher elevations.
- Flat designs still use depth: lighter surface = closer, darker = further; solid zero-blur offset shadows.
- Overlap elements across section boundaries to create layers.

### Images & icons
- Use real, high-quality photos; never plan to "swap placeholders later".
- Text over images needs consistent contrast: overlay, lower image contrast, colorize, or a soft glow text-shadow.
- Use icons near their drawn size; for big slots, put a small icon inside a colored shape. Don't shrink full screenshots — crop or use a smaller viewport.
- Constrain user uploads: fixed aspect ratio + `object-fit: cover`; prevent background bleed with a subtle inner shadow/semi-transparent ring.

### Finishing touches
- Upgrade defaults: icon bullets, styled quotes, custom checkboxes/radios in brand color, nicer link underlines.
- Accent borders (top of card, side of alert, active nav item) add color cheaply.
- Break monotony with background color changes, subtle gradients (hues ≤ 30° apart), low-contrast patterns or shapes.
- Design empty states deliberately: illustration + clear CTA; hide filters/tabs that do nothing yet.
- Use fewer borders: separate with shadow, background-color difference, or more spacing.
- Rethink default components: dropdowns with sections/icons, tables with combined columns and richer cells, radio groups as selectable cards.

## Output expectations

When generating UI code:
- Use the project's existing tokens/Tailwind theme; otherwise use `assets/tokens.css` values (or the equivalent Tailwind default scale, which matches these principles).
- Ensure every color pair used for text passes WCAG AA.
- Include hover, focus-visible, active, and disabled states for interactive elements.
- After building, briefly state the hierarchy decisions made (what is primary/secondary/tertiary) if the user is reviewing design.
