# Style-Specific Prompts

Different aesthetics for different products. Pick the vibe, paste the prompt.

---

## Minimal / Clean (Apple-inspired)

```
Design aesthetic: Minimal, Apple-inspired.

Visual Language:
- Maximum restraint. Every element must justify its existence.
- Background: pure white (oklch(0.995, 0, 0)) in light mode
- Text: near-black (oklch(0.15, 0.005, 250)) for headings, oklch(0.4, 0.005, 250) for body
- One accent color used extremely sparingly — only for primary CTAs and active states
- No gradients on UI elements. Flat, solid colors only.
- Photography: high-quality product shots on clean backgrounds

Typography:
- SF Pro Display / Inter for headings (large, tight tracking: -0.03em)
- SF Pro Text / Inter for body
- Very large headlines (61px+), very small supporting text (14px)
- Extreme contrast between heading and body creates drama

Spacing:
- Extremely generous white space — double what feels "enough"
- Section padding: 96-128px vertical
- Content centered, narrow max-width (800px for text)

Motion:
- Minimal, purposeful. No decorative animations.
- Fade-in on scroll, 300ms, ease-out
- Page transitions: crossfade 200ms

Reference: apple.com, linear.app, notion.so, stripe.com
```

## SaaS / Product (Linear-inspired)

```
Design aesthetic: Modern SaaS product UI.

Visual Language:
- Dark-first design with high-contrast elements
- Background: oklch(0.13, 0.015, 270) — deep blue-gray
- Surfaces: oklch(0.17, 0.012, 270) for cards, oklch(0.20, 0.010, 270) for elevated
- Accent: vibrant purple or blue (oklch(0.65, 0.25, 280))
- Subtle gradients on CTAs and highlights (primary → slightly shifted hue)
- Glow effects: primary color at 10-20% opacity behind key elements

Typography:
- Inter or custom geometric sans
- Monospace (JetBrains Mono) for data, stats, code
- All-caps labels for categories (12px, 600 weight, 0.05em tracking)

Components:
- Glass-morphism on overlays: background blur(16px), white at 5% opacity, 1px white border at 10%
- Subtle noise/grain texture overlay (SVG filter, opacity 0.03)
- Command palette (⌘K) with search

Motion:
- Smooth, responsive — everything transitions
- Keyboard-centric interactions
- Loading: skeleton screens with shimmer animation

Reference: linear.app, raycast.com, vercel.com/dashboard, arc.net
```

## Editorial / Content (Medium-inspired)

```
Design aesthetic: Editorial, content-focused.

Visual Language:
- Typography-driven design, minimal UI chrome
- Background: warm white (oklch(0.98, 0.005, 80)) — slight warm tint
- Wide margins, narrow text column (680px max-width)
- Pull quotes, drop caps, horizontal rules as section breaks
- Imagery: full-bleed, high-quality editorial photography

Typography:
- Serif for body text (Instrument Serif, Lora, or Source Serif Pro) at 18-20px
- Sans-serif for UI elements and captions (Inter, 14px)
- Very generous line-height: 1.7 for body
- Drop caps on first paragraph: float, 3-line height, serif, bold

Layout:
- Single column, centered
- Footnotes/sidenotes in margins on desktop
- Article metadata (author, date, read time) minimal, muted
- Related articles: simple text links, not cards

Reference: medium.com, nytimes.com/interactive, stripe.com/blog, linear.app/blog
```

## Dashboard / Data-Dense

```
Design aesthetic: Professional data dashboard.

Visual Language:
- Information density done right — lots of data, zero clutter
- Muted color palette with bright accents only for data visualization
- Background: oklch(0.97, 0.005, 230) light gray-blue
- Cards: white, shadow-xs, 1px neutral-100 border
- Status indicators: small colored dots (8px), not large badges

Typography:
- Tabular numbers everywhere (font-variant-numeric: tabular-nums)
- Monospace for KPIs and metrics
- Data labels: 11-12px, 500 weight, uppercase, 0.05em tracking, muted color
- Values: 24-32px, 600-700 weight

Data Visualization:
- Color palette: 5-7 distinct hues at similar lightness (oklch perceptually uniform)
- Chart grid lines: dashed, 1px, opacity 0.15
- Tooltips: dark background (oklch(0.2, 0, 0)), 12px text, 8px border-radius, shadow-lg
- Legends: inline or above chart, not in a separate box

Layout:
- Sidebar (240px) + main content
- Metric cards: grid, auto-fill, minmax(240px, 1fr)
- Bento grid layout for mixed-size widgets

Reference: vercel.com/dashboard, linear.app, posthog.com, grafana dashboards
```
