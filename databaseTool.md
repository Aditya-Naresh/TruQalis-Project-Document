# Database Schema Tool — Simple Guide

## What Is This Tool?
Every software app needs a clean place to store information — like customer profiles, product lists, orders, and payments.

The **Database Schema Tool** is a visual whiteboard inside TruQalis where you plan and organize what information your app will save and how all those pieces connect together, **before** anyone writes code.

Instead of reading confusing technical text, anyone on your team can see clear visual boxes and connecting lines on a screen.

---

## Why Does Your Team Need It?
Without a clear data plan at the start, teams run into painful problems later:
* **Missing details:** Developers realize halfway through building that they forgot important fields (like a delivery address or tax number).
* **AI guessing wrong:** When AI coding tools do not know your exact table and field names, they invent fake ones that break your app.
* **Non-technical gap:** Founders, clients, and project managers cannot read raw database files, so they cannot spot mistakes early.
* **Costly rewrites:** Changing how data is stored after the app is already built wastes days of work.

The Database Schema Tool fixes all of this by letting humans agree on the exact structure visually first.

---

## Two Ways to Organize Data
Different apps store information in different styles. This tool supports both, so you can pick whichever fits your project:

### 1. Table Style (Structured Tables)
Think of this like neat spreadsheets that link to each other.
* **Tables:** Separate boxes for big topics, such as `Users`, `Orders`, and `Products`.
* **Columns (Fields):** The exact details inside each box, such as `Name`, `Email`, `Price`, or `Created Date`.
* **Main IDs & Links:** Visual lines showing how one box connects to another — for example, one **Customer** can have many **Orders**.
* **Supported Database Engines:** Works with popular table databases including PostgreSQL, MySQL, MariaDB, Microsoft SQL Server, Oracle, and SQLite.

### 2. Document Style (Flexible Collections)
Think of this like digital file folders where each item can hold nested details inside it.
* **Collections:** Folders for groups of records (like `ProductCatalog` or `ActivityLogs`).
* **Nested Fields:** Information grouped neatly inside a single record without needing extra tables.
* **Supported Document Engines:** Works with flexible document databases like MongoDB, DynamoDB, and Cassandra.

---

## Key Features Explained Simply

### 1. Drag-and-Drop Visual Canvas
* Create new tables or folders with a click.
* Move boxes around on an open canvas so related items sit near each other.
* Draw clean lines between boxes to show how information is linked.
* Zoom in to edit small details or zoom out to see your whole business system at a glance.

### 2. Sample Data Preview & Editing
* You do not just design empty boxes — you can type real sample rows (like a pretend customer and a pretend order) right inside the tool.
* This helps your team and client double-check whether your design actually holds everything the business needs.

### 3. Practice Search & Query Workspace
* Test how you plan to look up or filter data inside a dedicated query tab so your team knows the data will be fast and easy to find.

### 4. Bring In Existing Databases (Import)
* Already have a database plan from an older project or another tool? Bring it straight into TruQalis in seconds and turn it into a clean visual diagram automatically.

### 5. Download & Share Anywhere (Export)
* **Pictures & PDF Reports:** Download clean diagrams and readable data guides to share in meetings or hand over to clients.
* **Ready-to-Use Starter Setup:** Export ready-made database starter files for **9 popular programming languages** (including SQL, JavaScript, TypeScript, Python, Go, Rust, Java, C#, and PHP) so developers do not waste hours typing everything by hand.

---

## How It Connects to Other TruQalis Tools
Your database plan is not locked away on its own island:
* **Links Directly to the API Builder:** When you build app connections in the **REST API Builder**, you can pick fields directly from your Database Schema Tool so names always match 100%.
* **Warns You About Ripple Effects:** If someone renames or deletes an important table or column later, the **Stats & Project Health Tool** warns your team what other parts of the project might be affected.
* **Guides Your AI Assistants:** When connected through **AI Connection (MCP)**, your coding AI reads your exact tables and links — or can even build and update your visual diagram for you after brainstorming.

---

## Step-by-Step: How to Use It
1. **Open your project** in TruQalis Studio and click **Database Schema**.
2. **Choose your style** — pick Structured Tables or Flexible Document Collections (or start from a ready-made Community Blueprint).
3. **Add your main building blocks** — create boxes for the main things in your business (for example: `Customers`, `Bookings`, `Invoices`).
4. **List the details inside each box** — add fields like `Email`, `Amount`, and `Status`, and mark which ones are required.
5. **Connect related boxes** — draw lines between linked items (for example, link `Invoices` to `Customers`).
6. **Check with sample data** — add two or three realistic example records to make sure nothing was forgotten.
7. **Share or build** — let your team review the visual map, link it to your APIs, and connect your AI coding tool to start building accurately.

---

## Simple Everyday Example
Imagine you are building a **Food Delivery App**:
* You create four boxes on the canvas: **Customers**, **Restaurants**, **Menu Items**, and **Orders**.
* You draw a line from **Restaurants** to **Menu Items** (each restaurant has many dishes).
* You draw lines from **Customers** and **Restaurants** to **Orders**.
* In five minutes, the business owner, project manager, developer, and AI assistant all see the exact same picture — with zero confusion.

---

# Part 2: Developer Reference

> **For Developers:** This section maps the **Database Schema Tool** directly to its frontend files, local Dexie stores, Express routes, MongoDB collections, and MCP tools in simple, practical English.

## 1. End-to-End Data Flow

```mermaid
flowchart LR
    UI["DbSchemaPage.jsx\n(Relational or NoSQL Canvas)"] <-->|"Live Reads & Edits"| Dexie["Local Dexie DB\n(diagrams & diagramDatas)"]
    Dexie <-->|"/api/diagram & /api/dev-db"| API["Express Server\n(diagramController & devDbController)"]
    API <-->|"Mongoose Read/Write"| Mongo[("MongoDB\n(Diagram, DiagramData,\nDevelopmentDatabase)")]
    Mongo <-->|"Chunker & DBML Writer"| MCP["MCP Server\n(database.js & dbmlWriter.js)"]
```

## 2. Key Codebase Files (`client/`)

| File / Folder | Plain-English Role |
| :--- | :--- |
| `client/src/pages/DbSchemaPage.jsx` | Main entry page mounted at `/database/:id`. Loads diagram state and switches between Relational and Document modes. |
| `client/src/components/DbStudio/DbStudioContext.jsx` | Central React state holding active tables/collections, selected engine, zoom/pan, and save triggers. |
| `client/src/components/DbStudio/Workspace.jsx` & `WhitespaceCanvas.jsx` | Visual canvas for **Relational (SQL)** mode (`WhitespaceTable.jsx`, `WhitespaceRelationship.jsx`, `TableDesignerDrawer.jsx`). |
| `client/src/components/DbStudio/NonRelationalWorkspace.jsx` & `NonRelationalCanvas.jsx` | Visual canvas and drawers for **Non-Relational (NoSQL / Document)** mode (`CollectionDesignerDrawer.jsx`, `NonRelationalSidebar.jsx`). |
| `client/src/components/DbStudio/ProjectExplorer.jsx` | Left sidebar tree for browsing and deleting tables/collections (Cancel button appears before Confirm Delete). |
| `client/src/components/DbStudio/TableDataEditor.jsx` & `CollectionDataEditor.jsx` | Spreadsheet-like editors for entering sample rows/documents and testing queries (`QueryTab.jsx`). |
| `client/src/components/DbStudio/importers/` | `sqlImporter.js` and `dbmlImporter.js` — convert imported SQL or DBML text into visual canvas objects. |
| `client/src/components/DbStudio/generators/` | Code generators exporting schemas into **9 languages**: `sql.js`, `javascript.js`, `python.js`, `go.js`, `rust.js`, `java.js`, `csharp.js`, and `php.js`. |

## 3. Local Storage & Cloud Database Models

* **Local Browser DB (`client/src/data/db.js`):**
  * `db.diagrams` (physical store `_c_asset_02`) — stores `diagramId` (matches `projectId`), `name`, `databaseType`, and `lastModified`.
  * `db.diagramDatas` (physical store `_c_asset_03`) — stores canvas coordinates, `tables[]`, `columns[]`, `relationships[]`, `enums[]`, and `notes[]`.
* **MongoDB Models (`server/models/`):**
  * `Diagram.js` — lightweight metadata record (`diagramId`, `projectId`, `teamId`, `name`, `databaseType`).
  * `DiagramData.js` — full visual ERD canvas payload linked by `diagramId`.
  * `DevelopmentDatabase.js` — normalized relational `tables[]`, NoSQL `collections[]`, and sample mock records used across tools and MCP.

## 4. Backend Express API Routes (`server/`)

*(Note: Both route groups use the 25 MB `bulkJson` body parser in `server/index.js` so large schemas never fail with payload-too-large errors.)*

| Method & Route | Controller | What It Does |
| :--- | :--- | :--- |
| `GET /api/diagram/:diagramId` | `diagramController.getDiagram` | Fetches diagram metadata and visual canvas data. |
| `POST /api/diagram/:diagramId` | `diagramController.saveDiagram` | Creates or updates a diagram record. |
| `PUT /api/diagram/:diagramId/sync` | `diagramController.syncDiagram` | Syncs local Dexie diagram changes to MongoDB. |
| `GET /api/dev-db/:projectId` | `devDbController.getDevDb` | Returns normalized tables/collections for the project. |
| `PUT /api/dev-db/:projectId/sync` | `devDbController.syncDevDb` | Saves updated tables, fields, and sample rows to `DevelopmentDatabase`. |
| `POST /api/dev-db/:projectId/migrate` | `devDbController.migrateFromErd` | Converts visual ERD tables into `DevelopmentDatabase` records. |
| `GET /api/dev-db/mock/:projectId/:tableName` | `devDbController.getMockData` | Serves sample table rows for mock testing. |

## 5. MCP Server Connection (`mcp/`)

* **Search Indexing (`mcp/src/indexer/chunkers/`):** `database.js` and `diagrams.js` split each table/collection and relationship into individual searchable chunks (`db_table`, `db_relationship`).
* **Blueprint Reader (`mcp/src/retrieval/blueprint.js`):** Passing `section: "schema"` to `getBlueprint` (`POST /api/v1/blueprint`) returns the full schema in clean DBML format.
* **AI Write Tool (`mcp/src/writers/dbmlWriter.js`):** `writeSchema` (`POST /api/v1/write/dbml`) parses DBML (`Table`, `Enum`, `Ref`), merges matching tables in place while keeping existing canvas coordinates, updates `diagrams`, `diagramdatas`, and `developmentdatabases`, and triggers vector re-indexing.
* **Format Guidance (`mcp/src/guidance/instructions.js`):** Topics `"writeSchema:relational"` and `"writeSchema:nonrelational"` teach AI agents exact DBML rules before writing.

## 6. Where to Make Changes (Developer Tips)

* **Adding a new database data type:** Update `client/src/data/datatypes.js` and `client/src/data/databases.js`.
* **Adding a new language code generator:** Add a generator file in `client/src/components/DbStudio/generators/`, export it in `generators/index.js`, and wire its tab into `CodePreview.jsx` / `NonRelationalCodePreview.jsx`.
* **Gotcha to remember:** A single `writeSchema` MCP call handles either relational tables **or** non-relational collections at one time — never mix both database styles in one write call.
