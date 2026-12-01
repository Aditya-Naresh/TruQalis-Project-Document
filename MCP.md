# AI Connection (MCP) — Simple Guide

## What Is AI Connection (MCP)?
Today, developers and teams use smart AI assistants like **Cursor, VS Code Copilot, Windsurf, Claude, ChatGPT, Antigravity, JetBrains, and Replit** to help write software faster.

Here is the problem: **Even the smartest AI does not know YOUR project!**
If your AI assistant cannot see your exact database tables, API rules, requirement slices, and past team decisions, it starts **guessing**. It invents fake field names, forgets business rules from last week, and writes code that looks nice at first but breaks when tested.

**MCP (Model Context Protocol)** is simply a **safe, universal plug** that connects your TruQalis project directly to your favorite AI chat and coding tools. Once plugged in, your AI stops guessing and works directly from your team's real, up-to-date project plans!

---

## Why Is TruQalis's AI Connection Different?

### 1. Zero AI Guessing Inside the Connection
* TruQalis's AI Connection Server does **not** make things up or rewrite your rules on its own.
* Its job is 100% honest and accurate: deliver the **exact facts** your human team designed inside TruQalis straight to your AI assistant.

### 2. Smart Two-Way Search (Finds Both Exact Names & Meaning)
When your AI asks a question about your project, TruQalis searches your plans in **two smart ways at the same time**:
* **Meaning Search:** Understands natural questions like *"How do customer refunds and cancellations work?"*
* **Exact Word Search:** Finds exact table names, field names, or feature titles instantly without missing a single letter.
* Because it sends only the exact relevant pieces instead of dumping 100 pages into chat, your AI responds **faster, smarter, and at a fraction of the AI token cost**!

### 3. Works Both Ways: AI Can Read AND Save Work Back for You!
* **During Brainstorming:** Chat with Claude or ChatGPT about a new app idea, and tell your AI: *"Save these requirement slices, database tables, APIs, and sprint tasks into my TruQalis project!"* Everything appears visually inside TruQalis Studio in seconds.
* **During Coding:** Open Cursor, Windsurf, or Antigravity, and tell your coding AI: *"Read our Checkout API and Orders database table from TruQalis and build this feature."*

---

## Everything Your Connected AI Can Do
Once connected with your project's secret key, your AI assistant gets clean, guided abilities:

### Reading & Learning Your Project
1. **Search Project Context:** Quickly look up any specific table, API endpoint, requirement slice, diagram, research note, task, test case, AI prompt, or project decision.
2. **Read Full Project Blueprint:** Read an entire section cleanly page by page when building a major module from start to finish.
3. **Check Formatting Rules First:** Before saving anything back into TruQalis, the AI checks built-in formatting rules and examples so every card, table, and diagram lands neatly in the right place!

### Saving & Updating Plans Back into TruQalis
4. **Save Database Designs:** Create or update structured tables or document collections (including fields and connecting lines) right onto your visual Database canvas.
5. **Save Requirement Slices:** Create, update, or rename categorized requirement cards inside your Project Document tool.
6. **Save Architecture Diagrams:** Draw or update visual flowcharts, sequence flows, and system diagrams.
7. **Save Market Research Sheets:** Populate competitor matrices, SWOT tables, market sizing, and pricing sheets.
8. **Save REST APIs:** Create or update API endpoints, methods, inputs, and response structures in your API Builder.
9. **Save Sprints & Tasks:** Add or check off sprint checklists and Kanban tasks (*To Do, In Progress, Done*) as coding moves forward.
10. **Save Quality Test Cases:** Build or update Functionality, Usability, Security, and Performance checklists in your Testing tool.
11. **Save AI Prompts & Model Settings:** Store system prompts, variables, and model settings into your AI API Model Config tool.
12. **Save Living Project Memory (Project Log):** Record important **Decisions**, **Team Conventions**, **Watch-Outs**, and **Session Handoff Notes** — so when you open a brand-new chat tomorrow (or a new developer joins next month), the AI picks up right where you left off without forgetting a thing!

---

## Built-In Automatic Privacy & Secret Shield
Teams sometimes accidentally paste sensitive details inside notes or examples. Before indexing your project for AI search, TruQalis automatically runs a **3-Layer Privacy Shield** that hides:
1. **Secret Passwords & Cloud Keys** (API keys, login tokens, private certificates, and database passwords).
2. **Personal & Payment Info** (credit card numbers, social security numbers, phone numbers, and private emails).
3. **Random Secret Strings** (long, hidden security codes).

In addition, every single project has its own locked boundary and unique secret key — an AI connected to **Project A** can **never** see a single word from **Project B**.

---

## Works with 13+ Popular AI & Coding Tools
Inside TruQalis Studio, a built-in **1-Click Setup Guide** generates ready-to-copy connection settings for:
* **AI Coding Editors:** Cursor, VS Code, Windsurf, Antigravity, Zed, Neovim
* **Professional IDEs:** IntelliJ IDEA, PyCharm, WebStorm, Eclipse
* **Cloud Workspaces & Chat Apps:** Claude Desktop, ChatGPT / Custom Actions, GitHub Codespaces, Replit

---

## Step-by-Step: How to Connect Your AI Tool
1. **Open your project** in TruQalis Studio.
2. **Click the MCP / AI Integration button** in your project header or settings.
3. **Generate your unique Project Key** (one click) and pick your favorite tool (for example, *Cursor*, *Claude*, or *Antigravity*) from the list.
4. **Copy the ready-made setup block** and paste it into your AI tool's settings following the simple on-screen instructions.
5. **Start talking to your AI!** Ask it to summarize your project blueprint, save brainstormed slices, or code your next sprint task with zero guesswork.

---

# Part 2: Developer Reference

> **For Developers:** The `mcp/` workspace (`d:\TruQalis\mcp`) is a standalone **Node.js >= 22 (ESM) + Express 5 + `@modelcontextprotocol/sdk`** service. It contains **zero internal LLMs** — acting purely as a fast, deterministic hybrid-search and structured-write bridge over shared MongoDB collections.

## 1. Architecture & Pipeline Diagram

```mermaid
flowchart LR
    Agent["IDE or AI Agent\n(Cursor, VS Code, Claude,\nWindsurf, Antigravity)"] <-->|"POST /mcp, GET /sse,\nstdio, or /api/v1/*"| Auth["Constant-Time Key Check\n(auth/projectKey.js)"]
    Auth -->|"Read Tools"| Search["Hybrid Retrieval\n(Vector + 3-Tier BM25 + RRF)"]
    Auth -->|"Write Tools"| Writers["8 Domain Writers\n(src/writers/*.js)"]
    Writers -->|"Upserts Artifacts"| Mongo[("MongoDB Core\nCollections")]
    Mongo -->|"9 Domain Chunkers +\n3-Layer Redactor + SHA-256 Diff"| Sync["Incremental Indexer\n(indexer/sync.js)"]
    Sync -->|"Cloudflare BGE or\nGemini 768-d Embeddings"| VecDB[("mcp_chunks &\nmcp_index_state")]
    VecDB <--> Search
```

## 2. Key Codebase Map (`d:\TruQalis\mcp\src\`)

| Folder / File | Plain-English Role |
| :--- | :--- |
| `src/index.js` & `src/app.js` | Boots either the Express 5 HTTP server (`MCP_TRANSPORT=http`, default port `3001`) or `stdio` subprocess mode (`MCP_TRANSPORT=stdio`). |
| `src/config/env.js` | Zod-validated environment config (MongoDB URI, Cloudflare/Gemini embedding settings, RRF weights, rate limits). |
| `src/auth/projectKey.js` | Extracts `x-api-key` (`trq_mcp_...`) + `x-project-id`, hashes with SHA-256, and verifies against `Project.mcpSecretKey` using `crypto.timingSafeEqual` (including dummy compare on 404 to prevent timing attacks). |
| `src/embeddings/` | Pluggable 768-dimension embedding engine (`provider.js`) supporting **Cloudflare Workers AI** (`cloudflare.js`, `@cf/baai/bge-base-en-v1.5`) and **Google Gemini** (`gemini.js`, `gemini-embedding-2`). |
| `src/indexer/sync.js` & `chunkers/*.js` | **9 domain chunkers** (`project.js`, `database.js`, `diagrams.js`, `api.js`, `documents.js`, `tasks.js`, `testing.js`, `modelOptimizer.js`, `memory.js`). Hashes each sanitized chunk with SHA-256 so **only modified chunks** are re-embedded! |
| `src/utils/redact.js`, `luhn.js`, `entropy.js` | **3-Layer Redactor:** Layer 1 regex signatures (API keys, JWTs, DB URIs), Layer 2 Luhn-checked payment cards + SSNs/emails/phones, Layer 3 Shannon high-entropy secret tokens. |
| `src/retrieval/` | `search.js` (Atlas `$vectorSearch`), `bm25.js` (3-tier fallback: Atlas `$search` → Mongo `$text` → tokenized regex), `rrf.js` (Reciprocal Rank Fusion), and `blueprint.js` (`getBlueprint` + portable Markdown memory export). |
| `src/guidance/instructions.js` | Serves exact syntax examples and guardrails via `getInstruction` so AI agents format DBML, slices, Mermaid, API docs, tasks, and tests cleanly on the first call. |
| `src/writers/` | **8 structured writers:** `dbmlWriter.js`, `markdownWriter.js` (slices, architecture, research), `apiDocWriter.js`, `tasksWriter.js`, `testingWriter.js`, `modelConfigWriter.js`, `memoryWriter.js`, and `lifecycleWriter.js`. |
| `src/transports/` | `mcp.js` (Streamable HTTP `POST /mcp` + legacy `GET /sse` & `POST /messages`), `rest.js` (`/api/v1/*`), and `openapi.js` (`GET /openapi.json` OpenAPI 3.1 generator). |

*(On the Studio side, key creation and IDE copy-paste snippets live in `client/src/components/settings/McpIntegrationModal.jsx` and `client/src/components/settings/mcp/*`, backed by `GET / POST / DELETE /api/project/:projectId/mcp-key` in `server/controllers/projectController.js`.)*

## 3. Complete MCP Tool & REST Endpoint Registry

| MCP Tool Name | REST Endpoint (`/api/v1/...`) | Underlying Handler | Purpose |
| :--- | :--- | :--- | :--- |
| `searchProjectContext` | `POST /api/v1/search` | `retrieval/search.js` | Hybrid vector + 3-tier BM25 lookup across any `section` or `"all"`. |
| `getBlueprint` | `POST /api/v1/blueprint` | `retrieval/blueprint.js` | Paginated full-section reader (`schema`, `api`, `document_slices`, `architecture_diagram`, `research_data`, `test_cases`, `model_configuration`, `tasks`, `project_log`). |
| `getInstruction` | `POST /api/v1/instruction` | `guidance/instructions.js` | Returns syntax rules & examples before calling any write tool. |
| `writeSchema` | `POST /api/v1/write/dbml` | `writers/dbmlWriter.js` | Merges DBML tables/collections, enums, and refs into Database Studio. |
| `writeDocumentSlices` | `POST /api/v1/write/doc-slices` *(alias `/write/md`)* | `writers/markdownWriter.js` | Merges/appends categorized slices (`## [category] Title`) or renames slices. |
| `writeArchitectureDiagram` | `POST /api/v1/write/architecture` | `writers/markdownWriter.js` | Creates or updates Mermaid diagram sheets in Architecture Studio. |
| `writeResearchData` | `POST /api/v1/write/research` | `writers/markdownWriter.js` | Writes Markdown tables into Market Research spreadsheet tabs. |
| `writeApi` | `POST /api/v1/write/apidoc` | `writers/apiDocWriter.js` | Compiles `apidoc` Markdown or OpenAPI 3.0 JSON into API Builder widgets. |
| `writeTasks` | `POST /api/v1/write/tasks` | `writers/tasksWriter.js` | Creates/updates Agile sprints and Kanban tasks from Markdown checklists. |
| `writeTestCases` | `POST /api/v1/write/tests` | `writers/testingWriter.js` | Creates/updates QA test suites (`Functionality`, `Usability`, `Security`, `Performance`). |
| `writeProjectLog` | `POST /api/v1/write/project-log` *(alias `/write/memory`)* | `writers/memoryWriter.js` | Saves `[decision]`, `[convention]`, `[handoff]`, and `[gotcha]` entries into `ProjectMemory` (auto-archiving older handoffs). |
| `writePrompts` | `POST /api/v1/write/model-config` | `writers/modelConfigWriter.js` | Saves AI prompt profiles, variables, and model settings into AI Optimizer. |

*(Utility REST endpoints: `GET /api/v1/memory/export`, `GET /api/v1/tools`, `POST /api/v1/tools/:toolName`, `POST /api/v1/index/sync`, `GET /api/v1/index/status`, and `GET /health`.)*

## 4. Where to Make Changes & Important Gotchas

* **Adding a new MCP tool:** Define its Zod schema and handler in `mcp/src/tools/definitions.js`, register it in `mcp/src/tools/registry.js`, expose its REST alias in `mcp/src/transports/rest.js` + `openapi.js`, and add syntax guidance in `mcp/src/guidance/instructions.js`.
* **Never `console.log` in `mcp/src/`:** In `stdio` mode, `stdout` is strictly reserved for JSON-RPC MCP frames! Always log via `src/utils/logger.js` (which writes to `stderr`).
* **One-time Vector Index setup:** On a fresh MongoDB Atlas cluster, run `npm run index:create` inside `d:\TruQalis\mcp` to create `mcp_chunks_vector` (768 dimensions) and `mcp_chunks_text`.
