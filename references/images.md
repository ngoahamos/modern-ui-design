# Images & Icons

## Use good photos
Bad photography sinks otherwise good designs. Options: hire a photographer for specific needs, or use high-quality stock (Unsplash, Pexels, paid libraries). Don't design around placeholders hoping phone photos will do later. When generating UI without real assets, prefer clearly-marked neutral placeholders or illustration over low-quality images, and flag the need for real photos.

## Text over images needs consistent contrast
Photos have light and dark regions; any single text color fails somewhere. Reduce the image's dynamic range:

1. **Overlay**: dark semi-transparent for light text, white for dark text.
   `bg-gradient-to-t from-black/70 via-black/30 to-transparent` works well for bottom captions.
2. **Lower image contrast** (and readjust brightness) — affects only extremes more than an overlay: `filter: contrast(.75) brightness(.8)`.
3. **Colorize**: lower contrast → desaturate → solid brand color fill with `mix-blend-mode: multiply`. Also harmonizes photos with brand colors.
4. **Text glow**: `text-shadow: 0 0 24px rgb(0 0 0 / .5)` — large blur, no offset; boosts contrast only around letters. Combine with a milder contrast reduction.

## Everything has an intended size
- **Don't scale icons up.** Icons drawn for 16–24px look chunky at 3–4×. For large feature slots, place the small icon inside a colored shape:
  ```html
  <div class="flex h-12 w-12 items-center justify-center rounded-lg bg-indigo-100 text-indigo-600">
    <svg class="h-6 w-6">…</svg>
  </div>
  ```
- **Don't scale screenshots down** heavily (16px text becomes unreadable 4px). Instead: capture at a smaller viewport (tablet layout) and give it room, crop to a partial screenshot, or draw a simplified illustration of the UI with lines for text.
- **Don't scale icons down either.** A detailed logo at favicon size turns to mush; redraw a simplified version at the target size.
- Keep icon sizes on the sizing scale (12, 16, 20, 24, 32) and consistent stroke width within a set.

## User-uploaded content
- **Control shape and size**: fixed aspect-ratio containers with cropping.
  ```html
  <img class="aspect-square w-full object-cover rounded-lg" src="…" alt="…">
  ```
- **Prevent background bleed** (white product photo on white card): use a subtle inner shadow or a semi-transparent inner ring instead of a solid border, which clashes with image colors:
  `box-shadow: inset 0 0 0 1px rgb(0 0 0 / .08);` (Tailwind `ring-1 ring-inset ring-black/5`, applied on a wrapper since `<img>` can't render inset shadows over itself).
- Always handle missing images (fallback avatar with initials, neutral placeholder).
