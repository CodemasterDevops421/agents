# Portfolio Families — One Codebase, Many Apps

The Readdle model: build a shared engine + design system, then ship many single-job apps that cross-promote each other. Below are the 10 families with the highest code reuse and cross-sell potential. Each family lists the shared core, the app SKUs, and the cross-promotion logic.

---

## 1. PDF / Document Family ⭐ (anchor)
**Shared core:** scan engine (edge-detect, perspective, OCR), PDF render/edit, export/share, file storage.
**SKUs:**
1. Document Scanner + AI OCR
2. PDF Editor / Toolkit (merge/split/compress)
3. PDF / Document Signer (e-signature)
4. PDF Converter (to/from Word/Excel/JPG)
5. PDF Compressor
6. PDF Unlocker / password tools
7. PDF Form Filler
**Cross-sell:** scan → "edit this PDF?" → "sign it?" → "compress to email?". Each app links the next.
**Why:** "scanner app" + "pdf editor" are near-max ASO volume; $2.5B scanner market, 18% CAGR.

## 2. Finance Utility Family ⭐ (anchor)
**Shared core:** receipt/statement OCR, category engine, charts, reminders, CSV/PDF export.
**SKUs:**
1. AI Receipt → Expense Report
2. Budget Planner (envelope/zero-based)
3. Subscription Tracker (AI bill detect)
4. Bill Reminder / Organizer
5. Invoice + Estimate Maker
6. Mileage Tracker (auto)
7. Net Worth Tracker · 8. Debt Payoff Planner · 9. Savings Goal Tracker
**Cross-sell:** receipt app → "track subscriptions too?" → "set bill reminders?".
**Why:** $4.70B budget market (11.77% CAGR); subscription fatigue tailwind; gig-economy invoicing.

## 3. Photo & Storage Family ⭐
**Shared core:** photo-library access, similarity/duplicate ML, compression, secure vault.
**SKUs:**
1. Duplicate Photo + Storage Cleaner
2. Photo / Video Compressor
3. Private Photo Vault
4. Screenshot Cleaner
5. Large Video Finder
6. Gallery Organizer (AI albums)
7. Contact Duplicate Merger (storage-adjacent)
**Cross-sell:** cleaner shows "compress instead of delete?" → "hide private photos?".
**Why:** evergreen "free up space"; cleanup apps ~$742k/mo; high viral before/after content.

## 4. Trades Calculator Family ⭐ (anchor)
**Shared core:** calculator UI engine, formula-pack loader, offline storage, job-cost + PDF report module, ASO template.
**SKUs:** Electrician · HVAC · Plumber · Roofer · Concrete · Carpenter/Framer · Solar · Welder · Mason · Painter · Flooring · Pool · Landscaper · Drywall · Tile · Fence · Deck (+ 50 more from file 02).
**Cross-sell:** general "Construction Calc" hub app upsells trade-specific packs as IAP; or separate apps cross-link.
**Why:** highest WTP + weakest incumbents (one-time-purchase dated apps); offline moat. **This is the single most repeatable family — 50+ SKUs from one engine.**

## 5. Finance-Pro Calculator Family
**Shared core:** financial formula engine, amortization/IRR/NPV, scenario compare, client PDF.
**SKUs:** Mortgage/Loan Officer · Real Estate Investor · Financial Advisor · Insurance Agent · Real Estate Agent · Property Manager · Accountant/CPA Tax · Freight Broker.
**Cross-sell:** mortgage calc → investor calc → advisor calc (same buyer adjacency in real estate).
**Why:** $20–50/mo WTP; one transaction justifies years of subscription.

## 6. Health & Habit Tracker Family ⭐
**Shared core:** logging UI, streak engine, charts, reminders, doctor-ready PDF export, HealthKit sync.
**SKUs:**
1. Medication / Pill Reminder
2. Fasting Timer
3. Water Intake Tracker
4. Blood Pressure Log
5. Glucose Log
6. Body Measurement Tracker
7. Symptom / Mood Journal
8. Sleep Sound Mixer · 9. Sobriety/Habit Streak · 10. Workout Rest Timer
**Cross-sell:** med tracker → "log BP too?" → "track symptoms?".
**Why:** aging population + GLP-1 + Apple Watch; high retention; low support burden (no advice, just logging).

## 7. Voice / Notes / Meeting Family ⭐
**Shared core:** audio capture, transcription, LLM summarization, action-item extraction, share cards.
**SKUs:**
1. AI Meeting / Voice Memo Summarizer
2. Voice Memo Cleaner (denoise/trim)
3. Action Item Extractor
4. Lecture/Podcast → Flashcards
5. Whiteboard → Tasks
6. Handwriting → Typed Notes
**Cross-sell:** meeting app → "extract just the action items?" → student flashcard app.
**Why:** AI meeting market $2.44B→$15.16B (25.6% CAGR); productivity = ~80% YoY revenue growth 2025.

## 8. Medical / Clinical Calculator Family
**Shared core:** clinical formula engine, cited-reference module, disclaimer framework, offline.
**SKUs:** Nurse · Pharmacist · EMT/Paramedic · Dentist · Veterinarian · Respiratory Therapist · Physical Therapist · Nutritionist · Midwife/OB.
**Cross-sell:** within hospital networks + profession communities.
**Why:** high WTP but higher difficulty (liability) — build after trades family proves the engine.

## 9. Engineering-PE Calculator Family
**Shared core:** code-table engine (ACI/ASCE/NEC/IBC), report generator, unit system, section-property library.
**SKUs:** Structural · Civil · Mechanical · Electrical PE · Plumbing PE · Fire Sprinkler · Architect · Geotechnical · Surveyor.
**Cross-sell:** adjacent disciplines on shared projects.
**Why:** highest per-user WTP ($30–75/mo); difficulty 8–9 — needs expert validation. Premium, slower.

## 10. Travel & Everyday Utility Family
**Shared core:** offline data, checklist engine, simple converters, location.
**SKUs:** Packing Checklist · Trip Expense Splitter · Travel Document Vault · Currency Converter (offline) · Fuel/Trip Cost · Jet Lag Planner · Parking Reminder · Road Trip Planner.
**Cross-sell:** packing → expense splitter → document vault (one trip, three apps).
**Why:** lower WTP, but cheap to build and strong cross-sell; good portfolio filler.

---

## Build sequence (portfolio strategy)

| Phase | Build | Rationale |
|-------|-------|-----------|
| **1. Prove the engine** | Trades Calculator Family — ship Electrician, then HVAC, Plumber | One engine → 3 SKUs fast; high WTP, weak incumbents, low regulatory risk |
| **2. Consumer-AI flagship** | Finance Utility (Receipt→Expense) + Voice/Notes (Meeting Summarizer) | Viral growth engines; AI magic moments; large markets |
| **3. Volume + virality** | Photo/Storage + Health/Habit families | High retention, before/after viral content, low support |
| **4. Expand the calculator empire** | Finance-Pro, then Medical, then Engineering-PE | Reuse calculator engine; climb WTP ladder; absorb liability cost last |
| **5. Fill & cross-sell** | PDF family completion + Travel family | Round out cross-promo network; capture max-ASO PDF keywords |

**Cross-promotion network effect:** every app ships with a "More tools by us" tab surfacing the next-most-relevant app for that user's context. A contractor using the Electrician calc sees Invoice Maker + Mileage Tracker; a nurse using NurseCalc sees Medication Tracker. Shared account/paywall = portfolio-wide subscription bundle ("All Access") becomes the highest-LTV SKU.
