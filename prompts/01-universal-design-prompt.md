# The Universal Design Prompt

Paste this at the start of any coding agent session. It establishes a professional design baseline.

---

## Full Prompt (copy everything below the line)

```
DESIGN SYSTEM REQUIREMENTS:

Spatial System:
- 8px base grid. All spacing values must be multiples of 8 (8, 16, 24, 32, 48, 64, 96).
- Define spacing tokens as CSS custom properties.
- Body text max-width: 65ch. Content max-width: 1280px.
- Use CSS Grid for page layout, Flexbox for components.

Typography:
- Font: Inter (variable, weights 400/500/600/700).
- Base size: 16px, line-height: 1.5.
- Modular type scale (ratio 1.25): 12, 14, 16, 20, 25, 31, 39, 49px.
- Headlines: letter-spacing -0.02em, line-height 1.15.
- Apply: -webkit-font-smoothing: antialiased; font-feature-settings: 'cv11'.
- Maximum 4 distinct text sizes per view.

Color:
- Use oklch() color space exclusively.
- Generate a 10-step primary palette + tinted neutral palette (chroma 0.005-0.01 tinted toward primary hue).
- Follow 60-30-10 distribution: 60% neutral, 30% secondary, 10% accent.
- Ensure WCAG AA contrast ratios minimum.
- Dark mode: base background oklch(0.15, 0.01, H), not pure black. Elevated surfaces are lighter.

Depth & Hierarchy:
- Layered box-shadows (ambient + key light) at 5 elevation levels.
- Three levels of visual hierarchy: primary, secondary, tertiary.
- Prefer white space and background contrast over borders for separation.
- Cards: shadow-sm default, shadow-md on hover.

Motion:
- All interactive elements have transitions (150ms for hovers, 250ms for transforms).
- Easing: cubic-bezier(0.16, 1, 0.3, 1) for enter, cubic-bezier(0.55, 0, 1, 0.45) for exit.
- Element entrance: fade + translateY(12px) with 50ms stagger.
- Respect prefers-reduced-motion.

Components:
- Buttons: minimum height 40px (44px touch targets on mobile), visible focus rings.
- Inputs: height 40px, subtle border, prominent focus state with ring.
- Border radius: consistent (6px for small elements, 8px for cards, 12px for modals).
- Icons: consistent 20px or 24px sizing, 1.5px or 2px stroke weight.

DO NOT:
- Use pure black (#000) or pure white (#fff) — always slightly tinted.
- Use more than 2 typefaces.
- Add borders between every element.
- Use random padding/margin values not on the 8px grid.
- Use hex colors.
- Put placeholder text like "Lorem ipsum" — use realistic content.
```
