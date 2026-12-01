# Blueprints & Community Library — Simple Guide

## What Is a Blueprint?
When an architect designs a house or a store, they do not invent doors, plumbing, and stairs from scratch every single morning — they start from a **proven blueprint** and customize it for the client.

In TruQalis, **Blueprints** are ready-made, battle-tested software starter plans built by experienced engineers and domain creators. Instead of staring at a blank screen for days, your team can pick a Blueprint and instantly bring ready-to-use **Requirement Documents, Database Designs, API Endpoints, and Quality Test Cases** straight into your project!

---

## Why Does Your Team Need Blueprints?
* **Save days of setup work:** Launch a new client project or startup idea in minutes instead of spending weeks writing basic login, billing, or industry tables from scratch.
* **Learn from proven industry standards:** Not sure what tables a Healthcare Clinic, FinTech Wallet, or Multi-Vendor Marketplace needs? Start from an expert-designed industry blueprint.
* **Plug in popular outside services fast:** Ready-made integration blueprints give you clean API and document setups for payments, messaging, shipping, CRM, accounting, and cloud tools.
* **Fewer mistakes with AI:** Giving your AI coding assistant a clean, expert Blueprint right from day one produces dramatically cleaner, more reliable software.

---

## The Six Blueprint Categories (Explore Library)
Inside **Blueprint Explore**, templates are neatly organized into **six Use Case categories** so you can find what you need in seconds:

### 1. Project
* Complete, end-to-end starter plans for full applications and products — great when kicking off a brand-new product from the ground up.

### 2. Integration
* Ready-made connection blueprints for popular third-party services — such as payment gateways (Stripe, Razorpay, PayPal), e-commerce platforms (Shopify), messaging & email tools (Twilio, WhatsApp, SendGrid), CRM & helpdesks, cloud storage, and analytics.
* Each Integration blueprint focuses on clean **Project Documents** and **REST API** specs tagged clearly by service type (like *Payments*, *Messaging*, *E-Commerce*, or *Storage*).

### 3. Revenue
* Proven money-making and billing systems — including SaaS recurring subscriptions, usage-based metered billing, multi-vendor marketplace split payouts, digital wallets & coin credits, affiliate referral rewards, dynamic coupons, and B2B invoicing.

### 4. Security
* Ready-to-use safety and access architectures — such as multi-step login (OTP / 2FA), team role permissions, audit trails, session protection, and privacy guardrails.

### 5. Domain
* Complete industry-specific business foundations — covering Healthcare & Telemedicine, FinTech & Lending, EdTech & Online Courses, Logistics & Fleet Tracking, Real Estate, Hospitality & Booking, HR & Payroll, Retail POS, and more.

### 6. Architecture
* Core engineering patterns for scalable systems — such as multi-tenant SaaS workspaces, background job queues, notification engines, webhook delivery systems, and modular microservices.

---

## Smart Filters & Detailed Previews
Before bringing any Blueprint into your project, you can inspect everything clearly:
* **Filter by Use Case or Tool Type:** Narrow results by category (*Project, Integration, Revenue, Security, Domain, Architecture*) or by included tools (*Document, Database, API, Testing*), and jump back anytime with **Back to All Categories**.
* **Read Clear Specifications:** Every Blueprint details page shows its version, creator, popularity/downloads, included tools, tags, and a clean, readable breakdown of what is inside.
* **Continue with Blueprint:** Click **Continue with Blueprint** to copy the exact tools and specifications straight into your project workspace so you can customize them freely!

---

## Two Types of Workspaces: Teams vs. Creators
TruQalis supports two complementary ways people work with Blueprints:

### 1. Organization / Team Workspaces (Builders)
* Built for startups, software agencies, product teams, and freelancers delivering private client projects.
* Browse the **Explore** catalog, clone any approved Blueprint into a private project, and customize every table, API, and slice for your client.

### 2. Creator Workspaces (Blueprint Authors)
* Built for experienced architects and domain specialists who love designing reusable templates for the community.
* Creators open their dedicated **Community** workspace, craft clean **Documents, Databases, APIs, and Testing suites**, choose which tools are visible, assign the right Use Case (*Project, Integration, Revenue, Security, Domain, Architecture*) and tags, and publish templates for platform approval so thousands of teams can build faster!

---

## Step-by-Step: How to Use a Blueprint
1. **Open TruQalis Studio** and click **Explore** in the sidebar.
2. **Pick a Use Case filter** (start with *Project* for a full app, *Integration* to connect an outside service, *Domain* for your industry, or *Revenue* for billing).
3. **Click any Blueprint card** to read its full overview and see which Studio tools are included.
4. **Click "Continue with Blueprint"** and choose your target project.
5. **Customize freely** — your project now has ready-made tables, APIs, or document slices that you can edit, expand, and share with your AI coding assistant right away!

---

# Part 2: Developer Reference

> **For Developers:** This section maps **Community Blueprints & Explore** to its Creator vs. Organization UI routes, Express endpoints, and dedicated `Community*` MongoDB collections.

## 1. End-to-End Blueprint Lifecycle

```mermaid
flowchart LR
    Creator["Creator Workspace\n(/community & /community/:id)"] -->|"POST /api/community/make-public"| CommDB[("MongoDB\n(CommunityProject, CommunityDiagram,\nCommunityApi, CommunityFrd, CommunityTesting)")]
    Admin["Admin Console\n(TemplatesTab.jsx)"] -->|"Moderates & Approves"| CommDB
    CommDB -->|"GET /api/explore &\nGET /api/explore/data/:id"| Explore["Explore Pages\n(/explore & /explore/:id)"]
    Explore -->|"Continue with Blueprint"| TargetProj["Target Project\n(Local Dexie + Cloud Sync)"]
```

## 2. Key Codebase Files (`client/`)

| File / Folder | Plain-English Role |
| :--- | :--- |
| `client/src/pages/ExplorePage.jsx` | Public catalog browser mounted at `/explore`. Orders Use Case categories as **`Project → Integration → Revenue → Security → Domain → Architecture`**, filters by tool type, and includes the *Back to All Categories* reset control. |
| `client/src/pages/ExploreDetailsPage.jsx` | Blueprint preview page at `/explore/:id`. Renders inline project specifications, Markdown description, and the **Continue with Blueprint** cloning flow. |
| `client/src/pages/CommunityPage.jsx` | Dashboard for `creator` workspaces (`/community`, guarded by `RestrictWorkspaceRoute` in `App.jsx`). Lists creator templates with Use Case & tool filters. |
| `client/src/pages/CommunityChildPage.jsx` | Creator workspace editor (`/community/:id`) for editing blueprint metadata (`useCase`, `version`, `tags`), toggling visible vs. hidden tools, and publishing. |
| `client/src/components/Community/CommunityProjectMemberModal.jsx` | Manages collaborators invited to co-author a community blueprint. |
| `client/src/data/seeds.js` & `db.templates` (`_c_asset_04`) | Built-in local starter seeds available offline inside the Studio. |

## 3. Cloud Database Models (`server/models/`)

Community blueprints are stored in isolated collections separate from private team projects so public reads never touch private workspace tables:
* `CommunityProject.js` — top-level catalog card (`title`, `description`, `useCase`, `tags[]`, `version`, `enabledTools[]` / `hiddenTools[]`, `status`, `featured`, `downloads`, `creatorId`, `teamId`).
* `CommunityDiagram.js` — database schema & ERD snapshot for the blueprint.
* `CommunityApi.js` — REST API endpoints & schemas snapshot for the blueprint.
* `CommunityFrd.js` — document slices, architecture diagrams, and research sheets snapshot.
* `CommunityTesting.js` — QA test suite snapshot.
* `BlueprintDownload.js` — tracks unique/total blueprint clone events.
* `Template.js` — general template metadata model.

## 4. Backend Express API Routes (`server/`)

| Method & Route | File | What It Does |
| :--- | :--- | :--- |
| `GET /api/explore` | `routes/explore.js` | Lists published/approved `CommunityProject` cards for the Explore gallery. |
| `GET /api/explore/data/:blueprintId` | `routes/explore.js` | Returns the full bundled tool data (`CommunityDiagram`, `CommunityApi`, `CommunityFrd`, `CommunityTesting`) when inspecting or cloning. |
| `POST /api/explore/download/:blueprintId` | `routes/explore.js` | Records a `BlueprintDownload` and increments the blueprint's download counter. |
| `GET /api/community/mine` | `routes/community.js` | Lists blueprints owned by or shared with the logged-in creator. |
| `POST /api/community/template` | `routes/community.js` | Creates a new blank creator blueprint project. |
| `PUT /api/community/:id` | `routes/community.js` | Updates blueprint title, description, `useCase`, `version`, `status`, and `tags`. |
| `PATCH /api/community/:id/tools` | `routes/community.js` | Updates `hiddenTools` / enabled tools for the blueprint. |
| `POST /api/community/make-public` | `routes/community.js` | Snapshots studio artifacts into the `Community*` collections for public Explore release. |

## 5. Where to Make Changes (Developer Tips)

* **Adding a new Use Case category:** Add the category label consistently in four places: `ExplorePage.jsx` (category order array), `CommunityPage.jsx` (filter dropdown), `CommunityChildPage.jsx` (Project Overview Use Case selector), and `CommunityProject.js` (if enum-restricted).
* **Cloning logic:** When modifying how **Continue with Blueprint** merges data into an existing project, inspect `ExploreDetailsPage.jsx` to verify how each selected tool writes into Dexie (`db.diagrams`, `db.apiDesigns`, `db.frdDocuments`, `db.testingDesigns`) and syncs to the backend.
