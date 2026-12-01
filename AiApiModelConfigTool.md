# AI API Model Config Tool — Simple Guide

## What Is This Tool?
Almost every modern software product now includes smart AI features inside it — such as a customer support chatbot, an automatic invoice reader, a resume screener, a content writer, or a smart search assistant.

When your app uses AI behind the scenes, two things decide whether that AI is **helpful and affordable** or **confusing and expensive**:
1. **The instructions (prompts)** you give the AI.
2. **The model settings and knowledge** you connect to it.

The **AI API Model Config Tool** (also called the **AI Optimizer**) is a dedicated studio inside TruQalis where your team writes, tests, versions, and budgets all the AI instructions and settings your product uses — cleanly organized in one place instead of buried randomly inside code.

---

## Why Does Your Team Need It?
* **Consistent AI answers:** When developers type rough, untested instructions in a hurry, the AI gives messy or unpredictable replies to customers.
* **Avoid surprise AI bills:** Every word sent to and from an AI model costs money. Without checking word/token sizes upfront, monthly AI bills can spiral out of control.
* **Non-technical teammates can improve AI behavior:** Product managers and domain experts often know the business rules better than programmers — here, they can refine how the AI speaks and behaves visually!
* **Version safety:** Track which prompt is a *Draft* and which is approved for *Production* so nobody accidentally breaks a working AI feature.

---

## Key Features Explained Simply

### 1. System Instruction Designer (Teaching Your AI Its Job)
* Write clear instructions telling your app's AI **who it is**, **what tone to use**, **what rules it must never break**, and **how its answer should be formatted** (such as plain text or structured fields).
* Create separate saved prompt profiles for different features in your app — for example: *Customer Support Helper*, *Order Summary Generator*, and *Fraud Risk Checker*.
* Track version numbers (like `1.0.0`, `1.1.0`) and status labels (*Draft* vs. *Production*).

### 2. Dynamic Fill-in-the-Blank Variables
Real apps plug live customer details into AI instructions.
* Add simple fill-in-the-blank placeholders like `{{customer_name}}`, `{{order_status}}`, or `{{user_question}}`.
* Give each placeholder a clear description, a default backup value, and a **sample test value** so you can test realistic scenarios right away.

### 3. Simple Dials to Control AI Behavior
Fine-tune how each AI feature responds without touching code:
* **Target AI Model:** Pick which AI model fits the task best (for example, a fast lightweight model for quick tags, or a deeper reasoning model for complex analysis).
* **Creativity Dial (Temperature):** Lower it when you want strict, factual, repeatable answers (like extracting numbers from an invoice), or raise it slightly for creative writing (like drafting marketing copy).
* **Answer Length Limit:** Cap how long the AI's reply can be so responses stay snappy and predictable.
* **Output Style:** Choose whether the AI replies in normal conversation text or clean structured data that your app's screens can display automatically.

### 4. Live Word, Token & Cost Calculator
Before launching an AI feature to thousands of users, open the **Cost & Token Inspector**:
* Counts exactly how much AI "reading space" (tokens) your instructions and sample inputs use.
* Estimates what 1,000 or 100,000 customer requests will cost across popular AI providers — helping you trim wordy instructions and save money before going live!

### 5. Knowledge Grounding Settings (Teaching AI Your Business Facts)
* Plan how your product's own AI features will look up company help articles, product catalogs, or policy documents so your app's AI answers with real company facts instead of guessing.

---

## How It Connects to Other TruQalis Tools
* **REST API Builder:** When an API endpoint in your app uses AI (like a *Smart Search* or *Summarize Report* endpoint), its exact AI prompt and model settings live right here in the AI API Model Config Tool.
* **AI Connection (MCP):** Developers working in their coding editor can pull your exact approved prompts, variables, and model settings straight into the app — or save newly tuned prompt configs back into TruQalis automatically.

---

## Step-by-Step: How to Use It
1. **Open your project** and click **AI API Model Config**.
2. **Create a new Prompt Profile** for a smart feature in your app (for example, *Smart Ticket Sorter*).
3. **Write clear instructions** explaining the AI's job and rules.
4. **Add variables** like `{{ticket_message}}` and enter a realistic sample message to test with.
5. **Adjust the model dials** — choose your preferred AI model, keep creativity low for factual tasks, and set a sensible length limit.
6. **Check the Cost Inspector** to verify that each run is fast and affordable.
7. **Mark as Production** so your engineering team and coding AI use the exact approved configuration!

---

# Part 2: Developer Reference

> **For Developers:** This section maps the **AI API Model Config Tool** (`ApiModelOptimizer`) to its frontend files, token calculator, local Dexie store, Express API, MongoDB model, and MCP prompt writer.

## 1. End-to-End Data Flow

```mermaid
flowchart LR
    UI["ApiModelOptimizerPage.jsx\n(Prompting, Sandbox Eval\n& Token Inspector)"] <-->|"Live Reads & Edits"| Dexie["Local Dexie DB\n(apiModelOptimizers)"]
    Dexie <-->|"GET, PUT & DELETE\n/api/model-optimizer/:id"| API["Express Server\n(apiModelOptimizerController.js)"]
    API <-->|"Mongoose"| Mongo[("MongoDB\n(ApiModelOptimizer)")]
    Mongo <-->|"Chunker & Prompt Writer"| MCP["MCP Server\n(modelOptimizer.js &\nmodelConfigWriter.js)"]
```

## 2. Key Codebase Files (`client/`)

| File / Folder | Plain-English Role |
| :--- | :--- |
| `client/src/pages/ApiModelOptimizerPage.jsx` | Main studio page mounted at `/optimizer/:id`. Loads local Dexie record and syncs changes to `/api/model-optimizer/:id`. |
| `ApiModelOptimizer/PromptingTab.jsx` | System instruction editor supporting `{{variable}}` placeholders, model parameter sliders (`temperature`, `topP`, `maxTokens`, `responseFormat`), versioning, and `draft` / `production` status tags. |
| `ApiModelOptimizer/SandboxEvalTab.jsx` & `evalConfig.js` | Interactive test bench for evaluating prompts against sample variable inputs (uses `/api/gemini-proxy` in Vite dev when testing Gemini models). |
| `ApiModelOptimizer/TokenInspectorModal.jsx` & `modelPricing.js` | Counts exact tokens client-side via `js-tiktoken` and calculates estimated per-1K / per-1M call costs across major LLM models. |
| `ApiModelOptimizer/CodeExportModal.jsx` | Generates ready-to-copy SDK integration snippets from the active prompt configuration. |

## 3. Local Storage & Cloud Database Models

* **Local Browser DB (`client/src/data/db.js`):**
  * `db.apiModelOptimizers` (physical store `_c_asset_20`) — keyed by `optimizerId` (matches `projectId`).
* **MongoDB Model (`server/models/ApiModelOptimizer.js`):**
  * Key fields: `optimizerId`, `projectId`, `teamId`, `title`, `systemPrompting` (`activePromptId`, `prompts[]` where each prompt contains `id`, `title`, `systemInstruction`, `variables[]`, `parameters`, ` outputSchema`, `version`, `status`), and `lastModified`.

## 4. Backend Express API Routes (`server/`)

*(Mounted at `/api/model-optimizer` in `server/routes/apiModelOptimizer.js` → `apiModelOptimizerController.js`.)*

| Method & Route | Controller | What It Does |
| :--- | :--- | :--- |
| `GET /api/model-optimizer/:id` | `getOptimizer` | Fetches prompt configurations and model settings for the project. |
| `PUT /api/model-optimizer/:id` | `updateOptimizer` | Upserts system prompts, variables, and model parameters. |
| `DELETE /api/model-optimizer/:id` | `deleteOptimizer` | Deletes the optimizer record when a resource is removed. |

## 5. MCP Server Connection (`mcp/`)

* **Search Indexing (`mcp/src/indexer/chunkers/modelOptimizer.js`):** Indexes every prompt profile so coding agents can search approved system prompts and variable names.
* **Blueprint Reader (`mcp/src/retrieval/blueprint.js`):** `getBlueprint` with `section: "model_configuration"` returns all prompt profiles, parameters, variables, and output schemas.
* **AI Write Tool (`mcp/src/writers/modelConfigWriter.js`):** `writePrompts` (`POST /api/v1/write/model-config`) parses `## Prompt: Title`, parameters, `### System Instruction`, `### Variables`, and `### Output Schema`, merging matching prompts by title.
* **Format Guidance:** Call `getInstruction` with topic `"writePrompts"`.

## 6. Where to Make Changes (Developer Tips)

* **Updating LLM pricing tables:** Edit `client/src/components/ApiModelOptimizer/modelPricing.js` whenever OpenAI, Google Gemini, or Anthropic update per-million token prices.
* **Default initialization:** When a new commercial software project opens in `RecentProjectChildPage.jsx`, a starter `Core API Assistant` prompt profile is seeded automatically if `db.apiModelOptimizers` is empty.
