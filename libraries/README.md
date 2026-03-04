# Design Libraries & Tooling Stack

The right libraries eliminate 80% of design decisions. The wrong ones create the vibe-coded look.

## Tier 1: The Professional Stack

### shadcn/ui + Tailwind CSS + Radix Primitives
**This is the stack.** If you're building with React/Next.js, this is non-negotiable.

- **shadcn/ui**: Not a component library — it's a component *system*. You own the code. Fully customizable. Beautiful defaults. AI-ready (LLMs can read and modify the components).
- **Tailwind CSS**: Utility-first CSS with a built-in design system (spacing scale, color palette, type scale). Prevents random values.
- **Radix Primitives**: Unstyled, accessible component primitives (Dialog, Dropdown, Tooltip, etc.). Handles all the ARIA, keyboard nav, and focus management.

```bash
# Setup
npx create-next-app@latest my-app
npx shadcn@latest init
# Then add components as needed:
npx shadcn@latest add button card dialog input
```

**Why this wins**: shadcn/ui components are built on Radix primitives, styled with Tailwind, and designed to be modified. You get accessibility + beauty + customizability.

### Configuration Tips
```js
// tailwind.config.js — extend, don't override
module.exports = {
  theme: {
    extend: {
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        mono: ['JetBrains Mono', 'monospace'],
      },
      borderRadius: {
        DEFAULT: '8px',
      },
      // Use your oklch palette here
    }
  }
}
```

---

## Tier 2: Specialized Libraries

### Data Visualization
| Library | Best For | Notes |
|---------|----------|-------|
| **Recharts** | React dashboards | Declarative, composable, good defaults |
| **Tremor** | Dashboard components | Built on shadcn/ui aesthetic, React only |
| **D3.js** | Custom/complex viz | Low-level, maximum control |
| **Observable Plot** | Quick statistical charts | D3 team's high-level API |
| **Nivo** | Themed chart collections | Good presets, React |

### Animation
| Library | Best For | Notes |
|---------|----------|-------|
| **Framer Motion** | React animation | Most ergonomic API, layout animations |
| **GSAP** | Complex timelines | Industry standard, framework agnostic |
| **Motion One** | Lightweight web animations | Small bundle, Web Animations API |
| **CSS only** | Simple transitions | Always prefer CSS when possible |

### Icons
| Library | Style | Notes |
|---------|-------|-------|
| **Lucide** | Outlined, 24px, 2px stroke | shadcn/ui default, consistent |
| **Heroicons** | Outlined + Solid variants | By Tailwind team |
| **Phosphor** | 6 weight variants | Most flexible |
| **Radix Icons** | 15px, minimal | Good for dense UI |

**Rule**: Pick ONE icon library. Mixing icon styles is an instant vibe-code tell.

### Fonts
| Service | Notes |
|---------|-------|
| **Fontsource** | Self-hosted, npm packages, variable fonts |
| **Google Fonts** | CDN, easy but slower |
| **@next/font** | Auto-optimized for Next.js |

```bash
# Fontsource (recommended)
npm install @fontsource-variable/inter
npm install @fontsource-variable/jetbrains-mono
```

---

## Tier 3: Full Design Systems (when you need more)

| System | Framework | Notes |
|--------|-----------|-------|
| **Mantine** | React | Feature-rich, good defaults, lots of hooks |
| **Chakra UI** | React | Accessible, themeable, solid community |
| **Ant Design** | React | Enterprise-grade, data-heavy UIs |
| **Material UI** | React | Google's design system, very complete |
| **Vuetify** | Vue | Material Design for Vue |
| **Skeleton** | Svelte | Tailwind-based, Svelte-native |

**Warning**: Full design systems give you *their* look. If you want to look like Google, use MUI. If you want to look like *you*, use shadcn/ui.

---

## Libraries to Avoid

| Library | Why |
|---------|-----|
| **Bootstrap** | Instantly recognizable "Bootstrap look." Every vibe-coded site uses it. |
| **Bulma** | Same problem, less popular |
| **Semantic UI** | Unmaintained, dated aesthetic |
| **jQuery UI** | It's 2024+ |

---

## The Decision Tree

```
Are you using React/Next.js?
├── Yes → shadcn/ui + Tailwind + Radix
│         Need charts? → Tremor or Recharts
│         Need animation? → Framer Motion
│         Need icons? → Lucide
│
├── Vue? → Tailwind + Headless UI + custom components
│          Or Vuetify if you want Material Design
│
├── Svelte? → Tailwind + Skeleton UI
│
└── Vanilla/Other? → Tailwind + Web Components
                     Or just write good CSS with custom properties
```
