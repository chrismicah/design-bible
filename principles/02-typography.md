# Typography

Typography is 90% of web design. Get this right and you're already ahead of most vibe-coded sites.

## Type Scale

Don't pick random font sizes. Use a **modular scale** with a consistent ratio.

### Recommended Scale (ratio 1.25 — "Major Third")
```
12px  — caption, fine print
14px  — small body, metadata, labels  
16px  — base body text (browser default, never go smaller)
20px  — large body, lead paragraphs
25px  — h4, card titles
31px  — h3, section headers
39px  — h2, page sections
49px  — h1, hero headlines
61px  — display, landing hero
```

### Why a Scale Matters
- Creates **typographic hierarchy** — the viewer instantly knows what's important
- Prevents the "everything is the same size" vibe-coded look
- Limits choices to a deliberate set

## Font Selection

### Safe Professional Choices
| Purpose | Font | Why |
|---------|------|-----|
| Body | **Inter** | Designed for screens, excellent legibility, variable font |
| Body alt | **DM Sans** | Geometric, modern, slightly warmer than Inter |
| Headlines | **Instrument Serif** | Contemporary editorial feel |
| Headlines alt | **Cal Sans** | Geometric display, modern SaaS aesthetic |
| Monospace | **JetBrains Mono** | Ligatures, designed for code |
| System | `-apple-system, BlinkMacSystemFont, 'Segoe UI', system-ui` | Native feel |

### Font Pairing Rules
- **Max 2 typefaces** per project (one sans, one serif OR one body, one display)
- Use **weight and size** to create contrast, not multiple font families
- Pair a geometric sans (Inter) with a transitional serif (Instrument Serif)

## Line Height & Spacing

```css
/* Body text */
line-height: 1.5 to 1.6;
letter-spacing: normal; /* Inter doesn't need tracking */

/* Headlines */
line-height: 1.1 to 1.2;
letter-spacing: -0.02em to -0.03em; /* Tighten large text */

/* Captions / Small text */
line-height: 1.4;
letter-spacing: 0.01em; /* Open up small text slightly */

/* ALL-CAPS labels */
letter-spacing: 0.05em to 0.1em;
font-size: 12px;
font-weight: 600;
text-transform: uppercase;
```

## OpenType Features

These separate amateur from professional typography:

```css
font-feature-settings: 
  'cv11' 1,   /* Single-story 'a' in Inter */
  'ss01' 1,   /* Alternate stylistic set */
  'liga' 1,   /* Standard ligatures */
  'calt' 1;   /* Contextual alternates */

/* Tabular numbers for data/tables */
font-variant-numeric: tabular-nums;

/* Oldstyle figures for body text */
font-variant-numeric: oldstyle-nums;
```

## Anti-Aliasing

```css
-webkit-font-smoothing: antialiased;
-moz-osx-font-smoothing: grayscale;
text-rendering: optimizeLegibility;
```

## Prompt Fragment
> "Use Inter (variable, 400/500/600 weights) for body and UI text at 16px base with 1.5 line-height. Headlines: tighten letter-spacing to -0.02em, line-height 1.15. Use a 1.25 modular type scale (16, 20, 25, 31, 39, 49px). Apply `font-feature-settings: 'cv11'` for Inter's single-story a. Enable `-webkit-font-smoothing: antialiased`. Limit to 4 distinct text sizes per view."
