# UI Review Checklist

Work top-down; earlier sections usually have the biggest impact. For each failed item, propose or apply a concrete fix (with token/class values).

## 1. Hierarchy
- [ ] Is there one obvious primary focus per screen/section?
- [ ] Primary / secondary / tertiary content distinguishable via weight and color (not just size)?
- [ ] No more than ~3 text colors and ~2 weights in normal UI text? No weights < 400?
- [ ] Competing elements de-emphasized (inactive nav, sidebars, meta info)?
- [ ] Data shown without needless `Label: Value`? Labels lighter than values where present?
- [ ] Headings sized by visual role, not by tag?
- [ ] One primary button; secondary/tertiary actions visually quieter? Destructive actions not shouting unless in confirmation?
- [ ] No grey text or white-with-opacity text on colored backgrounds?
- [ ] Solid icons beside text softened? Faint borders thickened rather than darkened?

## 2. Spacing & layout
- [ ] Generous whitespace; density only where deliberate?
- [ ] All spacing/sizes from the scale — no arbitrary values (13px, 22px, 37px)?
- [ ] Space between groups clearly larger than within groups (forms, headings, lists, horizontal clusters)?
- [ ] Content not stretched to fill the viewport; sensible `max-width`s?
- [ ] Fixed-width elements (sidebars) fixed; fluid areas fluid; cards use `max-width` instead of grid percentages?
- [ ] Mobile layout works; large text shrinks more than small text at small breakpoints?
- [ ] Button padding scales non-proportionally across sizes?

## 3. Typography
- [ ] Font sizes all from the type scale; defined in px/rem?
- [ ] Quality font (or system stack); at most 2 families?
- [ ] Paragraphs 45–75 chars wide?
- [ ] Line height tighter for headings, looser for small/wide text?
- [ ] Mixed sizes on one line baseline-aligned?
- [ ] Long text left-aligned; only short blocks centered; numbers right-aligned with tabular figures?
- [ ] Large headings tracked tighter; all-caps tracked wider?
- [ ] Links appropriately styled for context (prose vs link-dense UI)?

## 4. Color
- [ ] Colors from a defined palette with shades (no ad hoc hex values or `lighten()`)?
- [ ] Enough greys; no pure black text?
- [ ] Greys tinted consistently (cool or warm) to match personality?
- [ ] Light/dark shades not washed out?
- [ ] All text meets WCAG AA (4.5:1 normal, 3:1 large)?
- [ ] Badges/alerts use light tint bg + dark text where white-on-color would be too heavy?
- [ ] Meaning never conveyed by color alone (icons/text/lightness also used)?

## 5. Depth
- [ ] Shadows chosen from a fixed elevation scale and matched to z-position (card < dropdown < modal)?
- [ ] Shadows subtle, ideally two-layer, tinted not pure black?
- [ ] Interactive feedback via elevation (hover lift, active press)?
- [ ] Consistent light direction (top)?
- [ ] Opportunities for layering/overlap used where it helps?

## 6. Images
- [ ] High-quality, consistent imagery?
- [ ] Text over images readable everywhere (overlay/contrast/colorize/glow)?
- [ ] Icons used near native size; large icon slots use icon-in-shape?
- [ ] Screenshots not shrunk illegibly?
- [ ] User uploads constrained (aspect ratio + `object-cover`) and protected from background bleed? Fallbacks for missing images?

## 7. Polish & states
- [ ] Defaults supercharged (bullets, quotes, checkboxes, links)?
- [ ] Bland areas get accent borders or background treatment?
- [ ] Borders minimized (spacing, bg contrast, shadow used instead)?
- [ ] Empty, loading, error, and overflow states designed?
- [ ] Hover, focus-visible, active, disabled states on all interactive elements?
- [ ] Consistent border radius matching the chosen personality?
- [ ] Copy tone consistent with personality; microcopy concise?
