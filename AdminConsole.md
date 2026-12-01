# Platform Admin Control Center — Simple Guide

## What Is the Admin Control Center?
Behind every reliable business platform is a clean operations room that keeps everything safe, organized, and running smoothly.

The **TruQalis Admin Control Center** is a dedicated, high-security management dashboard built exclusively for **TruQalis platform owners and authorized administrators**. It gives platform operators a bird's-eye view of platform growth, user accounts, company workspaces, active projects, community blueprint approvals, and tool usage — all in one clean screen.

*(Note: Regular team owners manage their own company teammates inside **TruQalis Studio**. This Admin Control Center is strictly for overseeing the entire TruQalis platform as a whole.)*

---

## Protected by Two-Step Security Login
Because platform-wide settings are sensitive, a password alone is never enough to enter the Admin Control Center:
1. **Step 1 — Authorized Admin Sign-In:** Checks your email, password, and confirms that your account holds official platform administrator privileges.
2. **Step 2 — One-Time 6-Digit Security Code (OTP):** Immediately requires a time-sensitive 6-digit verification code before opening any dashboard screen.

Even if someone guessed a password, they still could not get inside without that one-time verification code!

---

## The Six Management Screens Inside the Admin Console

### 1. Overview (Live Platform Pulse)
* Shows live, easy-to-read totals across TruQalis:
  * Total registered users,
  * Active company and creator workspaces,
  * Total projects created,
  * Community Blueprint downloads, and
  * Month-over-month platform growth trends.

### 2. Users Management
* Search and browse registered user accounts quickly with clean page navigation.
* Review user roles, check account status, promote trusted operators, or suspend abusive/spam accounts with a single toggle to keep the community safe.

### 3. Workspaces Management
* View all **Organization** and **Creator** workspaces across the platform.
* Check member counts, active project allocations, coin/plan status, and workspace health to support growing customer teams smoothly.

### 4. Projects Monitoring
* Provides high-level operational visibility into platform-wide project activity, storage health, and system audit logs — helping administrators spot technical bottlenecks early while respecting team boundaries.

### 5. Templates & Blueprint Moderation
Before a Community Creator's template appears publicly inside **Blueprint Explore** for thousands of users to clone, platform moderators review it right here:
* Inspect submitted community blueprints,
* Verify that their **Use Case category** (*Project, Integration, Revenue, Security, Domain, Architecture*), tags, and included tools (*Document, Database, API, Testing*) are complete and high quality,
* Award **Featured** highlights to standout templates, and
* **Approve** great blueprints for everyone to enjoy — or send incomplete ones back for improvement!

### 6. Studio Tools & Widgets Insights
* Tracks overall adoption across TruQalis's 7 Studio tools and simulators (for example, seeing how frequently teams use the Database tool, API simulator, or Document Slices) so the TruQalis product team knows which tools users love most and where to invest next.

---

# Part 2: Developer Reference

> **For Developers:** The `admin/` workspace (`d:\TruQalis\admin`) is a standalone **React 18.2 + Vite 6.4** single-page console running on `http://127.0.0.1:5174` and proxying `/api/*` requests to the Express backend on `http://localhost:5000`.

## 1. Two-Step Admin Auth & Telemetry Flow

```mermaid
sequenceDiagram
    participant AdminUI as "Admin Console (Port 5174)"
    participant Server as "Express Server (Port 5000)"
    participant Guard as "adminAuth.js Middleware"
    participant DB as "MongoDB (User, OTP, Team, Project, CommunityProject)"

    AdminUI->>Server: "1. POST /api/auth/login (email + password)"
    Server-->>AdminUI: "Confirms elevated role + triggers OTP step"
    AdminUI->>Server: "2. POST /api/auth/send-admin-otp & /verify-admin-otp"
    Server->>DB: "Verifies 6-digit OTP record"
    Server-->>AdminUI: "Issues authenticated admin session"
    AdminUI->>Guard: "GET /api/admin/overview (or /users, /workspaces, /projects, /templates)"
    Guard->>DB: "dashboardController aggregates platform metrics"
    DB-->>AdminUI: "Renders live admin tabs"
```

## 2. Key Codebase Files (`d:\TruQalis\admin\`)

| File / Folder | Plain-English Role |
| :--- | :--- |
| `admin/vite.config.js` | Binds dev server to `127.0.0.1:5174` and proxies `/api` to `http://localhost:5000`. |
| `src/context/AdminAuthContext.jsx` | Manages two-step login state, OTP verification, session persistence (`GET /api/auth/me`), and logout. |
| `src/pages/AdminLoginPage.jsx` | Two-step credential + 6-digit Admin OTP login gate. |
| `src/pages/AdminDashboardPage.jsx` | Protected shell hosting `Sidebar.jsx`, `TopNav.jsx`, and the 6 management tabs. |
| `components/AdminDashboard/OverviewTab.jsx` | Platform-wide KPI cards and monthly growth summaries (`GET /api/admin/overview`). |
| `components/AdminDashboard/UsersTab.jsx` | Paginated user table (`Pagination.jsx`), search, role checks, and ban/unban controls (`GET /api/admin/users`). |
| `components/AdminDashboard/WorkspacesTab.jsx` | Audits `Team` workspaces, `workspaceType` (`organization` vs. `creator`), member counts, and plan status (`GET /api/admin/workspaces`). |
| `components/AdminDashboard/ProjectsTab.jsx` | Lists platform-wide projects, activity dates, and storage footprint (`GET /api/admin/projects`). |
| `components/AdminDashboard/TemplatesTab.jsx` | Moderation queue for `CommunityProject` blueprints — approve, reject, feature, or recategorize (`GET /api/admin/templates`). |
| `components/AdminDashboard/WidgetsTab.jsx` | Displays Studio tool & simulator adoption metrics. |

## 3. Backend Security & Controller Files (`d:\TruQalis\server\`)

* `server/middleware/adminAuth.js` — Strictly verifies both valid authentication and elevated `owner` / `admin` authorization before allowing access to any `/api/admin/*` route.
* `server/controllers/dashboardController.js` — Executes fast `.lean()` MongoDB aggregations for `getOverview`, `getUsers`, `getWorkspaces`, `getProjects`, and `getTemplates` (mounted in `server/index.js` lines 78–82).

## 4. Where to Make Changes (Developer Tips)

* **Adding a new admin metric or moderation action:** Add the query/mutation handler in `server/controllers/dashboardController.js`, mount the route under `/api/admin/...` with `adminAuth` in `server/index.js`, and wire it to the matching tab inside `admin/src/components/AdminDashboard/`.
