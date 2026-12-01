# Specialist Teams & Talent Marketplace — Simple Guide

## What Is the TruQalis Talent Marketplace?
When a startup founder, enterprise leader, or busy agency needs extra hands to build a software feature, hiring usually feels like a gamble:
* Hiring **solo freelancers** who have never worked together means *you* have to spend weeks managing strangers, resolving miscommunications, and hoping the pieces fit together.
* Hiring **traditional big consultancies** often means huge markups, slow timelines, and opaque monthly retainers.
* Traditional freelance marketplaces also take **10% to 20% commission** out of every milestone payment, making projects more expensive for clients and less profitable for builders.

The **TruQalis Talent Marketplace** solves this by connecting businesses directly with **pre-formed, domain-specialized software teams ("Squads")** that already work together smoothly and build using proven **TruQalis Blueprints** — with a **0% platform commission model**!

---

## Why Hire a Pre-Formed "Domain Squad" Instead of Solo Contractors?

### 1. Ready-Made Team Chemistry
* Instead of piecing together separate strangers, each Squad is a complete, cohesive pod — typically including a **Lead Solution Architect**, **Senior Developers**, **UI/UX or AI Specialists**, and a **Quality Assurance Lead** who already have a proven track record delivering together.

### 2. True Industry & Technical Specialization
Squads are vetted for real-world results in specific areas rather than claiming to "do everything":
* **Full-Stack Web & Mobile Product Squads**
* **AI, Smart Agents & Automation Squads**
* **Cloud, Infrastructure & Security Squads**
* **Product UI/UX & Design System Squads**
* **Data Pipelines & Analytics Squads**
* **Automated Quality Testing (QA) Squads**
* Plus industry compliance experience for sensitive fields like **FinTech** (payments & ledgers), **HealthTech** (patient privacy), **E-Commerce**, and **SaaS**.

### 3. Built on Clear Blueprints & Live Transparency
* Squads do not build behind closed doors. They model your database, lock API rules, plan sprints, and share progress through TruQalis's **Client Transparency Panel** so you can verify milestones every step of the way.

### 4. 100% Client Ownership & 0% Commission
* Every line of code, design file, database plan, and document belongs **100% to your company**.
* TruQalis charges **0% commission** on contracts between clients and squads (with upcoming **Lead Reveal Coins** letting squads unlock verified client briefs fairly without middleman cuts).

---

## What You Can Inspect Before Reaching Out
Every Squad & Service page in the Talent Marketplace lays everything out clearly before you ever hop on a call:
* **Verification & Turnaround Badges:** See verification status, typical delivery timeline, team makeup, and starting engagement structure at a glance.
* **4-Phase Delivery Roadmap:** See how the team works step by step — *1. Discovery & Data Blueprint → 2. API & Screen Agreement → 3. Focused Sprint Building → 4. Quality Sign-Off & Handover*.
* **Concrete Deliverables List:** Know upfront exactly what finished assets you will receive at handover.
* **Real Case Studies & Answers:** Read verified past project outcomes and plain-English answers to common questions.

---

## Step-by-Step: How to Find & Connect with a Squad
1. **Open the Talent Marketplace** and search by keyword or click a domain category filter (like *AI Systems*, *Full-Stack*, *Cloud*, or *FinTech*).
2. **Compare Squad Cards** to review each team's specialty, roles, and typical delivery speed.
3. **Open a Squad's Detail Page** to inspect their step-by-step methodology, exact deliverables, and past case studies.
4. **Click "Hire Squad" or "Connect"** to fill out a simple project brief sharing your goals, target timeline, and estimated budget range.
5. **Meet the Lead Architect** for an alignment session, lock in your project blueprint inside TruQalis, and watch your product come to life with live milestone visibility!

---

# Part 2: Developer Reference

> **For Developers:** The Talent Marketplace spans two places: the standalone public **Next.js 16.2 portal** in `d:\TruQalis\talents` (default port `3001`) and the **in-Studio Marketplace view** inside `d:\TruQalis\client`.

## 1. Squad Discovery & Engagement Flow

```mermaid
flowchart LR
    Data["marketplace-services-data.ts\n(MARKETPLACE_SERVICES[])"] --> Catalog["talents/app/page.tsx\n(Search + Category Filter + SquadCard)"]
    Catalog -->|"/squads/[slug]"| Detail["squad-detail-view.tsx\n(4 Phases, Deliverables, Case Studies)"]
    Catalog -->|"Hire / Connect"| Modal["hire-squad-modal.tsx\n(Captures Scope, Timeline & Budget)"]
    Detail -->|"Hire / Connect"| Modal
```

## 2. Key Codebase Files

### A. Public Talents Web App (`d:\TruQalis\talents\`)

| File / Folder | Plain-English Role |
| :--- | :--- |
| `app/page.tsx` | Main marketplace home page (`http://localhost:3001`). Computes unique domain categories dynamically, filters squads by title/description/category/techStack/deliverables, and renders marketplace FAQs. |
| `app/squads/[slug]/page.tsx` | Dynamic route rendering the deep-dive blueprint and case studies for a single squad. |
| `components/squad-card.tsx` | Summary card displaying verification badge, domain category, team roles, turnaround time, and tech tags. |
| `components/squad-detail-view.tsx` | Detailed view of execution phases, concrete deliverables, tech stack groups, testimonials, and technical FAQs. |
| `components/hire-squad-modal.tsx` | Interactive inquiry modal capturing client requirements, target milestones, and budget range. |
| `components/talent-navbar.tsx` & `talent-footer.tsx` | Marketplace navigation header (with direct *Hire a Squad* trigger) and footer. |
| `lib/marketplace-services-data.ts` | Single source of truth defining `ServiceDetail` TypeScript types and the `MARKETPLACE_SERVICES` catalog array. |

### B. In-Studio Marketplace View (`d:\TruQalis\client\`)

| File / Folder | Plain-English Role |
| :--- | :--- |
| `client/src/pages/MarketplacePage.jsx` | Mounted at `/marketplace` inside TruQalis Studio PWA for browsing client opportunity briefs and leads. |
| `client/src/components/Marketplace/MarketplaceCard.jsx` & `LeadDetailsModal.jsx` | Renders opportunity brief cards and the detailed brief modal (seeded by `client/src/data/dummyMarketplaceLeads.js` ahead of Lead Reveal Coin rollout). |

## 3. Where to Make Changes (Developer Tips)

* **Adding a new Domain Squad:** Add a new `ServiceDetail` object to `MARKETPLACE_SERVICES` in `talents/lib/marketplace-services-data.ts` with a unique `slug`. The category filter pill on `app/page.tsx` and the `/squads/[slug]` detail page will pick it up automatically!
* **Port reminder when running locally:** Both `talents` (`next dev -p 3001`) and `mcp` (`PORT=3001`) default to port `3001`. If running both at the same time on one machine, start `talents` on another port (e.g., `npx next dev -p 3002`) or change `PORT` in `mcp/.env`.
