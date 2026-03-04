# Responsive Design

Responsive isn't just "it doesn't break on mobile." It's "it feels *native* on every screen."

## Breakpoint System

```css
/* Mobile-first breakpoints */
--bp-sm: 640px;   /* Large phones, landscape */
--bp-md: 768px;   /* Tablets */
--bp-lg: 1024px;  /* Small laptops */
--bp-xl: 1280px;  /* Desktops */
--bp-2xl: 1536px; /* Large screens */
```

### Mobile-First Methodology
Write styles for mobile as the default. Add complexity via `min-width` media queries.

```css
/* Base: mobile */
.grid { display: grid; grid-template-columns: 1fr; gap: 16px; }

/* Tablet+ */
@media (min-width: 768px) {
  .grid { grid-template-columns: repeat(2, 1fr); gap: 24px; }
}

/* Desktop+ */
@media (min-width: 1024px) {
  .grid { grid-template-columns: repeat(3, 1fr); gap: 32px; }
}
```

## Container Queries (Modern CSS)

Don't just respond to viewport — respond to the **container**:

```css
.card-container {
  container-type: inline-size;
}

@container (min-width: 400px) {
  .card { flex-direction: row; }
}

@container (min-width: 600px) {
  .card { grid-template-columns: 200px 1fr; }
}
```

## Touch Targets

- **Minimum**: 44×44px for all interactive elements (Apple HIG)
- **Comfortable**: 48×48px
- **Spacing between targets**: minimum 8px gap (prevents mis-taps)

## Typography Scaling

```css
/* Fluid typography using clamp() */
h1 { font-size: clamp(2rem, 5vw + 1rem, 3.8rem); }
h2 { font-size: clamp(1.5rem, 3vw + 0.75rem, 2.5rem); }
body { font-size: clamp(1rem, 0.5vw + 0.875rem, 1.125rem); }
```

## Mobile-Specific Patterns

- **Bottom navigation** for primary actions (thumb zone)
- **Pull-to-refresh** for content feeds
- **Swipe actions** on list items
- **Full-width buttons** on mobile forms
- **Sticky CTA bar** at bottom of long pages
- **Sheet/drawer** instead of dropdowns for selection

## Prompt Fragment
> "Use mobile-first responsive design. Breakpoints at 640px, 768px, 1024px, 1280px. All touch targets minimum 44px. Use clamp() for fluid typography. Container queries for component-level responsiveness. Bottom navigation on mobile, sidebar on desktop. Full-width form inputs and CTAs on mobile."
