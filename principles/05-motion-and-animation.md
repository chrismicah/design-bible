# Motion & Animation

Motion is the difference between a UI that feels alive and one that feels like a PowerPoint from 2003.

## Timing & Easing

### Duration Scale
```css
:root {
  --duration-instant:  75ms;   /* Micro-interactions (opacity, color) */
  --duration-fast:     150ms;  /* Button states, toggles */
  --duration-normal:   250ms;  /* Most transitions */
  --duration-slow:     350ms;  /* Complex transforms, layout shifts */
  --duration-slower:   500ms;  /* Page transitions, large reveals */
}
```

### Easing Functions
```css
:root {
  /* For elements entering the screen */
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
  
  /* For elements leaving the screen */
  --ease-in: cubic-bezier(0.55, 0, 1, 0.45);
  
  /* For elements moving between positions */
  --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);

  /* Spring-like feel for interactive elements */
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
}
```

### Key Rule: **Exit faster than you enter.**
- Element appearing → `ease-out`, 250ms
- Element disappearing → `ease-in`, 150ms
- The user cares about what's arriving, not what's leaving

## What to Animate (and What Not To)

### Always Animate
- **State transitions**: hover, focus, active, disabled
- **Appearance**: fade in + slight translate (8-12px)
- **Layout changes**: height, position (use `auto` with CSS `interpolate-size`)
- **Loading states**: skeleton shimmer, progress indicators

### Never Animate
- **Color shifts on scroll** (nauseating)
- **Parallax on everything** (2015 called)
- **Bounce/elastic on critical UI** (playful ≠ professional)
- **Anything over 500ms** for standard UI transitions

## Micro-Interactions

These tiny details signal craft:

```css
/* Button hover — subtle lift */
.btn:hover {
  transform: translateY(-1px);
  box-shadow: var(--shadow-md);
  transition: all var(--duration-fast) var(--ease-out);
}

/* Card hover — slight scale */
.card:hover {
  transform: scale(1.02);
  box-shadow: var(--shadow-lg);
  transition: all var(--duration-normal) var(--ease-out);
}

/* Focus ring — animated appearance */
:focus-visible {
  outline: 2px solid var(--color-primary-500);
  outline-offset: 2px;
  transition: outline-offset var(--duration-fast) var(--ease-out);
}
```

## Staggered Animations

When multiple elements appear, **stagger** them:

```css
.item {
  opacity: 0;
  transform: translateY(12px);
  animation: fadeInUp var(--duration-normal) var(--ease-out) forwards;
}

.item:nth-child(1) { animation-delay: 0ms; }
.item:nth-child(2) { animation-delay: 50ms; }
.item:nth-child(3) { animation-delay: 100ms; }
.item:nth-child(4) { animation-delay: 150ms; }

@keyframes fadeInUp {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

**Cap stagger at 5-6 items** — beyond that, just show them all.

## Prompt Fragment
> "Add subtle motion to all interactive elements. Hover states: translateY(-1px) + shadow elevation increase over 150ms ease-out. Element entrance: fade in + translateY(12px → 0) over 250ms with staggered 50ms delays. Use `cubic-bezier(0.16, 1, 0.3, 1)` for enter, `cubic-bezier(0.55, 0, 1, 0.45)` for exit. Respect `prefers-reduced-motion`. No animation should exceed 500ms."
