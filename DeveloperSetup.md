# Local Developer Setup — Ports, Environment Variables & Start Commands

## Part 1: Simple Overview (How the Local Workspace Fits Together)
The `d:\TruQalis` folder is a **monorepo** containing **six standalone apps**. The good news is that you do **not** have to run all six at the same time every day — you only start the apps related to what you are working on:

* **Working on Studio tools (Database, API, Docs, Tasks, Testing, AI Config, Stats)?**
  Run **`server`** + **`client`**.
* **Testing AI / IDE connections (Cursor, VS Code, Claude, Antigravity)?**
  Run **`server`** + **`client`** + **`mcp`**.
* **Editing the landing page, pricing page, or public docs?**
  Run **`website`** (plus **`server`** if testing team registration).
* **Editing Domain Squads in the Talent Marketplace?**
  Run **`talents`**.
* **Working on the Super-Admin dashboard?**
  Run **`server`** + **`admin`**.

---

## Part 2: Complete Developer Setup Reference

### 1. Local Port & Proxy Map

```mermaid
flowchart LR
    Web["website\nhttp://localhost:3000"] -->|"Auth & Registration"| Server["server (Core API)\nhttp://localhost:5000"]
    Talents["talents\nhttp://localhost:3001\n(or 3002 if MCP running)"] --> Server
    Client["client (Studio PWA)\nhttp://127.0.0.1:5173"] -->|"Vite /api Proxy"| Server
    Admin["admin (Admin Console)\nhttp://127.0.0.1:5174"] -->|"Vite /api Proxy"| Server
    Client -.->|"VITE_MCP_SERVER_URL"| MCP["mcp (Hybrid RAG & Write)\nhttp://localhost:3001"]
    Server <--> Mongo[("MongoDB\n(Local or Atlas)")]
    MCP <--> Mongo
```

| Workspace | Folder | Default Local URL / Port | Package Manager | Talks To |
| :--- | :--- | :--- | :--- | :--- |
| **`server`** | `d:\TruQalis\server` | `http://localhost:5000` | `npm` | MongoDB + optional Redis + SMTP |
| **`mcp`** | `d:\TruQalis\mcp` | `http://localhost:3001` *(or `stdio`)* | `npm` *(Node >= 22)* | Same MongoDB database + Cloudflare / Gemini Embeddings |
| **`client`** | `d:\TruQalis\client` | `http://127.0.0.1:5173` | `npm` | Proxies `/api/*` → `localhost:5000` |
| **`admin`** | `d:\TruQalis\admin` | `http://127.0.0.1:5174` | `npm` / `pnpm` | Proxies `/api/*` → `localhost:5000` |
| **`website`** | `d:\TruQalis\website` | `http://localhost:3000` | `pnpm` / `npm` | `server` (`localhost:5000`) |
| **`talents`** | `d:\TruQalis\talents` | `http://localhost:3001` | `pnpm` / `npm` | Standalone / `server` |

> **Port Overlap Tip:** Both `mcp` (`PORT=3001`) and `talents` (`next dev -p 3001`) default to port `3001`. If you want both running at the exact same time, start `talents` on port `3002` (`npx next dev -p 3002`) or set `PORT=3005` in `mcp/.env`.

---

### 2. Prerequisites
1. **Node.js `>= 22.x` LTS** (`mcp` requires Node 22+ ES Modules; all other workspaces also run smoothly on Node 22).
2. **`npm`** (bundled with Node) and optionally **`pnpm`** for `website`, `talents`, and `admin`.
3. **MongoDB:** Either a **MongoDB Atlas** cluster *(recommended so `$vectorSearch` works in `mcp`)* or a local MongoDB instance (`mongodb://localhost:27017/truqalis`).
4. **Optional Redis:** Only needed if testing multi-worker L2 caching in `server` (`server` automatically falls back to fast L1 RAM cache when Redis is off).

---

### 3. Environment Variables Reference (`.env`)

#### A. `d:\TruQalis\server\.env` (Copy from `server/.env.example`)
| Variable | Required? | Default / Example | Plain-English Purpose |
| :--- | :--- | :--- | :--- |
| `PORT` | Optional | `5000` | Port for the Express REST API server. |
| `MONGO_URI` | **Yes** | `mongodb+srv://.../truqalis` | MongoDB connection string shared with `mcp`. |
| `JWT_SECRET` | **Yes** | *(long random secret)* | Signs and verifies `jwt_access` and `jwt_refresh` tokens. |
| `CLIENT_URL` | Optional | `http://127.0.0.1:5173` | Used in password-reset links and CORS/email templates. |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USERNAME`, `EMAIL_PASSWORD`, `EMAIL_FROM` | For OTP / Reset Emails | SMTP credentials | Sends signup OTPs, admin 2FA OTPs, and password reset emails via `nodemailer`. |
| `ENABLE_REDIS`, `REDIS_URI` *(or `REDIS_URL`)* | Optional | Unset (disabled) | Enables L2 distributed cache & `truqalis:cache:invalidate` Pub/Sub across cluster workers. |

---

#### B. `d:\TruQalis\mcp\.env` (Copy from `mcp/.env.example`)
| Variable | Required? | Default / Example | Plain-English Purpose |
| :--- | :--- | :--- | :--- |
| `MONGO_URI` | **Yes** | *(same URI as `server`)* | Reads studio collections and writes `mcp_chunks` / `mcp_index_state`. |
| `MONGO_DB_NAME` | Optional | `truqalis` | Explicit database name override if omitted from `MONGO_URI`. |
| `EMBEDDING_PROVIDER` | Optional | `cloudflare` | Choose `'cloudflare'` (Workers AI BGE) or `'gemini'` (`gemini-embedding-2`). |
| `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_MODEL` | If provider = `cloudflare` | `@cf/baai/bge-base-en-v1.5` | Credentials & model for 768-d Cloudflare embeddings. |
| `GEMINI_API_KEY`, `EMBEDDING_MODEL` | If provider = `gemini` | `gemini-embedding-2` | Google Gemini API key for 768-d embeddings. |
| `EMBEDDING_DIMS` | Optional | `768` | Vector dimension count (must match Atlas `mcp_chunks_vector` index). |
| `SEARCH_MODE` | Optional | `hybrid` | `'hybrid'` (Vector + BM25 RRF), `'vector'`, or `'bm25'`. |
| `SYNC_STALE_MS` | Optional | `300000` (5 min) | Triggers non-blocking background re-sync when project index is older than this. |
| `MCP_TRANSPORT` | Optional | `http` | `'http'` (Express server on `PORT=3001`) or `'stdio'` (IDE subprocess mode). |
| `PORT` / `HOST` | Optional | `3001` / `0.0.0.0` | HTTP port and bind address for `mcp`. |
| `PROJECT_ID`, `PROJECT_KEY` | Only for `stdio` | `trq_mcp_...` | Required only when `MCP_TRANSPORT=stdio`. |
| `RATE_LIMIT_WINDOW_MS`, `RATE_LIMIT_MAX` | Optional | `60000` / `60` | Per-project-key rate limiting window and max requests. |

---

#### C. `d:\TruQalis\client\.env`
| Variable | Required? | Default / Example | Plain-English Purpose |
| :--- | :--- | :--- | :--- |
| `VITE_MCP_SERVER_URL` | Optional | `http://localhost:3001` | Base URL displayed inside `McpIntegrationModal.jsx` when generating IDE config snippets. |

---

#### D. `d:\TruQalis\website\.env` *(Optional)*
| Variable | Required? | Example | Plain-English Purpose |
| :--- | :--- | :--- | :--- |
| `NEXT_PUBLIC_SITE_URL` | Optional | `http://localhost:3000` | Canonical website URL used for SEO & sitemap generation. |
| `NEXT_PUBLIC_STUDIO_URL` | Optional | `http://127.0.0.1:5173` | Target Studio PWA link for download/redirect CTAs. |

---

### 4. Step-by-Step Start, Build & Test Commands

#### 1. Start Core Backend (`server`)
```powershell
cd d:\TruQalis\server
Copy-Item .env.example .env   # Fill in MONGO_URI and JWT_SECRET
npm install
npm run dev                   # Starts nodemon on http://localhost:5000
# Production single process:  npm start
# Production multi-core:      npm run start:cluster
```

#### 2. Start MCP Retrieval & Write Server (`mcp`)
```powershell
cd d:\TruQalis\mcp
Copy-Item .env.example .env   # Fill in MONGO_URI + embedding credentials
npm install
npm run index:create          # One-time setup on MongoDB Atlas: creates vector & text indexes
npm run dev                   # Starts MCP + REST server on http://localhost:3001
npm test                      # Runs Vitest suite (auth, hybrid search, RRF, redactor, tools)
```

#### 3. Start TruQalis Studio App (`client`)
```powershell
cd d:\TruQalis\client
npm install
npm run dev                   # Opens Vite dev server on http://127.0.0.1:5173
# Production build:           npm run build
```

#### 4. Start Super-Admin Console (`admin`)
```powershell
cd d:\TruQalis\admin
npm install
npm run dev                   # Opens Admin Console on http://127.0.0.1:5174
# Production build:           npm run build
```

#### 5. Start Public Website (`website`)
```powershell
cd d:\TruQalis\website
npm install                   # or: pnpm install
npm run dev                   # Opens Next.js site on http://localhost:3000
# Production build & start:   npm run build ; npm start
```

#### 6. Start Talent Marketplace (`talents`)
```powershell
cd d:\TruQalis\talents
npm install                   # or: pnpm install
npm run dev                   # Opens Talents portal on http://localhost:3001
# If MCP is already using port 3001: npx next dev -p 3002
```

---

### 5. Common Local Developer Gotchas & Quick Fixes

1. **Opening `client` (`http://127.0.0.1:5173`) in a normal browser tab redirects to `truqalis.vercel.app`!**
   * **Why:** `PwaOnlyRoute` in `client/src/App.jsx` checks `window.matchMedia("(display-mode: standalone)")` so protected Studio routes only open inside an installed PWA window.
   * **How to develop locally:** Either click the **Install App** icon in Chrome/Edge's address bar on `http://127.0.0.1:5173/download` to launch the local standalone PWA window (which still gets instant Vite HMR updates!), or temporarily return `true` inside `getIsStandalone()` in `client/src/App.jsx` while debugging in a normal browser tab (do not commit temporary bypasses).
2. **`mongodb+srv://` DNS `ECONNREFUSED` on Windows networks:**
   * **Why:** Some ISP routers fail Node.js SRV record lookups on Windows.
   * **Quick Fix:** Switch Windows IPv4 DNS to Google DNS (`8.8.8.8` / `8.8.4.4`) or Cloudflare (`1.1.1.1`), or use a standard non-SRV Atlas connection string.
3. **Testing MCP without MongoDB Atlas Vector Search locally:**
   * If using a local Community MongoDB container (which lacks Atlas `$vectorSearch`), set `SEARCH_MODE=bm25` in `mcp/.env` — `bm25.js` automatically falls back to standard MongoDB `$text` and regex search so you can still develop and test MCP tools offline!
