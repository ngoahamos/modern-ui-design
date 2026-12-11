# Depth

## Emulate a light source from above
Real objects lit from above: upward-facing edges are lighter, downward-facing edges and areas under overhangs are darker. Our eyes read this as raised or recessed. Users look slightly down at screens, so show the top edge of raised things and hide the bottom one.

**Raised element (button, card)**
- Top edge slightly lighter than the face: a 1px top border or `inset 0 1px 0 <lighter-shade>`. Hand-pick the lighter shade — semi-transparent white drains saturation.
- Short, small-blur dark shadow below: `0 1px 2px rgb(0 0 0 / 0.15)`. Keep blur a couple of px; these edge shadows are fairly sharp.

```css
.btn-raised {
  background: hsl(230 80% 56%);
  box-shadow: inset 0 1px 0 hsl(230 90% 68%), 0 1px 3px hsl(230 40% 20% / 0.3);
}
```

**Inset element (input, well, checkbox)**
- Bottom lip slightly lighter: bottom border or `inset 0 -1px 0 <lighter>`.
- Small dark inset shadow at top: `inset 0 2px 2px rgb(0 0 0 / 0.08)`.

Don't chase photorealism — a few cues are enough; overdoing it adds noise.

## Shadows convey elevation
Shadows place elements on a z-axis; closer = more attention.

| Level | Use | Example |
|---|---|---|
| xs | subtle lift, inputs | `0 1px 2px 0 rgb(0 0 0 / .05)` |
| sm | buttons, cards | `0 1px 3px rgb(0 0 0 / .12), 0 1px 2px rgb(0 0 0 / .24)` |
| md | popovers, dropdowns | `0 4px 6px -1px rgb(0 0 0 / .1), 0 2px 4px -2px rgb(0 0 0 / .1)` |
| lg | sticky panels, toasts | `0 10px 15px -3px rgb(0 0 0 / .1), 0 4px 6px -4px rgb(0 0 0 / .1)` |
| xl | modals, dialogs | `0 20px 25px -5px rgb(0 0 0 / .1), 0 8px 10px -6px rgb(0 0 0 / .1)` |

- Define ~5 levels: decide smallest and largest, fill in linearly.
- **Pick by elevation, not looks**: "how high should this sit?" → assign the level.
- **Interaction**: lift on drag/grab (bigger shadow); press a button "into" the page (smaller or no shadow on `:active`); hover on clickable cards can raise one level.

## Two-part shadows
- **Ambient/cast shadow**: larger offset & blur, low opacity — light blocked by the object.
- **Contact shadow**: small offset & blur, darker — the area right under the object where even ambient light can't reach.
- As elevation increases, the contact shadow fades: distinct at low levels, near-invisible on modals.

```css
--shadow-low:  0 1px 3px hsl(220 30% 10% / .12), 0 1px 2px hsl(220 30% 10% / .24);
--shadow-high: 0 20px 40px hsl(220 30% 10% / .15), 0 2px 4px hsl(220 30% 10% / .03);
```
Tint shadows with the hue of the background (cool grey/blue) rather than pure black for a more natural feel.

## Depth in flat design
- **Color**: lighter than background = raised; darker = inset. (Works in dark mode too: elevated surfaces are lighter.)
- **Solid shadows**: short vertical offset, zero blur: `box-shadow: 0 4px 0 hsl(230 60% 40%)`.

## Overlap to create layers
- Let a card straddle the boundary between two backgrounds (hero → content) with negative margin (`-mt-16`).
- Make an element taller than its container so it pokes out on both sides.
- Overlap small controls (carousel arrows over image edges).
- Overlapping images: add an "invisible border" matching the background (`ring-4 ring-white`) so they don't clash — e.g. stacked avatars.
