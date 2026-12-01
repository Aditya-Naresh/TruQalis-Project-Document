# Public Website & Getting Started Portal — Simple Guide

## What Is the TruQalis Public Website?
The **Public Website** is the welcoming front door to the entire TruQalis ecosystem. Anyone can open it in any phone, tablet, or computer web browser to:
* Understand what TruQalis does in plain language,
* Explore how the 7 Studio tools, AI Connection, and 16 profit-protection guardrails work,
* Read clear platform documentation,
* Check honest Coin-based pricing,
* Browse specialist engineering squads, and
* **Create a new team workspace + claim their 1 Free Welcome Coin in minutes!**

---

## Tour of Every Section on the Website

### 1. Main Home Page (Quick Visual Walkthrough)
* Introduces TruQalis clearly for both **Business Founders** and **Technical Teams**.
* Walks visitors through the simple journey from raw idea → structured visual planning → grounded AI building → transparent client delivery.
* Showcases the three core pillars of the ecosystem: **Unified Execution Studio**, **AI Grounding (MCP)**, and **Domain Specialist Squads**.

### 2. Unified SDLC Guardrails Page ("Stopping the 16 Project Traps")
* Explains the **16 everyday problems** that cause software projects to run late or lose money (like unclear requirements, scope creep, scattered tools, and painful handovers) and shows clearly how TruQalis guards against every single one, alongside **18 highlight capabilities**.

### 3. AI Connectivity Page (How AI Plugs In)
* Gives a clear, visual explanation of how TruQalis turns your project's databases, APIs, slices, and tasks into smart, searchable context for your favorite AI coding editors and chat tools — without technical confusion.

### 4. Public Documentation Center
* An organized, searchable learning hub with sidebar navigation where visitors and new teammates can read helpful guides organized by topic:
  * *AI & MCP Connection*
  * *Project Guardrails*
  * *Talent Marketplace*
  * *Execution Tools*
  * *System Foundations*

### 5. Specialist Services & Marketplace Preview
* Lets founders and business leaders explore pre-vetted software engineering services across AI, Full-Stack Web/Mobile, Cloud, Data, UI/UX Design, and Quality Assurance — complete with clear delivery phases, expected deliverables, common questions, and a direct inquiry form.

### 6. Honest Coin Pricing Page
* Explains TruQalis's **Zero-Subscription, Pay-As-You-Go Coin Model** in plain daylight:
  * **1 Free Project Credit Coin** welcome bonus for every new account,
  * **Project Credit Coin** (1 Coin = 1 new project for 30 full days with unlimited collaborators),
  * **Project Renew Coin** (1 Coin = +30 days extension or instant reactivation anytime later with zero data loss).

### 7. About, Help Center & Legal Pages
* Includes the company story and mission (**About**), frequently asked questions and support contact (**Help**), and clear **Privacy Policy** and **Terms of Service** pages.

---

## Easy New Team Sign-Up & Studio App Download
Starting on TruQalis takes just a couple of minutes:
1. **Click "Register" or "Claim Free Coin"** on the website.
2. **Choose your workspace type** (*Organization / Team* for building client & company projects, or *Creator* for publishing reusable Community Blueprints).
3. **Pick a unique Workspace Name** — TruQalis checks instantly to make sure your team name is available.
4. **Verify your account** and receive your **1 Free Project Credit Coin** automatically.
5. **Install TruQalis Studio** — right from the welcome screen (or Download page), install the fast TruQalis Studio desktop/web app onto your computer in one click and start building your first project immediately!

---

# Part 2: Developer Reference

> **For Developers:** The `website/` workspace (`d:\TruQalis\website`) is a **Next.js 16.2 (App Router) + React 19 + TypeScript 5.7 + Tailwind CSS 4.2** application running on port `3000` in local development.

## 1. Team Onboarding & Registration Flow

```mermaid
sequenceDiagram
    participant Visitor as "Browser (website /register)"
    participant Server as "Express Server (Port 5000)"
    participant Mongo as "MongoDB (User, Team, TeamMembership, OTP)"
    participant PWA as "TruQalis Studio PWA (/download)"

    Visitor->>Server: "POST /api/auth/check-workspace (validates unique slug)"
    Visitor->>Server: "POST /api/auth/send-otp & /verify-otp"
    Visitor->>Server: "POST /api/auth/register-team (owner + workspaceType)"
    Server->>Mongo: "Creates User, Team (1 Free Coin), TeamMembership"
    Server-->>Visitor: "Success + Redirects to /register-success"
    Visitor->>PWA: "Installs Studio Desktop/Mobile PWA"
```

## 2. Next.js App Router Map (`d:\TruQalis\website\`)

| Route | Source File | Plain-English Role |
| :--- | :--- | :--- |
| `/` | `app/page.tsx` | Main marketing landing page (hero, 3-step bar, platform pillars, Founder vs. Tech Team sections). |
| `/sdlcplatform` | `app/sdlcplatform/page.tsx` | Showcases the **16 Challenges Guarding** matrix and **18 Key Features**. |
| `/ai-connectivity` | `app/ai-connectivity/page.tsx` | Visualizes the MCP chunking → embedding → hybrid vector/keyword search pipeline and supported IDEs. |
| `/document` & `/document/[slug]` | `app/document/page.tsx` & `[slug]/page.tsx` | Public technical documentation portal driven by `lib/document-data.ts`, `components/document-sidebar.tsx`, and `components/document-detail-client.tsx`. |
| `/pricing` | `app/pricing/page.tsx` | Renders the Coin-based Pay-As-You-Go pricing page (Welcome Gift Banner, Project Credit Coin, Project Renew Coin). |
| `/register` & `/register-success` | `app/register/page.tsx` & `register-success/page.tsx` | Multi-step workspace registration (`organization` vs. `creator`) and post-signup PWA install guide. |
| `/about`, `/help`, `/policy`, `/terms` | `app/about/...`, `app/help/...` | Company story, FAQ/support center, privacy policy, and terms of service. |
| `/sitemap.xml` & `/robots.txt` | `app/sitemap.ts` & `app/robots.ts` | Dynamic SEO metadata routes generated automatically at build time. |

## 3. Shared UI Components & Data (`website/`)

* `components/navigation-bar.tsx` & `components/footer.tsx` — Top responsive navbar (with 3-stop gradient `Q` wordmark) and site footer.
* `components/cta-section.tsx` & `components/text-carousel.tsx` — Reusable animated call-to-action banners and hero text rotators (`framer-motion`).
* `components/enquiry-modal.tsx` — Service inquiry modal for prospective enterprise clients.
* `lib/document-data.ts` — Structured documentation articles categorized under `ai-mcp`, `guardrails`, `marketplace`, `execution`, and `architecture`.

## 4. Where to Make Changes (Developer Tips)

* **Adding or editing a public docs article on the website:** Add or edit the entry inside `website/lib/document-data.ts` — both `/document` and `/document/[slug]` render automatically from that list.
* **Environment URLs:** Optional public URLs (`NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_STUDIO_URL`) configure cross-links between the marketing site and the deployed Studio PWA.
