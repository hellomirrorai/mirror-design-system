# Typography Patterns

---

## Font Loading

```html
<!-- Google Fonts — Instrument Serif (always load) -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&display=swap" rel="stylesheet">

<!-- Nudica — custom brand font via @font-face (weights: 300,400,500,600,700) -->
<!-- Load from /fonts/Nudica/ — contact oscar@mirror.onl for font files -->
<!-- Fallback: Inter from Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

---

## Type Scale in Practice

### Label (11px uppercase)
```css
font-size: 11px;
font-weight: 500;
text-transform: uppercase;
letter-spacing: 0.10em;
color: #6e655a;   /* textMuted */
```
**Use:** Section headers above cards, metric card labels, column headers in tables.

---

### Body (14px default)
```css
font-size: 14px;
font-weight: 400;
line-height: 1.5;
letter-spacing: 0.01em;
color: #1a1510;
```
**Use:** All body text, descriptions, form labels, list items.

---

### Body Small (12px)
```css
font-size: 12px;
font-weight: 400;
line-height: 1.45;
color: #6e655a;   /* textMuted */
```
**Use:** Timestamps, secondary metadata, helper text below inputs.

---

### Section Heading (20px, h2)
```css
font-size: 20px;
font-weight: 600;
letter-spacing: -0.02em;
line-height: 1.2;
color: #1a1510;
```

---

### Page Heading (32px, h1)
```css
font-size: 32px;
font-weight: 600;
letter-spacing: -0.02em;
line-height: 1.1;
color: #1a1510;
```

---

### Hero / Editorial Display (40–56px)

```css
/* Serif variant */
font-family: 'Instrument Serif', Georgia, serif;
font-size: 48px;
font-weight: 400;
font-style: italic;
letter-spacing: -0.01em;
line-height: 1.1;
color: #1a1510;
```

---

## The Signature Mixed-Font Headline

The most distinctive MIRROR typographic move. Used on marketing pages, slide titles, hero sections.

```
Architecture studios are          ← Nudica, weight 600, #1a1510
drowning in disconnected tools    ← Instrument Serif, weight 400, italic, #6e655a
```

**HTML pattern:**
```html
<h1>
  <span class="sans-head">Architecture studios are</span><br>
  <em class="serif-head">drowning in disconnected tools</em>
</h1>
```

```css
.sans-head {
  font-family: 'Nudica', system-ui, sans-serif;
  font-weight: 600;
  letter-spacing: -0.02em;
  color: #1a1510;
}
.serif-head {
  font-family: 'Instrument Serif', Georgia, serif;
  font-style: italic;
  font-weight: 400;
  color: #6e655a;    /* slightly muted — creates visual hierarchy */
}
```

**Rules:**
- Line 1 is always sans bold — the declarative statement
- Line 2 is always serif italic — the emotional/qualitative layer
- The two lines should be semantically connected (not random mixing)
- ONLY use on large displays (hero, slides). NEVER in dense UI or small contexts.

---

## Metric Block (KPI display)

```
LABEL TEXT            ← 11px, uppercase, textMuted
€3,200                ← 36px, Instrument Serif regular, text color
/studio · LTV         ← 12px, textDim
```

```css
.metric-label {
  font-size: 11px;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.10em;
  color: #6e655a;
}
.metric-value {
  font-family: 'Instrument Serif', Georgia, serif;
  font-size: 36px;
  font-weight: 400;
  color: #1a1510;
  margin: 8px 0 4px;
}
.metric-sub {
  font-size: 12px;
  color: rgba(0,0,0,0.42);
}
```

---

## Do's and Don'ts

✅ **Do:**
- Use Nudica (or Inter) for all UI text
- Use Instrument Serif for emotional/editorial moments only
- Apply `letter-spacing: -0.02em` on sans headings
- Mix serif italic with sans bold for hero headlines

❌ **Don't:**
- Use Helvetica, Arial, or system-ui as the primary font without setting Nudica first
- Use gradient text (brand uses gradient surfaces, not gradient typography)
- Use serif for body text or UI labels
- Apply uppercase to body text or headings (only for 11px labels)
- Use bold (700) for body text
