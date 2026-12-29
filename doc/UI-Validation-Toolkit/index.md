---
title: Experience Insight Platform
description: Automated UI checks across 100+ products and 1,000+ pages
category: Developer Tools
order: 4
createDate: 2025-07-18
updateDate: 2025-07-18
---

# About

> An internal platform that continuously evaluates usability and experience consistency across 100+ products and 1,000+ pages of our private-cloud management suite. It provides designers and developers with automated performance checks, network/API verification, design-spec compliance audits, and front-end component coverage reports—plus consolidated dashboards and exportable analyses.

![Experience overview dashboard](./about.png)

# Why

> Manual walkthroughs were time-consuming and error-prone, tying up engineers and designers and still missing regressions. We needed a repeatable, accurate, low-touch way to audit large UI surfaces on a regular cadence.

# Architecture

![Architecture diagram](./architecture.png)

# Design details

> **Automation engine (Node.js + Puppeteer).** For each inspection item, the backend runs targeted scripts that set environment variables, mock or seed data as needed, and simulate user interactions (click, move, input) to exercise real screens and API flows.
>
> **Distributed scheduler (MetaQ message queue).** With only 4 VMs, a queue-driven scheduler maximizes utilization and load-balances jobs. Result: ~150% faster end-to-end runs: a batch of 1,000+ pages went from 20 hours to 8.

![Scheduler design](./design.png)

> **Resource efficiency and balancing.**
>
> Per node: max CPU ↓ ~10%, min CPU ↑ ~50%; memory max/min both improved slightly (within ±5%).
>
> Cluster: CPU utilization ↑ ~20%, with near-uniform CPU/memory across nodes—effectively filling valleys and shaving peaks.
>
> **Operations and observability.** Master–subtask job model with real-time status, progress, and logs. Supports scheduled runs and per-task rule configuration.
>
> **Notifications and self-service.** Integrated DingTalk Open API for subscription-based alerts on state changes, enabling non-engineers to launch and monitor audits via a “white-screen” (no-code) UI.

![About1](./about1.png)

![About2](./about2.png)

![About3](./about3.png)

![About4](./about4.png)

![About5](./about5.png)

# Release

> This is an internal system that only employees can reach on the company network, so there is no public link. To respect the security policy, the pictures here are mockups redrawn from the real UI, not direct screenshots.

