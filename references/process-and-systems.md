# Process, Personality & Systems

## Start from functionality
- An app is a set of features. Navigation, sidebars, and page shells can't be designed well before you know what features they hold.
- Begin with one concrete task and list exactly what it needs. Example — "search for a flight": origin field, destination field, depart date, return date, search button. Build that first.
- Simple may be enough: a page that is mostly the core feature is often better than one wrapped in chrome.

## Fidelity comes in stages
1. **Low fidelity**: explore layouts quickly. Ignore fonts, shadows, icons. (Paper with a thick marker is a good way to force this.)
2. **Greyscale**: build with greys only so spacing, contrast, and size carry the hierarchy. Color added later then enhances a structure that already works.
3. **Real code early**: mockups are throwaway. Build it, use it, find the real edge cases, fix them, then design the next feature.

## Work in short cycles
- Design a simple version of the next feature → implement → iterate in the working UI until problems are gone → move to the next feature.
- Edge cases (2,000 contacts, overlapping events, where errors go) are far easier to solve in a working interface than in imagination.

## Be a pessimist about scope
- Don't put UI in the design for functionality you aren't ready to build (e.g. an "attachments" area on comments). If it proves hard, the whole feature stalls.
- Ship the smallest useful version; treat nice-to-haves as a later design pass.

## Choose a personality
Decide how the product should feel, then let these levers express it consistently:

| Lever | Serious / formal | Neutral | Playful / friendly |
|---|---|---|---|
| Font | Serif or tight geometric sans | Neutral sans (Inter, system UI) | Rounded sans |
| Color | Navy, dark green, gold, black | Blue (safe, familiar) | Pink, purple, orange, teal |
| Border radius | 0 – 2px | 4 – 8px | 12px+ / pill buttons |
| Copy tone | Impersonal, formal | Plain, direct | Casual, warm, first person |

- **Keep radius consistent.** Mixing sharp and rounded corners almost always looks worse than picking one.
- **Words are design.** Microcopy shapes personality as much as visuals.
- **Not sure?** Look at what the target audience already uses and match that register — but don't copy a direct competitor so closely that you look like a lesser version of it.

## Limit choices with systems
Unlimited options cause paralysis because several values are all "fine". Define constrained scales in advance and only pick from them:

- font size, font weight, line height
- color (greys, primary, accents — each with fixed shades)
- margin, padding, width, height
- box shadow, border radius, border width, opacity

You don't need all of them on day one; adopt a systems mindset and never make the same micro-decision twice.

### Choose by elimination
With a scale whose steps are visibly different:
1. Guess the best value (say icon size 16).
2. Try the neighbors (12 and 24).
3. If both neighbors look wrong, you're done. If one looks better, make it the new middle and repeat.
