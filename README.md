# modern-ui-design — a Claude skill for polished interfaces

A [Claude Code / Claude Agent Skill](https://docs.claude.com/en/docs/claude-code/skills) that teaches Claude practical visual-design rules for building and reviewing modern UIs: hierarchy, spacing, typography, color, depth, imagery and finishing touches. It also ships a set of starter design tokens.

Claude loads it automatically when you ask it to build, restyle or critique a page, component, dashboard or form, or to make something "look better".

## What's inside

```
modern-ui-design/
├── SKILL.md                     # Entry point: workflow + core rules (always loaded)
├── references/                  # Loaded only when relevant
│   ├── process-and-systems.md   # Feature-first process, personality, constrained systems
│   ├── hierarchy.md             # Weight/color over size, labels, button hierarchy
│   ├── layout-and-spacing.md    # Whitespace, spacing scale, grids, ambiguous spacing
│   ├── typography.md            # Type scale, fonts, line length/height, alignment
│   ├── color.md                 # HSL/OKLCH, shade scales, greys, contrast, a11y
│   ├── depth.md                 # Light source, elevation shadows, layering
│   ├── images.md                # Photos, text on images, icon sizing, user uploads
│   ├── finishing-touches.md     # Accent borders, backgrounds, empty states, fewer borders
│   └── review-checklist.md      # Step-by-step UI audit
└── assets/
    └── tokens.css               # Spacing, type, color, radius, shadow tokens + examples
```

## Installation

**Personal (all your projects):**

```bash
git clone https://github.com/ngoahamos/modern-ui-design.git ~/.claude/skills/modern-ui-design
```

**Single project (shared with your team through the repo):**

```bash
git clone https://github.com/ngoahamos/modern-ui-design.git .claude/skills/modern-ui-design
```

**Claude.ai / Claude Desktop:** zip the `modern-ui-design` folder and upload it under *Settings → Capabilities → Skills*.

## Usage

Once it's installed you don't have to do anything special. Ask Claude things like:

- "Build a pricing page for my SaaS."
- "This settings screen looks cluttered. Make it look more polished."
- "Review the UI of `src/components/Dashboard.tsx` and fix the design issues."
- "Create design tokens for a warm, playful brand."

To call it explicitly, say: *"Use the modern-ui-design skill to…"*

## Credits

The principles are distilled from, and inspired by, **[Refactoring UI](https://www.refactoringui.com/)** by Adam Wathan & Steve Schoger. This project is an independent summary written in original wording for use as AI-assistant guidance. It isn't affiliated with or endorsed by the authors, and it contains none of the book's text or illustrations. The book has many visual before/after examples that this skill can't replace, so if you find this useful, buy it.

## License

MIT. See [LICENSE](LICENSE). This covers only the original text and code in this repository.
