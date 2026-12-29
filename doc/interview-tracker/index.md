---
title: Interview Tracker
description: A web app that tracks job applications and interview progress
category: Web Apps
order: 2
createDate: 2025-09-22
updateDate: 2025-09-22
---

# About

A focused web app that helps job‑seekers **track applications, visualize progress, and stay organized**. Built with **Next.js (App Router)**, **Tailwind**, **Firebase Auth**, and **Firestore**; charts rendered with **Recharts**.

# Why I built it

Job searches create scattered spreadsheets, sticky notes, and endless tabs. I designed Interview Tracker to consolidate everything into one clean interface: **add roles fast, update statuses in one click, and see trends instantly**. The goal was to make progress feel visible, actionable, and calm.

![Analytics dashboard](./about.png)
![Application list](./about2.png)
![Adding a job](./about3.png)

# Core functionality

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

* **Auth & data**

  * Google sign‑in; each user's `applications` and `events` are Firestore subcollections under `users/{uid}`.
  * Real‑time listeners keep the table and charts in sync; offline cache via IndexedDB.

# Data and architecture

* **Next.js App Router** with client components for the interactive surfaces.
* **Firebase Auth** (Google) and **Firestore**.
* Event‑sourced status history in `users/{uid}/events` powers the **per‑app timeline chart**.
* **Recharts** is used with restraint: defaults, gridlines and tooltips, with no heavy theming, to keep the UI calm.


# System flow

![System flow diagram](./architecture.png)

# Trust and auth boundaries

![Auth boundaries diagram](./auth.png)

# Release

[Open Interview Tracker](https://interview-king.taobowen.com/)
