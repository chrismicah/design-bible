# Anti-Patterns: What Makes Something Look "Vibe Coded"

Learn to spot these. Then never do them.

---

## The Telltale Signs

### 1. Random Spacing
**Vibe coded**: padding-top: 23px, margin-bottom: 17px, gap: 11px
**Designed**: padding: 24px, margin-bottom: 16px, gap: 8px

Everything off-grid looks immediately wrong, even if viewers can't articulate why. The human eye detects irregular rhythms subconsciously.

### 2. Inconsistent Border Radius
**Vibe coded**: Some buttons 4px, some cards 8px, some inputs 12px, a modal 16px
**Designed**: Small elements 6px, medium elements 8px, large containers 12px — consistently

**Rule**: Nested elements should have decreasing border-radius. If a card is 12px and a button inside it is also 12px, the button's curves won't be concentric with the card's. The inner element should be `outer-radius - padding`.

### 3. Too Many Colors
**Vibe coded**: 8+ distinct colors, different blues, random grays
**Designed**: 1 primary color, 1 neutral scale (tinted), semantic colors (success/warning/error). That's it.

### 4. Typography Soup
**Vibe coded**: 3 fonts, 12 different sizes, mix of bold and regular without logic
**Designed**: 1-2 fonts, 4-5 sizes from a scale, weight used to create hierarchy

### 5. Borders Everywhere
**Vibe coded**: Every card, every section, every input, every table cell has a 1px border
**Designed**: Separation through spacing, background color contrast, and strategic shadow. Borders only where truly necessary.

### 6. Default Shadows
**Vibe coded**: `box-shadow: 0 2px 4px rgba(0,0,0,0.1)` copy-pasted everywhere
**Designed**: Layered shadows (ambient + key), different elevations for different contexts, shadows that match the color temperature of the page

### 7. Stock Photo Hero
**Vibe coded**: Generic stock photo of people pointing at a whiteboard
**Designed**: Abstract gradients, product screenshots, custom illustrations, or no image at all (let typography be the hero)

### 8. "Make It Pop" Syndrome
**Vibe coded**: Multiple elements competing for attention — large buttons, bright colors, animations all at once
**Designed**: One primary focal point per screen. Everything else recedes.

### 9. Lorem Ipsum Residue
**Vibe coded**: Placeholder text visible, or real text that's clearly written by an AI trying to sound professional ("Leveraging synergies...")
**Designed**: Real, concise copy. If it's a demo, use realistic sample data.

### 10. Inconsistent Icon Styles
**Vibe coded**: Mix of outlined and filled icons, different stroke weights, different sizes, some from Font Awesome, some from Material, some custom
**Designed**: One icon library, one style (outlined OR filled, not mixed), consistent size (20px or 24px), consistent stroke weight

---

## The Quick Audit

Before shipping, check these 10 things:

- [ ] **Spacing**: Is every value a multiple of 4 or 8?
- [ ] **Type scale**: Are you using ≤5 distinct font sizes?
- [ ] **Colors**: Can you count your palette on one hand (excluding grays)?
- [ ] **Alignment**: Does everything align to a vertical grid?
- [ ] **Borders**: Can you remove any borders and still understand the layout?
- [ ] **Shadows**: Are you using a consistent elevation system?
- [ ] **Touch targets**: Are all interactive elements ≥44px?
- [ ] **Contrast**: Do text colors meet WCAG AA?
- [ ] **Icons**: One library, one style, one size per context?
- [ ] **Consistency**: Does the same element look the same everywhere?

---

## Side-by-Side: Vibe Coded vs Designed

### Button
```css
/* ❌ Vibe coded */
.btn {
  background: #4a90d9;
  color: white;
  padding: 10px 20px;
  border-radius: 5px;
  font-size: 15px;
}

/* ✅ Designed */
.btn {
  background: oklch(0.58 0.18 250);
  color: oklch(0.99 0.005 250);
  padding: 10px 20px;      /* 8px grid: close enough (or 8px 16px for compact) */
  border-radius: 8px;
  font-size: 0.875rem;     /* 14px from type scale */
  font-weight: 500;
  line-height: 1;
  height: 40px;             /* Explicit height for consistency */
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: background 150ms cubic-bezier(0.16, 1, 0.3, 1);
  /* Layered shadow */
  box-shadow: 
    0 1px 2px oklch(0 0 0 / 0.1),
    0 1px 1px oklch(0 0 0 / 0.06);
}

.btn:hover {
  background: oklch(0.50 0.16 250);  /* One step darker */
}

.btn:focus-visible {
  outline: 2px solid oklch(0.58 0.18 250);
  outline-offset: 2px;
}
```

### Card
```css
/* ❌ Vibe coded */
.card {
  border: 1px solid #ddd;
  padding: 15px;
  border-radius: 10px;
  margin: 10px;
}

/* ✅ Designed */
.card {
  background: oklch(0.995 0.005 250);
  padding: 24px;
  border-radius: 12px;
  box-shadow: 
    0 1px 3px oklch(0 0 0 / 0.08),
    0 1px 2px oklch(0 0 0 / 0.04);
  transition: 
    box-shadow 250ms cubic-bezier(0.16, 1, 0.3, 1),
    transform 250ms cubic-bezier(0.16, 1, 0.3, 1);
}

.card:hover {
  box-shadow: 
    0 4px 6px oklch(0 0 0 / 0.07),
    0 2px 4px oklch(0 0 0 / 0.04);
  transform: translateY(-2px);
}
```
