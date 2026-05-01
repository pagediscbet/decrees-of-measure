# The Decrees of Measure

A dark, editorial web instrument for creative professionals. Move through eight chapters of the *Decrees of Measure* framework using interactive sliders, watch the equations compute in real time, and arrive at a Decree Score with a personal written reflection.

No account. No server. One file.

---

## What it is

The *Decrees of Measure* is a philosophical framework for intentional creative decision-making — built around three core concepts (Value, Weight, Balance) and extended through a mathematical layer that produces three derived measures: the **UM Number**, the **ECF**, and the **DIC**.

This tool turns the written framework into a living instrument. You set 15 sliders across 8 chapters. Each chapter computes something from your inputs and interprets it back to you in the voice of the framework. At the end, a Decree Score and a four-paragraph reflection are assembled from your measures.

It does not tell you what to do. It shows you what you are already doing, with precision.

---

## The eight chapters

| # | Chapter | Phase | What it measures |
|---|---------|-------|-----------------|
| 1 | Value | Foundation | Intrinsic vs. Perceived value — the gap between what this means to you and what others will receive |
| 2 | Weight | Foundation | Emotional vs. Practical weight — feeling against consequence |
| 3 | Balance | Foundation | Synthesis of Ch 1–2 — how harmonised your value and weight layers are |
| 4 | Value & Weight in Creative Processes | Equations | Hidden Value — the unseen personal rewards accumulating in the making |
| 5 | Mathematics of Fact | Equations | UM Number · ECF · DIC — the computed layer |
| 6 | Practical Applications | Application | Cognitive dissonance · decision type (momentary vs. sustained) |
| 7 | Building a Personal System | Application | Life Season — how your creative arc reshapes what the measures mean |
| 8 | Measuring Growth & Success | Growth | Balance satisfaction · personal satisfaction · self-alignment |

---

## The equations

```
Value Product    =  Intrinsic Value × Perceived Value
Value Gap        =  Intrinsic Value − Perceived Value
Alignment        =  (1 − |gap| / 9) × 100

UM Number        =  (IV × PV) × avg(Emotional Weight, Practical Weight) × Subjective Factor
ECF              =  Adaptability Factor ÷ Resistance Factor
DIC              =  Tension Level ÷ Resolution Level

Decree Score     =  Foundation(30%) + Equations(30%) + Application(20%) + Growth(20%)
```

---

## Features

- **Two modes** — measure a specific named project, or explore the framework openly
- **Guided first time** — linear, chapter by chapter
- **Free explore after** — once you reach your Decree, all chapter dots become clickable
- **Live computation** — every equation updates as you move the slider
- **Contextual notes** — each chapter interprets your state in the voice of the framework
- **Decree Score** — a weighted composite across all four phases (0–100)
- **Written reflection** — four paragraphs assembled from your actual measures, not generic output
- **PDF export** — download your Decree in the book's dark color scheme
- **Persistent sessions** — your last session is saved and offered on return visits
- **Copy reflection** — one click to copy the full reflection to clipboard

---

## Deploying to GitHub Pages

The entire tool is a single `index.html` file with no build step and no dependencies beyond Google Fonts and jsPDF (loaded on demand for PDF export only).

**1. Create a repository**

```bash
git init decrees-of-measure
cd decrees-of-measure
cp /path/to/index.html .
git add index.html
git commit -m "Initial release"
git remote add origin https://github.com/yourusername/decrees-of-measure.git
git push -u origin main
```

**2. Enable GitHub Pages**

In your repository: **Settings → Pages → Source → Deploy from branch → main → / (root) → Save**

Your tool will be live at `https://yourusername.github.io/decrees-of-measure` within a minute or two.

That's it. No build step. No configuration. No server required.

---

## Running locally

Open `index.html` directly in any modern browser. No local server needed.

```bash
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

> **Note:** The persistent session feature (`window.storage`) is only available when running inside the Claude artifacts environment. In a standard browser, sessions are not saved between visits — but all other features work fully.

---

## Repository structure

```
decrees-of-measure/
├── index.html          # The complete tool — all HTML, CSS, and JS in one file
├── README.md           # This file
└── docs/
    ├── claude.md       # Design system and build context for Claude
    └── PRD.md          # Product requirements document
```

---

## Design system

| Element | Value |
|---------|-------|
| Background | `#0C0F13` |
| Surface | `#111520` |
| Text primary | `#E8EDF2` |
| Foundation accent | `#1A6BD4` (cobalt) |
| Equations accent | `#14A8C8` (cyan-blue) |
| Application accent | `#6A9FD4` (powder blue) |
| Growth accent | `#2EC4B0` (blue-teal) |
| Output accent | `#4A8FCC` (medium blue) |
| Serif | Cormorant Garamond |
| Sans | Syne |

---

## Browser support

Works in all modern browsers. Sliders require pointer input; touch is supported on mobile.

| Browser | Support |
|---------|---------|
| Chrome / Edge | ✓ Full |
| Firefox | ✓ Full |
| Safari | ✓ Full |
| Mobile Safari / Chrome | ✓ Functional |

---

## Based on

*The Decrees of Measure* — an 8-chapter framework for intentional creative decision-making covering Value, Weight, Balance, Hidden Value, the Mathematics of Fact, Practical Applications, Building a Personal System, and Measuring Growth & Success.

---

## License

The tool code is open source. *The Decrees of Measure* framework and all written content are the intellectual property of **Courtney Crawford**. The reflection templates, chapter descriptions, and contextual notes in this tool are derived from the original work and are not separately licensed for reuse.

© Courtney Crawford. All rights reserved.
