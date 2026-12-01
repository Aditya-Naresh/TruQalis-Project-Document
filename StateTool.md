# Stats & Project Health Tool — Simple Guide

## What Is This Tool?
Imagine driving a car with no dashboard — you cannot see your speed, how much fuel is left, or whether the engine warning light is flashing. Many software teams build projects blind just like that!

The **Stats Tool** (also called the **Project Health & Impact Dashboard**) is the live executive dashboard for your TruQalis project. It gathers real numbers from your Database, APIs, Documents, Tasks, and Tests and turns them into **easy-to-read health scores, progress charts, and early warning alerts** that anyone — technical or non-technical — can understand in seconds.

---

## Why Does Your Team Need It?
* **Instant big-picture clarity:** Founders, agency owners, and project managers can see how healthy and complete a project really is without asking developers to stop working and write status emails.
* **Stops surprise breakages ("Ripple Effects"):** In software, changing one small thing (like deleting a `phone_number` column in the database) can quietly break three screens and two APIs. Most teams only discover the crash after customers complain. This tool warns you right away!
* **Catches missing pieces before launch:** Highlights gaps like APIs missing login protection, tables without proper links, or unfinished tasks piling up.

---

## Key Features Explained Simply

### 1. Overall Project Health Score
* Gives your project a clear, visual **Health Score** out of 100 based on how well-structured, documented, secured, and tested your project is across all tools.
* Great for weekly team check-ins or quick executive reviews before approving a milestone.

### 2. Technical Debt & Quality Meter
* "Technical debt" simply means shortcuts or messy gaps that will slow your team down later if left unaddressed.
* The meter shows whether your architecture is clean and well-organized or needs a quick cleanup pass before adding more features.

### 3. Database, Document & API Coverage Numbers
See live counts across your whole project in one view:
* **Database Summary:** Total tables/collections, columns, primary keys, and connecting relationships.
* **API Summary:** Total API endpoints, breakdown by action type (*Read, Create, Update, Delete*), and **Security Coverage** (showing what percentage of your APIs are protected by login rules).
* **Document Summary:** Total requirement slices and word count across your specifications.

### 4. Sprint Velocity & Task Progress Charts
* Shows how many tasks are **To Do**, **In Progress**, **In Review**, and **Done**.
* Tracks your team's delivery rhythm across sprints so you know immediately whether your launch date is comfortably on track or needs attention.

### 5. Complete Component Inventory
* A tidy, bird's-eye checklist of all the building blocks inside your workspace so nothing gets lost as your project grows.

### 6. Ripple-Effect Warnings (Impact Reports)
This is one of TruQalis's smartest guardrails:
* Whenever someone edits or deletes a database table, column, API endpoint, or specification, TruQalis automatically checks what else in the project depends on it.
* It creates a clear **Impact Report** rated by risk level — **Low**, **Medium**, **High**, or **Critical** — and sends a notification alert!
* That purposeful pause helps your team think carefully and update related APIs or screens **before** anything breaks in code.

### 7. Smart Audit Recommendations
* Gives plain-English tips on how to strengthen your project — such as adding missing descriptions, locking down unprotected APIs, or adding quality checks for untested features.

---

## Step-by-Step: How to Use It
1. **Open your project** and click **Stats**.
2. **Check your Project Health Score** at the top to see overall readiness at a glance.
3. **Review Ripple-Effect / Impact Alerts** whenever database tables or API designs change during a sprint.
4. **Inspect API & Database Coverage** to make sure every table is properly linked and sensitive APIs have login rules turned on.
5. **Check Task & Sprint Progress** before weekly team standups or client milestone reviews.
6. **Follow Audit Recommendations** before launch day so your handover is rock-solid!

---

## Simple Everyday Example
Imagine mid-project, a developer renames the `price` field inside your **Products** database table to `unitPrice`:
* Without TruQalis, the **Checkout API** and **Invoice Screen** might silently break because they are still looking for `price`.
* With the **Stats & Impact Tool**, TruQalis flags a **High-Risk Ripple Alert** showing which APIs rely on `Products`, reminding the team to update them together in two minutes instead of debugging a broken checkout on launch day!

---

# Part 2: Developer Reference

> **For Developers:** This section explains how the **Stats & Project Health Tool** calculates live metrics, tracks cross-tool dependencies, generates Ripple-Effect (`ImpactReport`) alerts, and syncs lifecycle events.

## 1. End-to-End Data Flow

```mermaid
flowchart LR
    Studios["Edits in DB, API,\nDocs, Tasks, or MCP"] -->|"Logs CREATE / UPDATE / DELETE"| LC["LifecycleContext.jsx\n(lifecycleEvents)"]
    LC -->|"Checks Dependencies"| IA["ImpactAnalysisContext.jsx\n(impactReports & notifications)"]
    Dexie["All Project Dexie Tables\n(diagrams, apiDesigns,\nfrdDocuments, managementTasks)"] -->|"Live Aggregation"| UI["AnalyticsPage.jsx\n(/analytics/:id)"]
    IA --> UI
    Dexie <-->|"/api/project/backup & /restore"| Mongo[("MongoDB\n(LifecycleEvent, ImpactReport,\nDependency, Notification)")]
```

## 2. Key Codebase Files (`client/`)

| File / Folder | Plain-English Role |
| :--- | :--- |
| `client/src/pages/AnalyticsPage.jsx` | Main dashboard page mounted at `/analytics/:id`. Aggregates counts from local Dexie stores and renders all health and impact cards. |
| `client/src/context/LifecycleContext.jsx` | Global provider wrapping the app (`App.jsx`). Logs `LifecycleEvent` entries whenever artifacts change and caches per-project RBAC access (`fetchProjectAccess`). |
| `client/src/context/ImpactAnalysisContext.jsx` | Evaluates downstream dependencies when tables, columns, or endpoints are modified, computes severity (`Low`, `Medium`, `High`, `Critical`), saves `ImpactReport` items, and triggers `Notification` alerts. |
| `Analytics/HealthScore.jsx` & `TechDebtMeter.jsx` | Compute the 0–100 overall project readiness score and technical debt indicator. |
| `Analytics/DatabaseMetrics.jsx` & `ApiMetrics.jsx` | Summarize table/column/relation counts, HTTP verb distribution, and API authentication coverage. |
| `Analytics/SprintVelocityMetrics.jsx` & `TaskProgress.jsx` | Render Kanban completion percentages and sprint velocity charts from `db.managementTasks` and `db.managementSprints`. |
| `Analytics/ComponentInventory.jsx` & `AuditRecommendations.jsx` | List all project artifacts and surface plain-English actionable recommendations. |
| `Analytics/ImpactReportPanel.jsx` | Displays ripple-effect risk alerts and affected downstream modules. |
| `lifecycle/SystemLog.jsx` & `notification/NotificationDropdown.jsx` | Show chronological audit logs and top-bar unread alert badges. |

## 3. Local Storage & Cloud Database Models

* **Local Browser DB (`client/src/data/db.js`):**
  * `db.lifecycleEvents` (`_c_asset_16`, primary key `eventId`)
  * `db.dependencies` (`_c_asset_17`)
  * `db.impactReports` (`_c_asset_18`)
  * `db.notifications` (`_c_asset_19`, primary key `notificationId`)
* **MongoDB Models (`server/models/`):**
  * `LifecycleEvent.js`, `Dependency.js`, `ImpactReport.js`, `Notification.js`, and `ChangeLog.js`.

## 4. Backend Sync & MCP Integration

* **Cloud Persistence (`server/controllers/projectController.js`):** Unlike individual studios that have dedicated CRUD routes, `lifecycleEvents`, `dependencies`, `impactReports`, and `notifications` sync in bulk via `POST /api/project/backup`, `GET /api/project/restore`, and `GET /api/project/sync-delta`.
* **MCP Lifecycle Audit (`mcp/src/writers/lifecycleWriter.js`):** Whenever an external AI tool writes schemas, slices, APIs, tasks, or tests through the MCP server, `lifecycleWriter.js` records the corresponding lifecycle event in MongoDB so the Stats tool reflects AI-authored changes alongside human edits!

## 5. Where to Make Changes (Developer Tips)

* **Tuning the Health Score formula:** Edit `client/src/components/Analytics/HealthScore.jsx` and `AuditRecommendations.jsx`.
* **Adding new cross-tool dependency checks:** Update `client/src/context/ImpactAnalysisContext.jsx` where `DatabaseFieldSelector` links and endpoint-to-table references are inspected.
