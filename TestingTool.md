# Testing Management Tool — Simple Guide

## What Is This Tool?
Before handing a car to a customer, a factory runs a safety and quality checklist: *Do the brakes work? Do the headlights turn on? Do the doors lock properly?*

The **Testing Management Tool** in TruQalis is that exact quality checklist for your software project. It gives your team a dedicated, easy-to-read place to list every check your app must pass before launch, record how to test each feature step by step, and track what **Passed**, what **Failed**, and what is still **Pending**.

---

## Why Does Your Team Need It?
* **Prevents embarrassing launch bugs:** Teams often rush to launch and forget to test edge cases (like what happens when a customer enters an expired coupon or clicks "Pay" twice).
* **Clear instructions for anyone to test:** Even a non-technical founder, junior tester, or client can follow the plain step-by-step instructions and check whether the app behaves as expected.
* **Protects speed, usability, and safety:** Quality is more than "does the button click" — it also covers whether screens are easy to use and whether private data stays locked.
* **Gives proof of quality:** Live pass-rate progress bars show managers and clients that the product was thoroughly verified, not just rushed out the door.

---

## Organized Quality Tabs
To keep checks neat and easy to browse, the Testing Management Tool groups your quality checks into clear tabs:

### 1. Functionality Checks ("Does It Work Properly?")
* Verifies that every feature does its job accurately — signing up, resetting passwords, calculating totals, uploading photos, sending notifications, and handling errors gracefully.

### 2. Usability Checks ("Is It Easy and Friendly for Real People?")
* Verifies that screens look clean on phones and computers, buttons are easy to find, error messages make sense in plain English, and users do not get confused or stuck.

### 3. Security Checks ("Is It Safe from Misuse?")
* Verifies that logged-out visitors cannot see private pages, regular users cannot access admin controls, passwords and sensitive details stay hidden, and unsafe inputs are blocked.

*(Note: When AI assistants send test suites via AI Connection, performance benchmarks and target response times like "loads under 200 milliseconds" are also captured cleanly alongside your test metadata!)*

---

## What Details Are Inside Each Test Case?
Every quality check card holds clear, practical fields so nothing is vague:
* **Title:** A short name for what is being checked (for example: *Customer Login with Wrong Password*).
* **Priority:** How urgent this check is — **Low**, **Medium**, **High**, or **Critical**.
* **Status:** Current result — **Pending**, **Passed**, or **Failed**.
* **Precautions (Before You Start):** Anything needed before testing (for example: *Use a test account with zero balance*).
* **Step-by-Step Instructions:** Numbered actions anyone can follow (*1. Open login page, 2. Enter wrong password, 3. Click Sign In*).
* **Expected Result:** What **should** happen (*App shows a friendly red message saying "Incorrect email or password"*).
* **Actual Result:** What **actually** happened during testing (so developers know exactly what broke if a test fails).
* **Environment & Target Speed (SLA):** Where it was tested (such as *Staging Web*, *iPhone Safari*, or *Production*) and how fast it should respond (for example: *Under 1 second*).
* **Notes:** Extra observations or tips for the team.

---

## Quick Filters & Live Quality Scoreboard
At the top of the tool, you get:
* **Live Pass-Rate Metrics Bar:** Instantly see total checks, how many **Passed**, how many **Failed**, how many are **Pending**, and your overall completion percentage.
* **Instant Search & Filters:** Filter your list in one click by **Status** (*show me only Failed checks!*) or **Priority** (*show me all Critical checks before we launch today!*).

---

## How It Connects to Other TruQalis Tools
* **Community Blueprints:** Many starter blueprints in **Blueprint Explore** come pre-loaded with expert Functionality and Security test checklists for payments, logins, healthcare, fintech, and e-commerce!
* **AI Connection (MCP):** Your AI assistant can read your **Document Slices** and **API Builder** endpoints and automatically generate a complete quality checklist for your team — or read failed test cases directly inside your coding editor to fix bugs fast.

---

## Step-by-Step: How to Use It
1. **Open your project** and click **Testing Management**.
2. **Pick a category tab** — *Functionality*, *Usability*, or *Security*.
3. **Add your test checks** (or let your AI assistant generate them from your finalized feature specs).
4. **Set priorities** — mark payment, login, and data-safety checks as **Critical** or **High**.
5. **Run through the steps** once developers finish a feature:
   * If it works just like the *Expected Result*, mark it **Passed**.
   * If something goes wrong, write what happened in *Actual Result* and mark it **Failed** so developers can fix it right away.
6. **Filter by Failed / Critical** before release day until every important check turns green!

---

# Part 2: Developer Reference

> **For Developers:** This section maps the **Testing Management Tool** to its React page, local Dexie store, Express API, MongoDB schema, and MCP QA writer.

## 1. End-to-End Data Flow

```mermaid
flowchart LR
    UI["TestingPage.jsx\n(Functionality, Usability\n& Security Suites)"] <-->|"Offline-First Cache"| Dexie["Local Dexie DB\n(testingDesigns)"]
    UI <-->|"GET & PUT /api/testing/:id"| API["Express Server\n(testingDesignController.js)"]
    API <-->|"Mongoose"| Mongo[("MongoDB\n(TestingDesign)")]
    Mongo <-->|"Chunker & QA Writer"| MCP["MCP Server\n(testing.js & testingWriter.js)"]
```

## 2. Key Codebase Files (`client/`)

| File / Folder | Plain-English Role |
| :--- | :--- |
| `client/src/pages/TestingPage.jsx` | Main page mounted at `/testing/:id`. Normalizes test records, loads instant local Dexie cache first, syncs remote `/api/testing/:id`, and handles CRUD + filtering. |
| `client/src/components/Testing/TestingTabNav.jsx` | Category tab switcher (`functionality`, `usability`, `security`). |
| `client/src/components/Testing/TestingMetricsBar.jsx` | Calculates and displays total tests, Passed, Failed, Pending counts, and live pass-rate progress bar. |
| `client/src/components/Testing/TestingConstants.js` | Defines `TESTING_CATEGORIES`, `STATUS_OPTIONS` (`Pending`, `Passed`, `Failed`), and `PRIORITY_OPTIONS` (`Low`, `Medium`, `High`, `Critical`). |

## 3. Local Storage & Cloud Database Models

* **Local Browser DB (`client/src/data/db.js`):**
  * `db.testingDesigns` (physical store `_c_asset_10`) — keyed by `testingId` (matches `projectId`).
* **MongoDB Model (`server/models/TestingDesign.js`):**
  * Top-level fields: `testingId`, `projectId`, `teamId`, `title`, `lastModified`, and `tests[]`.
  * Each item inside `tests[]` stores:
    * `id` (UUID)
    * `category` (`functionality`, `usability`, `security`, or `performance` via MCP)
    * `priority` (`Low`, `Medium`, `High`, `Critical`)
    * `status` (`Pending`, `Passed`, `Failed`)
    * `title`, `precautions`, `steps`, `expectedResult`, `actualResult`, `environment`, `targetSla`, `note`

## 4. Backend Express API Routes (`server/`)

*(Mounted at `/api/testing` in `server/routes/testingDesign.js` → `testingDesignController.js`.)*

| Method & Route | Controller | What It Does |
| :--- | :--- | :--- |
| `GET /api/testing/:id` | `testingDesignController.getTestingDesign` | Fetches the QA test suite for `testingId` / `projectId`. |
| `PUT /api/testing/:id` | `testingDesignController.updateTestingDesign` | Saves updated test cases and metadata to MongoDB and invalidates team restore cache. |

## 5. MCP Server Connection (`mcp/`)

* **Search Indexing (`mcp/src/indexer/chunkers/testing.js`):** Chunks QA test cases so AI coding tools can search failing or critical test cases by keyword or feature.
* **Blueprint Reader (`mcp/src/retrieval/blueprint.js`):** `getBlueprint` with `section: "test_cases"` returns the entire QA test suite in structured Markdown.
* **AI Write Tool (`mcp/src/writers/testingWriter.js`):** `writeTestCases` (`POST /api/v1/write/tests`) parses Markdown category headings (`## Functionality`, `## Usability`, `## Security`, `## Performance`) and checkbox items (`- [ ]` Pending, `- [x]` Passed) with child bullets (`steps:`, `expected:`, `precautions:`), merging updates cleanly by test title.
* **Format Guidance:** Call `getInstruction` with topic `"writeTestCases"`.

## 6. Where to Make Changes & Important Gotchas

* **Category normalization gotcha:** Notice in `TestingPage.jsx` (`normalizeTests`), the UI currently normalizes categories onto the 3 visible UI tabs (`functionality`, `usability`, `security`). If you add a 4th visible tab (such as `performance`) to the UI, add `'performance'` to both `TESTING_CATEGORIES` in `TestingConstants.js` and `validCategories` inside `TestingPage.jsx`!
