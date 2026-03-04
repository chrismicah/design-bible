# Spatial Systems & Layout

The #1 tell of a vibe-coded UI is **inconsistent spacing**. Professional design uses a spatial system — a base unit that everything snaps to.

## The 8px Grid

Use a base unit of **8px**. All spacing, padding, margins, and sizing should be multiples of 8.

```
4px   — tight (icon padding, inline gaps)
8px   — base unit
12px  — small gap (use sparingly, 4+8)
16px  — comfortable (default padding, paragraph spacing)
24px  — section internal spacing
32px  — card padding, medium separation
48px  — section gaps
64px  — major section separation
96px  — hero/landing breathing room
128px — page-level vertical rhythm
```

### Why It Works
- Creates **visual rhythm** — the eye detects consistent intervals subconsciously
- Aligns to device pixel grids (most screens are 1x, 2x, or 3x — 8 divides cleanly)
- Reduces decision fatigue — you pick from a scale, not from infinity

### Technical Language for Prompts
> "Use an 8px base spatial grid. All margins, padding, and gaps should be multiples of 8 (8, 16, 24, 32, 48, 64). Use CSS custom properties for spacing tokens: `--space-1: 0.25rem`, `--space-2: 0.5rem`, `--space-3: 1rem`, `--space-4: 1.5rem`, `--space-6: 2rem`, `--space-8: 3rem`, `--space-12: 4rem`."

## Layout Principles

### Content Width
- **Readable line length**: 45–75 characters (roughly `max-width: 65ch` for body text)
- **Max content width**: 1280px for full layouts, 768px for text-heavy content
- **Never let text run full-width** on desktop — it destroys readability

### Alignment
- Use **CSS Grid** for page-level layout, **Flexbox** for component-level
- Everything should align to an invisible vertical axis
- Left-align body text. Center-align only headlines and CTAs when intentional
- **Optical alignment** > mathematical alignment (icons often need 1-2px nudges)

### White Space
- White space is not "empty" — it's **active negative space** that creates hierarchy
- When in doubt, add more space, not less
- Group related elements tightly; separate unrelated ones generously (Law of Proximity)

### Prompt Fragment
> "Apply generous white space between sections (minimum 64px). Use CSS Grid with `gap` for layout. Limit body text to `max-width: 65ch`. Group related elements with 16px gaps; separate sections with 48-64px gaps."
