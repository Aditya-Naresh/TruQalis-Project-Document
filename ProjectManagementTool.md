# Project Management Tool — Simple Guide

## What Is This Tool?
Great plans only matter if your team finishes the work on time.

The **Project Management Tool** inside TruQalis is your team's daily action center. Instead of paying for a separate task app like Jira, Trello, or Asana — and constantly copying requirements back and forth — you plan tasks, organize weekly sprints, break down big goals, and track schedules **right inside the same workspace** as your documents, database, and APIs.

---

## Why Does Your Team Need It?
* **Stops unrealistic deadlines:** Breaking big features into clear, bite-sized tasks shows how much work is truly involved before you promise a delivery date.
* **No switching between apps:** Your task board lives right next to your feature specs and database designs.
* **Spot delays early:** Everyone can see at a glance what is finished, what is currently being worked on, and what is stuck.
* **Works smoothly with AI:** Your AI assistant can create task checklists from your requirements — and update tasks as work progresses!

---

## Four Ways to View and Plan Your Work
Different people like to track progress in different ways. This tool gives you **four connected views** of your project schedule:

### 1. Visual Task Board (Kanban Board)
Think of sticky notes arranged in clean columns on a wall:
* **To Do:** Tasks waiting to be started.
* **In Progress:** Work team members are actively building right now.
* **In Review:** Finished work being checked or tested before approval.
* **Done:** Completed work ready for delivery!
* Simply **drag and drop** task cards from one column to the next as work moves forward, set priority badges (*Low, Medium, High, Critical*), and add clear descriptions.

### 2. Sprint Planner (Focused Time Cycles)
Instead of trying to build an entire 6-month project all at once, teams work best in short, focused 1-week or 2-week cycles called **Sprints**:
* Create named Sprints (for example: *Sprint 1 — User Sign-In & Profiles*, *Sprint 2 — Product Catalog*, *Sprint 3 — Checkout & Payments*).
* Assign tasks from your backlog into each Sprint so every teammate knows this week's exact goal.
* Track how fast your team completes each cycle without burning out.

### 3. Work Breakdown View (WBS Planner)
Big goals can feel overwhelming until you split them into smaller building blocks:
* Start with a major milestone (like **Customer Checkout**).
* Break it down into smaller steps (*Cart Summary Screen*, *Discount Code Check*, *Payment Gateway Connection*, *Receipt Email*).
* Nothing slips through the cracks, and estimating time becomes much more accurate.

### 4. Timeline & Schedule View (TimeFrame)
* See how your tasks and phases line up across calendar dates.
* Helps project managers and agency owners coordinate handoffs, plan launch dates, and share realistic schedules with clients.

---

## How It Connects to Other TruQalis Tools
* **Stats & Project Health Tool:** Automatically counts your finished vs. open tasks and displays live Sprint Velocity and Task Progress charts.
* **Client Transparency Panel:** Approved milestone and task progress can be shared cleanly with your client so they never have to send "Any update?" emails.
* **AI Connection (MCP):** You can ask your AI assistant to turn your finalized **Document Slices** directly into organized **Sprints and Tasks** inside TruQalis — or ask your coding AI *"What is the next open task in Sprint 2?"* and let it start working immediately.

---

## Step-by-Step: How to Use It
1. **Open your project** and click **Project Management**.
2. **List your big milestones** using the Work Breakdown view so no major piece is missed.
3. **Group work into Sprints** — put the foundation work into Sprint 1 and later features into Sprint 2, Sprint 3, and so on.
4. **Set priorities** — mark urgent blockers as *High* or *Critical* so the team tackles them first.
5. **Move cards daily** on the **Kanban Board** from *To Do → In Progress → Review → Done*.
6. **Check your pace** on the Timeline view and **Stats** tool to stay ahead of deadlines.

---

## Simple Everyday Example
Suppose your agency has 4 weeks to launch a **Gym Membership App**:
* **Week 1 Sprint:** Member sign-up, login, and membership plan database.
* **Week 2 Sprint:** Class schedule screen and trainer profiles.
* **Week 3 Sprint:** Monthly payment checkout and QR check-in pass.
* **Week 4 Sprint:** Quality testing, client review, and launch!
Every morning, the team opens the board, drags finished cards to **Done**, and stays completely aligned without long status meetings.

---

# Part 2: Developer Reference

> **For Developers:** This section maps the **Project Management Tool** to its React views, local Dexie tables, Express CRUD endpoints, MongoDB schemas, and MCP task tools.

## 1. End-to-End Data Flow

```mermaid
flowchart LR
    UI["ManagementPage.jsx\n(Kanban, Sprint, WBS & TimeFrame)"] <-->|"Live Reads & Drag-Drop"| Dexie["Local Dexie DB\n(agileManagements, managementTasks,\nmanagementColumns, managementSprints)"]
    Dexie <-->|"/api/management/:projectId/*"| API["Express Server\n(managementController.js)"]
    API <-->|"Mongoose"| Mongo[("MongoDB\n(AgileManagement, ManagementTask,\nManagementColumn, ManagementSprint)")]
    Mongo <-->|"Chunker & Tasks Writer"| MCP["MCP Server\n(tasks.js & tasksWriter.js)"]
```

## 2. Key Codebase Files (`client/`)

| File / Folder | Plain-English Role |
| :--- | :--- |
| `client/src/pages/ManagementPage.jsx` | Main page mounted at `/management/:id`. |
| `client/src/components/Management/ManagementContext.jsx` | Central state provider managing tasks, Kanban columns, sprints, filters, and optimistic local + cloud updates. |
| `client/src/components/Management/Workspace.jsx` & `Layout.jsx` | View switcher bar toggling between Kanban Board, Sprint Planner, WBS Planner, and TimeFrame. |
| `Management/TodoBoard/KanbanBoard.jsx` | Drag-and-drop board powered by `@dnd-kit` (`KanbanColumn.jsx`, `TaskCard.jsx`, `QuickAddInput.jsx`, `ColumnCreateModal.jsx`, `ColumnEditModal.jsx`). |
| `client/src/components/Management/TaskOverlay.jsx` | Slide-over / modal editor for editing task title, description, priority, status column, sprint assignment, and due dates. |
| `client/src/components/Management/SprintPlanner.jsx` | Groups tasks into time-boxed sprints and tracks sprint capacity/progress. |
| `client/src/components/Management/WbsPlanner.jsx` | Hierarchical Work Breakdown Structure view for splitting epics/milestones into subtasks. |
| `client/src/components/Management/TimeFrame.jsx` | Calendar/timeline schedule visualization of sprints and task dates. |

## 3. Local Storage & Cloud Database Models

* **Local Browser DB (`client/src/data/db.js`):**
  * `db.agileManagements` (`_c_asset_11`) — board-level settings per `projectId`.
  * `db.managementColumns` (`_c_asset_13`) — Kanban columns (`todo`, `inProgress`, `review`, `done`, or custom columns) with sort order.
  * `db.managementSprints` (`_c_asset_14`) — sprint definitions (`sprintId`, `projectId`, `name`, `goal`, `startDate`, `endDate`, `status`).
  * `db.managementTasks` (`_c_asset_12`) — individual task records (`taskId`, `projectId`, `columnId`, `sprintId`, `title`, `description`, `priority`, `status`, `order`).
* **MongoDB Models (`server/models/`):**
  * `AgileManagement.js`, `ManagementColumn.js`, `ManagementSprint.js`, and `ManagementTask.js`.

## 4. Backend Express API Routes (`server/`)

*(Mounted at `/api/management` in `server/routes/management.js` → `managementController.js`.)*

| Method & Route | What It Does |
| :--- | :--- |
| `GET / POST /api/management/:projectId/tasks` | Lists all project tasks or creates a new task. |
| `PUT / DELETE /api/management/:projectId/tasks/:taskId` | Updates task status/column/details or deletes a task. |
| `GET / POST /api/management/:projectId/columns` | Lists Kanban columns or adds a custom column. |
| `PUT / DELETE /api/management/:projectId/columns/:columnId` | Renames/reorders a column or removes it. |
| `GET / POST /api/management/:projectId/sprints` | Lists sprints or creates a new sprint cycle. |
| `PUT / DELETE /api/management/:projectId/sprints/:sprintId` | Updates sprint dates/status or deletes a sprint. |

## 5. MCP Server Connection (`mcp/`)

* **Search Indexing (`mcp/src/indexer/chunkers/tasks.js`):** Indexes every task (`task`) and sprint (`sprint`) so AI coding editors can query open sprint items.
* **Blueprint Reader (`mcp/src/retrieval/blueprint.js`):** `getBlueprint` with `section: "tasks"` returns all sprints and tasks as a clean Markdown checklist.
* **AI Write Tool (`mcp/src/writers/tasksWriter.js`):** `writeTasks` (`POST /api/v1/write/tasks`) parses `## Sprint: Name` headings and checkbox items (`- [ ]` Todo, `- [-]` In Progress, `- [x]` Done) with `(priority: High)` tags, merging updates by task title.
* **Format Guidance:** Call `getInstruction` with topic `"writeTasks"`.

## 6. Where to Make Changes (Developer Tips)

* **Adding a new task property (e.g., story points or assignee):** Add the field to `server/models/ManagementTask.js`, pass it through `managementController.js`, expose it in `TaskOverlay.jsx` & `TaskCard.jsx`, and include it in `mcp/src/writers/tasksWriter.js` if AI agents should read/write it.
