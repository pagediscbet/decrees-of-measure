# PRD — Decrees of Measure: Interactive Tool
**Version:** 1.0  
**Status:** Pre-build  
**Date:** April 2026

---

## 1. Overview

### Product name
The Decrees of Measure — Interactive Tool

### One-line description
A dark, editorial web experience that guides creative professionals through an 8-chapter philosophical framework via interactive sliders, live computation, and an AI-generated personal reflection.

### The source
*The Decrees of Measure* is an 8-chapter framework for intentional decision-making, built around three primary concepts — Value, Weight, and Balance — and extended through mathematical equations, creative applications, and a personal growth system. This tool transforms the written framework into a living instrument.

---

## 2. Problem

The Decrees of Measure exists as a written document. It contains a coherent and practical philosophy for creative self-assessment — but philosophy without interaction is inert. Creative professionals need to *feel* these concepts in action, not just read about them.

Specific gaps:
- The mathematical equations (UM Number, ECF, DIC) are impossible to engage with from text alone
- The gap between intrinsic and perceived value is the tool's most insight-generating concept — but it requires live feedback to land
- The framework's eight chapters are cumulative: each chapter builds on the last, which means a linear, interactive experience is better suited to this material than a book
- Creatives want reflection tools that feel like their work — editorial, honest, not gamified

---

## 3. Vision

A single-page tool that a designer, writer, or artist opens at the start or end of a project. They move through 8 chapters, setting sliders that measure the invisible forces in their creative work. Each chapter produces live computed values and a contextual note. At the end, they receive a Decree Score and a short AI-generated reflection written in the philosophical voice of the framework.

The tool is both a mirror and a measure. It does not tell users what to do — it shows them what they are already doing, with precision.

---

## 4. Target users

**Primary audience:** Creative professionals — designers, writers, visual artists  
**Secondary audience:** Creative educators, coaches, and practitioners using the framework with clients

**User context:**
- Individual use, not collaborative
- Desktop-first (large screens for sliders and text), but functional on mobile
- Used in two modes: against a specific named project, or as abstract self-exploration
- Can be a one-time experience or a recurring check-in (returning users enter free-explore mode)

**User sophistication:**
- These users are comfortable with nuance and ambiguity
- They have low tolerance for self-help clichés
- They expect the tool's aesthetic to reflect their own standards

---

## 5. User stories

### Onboarding
- As a user, I want to choose whether I'm working on a specific project or exploring abstractly, so the tool's language can be contextualised appropriately
- As a user working on a specific project, I want to name it so the AI summary can reference it directly

### Guided journey
- As a first-time user, I want to be guided through all 8 chapters in order so I don't have to decide where to start
- As a user, I want each slider to show me both its formal name and a plain-language explanation so I understand exactly what I'm measuring
- As a user, I want to see computed values update live as I move sliders so the feedback feels immediate and connected
- As a user, I want a contextual note on each chapter that changes based on my slider state so the tool interprets my input rather than just displaying it

### Equations (Chapter 5)
- As a user, I want to see the UM Number, ECF, and DIC computed from my earlier inputs so the mathematical framework becomes tangible rather than abstract
- As a user, I want to understand what the Subjective Factor is doing to my numbers so I can see how personal bias amplifies certain elements

### Output
- As a user, I want to receive a Decree Score at the end that summarises my session in a single number so I have a concrete measure to hold
- As a user, I want an AI-generated written reflection that synthesises my scores in the philosophical voice of the framework so the output feels meaningful rather than mechanical
- As a user, I want to be able to save or export my reflection so I can return to it later

### Free explore
- As a returning user who has completed the guided journey, I want to jump to any chapter directly via the progress indicator so I can revisit specific measures without repeating the full flow
- As a returning user, I want my previous session to be available so I can compare my current measures with past ones

---

## 6. Features

### P0 — Core (must ship in Phase 1–3)

**Onboarding screen**
- Mode selector: Specific project / Abstract exploration
- Conditional: project name input field (if specific project)
- Continue button
- Aesthetic introduction to the framework (brief, in the book's voice)

**Chapter screens (×8)**
- Chapter number and name (serif title)
- Chapter description (2–3 sentences, book voice)
- All sliders for that chapter (book term + plain subtitle + live value)
- Live computation zone (where applicable)
- Dynamic contextual note (changes with slider state, minimum 3 distinct states)
- Previous / Next navigation
- 8-dot progress indicator (active dot per current chapter)

**Computed chapters**
Chapters that produce derived values must display them live:
- Ch 1: Value Product, Value Gap, Alignment %
- Ch 2–3: Balance indicator (Emotional vs Practical Weight ratio)
- Ch 5: UM Number, ECF, DIC (live, updating as sliders move)
- Ch 8: Composite growth score

**Output screen**
- Decree Score (0–100, computed composite)
- Visual breakdown by phase (5 phase scores displayed)
- AI-generated reflection (3–4 paragraphs, via Anthropic API)
- Save / export controls

### P1 — Important (ship in Phase 4)

**Free-explore mode**
- Unlocked after completing the guided journey once
- All 8 progress dots become clickable
- Chapter order can be navigated non-linearly
- Mode indicated visually (subtle badge or changed nav behaviour)

**Persistent storage**
- Session saved automatically via `window.storage`
- On return visit: prompt to continue previous session or start fresh
- If continuing: all sliders reload to their last values

**Export**
- Copy reflection to clipboard
- Optional: download as plain text (.txt)

### P2 — Future (not in v1.0)

- Session comparison (measure changes between two sessions)
- Shareable output (link or image)
- Chapter-by-chapter AI notes (not just at final output)
- Guided audio narration
- Multi-project management (library of past sessions)

---

## 7. Chapter specifications

### Chapter 1 — Value
**Sliders:** Intrinsic Value (1–10), Perceived Value (1–10)  
**Computed:** Value Product (IV × PV), Value Gap (IV − PV), Alignment % ((1 − |gap|/9) × 100)  
**Key UX:** The gap between Intrinsic and Perceived is the most conceptually important output in the whole tool. The contextual note must make this gap feel meaningful, not just numerical.

### Chapter 2 — Weight
**Sliders:** Emotional Weight (1–10), Practical Weight (1–10)  
**Computed:** Weight ratio, dominant weight indicator  
**Key UX:** A visual balance indicator (like a scale or bar) showing which weight dominates

### Chapter 3 — Balance
**Sliders:** None — this chapter synthesises Ch 1 and Ch 2 inputs  
**Computed:** Balance Score derived from prior inputs  
**Key UX:** Show the user a unified picture of their value and weight measures together. This is a reflection moment, not a new input moment.

### Chapter 4 — Value & Weight in Creative Processes
**Sliders:** Hidden Value (1–10)  
**Computed:** Extended Value (adds Hidden Value to the picture)  
**Key UX:** Introduce the concept that not all value is visible. The contextual note here should feel particularly resonant for the creative professional audience.

### Chapter 5 — Mathematics of Fact
**Sliders:** Subjective Factor (1.0–2.0), Adaptability Factor (1–10), Resistance Factor (1–10), Tension Level (1–10), Resolution Level (1–10)  
**Computed:** ECF = Adaptability ÷ Resistance; UM Number = (IV × PV) × Weight × SF; DIC = (Tension × SF) ÷ (Resolution × SF)  
**Key UX:** This is the computational heart of the tool. Show all three equations live. The Subjective Factor slider should feel special — its narrow 1.0–2.0 range is intentional and meaningful.

### Chapter 6 — Practical Applications
**Inputs:** Cognitive Dissonance slider (1–10), Decision Type toggle (momentary / sustained)  
**Computed:** Adjusted weight based on decision type  
**Key UX:** The toggle between momentary and sustained should visually shift something in the chapter display, showing that the type of decision changes how inputs are weighted.

### Chapter 7 — Building a Personal System
**Inputs:** Life Season selector (5 stages: Early Career · Building · Peak · Transition · Legacy)  
**Computed:** Seasonal weight adjustment applied to prior inputs  
**Key UX:** Life Season is the only non-numerical input in the whole tool. Its five stages should feel significant and considered. The chapter should show how the selected season re-contextualises earlier measures.

### Chapter 8 — Measuring Growth & Success
**Sliders:** Balance Satisfaction (1–10), Personal Satisfaction (1–10), Self-Alignment (1–10)  
**Computed:** Growth Score average; final composite before Decree Score  
**Key UX:** This chapter closes the journey. Tone of contextual notes should shift — more reflective, less analytical.

---

## 8. Output screen specifications

### Decree Score
- A single number 0–100
- Computed as a weighted composite across all phase inputs
- Displayed large (serif, prominent)
- Formula weighting (proposed):
  - Foundation (Ch 1–3): 30%
  - Equations (Ch 4–5): 30%
  - Application (Ch 6–7): 20%
  - Growth (Ch 8): 20%

### Phase breakdown
- Five phase scores displayed visually
- Each phase score shown as a labelled bar or number
- Accent colour per phase

### AI-generated reflection
- **Method: pre-filled templates** — no API call required
- Four paragraphs assembled client-side from a conditional template bank
- Each paragraph has 2–3 variants selected by branching on computed values (Value Gap, ECF, Self-Alignment, dominant weight)
- User's actual slider values and computed results are slotted directly into the prose via token replacement (`{iv}`, `{ecf}`, `{project}`, etc.)
- Result is instantaneous, works offline, and feels personal because it references real numbers
- All prose written in the philosophical voice of the framework

---

## 9. Design requirements

| Requirement | Specification |
|-------------|---------------|
| Background | #0D0B09 (near-black warm) |
| Aesthetic | Dark editorial — moody, immersive, typographically led |
| Chapter titles | var(--font-serif), 34–36px, weight 400 |
| Slider design | 2px track, 18px thumb, accent colour per phase |
| Slider labels | Book term (14px/500) + plain subtitle (12px/muted) |
| Computation zone | Accent bg at 6% + accent border at 20% |
| Contextual notes | Left-border accent, 12px, dynamic per slider state |
| Navigation | Minimal buttons + 8 progress dots |
| Mobile min-width | 375px |
| Touch targets | 44px minimum for slider thumbs |

---

## 10. Technical requirements

| Requirement | Specification |
|-------------|---------------|
| Delivery format | Single-file HTML/CSS/JS artifact |
| Summary method | Pre-filled templates, client-side, no API |
| Persistence | `window.storage` API (not localStorage) |
| Dependencies | None (no external JS libraries) |
| Number formatting | All displayed numbers rounded; `.toFixed(1)` for ratios |
| Responsive | Mobile-first, tested at 375px and 680px |
| No `position: fixed` | All layout in normal document flow |

---

## 11. Out of scope (v1.0)

- User accounts or authentication
- Server-side storage or database
- Multi-user or collaborative sessions
- Localisation or translation
- Analytics or usage tracking
- Integration with external tools (Notion, Figma, etc.)
- The CPF (Cross-Pollination Factor) from Ch 5 — requires a multi-element input model that is out of scope for v1.0

---

## 12. Open questions

| # | Question | Owner | Priority |
|---|----------|-------|----------|
| 1 | What is the exact weighting formula for the Decree Score? The proposed weighting (30/30/20/20) needs validation. | Design | P0 |
| 2 | Should Ch 3 (Balance) show only synthesised data from Ch 1–2, or also allow users to revise earlier inputs? | Product | P0 |
| 3 | How many template variants per paragraph are enough before the summary starts feeling repetitive across sessions? Proposed minimum: 3 variants per paragraph (9 paragraphs × 3 = 27 template strings total). | Content | P0 |
| 4 | Should contextual notes (per chapter) use the same branching template system as the final summary, or be fully pre-written strings? | Product | P1 |
| 5 | What defines "completion" for unlocking free-explore mode — reaching the output screen, or explicitly saving a session? | Product | P1 |
| 6 | Should the Life Season selector influence how prior chapter inputs are re-displayed, or only affect the final score? | Design | P1 |

---

## 13. Success criteria

The tool is successful when:
- A first-time user completes all 8 chapters and reaches the output screen in a single session
- The AI-generated reflection feels personally relevant and grounded in the framework's language
- A returning user uses free-explore mode to revisit and adjust specific chapters
- The tool reads and feels like a natural extension of the written framework — not a separate product

The tool has failed if:
- Users feel the sliders are arbitrary or disconnected from meaningful insight
- The computed values feel opaque or unexplained
- The output reflection feels generic or could apply to anyone
- The aesthetic feels like a generic web app rather than something made for creative professionals
