# Glass Card

> The hero component of the MIRROR design system. Every primary surface — dashboard widgets, modal bodies, slide cards, info panels — is a glass card.

---

## Visual Identity

The glass card is what makes MIRROR look and feel like MIRROR. Three things define it:
1. **Translucent white surface** — lets the atmospheric background gradient breathe through
2. **20px border radius** — the signature MIRROR radius, never less for primary cards
3. **Warm shadow** — `rgba(150,120,80,...)` undertone, never cold black

```
┌────────────────────────────────────────────────────┐
│                                                    │  ← 1px border rgba(255,255,255,0.90)
│  LABEL                          11px / uppercase   │
│                                                    │
│  Content area                                      │  ← backdrop-filter: blur(22px)
│                                                    │     background: rgba(255,255,255,0.72)
│                                                    │
└────────────────────────────────────────────────────┘
    ↑
    border-radius: 20px
    box-shadow: 0 4px 28px rgba(150,120,80,0.10), 0 1px 4px rgba(150,120,80,0.06)
```

---

## CSS Specification

```css
/* Light mode — active palette */
.mir-glass {
  background: rgba(255, 255, 255, 0.72);
  border: 1px solid rgba(255, 255, 255, 0.90);
  border-radius: 20px;
  backdrop-filter: blur(22px);
  -webkit-backdrop-filter: blur(22px);
  box-shadow: 0 4px 28px rgba(150,120,80,0.10), 0 1px 4px rgba(150,120,80,0.06);
  padding: 24px 28px;
}

/* Dark mode (legacy) */
.mir-glass--dark {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.10);
  border-radius: 20px;
  backdrop-filter: blur(22px);
  -webkit-backdrop-filter: blur(22px);
  box-shadow: 0 4px 28px rgba(0,0,0,0.25), 0 1px 4px rgba(0,0,0,0.18);
  padding: 24px 28px;
}
```

---

## Variants

### Default (standard card)
```
background:    rgba(255,255,255,0.72)    ← surface1
border:        1px solid rgba(255,255,255,0.90)    ← glassBorder
box-shadow:    shadow-md (warm)
```

### Elevated (hover, selected, emphasis)
```
background:    rgba(255,255,255,0.80)    ← slightly more opaque
border:        1px solid rgba(255,255,255,0.95)
box-shadow:    0 8px 40px rgba(150,120,80,0.16), 0 2px 8px rgba(150,120,80,0.10)
transition:    box-shadow 200ms ease
```

### Flat (nested card inside another card)
```
background:    rgba(255,255,255,0.42)    ← surface2
border:        1px solid rgba(0,0,0,0.05)
box-shadow:    none
border-radius: 12px    ← r-lg, not r-2xl (nested cards are smaller radius)
```

### Accent (teal highlight — CTAs, featured metrics)
```
background:    rgba(45,110,120,0.08)    ← accentBg
border:        1px solid rgba(45,110,120,0.25)    ← accentBorder
box-shadow:    0 2px 16px rgba(45,110,120,0.10)
```

### Purple variant (AI features, premium elements)
```
background:    rgba(123,95,204,0.07)    ← purpleBg
border:        1px solid rgba(123,95,204,0.22)    ← purpleBorder
box-shadow:    0 2px 16px rgba(123,95,204,0.10)
```

---

## Anatomy

```
┌──────────────────────────────────────────┐
│  SECTION LABEL              [action btn] │  ← header row: 11px uppercase label + ghost action
│  ─────────────────────────────────────── │  ← 1px divider: rgba(0,0,0,0.06)
│                                          │
│  [icon]  Primary content                 │
│          Secondary text (muted, 12px)    │
│                                          │
│  [icon]  Item two                        │
│          Detail                          │
│                                          │
└──────────────────────────────────────────┘
```

- **Card padding**: `24px 28px` for standard glass cards
- **Section label**: `11px, uppercase, letter-spacing: 0.10em, color: textMuted`
- **Divider**: `1px solid rgba(0,0,0,0.06)` — barely visible, only to separate header from body
- **Action button in header**: Ghost variant, 12px, right-aligned

---

## Metric Card Pattern

Used on financial slides, dashboard KPIs, unit economics blocks.

```
┌───────────────────────────┐
│  LABEL                    │  11px uppercase muted
│                           │
│  €3,200                   │  36px Instrument Serif, color: text
│                           │
│  /studio · LTV            │  12px, color: textDim
└───────────────────────────┘

Min width: 180px
Padding: 24px
```

---

## Do's and Don'ts

✅ **Do:**
- Always use 20px border-radius for primary glass cards
- Always use backdrop-filter: blur(22px)
- Always apply warm shadow on glass cards
- Use the `rgba(255,255,255,0.90)` bright border — it creates the glass "edge" catching light
- Let the background gradient show through

❌ **Don't:**
- Don't use less than 20px radius for glass cards (8px or 12px is for buttons/nested elements)
- Don't use pure white or opaque backgrounds — defeats the glass effect
- Don't use cold black shadows — always warm brown undertone
- Don't stack more than 2 levels of glass (card inside card) — use flat variant for nesting
- Don't apply backdrop-filter to very small elements (performance)
