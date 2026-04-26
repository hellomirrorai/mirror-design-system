# Data Visualization

Charts, metric blocks, and data displays for MIRROR.

---

## Color Palette for Charts

```
Primary series:  #2D6E78  petrol teal
Secondary series: #7B5FCC  soft plum
Tertiary series:  #2e7a50  forest green
Quaternary:       #8a6210  bronze
Muted:            rgba(0,0,0,0.15)  for background bars, disabled states

Axis color:       rgba(0,0,0,0.12)
Grid lines:       rgba(0,0,0,0.04)  — barely visible
Tick text:        #6e655a  (textMuted)
```

---

## Bar Charts

```css
/* Bar fill */
.chart-bar {
  fill: linear-gradient(180deg, #2D6E78 0%, rgba(45,110,120,0.45) 100%);
  border-radius: 6px 6px 0 0;   /* top corners rounded only */
}

/* Axis */
.chart-axis {
  stroke: rgba(0,0,0,0.12);
  stroke-width: 1px;
}

/* Grid lines */
.chart-grid {
  stroke: rgba(0,0,0,0.04);
  stroke-width: 1px;
  stroke-dasharray: none;   /* solid, not dashed */
}
```

**Bar chart rules:**
- Always round top corners of bars (6px)
- Use gradient fill (100% → 45% opacity) for single-series bars
- Label bars above the bar, not inside
- Y-axis on the left, no right axis
- No background fill behind chart area (transparent)

---

## Line Charts

```css
.chart-line {
  stroke: #2D6E78;
  stroke-width: 2px;
  fill: none;
}

/* Area fill under line */
.chart-area {
  fill: linear-gradient(180deg, rgba(45,110,120,0.15) 0%, rgba(45,110,120,0) 100%);
}

/* Data point dots */
.chart-dot {
  fill: white;
  stroke: #2D6E78;
  stroke-width: 2px;
  r: 4px;
}
```

---

## Donut / Pie Charts

```
Segment 1: #2D6E78  petrol teal (primary)
Segment 2: #7B5FCC  soft plum
Segment 3: #2e7a50  forest green
Segment 4: rgba(0,0,0,0.12)  muted remainder

Stroke between segments: 2px white (creates separation)
Inner radius: 65% of outer (donut, not pie)
No labels inside the donut — use a legend below
```

---

## Metric Blocks

The canonical MIRROR data display component. Used for KPIs, unit economics, financial highlights.

```
┌───────────────────────────┐
│                           │  ← glass card background
│  LABEL                    │  ← 11px, uppercase, textMuted, letter-spacing 0.10em
│                           │
│  €3,200                   │  ← 36px, Instrument Serif regular, text color
│                           │
│  /studio · LTV            │  ← 12px, textDim
│                           │
│  ↑ +12% vs last quarter   │  ← 12px, success color, with arrow icon (optional)
│                           │
└───────────────────────────┘
```

**Metric card grid (standard 4-up layout):**
```
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│ CAC      │  │ LTV      │  │ LTV/CAC  │  │ Payback  │
│ €180     │  │ €3,200   │  │ 17.8x    │  │ 3 months │
└──────────┘  └──────────┘  └──────────┘  └──────────┘
```

Grid: `repeat(4, 1fr)`, gap: 16px.
Each metric card: glass-card default, padding 24px.

---

## ARR Growth Chart (slide-specific)

For the financial projections slide:

```
Y-axis: €0 → €1.4M (rounded up from max value)
X-axis: Y1, Y2, Y3 labels
Bars:   Petrol teal gradient, 6px top radius
Annotations: value label above each bar (Nudica 12px semibold)
Background: transparent (slide background shows through)

Size (in a 1280×720 slide): ~600px wide × 280px tall
Padding: 32px on all sides from the chart container edges
```

---

## Table / Data Grid

```css
/* Table wrapper — glass card */
.data-table-wrapper { /* apply .mir-glass */ }

/* Header row */
.table-header {
  background: rgba(0,0,0,0.03);
  border-bottom: 1px solid rgba(0,0,0,0.08);
  font-size: 11px;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: #6e655a;
  padding: 10px 16px;
}

/* Body rows */
.table-row {
  border-bottom: 1px solid rgba(0,0,0,0.05);
  padding: 12px 16px;
  font-size: 14px;
  color: #1a1510;
}
.table-row:hover {
  background: rgba(255,255,255,0.40);
}
.table-row:last-child {
  border-bottom: none;
}
```

---

## Progress Bars

```css
.progress-track {
  height: 6px;
  background: rgba(0,0,0,0.08);
  border-radius: 9999px;
  overflow: hidden;
}
.progress-fill {
  height: 100%;
  border-radius: 9999px;
  background: linear-gradient(90deg, #2D6E78, #3A8A96);
  transition: width 460ms cubic-bezier(0.22, 1, 0.36, 1);
}

/* Variants */
.progress-fill--purple  { background: linear-gradient(90deg, #7B5FCC, #9B7FEC); }
.progress-fill--success { background: linear-gradient(90deg, #2e7a50, #3d9a64); }
.progress-fill--warning { background: linear-gradient(90deg, #8a6210, #a87a1a); }
```
