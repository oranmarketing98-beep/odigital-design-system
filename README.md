# Odigital Design System

> **AI-Powered Full-Stack Agency**  
> Design tokens, CSS utilities, and brand guidelines for all Odigital digital assets.

---

## Structure

```
odigital-design-system/
├── tokens/
│   ├── colors.json        # Color tokens (Tokens Studio format)
│   ├── typography.json    # Font families, sizes, line-heights
│   ├── spacing.json       # Border radius, blur, spacing
│   └── animations.json    # Easing, durations, keyframe descriptions
├── css/
│   └── design-system.css  # Ready-to-use CSS variables + utility classes
├── brand/
│   └── brand-guidelines.md # Voice, tone, positioning, important brand notes
└── README.md
```

---

## Quick Start

### Option 1 — CSS Variables (HTML/CSS projects)
```html
<link rel="stylesheet" href="css/design-system.css">
```

Then use anywhere:
```css
.my-card {
  background: var(--neon-10);
  border-radius: var(--radius-xl);
  color: var(--color-cream);
}
```

### Option 2 — Tokens Studio (Figma)
Import `tokens/*.json` files into Figma via the [Tokens Studio plugin](https://tokens.studio/).

### Option 3 — Tailwind config
```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        bg:    '#010828',
        neon:  '#6FFF00',
        cream: '#EFF4FF',
      },
      fontFamily: {
        grotesk:  ['Anton', 'sans-serif'],
        script:   ['Condiment', 'cursive'],
      },
      borderRadius: {
        card: '24px',
      }
    }
  }
}
```

---

## Brand Colors

| Token | HEX | Usage |
|---|---|---|
| `--color-bg` | `#010828` | Background (Deep Navy) |
| `--color-neon` | `#6FFF00` | Primary accent — CTA, glow, highlights |
| `--color-cream` | `#EFF4FF` | Primary text |
| `--cream-70` | `#EFF4FFB3` | Secondary text |
| `--cream-50` | `#EFF4FF80` | Placeholder / disabled |

## Typography

| Variable | Font | Usage |
|---|---|---|
| `--font-display` | Anton | All headings — UPPERCASE |
| `--font-script` | Condiment | Logo, decorative accents |
| `--font-mono` | system-monospace | Code, tech labels |

## Key Classes

| Class | Effect |
|---|---|
| `.liquid-glass` | Glass card with shimmer border |
| `.card-hover` | Lift + neon glow on hover |
| `.btn-neon` | Neon green button with shimmer |
| `.btn-outline` | Ghost button with neon hover |
| `.neon-text-glow` | Pulsing neon text shadow |
| `.animate-fade-up` | Scroll-reveal from bottom |
| `.animate-scale-in` | Scroll-reveal scale |

---

## Google Fonts

```html
<link href="https://fonts.googleapis.com/css2?family=Anton&family=Condiment&display=swap" rel="stylesheet">
```

---

## Brand Voice (Quick Reference)

- **Direct** — no filler words, no empty promises
- **Authoritative** — speaks from expertise
- **Realistic** — real timelines, clear contracts
- **Partnership-oriented** — we build with the client, not for them
- **Result-first** — lead with outcomes, not features

Services: **Vibe Coding · Claude Code · CRM & OPS**

---

*Odigital © 2026 — oranmarketing98@gmail.com*
