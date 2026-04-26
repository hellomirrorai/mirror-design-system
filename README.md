# MIRROR Design System

> **AI-native operating system for architecture studios**  
> Design system v1.0 · April 2026

This repository is the **source of truth** for the MIRROR design system. It is intended for use with Claude Design and any AI design tooling to generate brand-aligned visuals, UI mockups, slide decks, and marketing assets.

---

## Quick Start for Claude Design

To generate MIRROR-aligned designs, reference this system prompt:

> You are designing for **MIRROR**, an AI-native operating system for architecture studios. The design language is **warm modernism** — think *Linear × Notion × an Italian architecture studio in Apulia at golden hour*. Every design must feel editorial, precise, and warm — never cold, never tech-bro, never generic SaaS.
>
> Load the full system: see `DESIGN-SYSTEM.md` for the complete specification, `tokens/` for all design token values, and `components/` for component patterns. Always use `tokens/colors.json` as the color source of truth.

---

## Repository Structure

```
├── README.md                  ← This file. Start here.
├── DESIGN-SYSTEM.md           ← Full design system specification (canonical reference)
│
├── tokens/
│   ├── colors.json            ← All color tokens (active palette + legacy dark mode)
│   ├── typography.json        ← Font stack, type scale, heading rules
│   ├── spacing.json           ← Spacing scale (8px base unit)
│   ├── radii.json             ← Border radius tokens
│   ├── shadows.json           ← Shadow tokens (warm brown undertone)
│   └── motion.json            ← Animation duration and easing
│
└── components/
    ├── glass-card.md          ← The hero component — signature MIRROR card
    ├── button.md              ← Button variants and states
    ├── badge.md               ← Badge/pill variants
    ├── input.md               ← Input and form field spec
    ├── typography.md          ← Typography usage patterns
    └── data-visualization.md  ← Chart and metric block patterns
```

---

## Brand in 3 Words

**Warm · Precise · Editorial**

- Warm: sand backgrounds, warm shadows, amber/teal/plum palette — never cold, sterile, or bright white
- Precise: tight spacing, consistent radii, predictable grids, purposeful motion
- Editorial: Instrument Serif for emotional moments, generous whitespace, confident copy

---

## Active Palette Summary

| Token | Value | Role |
|-------|-------|------|
| `--bg` | `#e8dfd2` | Warm sand — primary background |
| `--accent` | `#2D6E78` | Petrol teal — primary brand color |
| `--purple` | `#7B5FCC` | Soft plum — secondary accent |
| `--text` | `#1a1510` | Warm near-black |
| `--text-muted` | `#6e655a` | Warm taupe |
| `--glass` | `rgba(255,255,255,0.72)` | Glass card surface |

Full token spec in `tokens/colors.json`.

---

## Typography Summary

| Role | Font | Weight | Size |
|------|------|--------|------|
| UI body | Nudica | 400 | 14px |
| UI headings | Nudica | 600 | 20–32px |
| Editorial hero | Instrument Serif | 400 italic | 40–56px |
| Labels | Nudica | 500 uppercase | 11px |

Nudica is the MIRROR custom brand font. **Closest free substitute: Inter with `letter-spacing: -0.02em` on headings.**

---

## Key Design Rules

1. **Background is never flat** — always apply the atmospheric dual radial gradient (teal upper-left + purple lower-right on `#e8dfd2`)
2. **Shadows are warm** — `rgba(150,120,80,...)` undertone, never pure black
3. **Cards are glass** — `rgba(255,255,255,0.72)` surface, 20px radius, `blur(22px)`, subtle bright border
4. **No pure white, no pure black** — floor is `#e8dfd2`, ceiling is `#1a1510`
5. **No amber/orange accents** — the legacy amber `#E8A864` was retired; active accent is petrol teal `#2D6E78`

---

## Contact

oscar@mirror.onl · mirror.onl
