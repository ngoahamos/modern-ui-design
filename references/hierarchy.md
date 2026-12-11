# Visual Hierarchy

Hierarchy — how important elements look relative to each other — is the single biggest factor in UI looking "designed". When everything competes, the UI is noise. Deliberately demote secondary and tertiary content and the same colors/fonts/layout suddenly look clean.

## Size is not the only lever
Relying on font size alone makes primary text too large and secondary text too small. Prefer:

- **Weight** to promote: a bold title at a moderate size beats a giant regular one.
- **Color** to demote: a softer grey at a readable size beats tiny text.

Default kit:

| Role | Color | Weight |
|---|---|---|
| Primary (titles, key values) | darkest grey (e.g. `gray-900`) | 600–700 |
| Secondary (meta, descriptions) | mid grey (`gray-600`) | 400–500 |
| Tertiary (footnotes, timestamps, copyright) | light grey (`gray-400/500`) | 400 |

Avoid weights < 400 in UI text; for de-emphasis use color or a slightly smaller size.

## Text on colored backgrounds
Grey-on-white works because it **lowers contrast**, not because it's grey. On a colored background:
- ❌ grey text — looks dirty.
- ❌ white at reduced opacity — looks washed-out/disabled and lets images/patterns show through.
- ✅ hand-pick a color of the **same hue** as the background, adjusting saturation and lightness until it reads as secondary (e.g. `indigo-200` on `indigo-700`).

## Emphasize by de-emphasizing
If the active nav item won't "pop", soften the inactive items instead. If a sidebar competes with content, remove its background so it sits on the page surface.

## Labels are a last resort
Naive `Label: Value` displays give every datum equal weight.
1. **Drop the label** when format or context makes it obvious (email, phone, price, a department under a person's name).
2. **Merge label into value**: `12 left in stock`, `3 bedrooms`, `Joined March 2024`.
3. **When labels are needed** (dashboards, repeated similar stats): label is supporting — smaller, lighter, maybe uppercase-small; value is prominent.
4. **When users scan for the label** (spec sheets: "Depth", "Weight"): emphasize the label slightly (darker), keep the value only a little lighter.

```html
<!-- stat card -->
<div>
  <p class="text-sm font-medium text-gray-500">Monthly revenue</p>
  <p class="mt-1 text-3xl font-semibold text-gray-900">$48,290</p>
</div>
```

## Visual hierarchy ≠ document hierarchy
Use `h1`–`h6` for semantics, then style for the visual role. App page/section titles often behave like labels — small, maybe uppercase, letting the content be the focus. A heading can even be visually hidden (`sr-only`) if the content is self-explanatory.

## Balance weight and contrast
Bold reads as emphasized because it covers more pixels. Same logic elsewhere:
- **Heavy elements (solid icons) next to text** feel too loud → give them a softer color (`text-gray-400`).
- **Light elements (1px soft borders) too faint** → increase width (2px) rather than darkening, keeping the soft look.

## Action hierarchy
Most views have one primary action, a few secondary, some tertiary.

| Level | Treatment | Tailwind-ish |
|---|---|---|
| Primary | solid, high-contrast fill | `bg-indigo-600 text-white` |
| Secondary | outline or soft tint | `border border-gray-300 text-gray-700` / `bg-indigo-50 text-indigo-700` |
| Tertiary | link-styled | `text-gray-600 hover:text-gray-900 font-medium` |

**Destructive actions**: if "Delete" isn't the main action on the page, render it as secondary/tertiary (maybe red text). Use the big red solid button in the confirmation dialog, where delete *is* the primary action.
