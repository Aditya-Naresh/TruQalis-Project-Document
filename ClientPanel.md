# Client Transparency Panel — Simple Guide

## What Is the Client Transparency Panel?
When a business hires a software agency, freelancer, or engineering team, the client often feels left in the dark:
* *"Have they actually started my project?"*
* *"Are we still on schedule for next Friday?"*
* *"Does their plan match what I asked for in our meeting?"*

Meanwhile, project managers waste hours every week taking screenshots, writing long update emails, and chasing feedback across WhatsApp, Slack, and email chains.

The **Client Transparency Panel** solves both sides at once. It gives your client a **clean, password-protected, custom-branded web link** where they can check real-time project progress, preview approved work safely, read clear status updates, and leave feedback in one organized place!

---

## Why Does Your Team (and Your Client) Love It?
* **Builds instant client trust:** Clients see real, verifiable progress anytime they want — replacing vague promises with visible proof.
* **Stops scope arguments & misunderstandings:** Because clients can preview approved plans and milestones early, any misunderstanding is caught on day 3 instead of launch day.
* **Safe, read-only viewing:** Clients can look at everything you choose to share, **without** any risk of accidentally editing or deleting your team's actual project work.
* **Custom white-label branding:** Add your agency or company brand name so the portal looks and feels like your own polished executive experience.
* **No software for the client to install:** While your team works inside the TruQalis Studio app, your client simply opens your shared link in any regular phone or computer web browser and enters their project password!

---

## The Four Simple Sections Your Client Sees
Once your client enters the password you set for them, they see four clear, friendly tabs:

### 1. Dashboard (Big-Picture Progress & Milestones)
* Shows overall project completion at a glance.
* Highlights active milestones, upcoming goals, and overall delivery momentum in plain business language so executives never feel overwhelmed by technical clutter.

### 2. Shared Modules (Live Read-Only Previews)
* You control **exactly** which parts of the project are visible to the client!
* Share clean, read-only previews of approved requirement documents, visual system plans, database structures, API capabilities, or sprint progress — while keeping internal team drafts private until they are ready.

### 3. Reports (Clear Status Updates)
* Displays structured progress summaries, completed deliverables, and milestone check-ins.
* Clients can review formal updates clearly without digging through dozens of old emails.

### 4. Discussions (Direct Feedback & Questions)
* Instead of scattering comments across five chat apps, clients type their questions, approvals, or change requests directly inside **Discussions**.
* Every comment stays permanently attached to the project so your team never misses a client request and always has a clear record of what was agreed.

---

## Full Control for Project Owners
From inside your project overview in TruQalis Studio, you stay 100% in charge:
* **Turn Sharing On or Off Anytime:** Enable the Client Panel when you are ready, or pause access with one switch.
* **Password Protection:** Set (or update) a dedicated access password so only invited client stakeholders can view the portal.
* **Custom Brand Name:** Display your studio, agency, or product name cleanly at the top of the portal.
* **Choose What to Show:** Toggle which modules and sections are shared so internal work-in-progress stays private until you approve it.

---

## Step-by-Step: How to Share Your Project with a Client
1. **Open your project** in TruQalis Studio.
2. **Click the Client Transparency / Share button** at the top of your project overview.
3. **Turn on Client Portal access**, enter your **Brand Name**, and set a **Portal Password**.
4. **Select which modules** you want the client to see (for example: *Milestones*, *Documents*, and *Task Progress*).
5. **Copy the shareable link** and send it to your client along with their password.
6. **Check Discussions** whenever your client posts feedback or approves a milestone!

---

# Part 2: Developer Reference

> **For Developers:** This section explains how the **Client Transparency Panel** works across regular browsers (outside the PWA gate), verifies project passwords, serves filtered read-only data, and stores client discussions.

## 1. End-to-End Request Flow

```mermaid
sequenceDiagram
    participant Owner as "Project Owner (Studio PWA)"
    participant Server as "Express Server (project & public routes)"
    participant Mongo as "MongoDB (Project & ClientDiscussion)"
    participant Client as "External Client Browser (/client-portal/:id)"

    Owner->>Server: "PUT /api/project/:id/transparency (password, brand, shared modules)"
    Server->>Mongo: "Saves Project.transparencyConfig"
    Client->>Server: "POST /api/public/project/:id/auth (portal password)"
    Server-->>Client: "Returns portal session access"
    Client->>Server: "GET /api/public/project/:id (fetches approved read-only modules)"
    Client->>Server: "POST /api/public/project/:id/discussions (posts feedback)"
    Server->>Mongo: "Persists ClientDiscussion thread"
```

## 2. Key Codebase Files (`client/`)

| File / Folder | Plain-English Role |
| :--- | :--- |
| `client/src/App.jsx` (line 188) | Mounts `/client-portal/:id` **outside** `<PwaOnlyRoute>` so external clients can open shared links in any normal mobile or desktop browser without installing the Studio PWA! |
| `client/src/pages/ClientPortalPage.jsx` | Handles password prompt screen, white-label header branding, and tab switching for external clients. |
| `ClientPortal/ClientDashboard.jsx` | Renders executive milestone progress and high-level delivery KPIs. |
| `ClientPortal/ClientSharedModules.jsx` | Renders read-only previews of only the specific modules enabled in `transparencyConfig`. |
| `ClientPortal/ClientReport.jsx` | Displays structured status reports and submitted feedback/issue tickets. |
| `ClientPortal/ClientDiscussion.jsx` | Interactive discussion board where clients create threads and post comments. |
| `RecentList/TransparencyModal.jsx` | Modal inside `RecentProjectChildPage.jsx` where project admins toggle portal access, set the password, customize brand title, and choose shared modules. |

## 3. Cloud Database Models (`server/models/`)

* **`Project.js` (`transparencyConfig` subdocument):** Stores `enabled` (boolean), `password` (portal access password), `brandName` (white-label display name), and module visibility flags.
* **`ClientDiscussion.js`:** Stores discussion threads per `projectId`, including thread `title`, `authorName`, `status` (`open`, `resolved`, etc.), `comments[]`, and timestamps.

## 4. Backend Express API Routes (`server/`)

| Method & Route | Controller | What It Does |
| :--- | :--- | :--- |
| `PUT /api/project/:projectId/transparency` | `projectController.updateTransparency` | Authenticated owner/admin route to update portal settings, password, and module toggles. |
| `POST /api/public/project/:projectId/auth` | `publicController.authenticateProject` | Validates the client's portal password before unlocking data. |
| `GET /api/public/project/:projectId` | `publicController.getPublicProject` | Returns white-label metadata and **only** the read-only data for shared modules (never exposes unshared studio data). |
| `POST /api/public/project/:projectId/feedback` | `publicController.submitFeedback` | Submits client feedback or issue tickets (`GET .../tickets` lists them). |
| `GET / POST /api/public/project/:projectId/discussions` | `publicController` | Lists or creates client discussion threads. |
| `POST /api/public/project/:projectId/discussions/:discussionId/comments` | `publicController.addDiscussionComment` | Appends a reply to an existing discussion thread. |
| `PUT /api/public/project/:projectId/discussions/:discussionId/status` | `publicController.updateDiscussionStatus` | Marks a discussion thread as resolved or open. |

## 5. Where to Make Changes & Security Gotchas

* **Never leak unshared fields:** If you add a new Studio module preview to the Client Portal, filter its fields inside `server/controllers/publicController.js` (`getPublicProject`) — never send raw internal documents to the client browser and rely on frontend hiding alone.
* **Keep route outside PWA guard:** Always keep `/client-portal/:id` above `<PwaOnlyRoute>` in `client/src/App.jsx` so external clients are never redirected away when opening links in Chrome/Safari.
