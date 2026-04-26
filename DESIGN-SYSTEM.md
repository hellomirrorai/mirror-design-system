# MIRROR Design System — Canonical Specification
**v1.0 · April 2026 · oscar@mirror.onl**

> **For Claude Design:** This is the complete, canonical reference for all MIRROR visual design decisions. When in doubt, this file takes precedence. See `tokens/` for machine-readable token values.

---

## Brand in 3 Words: **Warm · Precise · Editorial**

MIRROR is an AI-native operating system for architecture studios. The design language is **warm modernism** — think *Linear × Notion × an Italian architecture studio in Apulia at golden hour*.

Every design must feel:
- **Editorial** — generous whitespace, confident typography, purposeful layout
- **Warm** — sand backgrounds, warm shadows, teal/plum palette, never cold or sterile
- **Precise** — consistent radii, tight spacing grid, predictable component patterns

Never:
- Tech-bro neon, laser grids, "AI" purple gradients, sci-fi aesthetics
- Generic SaaS (modal blue, Helvetica, rounded-everything, white backgrounds)
- Aggressive or over-designed (maximalism, motion overload, loud colors)

---

## 1. Color System

### Active Palette (Light Mode + Petrol Teal) — USE THIS

| Token | Value | Role |
|-------|-------|------|
| `--bg` | `#e8dfd2` | Warm sand — primary background. Never flat — always apply gradient. |
| `--s1` | `rgba(255,255,255,0.72)` | Surface 1 — primary glass card |
| `--s2` | `rgba(255,255,255,0.42)` | Surface 2 — nested surfaces |
| `--s3` | `rgba(255,255,255,0.22)` | Surface 3 — selected states |
| `--border` | `rgba(0,0,0,0.08)` | Default border |
| `--text` | `#1a1510` | Primary text — warm near-black |
| `--muted` | `#6e655a` | Secondary text — warm taupe |
| `--dim` | `rgba(0,0,0,0.42)` | Tertiary text — use sparingly |
| `--accent` | `#2D6E78` | **Petrol teal — primary brand accent** |
| `--accent-dark` | `#1F5560` | Teal hover/active |
| `--accent-bg` | `rgba(45,110,120,0.10)` | Teal tinted surface |
| `--purple` | `#7B5FCC` | Soft plum — secondary accent (AI, premium) |
| `--purple-bg` | `rgba(123,95,204,0.09)` | Plum tinted surface |
| `--success` | `#2e7a50` | Forest green |
| `--warning` | `#8a6210` | Bronze |
| `--error` | `#b02e2e` | Wine red |
| `--glass` | `rgba(255,255,255,0.72)` | Glass card fill |
| `--glass-border` | `rgba(255,255,255,0.90)` | Glass card edge |

**Why petrol teal:** warm sand `#e8dfd2` sits at hue ~32°. Its complement is at ~212° (teal/blue). Petrol teal `#2D6E78` is the architectural version — evokes oxidized bronze, copper patina, Mediterranean sea against terracotta.

### Signature Background Gradient

**Always apply this to the background — never flat `#e8dfd2`:**

```css
background:
  radial-gradient(ellipse 1400px 900px at 10% 14%, rgba(45,110,120,0.10) 0%, transparent 52%),
  radial-gradient(ellipse 1000px 800px at 90% 80%, rgba(123,95,204,0.10) 0%, transparent 52%),
  #e8dfd2;
```

Teal light from upper-left, plum from lower-right. Creates the signature MIRROR atmospheric warmth.

---

## 2. Typography

### Font Stack

```
Sans (UI):    'Nudica', system-ui, -apple-system, sans-serif
Serif (hero): 'Instrument Serif', Georgia, serif
Mono:         'Consolas', 'Monaco', monospace
```

Nudica is the MIRROR brand font. **Free fallback: Inter with `letter-spacing: -0.02em` on headings.**  
Instrument Serif: Google Fonts (free) — `family=Instrument+Serif:ital@0;1`

### Type Scale

| Name | Size | Use |
|------|------|-----|
| xs | 11px | Labels (always uppercase + letter-spacing) |
| sm | 12px | Timestamps, metadata, helper text |
| base | 14px | Body default |
| md | 16px | Emphasized body |
| lg | 18px | Small headings |
| xl | 20px | h2 section headings |
| 2xl | 24px | Subsections |
| 3xl | 28px | Page subheaders |
| 4xl | 32px | h1 page headings |
| hero | 40–56px | Serif editorial display — sparingly |

### Rules

- **Sans headings**: weight 600, `letter-spacing: -0.02em`, `line-height: 1.15`
- **Serif/editorial**: weight 400, italic optional, `letter-spacing: 0` or `-0.01em`
- **Body**: weight 400, `letter-spacing: 0.01em`, `line-height: 1.5`
- **Labels**: 11px, uppercase, `letter-spacing: 0.10–0.12em`, color = accent or textMuted

### Signature Mixed-Font Headline

MIRROR's most distinctive typographic move — mix sans bold + serif italic in one headline:

```
Architecture studios are      ← Nudica, weight 600, text color
drowning in disconnected tools  ← Instrument Serif, italic, textMuted color
```

Line 1: declarative statement (sans bold).  
Line 2: emotional/qualitative layer (serif italic, slightly muted).  
**Use only on hero sections and slide titles. Never in dense UI.**

---

## 3. Spacing

Base unit: **8px**. All spacing snaps to this grid.

| Token | Value | Common use |
|-------|-------|-----------|
| sp-1 | 4px | Icon-to-text gap |
| sp-2 | 8px | Tight padding, label margins |
| sp-3 | 12px | Button padding-y |
| sp-4 | 16px | Card padding (small), form gaps |
| sp-6 | 24px | Card padding (standard) |
| sp-7 | 28px | Glass card padding-x |
| sp-8 | 32px | Page top padding |
| sp-10 | 40px | Page horizontal padding |
| sp-12 | 48px | Section spacing |
| sp-16 | 64px | Hero/slide padding |
| sp-24 | 96px | Page bottom padding |

**Page layout:** `padding: 32px 40px 96px`, `max-width: 1300px`, centered.

---

## 4. Border Radius

| Token | Value | Use |
|-------|-------|-----|
| r-sm | 4px | Chips, code badges |
| r-md | 8px | **Buttons, inputs** |
| r-lg | 12px | Standard cards, nested |
| r-xl | 16px | Elevated cards, modals |
| **r-2xl** | **20px** | **Glass cards — signature MIRROR radius** |
| r-full | 9999px | Avatars, icon buttons |

**Rule: glass cards are always r-2xl (20px). Buttons are always r-md (8px). Never make buttons pill-shaped.**

---

## 5. Shadows

**Critical: all MIRROR shadows use a warm brown undertone `rgba(150,120,80,...)` — never pure black.**

| Token | Value | Use |
|-------|-------|-----|
| shadow-sm | `0 1px 4px rgba(150,120,80,0.10)` | Resting inputs, subtle depth |
| **shadow-md** | `0 4px 28px rgba(150,120,80,0.10), 0 1px 4px rgba(150,120,80,0.06)` | **Cards — primary shadow** |
| shadow-lg | `0 12px 40px rgba(0,0,0,0.14), 0 4px 8px rgba(0,0,0,0.06)` | Modals, popovers |
| shadow-xl | `0 24px 60px rgba(0,0,0,0.18), 0 8px 16px rgba(0,0,0,0.08)` | Overlays, drawers |
| focus ring | `0 0 0 2px #2D6E78` (2px offset) | Interactive focus state |

---

## 6. The Glass Card

**The hero component.** Every primary surface is a glass card.

```css
.mir-glass {
  background: rgba(255,255,255,0.72);
  border: 1px solid rgba(255,255,255,0.90);
  border-radius: 20px;
  backdrop-filter: blur(22px);
  -webkit-backdrop-filter: blur(22px);
  box-shadow: 0 4px 28px rgba(150,120,80,0.10), 0 1px 4px rgba(150,120,80,0.06);
  padding: 24px 28px;
}
```

Variants: `default` · `elevated` · `flat` (nested, r-lg) · `accent` (teal tint) · `purple` (plum tint).  
See `components/glass-card.md` for full variant specs.

---

## 7. Buttons

- **Border radius: always 8px** (r-md). Never pill-shaped.
- **Font weight: always 600**.
- **Primary**: solid petrol teal `#2D6E78`, white text.
- **Secondary**: transparent + border, dark text.
- **Ghost**: transparent, no border, muted text.
- **Danger**: tinted red surface + red text.

Sizes: `sm` 28px · `md` 36px (default) · `lg` 44px · `xl` 52px.

---

## 8. Motion

**Restrained and purposeful. No bouncy springs, no flashy effects.**

| Token | Value | Use |
|-------|-------|-----|
| fast | 110ms | Button hover, micro-states |
| mid | 200ms | Panel fades, color shifts |
| slow | 460ms | Page entrance, hero reveals |

Standard easing: `cubic-bezier(0.25, 0, 0.1, 1)`  
Entrance easing: `cubic-bezier(0.22, 1, 0.36, 1)` (ease-out, decisive)

**`mir-anim-up`**: 460ms ease-out, from `opacity:0 + translateY(16px)` to identity. Main page entrance animation.

---

## 9. Iconography

- **Style**: line icons only, 1.5px stroke, rounded caps (Lucide / Phosphor / Tabler compatible)
- **Sizes**: 16px (compact UI), 20px (default), 24px (emphasized), 32px+ (empty states)
- **Color**: inherits text color. Active state: `--accent` (petrol teal).
- **Avoid**: filled icons, heavy stroke, brand-colored icons, emoji in UI.

---

## 10. Layout

```
┌───────────────────────────────────────────────────┐
│  TopBar (48px, glass, full width)                 │
├────┬──────────────────────────────────────────────┤
│    │                                              │
│ S  │   Main content                               │
│ I  │   max-width: 1300px                          │
│ D  │   padding: 32px 40px 96px                   │
│ E  │                                              │
│ B  │                                              │
│ A  │                           [Brain Panel →]   │
│ R  │                                              │
│56px│                                              │
└────┴──────────────────────────────────────────────┘
```

---

## 11. Voice & Copy

- **Headlines**: confident, declarative. "MIRROR is the operating system for architecture studios." Not "Revolutionize your workflow."
- **Body**: precise, warm, second-person ("your studio", "you"). Avoid "we" except in About.
- **Labels**: short imperatives ("Add task"). Never full sentences.
- **Empty states**: encouraging. "No projects yet — start your first one."
- **Errors**: plain language, action-oriented. "Couldn't save — check your connection and retry."

---

## 12. Absolute Don'ts

- ❌ No pure white (#fff) backgrounds — use `#e8dfd2` sand
- ❌ No pure black (#000) — use `#1a1510` warm near-black
- ❌ No flat backgrounds — always apply the atmospheric gradient
- ❌ No cold shadows — warm brown undertone only
- ❌ No amber/orange accents — legacy color, replaced by petrol teal
- ❌ No tech-blue (#007AFF) — brand is teal/plum, not corporate blue
- ❌ No gradient text
- ❌ No filled icons
- ❌ No Helvetica/Arial — use Nudica or Inter
- ❌ No rounded-everything — buttons 8px, cards 20px, avatars full circle only
- ❌ No cluttered layouts — generous whitespace is part of the brand

---

## 13. Claude Design Quick-Prompt Template

```
Design a [asset type] for MIRROR, an AI-native platform for architecture studios.

Active design system:
• Background: #e8dfd2 sand — never flat. Apply radial gradients: petrol teal rgba(45,110,120,0.10) upper-left, plum rgba(123,95,204,0.10) lower-right.
• Accent: #2D6E78 petrol teal (primary). #7B5FCC soft plum (secondary).
• Text: #1a1510 (primary), #6e655a (muted).
• Cards: rgba(255,255,255,0.72) glass surface, 1px rgba(255,255,255,0.90) border, 20px radius, blur(22px), warm shadow rgba(150,120,80,0.10).
• Buttons: 8px radius, weight 600. Primary = solid #2D6E78 white text.
• Fonts: Nudica (UI, headings weight 600 letter-spacing -0.02em), Instrument Serif (editorial/hero).
• Mix-font headline: sans bold line 1 + serif italic line 2 for hero moments.
• Motion: 460ms ease-out entrance (translateY 16px → 0, opacity 0 → 1).

Mood: warm modernism, Mediterranean light, architectural depth, editorial precision.
Avoid: orange/amber accents, cold blue, pure white bg, pure black shadows, tech-bro aesthetics.
```

---

_MIRROR Design System v1.0 · April 2026 · oscar@mirror.onl_
