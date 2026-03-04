# Color Systems

Vibe-coded color: random hex values scattered everywhere. Professional color: a deliberate palette with perceptually uniform distribution.

## The 60-30-10 Rule

Every professional interface follows this distribution:
- **60%** — Dominant (background, surfaces) — neutral, low saturation
- **30%** — Secondary (cards, sections, supporting elements) — tinted neutral
- **10%** — Accent (CTAs, active states, key UI elements) — your brand color

### Why This Works
This isn't arbitrary — it comes from interior design and fashion. The human eye finds this ratio naturally harmonious. Vibe-coded sites often have 40-30-30 or worse, creating visual noise.

## Modern Color Spaces

**Stop using hex and HSL.** Use `oklch()` — it's perceptually uniform, meaning colors at the same lightness *actually look* the same brightness.

```css
:root {
  /* Primary palette */
  --color-primary-50:  oklch(0.97 0.01 250);
  --color-primary-100: oklch(0.93 0.03 250);
  --color-primary-200: oklch(0.87 0.06 250);
  --color-primary-300: oklch(0.78 0.10 250);
  --color-primary-400: oklch(0.68 0.15 250);
  --color-primary-500: oklch(0.58 0.18 250);  /* Base */
  --color-primary-600: oklch(0.50 0.16 250);
  --color-primary-700: oklch(0.42 0.13 250);
  --color-primary-800: oklch(0.35 0.10 250);
  --color-primary-900: oklch(0.27 0.07 250);
  
  /* Neutrals — slightly tinted toward primary hue */
  --color-neutral-50:  oklch(0.98 0.005 250);
  --color-neutral-100: oklch(0.95 0.005 250);
  --color-neutral-200: oklch(0.90 0.005 250);
  --color-neutral-300: oklch(0.83 0.008 250);
  --color-neutral-400: oklch(0.70 0.008 250);
  --color-neutral-500: oklch(0.55 0.008 250);
  --color-neutral-600: oklch(0.45 0.008 250);
  --color-neutral-700: oklch(0.35 0.008 250);
  --color-neutral-800: oklch(0.25 0.010 250);
  --color-neutral-900: oklch(0.18 0.010 250);
  --color-neutral-950: oklch(0.12 0.010 250);
}
```

### Key Insight: Tinted Neutrals
Pure grays look dead. Professional palettes tint their neutrals slightly toward the primary hue. Notice the `0.005-0.010` chroma values above — they carry just a hint of blue. This creates **cohesion** without visible color.

## Contrast & Accessibility

- **Body text**: minimum 7:1 contrast ratio (WCAG AAA)
- **Large text (18px+)**: minimum 4.5:1
- **UI components**: minimum 3:1 against adjacent colors
- **Never rely on color alone** for meaning — add icons, patterns, or text

## Semantic Color Tokens

```css
:root {
  --color-success: oklch(0.65 0.17 145);
  --color-warning: oklch(0.75 0.15 80);
  --color-error:   oklch(0.60 0.20 25);
  --color-info:    oklch(0.65 0.15 250);
}
```

## Dark Mode

Don't just invert. Professional dark mode:
- Background: **not pure black** — use `oklch(0.15 0.01 250)` (dark gray with tint)
- Reduce chroma slightly on accent colors (saturated colors vibrate on dark backgrounds)
- Increase font-weight by one step (light text on dark appears thinner)
- Elevate surfaces with **lightness**, not shadows (cards slightly lighter than background)

## Prompt Fragment
> "Use oklch() color space for all colors. Create a 10-step primary palette from oklch(0.97, 0.01, H) to oklch(0.18, 0.01, H). Tint neutrals toward the primary hue at chroma 0.005-0.01. Follow 60-30-10 color distribution: 60% neutral surfaces, 30% secondary/supporting, 10% primary accent. Ensure WCAG AA contrast minimums. For dark mode: use oklch(0.15, 0.01, H) as base background, not pure black."
