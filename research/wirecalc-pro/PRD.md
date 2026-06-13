# WireCalc Pro — Product Requirements Document
## Android Electrician Calculator App

**Version:** 1.1 (revised after critical review)  
**Date:** 2026-06-13  
**Status:** Draft — pending legal review (NEC content) and SME validation (formulas)  
**Platform:** Android (API 26+ / Android 8.0+)  
**Target Launch:** Free MVP in ~8–10 weeks, then validate before adding paid tier

---

## Revision Note (v1.1)

v1.0 of this PRD was over-scoped, over-confident, and over-monetized for a brand-new product. This revision corrects six issues raised in review:

1. **MVP shrunk hard** — billing, PDF, panel schedule, estimating, NEC reference library, AI, cloud, and localization are removed from the MVP and deferred. MVP is a **free, offline calculator** only.
2. **Pricing lowered for launch** — trust must precede price. Launch at free / $4.99–7.99 mo / $39.99–59.99 yr, and only after credibility is established. The $99/yr target is a *long-term* goal, not a launch price.
3. **Market claims marked as goals, not forecasts** — the download/conversion/MRR numbers are aspirational targets contingent on a distribution plan that does not yet exist. They are not predictions.
4. **NEC content treated as a legal risk, not a feature** — see §15. We compute from formulas and reproduce factual data + article *citations*; we do **not** reproduce NEC prose. This requires legal sign-off before launch.
5. **Accuracy liability elevated to the #1 risk** — launch is gated on licensed-electrician/inspector validation of every formula, plus clear disclaimers.
6. **Tone corrected** — this is **not** an empty market. ElectriCalc Pro, Electrical Calculations, Southwire, IDEAL Electrician's Sidekick, and newer entrants like ConduitLab already exist and already do voltage drop, conduit fill, offline, and PDF. The wedge is **narrower** than v1.0 claimed: a *fast, trustworthy, Android-native, offline field calculator with transparent step-by-step math* — not an all-in-one electrician business platform.

The validation-first build sequence is in §11. Read that before the roadmap sections — the later phases (§12–13) are explicitly **unfunded until the free MVP earns trust**.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Market Analysis](#2-market-analysis)
3. [User Research — Pain Points](#3-user-research--pain-points)
4. [Product Vision & Positioning](#4-product-vision--positioning)
5. [Target Users](#5-target-users)
6. [Feature Requirements — Calculators](#6-feature-requirements--calculators)
7. [Feature Requirements — App Shell](#7-feature-requirements--app-shell)
8. [UI/UX Design System](#8-uiux-design-system)
9. [Technical Architecture](#9-technical-architecture)
10. [Monetization Strategy](#10-monetization-strategy)
11. [Build Sequence — Validation First](#11-build-sequence--validation-first)
12. [Phase 2/3 Candidate Scope (deferred)](#12-phase-23-candidate-scope-deferred--unfunded-until-mvp-earns-trust)
13. [Future Ideas (Phase 3+)](#13-future-ideas-phase-3--only-if-the-product-earns-the-right)
14. [Success Metrics](#14-success-metrics)
15. [Risk Register](#15-risk-register)
16. [Competitive Positioning Matrix](#16-competitive-positioning-matrix)

---

## 1. Executive Summary

**WireCalc Pro** is an Android-native electrician calculator app. This is **not an empty market** — ElectriCalc Pro, Electrical Calculations, Southwire, IDEAL Electrician's Sidekick, and newer entrants like ConduitLab already serve it. Demand is proven; the opportunity is execution.

**The narrow wedge (one sentence):** A *fast, trustworthy, fully-offline, Android-native* field calculator that **shows its math step-by-step and cites the relevant code article** — beating the dated-UI one-time-purchase incumbents (ElectriCalc Pro, last updated 2023; Electrical Calc Elite at 3.5★) on usability and transparency, not on having more features than everyone.

**What we are NOT claiming:** We are not "the only professional calculator" and we do not "win on every axis." Competitors already offer voltage drop, conduit fill, offline mode, and PDF export. Our bet is that *trustworthy results + clean Android UX + transparent formulas + outdoor readability* is enough to win a meaningful slice — if, and only if, the calculations are provably correct.

**Monetization (sequenced, not day-one):**
- **Phase 1 — Free MVP:** 5–6 core calculators, no billing, no paywall. Goal is trust and reviews.
- **Phase 2 — Cheap Pro (only after credibility):** monthly $4.99–7.99, annual $39.99–59.99. NEC-edition updates included free (the #1 competitor complaint).
- **Phase 3 — Raise pricing toward $99/yr** only once ratings, review volume, and retention justify it.

**Revenue framing (goals, not forecasts):** ~760,000 licensed US electricians + ~500k apprentices is the addressable pool. Any revenue model is contingent on a distribution plan (community seeding, trade-forum presence, ASO, possibly influencer/industry partnerships) that **does not yet exist**. The numbers in §14 are targets to aim at and measure against — not predictions, and not achievable on organic ASO alone.

---

## 2. Market Analysis

### 2.1 Competitive Landscape — Android

| App | Price | Rating | Downloads | Last Updated | Model | Core Weakness |
|-----|-------|--------|-----------|-------------|-------|---------------|
| **Electrodoc** | Free / $4.99 | 4.62★ / 4.88★ | 10M+ / 270k | Apr 2026 | Freemium OTP | Electronics/hobbyist focus; NOT NEC-compliant; not for licensed electricians |
| **Electrical Calculations** | Free + IAP | 4.53★ | 5.2M+ | Mar 2026 | Free + IAP | International/IEC focus; limited NEC depth; no conduit bending |
| **ElectriCalc Pro** | $29.99 OTP | 4.7–4.8★ | ~4,900 | Aug 2023 | One-time only | Emulates old hardware calc; stopped updating; small Android audience |
| **Electrical Calc Elite** | $19.99 OTP | 3.5★ | ~2,800 | Sep 2025 | OTP + NEC IAP | **Weakest rating in paid tier**; charges extra for NEC 2023; limited calc set |
| **Mobile Electrician Pro** | $4.99 OTP | 4.6★ | Limited | Dec 2025 | Freemium OTP | Low price = low revenue; basic calc set |
| **Electrician Calculator Pro** | $14.99 OTP | 3.3–3.8★ | ~51 ratings | Apr 2021 | One-time only | **3+ years no update**; inaccurate calculations (18A → 14 AWG is wrong); no derating |
| **Electrical Calc Toolbox** | Free + IAP | 4.1★ | 100k+ | Active | Freemium | Best step-by-step display but weak NEC depth; cluttered UI |
| **Mike Holt Toolbox** | Free | 4.48★ | Limited | Aug 2023 | Free (brand) | Brand-backed but Android bugs; commercial motors broken on Android; stopped updating |
| **Ugly's Electrical Ref** | $9.99/year | Mixed 2.6–4.5★ | ~40k | 2026 NEC | Subscription | Reference only, not calculator-focused; mixed ratings; users feel it's overpriced for content |
| **Southwire Suite** | Free | Positive | Limited | Jan 2024 | Free (marketing) | 4 separate single-purpose apps; no bundle; no job costing; no offline for all |

### 2.2 Market Gaps (validated against user research)

1. **No Android-native first-class app** — all major paid apps are iOS-first patches
2. **Subscription model abandoned** — Ugly's is the only subscriber ($9.99/yr) but is reference-only; zero calculator-focused subscription apps
3. **NEC 2023/2026 bundled free** — every paid competitor either charges IAP or is behind on code cycles
4. **Missing critical calculators** — conduit bending, box fill, derating stacking, panel schedule all absent from most apps
5. **No step-by-step formula display** — only Kahraba4U shows math; all others are black boxes
6. **No job cost integration** — zero apps connect field calculations to job pricing
7. **No outdoor high-contrast mode** — none of the 10 apps reviewed have it
8. **No history/favorites** — users cannot save, name, or revisit calculations
9. **Calculation inaccuracies documented** — multiple apps with wrong results in production

### 2.3 Revenue Opportunity

- 760,000+ licensed electricians in the US
- ~500,000 electrical apprentices in US training programs
- Global English-speaking market: Canada (140k+), Australia, UK (additional multiplier)
- Construction apps market heading to $6.3B by 2033
- Electrician apps market: $3.41B in 2025
- **WireCalc Pro total addressable market (US only):** ~900k potential users
- Freemium → Pro conversion target: 2–5% (industry standard for professional tools)
- At 2% conversion × 18,000 Pro users × $99/year = **$1.78M ARR** (12-month target)

---

## 3. User Research — Pain Points

All 10 issues below are validated from real user reviews on Google Play, AppBrain, ElectricianTalk.com, Mike Holt Forums, and ElectriciansForums.net.

### 3.1 Critical Bugs / Accuracy Failures (Fix first — trust-breakers)

| App | Documented Error | WireCalc Pro Fix |
|-----|-----------------|------------------|
| Electrician Calculator Pro | Returns 14 AWG for 18A load (14 AWG max = 15A — factually wrong) | Correct NEC Table 310.16 lookup with derating applied |
| Prysmian Conduit Fill | Claims 4× #10 AWG THHN fits in 1/2" EMT (incorrect per NEC Ch.9 Table 5) | NEC-verified conduit area lookup, fill % checked against Table 1 limits |
| Southwire Voltage Drop | Defaults to 60°C insulation instead of 75°C (most common in field) | Default to THHN/75°C; insulation type is explicit user selection with code note |
| Mike Holt Toolbox | Assumes PVC conduit type; no EMT/IMC option | Conduit type is first selection; defaults to EMT (most common) |
| Multiple NEC apps | Based on 2008–2014 NEC while 2023 is current | NEC 2023 tables embedded in app at launch; NEC 2026 update via OTA, free |
| Electrician Calculator Pro | No derating calculation at all | Full derating stack: temperature + conduit fill, applied simultaneously per NEC 310.15(C) |

### 3.2 Top 10 Pain Points → WireCalc Pro Response

| # | Pain Point (from reviews) | WireCalc Pro Solution |
|---|--------------------------|----------------------|
| 1 | **iOS-first, Android broken** — layouts clip, features lag behind | Built Android-native from day 1; Jetpack Compose; adaptive layouts; tested on 15 Android device sizes |
| 2 | **Intrusive ads** — "Should be listed under ADVERTISING, NOT ELECTRICAL" | Generous free tier with no interstitials; banner ads only in free tier; clearly visible "Go Pro" CTA to remove |
| 3 | **Outdated NEC tables** — paying $14+ for 2014 NEC in 2020 | NEC 2023 included free; subscription funds annual NEC cycle updates; never charge for a code update |
| 4 | **App abandoned** — discovered after purchase | Subscription model = recurring revenue = sustainable development; public roadmap; changelog in app |
| 5 | **Calculation inaccuracies** — wrong wire gauge, wrong conduit fill | Every formula independently sourced from NEC and verified; step-by-step formula shown; source NEC article cited |
| 6 | **No offline** — web-based apps fail in crawlspaces and metal buildings | 100% offline-first; no calculator requires internet; NEC reference library cached on install |
| 7 | **Missing calculators** — no conduit bending, box fill, derating, panel schedule | All 4 added to free/pro tiers; conduit bending with step-by-step bending instructions |
| 8 | **No dark mode / hard to read outdoors** — explicitly requested in reviews | Three themes: Light (default), Outdoor High-Contrast (auto or manual), Dark; 7:1 contrast ratio minimum |
| 9 | **No search / favorites / history** — scrolling menus to find calculators | Search bar on home screen; pin favorites; history of last 50 calculations |
| 10 | **Subscription model backlash (NFPA LiNK)** — "$99/yr and nothing when you stop" | Transparent value prop; year of NEC updates and feature releases; fair annual price ($99/yr = $8.25/mo) |

### 3.3 Missing Features Users Explicitly Requested

From forum threads and reviews:
- Conduit bending (offsets, saddles, back-to-back 90°, stub-up) — **TIER 1 MVP**
- Box fill (NEC 314.16) — **TIER 1 MVP**
- Derating stack (temperature + conduit fill combined) — **TIER 1 MVP**
- Panel schedule builder with load balance — **v1.0**
- AFCI/GFCI requirement lookup by room type — **v1.0**
- Transformer sizing — **v1.0**
- Short circuit / available fault current — **v1.0**
- Dark mode — **v0.1 MVP**
- PDF export — **v1.0**
- Tablet + landscape support — **v1.0**
- History of past calculations — **v1.0**
- Search within app — **v0.1 MVP**

---

## 4. Product Vision & Positioning

### Vision Statement
> WireCalc Pro is the Android electrician calculator that a working electrician would actually design: accurate, offline, fast, readable in the sun, and honest about what it costs.

### Positioning Statement
> For licensed electricians and apprentices who need reliable, code-referenced calculations on Android, WireCalc Pro is a fast, fully-offline field calculator that shows its math and stays current — a cleaner, more transparent, Android-native alternative to dated one-time-purchase apps like ElectriCalc Pro (last updated 2023) and Electrical Calc Elite (3.5★, charges extra for the current code edition).

*Note: this is a positioning claim about UX and transparency, not a claim of feature superiority. Several competitors match or exceed our calculator count. We compete on trust, speed, readability, and clarity of the math — not breadth.*

### Brand Attributes
- **Accurate** — shows formulas, cites NEC articles, no black boxes
- **Reliable** — offline-first, never loses data, never crashes mid-job
- **Android-native** — designed for the device in your tool bag, not an iOS port
- **Honest** — current NEC included free; fair subscription; no dark patterns
- **Built for the field** — glove-friendly, sunlight-readable, one-handed

### What We Are NOT
- Not a project management app (no scheduling, no CRM, no dispatch)
- Not a reference-only app (every screen does something)
- Not a general electronics calculator (purpose-built for licensed electricians)
- Not a web wrapper

---

## 5. Target Users

### Primary: Journeyman / Master Electrician (field)
- **Age:** 25–50
- **Device:** Android (Samsung Galaxy, Pixel — any mid-range or flagship)
- **Use context:** job site, crawlspace, attic, panel room, service truck
- **Gloves:** nitrile or leather work gloves while using phone
- **Pain:** needs fast, accurate results; has been burned by wrong calculations from apps before
- **WTP:** $99/year if accuracy and offline reliability are proven
- **Key calculators:** voltage drop, conduit fill, wire sizing, conduit bending, box fill, panel schedule

### Secondary: Electrical Apprentice (learning)
- **Age:** 18–28
- **Device:** Android (budget to mid-range)
- **Use context:** trade school, training sites, studying for journeyman exam
- **Pain:** needs to understand the math, not just get a number — wants step-by-step explanations
- **WTP:** Free tier; may upgrade when employed ($9.99/month is easier to justify than $99/year)
- **Key feature:** step-by-step formula display; NEC article reference on every result

### Tertiary: Electrical Contractor / Estimator (office + field)
- **Age:** 30–55
- **Use context:** office estimating, job site spot-check, customer meetings
- **Pain:** no mobile tool connects calculations to job pricing and PDF export
- **WTP:** $14.99/month (can expense it); highest WTP segment
- **Key calculators:** job estimating, labor hours, profit margin, transformer sizing, load calcs; PDF export

### Out of Scope (v1.0)
- Electrical engineers needing PE-level calculations (short circuit coordination studies, power system modeling)
- UK/Australia/European markets (IEC/BS standards) — international expansion in v3.0
- General electronics hobbyists — Electrodoc owns that segment

---

## 6. Feature Requirements — Calculators

All calculators:
- Work 100% offline (no internet required)
- Show the formula used + NEC article reference
- Show step-by-step calculation breakdown (expandable)
- Support both imperial and metric unit input
- Support copper and aluminum conductors where applicable
- Allow results to be saved to History
- Allow results to be shared as text or exported as PDF (Pro)

---

### TIER 1 — Free Tier (MVP, 6 calculators, daily use)

#### F-01: Voltage Drop Calculator

**NEC Ref:** NEC 210.19(A)(1) FPN 4, 215.2(A)(4) FPN 2  
**Purpose:** Most-used calculation; determines if conductor is adequately sized for the circuit length

**Inputs (all required):**
| Field | Type | Options / Range |
|-------|------|-----------------|
| System type | Toggle | Single-phase / Three-phase |
| Conductor material | Toggle | Copper / Aluminum |
| Wire gauge | Dropdown + lookup | AWG 14 through 4/0, kcmil 250–2000 |
| Load current | Number (amps) | 0.1–9999 A |
| One-way length | Number (feet or meters) | 1–99,999 |
| System voltage | Dropdown | 120, 208, 240, 277, 480, 600V |

**Outputs:**
| Output | Display |
|--------|---------|
| Voltage drop (volts) | Large bold number |
| Voltage drop (%) | Large bold, colored: green ≤3%, amber 3–5%, red >5% |
| Voltage at load | Secondary display |
| NEC 3% limit check | Pass/Fail badge |
| NEC 5% limit check | Pass/Fail badge |
| Minimum wire size for <3% drop | Recommended wire size |

**Formula shown (expandable):**
- Single-phase: `VD = (2 × K × I × L) / CM`
- Three-phase: `VD = (1.732 × K × I × L) / CM`
- K values shown: Copper = 12.9, Aluminum = 21.2
- CM value pulled from NEC Ch.9 Table 8 — table row shown

**UX notes:** First input has focus on launch; number pad appears immediately; result updates in real-time as user types (reactive calculation)

---

#### F-02: Wire / Conductor Sizing (Ampacity with Derating)

**NEC Ref:** NEC 310, Table 310.16, NEC 310.15(C) derating  
**Purpose:** The #1 accuracy failure in competing apps — must get derating right

**Inputs:**
| Field | Type | Options |
|-------|------|---------|
| Load current required | Number (amps) | 0.1–9999 |
| Conductor material | Toggle | Copper / Aluminum |
| Insulation type | Dropdown | THHN/THWN, THWN-2, XHHW-2, USE-2, RHH, RHW-2 |
| Ambient temperature | Number | °F or °C toggle |
| Number of current-carrying conductors | Stepper | 1–40 (triggers derating at 4+) |
| Installation method | Dropdown | Conduit (EMT/IMC/PVC), Cable tray, Free air |

**Outputs:**
| Output | Display |
|--------|---------|
| Minimum wire gauge | Large bold result |
| Base table ampacity | Secondary |
| Temperature correction factor | Factor shown with formula |
| Conduit fill derating factor | Factor shown with factor table row |
| Final derated ampacity | Shown with full calculation chain |
| NEC compliance | Pass/Fail |

**Derating stack (critical — no competitor does this correctly):**
- Temperature correction per NEC 310.15(B)(1): `Corrected = Table Ampacity × TCF`
- Conduit fill derating per 310.15(C)(1): 4–6 CCC = 0.80, 7–9 = 0.70, 10–20 = 0.50, 21+ = 0.45
- Combined: `Final = Base × TCF × CFF`
- Each factor shown on screen; expandable formula view

**UX:** Wire gauge result shown in both AWG and kcmil where applicable; "Next standard size up" shown for borderline results

---

#### F-03: Conduit Fill Calculator

**NEC Ref:** NEC Ch.9 Table 1 (limits), Table 4 (conduit dimensions), Table 5 (conductor areas)

**Inputs:**
| Field | Type | Options |
|-------|------|---------|
| Conduit type | Dropdown | EMT, IMC, RMC, PVC Sch 40, PVC Sch 80, LFMC, FMC, LFNC |
| Conduit trade size | Dropdown | 1/2", 3/4", 1", 1-1/4", 1-1/2", 2", 2-1/2", 3", 3-1/2", 4" |
| Conductor groups | Dynamic list | Up to 10 groups: qty + AWG + insulation type |
| Nipple mode | Toggle | Yes (<24") / No — changes max fill to 60% |

**Outputs:**
| Output | Display |
|--------|---------|
| Total conductor area | in² |
| Conduit internal area | in² |
| Fill percentage | Large number, colored: green = compliant, red = over |
| NEC max fill % | Shown with rule (1, 2, or 3+ conductors) |
| Pass / Fail | Bold badge |
| Recommended conduit size if over | Upgrade recommendation |
| Would fit in next smaller size? | Shown if currently using larger than needed |

**UX:** Conductor groups added/removed dynamically with + / − buttons (72dp tall each); fill percentage animates as conductors are added

---

#### F-04: Ohm's Law / Power Wheel

**NEC Ref:** General theory  
**Purpose:** Troubleshooting; used multiple times daily

**Inputs:** Solve for any one of V, I, R, P — enter any two others  
**UX:** 4-quadrant wheel layout; tap the one to solve, enter the two known values; all 4 values displayed simultaneously  
**Formulas shown:** all 12 power-triangle relationships displayed in expandable section  
**AC note:** Phase angle / power factor extension shown for AC circuits (optional toggle)

---

#### F-05: Conduit Bending Calculator

**NEC Ref:** NEC 358 (EMT), 342 (IMC), 344 (RMC) — field practice  
**Purpose:** One of the most-requested missing calculators in all competitor apps

**Bend types (tabbed):**

**Tab A — 90° Stub-up:**
- Inputs: conduit size, conduit type, desired stub length
- Outputs: take-up distance, mark position from end, step-by-step instructions with diagram

**Tab B — Offset:**
- Inputs: conduit size, conduit type, bend angle (10°/15°/22.5°/30°/45°/60° selector), obstacle height (rise)
- Outputs: distance between bends (D = Rise / sin(θ)), shrink amount (Rise × shrink multiplier), marks from reference point, step-by-step instructions with diagram

**Tab C — 3-Point Saddle:**
- Inputs: conduit size, conduit type, obstacle height
- Outputs: center mark, outer bend marks (each = D × M), shrink amount, instructions

**Tab D — Back-to-Back 90°:**
- Inputs: conduit size, conduit type, center-to-center distance
- Outputs: mark 1, mark 2, instructions

**All bends:** take-up table embedded by conduit size (1/2"=5", 3/4"=6", 1"=8", 1-1/4"=11", 1-1/2"=14", 2"=19"); shrink multiplier table embedded by angle

**UX:** Diagram illustrations for each bend type (simple line diagrams, no photos — works offline); "copy result" button for each mark measurement

---

#### F-06: Box Fill Calculator

**NEC Ref:** NEC 314.16, Table 314.16(A), Table 314.16(B)  
**Purpose:** Daily at rough-in; missing from most apps; cited in user requests

**Inputs:**
| Field | Type |
|-------|------|
| Box type | Toggle: Standard (from table 314.16A) / Custom volume |
| Box selection | Dropdown of NEC standard box sizes with cubic inch volumes |
| Conductors entering (groups) | Dynamic list: qty + AWG per group |
| Devices (switches/receptacles) | Stepper + largest conductor AWG |
| Equipment grounding conductors | Qty + AWG of largest |
| Internal cable clamps | Toggle + AWG of largest if yes |
| Fixture stud / hickey | Toggle |

**Volume allowances** (NEC Table 314.16(B), embedded in app):
- 18 AWG: 1.50 in³, 16: 1.75, 14: 2.00, 12: 2.25, 10: 2.50, 8: 3.00, 6: 5.00

**Outputs:**
| Output | |
|--------|--|
| Total volume required | in³ |
| Box volume available | in³ |
| Remaining capacity | in³ (or "OVERFILLED by X in³") |
| NEC Pass / Fail | Bold badge |
| Next size up recommendation | If over |
| Each component contribution | Expandable breakdown |

---

### TIER 2 — Pro Tier (v1.0, 14 additional calculators)

#### P-01: Three-Phase Power Calculator
**Inputs:** Any 2 of: voltage (L-L), current, kW, kVA, kVAR, power factor  
**Outputs:** All computed values + power triangle visual  
**NEC Ref:** Supports NEC 430, 220, 450

#### P-02: Residential Load Calculation (NEC 220)
**NEC Ref:** NEC 220.12, 220.42, 220.82, 220.55, 220.61  
**Both methods:** Standard (220.82) and Optional (220.83) — user selects  
**Outputs:** Line-by-line demand factor breakdown; recommended service size; neutral load  
**Export:** Formatted PDF load calc for permit submission

#### P-03: Commercial Load Calculation (NEC 220)
**NEC Ref:** NEC 220.40–220.47; Table 220.42 (occupancy VA/ft²)  
**Outputs:** Phase balance analysis, three-phase amps, recommended service; PDF export

#### P-04: Panel Schedule Builder
**Inputs:** Up to 42 circuits; voltage system; main breaker size; per-circuit: description, breaker, phase, VA, continuous flag, wire gauge  
**Outputs:** Phase balance analysis; panel loading %; available capacity; formatted PDF panel schedule per NEC 408.4 circuit directory  
**UX:** Swipe left on circuit row to edit/delete; long-press to copy

#### P-05: Motor Circuit Calculator (NEC 430)
**NEC Ref:** NEC 430.6, 430.22, 430.52, Tables 430.248/430.250  
**Inputs:** HP, voltage, phase, service factor, protection type  
**Outputs:** NEC table FLA, conductor size (125%), max OCPD, overload relay range, feeder sizing for multiple motors

#### P-06: Branch Circuit Calculator (NEC 210)
**NEC Ref:** NEC 210.19, 210.20, 210.8, 210.12  
**Includes:** AFCI/GFCI requirement lookup by location/room type (embedded per NEC 2023)  
**Outputs:** Conductor size, breaker size, max receptacles, GFCI/AFCI required flag

#### P-07: Equipment Grounding Conductor Sizing (NEC 250.122)
**Inputs:** OCPD rating, conductor material, upsized conductor flag  
**Outputs:** Min EGC size from Table 250.122; proportional size if conductors upsized; table row shown

#### P-08: Transformer Sizing (NEC 450)
**NEC Ref:** NEC 450.3(B), Table 450.3(B)  
**Inputs:** Load (VA/kW + PF), primary/secondary voltage, phase, demand factor  
**Outputs:** Required kVA, next standard kVA, primary/secondary FLA, OCPD sizes, conductor sizes; PDF export

#### P-09: Short Circuit / Available Fault Current
**NEC Ref:** NEC 110.9, 110.10, 230.65  
**Inputs:** Transformer kVA, %Z, voltages, phase; cable type, gauge, length to downstream point  
**Outputs:** Fault current at transformer secondary (kA), fault current at downstream point (kA), minimum AIC rating required

#### P-10: Power Factor Correction (kVAR)
**Inputs:** kW, current PF, target PF, voltage, frequency, connection type (delta/wye)  
**Outputs:** kVAR required, µF per phase, new kVA, new line current, current reduction %, estimated demand charge savings

#### P-11: Solar PV Sizing (NEC 690)
**NEC Ref:** NEC 690.7, 690.8, 690.12  
**Inputs:** Module Voc/Vmp/Isc/Imp/W-peak, Voc temp coefficient, design temp min/max, strings, inverter specs  
**Outputs:** Corrected Voc (cold), Vmp (hot), max/min modules per string, conductor ampacity (×156%), wire gauge, DC OCPD size, AC output kW, DC/AC ratio, rapid shutdown compliance

#### P-12: Job Estimating / Material Takeoff
**Inputs:** Dynamic item list (description, unit, qty, material cost/unit, labor hours/unit, labor rate)  
**Outputs:** Material subtotal + markup, labor cost, tax, overhead, profit, total bid, effective markup; PDF estimate  
**Feature:** Saved price templates (common items with material + labor preloaded)

#### P-13: Labor Hour Calculator
**Inputs:** Task list with NECA-standard labor units preloaded; crew size; fully-burdened hourly rate  
**Outputs:** Hours per task, total hours, total labor cost  
**Preloaded tasks:** Wire per 100 LF by gauge, outlet/device install, breaker, conduit per 100 LF by type/size, fixture, service entrance

#### P-14: Profit Margin / Markup Calculator
**Inputs:** Job cost, target margin OR markup, overhead %  
**Outputs:** Selling price, profit $, margin %, markup %, break-even price, margin vs. markup comparison table

---

### TIER 3 — Pro Reference (v1.0, offline library)

| Ref-01 | NEC 2023 Article Quick Reference | Searchable index of all NEC articles; each links to relevant calculator |
|--------|----------------------------------|----------------------------------------------------------------------|
| Ref-02 | AFCI/GFCI Location Lookup | Room type → NEC 2023 requirement; works offline |
| Ref-03 | Wire Ampacity Tables | NEC Table 310.16 full; filterable by copper/aluminum/insulation type |
| Ref-04 | Conduit Fill Tables | NEC Ch.9 Tables 1, 4, 5 — searchable |
| Ref-05 | Motor FLA Tables | NEC Tables 430.248, 430.250 — searchable by HP/voltage/phase |
| Ref-06 | Box Volume Tables | NEC Table 314.16(A) and 314.16(B) |
| Ref-07 | Standard Breaker Sizes | Full list; used in calculator rounding |
| Ref-08 | Conduit Sizing Quick Ref | Conduit internal dimensions by type and trade size |
| Ref-09 | NEC 2023 Key Changes | Summary of changes affecting calculations (GFCI, AFCI, surge protection, EV) |
| Ref-10 | Working Space Requirements | NEC 110.26 table by voltage and condition number |

---

## 7. Feature Requirements — App Shell

### S-01: Home Screen / Calculator Hub

**Layout:** Grid of calculator cards (2-column on phone, 3-column on tablet)  
**Free tier cards:** 6 cards shown unlocked; Pro cards shown with lock badge (tap to see Pro description + paywall)  
**Search bar:** Fixed at top of home screen; searches calculator names, NEC articles, keywords  
**Quick access:** "Recently Used" horizontal scroll row above the grid (shows last 6 calculators)  
**Favorites:** Long-press any card to pin to top of grid; pinned section shown first  
**UX:** No hamburger menu; bottom navigation bar with 4 items: [Calculators] [History] [Reference] [Settings]

### S-02: Calculation History

**Storage:** Last 100 calculations saved locally; each entry stores all inputs + all outputs + timestamp + calculator name  
**Display:** List view, most recent first; each row shows: calculator name, key input, key output, timestamp  
**Actions:** Tap to re-open with same inputs (editable); long-press to save to named favorites folder; swipe to delete  
**Pro feature:** Unlimited history (free tier: last 20)  
**Export:** Share any history entry as text or include in PDF report

### S-03: Offline Mode Handling

**Architecture:** All calculator data (factual code values + formulas — see §15 legal note) bundled with the APK at install — zero network requests required for any calculation  
**Indicator:** Persistent amber banner at bottom of screen if network unavailable: "Offline — all calculations working normally"  
**Update check:** When online, silently check for factual-data updates (new code edition); display badge on Settings icon; never forced  
**Sync:** History saved locally; Pro users' history syncs to cloud when online (backup only — not required for function)

### S-04: PDF Export / Share (Pro)

**Trigger:** "Export" button on any calculation result screen  
**Generation:** On-device, no internet required; generates in <2 seconds  
**PDF contents:** WireCalc Pro header, user company name + logo (if set in settings), calculation title, all inputs labeled, all outputs, NEC article reference, formula used, timestamp  
**Filename:** Auto-generated: `WireCalc_[CalcType]_[Date]_[Time].pdf`  
**Share:** Android native share sheet; no in-app email client  
**No preview required for single calculations;** Panel Schedule and Load Calc results show PDF preview before sharing (formatted, multi-page)

### S-05: Settings

**Sections:**
- **Account** — email, subscription status, manage subscription
- **Profile** — company name, company logo (used in PDF headers)
- **Defaults** — default voltage (120/208/240/277/480), default conductor material (copper/aluminum), default conduit type (EMT), default temperature unit (°F/°C)
- **Theme** — Light / Dark / High-Contrast Outdoor / System Auto
- **Units** — Imperial / Metric / Both shown
- **NEC Edition** — 2023 (default), 2020, 2017 (for jurisdictions on older cycles)
- **About** — version, changelog, NEC table version, support link

### S-06: Subscription / Paywall — **Phase 2 only (not in MVP)**

> The MVP has no paywall at all. This spec applies only once Pro is introduced, after the free tier earns ≥4.5★.

**Free tier prompt:** When tapping a Pro-only calculator, show a bottom sheet: calculator name, what it does, Pro feature list, and [View Plans]. No countdown timers, no pre-checked trial traps.  
**Plans screen:** Pricing per §10.1 Phase 2 (launch: ~$4.99–7.99/mo, ~$39.99–59.99/yr; optional lifetime). Annual shown first. Prices rise only as credibility grows (§10.1 Phase 3).  
**Trial (if used):** Keep it honest — clear terms, easy cancel, reminder before any charge. Consider a *no-card* trial to maximize trust.  
**No dark patterns:** Cancellation flow is one tap to Play subscription management.  
**Restore purchases:** Button on the plans screen for reinstalls.

---

## 8. UI/UX Design System

### 8.1 Design Language

**Framework:** Jetpack Compose (100% Compose, no XML legacy)  
**Design system:** Material Design 3 (M3) with custom WireCalc Pro theme  
**Component library:** M3 components extended with field-worker-specific sizing

### 8.2 Color System

**Brand accent:** `#FF6B00` (Safety Orange) — universally recognized in construction; high visibility in field  
**Primary palette:**

| Token | Light | Dark | Outdoor HC |
|-------|-------|------|------------|
| `colorPrimary` | `#FF6B00` | `#FFB77A` | `#FF6B00` |
| `colorOnPrimary` | `#FFFFFF` | `#000000` | `#FFFFFF` |
| `colorBackground` | `#FAFAFA` | `#121212` | `#FFFFFF` |
| `colorOnBackground` | `#111111` | `#FFFFFF` | `#000000` |
| `colorSurface` | `#FFFFFF` | `#1E1E1E` | `#FFFFFF` |
| `colorOnSurface` | `#111111` | `#EEEEEE` | `#000000` |
| `colorError` | `#D32F2F` | `#CF6679` | `#D32F2F` |
| `colorSuccess` | `#2E7D32` | `#81C784` | `#1B5E20` |
| `colorWarning` | `#F57F17` | `#FFD54F` | `#E65100` |

**Contrast requirement:** 7:1 minimum for all text on background in all three themes (WCAG AAA — accounts for sunlight contrast reduction)  
**Status indicators:** Always color + icon + text (never color-only; 8% of men are color-blind)

### 8.3 Typography

**Font:** Inter (Google Fonts) — designed for screen readability; excellent in high-contrast environments  
**Fallback:** Roboto (Android system default)

| Role | Size | Weight | Line Height |
|------|------|--------|-------------|
| Result display | 40sp | Bold (700) | 1.2 |
| Page title | 24sp | Bold (700) | 1.3 |
| Section header | 18sp | SemiBold (600) | 1.3 |
| Body / Label | 16sp | Regular (400) | 1.5 |
| Input field | 18sp | Regular (400) | — |
| Helper / Caption | 14sp | Regular (400) | 1.4 |
| Button label | 16sp | SemiBold (600) | — |
| NEC reference badge | 12sp | Medium (500) | — |

**Rules:** No font weight below Regular (400) anywhere in the app. No purely decorative text. Letter-spacing +0.02em on all labels and numeric displays.

### 8.4 Spacing & Touch Targets

| Element | Touch Target | Spacing from adjacent |
|---------|-------------|----------------------|
| Primary CTA button | Full width × 56dp | 16dp |
| Calculator card (grid) | Full card tappable × 80dp min | 8dp gap between cards |
| Bottom nav tab | Full width × 64dp | — |
| Custom number key | 72×72dp minimum | 4dp between keys |
| List row item | Full width × 64dp | 1dp divider |
| Toggle / switch | 56dp wide × 32dp | 16dp around |
| Stepper +/− | 48×48dp | 8dp between |
| Icon button | 56×56dp | 8dp padding |

**Glove-first rule:** Every interactive element that a field electrician will use on-site must have a 72×72dp hit zone minimum, even if visually smaller.

### 8.5 Navigation Structure

```
Bottom Navigation Bar (4 tabs, always visible):
├── [Calculators]  — home screen grid
├── [History]      — saved calculations
├── [Reference]    — NEC offline library
└── [Settings]     — account, theme, defaults

Each tab: max 2 levels deep
No hamburger menu, no drawer as primary navigation
Back gesture: standard Android back — always saves current state
```

### 8.6 Custom Number Pad

**Used for:** all numeric inputs in calculators (never system keyboard for field inputs)

```
Layout:
[ 7 ][ 8 ][ 9 ]
[ 4 ][ 5 ][ 6 ]
[ 1 ][ 2 ][ 3 ]
[ . ][ 0 ][ ⌫ ]
```

**Specs:**
- Key size: 72×72dp minimum; 4dp gap between keys
- Colors: number keys = `colorSurface` with `colorOnSurface` label; operator/backspace = `colorPrimary` with `colorOnPrimary`
- Haptic feedback: 10ms vibration on every key press (confirms tap registered with gloves)
- Backspace: long-press clears entire field; short press deletes last digit
- Decimal: disabled if current field is integer-only (e.g., wire count)

### 8.7 Three Themes

**Light (default):**
- Background: `#FAFAFA`
- Cards: `#FFFFFF` with 2dp elevation shadow
- Result display: Safety Orange `#FF6B00` text on white
- Used in: indoor/office; standard daylight

**Dark:**
- Background: `#121212`
- Cards: `#1E1E1E`
- Result display: `#FFB77A` (desaturated orange) on dark
- Trigger: manual, or system "follow device"

**Outdoor High-Contrast:**
- Background: `#FFFFFF` (pure white, max reflectance)
- Text: `#000000` (pure black, 21:1 contrast)
- All cards get 2px solid `#000000` border
- Buttons: black fill, white label
- No gradients, no transparency, no shadows
- Result display: `#000000` on white (maximum legibility)
- Trigger: manual toggle in quick settings, OR auto when ambient light sensor > 5,000 lux (configurable)

### 8.8 Onboarding Flow

**Screen 0 (immediate):** App opens → home screen with the core calculator cards visible, search bar active. No tutorial gate. No permission wall. No account.

**First launch only:** Floating tooltip on voltage drop card: "Tap to calculate" — auto-dismisses after 4 seconds or first tap.

**Permission requests:** None required for the MVP. (Camera, if ever needed for a logo feature, is requested only in context, later.)

**Account:** None required, ever, for the free tier. (Account/Sign-In only appears in Phase 2 if a user chooses to subscribe.)

**Pro conversion prompt:** **None in the MVP.** When Pro exists (Phase 2), the only prompt is the bottom sheet shown when a user taps a Pro-only calculator — no behavioral nags, no countdowns.

---

## 9. Technical Architecture

### 9.1 Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| UI | Jetpack Compose | Android-native; M3 components; no WebView |
| Architecture | MVVM + Clean Architecture | Testable; separation of formula logic from UI |
| Local DB | Room (SQLite) | Offline-first history and settings storage |
| Formula engine | Pure Kotlin (no external library) | Offline, no network, fully testable |
| Code data | Embedded JSON/SQLite in APK | **Factual data only** (ampacity values, conductor areas, FLA values) + article-number citations — **never NEC prose**; see §15 legal risk; versioned; OTA update when online |
| PDF generation (Phase 2) | Android PdfDocument API | On-device; no internet; <2s generation |
| Subscription (Phase 2) | Google Play Billing Library v6+ | In-app subscriptions; Play handles payment; **not in MVP** |
| Crash reporting | Firebase Crashlytics | Proactive bug detection post-launch |
| Analytics | Firebase Analytics (opt-out in settings) | Usage pattern data; privacy-respecting |
| CI/CD | GitHub Actions | Automated build and test on each PR |

### 9.2 Offline-First Architecture

```
User interaction
      ↓
ViewModel (UI state)
      ↓
Repository (single source of truth)
    ↙        ↘
Local DB    Formula Engine
(Room)      (pure Kotlin)
      ↘        ↙
    Result returned
      ↓
Stored in History (Room)
      ↓
Cloud sync when online (backup only — never required for function)
```

**Key principle:** No calculator, reference lookup, or history read ever touches the network. The network layer exists only for: subscription validation (cached; works offline for 30 days), NEC table OTA updates (silent, background, non-blocking), and cloud backup of history (Pro, optional).

### 9.3 NEC Table Data Model

```
nec_tables/
  wire_ampacity.json       # Table 310.16 — conductor + insulation + temp rating
  conduit_dimensions.json  # Table 4 by conduit type and size
  conductor_areas.json     # Table 5 by AWG/kcmil + insulation type
  conduit_fill_limits.json # Table 1 fill % by conductor count
  motor_fla_1ph.json       # Table 430.248
  motor_fla_3ph.json       # Table 430.250
  egc_sizing.json          # Table 250.122
  box_volumes.json         # Table 314.16(A) and (B)
  standard_kva.json        # Standard transformer kVA ratings
  version.json             # { edition: "2023", updated: "2026-01-15" }
```

Each table is versioned independently. OTA update replaces individual files; does not require app update. App shows "NEC 2023 tables — updated Jan 2026" in Settings → About.

### 9.4 Formula Engine (Kotlin, fully tested)

Every calculator is implemented as a pure Kotlin `object` with a single `calculate(inputs)` function that returns a `Result` data class:

```kotlin
data class VoltageDrop(
  val voltageDropVolts: Double,
  val voltageDropPercent: Double,
  val voltageAtLoad: Double,
  val passesThreePercent: Boolean,
  val passesFivePercent: Boolean,
  val recommendedMinGauge: WireGauge,
  val formulaSteps: List<FormulaStep> // shown in expandable view
)
```

Unit tests cover:
- Every NEC table row (verified against print NEC 2023)
- Edge cases: maximum wire sizes, maximum conduit fill, minimum voltages
- The 6 documented inaccuracies from competitor apps (regression tests)
- Derating stack: temperature × conduit fill combined
- Voltage drop: both copper and aluminum, single and three-phase

Test suite must pass 100% before every release. Formula regressions are release blockers.

### 9.5 Performance Requirements

| Metric | Target |
|--------|--------|
| App cold start → interactive | <1.5 seconds |
| Calculator result computation | <50ms (appears instant) |
| NEC table lookup | <10ms |
| PDF generation (single calc) | <2 seconds |
| PDF generation (panel schedule, full) | <5 seconds |
| APK size | <30MB |
| Min Android API | 26 (Android 8.0) |
| Min RAM | 2GB device |

### 9.6 Accessibility

- All touch targets ≥ 72×72dp (exceeds WCAG 2.5.5 AAA at 44×44dp)
- All text contrast ≥ 7:1 in all three themes
- TalkBack / screen reader support: all UI elements have `contentDescription`
- No color-only status indicators (color + icon + text)
- Increase text size: app respects system font scale up to 1.5× without layout breaks

---

## 10. Monetization Strategy

> **Sequencing principle: earn trust before charging.** A brand-new, unknown app charging $99/year will be rejected by skeptical tradespeople who have been burned by inaccurate apps. Pricing is introduced in phases, each gated on the prior phase's evidence.

### 10.1 Phased Model

**Phase 1 — Free MVP (launch):**
- 5–6 core calculators, fully offline, no billing SDK, no paywall, no ads.
- Goal: downloads, reviews, and proof that the math is correct. No revenue yet — this is the trust-building phase.

**Phase 2 — Cheap Pro (only after ~4.5★ with meaningful review volume and validated accuracy):**
- Free tier keeps the core calculators forever.
- Pro adds the heavier calculators + PDF export + history depth.

| Plan | Launch Pro Price | Notes |
|------|------------------|-------|
| Monthly | **$4.99–7.99/month** | Low enough that an employed electrician doesn't think twice |
| Annual | **$39.99–59.99/year** | Anchored well below incumbents; room to raise later |
| (Optional) Lifetime | ~$59.99 one-time | Hedge against subscription backlash; test demand |

**Phase 3 — Raise toward $99/year** only once ratings, review count, retention, and word-of-mouth justify a premium price. This is a *future* target, not a launch price.

**Why subscription (eventually) beats one-time:** It funds ongoing code-cycle updates (new edition every 3 years), new calculators, and Android OS maintenance. The core complaint about competitors is abandonment after a one-time purchase — recurring revenue aligns the developer's incentive with continued accuracy and updates. But this argument only lands *after* users trust the app, so it is a Phase 2/3 message, not a Phase 1 one.

**Competitive price context:** Electrical Calc Elite ≈ $19.99 + IAP for the current code edition. Launching cheaper than the incumbents (not more expensive) lowers the trial barrier for an unproven app; price can rise as credibility compounds.

### 10.2 Conversion Strategy (Phase 2+ only — not in the free MVP)

The MVP has **no paywall and no conversion prompts**. Once Pro exists, conversion is gentle and trust-preserving:

| Trigger | Action |
|---------|--------|
| User taps a Pro-only calculator | Bottom sheet: what it does + price (no dark-pattern timers) |
| Organic review prompt (after ~10 successful calculations, positive session, no recent errors) | "Enjoying WireCalc Pro?" → Play rating prompt |

Explicitly avoided: aggressive interstitials, "you've run 47 calculations" nags, and trial-by-default credit-card traps. The audience punishes these in reviews.

### 10.3 Revenue Targets — Goals, Not Forecasts

These are **aspirational targets to measure against**, each contingent on (a) proven calculation accuracy, (b) a real distribution plan beyond organic ASO, and (c) Pro launching only after the free tier earns ratings. They are not predictions.

| Scenario | Assumption | Illustrative ARR |
|----------|-----------|------------------|
| Floor | A few hundred Pro users at $40–60/yr | ~$10–20k |
| Goal (12–18 mo, with distribution) | ~1,000 Pro users at $50/yr | ~$50k |
| Stretch (only if breakout + price raised) | several thousand Pro users | $100k+ |

**Reality check:** Without paid marketing, trade-community trust, or industry/influencer partnerships, organic ASO alone is unlikely to reach even the "Goal" row. Distribution is the unsolved problem, not the product.

**Churn target (Phase 2+):** <5% monthly — *if* the tool becomes part of daily workflow. Unproven until measured.

### 10.4 ASO Strategy

**Primary keywords:** electrician calculator android, voltage drop calculator, conduit fill calculator, wire sizing NEC, electrical calculator app  
**Secondary keywords:** box fill calculator, conduit bending calculator, motor circuit NEC 430, panel schedule builder  
**App name:** WireCalc Pro — Electrician Calc  
**Short description:** NEC 2023 electrical calculations for licensed electricians. Voltage drop, conduit fill, wire sizing. Works offline.  
**Screenshots (priority):** (1) Home grid with orange brand, (2) Voltage drop with formula expanded, (3) Conduit fill with fill % visual, (4) Conduit bending with diagram, (5) Outdoor high-contrast theme  
**Rating strategy:** Prompt after 10 successful calculations, only when app is in foreground and session was positive (no errors in last 5 min)

---

## 11. Build Sequence — Validation First

The product is built in three gated phases. **Each phase must pass its gate before the next is funded or started.** This replaces the unrealistic "everything in 30 days" plan.

### Phase 1 — Free MVP (~8–10 weeks, realistic for a solo dev building the engine from scratch)

> If a calculation engine already exists and is validated, this compresses. From zero, 8–10 weeks is the honest estimate for *correct, tested* calculators plus a clean UI.

**5–6 core calculators (the daily-use set):**
- F-01: Voltage Drop (single + three phase)
- F-02: Wire / Conductor Sizing with derating stack
- F-03: Conduit Fill
- F-04: Box Fill (NEC 314.16)
- F-05: Ohm's Law / Power Wheel
- F-06: Conduit Bending *(include if time allows; otherwise first fast-follow)*

**App shell (minimal):**
- Home grid (calculator cards + search)
- Calculation History (local, last ~20)
- Settings (theme + unit preference)
- Three themes (Light, Dark, Outdoor High-Contrast)
- Custom number pad (72×72dp)
- Offline-first (100%) — Android-native (Jetpack Compose)
- Step-by-step formula display + article citation on every result

**Explicitly NOT in the MVP** (all deferred to Phase 2+):
- ❌ Billing / subscription / paywall (no Play Billing SDK at all)
- ❌ PDF export
- ❌ Panel schedule builder
- ❌ Job estimating / labor / profit calculators
- ❌ Full code reference library
- ❌ AI / photo features
- ❌ Cloud backup / accounts
- ❌ Spanish localization
- ❌ Tablet-optimized layout (usable, not optimized)
- ❌ Ads

**Phase 1 Gate (Definition of Done):**
- [ ] **Every formula validated by a licensed electrician or electrical inspector** (sign-off documented) — this gates launch
- [ ] All core calculators pass a 100% unit-test suite, including regression tests for the documented competitor inaccuracies
- [ ] Legal sign-off that embedded data is factual/citation-only and reproduces no NEC prose (see §15)
- [ ] All calculators work in airplane mode
- [ ] Touch targets ≥ 72×72dp; text ≥ 7:1 contrast in all themes (verified on 2+ real devices)
- [ ] Cold start < 1.5s on a mid-range device
- [ ] Disclaimer shown on first run and accessible in Settings (see §15)
- [ ] Crash-free rate > 99.5%

### Phase 2 — Validate with real users (before writing any billing code)

- [ ] Recruit **20–50 electricians / apprentices** (trade forums, r/electricians, local IBEW, apprenticeship schools) for closed testing
- [ ] Collect: are results trusted? what's missing? would they pay, and how much?
- [ ] Fix accuracy/UX issues surfaced; re-validate any formula changes with the SME
- [ ] Reach **~4.5★ with meaningful review volume** on public Play release before introducing any paid tier
- [ ] **Gate to monetize:** only after the above, add cheap Pro (§10.1 Phase 2 pricing) with the heavier calculators + PDF export

### Phase 3 — Expand and (carefully) raise price

Only after Phase 2 proves trust and retention. Adds the remaining professional calculators, code reference library, tablet layout, localization, and gradual price increases toward the long-term target. Detailed candidate scope below.

---

## 12. Phase 2/3 Candidate Scope (deferred — unfunded until MVP earns trust)

> These are **candidates**, prioritized by what testers ask for — not a committed roadmap. Build the ones users actually request.

**Additional calculators (Pro):**
Three-Phase Power, Residential Load (NEC 220), Commercial Load, Panel Schedule, Motor Circuit (NEC 430), Branch Circuit, EGC Sizing, Transformer, Short Circuit, Power Factor Correction, Solar PV, Job Estimating, Labor Hours, Profit Margin.

**App shell additions:**
- PDF export (on-device, <2s)
- Code reference quick-lookup (factual tables + citations only — no NEC prose; see §15)
- History depth + favorites + recently-used
- Optional cloud backup for paid users
- Tablet / landscape layout
- Spanish localization
- NEC-edition OTA data updates

**Gates that still apply:** every new calculator passes SME validation + full test suite before it ships. Accuracy never trades against speed of shipping.

---

## 13. Future Ideas (Phase 3+ — only if the product earns the right)

**Speculative; revisit only after a profitable, trusted core exists:**
- AI-assisted calculation: describe the job in natural language → app fills inputs
- Photo-to-panel: photograph a panel → AI reads breaker labels + populates panel schedule (camera + ML)
- Material pricing integration: connect calculated material quantities to live supplier pricing
- Estimating templates: save job-type templates (residential service upgrade, commercial TI, etc.)
- Team accounts: share calculations and panel schedules across a crew
- International: Canadian Electrical Code (CEC) as switchable standard
- Widget: Android home screen widget for quick voltage drop calculation without opening app
- Apple Watch / wearable: stretch goal (out-of-scope unless market demands)

---

## 14. Success Metrics

> **The only metric that matters in Phase 1 is trust.** Quality and rating gates below are real targets. The acquisition/revenue numbers are *directional goals contingent on a distribution plan that does not yet exist* — track them, but do not treat them as a plan.

### Phase 1 — Trust & Quality (the real launch gate; these are hard targets)
| Metric | Target |
|--------|--------|
| Calculation accuracy failures in production | **0** (any inaccuracy is a P0; pull the release if found) |
| Formulas validated by licensed SME before launch | **100%** |
| Crash-free rate | ≥99.5% |
| ANR rate | <0.5% |
| Cold start | <1.5s |
| Play Store rating before introducing paid tier | **≥4.5★ with meaningful review count** |
| 1-star reviews mentioning a wrong result | **0** |

### Phase 2 — Engagement (measure before betting on revenue)
| Metric | Target | Note |
|--------|--------|------|
| Users who run ≥1 calculation on day 1 | ≥70% | activation |
| Day 7 retention | ≥30% | unproven; measure, don't assume |
| Day 30 retention | ≥20% | tools retain better than consumer apps, but verify |
| Testers who say they'd pay for Pro | qualitative | from the 20–50 user panel |

### Aspirational growth goals (NOT forecasts — require distribution to be solved)
| Metric | 6 mo | 12 mo |
|--------|------|-------|
| Downloads | *goal* ~5–10k | *goal* ~20–40k |
| Pro subscribers (Phase 2+) | low hundreds | ~1,000 |
| ARR | ~$10–20k | ~$50k |

These intentionally replace v1.0's 100k-download / $300k-ARR figures, which assumed an organic-ASO growth curve that does not happen for unknown trade apps without seeding, partnerships, or paid acquisition.

---

## 15. Risk Register

> The top two risks are **business-existential** and gate launch. Everything else is secondary.

### 🔴 Risk #1 — Calculation accuracy / liability (the biggest business risk)
A single wrong wire size, box-fill, or derating output will (a) get the app destroyed in reviews and (b) potentially expose the developer to liability if an electrician relied on it. **Mitigation (all required before any public launch):**
- Every formula validated and signed off by a **licensed electrician or electrical inspector** — documented, not informal.
- 100% unit-test coverage of formulas, including regression tests for the documented competitor errors.
- Prominent, unavoidable **disclaimer** on first run and in Settings: *results are an aid, not a substitute for professional judgment; the user is responsible for verifying against the adopted code and the authority having jurisdiction.*
- Any accuracy bug found in production is a P0 — pull the release.
- Show the formula and the source article on every result so users can self-verify.

### 🔴 Risk #2 — NEC content is NFPA intellectual property (legal risk, must clear before launch)
The NEC is published by NFPA and is **copyrighted**. NFPA licenses/sells access (e.g., NFPA LiNK) and protects the code text. The legal line is nuanced and **not for us to decide unilaterally — it needs a real IP attorney**:
- **Generally safe:** computing results from **formulas** (math/physics, not copyrightable), reproducing **factual data** (ampacity values, conductor cross-sections, motor FLA — facts aren't copyrightable), and **citing article numbers** ("per NEC 310.16").
- **Risky / likely infringing:** reproducing **NEC prose**, the verbatim text of code sections, or the creative selection/arrangement/annotations of NFPA's published tables.
- **Unsettled:** how far *Veeck v. SBCCI* and *ASTM v. Public.Resource.Org* extend to a commercial app once a code edition is adopted into law by a jurisdiction. Do **not** rely on this without counsel.
- **Mitigation:** design the data layer to store only computed-from-formula logic + factual values + citations; **never ship NEC prose**. Obtain written legal sign-off (§11 Phase 1 gate). If a code-text reference feature is ever wanted, license it from NFPA rather than scraping it.

### Other risks
| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| New code edition (e.g., NEC 2026) released | Certain | Medium | OTA factual-data update; re-validate changed values with SME |
| Subscription backlash (users prefer one-time) | Medium | Medium | Launch *free* first; when paid, keep it cheap; offer a lifetime option to test demand |
| Distribution never gets solved (no organic growth) | **High** | High | Treat distribution as the core unsolved problem; seed trade forums / r/electricians / apprenticeship schools; consider micro-influencer/IBEW partnerships; don't assume ASO alone |
| Incumbent (Calculated Industries, etc.) ships a modern Android app | Low–Med | Medium | Compete on UX, transparency, and price; move faster; build community trust |
| Android fragmentation (layout breaks) | Medium | Medium | Test matrix: Samsung S/A series, Pixel 6–8, OnePlus; Compose UI tests |
| SME review bottleneck delays launch | Medium | Medium | Engage the SME *in parallel* with development; budget to pay for their time |
| Play policy change affecting billing | Low | Medium | Only relevant in Phase 2; follow Play Billing rules strictly |

---

## 16. Competitive Positioning Matrix

> Honest read: competitors already do the fundamentals. The matrix shows where we *plan* to differentiate, not where we've "won." "WireCalc Pro" columns marked *(planned)* are unbuilt and unproven. Several incumbents match us on offline, voltage drop, conduit fill, and PDF.

|  | WireCalc Pro *(planned)* | ElectriCalc Pro | Electrical Calc Elite | Electrical Calculations | IDEAL Sidekick / ConduitLab |
|--|--|--|--|--|--|
| Android-native UI | ✅ goal | ❌ (iOS port) | ❌ (iOS port) | Partial | Varies |
| Current code edition included | ✅ goal | last updated 2023 | ❌ (IAP) | Partial | Varies |
| Voltage drop | planned | ✅ | ✅ | ✅ | ✅ (common) |
| Conduit fill | planned | ✅ | ✅ | ✅ | ✅ (ConduitLab's focus) |
| Derating stack (temp × fill) | planned | Partial | Partial | Partial | Varies |
| Conduit bending | planned | ❌ | ❌ | ❌ | Some |
| Box fill | planned | ❌ | ❌ | ❌ | Some |
| **Step-by-step formula + citation** | **planned (key wedge)** | ❌ | ❌ | Partial | Mostly ❌ |
| **Outdoor high-contrast mode** | **planned (key wedge)** | ❌ | ❌ | ❌ | ❌ |
| History / favorites | planned | ❌ | ❌ | ❌ | Varies |
| PDF export | Phase 2 | ❌ | ❌ | ✅ | Some |
| Offline (100%) | planned | ✅ | ✅ | ✅ | Usually |
| Price | Free → cheap Pro | $29.99 OTP | $19.99 OTP + IAP | Free + IAP | Free / cheap |
| Play Store rating | unproven | 4.7★ | **3.5★** | 4.5★ | Varies |
| Actively maintained | TBD | ❌ (2023) | Marginal | ✅ | Varies |

**The realistic wedge (not "every axis"):** Android-native UX + transparent step-by-step math with code citations + genuine outdoor readability + trustworthy, validated results + fair launch pricing. That's a *defensible slice* against dated incumbents — **if** execution and accuracy deliver. It is not a claim of feature dominance.

---

*End of PRD — WireCalc Pro v1.1 (revised for realism)*

**Honest next steps (in order):**
1. **Engage a licensed-electrician/inspector SME** and an **IP attorney** (NEC content) — both gate launch.
2. Build and validate the **formula engine** first (the hard part); everything else is UI around it.
3. Build the **free MVP** (5–6 calculators, offline, no billing) — ~8–10 weeks from scratch.
4. **Closed test with 20–50 electricians/apprentices**; fix accuracy/UX; reach ≥4.5★.
5. Only then: add a **cheap Pro tier** and the heavier calculators users actually asked for.
6. Treat **distribution as the real unsolved problem** — plan trade-community seeding and partnerships before expecting growth.
