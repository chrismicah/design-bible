# Component-Specific Prompts

Copy-paste these when asking your coding agent to build specific UI elements.

---

## Dashboard

```
Build a dashboard with these design specifications:

Layout: 
- Sidebar navigation (width: 256px, collapsible to 64px icon-only)
- Main content area with 24px padding
- Top bar with breadcrumbs + user avatar + search

Metric Cards:
- Grid of 3-4 KPI cards at the top
- Each card: icon (24px, muted color) + label (14px, 500 weight, muted) + value (32px, 700 weight) + trend indicator (green/red pill with arrow + percentage)
- Card background: elevated surface color, shadow-sm, 8px border-radius
- Hover: shadow-md + subtle translateY(-2px)

Charts:
- Use Recharts (React) or Chart.js with custom theme matching the color palette
- Chart backgrounds transparent, grid lines at 0.5 opacity
- Rounded line caps, 2px stroke weight for line charts
- Bar charts: 8px border-radius on bars
- Labels: 12px, muted color, tabular-nums font-variant

Data Tables:
- Alternating row backgrounds (surface/background)
- No vertical borders, horizontal dividers only at 0.5 opacity
- Sortable columns with subtle chevron indicators
- Row hover: slightly elevated background
- Sticky header with blur backdrop
- Pagination: minimal style, current page highlighted with primary color
```

## Landing Page / Hero

```
Build a landing page hero section:

Layout:
- Full viewport height (100dvh), centered content
- Split layout: copy left (60%), visual right (40%) on desktop
- Stack vertically on mobile with copy on top

Typography:
- Headline: 49-61px display size, font-weight 700, letter-spacing -0.03em, line-height 1.1
- Subheading: 20px, font-weight 400, muted color (60% contrast), max-width 50ch, line-height 1.6
- 24px gap between headline and subheading

CTAs:
- Primary: filled button, primary-500 background, white text, 48px height, 24px horizontal padding, 8px border-radius, shadow-sm
- Secondary: ghost/outline button, same dimensions, 1px border primary-300, primary-600 text
- 12px gap between buttons
- Buttons hover: primary darkens by one step, secondary fills with primary-50 background

Background:
- Subtle gradient or grain texture overlay (opacity 0.03-0.05)
- Optional: soft radial gradient glow behind the visual element using primary color at low opacity

Entrance Animation:
- Headline: fade in + translateY(20px), 400ms, ease-out
- Subheading: same, 100ms delay
- CTAs: same, 200ms delay
- Visual: fade in + scale(0.95 → 1), 500ms, 100ms delay
```

## Forms

```
Build a form with professional design:

Input Fields:
- Height: 40px (44px on mobile)
- Background: surface color (slightly lighter than page)
- Border: 1px, neutral-200, border-radius 8px
- Padding: 12px horizontal
- Font: same as body, 16px (prevents iOS zoom)
- Placeholder: neutral-400, italic

Focus State:
- Border: primary-400
- Ring: 3px primary-100 (or primary-500 at 20% opacity)
- Smooth transition: 150ms ease-out
- Label animates above field (floating label) or is always visible above

Validation:
- Error: red-500 border + red-50 background + error icon inline + error message below (14px, red-600)
- Success: green-500 border + checkmark icon
- Messages animate in: fade + translateY(-4px)

Layout:
- Label above input, 6px gap
- Between fields: 20-24px gap
- Group related fields (name + email) with 16px internal gap, 32px between groups
- Submit button: full width on mobile, auto width on desktop, aligned right
```

## Navigation

```
Build a navigation bar:

Desktop:
- Height: 64px, sticky top, blur backdrop (backdrop-filter: blur(12px) saturate(180%))
- Background: page background at 80% opacity
- Logo: left, 32px height
- Nav links: center or right, 14px, font-weight 500, horizontal gap 32px
- Active link: primary-600 color + 2px bottom indicator
- Hover: primary-500 color, transition 150ms
- CTA button: right-most, primary filled style, slightly smaller than hero CTA

Mobile:
- Height: 56px
- Hamburger icon: right, 24px, animated to X on open
- Menu: full-screen overlay or slide-in panel from right
- Menu items: 20px font, 56px row height, centered
- Backdrop: dark overlay at 50% opacity with blur

Scroll Behavior:
- Add subtle bottom border (1px neutral-100) on scroll
- Optional: shrink height to 56px on scroll with smooth transition
```

## Cards

```
Build content cards:

Structure:
- Image/media on top (aspect-ratio: 16/9 or 3/2), object-fit: cover
- Padding: 24px body
- Title: 20px, weight 600, 1 or 2 lines max (line-clamp)
- Description: 14px, muted color, 2-3 lines max (line-clamp)
- Metadata row: 12px, muted, flex with gap-8 (date, read time, category tag)
- Border-radius: 12px, overflow hidden (clips the image)

States:
- Default: shadow-sm, neutral border at 50% opacity
- Hover: shadow-md, translateY(-4px), transition 250ms ease-out
- Image on hover: subtle scale(1.03), transition 400ms ease-out, overflow hidden clips it

Grid:
- CSS Grid, auto-fill, minmax(320px, 1fr)
- Gap: 24px
- Responsive: 3 columns → 2 → 1
```
