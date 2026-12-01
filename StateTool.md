# Stats & Project Health Tool — Simple Guide

## What Is This Tool?
Imagine driving a car with no dashboard — you cannot see your speed, how much fuel is left, or whether the engine warning light is flashing. Many software teams build projects blind just like that!

The **Stats Tool** (also called the **Project Health & Impact Dashboard**) is the live executive dashboard for your TruQalis project. It gathers real numbers from your Database, APIs, Documents, Tasks, and Tests and turns them into **easy-to-read health scores, progress charts, and early warning alerts** that anyone — technical or non-technical — can understand in seconds.

---

## Why Does Your Team Need It?
* **Instant big-picture clarity:** Founders, agency owners, and project managers can see how healthy and complete a project really is without asking developers to stop working and write status emails.
* **Stops surprise breakages ("Ripple Effects"):** In software, changing one small thing (like deleting a `phone_number` column in the database) can quietly break three screens and two APIs. Most teams only discover the crash after customers complain. This tool warns you right away!
* **Catches missing pieces before launch:** Highlights gaps like APIs missing login protection, tables without proper links, or unfinished tasks piling up.

---

## Key Features Explained Simply

### 1. Overall Project Health Score
* Gives your project a clear, visual **Health Score** out of 100 based on how well-structured, documented, secured, and tested your project is across all tools.
* Great for weekly team check-ins or quick executive reviews before approving a milestone.

### 2. Technical Debt & Quality Meter
* "Technical debt" simply means shortcuts or messy gaps that will slow your team down later if left unaddressed.
* The meter shows whether your architecture is clean and well-organized or needs a quick cleanup pass before adding more features.

### 3. Database, Document & API Coverage Numbers
See live counts across your whole project in one view:
* **Database Summary:** Total tables/collections, columns, primary keys, and connecting relationships.
* **API Summary:** Total API endpoints, breakdown by action type (*Read, Create, Update, Delete*), and **Security Coverage** (showing what percentage of your APIs are protected by login rules).
* **Document Summary:** Total requirement slices and word count across your specifications.

### 4. Sprint Velocity & Task Progress Charts
* Shows how many tasks are **To Do**, **In Progress**, **In Review**, and **Done**.
* Tracks your team's delivery rhythm across sprints so you know immediately whether your launch date is comfortably on track or needs attention.

### 5. Complete Component Inventory
* A tidy, bird's-eye checklist of all the building blocks inside your workspace so nothing gets lost as your project grows.

### 6. Ripple-Effect Warnings (Impact Reports)
This is one of TruQalis's smartest guardrails:
* Whenever someone edits or deletes a database table, column, API endpoint, or specification, TruQalis automatically checks what else in the project depends on it.
* It creates a clear **Impact Report** rated by risk level — **Low**, **Medium**, **High**, or **Critical** — and sends a notification alert!
* That purposeful pause helps your team think carefully and update related APIs or screens **before** anything breaks in code.

### 7. Smart Audit Recommendations
* Gives plain-English tips on how to strengthen your project — such as adding missing descriptions, locking down unprotected APIs, or adding quality checks for untested features.

---

## Step-by-Step: How to Use It
1. **Open your project** and click **Stats**.
2. **Check your Project Health Score** at the top to see overall readiness at a glance.
3. **Review Ripple-Effect / Impact Alerts** whenever database tables or API designs change during a sprint.
4. **Inspect API & Database Coverage** to make sure every table is properly linked and sensitive APIs have login rules turned on.
5. **Check Task & Sprint Progress** before weekly team standups or client milestone reviews.
6. **Follow Audit Recommendations** before launch day so your handover is rock-solid!

---

## Simple Everyday Example
Imagine mid-project, a developer renames the `price` field inside your **Products** database table to `unitPrice`:
* Without TruQalis, the **Checkout API** and **Invoice Screen** might silently break because they are still looking for `price`.
* With the **Stats & Impact Tool**, TruQalis flags a **High-Risk Ripple Alert** showing which APIs rely on `Products`, reminding the team to update them together in two minutes instead of debugging a broken checkout on launch day!
