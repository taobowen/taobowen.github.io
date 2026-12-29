---
title: Interview Tracker
description: A job application tracker, now a skill for my personal AI agent
category: AI Agents
order: 2
createDate: 2025-09-22
updateDate: 2026-12-29
---

# About

Interview Tracker is now an **agent skill**. My personal AI agent, such as Grok, uses it when it helps me apply for positions.

It started as a focused web app, described below, that helps job‑seekers **track applications, visualize progress, and stay organized**. The frontend is built with **Next.js (App Router)**, **Tailwind** and **Recharts**. The first version stored its data in Firebase. The backend now runs on **AWS**, with **API Gateway**, **Lambda**, **SQS** and **Cognito**, and a **PostgreSQL** database.

# Why I built it

Job searches create scattered spreadsheets, sticky notes, and endless tabs. I designed Interview Tracker to consolidate everything into one clean interface: **add roles fast, update statuses in one click, and see trends instantly**. The goal was to make progress feel visible, actionable, and calm.

![Analytics dashboard](./about.png)
![Application list](./about2.png)
![Adding a job](./about3.png)

# The web app

* **Application management**

  * Add, edit, and delete roles with **title, company, location, link, notes**, and optional **rejection reason**.
  * Inline **status updates** (Saved → Applied → OA → Screen → Tech → Onsite → Offer → Accepted/Rejected) with automatic **timestamping** and event logging.
  * **Sort** the table by **Create date**, **Update date**, or **Status**; **search** across title, company, location and notes; **filter** by status.
  * Per‑application **Details drawer** with a **timeline chart** showing the full history of status changes and their dates.

* **Analytics dashboard**

  * Applications count across **Daily (last 30)**, **Weekly (last 12)**, and **Monthly (last 12)**.
  * **Global status‑update timeline** (how often statuses change over time).
  * **Rejection reasons pie chart** to spot recurring bottlenecks.
  * Simple funnel and weekly trend views for quick health checks.

* **CSV import**

  * Upload a CSV (required headers: `title, company, status`; optional: `location, jobUrl, createdAt, notes, rejectionReason, priority, jobType, remote, tags`).
  * Validates columns, previews row count, then bulk‑creates records.

* **Gmail scan**

  * Reads job emails through the Gmail API and matches them with an AI classifier or fixed rules.

# Data and architecture

* **Next.js App Router** with client components for the interactive surfaces, and an API proxy in front of the backend.
* **API Gateway** and a **Lambda** function serve the backend API. **Cognito** tokens identify the user.
* Two more **Lambda** functions scan Gmail and send notifications. They take their work from **SQS** queues and sign their calls to the backend with HMAC.
* **PostgreSQL** stores the data. Every status change is kept as an event, which powers the **per‑app timeline chart**.
* **Recharts** is used with restraint: defaults, gridlines and tooltips, with no heavy theming, to keep the UI calm.

# System flow

![System flow diagram: browser, Next.js, API Gateway, Lambda, SQS and PostgreSQL](./architecture.png)

# Trust and auth boundaries

![Auth boundaries diagram: Cognito for users, HMAC for internal workers](./auth.png)
