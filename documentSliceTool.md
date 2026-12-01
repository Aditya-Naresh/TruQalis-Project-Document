# Project Document & Slice Tool — Simple Guide

## What Is This Tool?
In traditional software projects, teams write giant 50-page requirement documents in Word or Google Docs. Nobody reads the whole thing, sections quickly go out of date, and AI tools choke when you paste huge walls of text into chat.

The **Project Document Tool** (also called **Slice Studio**) solves this by breaking your project plan into **small, clear, bite-sized cards called "Slices"** — paired with visual flow diagrams, market research tables, and a clean document publisher all in one place.

---

## Why Does Your Team Need It?
* **Easy to read and update:** Instead of hunting through page 37 of a giant document to check the refund rule, you click straight onto the **Refund Policy** card.
* **Nothing gets forgotten:** Built-in categories remind you to cover users, screens, business rules, security, milestones, and legal needs.
* **Visual clarity:** Some ideas are easier to understand as a flowchart or comparison table than paragraphs of text.
* **AI-friendly:** Because each Slice covers one clear topic, connected AI assistants can grab the exact rule they need without getting confused or wasting memory.

---

## The Four Built-In Workspaces Inside This Tool
When you open **Project Document**, you get four connected tabs at the top:

### 1. Slice Tab (Bite-Sized Requirement Cards)
Break your entire product idea into clean, focused cards across **16 everyday categories**:
* **Overview** — What the product is and why it exists.
* **Persona** — Who the target users are and what they care about.
* **Functional** — Specific features the app must have.
* **Scope** — What is included in this version (and what is saved for later).
* **UI / UX** — How screens should look, feel, and guide the user.
* **Data** — Important data rules and storage expectations.
* **Integration** — Outside services the app connects to (like payment gateways, maps, or email).
* **Infrastructure** — Hosting, speed, and reliability expectations.
* **Business Logic** — Step-by-step rules, calculations, pricing formulas, and workflows.
* **Security** — Privacy, user roles, and safety rules.
* **Milestones** — Delivery phases and key launch checkpoints.
* **Legal** — Terms, compliance, and industry regulations.
* **Metrics** — How you measure success after launch.
* **Dev Preference** — Team coding standards and preferred tools.
* **QA** — Quality standards and acceptance rules.
* **AI Integration** — Where and how smart AI features work inside the product.

**Handy Slice Controls:**
* **Pin Important Cards:** Keep your most important slices at the top.
* **Track Status:** Mark each card as **Drafting**, **Finalized**, or **Archived** so your team knows which rules are locked in.
* **One-Click Copy:** Copy any slice instantly as **Formatted Markdown** or **Clean Plain Text** to share anywhere.
* **Import & Export:** Bring in existing notes or export your slices anytime.

---

### 2. Architecture Tab (Visual Flowcharts & System Maps)
Words alone cannot always explain a multi-step process. The **Architecture Tab** lets you build clear visual diagrams across multiple named sheets:
* **Step-by-Step Flowcharts:** Show what happens when a user clicks a button (for example: *Cart → Payment Check → Success Email or Retry Screen*).
* **Back-and-Forth Sequence Flows:** Show how the user's phone, your server, and a payment provider talk to each other in order.
* **Status Life-Cycle Maps:** Show how an order moves from *Pending → Packed → Shipped → Delivered*.
* **Ready-Made Starters & Image Download:** Pick quick starter templates to build diagrams fast, zoom/pan comfortably, and download crisp diagram images for presentations.

---

### 3. Research Tab (Market & Competitor Spreadsheets)
Before building features, smart teams understand their market. The **Research Tab** gives you clean, spreadsheet-style tables right inside your project:
* **Competitor Comparison Matrix:** Compare your features and pricing side-by-side against competitors.
* **Market Sizing (TAM / SAM / SOM):** Estimate how big your target market and revenue opportunity are.
* **SWOT Analysis:** List your Strengths, Weaknesses, Opportunities, and Threats clearly.
* **Customer Personas & Pricing Tables:** Create custom rows and columns for user interviews, feature comparisons, or pricing tiers.

---

### 4. Composer Tab (Full Polished Document Builder)
When it is time to send a formal proposal or sign-off document to a client, investor, or executive:
* Open the **Composer Tab** — a clean, full-page rich-text editor.
* Drop your finished **Slices** straight into a single flowing document, arrange the headings, polish the layout, and export it cleanly as a **PDF** or **Markdown** file!

---

## Step-by-Step: How to Use It
1. **Open Project Document** inside your project.
2. **Start in the Research Tab** (optional) to map out your target customers, competitors, and strengths.
3. **Create Slices** in the **Slice Tab** — add one card per topic, pick its category (like *Overview*, *Business Logic*, or *UI/UX*), and mark cards **Finalized** once your team agrees.
4. **Draw key flows** in the **Architecture Tab** for tricky journeys like checkout, onboarding, or approvals.
5. **Assemble and share** in the **Composer Tab** whenever you need a single polished PDF for client sign-off.

---

## Simple Everyday Example
Imagine building an **Online Course Platform**:
* In **Research**, you compare 3 competing course websites in a neat table.
* In **Slices**, you create clear cards for *Student Sign-Up*, *Video Lesson Player*, *Instructor Payout Rules*, and *7-Day Refund Policy*.
* In **Architecture**, you add a simple flowchart showing how a student completes quizzes to unlock their certificate.
* In **Composer**, you export the whole plan into a clean PDF for the founder to approve — while your AI coding assistant reads each finalized Slice automatically!

---

# Part 2: Developer Reference

> **For Developers:** This section maps the **Project Document & Slice Tool** (`DocStudio`) to its frontend components, local Dexie stores, Express routes, MongoDB collections, and MCP writers.

## 1. End-to-End Data Flow

```mermaid
flowchart LR
    UI["DocDesignerPage.jsx\n(Slice, Architecture,\nResearch & Composer Tabs)"] <-->|"Live Reads & Edits"| Dexie["Local Dexie DB\n(frdDocuments, frdDocumentDatas,\ndesignBoards, designBoardDatas)"]
    Dexie <-->|"/api/frd & /api/designboard"| API["Express Server\n(frdController &\ndesignBoardController)"]
    API <-->|"Mongoose"| Mongo[("MongoDB\n(FrdDocument, FrdDocumentData,\nDesignBoard, DesignBoardData)")]
    Mongo <-->|"Chunker & 3 Writers"| MCP["MCP Server\n(documents.js &\nmarkdownWriter.js)"]
```

## 2. Key Codebase Files (`client/`)

| File / Folder | Plain-English Role |
| :--- | :--- |
| `client/src/pages/DocDesignerPage.jsx` | Route page mounted at `/designer/:id`. |
| `client/src/components/DocDesigner/DocStudio.jsx` | Top-level controller managing the 4 studio tabs (`Slice`, `Architecture`, `Research`, `Composer`), local/cloud persistence, and slice state. |
| `DocDesigner/SubComponents/ResearchBoard.jsx` & `SliceCard.jsx` | Renders the grid of categorized **Slices**, search/category filters, Pin toggle, and status badges (`Drafting`, `Finalized`, `Archived`). |
| `DocDesigner/SubComponents/EditOverlay.jsx` | Full modal editor for a single Slice, including category picker and the **Copy dropdown** (*Copy as Markdown* & *Copy as Plain Text*). |
| `DocDesigner/SubComponents/Constants.js` | Defines the **16 official slice categories** (`overview`, `persona`, `functional`, `scope`, `uiux`, `data`, `integration`, `infrastructure`, `logic`, `security`, `milestones`, `legal`, `metrics`, `dev_preference`, `qa`, `ai_integration`). |
| `DocDesigner/SubComponents/ArchitectureStudio.jsx` | Multi-sheet Mermaid diagram editor with wrapping sheet tabs, live `MermaidRenderer.jsx`, starter snippets (`DiagramTemplates.js`), and image download. |
| `DocDesigner/SubComponents/MarketResearchStudio.jsx` | Multi-sheet spreadsheet editor (`columns` + `rows`) for Competitor Matrices, TAM/SAM/SOM, SWOT, and Persona tables. |
| `DocDesigner/SubComponents/Composer.jsx` & `composerExport.js` | Rich-text full document builder (`react-quill-new`) with PDF (`jspdf`) and Markdown (`turndown`) export. |

## 3. Local Storage & Cloud Database Models

* **Local Browser DB (`client/src/data/db.js`):**
  * `db.frdDocuments` (`_c_asset_06`) & `db.frdDocumentDatas` (`_c_asset_07`) — store `frdId` (matches `projectId`), `title`, serialized slice sheets (`content`), `architectureSheets[]`, `marketResearchSheets[]`, and Composer HTML (`draftFRD`).
  * `db.designBoards` (`_c_asset_08`) & `db.designBoardDatas` (`_c_asset_09`) — visual board metadata and page payloads.
* **MongoDB Models (`server/models/`):**
  * `FrdDocument.js` & `FrdDocumentData.js`
  * `DesignBoard.js` & `DesignBoardData.js`

## 4. Backend Express API Routes (`server/`)

*(Both routes use the 25 MB `bulkJson` parser in `server/index.js`.)*

| Method & Route | Controller | What It Does |
| :--- | :--- | :--- |
| `GET /api/frd/:frdId` | `frdController.getFrd` | Loads slices, architecture diagrams, research tables, and Composer draft. |
| `POST /api/frd/:frdId` | `frdController.saveFrd` | Saves updated document slices, diagrams, research sheets, and Composer draft. |
| `GET /api/designboard/:boardId` | `designBoardController.getDesignBoard` | Loads visual design board records. |
| `POST /api/designboard/:boardId` | `designBoardController.saveDesignBoard` | Saves visual design board updates. |

## 5. MCP Server Connection (`mcp/`)

* **Search Indexing (`mcp/src/indexer/chunkers/documents.js`):** Indexes every slice (`doc_slice`), architecture diagram sheet, and market research sheet for hybrid search.
* **Blueprint Sections (`mcp/src/retrieval/blueprint.js`):** Supports three distinct sections in `getBlueprint`:
  1. `"document_slices"` — requirement cards
  2. `"architecture_diagram"` — Mermaid diagram sheets
  3. `"research_data"` — market research tables
* **Three Dedicated AI Write Tools (`mcp/src/writers/markdownWriter.js`):**
  1. `writeDocumentSlices` (`POST /api/v1/write/doc-slices` or `/write/md`) — parses `## [category] Title` blocks into slices and supports `renameSlices` by ID or old title.
  2. `writeArchitectureDiagram` (`POST /api/v1/write/architecture`) — creates or merges Mermaid diagram sheets.
  3. `writeResearchData` (`POST /api/v1/write/research`) — converts Markdown tables into spreadsheet `columns` + `rows`.

## 6. Where to Make Changes & Important Gotchas

* **Adding a slice category:** Add it in `DocDesigner/SubComponents/Constants.js`, `mcp/src/tools/definitions.js`, `mcp/src/writers/markdownWriter.js`, and `mcp/src/guidance/instructions.js`.
* **Gotcha #1 (No empty stub slices):** `markdownWriter.js` rejects bare `#` document titles and empty/single-line heading stubs — every slice written via MCP must contain substantive inner content.
* **Gotcha #2 (Legacy `sheet-1` cleanup):** `DocStudio.jsx`, `markdownWriter.js`, and `projectController.js` strip legacy empty `sheet-1` placeholders so blank ghost cards never appear in the Slice board.
