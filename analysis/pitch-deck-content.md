# GearDrop — 7-Slide Pitch Deck Supporting Content

**Project Title:** Development of a web-first student equipment and lab-tool sharing platform using React, Node.js, and Supabase for verified university students  
**Team:** VisiCore  
**Contact:** Jm Gabisay Pintin (`23-1-00073@vsu.edu.ph`)  
**Academic Period:** 2627S1 (2026-08-10 to 2026-12-21)  
**Deck File:** `geardrop-specs/analysis/Pitch Deck.pptx` (16:9 widescreen, 7 editable slides)

> **Evidence Rule:** Every claim, figure, price, role, and feature in this deck comes strictly from approved artifacts inside `geardrop-specs/`. No market sizes, prices, users, competitors, team credentials, or financial results were invented. Missing evidence is explicitly flagged on the slides and summarized at the end of this document.

---

## Typography & Visual System

| Element | Recommended Font | Size | Weight / Style | Rationale |
| --- | --- | --- | --- | --- |
| **Primary Sans-Serif** | `Segoe UI` | — | Bold / Semibold / Regular | Modern, crisp geometry, high legibility across projectors, built into Windows/PowerPoint. |
| **Secondary Font** | `Calibri` | — | Regular / Italic | Clean humanist pairing for footnotes, source tags, captions, and secondary labels. |
| Slide Title (Cover) | `Segoe UI` | **40 pt** | Bold | Fits 32–40 pt bold target with strong cover hierarchy. |
| Tagline | `Segoe UI` | **20–22 pt** | Regular | Fits 18–24 pt target; concise value proposition. |
| Section Headings | `Segoe UI` | **26–30 pt** | Bold | Fits 24–32 pt target across Slides 2–7. |
| Body / Card Text | `Segoe UI` | **18 pt** | Regular / Semibold | Meets ≥ 18–24 pt readability minimum on slides. |
| Key Metrics (KPIs) | `Segoe UI` | **28–36 pt** | Bold | Scannable numerical anchors over prose. |
| Footnotes / Citations | `Calibri` | **10–11 pt** | Regular / Italic | Fits 10–12 pt target for APA references and evidence-gap flags. |

**Color Palette:**
- Deep Slate Navy (`#0F172A`) — Cover, CTA, primary dark surface
- Campus Teal (`#0D9488`) — Primary brand accent, positive metrics, workflow connectors
- Bright Mint (`#5EEAD4`) — Accent highlight on dark slides
- Warm Amber (`#D97706` / fill `#FEF3C7`) — Transparent evidence-gap flags
- Soft Slate Background (`#F8FAFC`) — Content slide canvas with `#FFFFFF` cards and `#E2E8F0` hairline borders
- Charcoal Text (`#1E293B`) / Muted Slate (`#475569`) — High-contrast reading hierarchy

---

## Slide-by-Slide Content & Artifact Traceability

### Slide 1 — Title, Tagline & Team Contact
- **Visual Layout:** Dark navy hero slide (`#0F172A`) with subtle teal geometric accents and minimalist sharing-node badge.
- **Title (40 pt bold):** `GearDrop`
- **Tagline (22 pt):** Privacy-first, non-monetary sharing board for campus equipment and lab tools.
- **Descriptor (18 pt):** Web-first platform using React, Node.js, and Supabase for verified university students.
- **Team & Contact:** `VisiCore` | `Jm Gabisay Pintin` · `23-1-00073@vsu.edu.ph` | Period `2627S1`
- **Footnote (10 pt):** Project Code Name: `geardrop` (GD). Source: `analysis/business-logic-v1.1.md`; Git commit metadata (`geardrop-specs`).
- **Speaker Notes:** Introduce GearDrop as a campus sharing board—not a marketplace, rental service, or rewards app. Note that additional team member contact details and company website/social channels are not yet documented in the repository.

### Slide 2 — Problem
- **Heading (28 pt bold):** Students Lack Safe, Zero-Cost Campus Tool Sharing
- **Core Problem Statement (18 pt):** Peer calculators, chargers, adapters, and lab tools sit idle while nearby students face shortages—without a privacy-safe way to coordinate lending.
- **4 Verified Key Stat Cards (from `planning/sense-making.md`):**
  1. **62M t** — Global e-waste generated in 2022 (`ITU & UNITAR, 2024`)
  2. **22.3%** — Formally collected & recycled (`ITU & UNITAR, 2024`)
  3. **US$62B** — Recoverable resources unaccounted for (`ITU & UNITAR, 2024`)
  4. **89%** — of 163 pandemic EdTech tools could survey children (`UNESCO, 2023`)
- **3 STEEPEL Driver Cards (18 pt):**
  - **Trust & Risk (Social):** Visible platform rules lower perceived risk and lift sharing willingness (`Marth et al., 2022`).
  - **Privacy & Law (Legal):** RA 10173 (DPA 2012) & NPC Circular 2023-06 require purpose limits, retention & access controls.
  - **Data Cost (Economic):** Philippines ranked **3rd-lowest** in mobile-data affordability (2022 GSMA Connectivity Index; `PIDS, 2023`).
- **Missing Evidence Flag (10.5 pt amber):** Local campus survey counts and item-shortage frequencies are not yet documented in `geardrop-specs/`.
- **Supporting Artifacts:** `analysis/business-logic-v1.1.md`, `planning/sense-making.md`, `planning/sense-making.csv`.

### Slide 3 — Solution (MVP Features & Architecture)
- **Heading (28 pt bold):** A Verified, Privacy-First Campus Sharing Board
- **6 MVP Feature Cards (18 pt; mapped to Use Cases A–H):**
  1. **Verified Sign-In** *(UC A, B)* — University Google domains + consent & role-based access
  2. **Masked Browsing** *(UC C)* — Filter by category & coarse zone; guests see no PII
  3. **Time-Limited Listings** *(UC D)* — Create, edit, close & auto-expire unused items
  4. **Single-Borrower Lock** *(UC E, F)* — Prevents double-booking; dual-party return closure
  5. **Internal Moderation** *(UC G)* — Flag & hide violations privately; no public scores
  6. **Campus Governance** *(UC H)* — Domains, categories, zones, retention & aggregate metrics
- **Visual Diagram 1 — Status Lifecycle Strip:** `available` → `requested` → `borrowed` → `returned` *(side states: `closed`, `expired`)*
- **Visual Diagram 2 — Vector Three-Tier Architecture Diagram:** Editable vector diagram aligned with `Figure 1` of `analysis/Manuscript Draft.docx` (React Web App → Node.js API → Supabase PostgreSQL with RLS, UUIDs & server-clock expiry).
- **Functional Size & Scope Footer (18 pt pills / 11 pt citation):**
  - MVP Size: `154 UFP` (IFPUG-FPA) · `216.8 SFP` · `162 CFP` (COSMIC) — 6 data groups, 25 use cases
  - Strictly Out of Scope: No fees/credits · No GPS tracking · No live chat · No native Android (deferred)
- **Missing Evidence Flag (10.5 pt amber):** No live app screenshots exist yet; `geardrop-api`, `geardrop-web`, and `geardrop-android` hold no source code yet.
- **Supporting Artifacts:** `analysis/business-logic-v1.1.md`, `analysis/business-requirements.md`, `analysis/use-case-model.md`, `analysis/project-estimation*.md`, `analysis/Manuscript Draft.docx` (Figure 1), `design/db-schema/v1.0.0.sql`.

### Slide 4 — Market Opportunity
- **Heading (28 pt bold):** Macro Demand & Modeled HEI Rollout Path
- **Left Column — 3 Approved Contextual Drivers (`planning/sense-making.md`):**
  - **Higher-Ed Digital Shift:** World Bank (2022) advises shared digital platforms for Philippine HEIs; CHED RO XI (2024) urged HEIs to integrate digital transformation findings.
  - **Connectivity Gap:** RA 10929 covers SUCs for free public internet, yet few HEIs access PREGINET (`World Bank, 2022`).
  - **Collaborative Reuse:** Economic benefits & sustainability drive sharing (`Hamari et al., 2016`); reuse extends electronics life (`U.S. EPA, n.d.`).
- **Right Column — Native Visual Bar Chart (HEI Adoption Assumptions, `planning/feasibility-analysis.md`):**
  - **Year 1 (Pilot):** `2 HEIs`
  - **Years 2–3 (Early Rollout):** `6 HEIs`
  - **Years 4–5 (Regional Expansion):** `15 HEIs`
  - **Years 6–10 (National HEIs):** `30 HEIs`
  - *Explicit label:* **"Modeled assumptions — not validated sales or LOIs."**
- **Missing Evidence Flag (11 pt amber callout):** No approved TAM/SAM/SOM sizing, competitor matrix, verified university LOIs, or pilot campus student headcount exist in `geardrop-specs/`.
- **Supporting Artifacts:** `planning/sense-making.md`, `planning/feasibility-analysis.md`.

### Slide 5 — Business Model
- **Heading (28 pt bold):** Free for Students. Campus SaaS Paid by HEIs.
- **Positioning Banner (18 pt):** Students share at zero cost (non-monetary MVP). Higher-education institutions subscribe for verified workspaces, DPA onboarding, and governance.
- **Revenue Streams Table (exact PHP values from `planning/feasibility-analysis.md`):**
  - **Campus SaaS Subscription:** Y1 `2 × ₱5,000/mo` (₱120k) · Y2–3 `6 × ₱6,000/mo` (₱432k) · Y4–5 `15 × ₱6,500/mo` (₱1.17M) · Y6–10 `30 × ₱7,000/mo` (₱2.52M/yr)
  - **Onboarding & DPA Setup:** `₱15,000/HEI` (Y1–3) → `₱18,000/HEI` (Y4–10)
  - **Enterprise SSO/LMS (Y5–10):** `2 HEIs × ₱120,000/yr` (₱240k/yr)
- **4 Baseline Financial KPI Cards (Conservative 5%, 10% Discount Rate, Default Benchmark, Y0–10):**
  - **₱30,500** — Year 0 upfront outlay *(registration, legal/DPA, domain, print, supplies)*
  - **+₱720,189** — Baseline NPV *(10% discount rate)*
  - **Year 2** — First net-positive year
  - **Year 8** — Sustained payback year
- **Key Sensitivity Risks (18 pt / compact alert strip):**
  - Adoption `−25%` → `−₱1.84M` NPV · Price `−20%` → `−₱1.33M` NPV · 1-yr launch delay → `−₱1.44M` NPV
  - Lean team note: Adding a 4th role early flips NPV to `−₱1.29M`; stopgap honoraria (`₱5k/mo × 3`) run Y1–3 before full salaries in Y4+.
- **Artifact Discrepancy Note (10.5 pt):** `business-logic-v1.1.md` scopes the MVP to **1 pilot campus**, whereas `feasibility-analysis.md` models **2 HEIs** in Year 1.
- **Supporting Artifacts:** `planning/feasibility-analysis.md`, `planning/LT3-Procedure3-FeasibilityAnalysis.md`, `analysis/business-logic-v1.1.md`.

### Slide 6 — Team
- **Heading (28 pt bold):** VisiCore — Lean 3-Role Core Team
- **Team Structure (3 cards; exact roles from `planning/feasibility-analysis.md` & `LT3-Procedure3-FeasibilityAnalysis.md`):**
  1. **Business Lead** *(Founder)*
     - Institutional partnerships, campus onboarding, legal/DPA & pilot governance
     - *Y4+ benchmark role:* `₱66,000/mo`
  2. **Technical Lead** *(Founder)*
     - Architecture, Node.js API, Supabase PostgreSQL/RLS, security & privacy controls
     - *Y4+ benchmark role:* `₱54,000/mo`
  3. **Web Developer**
     - React web-first interface, responsive mobile-first layouts & MVP workflows
     - *Y4+ benchmark role:* `₱31,705/mo`
- **Operating Model Bar (18 pt):** Years 1–3 stopgap honoraria (`3 × ₱5,000/mo`) → Year 4 full-time salaries (no outsourced core software development).
- **Documented Point of Contact Card (18 pt):** **Jm Gabisay Pintin** · `23-1-00073@vsu.edu.ph` *(VisiCore)*
- **Missing Evidence Flag (11 pt amber callout):** Names of the other two team members, mapping of Jm Gabisay Pintin to a specific role, degrees, and prior project track records are not documented in `geardrop-specs/`.
- **Supporting Artifacts:** `planning/feasibility-analysis.md`, `planning/LT3-Procedure3-FeasibilityAnalysis.md`, `analysis/business-logic-v1.1.md`, Git commit metadata (`geardrop-specs`).

### Slide 7 — Call to Action
- **Visual Layout:** Dark navy closing slide (`#0F172A`) echoing Slide 1, with high-contrast teal action cards.
- **Heading (32 pt bold):** Launch the GearDrop Campus Pilot with VisiCore
- **3 Concrete Pre-Launch Actions (from `analysis/business-logic-v1.1.md` notes):**
  1. **Approve Pilot Campus & Domain** — Select pilot HEI, approved Google domain(s), and coarse pickup zones.
  2. **Finalize Privacy & Safety Rules** — Approve DPA notices, acceptable-use policy, prohibited items, retention periods & escalation contact.
  3. **Start MVP Onboarding** — Kick off the web-first campus pilot (`₱5,000/mo` SaaS + `₱15,000` setup modeled in Feasibility Analysis).
- **Contact Block (20–22 pt):** **Jm Gabisay Pintin** · VisiCore · `23-1-00073@vsu.edu.ph`
- **Before Launch / Disclaimer (10.5 pt):** Application source code, testing, and historical productivity calibration remain pending; confirm pilot terms and actual unit economics before scaling beyond Year 1.
- **Supporting Artifacts:** `analysis/business-logic-v1.1.md`, `planning/feasibility-analysis.md`, Git commit metadata (`geardrop-specs`).

---

## Summary of Missing Evidence & Unresolved Artifact Gaps

| Gap / Discrepancy | Affected Slide(s) | Status in `geardrop-specs/` |
| --- | --- | --- |
| Full team member names, role mapping & qualifications | Slide 1, Slide 6 | Only `Jm Gabisay Pintin` (via prompt), `23-1-00073@vsu.edu.ph` (Git author), and 3 anonymous role titles (`Business Lead`, `Technical Lead`, `Web Developer`) are documented. |
| VisiCore website, phone number & social handles | Slide 1, Slide 7 | Not documented. |
| Local campus survey / equipment-shortage frequency data | Slide 2 | Only macro STEEPEL/global/national findings exist in `sense-making.md`. |
| Live UI screenshots & working software demo | Slide 3, Slide 7 | `geardrop-api`, `geardrop-web`, and `geardrop-android` currently hold only `AGENTS.md` (no source code). |
| TAM / SAM / SOM, competitor analysis, student headcounts & LOIs | Slide 4 | Not documented; only contextual macro evidence and modeled HEI counts exist. |
| Historical productivity rate & schedule hours | Slide 3 (footnote) | `project-estimation*.md` record functional sizes only (`154 UFP`, `216.8 SFP`, `162 CFP`). |
| Pilot campus count mismatch | Slide 5 | `business-logic-v1.1.md` specifies **1 pilot campus**; `feasibility-analysis.md` models **2 HEIs** in Year 1. |
| External pricing validation & actual unit economics | Slide 4, Slide 5 | All PHP inflows/outflows are modeled projections, not realized contracts or revenue. |
