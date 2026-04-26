# Button

---

## Variants

| Variant | Background | Border | Text | Hover |
|---------|-----------|--------|------|-------|
| **Primary** | `#2D6E78` (accent) | none | white | `#1F5560` (accentDark) |
| **Secondary** | transparent | `1px solid rgba(0,0,0,0.12)` | `#1a1510` (text) | `rgba(255,255,255,0.42)` (surface2) |
| **Ghost** | transparent | none | `#6e655a` (textMuted) | `rgba(255,255,255,0.22)` (surface3) |
| **Accent ghost** | `rgba(45,110,120,0.08)` | `1px solid rgba(45,110,120,0.20)` | `#2D6E78` | `rgba(45,110,120,0.14)` |
| **Danger** | `rgba(176,46,46,0.09)` | `1px solid rgba(176,46,46,0.25)` | `#b02e2e` | `rgba(176,46,46,0.14)` |

---

## Sizes

| Size | Height | Padding | Font size | Use |
|------|--------|---------|-----------|-----|
| `sm` | 28px | `6px 10px` | 12px | Inline actions, compact tables |
| `md` | 36px | `8px 16px` | 14px | **Default** — most UI buttons |
| `lg` | 44px | `12px 24px` | 16px | CTAs, hero sections, slide buttons |
| `xl` | 52px | `14px 32px` | 16px | Hero CTAs only — very rare |

---

## CSS Base

```css
.btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  border-radius: 8px;            /* r-md — always 8px, never pill-shaped */
  font-family: 'Nudica', system-ui, sans-serif;
  font-weight: 600;
  letter-spacing: 0;
  cursor: pointer;
  transition: background 110ms cubic-bezier(0.25, 0, 0.1, 1),
              box-shadow 110ms cubic-bezier(0.25, 0, 0.1, 1);
  white-space: nowrap;
  user-select: none;
}

/* Primary */
.btn--primary {
  background: #2D6E78;
  color: white;
  border: none;
}
.btn--primary:hover { background: #1F5560; }

/* Secondary */
.btn--secondary {
  background: transparent;
  color: #1a1510;
  border: 1px solid rgba(0,0,0,0.12);
}
.btn--secondary:hover { background: rgba(255,255,255,0.42); }
```

---

## States

```
Default  → as defined above
Hover    → bg shift (110ms), subtle shadow-sm added
Focus    → 2px solid #2D6E78 outline, 2px offset (no box-shadow ring)
Active   → opacity 0.85, slight scale(0.98)
Disabled → opacity 0.4, cursor: not-allowed, no hover effects
Loading  → spinner icon replaces or precedes label, disabled state
```

---

## Icon Buttons

Circular icon buttons (sidebar, toolbar):
```css
.btn--icon {
  width: 36px;
  height: 36px;
  padding: 0;
  border-radius: 9999px;    /* r-full */
  display: flex;
  align-items: center;
  justify-content: center;
}
```

---

## Rules

- **Border radius is always 8px** (`r-md`). Never make buttons pill-shaped (that's only for sidebar icon buttons which are fully circular).
- **Font weight is always 600** — no regular-weight buttons.
- **Primary = petrol teal** `#2D6E78`. Never amber/orange on new designs.
- **Icon size**: 16px inside `sm/md` buttons, 18px inside `lg/xl`.
- **Icon + label gap**: always 8px (`sp-2`).
- **Destructive actions**: Use `danger` variant or secondary with red text — never solid red background.
