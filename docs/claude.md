# Decrees of Measure — claude.md

> This file gives Claude full context when continuing work on this project.
> Read this before writing any code, copy, or component.

---

## What this is

An interactive web tool for creative professionals (designers, writers, artists) based on the 8-chapter philosophical framework *The Decrees of Measure*. Users move through the chapters using sliders, receive live computed insights per chapter, and finish with a Decree Score plus an AI-generated personal reflection.

The tool has two modes:
- **Specific project** — user names a creative project; all prompts are contextualised around it
- **Abstract exploration** — open-ended philosophical self-assessment

The journey is **hybrid**: guided and linear the first time through, freely explorable afterward via clickable chapter navigation.

---

## Source material

The full framework lives in `Decrees_of_Measure.md`. All copy, chapter descriptions, contextual notes, and slider language must reflect the book's voice: **measured, philosophical, precise**. Avoid self-help clichés. Treat users as thoughtful creative professionals.

Chapter map:
| # | Title | Core concept |
|---|-------|--------------|
| 1 | Value | Intrinsic vs Perceived value; context as amplifier |
| 2 | Weight | Emotional vs Practical weight in decisions |
| 3 | Balance | Dynamic equilibrium; shifts with time and life stage |
| 4 | Value & Weight in Creative Processes | Hidden Value (unseen personal rewards) |
| 5 | Mathematics of Fact | Subjective Factor, ECF, DIC, UM Number |
| 6 | Practical Applications | Cognitive dissonance; momentary vs sustained decisions |
| 7 | Building a Personal System | Seasonal Focus; Growth Mindset integration |
| 8 | Measuring Growth & Success | Success as balance + satisfaction + self-alignment |

---

## Design system

### Aesthetic
Rich and dark — moody, editorial, immersive. Like a high-end design publication companion app.

### Core palette (hardcoded — dark theme, do not use CSS variables for these)
```
Background:      #0C0F13
Surface:         #111520
Border subtle:   rgba(255,255,255,0.05)
Border default:  rgba(255,255,255,0.09)
Text primary:    #E8EDF2
Text secondary:  #56626C
Text muted:      #3E4A54
```

### Chapter accent colors
Each phase has an accent color used for slider thumbs, live computation zones, progress indicators, and left-border notes. All derived from the book's cobalt blue palette.

```
Foundation  (Ch 1–3):  #1A6BD4  (cobalt — the book's primary blue)
Equations   (Ch 4–5):  #14A8C8  (cyan-blue)
Application (Ch 6–7):  #6A9FD4  (powder blue)
Growth      (Ch 8):    #2EC4B0  (blue-teal)
Output:                #4A8FCC  (medium blue)
```

### Typography
```
Chapter titles:          var(--font-serif), 34–36px, weight 400, #EDE9E2
Chapter number / tags:   var(--font-sans), 11px, uppercase, letter-spacing 0.14em, #4A4740
Body / descriptions:     var(--font-sans), 13px, line-height 1.7, #5A5650
Slider label (book term): var(--font-sans), 14px, weight 500, #EDE9E2
Slider subtitle:         var(--font-sans), 12px, #4A4740
Live value display:      var(--font-sans), 22px, weight 500, accent color
Computed labels:         var(--font-sans), 10px, uppercase, letter-spacing 0.1em, #4A4740
Computed values:         var(--font-sans), 24px, weight 500, #EDE9E2
Contextual note text:    var(--font-sans), 12px, line-height 1.65, #5A5650
```

---

## Component patterns

### Slider block
Every slider must render:
1. **Book term** (14px, weight 500, primary) — exact language from the framework
2. **Plain-language subtitle** (12px, muted) — what it means in plain terms
3. **Live value** (22px, accent color, right-aligned) — updates on input
4. **Range input** — 2px track at accent/18% opacity, 18px thumb in accent color

```html
<div class="sl-block">
  <div class="sl-head">
    <span class="sl-name">Intrinsic Value</span>
    <span class="sl-num">7</span>
  </div>
  <p class="sl-sub">what this means to you, independent of any audience</p>
  <input type="range" min="1" max="10" step="1" value="7">
</div>
```

Subjective Factor (Ch 5) is the exception: range is **1.0–2.0**, step 0.1.

### Live computation zone
Appears on every chapter that produces a derived value. Three-column grid showing label / value / note per metric.

```
background: [accent] at 6% opacity
border: 0.5px solid [accent] at 20% opacity
border-radius: 10px
```

### Contextual note
A paragraph below the computation zone that **changes dynamically** as sliders move. Written in the voice of the book. Uses a left-border accent (2px, accent color at 30% opacity).

This is not decorative — it is the tool's interpretive voice. Every chapter needs at minimum 3–4 distinct note states based on slider combinations.

### Chapter navigation
- Previous / Next buttons: minimal dark style
- 8 progress dots: one per chapter, active dot filled with accent color
- In free-explore mode: all dots are clickable

---

## All slider variables

### Foundation phase (Ch 1–3)
| Variable | Scale | Plain-language label |
|----------|-------|----------------------|
| Intrinsic Value | 1–10 | what this means to you, independent of audience |
| Perceived Value | 1–10 | what you expect others to find meaningful |
| Emotional Weight | 1–10 | how much this pulls at feeling and personal attachment |
| Practical Weight | 1–10 | how much this shapes measurable, real-world outcomes |

### Equations phase (Ch 4–5)
| Variable | Scale | Plain-language label |
|----------|-------|----------------------|
| Hidden Value | 1–10 | unseen personal rewards: joy, growth, new skills |
| Subjective Factor (SF) | 1.0–2.0 | how much personal bias is amplifying this element |
| Adaptability Factor | 1–10 | your openness to changing course on this |
| Resistance Factor | 1–10 | your attachment to how things are currently |
| Tension Level | 1–10 | the degree of contrast or conflict present |
| Resolution Level | 1–10 | the degree of harmony or resolution achieved |

### Application phase (Ch 6–7)
| Variable | Type | Notes |
|----------|------|-------|
| Cognitive Dissonance | 1–10 slider | how conflicted you feel about this decision |
| Decision Type | toggle | momentary / sustained |
| Life Season | 5-stage selector | Early Career · Building · Peak · Transition · Legacy |

### Growth phase (Ch 8)
| Variable | Scale | Plain-language label |
|----------|-------|----------------------|
| Balance Satisfaction | 1–10 | how well life's areas coexist right now |
| Personal Satisfaction | 1–10 | how much this resonates with who you are |
| Self-Alignment | 1–10 | how closely this reflects your values and long-term vision |

---

## Computed values

```
Value Product    = IV × PV
Value Gap        = IV − PV
Alignment %      = (1 − |IV − PV| / 9) × 100

ECF              = Adaptability Factor ÷ Resistance Factor
UM Number        = (IV × PV) × avg(Emotional Weight, Practical Weight) × SF
DIC              = (Tension × SF) ÷ (Resolution × SF)

Decree Score     = composite 0–100 (formula TBD, weighted across all phases)
```

Always round displayed numbers. Use `.toFixed(1)` for ECF and DIC. Use `Math.round()` for all integers.

---

## Summary (pre-filled templates)

The final output screen renders a written reflection assembled from pre-written template paragraphs, with the user's actual computed values and slider readings slotted in. No API call required — the summary is generated client-side, instantly.

### Structure
Four paragraphs, each drawn from a conditional template bank:

**Paragraph 1 — The value picture**
Branch on Value Gap:
- Gap > 3 (intrinsic leads): "Your {project} carries an intrinsic value of {iv} against a perceived value of {pv} — a gap of {gap}. This work means considerably more to you than you expect others to receive from it. That distance is not a flaw; it is the signature of personal expression over market intent."
- Gap < −3 (perception leads): "Your {project} shows a perceived value of {pv} against an intrinsic score of {iv}. You believe this will land strongly with others — perhaps more than it moves you personally. Worth sitting with whether this work is fully yours."
- |Gap| ≤ 3 (aligned): "With an intrinsic value of {iv} and a perceived value of {pv}, your measures sit in close alignment. What you pour into this work is close to what you expect others to find there — a stable, grounded foundation."

**Paragraph 2 — The weight and balance**
Branch on dominant weight (Emotional vs Practical):
- Emotional > Practical by 3+: "The weight of this work is primarily emotional — pulling at feeling, memory, and personal significance more than at measurable outcome. Your emotional weight of {ew} against a practical weight of {pw} suggests decisions here will be felt before they are calculated."
- Practical > Emotional by 3+: "Your practical weight of {pw} dominates. This work is oriented toward consequence — tangible impact, real results. The emotional dimension ({ew}) is present but secondary. Ensure it isn't being crowded out entirely."
- Near balance: "Emotional and practical weight sit in near balance ({ew} and {pw}). Your decisions here are informed by both feeling and consequence — a rare and sustainable position."

**Paragraph 3 — The mathematical layer**
Branch on ECF:
- ECF > 1.5: "An ECF of {ecf} marks you as highly adaptive on this. Your openness to change ({af}) significantly outpaces resistance ({rf}). The UM Number of {um} — shaped by a Subjective Factor of {sf} — reflects a decision space where flexibility is an asset, not a concession."
- ECF 0.8–1.5: "Your ECF of {ecf} shows a workable balance between adaptability and resistance. The UM Number of {um} sits at a level that carries genuine weight. The Subjective Factor of {sf} is amplifying this — your personal investment in the outcome is real."
- ECF < 0.8: "An ECF of {ecf} signals rigidity — your resistance ({rf}) is outpacing your adaptability ({af}). The UM Number of {um} is being inflated by a Subjective Factor of {sf}, which means personal attachment may be making this feel heavier than it needs to be. Flexibility here is not defeat."

**Paragraph 4 — Closing**
Branch on Self-Alignment:
- Self-Alignment ≥ 8: "The final measure — self-alignment at {sa} — confirms what the other numbers suggest: this work is genuinely yours. Continue."
- Self-Alignment 5–7: "Self-alignment at {sa} is honest. There is alignment here, but also room. The work is close to you, not yet fully of you."
- Self-Alignment < 5: "Self-alignment at {sa} is the most important number on this page. The other measures can be adjusted; this one cannot be forced. Before optimising anything else, ask what it would take to close that distance."

### Variable tokens
All tokens are replaced before render:
```
{project}   → project name, or "this work" if abstract mode
{iv}        → Intrinsic Value
{pv}        → Perceived Value
{gap}       → absolute Value Gap (with sign: +3, −2, etc.)
{ew}        → Emotional Weight
{pw}        → Practical Weight
{ecf}       → ECF (1 decimal place)
{um}        → UM Number (rounded)
{sf}        → Subjective Factor (1 decimal)
{af}        → Adaptability Factor
{rf}        → Resistance Factor
{sa}        → Self-Alignment
```

---

## Build sequence

Build phase by phase — never jump ahead:

| Phase | Scope |
|-------|-------|
| **1** | Dark shell + slider component + chapter nav + onboarding |
| **2** | All 8 chapter screens with sliders, live computation, contextual notes |
| **3** | Output screen: Decree Score visualization + AI summary via API |
| **4** | Persistent storage (`window.storage`) + free-explore mode |

---

## Technical rules

- Single-file HTML/CSS/JS artifact (no build step, no external JS dependencies)
- No API calls — summary is generated client-side from pre-filled templates
- All storage via `window.storage` (not localStorage — it's not supported in artifacts)
- Touch-friendly: slider thumbs must have minimum 44px hit area
- All numbers reaching the screen must be rounded
- No `position: fixed` — use normal flow
- Never hardcode `#fff` or `#000` — use the palette above
- Responsive minimum width: 375px (mobile-first)

---

## Voice guide for in-tool copy

| Context | Tone | Example |
|---------|------|---------|
| Chapter descriptions | Philosophical, brief, curious | "Where a decision lands between feeling and consequence is its weight." |
| Slider subtitles | Plain, direct, no jargon | "how much this pulls at feeling and personal attachment" |
| Contextual notes | Interpretive, grounded, non-prescriptive | "Intrinsic value leads by a wide margin. This work is deeply personal — which is both its strength and its risk." |
| Computation labels | Clinical, minimal | "UM number", "value gap", "ECF" |
| Navigation | Invisible, functional | "← previous", "next →" |

Never use: "amazing", "journey" (except in the book's own language), "unlock", "level up", "game-changer", or any language that makes this feel like a productivity app.
