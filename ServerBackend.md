# Cloud Sync, Team Permissions & Data Safety — Simple Guide

## What Happens Behind the Scenes?
When five teammates work on the same TruQalis project from different cities — while a client checks the Client Panel and an AI coding editor reads the API plan — something has to coordinate all of that safely and instantly.

The **TruQalis Cloud Sync & Team Engine** is the quiet, reliable back-office brain of the platform. You never have to click complicated "server settings" to use it — it works automatically in the background to manage **safe logins, team permissions, instant cloud backup, community blueprints, and email alerts**.

---

## Key Capabilities Explained in Everyday Words

### 1. Safe Logins & Account Protection
* Handles new workspace sign-ups, daily sign-ins, password resets, email verification codes, and smooth session renewals so you are not interrupted while working.
* Automatically switches cleanly between multiple workspaces if you belong to more than one agency or team.

---

### 2. Three Levels of Team Control (Who Can Do What?)
TruQalis gives business owners complete peace of mind over who can view or edit sensitive client projects through **three clear layers of permissions**:

#### Layer 1: Workspace Roles (Company-Wide)
* **Owner:** Full control over the company workspace, billing coins, projects, and members.
* **Admin:** Helps manage teammates, create projects, and oversee day-to-day operations.
* **Member:** Collaborates on the specific projects they are invited into.

#### Layer 2: Project Roles (Per Project)
Inside each individual project, you can set a teammate's access level:
* **Project Admin:** Can manage project settings, invite teammates, configure the Client Panel, and generate AI Connection keys.
* **Editor:** Can actively design, write, and update plans inside their assigned Studio tools.
* **Viewer:** Can read and inspect plans safely without changing anything.

#### Layer 3: Individual Per-Tool Switches (Focus Without Clutter!)
Not everyone needs to see all 7 Studio tools! Inside any project, you can turn individual tools **On** or **Off** per project or per teammate:
* Give your **Database Architect** access to *Database Schema* and *REST API Builder*.
* Give your **Product Manager** access to *Project Document*, *Project Management*, and *Stats*.
* Give your **QA Tester** access to *Testing Management* and *Project Document*.
Everyone sees a clean, focused workspace tailored to their exact job!

---

### 3. Automatic Backup, Restore & Smart "Changes-Only" Sync
* **Instant Restore When You Sign In:** Log in on a brand-new laptop, and TruQalis pulls all your authorized team projects down from the cloud in parallel so your full workspace is ready right away.
* **Continuous Cloud Backup:** Every table, API, document slice, diagram, research sheet, sprint task, test case, and AI prompt configuration is safely backed up to the cloud.
* **Smart Delta Sync (Sends Only What Changed):** Instead of re-saving your entire project every time you fix one typo on a task card, TruQalis sends **only the tiny piece that changed** — keeping collaboration lightning-fast even on slow internet connections!

---

### 4. Powering Blueprints, Client Portals & Helpful Emails
* **Blueprint Library Engine:** Stores Creator templates, serves approved blueprints to the **Explore** page, and counts community downloads.
* **Client Portal Guard:** Verifies each client's project password and delivers only the specific read-only modules and discussion threads you approved for sharing.
* **Clean Email Notifications:** Sends timely verification codes, password recovery links, and workspace updates using clean, readable email templates.

---

### 5. Built to Stay Fast as Your Team Grows
* Runs across multiple processor lanes at once so if one lane ever hiccups, another takes over immediately with zero downtime.
* Keeps frequently opened team projects warm in ultra-fast memory so opening tools feels snappy all day long.

---

# Part 2: Developer Reference

> **For Developers:** The `server/` workspace (`d:\TruQalis\server`) is the central **Node.js + Express 4.18 + Mongoose 7.0** multi-tenant backend (default port `5000`), backed by L1 in-memory `lru-cache` and optional L2 `ioredis` Pub/Sub invalidation.

## 1. Local-to-Cloud Sync & Auth Refresh Flow

```mermaid
flowchart LR
    PWA["Client Studio PWA\n(utils/api.js + data/db.js)"] <-->|"HttpOnly Cookies (jwt_access / jwt_refresh)\n+ Silent 401 Refresh"| AuthMW["auth.js Middleware\n& rateLimiter.js"]
    AuthMW --> Cache["L1 RAM LRU (0.17ms)\n+ L2 Redis Pub/Sub (0.40ms)"]
    Cache <-->|"Cache Miss or Write Eviction"| Controllers["13 Express Controllers\n(/api/project/backup, /restore,\n/sync-delta & Granular CRUD)"]
    Controllers <-->|".lean() + Compound Indexes"| Mongo[("MongoDB Atlas\n(34 Mongoose Models)")]
```

## 2. Core Entry, Config & Middleware Files (`d:\TruQalis\server\`)

| File | Plain-English Role |
| :--- | :--- |
| `server/index.js` | Configures `helmet`, `compression` (Gzip level 4), `cors` (`credentials: true`), 2 MB default JSON parser + 25 MB `bulkJson` parser for heavy studio routes, HTTP Keep-Alive (`65000ms`), and mounts all 14 route groups + `/api/admin/*`. |
| `server/cluster.js` | Production multi-core process manager (`npm run start:cluster`) spawning workers across CPU cores with automatic crash recovery. |
| `server/config/db.js` & `config/redis.js` | Connects Mongoose to MongoDB and initializes `ioredis` clients (gracefully falling back when `ENABLE_REDIS` / `REDIS_URI` is unset). |
| `server/utils/cache.js` | Two-tier cache (`LRUCache` + Redis) with `invalidateTeamRestoreCache(teamId)` broadcasting across workers on `truqalis:cache:invalidate`. |
| `server/middleware/auth.js` & `adminAuth.js` | Validates `jwt_access` cookies / Bearer tokens and enforces workspace/admin roles. |
| `server/middleware/rateLimiter.js` & `errorHandler.js` | Protects `/api` (`globalLimiter`) and `/api/auth` (`authLimiter`) from brute-force abuse and formats errors consistently. |
| `server/utils/sendEmail.js` & `emailTemplates.js` | Sends OTP codes, password reset links, and team invites via `nodemailer`. |

## 3. Complete Route & Controller Directory (`server/routes/`)

| Base Path | Route File | Controller | Primary Endpoints & Purpose |
| :--- | :--- | :--- | :--- |
| `/api/auth` | `auth.js` | `authController.js` | `/register-team`, `/check-workspace`, `/login`, `/verify-login-otp`, `/send-otp`, `/verify-otp`, `/send-admin-otp`, `/verify-admin-otp`, `/refresh-token`, `/switch-team`, `/forgot-password`, `/reset-password/:token`, `/me`, `/logout` |
| `/api/team` | `team.js` | `teamController.js` | `GET / POST / PUT / DELETE /members`, `GET /memberships`, `PUT /settings` (`owner`, `admin`, `member` roles) |
| `/api/project` | `project.js` | `projectController.js` | `POST /sync`, `POST /backup`, `GET /restore`, `GET /sync-delta`, `GET /accessible`, `DELETE /:projectId`, `/:projectId/members` (per-project roles + 7 tool toggles), `PUT /:projectId/transparency`, `/:projectId/mcp-key` |
| `/api/diagram` | `diagram.js` | `diagramController.js` | Visual ERD sync & CRUD (`Diagram`, `DiagramData`) |
| `/api/dev-db` | `devDb.js` | `devDbController.js` | Normalized SQL/NoSQL tables & mock data (`DevelopmentDatabase`) |
| `/api/apidesign` | `apiDesign.js` | `apiDesignController.js` | REST API widgets & OpenAPI schemas (`ApiDesign`) |
| `/api/frd` | `frd.js` | `frdController.js` | Document slices, Mermaid sheets, research sheets & Composer (`FrdDocument`, `FrdDocumentData`) |
| `/api/designboard` | `designBoard.js` | `designBoardController.js` | Visual board pages (`DesignBoard`, `DesignBoardData`) |
| `/api/management` | `management.js` | `managementController.js` | Kanban columns, sprints & tasks (`AgileManagement`, `ManagementColumn`, `ManagementSprint`, `ManagementTask`) |
| `/api/testing` | `testingDesign.js` | `testingDesignController.js` | QA test suites (`TestingDesign`) |
| `/api/model-optimizer` | `apiModelOptimizer.js` | `apiModelOptimizerController.js` | AI prompts, variables & parameters (`ApiModelOptimizer`) |
| `/api/community` | `community.js` | *(inline)* | Creator blueprint authoring, tool visibility & publishing |
| `/api/explore` | `explore.js` | *(inline)* | Public blueprint catalog, full payload fetch & download counter |
| `/api/public` | `public.js` | `publicController.js` | Password-gated Client Transparency Portal & discussions |
| `/api/admin/*` | `index.js` | `dashboardController.js` | Super-admin overview, users, workspaces, projects & templates |

## 4. Complete Inventory of All 34 Mongoose Models (`server/models/`)

1. **Identity & Multi-Tenancy (4):** `User.js`, `OTP.js`, `Team.js`, `TeamMembership.js`
2. **Project Governance, Memory & Impact (8):** `Project.js`, `ProjectMemory.js`, `ChangeLog.js`, `LifecycleEvent.js`, `Dependency.js`, `ImpactReport.js`, `Notification.js`, `AiChat.js`
3. **Studio Tool Artifacts (14):** `Diagram.js`, `DiagramData.js`, `DevelopmentDatabase.js`, `ApiDesign.js`, `FrdDocument.js`, `FrdDocumentData.js`, `DesignBoard.js`, `DesignBoardData.js`, `AgileManagement.js`, `ManagementColumn.js`, `ManagementSprint.js`, `ManagementTask.js`, `TestingDesign.js`, `ApiModelOptimizer.js`
4. **Community Blueprints & Client Portal (8):** `Template.js`, `CommunityProject.js`, `CommunityDiagram.js`, `CommunityApi.js`, `CommunityFrd.js`, `CommunityTesting.js`, `BlueprintDownload.js`, `ClientDiscussion.js`

## 5. Where to Make Changes & Important Gotchas

* **Always invalidate restore cache on writes:** Whenever you add a new mutation endpoint that modifies team or project data, call `cache.invalidateTeamRestoreCache(teamId)` (`server/utils/cache.js`) so `/api/project/restore` never serves stale cached data to teammates!
* **Adding a new synced collection:** If you introduce a new Dexie table in `client/src/data/db.js`, remember to register its Mongoose model in `server/models/index.js` and include it in `backupData`, `restoreData`, and `syncDelta` inside `server/controllers/projectController.js`.
