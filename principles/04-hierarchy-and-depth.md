# Visual Hierarchy & Depth

If a user can't tell what's most important in 2 seconds, the hierarchy has failed.

## Establishing Hierarchy

There are exactly **6 tools** for creating hierarchy. Use them deliberately:

1. **Size** — larger = more important
2. **Weight** — bolder = more important  
3. **Color** — high contrast = more important, muted = secondary
4. **Spacing** — more surrounding space = more prominence
5. **Position** — top-left (LTR) gets seen first
6. **Depth** — elevated elements (shadows) draw attention

### The Rule of Three
Every screen should have exactly **3 levels of visual emphasis**:
- **Primary**: The one thing you want people to see first (headline, CTA, key metric)
- **Secondary**: Supporting information (descriptions, secondary actions)
- **Tertiary**: Metadata, fine print, navigational chrome

## Depth & Elevation

### Shadow System
Don't use random `box-shadow` values. Use a consistent elevation scale:

```css
:root {
  --shadow-xs: 0 1px 2px oklch(0 0 0 / 0.05);
  --shadow-sm: 0 1px 3px oklch(0 0 0 / 0.1), 
               0 1px 2px oklch(0 0 0 / 0.06);
  --shadow-md: 0 4px 6px oklch(0 0 0 / 0.07), 
               0 2px 4px oklch(0 0 0 / 0.06);
  --shadow-lg: 0 10px 15px oklch(0 0 0 / 0.1), 
               0 4px 6px oklch(0 0 0 / 0.05);
  --shadow-xl: 0 20px 25px oklch(0 0 0 / 0.1), 
               0 8px 10px oklch(0 0 0 / 0.04);
  --shadow-2xl: 0 25px 50px oklch(0 0 0 / 0.25);
}
```

### Why Two-Layer Shadows
Professional shadows use **two layers**: a soft ambient shadow (large blur, low opacity) plus a tight key shadow (small blur, slightly higher opacity). This mimics real-world lighting.

### Elevation Mapping
```
Level 0: Page background — no shadow
Level 1: Cards, sections — shadow-sm
Level 2: Dropdowns, popovers — shadow-md  
Level 3: Modals, dialogs — shadow-lg
Level 4: Toast notifications — shadow-xl
```

## Borders vs Shadows vs Space

Three ways to separate elements. Ranked by sophistication:

1. **Space** (most elegant) — just add more gap between groups
2. **Background contrast** — alternate surface colors (white card on gray bg)
3. **Shadows** — subtle elevation implies separation
4. **Borders** (least elegant) — use sparingly, 1px, low-contrast color

> "Vibe-coded UIs use borders everywhere. Designed UIs use borders almost nowhere."
> — Adapted from *Refactoring UI*

## Prompt Fragment
> "Create three levels of visual hierarchy: primary (large, bold, high-contrast), secondary (medium, regular weight, medium contrast), tertiary (small, muted color, light weight). Use a layered box-shadow system with ambient + key shadow layers. Separate elements with white space and background contrast rather than borders. Cards should use `shadow-sm` by default, `shadow-md` on hover. Limit visible borders to dividers between list items."
