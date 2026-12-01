# TruQalis Documentation Hub (`document/`)

Welcome to the official **TruQalis** documentation folder!

Every guide inside this folder is written in **clear, simple English** and follows a consistent **Two-Part Layout** so both non-technical teammates and engineers can find exactly what they need fast:

* **Part 1 — Simple Guide:** Explains what the feature is, why it exists, what problems it solves, and how to use it step by step without confusing jargon.
* **Part 2 — Developer Reference:** Maps the feature directly to its real codebase files, local Dexie & MongoDB schemas, Express & MCP routes, visual Mermaid data-flow diagrams, and *"Where to make changes"* maintenance tips.

---

## Where Should You Start? (Reading Order by Role)

### 1. Brand-New Developer Joining TruQalis
1. [**PlatformOverview.md**](./PlatformOverview.md) — Understand the product vision, 4-step workflow, and Coin model in 5 minutes.
2. [**DeveloperSetup.md**](./DeveloperSetup.md) — Set up Node, MongoDB, `.env` files, ports, and start the apps locally.
3. [**TechStack.md**](./TechStack.md) — Learn how the 6 monorepo apps, encrypted local Dexie DB, PWA shell, and caching work together.
4. [**ServerBackend.md**](./ServerBackend.md) & [**MCP.md**](./MCP.md) — Understand backend routes, 34 Mongoose models, and the AI retrieval/write server.

### 2. Founder, Product Manager, or Business Lead
1. [**PlatformOverview.md**](./PlatformOverview.md) — Market shift, 28 industry challenges solved, and Pay-As-You-Go Coin pricing.
2. [**WebsitePortal.md**](./WebsitePortal.md) & [**TalentMarketplace.md**](./TalentMarketplace.md) — Public onboarding, 16 project guardrails, and 0%-commission Domain Squads.
3. [**BluePrint.md**](./BluePrint.md) & [**ClientPanel.md**](./ClientPanel.md) — Reusable starter blueprints and live white-label client transparency.
4. Read **Part 1** of any of the **7 Studio Tool Guides** below.

### 3. Frontend Studio Engineer (`client/`, `website/`, `talents/`, `admin/`)
1. [**DeveloperSetup.md**](./DeveloperSetup.md) & [**TechStack.md**](./TechStack.md) — Vite/Next ports, `<PwaOnlyRoute>`, and stealth Dexie storage.
2. Jump straight to **Part 2** of the specific Studio tool or portal guide you are editing below.

### 4. Backend & AI Integration Engineer (`server/`, `mcp/`)
1. [**DeveloperSetup.md**](./DeveloperSetup.md) — Backend & MCP environment variables and Atlas vector index setup.
2. [**ServerBackend.md**](./ServerBackend.md) — 14 Express route groups, L1/L2 cache invalidation, RBAC, and local-to-cloud sync.
3. [**MCP.md**](./MCP.md) — 12 MCP tools, 9 chunkers, 8 structured writers, hybrid RRF search, and 3-layer PII/secret redactor.

---

## How These Guides Map to the Monorepo

```mermaid
flowchart TB
    Overview["PlatformOverview.md\n& TechStack.md\n& DeveloperSetup.md"] --> PublicApps["Public Web Portals\n• WebsitePortal.md (website/)\n• TalentMarketplace.md (talents/)"]
    Overview --> StudioApp["TruQalis Studio PWA (client/)\n• databaseTool.md\n• RestApiTool.md\n• documentSliceTool.md\n• ProjectManagementTool.md\n• TestingTool.md\n• AiApiModelConfigTool.md\n• StateTool.md\n• BluePrint.md & ClientPanel.md"]
    Overview --> AdminApp["Super-Admin Console (admin/)\n• AdminConsole.md"]
    Overview --> Backends["Core API & AI Servers\n• ServerBackend.md (server/)\n• MCP.md (mcp/)"]
```

---

## Complete File Index (All 17 Guides)

### A. Platform Vision, Portals & Ecosystem
| File | Part 1: Simple Guide | Part 2: Developer Reference |
| :--- | :--- | :--- |
| [**PlatformOverview.md**](./PlatformOverview.md) | Vision, 5 market shifts, 28 challenges solved & Coin pricing | 4-step code mapping, `RecentProjectChildPage.jsx` tool wiring & brand hex tokens |
| [**WebsitePortal.md**](./WebsitePortal.md) | Public landing, 16 SDLC guardrails, docs hub & team signup | `website/` Next.js 16 App Router pages, `document-data.ts` & `/api/auth/*` signup flow |
| [**TalentMarketplace.md**](./TalentMarketplace.md) | Pre-formed Domain Squads, phases, deliverables & 0% commission | `talents/` Next.js app (`marketplace-services-data.ts`) + Studio `MarketplacePage.jsx` |
| [**BluePrint.md**](./BluePrint.md) | 6 Use Case categories (*Project → Architecture*) & *Continue with Blueprint* | `Explore*` & `Community*` pages, `/api/explore`, `/api/community` & `Community*` models |
| [**ClientPanel.md**](./ClientPanel.md) | Password-protected, custom-branded client dashboard & discussions | `/client-portal/:id` routing outside PWA guard, `Project.transparencyConfig` & `/api/public/*` |

---

### B. The 7 Core Studio Tools (`client/` + `server/` + `mcp/`)
| File | Part 1: Simple Guide | Part 2: Developer Reference |
| :--- | :--- | :--- |
| [**databaseTool.md**](./databaseTool.md) | Visual SQL tables & NoSQL collections, sample rows & exports | `DbSchemaPage.jsx`, 9 code generators, `Diagram` / `DevelopmentDatabase` & `dbmlWriter.js` |
| [**RestApiTool.md**](./RestApiTool.md) | Visual API designer, DB field picker, Simulator & OpenAPI/Postman | `ApiBuilderPage.jsx`, `EndpointWidget/*`, `importExportUtils.js`, `ApiDesign` & `apiDocWriter.js` |
| [**documentSliceTool.md**](./documentSliceTool.md) | 16-category **Slices**, **Architecture** diagrams, **Research** sheets & PDF **Composer** | `DocStudio.jsx`, `SliceCard.jsx`, `EditOverlay.jsx`, `FrdDocument` & `markdownWriter.js` |
| [**ProjectManagementTool.md**](./ProjectManagementTool.md) | **Kanban Board**, **Sprint Planner**, **WBS** & **TimeFrame** schedule | `ManagementPage.jsx`, `Management*` models, `/api/management/*` & `tasksWriter.js` |
| [**TestingTool.md**](./TestingTool.md) | **Functionality**, **Usability** & **Security** checklists + pass-rate bar | `TestingPage.jsx`, `TestingMetricsBar.jsx`, `TestingDesign`, `/api/testing/:id` & `testingWriter.js` |
| [**AiApiModelConfigTool.md**](./AiApiModelConfigTool.md) | AI system prompts, `{{variables}}`, model dials & live cost calculator | `ApiModelOptimizerPage.jsx`, `TokenInspectorModal.jsx`, `ApiModelOptimizer` & `modelConfigWriter.js` |
| [**StateTool.md**](./StateTool.md) | Project Health Score, coverage stats, velocity & **Ripple-Effect Warnings** | `AnalyticsPage.jsx`, `LifecycleContext`, `ImpactAnalysisContext`, `ImpactReport` & `lifecycleWriter.js` |

---

### C. AI Connection, Cloud Backend, Architecture & Local Setup
| File | Part 1: Simple Guide | Part 2: Developer Reference |
| :--- | :--- | :--- |
| [**MCP.md**](./MCP.md) | Connecting 13+ AI tools, Living Memory & automatic 3-layer secret shield | 12 MCP tools, `/api/v1/*` & `/mcp` transports, 9 chunkers, 8 writers & hybrid RRF search |
| [**ServerBackend.md**](./ServerBackend.md) | 3-layer team permissions, instant cloud backup & changes-only sync | `server/index.js` & `cluster.js`, L1/L2 cache, 14 route groups & all 34 Mongoose models |
| [**AdminConsole.md**](./AdminConsole.md) | Two-step OTP admin gate, live platform totals & blueprint moderation | `admin/` Vite app (`AdminAuthContext.jsx`), 6 admin tabs, `adminAuth.js` & `dashboardController.js` |
| [**TechStack.md**](./TechStack.md) | Why TruQalis feels instant, safe offline, and reliable in the cloud | Full 6-app stack matrix, stealth encrypted Dexie (`_pwa_runtime_asset_cache`), `sw.js` & Vite chunks |
| [**DeveloperSetup.md**](./DeveloperSetup.md) | Which workspaces to run locally for your daily task | Ports, Vite proxies, `.env` variables, start/build/test commands & local troubleshooting fixes |

---

## Keeping Documentation Fresh (Contributor Checklist)
Whenever you add or modify a feature in the codebase, keep these guides accurate by updating the matching file:
1. **Keep Part 1 non-technical:** Explain user-facing changes in simple everyday words at the top of the guide.
2. **Keep Part 2 exact:** Update file names, Express/MCP routes, Dexie/Mongoose models, or `.env` keys in **Part 2: Developer Reference** (and [**DeveloperSetup.md**](./DeveloperSetup.md) if setup or ports change).
3. **Root overview:** For a single-page summary at the repository root, see [**../projectoverview.md**](../projectoverview.md).
