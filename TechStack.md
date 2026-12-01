# How TruQalis Is Built — Simple Technology Guide

## Why Does Our Technology Matter to You?
You do **not** need to be a computer scientist to appreciate good engineering — just like you do not need to be a mechanic to enjoy a car that starts instantly, runs smoothly, and keeps your family safe.

This guide explains, in **plain everyday words**, how the six parts of TruQalis are built and why those choices make your daily work **faster, safer, and completely reliable**.

---

## The Six Connected Parts of TruQalis
Behind the scenes, TruQalis is organized into **six specialized workspaces** that work together seamlessly:

| Part of TruQalis | Everyday Role | Why It Was Built This Way |
| :--- | :--- | :--- |
| **1. Public Website** | Main front door, guides, coin pricing, and new team sign-up | Loads instantly on phones and computers and makes learning & signing up effortless. |
| **2. Talent Marketplace** | Directory of pre-vetted specialist software teams | Lets founders and agencies browse verified squads, past work, and clear deliverables fast. |
| **3. TruQalis Studio App** | Daily workspace with all 7 project tools, Blueprints, and Client Panel | Installs like a clean desktop app, saves your work instantly on your computer, and even works smoothly if your internet flickers. |
| **4. Cloud Sync & Team Server** | Central brain for logins, team roles, permissions, and cloud backup | Keeps your whole team in sync across devices in fractions of a second while locking down private projects. |
| **5. AI Connection Server (MCP)** | Universal smart bridge to 13+ AI coding and chat assistants | Feeds your AI assistants exact, verified project facts — without guessing and while hiding private secrets. |
| **6. Super-Admin Console** | Platform operations & blueprint approval center | Keeps the platform healthy, protects accounts with two-step security codes, and reviews community templates for quality. |

---

## Five Everyday Benefits of How TruQalis Works

### 1. Instant "Zero-Wait" Speed (Local-First Studio App)
Have you ever used a web app where every single click shows a spinning loading wheel for three seconds? That breaks your focus.
* **TruQalis Studio** runs as an **installable desktop-style app** on Windows, Mac, and Linux.
* Whenever you drag a task card, add a database column, or write a requirement slice, it **saves immediately right on your own computer** with zero waiting!
* Quietly in the background, TruQalis backs up your changes to the cloud and syncs updates with your teammates so everyone stays up to date without ever slowing you down.

### 2. Encrypted Device Storage (Protected Even on Shared Computers)
Because TruQalis saves a fast local copy on your computer for speed, it also protects that local copy:
* Every project record stored inside the app on your computer is **scrambled and locked (encrypted)**.
* When you sign out — or if your login session expires — local project data is wiped cleanly so unauthorized people cannot peek at your work.

### 3. Ultra-Fast Cloud Memory Layers
When a teammate opens a project from across the world, they should not have to wait for slow cloud servers:
* TruQalis uses **two layers of high-speed memory** in front of its cloud database — like keeping your most-used folders right on top of your desk instead of walking down to the basement filing cabinet every time.
* Even better, when you edit one small item, TruQalis sends **only what changed** instead of re-uploading your entire project, saving time and internet data.

### 4. Smart Meaning + Keyword Search for AI
To help connected AI tools find the right rule inside huge projects:
* TruQalis turns each table, API, document slice, and task into **smart searchable cards**.
* When you update a single slice, TruQalis is smart enough to refresh **only that one changed card** in its search index — keeping your AI assistant constantly up to date without wasting computing power.
* It combines **meaning-based AI search** with **exact keyword matching**, so your AI never misses a detail.

### 5. Multi-Layer Security & Team Isolation
Your business ideas and client specifications are valuable intellectual property:
* **Strict Team Walls:** Every company workspace and project is strictly separated — another team can never view or search your private data.
* **Safe Login Keys:** Sessions refresh smoothly while you work, and sensitive areas like the Admin Console require a two-step one-time verification code.
* **Automatic Secret Scrubbing:** Passwords, private keys, and card numbers are automatically masked before anything enters the AI search index.

---

## Summary in One Sentence
TruQalis combines the **instant speed of a desktop app**, the **team collaboration of the cloud**, and a **verified, privacy-safe bridge to modern AI tools** — so your team spends 100% of its energy building great products instead of fighting slow or disconnected software.

---

# Part 2: Developer Reference

> **For Developers:** Here is the exact technical stack, architecture map, local storage encryption design, and caching hierarchy across all six workspaces in the `d:\TruQalis` monorepo. *(For step-by-step local startup commands, ports, and `.env` setup, see [**DeveloperSetup.md**](./DeveloperSetup.md).)*

## 1. Monorepo Architecture Diagram

```mermaid
flowchart TB
    subgraph WebApps["Public Next.js 16 / React 19 Portals"]
        Website["website (Port 3000)\nLanding, Docs, Pricing & Team Registration"]
        Talents["talents (Port 3001)\nDomain Squads & Hiring Inquiries"]
    end

    subgraph ViteApps["Vite 6 / React 18 Applications"]
        Client["client — TruQalis Studio PWA (Port 5173)\n7 Studios + Encrypted Dexie (_pwa_runtime_asset_cache)"]
        Admin["admin — Super-Admin Console (Port 5174)\n2-Step Admin OTP + Platform Telemetry"]
    end

    subgraph Backends["Node.js Backend Services"]
        Server["server — Core REST API (Port 5000)\nExpress 4 + Clustered Workers + L1 LRU + L2 Redis"]
        MCP["mcp — Hybrid RAG & Write Server (Port 3001 / stdio)\nNode >=22 + Express 5 + MCP SDK + 768-d Embeddings"]
    end

    subgraph CloudData["Shared MongoDB Atlas Cluster"]
        CoreCols[("34+ Core Mongoose Models\n(Users, Teams, Projects, Diagrams, APIs, FRDs...)")]
        VecCols[("MCP Search Collections\n(mcp_chunks & mcp_index_state)")]
    end

    Website -->|"/api/auth/*"| Server
    Talents -->|"Squad Leads & Inquiries"| Server
    Client <-->|"Granular CRUD + /api/project/backup & /restore"| Server
    Admin <-->|"/api/admin/* + OTP Auth"| Server
    Server <--> CoreCols
    CoreCols <-->|"Read Chunks & Write Compilers"| MCP
    MCP <--> VecCols
```

## 2. Exact Technology Stack by Workspace

| Workspace | Directory | Core Runtime & Framework | Key Libraries & Engines |
| :--- | :--- | :--- | :--- |
| **`website`** | `d:\TruQalis\website` | Next.js `16.2`, React `19`, TypeScript `5.7` | Tailwind CSS `4.2`, Framer Motion `12`, `@base-ui/react`, `lucide-react`, `@vercel/analytics` |
| **`talents`** | `d:\TruQalis\talents` | Next.js `16.2`, React `19`, TypeScript `5.7` | Tailwind CSS `4.2`, Framer Motion `12`, `lucide-react` |
| **`client`** | `d:\TruQalis\client` | React `18.2`, Vite `6.4` (`es2022`), React Router `6.30` | `dexie` `3.2`, `@monaco-editor/react`, `@dbml/core`, `mermaid` `12`, `react-quill-new`, `@dnd-kit`, `js-tiktoken`, `jspdf`, `@douyinfe/semi-ui`, Tailwind `4.0` |
| **`admin`** | `d:\TruQalis\admin` | React `18.2`, Vite `6.4`, React Router `6.30` | Tailwind CSS `4.0`, `lucide-react` |
| **`server`** | `d:\TruQalis\server` | Node.js (CommonJS + `cluster.js`), Express `4.18` | `mongoose` `7.0`, `lru-cache` `11.5`, `ioredis` `6.0`, `jsonwebtoken`, `bcryptjs`, `helmet`, `compression`, `nodemailer` |
| **`mcp`** | `d:\TruQalis\mcp` | Node.js `>=22` (ESM), Express `5.3` | `@modelcontextprotocol/sdk` `1.32`, `mongodb` `7.7` native driver, `@google/genai` + Cloudflare BGE embeddings, `zod` `4.6`, `pino`, `vitest` |

## 3. Key Architectural Highlights Every Developer Should Know

### A. Stealth Encrypted Local-First Dexie (`client/src/data/db.js` & `utils/secureStorage.js`)
* **Physical Store Camouflage:** In browser DevTools, IndexedDB is named `_pwa_runtime_asset_cache` with 20 stores (`_c_asset_01` through `_c_asset_20`) exposing only primary keys (`id`, `eventId`, `notificationId`).
* **Virtual Table Proxy:** `TABLE_MAP` maps friendly logical names (`db.projects`, `db.diagrams`, `db.apiDesigns`, etc.) onto those physical stores and patches `Table.prototype.where` for seamless in-memory virtual filtering.
* **Record-Level Encryption:** A custom Dexie `dbcore` middleware encrypts all business attributes into `__enc_payload__` (`TQENC25$` + 25-byte XOR masking + Base64), while `localStorage` and `sessionStorage` values are similarly encoded.

### B. PWA Standalone Guard & Service Worker (`client/src/App.jsx` & `public/sw.js`)
* `<PwaOnlyRoute>` checks `display-mode: standalone` (installed desktop/mobile PWA). Regular browser visits to studio routes redirect to the marketing/download flow, while `/download`, `/client-portal/:id`, `/forgot-password`, and `/reset-password/:token` stay open in any browser.
* `public/sw.js` caches the app shell (`truqalis-shell-v3`) for fast offline-resilient startup, paired with `vercel.json` cache-control headers so `sw.js` and `index.html` never serve stale builds.

### C. Vite 14-Chunk Bundle Splitting (`client/vite.config.js`)
* Heavy libraries (`vendor-monaco`, `vendor-mermaid`, `vendor-dbml`, `vendor-semi`, `vendor-pdf-export`, `vendor-quill`, `vendor-tiktoken`, etc.) are split into dedicated cached vendor chunks so switching studios stays fast.

### D. L1 RAM + L2 Redis Cache Hierarchy (`server/utils/cache.js` & `cluster.js`)
* **L1 (`lru-cache`):** Serves hot team restore payloads directly from worker RAM in ~`0.17 ms`.
* **L2 (`ioredis`):** Shares cached entries across clustered CPU workers (~`0.40 ms`) and broadcasts cache-eviction messages over the `truqalis:cache:invalidate` Pub/Sub channel whenever any project mutates (gracefully falling back to L1-only if Redis is disabled).
