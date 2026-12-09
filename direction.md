# Arcscale Labs — Website Direction (v3)

> **Data at the speed of light.**

This document sets out what the v3 website says and how the story unfolds. [design.md](design.md) sets out how it looks. When the two conflict on content, this file wins. When they conflict on visuals, design.md wins.

**Status:** direction agreed, decisions recorded in §8, copy is a draft, nothing built yet.
**Branch:** `v3`

---

## 1. The pivot in one paragraph

Arcscale Labs is no longer presented as a studio with a portfolio (Klui, the machine intelligence platform, the AI CRM). The site now sells one idea. **A company's data is scattered across ERP, spreadsheets, the shop floor, CRM and more. Arcscale streams all of it into one system, so it can be searched, queried by AI and analysed as a whole. That is how a company gets actionable insight at the speed of light.** Previous projects are left out for now and may come back later as proof.

---

## 2. The problem we name

Every company runs on data it can't see in one place.

| Source | What lives there | Why it's stuck |
|------|------|------|
| **ERP** | Orders, inventory, procurement, production plans | Locked behind modules and reports only a few people can pull |
| **Excel and spreadsheets** | Plans, trackers, costings, "the real numbers" | Copies on laptops and in email threads, with no single version |
| **Shop floor** | Machine signals, PLC and sensor data, downtime, output, quality checks | Lives in machines, SCADA/MES screens and paper logs |
| **CRM** | Accounts, pipeline, deals, customer conversations | Disconnected from what operations can actually deliver |
| **Finance and accounting** | Invoices, costs, margins, cash | Closed monthly, so always looking backwards |
| **Logbooks** | Shift logs, maintenance logs, quality checklists, often on paper | Handwritten or scanned, and never analysed |
| **Email, documents and files** | Contracts, specs, SOPs, drawings, supplier updates | Unstructured and unsearchable |
| **Databases, APIs and other tools** | HR, logistics, quality and custom systems | Each one is its own island |

The cost: answers take days of exports, merging and waiting on someone else. By the time a report arrives, the moment to act has passed. The most valuable insights sit *between* systems. For example, a machine fault leads to a late order, which leads to an unhappy account. No single system can see that chain.

---

## 3. What we do

The story follows four verbs, and the whole site is built on them.

1. **Connect:** plug into every source: ERP, spreadsheets, shop floor, CRM, finance, documents and more.
2. **Unify:** stream everything into one live system, where records are matched and linked across sources (the same customer, order, machine and batch everywhere).
3. **Ask:** anyone can query the whole company in plain language. AI search and answers come with sources cited.
4. **Act:** world-class analysis across every data point, leading to actionable insights, alerts and decisions in seconds.

**The promise:** one place for all your company's data, and answers at the speed of light, **running entirely on your own premises, AI included.**

There is no separate product name. The system is simply "Arcscale".

---

## 4. Audience

- **Primary: manufacturers.** Owners, plant managers, COOs, CFOs and operations heads at mid-to-large manufacturing companies, where shop-floor data and ERP have to meet. The region focus is the UAE and GCC. All examples, mockups and copy use manufacturing scenarios (lines, machines, batches, orders, suppliers).
- **Secondary:** heads of sales, supply chain, quality and finance inside those manufacturers, who wait on reports.
- Other industries can come later. For now the site speaks to manufacturing.
- **Not the audience:** data engineers shopping for a pipeline tool. The site sells outcomes and speed, not infrastructure.

Tone: confident, plain and specific. Short sentences. No jargon such as "data lakehouse", "ETL" or "synergy" in headlines. Technical detail only appears lower down, in mono labels and spec lists.

---

## 5. Page structure (homepage)

There is one long page with seven sections, plus a footer. Sections 1 and 3 are pinned, scroll-driven Three.js scenes. The rest use lighter scroll-triggered SVG and CSS animation. All the animation and Three.js ambition from v2 stays, rebuilt for the light theme and the data story.

### 01 · Hero: "Data at the speed of light"

**Message:** your company's data, in one place, instantly.

**Visual (Three.js, pinned):** a white, clay-rendered **laptop**, open at three-quarter view, sits centre-stage on the sky gradient. Floating around it are **source tiles**: small rounded white blocks, each with a line icon and mono label (`ERP`, `CRM`, `SHOP FLOOR`, `EXCEL`, `LOGBOOKS`, `DOCS`). From each tile a **stream of light** (particles along a curved path with white-hot cores and blue glow) flows into the laptop screen.

**On scroll:**
1. The streams speed up and thicken, and particles stream in.
2. On the laptop screen, fragments (a spreadsheet cell, an ERP order row, a sensor spike, a CRM deal) slide in and **snap into one unified table**.
3. A query bar types: *"Which orders are at risk this week, and why?"*
4. An answer card resolves with a small chart and source chips (`ERP · SHOP FLOOR · CRM`).
5. The camera eases back, the laptop settles, and the page hands off to section 02.

**Copy (draft):**
- Eyebrow: `ONE SYSTEM FOR ALL YOUR DATA`
- Headline: **Data at the speed of light.**
- Sub: *Arcscale streams your shop floor, ERP, CRM, spreadsheets and logbooks into one live system on your own premises, so anyone in your plant can ask a question and get the answer in seconds.*
- CTAs: `Book a data walkthrough` (primary), `See how it works` (ghost, scrolls to 03)

### 02 · The problem: "Your data lives in a dozen places"

**Visual:** a loose, slightly chaotic scatter of source cards (SVG/CSS), each showing a real-looking fragment: an Excel grid with `v3_FINAL_final.xlsx`, an ERP order line, a machine downtime log, a scanned handwritten shift logbook page, a CRM deal card and an email with an attachment. Dashed, broken connector lines run between them and never quite meet. On scroll the cards drift gently, out of sync.

**Copy (draft):**
- Eyebrow: `THE PROBLEM`
- Heading: **Your data lives in a dozen places. Your answers live in none of them.**
- Three short lines:
  - *Reports take days of exports and merging.*
  - *Every team has a different version of the truth.*
  - *The insights that matter sit between systems, where nobody is looking.*

### 03 · How it works: Connect → Unify → Ask → Act

**Visual (Three.js, pinned and scroll-scrubbed):** the centrepiece, in four beats with a step index on the side (`01 CONNECT`, `02 UNIFY`, `03 ASK`, `04 ACT`).

1. **Connect:** source tiles light up one by one, and each sends a stream inward.
2. **Unify:** the streams pour into **the core**, a crystalline lattice of points. Particles from different sources (each with a slightly different shape or dot pattern, all in the one blue) settle into a single ordered grid, and **link lines** draw between matching records. The same customer, order or machine lights up across sources.
3. **Ask:** a query beam travels into the lattice, the relevant points flare, and an answer card rises out of it.
4. **Act:** the answer becomes **insight cards** fanning out: an alert, a forecast, a recommended action.

Each beat carries a short text panel on the side, with a mono step number, a heading-sm title and one or two lines of body.

**Copy (draft):**
- **Connect:** *Plug into every system you run: ERP, CRM, machines on the floor, spreadsheets, even paper logbooks. No rip-and-replace.*
- **Unify:** *Everything streams into one live system. Records are matched across sources, so a customer, order or machine means the same thing everywhere.*
- **Ask:** *Search and query your entire company in plain language. Every answer shows where it came from.*
- **Act:** *Analysis across every data point turns into alerts, forecasts and next steps, while there's still time to act.*

### 04 · Ask anything: the AI query demo

**Visual (CSS/SVG, scroll-triggered):** a large white panel shaped like the product's query interface. Three example questions cycle in a typed query bar. Each one resolves into an answer: one sentence, a small chart and source chips. A collapsible **trace panel** shows the steps: `› reading ERP.orders`, `› joining SHOP_FLOOR.downtime`, `› model: on-premise`, `✓ 3 sources · 1.2s`.

**Example questions (draft, swap for real ones):**
- *"Which customers will be affected by Line 3's downtime this week?"*
- *"What's our real margin on Product X after scrap and rework?"*
- *"Which suppliers are behind on deliveries, and which orders does that put at risk?"*

**Copy:**
- Eyebrow: `ASK ANYTHING`
- Heading: **Ask your whole company a question.**
- Sub: *No dashboards to build, no reports to wait for. Type the question, get the answer, and see exactly which data it came from.*

### 05 · Insights you can act on: why one place matters

**Visual:** three feature cards. Each one shows a **cross-source insight** as a chain of linked chips across systems, which is the visual argument for unifying data.

| Card | Chain | Insight (draft) |
|------|------|------|
| **Operations** | `SHOP FLOOR → ERP → CRM` | *Spindle vibration on Line 3 is rising. Two orders for your top account depend on it. Schedule maintenance Thursday night.* |
| **Sales and revenue** | `CRM → ERP → FINANCE` | *This deal looks great in the pipeline, but at current material costs it ships at a 4% margin.* |
| **Supply chain** | `EMAIL → ERP → EXCEL` | *Supplier B confirmed a 10-day delay by email. That hits 14 open orders, and here's the reschedule.* |

**Copy:**
- Eyebrow: `ACTIONABLE INSIGHTS`
- Heading: **The best insights live between your systems.**
- Sub: *When every data point is in one place, you can see the chain from machine to order to customer, and act before it breaks.*

> All numbers above are illustrative placeholders. Label them as examples or replace them with real figures before launch.

### 06 · Speed: "At the speed of light"

**Visual:** a split comparison band.
- **Left ("Today"):** a slow, stepped timeline (`Export → Clean → Merge in Excel → Email → Wait → Meeting`) with a long Graphite progress bar.
- **Right ("With Arcscale"):** one line (`Ask → Answer`) with a short Signal Blue bar that fills in an instant.

The two bars animate side by side on scroll.

**Copy:**
- Eyebrow: `SPEED`
- Heading: **From question to answer in seconds, not weeks.**

Keep this section qualitative. Don't use benchmark numbers until there are real ones from the pilot.

### 07 · Connectors: "Works with what you already run"

**Visual:** a grid of connector tiles grouped by category. Each tile has a line icon and a mono category label, with the common systems listed as plain text beneath. When we hover a tile, a small stream pulses from it toward a central "Arcscale" tile.

| Category | Systems to name |
|------|------|
| **ERP** | SAP, Oracle, Microsoft Dynamics, Odoo, Epicor, Infor |
| **CRM** | Salesforce, HubSpot, Zoho, Dynamics 365 |
| **Shop floor** | PLCs, SCADA, MES, historians, OPC UA, IoT sensors |
| **Spreadsheets** | Excel, Google Sheets, CSV exports |
| **Logbooks** | Shift, maintenance and quality logs, paper or digital (scanned and read by AI) |
| **Documents and email** | PDFs, SOPs, drawings, contracts, email |
| **Finance** | Accounting and costing systems |
| **Databases and APIs** | SQL databases, data warehouses, custom tools |

- Closing line: *Don't see yours? If it holds data, we connect to it.*
- Names appear as plain text in Geist. Don't use third-party logos unless we confirm we're allowed to use them.

### 08 · On-premise: "Your data never leaves your building"

This is a core selling point, not a footnote. Use the single **inverted Ink card** here, full width.

**Copy (draft):**
- Eyebrow: `FULLY ON-PREMISE`
- Heading: **Your data never leaves your building. Not even for the AI.**
- Sub: *Arcscale deploys entirely on your own infrastructure, including the AI models. No cloud, no third-party APIs, no data sent outside.*
- Three points:
  - **On your servers:** the whole system, including the language models, runs on-premise.
  - **Nothing leaves:** no external AI services and no outbound data.
  - **Access by role:** people see only what they're allowed to, and every query is logged.

**Visual:** inside the card, a small line diagram of a building outline with every light stream contained inside it and none crossing the boundary.

Also mention on-premise in the hero sub (done above) and as a chip in the Ask anything demo (`ON-PREMISE MODEL`).

### 09 · Contact

- Eyebrow: `GET STARTED`
- Heading: **Bring us your data. We'll show you what it's been trying to tell you.**
- Sub: *A 30-minute walkthrough: we map your sources and show what one connected system would look like for your company.*
- Primary pill `Book a data walkthrough`, plus `contact@arcscalelabs.com`.

### Footer

Wordmark, the tagline *Data at the speed of light.*, links (How it works, Ask anything, Connectors, On-premise, Contact) and `© 2026 Arcscale Labs`. No Klui link.

---

## 6. What's removed from v2

- Klui, entirely: section, nav link and footer link
- Enterprise "three systems" section (machine intelligence, AI-native CRM, agentic workflows)
- Track record ledger
- "Custom systems: if you can describe it, we can build it"
- Old tagline in hero position ("Building systems of the Future, Today"). It can stay in the footer or metadata if wanted, but *Data at the speed of light* is the line now.
- **All v2 code.** v3 is a from-scratch rebuild. Nothing in `src/` (the WebGL engine, scenes, hands, products layer, ASCII hero, forge, compare, footer mark) or the v2 `index.html` and `styles.css` is reused. When the build starts, those files are deleted, not refactored. Brand assets (the wordmark, favicons, `public/` icons, the email signature and the company profile) are kept.

Removed projects can return later as a "Built by Arcscale" or case-studies page once the core story is live.

---

## 7. Animation and Three.js plan

v3 is a full-WebGL, scroll-driven experience built **from scratch** for a light, daylight look. No v2 code, scenes or animation logic is carried over. The ambition stays, and everything else is new and done better.

| # | Scene | Tech |
|------|------|------|
| 1 | Hero: laptop, source tiles and light streams into the screen, screen UI assembling | Three.js, pinned scroll |
| 2 | Problem: drifting, disconnected source cards | CSS/SVG plus scroll |
| 3 | How it works: Connect → Unify → Ask → Act, streams into the core lattice, link lines, answer and insight cards | Three.js, pinned scroll |
| 4 | Ask anything: typed query, answer, trace panel | DOM/CSS |
| 5 | Insight chains: chips linking in sequence | SVG line draw |
| 6 | Speed bars | CSS |
| 7 | Connectors: hover stream pulses | SVG/CSS |

**One canvas:** a single fixed WebGL canvas behind the pinned stage, with scenes 1 and 3 as states on one scroll timeline. This avoids two WebGL contexts.

**New foundations, decided at build time:** a clean scene and timeline architecture (one renderer, one scroll timeline, scenes as modules), GPU-driven particles (instanced or `Points` with shader-side motion along curves), and the screen UI rendered as a live texture. The build may add a small, maintained helper library (for example a scroll-timeline or easing library) if it earns its place, and nothing from v2.

**Budgets and fallbacks:**
- Cap device pixel ratio at 2 (1.5 on mobile). Pause rendering when the stage is off-screen or the tab is hidden.
- Particle counts are tuned per device tier: about 40k on desktop, about 10k on mobile.
- With `prefers-reduced-motion`, or if WebGL fails, show a static SVG or poster frame of each scene's final state, with all copy still present and readable.
- Mobile uses a shorter pin length and simplified camera moves. The laptop still shows, and the streams are fewer.
- The laptop is built from primitives (rounded boxes) or a small glTF of 300KB or less. Screen content is a canvas or DOM texture, so the UI on it stays crisp.

---

## 8. Decisions

| Topic | Decision |
|------|------|
| Product name | None. The system is just "Arcscale". |
| Industry | Lead with **manufacturing**. All examples use manufacturing scenarios. |
| Connectors | We can connect to anything, so name the important, widely used systems (§5 · 07) across ERP, CRM, shop floor, Excel, logbooks and documents. |
| Deployment | **Fully on-premise, including the AI models.** This is a headline differentiator (§5 · 08). |
| Customers and proof | A pilot is running, but the site doesn't mention customers, pilots, case studies, testimonials or performance numbers. Example insights are illustrative scenarios, not customer results. |
| Pricing and engagement model | Not mentioned anywhere. CTAs stay neutral ("Book a data walkthrough"). |
| Klui | Removed completely, including the footer. |
