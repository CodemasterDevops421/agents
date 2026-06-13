# WireCalc Pro — Product Requirements Document
## Android Electrician Calculator App

**Version:** 1.0  
**Date:** 2026-06-13  
**Status:** Ready for Development  
**Platform:** Android (API 26+ / Android 8.0+)  
**Target Launch:** MVP in 30 days, v1.0 in 90 days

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
11. [MVP Scope (v0.1 — 30 days)](#11-mvp-scope-v01--30-days)
12. [v1.0 Scope (90 days)](#12-v10-scope-90-days)
13. [v2.0 Scope (180 days)](#13-v20-scope-180-days)
14. [Success Metrics](#14-success-metrics)
15. [Risk Register](#15-risk-register)
16. [Competitive Positioning Matrix](#16-competitive-positioning-matrix)

---

## 1. Executive Summary

**WireCalc Pro** is a professional Android electrician calculator app built Android-first — not an iOS port. It solves the #1 complaint in the category (apps that feel like iOS ports with layouts that don't fit, features that lag behind, and updates that break things) while fixing the seven documented calculation accuracy failures, the missing NEC derating stack, and the dark patterns around NEC code updates as paid IAP.

**The gap in one sentence:** Every paid Android electrician calculator uses a one-time purchase model ($15–$30), has a dated pre-2020 UI, charges extra for current NEC code editions, and is missing the conduit bending, box fill, derating stack, and panel schedule calculators that electricians use every single day.

**WireCalc Pro wins on:** accuracy + completeness + modern Android-native UI + subscription (which funds ongoing NEC updates) + true offline-first + job costing layer that no competitor has.

**Monetization:** Freemium. Free tier with 6 core calculators (the daily-use tier). Pro subscription: $14.99/month or $99/year. NEC 2023/2026 tables always included free — no IAP shakedown on code updates. Pro unlocks: full 20-calculator set, panel schedule builder, job estimating/profit calculator, PDF export, history save, dark/outdoor themes.

**Revenue model viability:** 760,000 licensed US electricians + apprentices. If 0.1% convert to Pro at $99/year = $75,240 ARR from initial US launch alone. 1% = $752,400. Comparable to ElectriCalc Pro at ~$29.99 OTP × ~4,900 installs = ~$147,000 total, but subscription compounds. Target: $10k MRR by month 6, $50k MRR by month 12.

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
> For licensed electricians and electrical apprentices who need reliable NEC-compliant calculations on Android, WireCalc Pro is the only professional calculator app that is Android-native, always has current NEC tables, shows its math, and connects field calculations to job pricing — unlike ElectriCalc Pro (iOS port, 3 years stale) and Electrical Calc Elite (worst-rated paid app, charges extra for NEC 2023).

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

**Architecture:** All calculator data (NEC tables, formulas) bundled with the APK at install — zero network requests required for any calculation  
**Indicator:** Persistent amber banner at bottom of screen if network unavailable: "Offline — all calculations working normally"  
**NEC update check:** When online, silently check for NEC table updates (new code edition); display badge on Settings icon; never forced  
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

### S-06: Subscription / Paywall

**Free tier prompt:** When tapping a locked Pro calculator, show: bottom sheet with calculator name, what it does, Pro features list, and two buttons: [Start Free 7-Day Trial] [View Plans]  
**Plans screen:** Two options displayed side by side:  
- Monthly: $14.99/month  
- Annual: $99/year ($8.25/month — saves 45%)  
**Annual shown first** (higher LTV); "Most Popular" badge on annual  
**Trial:** 7 days free, credit card required; cancel anytime; reminder notification at day 5  
**No dark patterns:** Clear cancellation flow; cancel from Settings → Subscription; redirects to Play Store subscription management  
**Restore purchases:** Button on plans screen for users who reinstall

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

**Screen 0 (immediate):** App opens → home screen with 6 free calculator cards visible, search bar active. No tutorial gate. No permission wall.

**First launch only:** Floating tooltip on voltage drop card: "Tap to calculate" — auto-dismisses after 4 seconds or first tap.

**Permission requests:** Camera permission asked only when user first taps "Add company logo" in Settings → Profile. Location not required.

**Account:** Can use entire free tier indefinitely with no account. Account/Google Sign-In shown only when user first taps a Pro calculator or goes to Settings → Account.

**Pro conversion prompt:** After user has used any free calculator 3 times in a session (behavioral trigger), show a non-blocking chip above keyboard: "Unlock 14 more calculators — Try Pro free for 7 days." Dismiss is prominent; not a modal.

---

## 9. Technical Architecture

### 9.1 Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| UI | Jetpack Compose | Android-native; M3 components; no WebView |
| Architecture | MVVM + Clean Architecture | Testable; separation of formula logic from UI |
| Local DB | Room (SQLite) | Offline-first history and settings storage |
| Formula engine | Pure Kotlin (no external library) | Offline, no network, fully testable |
| NEC tables | Embedded JSON/SQLite in APK | Downloaded once at install; versioned; OTA update via CDN when online |
| PDF generation | Android PdfDocument API | On-device; no internet; <2s generation |
| Subscription | Google Play Billing Library v6 | In-app subscriptions; Play handles payment |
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

### 10.1 Model: Freemium with Subscription

**Free forever:** 6 Tier-1 calculators (the daily-use set: Voltage Drop, Wire Sizing, Conduit Fill, Ohm's Law, Conduit Bending, Box Fill) + NEC 2023 tables embedded.

**Pro subscription unlocks:** All 14 additional calculators, panel schedule builder, job estimating suite, unlimited history, PDF export, dark/outdoor themes (free tier: light only), cloud backup.

**Pricing:**
| Plan | Price | Savings vs. Monthly |
|------|-------|---------------------|
| Monthly | $14.99/month | — |
| Annual | $99/year ($8.25/month) | 45% |

**Why subscription beats one-time:** Subscription funds ongoing NEC cycle updates (new edition every 3 years), new calculators, and Android OS compatibility maintenance. The core user complaint about competitors is abandonment after OTP — subscription aligns developer incentive with continued quality.

**Competitive price anchor:** Electrical Calc Elite = $19.99 OTP + extra for NEC 2023 IAP ≈ $30+ total, gets no more updates. WireCalc Pro Annual = $99/year = full product + annual NEC updates + new calculators + support. Framed against "a few circuit calls pay for a year of this app."

### 10.2 Conversion Strategy

| Trigger | Action |
|---------|--------|
| User taps Pro calculator | Bottom sheet: what it does + Trial CTA |
| 3 uses of free calculators in one session | Non-blocking chip: "Try Pro free" |
| User exports (taps share on result) | "Export to PDF is Pro — 7-day free trial" |
| Day 7, 14, 30 of active use | Push notification: "You've run 47 calculations — unlock the full set" |
| Organic review prompt (after 10 calculations, positive session) | "Enjoying WireCalc Pro?" → 5-star prompt |

### 10.3 LTV Projections

| Scenario | Pro Users | ARR |
|----------|-----------|-----|
| Conservative (0.5% of 20k downloads @ month 6) | 100 | $9,900 |
| Target (2% of 50k downloads @ month 12) | 1,000 | $99,000 |
| Growth (5% of 200k downloads @ month 18) | 10,000 | $990,000 |

**Churn target:** <5% monthly (professional tools have lower churn than consumer apps — the tool becomes part of daily workflow)

### 10.4 ASO Strategy

**Primary keywords:** electrician calculator android, voltage drop calculator, conduit fill calculator, wire sizing NEC, electrical calculator app  
**Secondary keywords:** box fill calculator, conduit bending calculator, motor circuit NEC 430, panel schedule builder  
**App name:** WireCalc Pro — Electrician Calc  
**Short description:** NEC 2023 electrical calculations for licensed electricians. Voltage drop, conduit fill, wire sizing. Works offline.  
**Screenshots (priority):** (1) Home grid with orange brand, (2) Voltage drop with formula expanded, (3) Conduit fill with fill % visual, (4) Conduit bending with diagram, (5) Outdoor high-contrast theme  
**Rating strategy:** Prompt after 10 successful calculations, only when app is in foreground and session was positive (no errors in last 5 min)

---

## 11. MVP Scope (v0.1 — 30 days)

### What ships in MVP

**6 Free Calculators:**
- F-01: Voltage Drop (single + three phase)
- F-02: Wire / Conductor Sizing with derating stack
- F-03: Conduit Fill (all conduit types)
- F-04: Ohm's Law / Power Wheel
- F-05: Conduit Bending (all 4 bend types)
- F-06: Box Fill (NEC 314.16)

**App Shell:**
- Home grid (calculator cards + search bar)
- Bottom navigation (4 tabs; History and Reference show "coming soon" placeholder in MVP)
- Settings (theme selection, unit preference, NEC edition)
- Three themes (Light, Dark, Outdoor High-Contrast)
- Custom number pad (72×72dp)
- Calculation History (last 20 results, free tier)
- NEC 2023 tables embedded
- Offline-first (100%)
- Android-native (Jetpack Compose)

**Subscription:**
- Google Play Billing integration
- Paywall UI for Pro calculator cards
- 7-day free trial
- Monthly ($14.99) and Annual ($99) plans

**What does NOT ship in MVP:**
- PDF export
- 14 Pro calculators (paywall cards shown, purchase enabled, calculator comes v1.0)
- Panel schedule builder
- NEC reference library
- Job estimating
- Cloud backup
- Tablet-optimized layout (phone-first; tablet is usable but not optimized)

### MVP Definition of Done
- [ ] All 6 calculators produce correct results for all test cases (100% formula test pass)
- [ ] The 6 documented competitor inaccuracies are verified correct in WireCalc Pro
- [ ] All 6 calculators work in airplane mode (no internet)
- [ ] All touch targets ≥ 72×72dp (verified on Samsung Galaxy S21 and Pixel 6)
- [ ] All text passes 7:1 contrast ratio in all 3 themes
- [ ] Cold start < 1.5s on mid-range device (Snapdragon 720G equivalent)
- [ ] Google Play Billing integration: monthly + annual subscription, 7-day trial, restore
- [ ] Crash-free rate > 99.5% on Firebase Crashlytics
- [ ] Submitted to Google Play internal testing

---

## 12. v1.0 Scope (90 days)

Builds on MVP. All Pro calculators ship. App shell completes.

**New calculators (Pro, all 14):**
P-01 through P-14 (Three-Phase Power, Residential Load, Commercial Load, Panel Schedule, Motor Circuit, Branch Circuit, EGC Sizing, Transformer, Short Circuit, Power Factor Correction, Solar PV, Job Estimating, Labor Hours, Profit Margin)

**App shell additions:**
- PDF export for all calculators (on-device, <2s)
- NEC Reference library (all Ref-01 through Ref-10, searchable, offline)
- History: unlimited (Pro), last 50 (free)
- Favorites: pin calculators to top of grid
- Calculator cards: recently used row
- Cloud backup for Pro history
- Tablet layout optimization (3-column grid, landscape support)
- Localization: Spanish (large US electrician demographic)
- Push notifications: conversion nudges, NEC update alerts

**v1.0 Definition of Done:**
- [ ] All 20 calculators passing full test suite
- [ ] Panel Schedule PDF renders correctly on 5 test panel configs
- [ ] Residential load calc matches NEC 220 example calculations
- [ ] PDF export works in airplane mode on all 20 calculators
- [ ] NEC reference library loads in <500ms on cold start
- [ ] Tablet layout tested on 10" and 12" Samsung Galaxy Tab
- [ ] Spanish localization complete
- [ ] Play Store: public launch (production)
- [ ] ASO: screenshots, short description, long description, category set

---

## 13. v2.0 Scope (180 days)

**Additions based on early user feedback:**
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

### Acquisition
| Metric | Month 1 | Month 3 | Month 6 | Month 12 |
|--------|---------|---------|---------|----------|
| Total downloads | 1,000 | 10,000 | 30,000 | 100,000 |
| Play Store rating | ≥4.5★ | ≥4.6★ | ≥4.7★ | ≥4.7★ |
| Rating count | 50 | 500 | 2,000 | 8,000 |
| Organic (ASO) % | 60% | 70% | 75% | 80% |

### Activation
| Metric | Target |
|--------|--------|
| Users who run ≥1 calculation on day 1 | ≥80% |
| Users who run ≥5 calculations in first week | ≥50% |
| Trial starts / total downloads | ≥15% |
| Trial → paid conversion | ≥30% |

### Retention
| Metric | Target |
|--------|--------|
| Day 7 retention | ≥45% |
| Day 30 retention | ≥30% |
| Monthly Pro churn | <5% |
| Annual plan as % of Pro subs | ≥50% |

### Revenue
| Metric | Month 6 | Month 12 |
|--------|---------|---------|
| MRR | $5,000 | $25,000 |
| ARR | $60,000 | $300,000 |
| Pro subscribers | 350 | 1,750 |
| ARPU (monthly) | $12.50 (mix of monthly/annual) | $14.00 |

### Quality
| Metric | Target |
|--------|--------|
| Crash-free rate | ≥99.5% |
| ANR (App Not Responding) rate | <0.5% |
| Calculation accuracy failures | 0 (any inaccuracy is P0 bug) |
| Average app start time | <1.5s (cold) |
| 1-star reviews mentioning calculation errors | 0 |

---

## 15. Risk Register

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Calculation inaccuracy published in a 1-star review | Medium | Very High | Full NEC-verified test suite; regression tests for all 6 competitor errors; independent SME review before launch |
| NEC 2026 edition released post-launch | Certain | Medium | OTA table update system built in from day 1; subscription funding covers update cost |
| Google Play policy change affecting subscription model | Low | High | Follow Play Billing guidelines strictly; no grey-area practices |
| ElectriCalc Pro or Calculated Industries releases updated Android app | Low | Medium | Our UX and feature depth moat; subscription model vs. their OTP creates ongoing value gap |
| Subscription backlash (users prefer OTP) | Medium | Medium | Communicate NEC-update value prop clearly; offer 7-day trial; consider lifetime purchase option at $69.99 in v1.1 if feedback demands |
| Android fragmentation (layout breaks on obscure devices) | Medium | Medium | Test matrix: Samsung Galaxy S series, A series, Pixel 6/7/8, OnePlus; Espresso UI tests |
| Competitor clones our conduit bending calculator | High | Low | Speed of execution + subscription revenue compounds; build brand moat via community |
| Formula SME review bottleneck delays launch | Medium | Medium | Begin SME engagement (IBEW-member consultant) in parallel with development; pay for review |

---

## 16. Competitive Positioning Matrix

|  | WireCalc Pro | ElectriCalc Pro | Electrical Calc Elite | Electrical Calculations | Electrodoc |
|--|--|--|--|--|--|
| **Android-native UI** | ✅ | ❌ (iOS port) | ❌ (iOS port) | Partial | ✅ |
| **NEC 2023 included free** | ✅ | ✅ (last updated 2023) | ❌ (IAP) | Partial | ❌ (not NEC) |
| **NEC 2026 update path** | ✅ (OTA, subscription) | ❌ (dead) | IAP | ❌ | N/A |
| **Voltage drop** | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Derating stack** | ✅ | Partial | Partial | Partial | ❌ |
| **Conduit bending** | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Box fill** | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Panel schedule** | ✅ (Pro) | ❌ | ❌ | ❌ | ❌ |
| **Job costing** | ✅ (Pro) | ❌ | ❌ | ❌ | ❌ |
| **Step-by-step formulas** | ✅ | ❌ | ❌ | Partial | ❌ |
| **PDF export** | ✅ (Pro) | ❌ | ❌ | ✅ | ❌ |
| **Dark + outdoor mode** | ✅ (3 themes) | ❌ | ❌ | ❌ | Partial |
| **History / favorites** | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Offline (100%)** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Subscription model** | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Price** | Free / $99/yr | $29.99 OTP | $19.99 OTP + IAP | Free + IAP | Free / $4.99 |
| **Play Store rating** | Target 4.7★ | 4.7★ | **3.5★** | 4.5★ | 4.6★ |
| **Actively maintained** | ✅ | ❌ (2023) | Marginal | ✅ | ✅ |

**WireCalc Pro wins on every axis that matters to a working electrician:** accuracy, completeness, Android-first UX, honest pricing, and sustainable maintenance model.

---

*End of PRD — WireCalc Pro v1.0*

**Next steps:**
1. SME review of all NEC formulas (IBEW-member electrician or electrical inspector)
2. Design: wireframes + Figma prototype for MVP screens
3. Development: scaffold Compose project, implement formula engine, NEC table loader
4. Alpha: internal test with 5–10 working electricians
5. Beta: Google Play internal/closed testing with 50 electricians
6. Launch: Google Play production with ASO-optimized listing
