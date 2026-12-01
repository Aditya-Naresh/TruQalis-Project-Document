# REST API Builder Tool — Simple Guide

## What Is an API, and What Is This Tool?
Think of an **API** like a **restaurant waiter**:
* The **screen** a user taps on their phone or computer is the customer at the table.
* The **database** where information is saved is the kitchen.
* The **API** is the waiter carrying requests to the kitchen ("place this new order" or "show my past receipts") and bringing the right answer back.

The **REST API Builder** in TruQalis is a simple, visual workspace where your team plans, organizes, documents, and tests every single "waiter request" your software needs — without messy spreadsheets or guesswork.

---

## Why Does Your Team Need It?
In many projects, the people building the user screens and the people building the back-end kitchen do not agree on how messages should be sent:
* Screen builders expect a customer's name to be called `fullName`, while back-end builders call it `user_name` — causing the app to crash.
* Teams pay extra monthly fees for separate API design and testing apps that do not talk to their database plan.
* AI coding tools make up fake request links when they do not have an approved API list to follow.

The REST API Builder keeps everyone — screen developers, back-end developers, testers, and AI assistants — working from one clear, agreed rulebook.

---

## Key Features Explained Simply

### 1. Neat Folders & Tags (Project Explorer)
* Group all your app's actions into tidy folders or categories — like **Sign-In**, **User Profile**, **Shopping Cart**, and **Payments**.
* Quickly add new actions or remove outdated ones with clean, easy-to-see controls.

### 2. Visual Action Designer (No Guesswork)
For every action your app performs, you fill in clear, organized tabs:
* **Action Type:** Choose whether the action **Reads** information (`GET`), **Creates** something new (`POST`), **Updates** existing info (`PUT` / `PATCH`), or **Deletes** something (`DELETE`).
* **Inputs & Filters:** Define search filters or page numbers (for example, "show page 2 of orders").
* **Login & Security Rules:** Mark whether a request is open to everyone or requires a logged-in user key.
* **Data Sent & Data Returned:** Define exactly what information goes in and what comes back when everything succeeds — or what friendly error message shows when something goes wrong.

### 3. Direct Link to Your Database Plan
* Instead of re-typing field names by hand (and risking typos), you can **pick fields directly from your Database Schema Tool**.
* If your `Customers` table already has `email` and `phoneNumber`, you select them in seconds so your database and API stay perfectly matched.

### 4. Two Built-In Testing Modes
You can test how your requests behave right inside TruQalis without installing extra software:
* **Offline Practice Simulator (Mock Mode):** Even before a single line of real back-end code is written, TruQalis can pretend to be the server and return realistic sample answers! Screen designers can test their ideas on day one.
* **Live Server Tester:** Once your real server is running, test live requests, save different server addresses (like a **Test Server** and a **Live Production Server**), and review your request history.

### 5. Easy Import & Export (Works with Industry Standards)
* **Import:** Already have API collections from **Postman** or standard **OpenAPI / Swagger** files? Import them in one click and continue working visually in TruQalis.
* **Export:** Download your finished API plan anytime as an **OpenAPI** file (JSON or YAML) or a **Postman Collection** to share with external partners or clients.

---

## How It Connects to Other TruQalis Tools
* **Database Schema Tool:** Pulls table fields directly into your request and response bodies.
* **Community Blueprints:** Clone ready-made API plans for popular services (like Stripe payments, Shopify stores, WhatsApp messaging, or login flows) from the **Blueprint Explore** library.
* **Stats & Project Health Tool:** Checks whether your APIs have proper login security rules and warns you if changing an API affects other parts of your project.
* **AI Connection (MCP):** Lets your coding AI read every exact request rule so it writes matching front-end and back-end code on the first try.

---

## Step-by-Step: How to Use It
1. **Open your project** and click **REST API Builder** (or import an existing API file / Community Blueprint).
2. **Create a folder or tag** for a feature area, such as `Orders`.
3. **Add an action** — for example, **Create New Order** or **Get Order Status**.
4. **Pick the inputs** — choose which fields the user needs to send, linking directly from your Database Schema where helpful.
5. **Define the answers** — write what a successful reply looks like and what error reply appears if an item is out of stock.
6. **Set login rules** — mark whether the user must be signed in to use this action.
7. **Test it** — run a quick check in the Offline Simulator or Live Tester, and let your AI coding tool read the finished spec via MCP.

---

## Simple Everyday Example
Suppose you are building an **Appointment Booking App**:
* You create an action called **Book Appointment**.
* **Input needed:** Doctor ID, Patient Name, Date, and Time Slot (picked right from your `Appointments` database table).
* **Success reply:** Confirmation number and calendar summary.
* **Error reply:** "Sorry, that time slot was just taken — please pick another time."
* Now your mobile app builder, web builder, tester, and AI assistant all follow the exact same rule!
