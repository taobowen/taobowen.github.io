---
title: AnglerPilot
description: An iPhone app that plans your fishing day and guides you on the water
category: AI & Mobile Apps
order: 1
createDate: 2026-09-09
updateDate: 2026-12-29
---

# About

> **AnglerPilot** (formerly Onwater Guide) is an iPhone app for boat, shore and ice fishing. You pick a lake, a species and the hours you have. It builds an ordered route from the lake's depth and structure, the weather and the light. Once you start fishing, an AI agent can suggest when to stay, move, or change your lure, depth or retrieve.
>
> I designed and built it on my own: the iOS app, the backend, the lake data pipeline, the route optimizer, the agent and the cloud infrastructure.

![Four AnglerPilot screens: a trip plan, live advice, an ice plan and trip results](./about.png)

# Why

> Reading a depth chart is slow. Combining it with the weather, the launch, the boat's range and the time you have is slower. Most fishing apps stop at a pin on a map.
>
> The hard part is the **system**: turning government map data into places worth fishing, finding a good route within seconds, and keeping a session going when the lake has no signal.

# System architecture

> The language model decides **what to look for**: structure types, depths and techniques. It **never returns coordinates**. Deterministic code finds the places, checks the limits and builds the route.

## The AI agent

> The agent is quiet most of the time. An arrival, a run of bites, 20 quiet minutes, a change in the weather or a review that is due wakes it up. Events are queued, and new ones merge into the run that is already waiting.
>
> - **Safety comes first.** Fixed rules for storms, strong wind, remaining range and the time to get back run before the model does. When they block, the model is not called and the advice is to head back.
> - **It weighs staying against moving.** The model can call six read-only tools, for example to look up nearby stops, the structure of a stop or another route.
> - **Every answer is checked twice.** A validator checks the stop, range, time, weather and more. Then the advice is compared with the situation right now, so outdated advice is dropped.
> - **Every run is bounded.** Model turns, tool calls and total time all have limits. If a run fails, the earlier advice stays for as long as it still applies.
> - **You decide.** A suggested move happens only when you accept it.

![State machine of the AI agent: waiting, queued, safety check, thinking with tools, checks, and the advice shown, with its loops and failure paths](./agent-state-machine.png)

## Backend services

> One Spring Boot API on AWS serves the iPhone app. Its modules share a PostgreSQL database. Slow lake processing goes through a queue to separate workers, which start when jobs arrive and scale back to zero. Photos go straight from the phone to S3.

![Backend architecture: the iPhone app, the API and its modules, the database, S3, the job queue and workers, and outside services](./backend-architecture.png)

# Tech stack

> **App:** React Native, Expo, TypeScript, Mapbox, SQLite
>
> **Backend:** Java 21, Spring Boot, PostgreSQL with PostGIS, Flyway
>
> **AI:** OpenAI structured outputs and tool calling, Langfuse tracing and evaluation
>
> **Cloud:** AWS CDK, ECS Fargate, RDS, S3, SQS, Cognito

# Engineering highlights

## From open map data to fishing structure

> Workers import Ontario's open GIS data into **PostGIS** and keep the raw files in S3. Contour-topology algorithms then find humps, basins, drop-offs, flats, points and island edges.
>
> Each type of structure is processed on its own, so one failed step does not erase good results from the others.
>
> A lake goes live only after it passes the checks. Publishing switches to the new version in one step, so a plan never sees a half-finished lake.

![Data pipeline diagram: import, quality gate, one branch for each structure type, snapshot and publish, with retry and failure paths](./data-pipeline.png)

## Precomputed lakes: fixing a 265-second plan

> An early version rebuilt the fishing targets and water paths on every request. On Rice Lake, one plan took **about 265 seconds, 257 of them in route search**.
>
> I moved that work out of the request. Each lake now has an immutable **spatial snapshot** with its targets, zones and a navigation grid. A plan loads the snapshot, and the route search has a budget of **10 seconds**.

## Route optimization

> Boat routes use **adaptive large neighbourhood search (ALNS)**. It chooses the stops, their order and the time at each one, within the limits of the trip window and the boat's range. Every delivered boat route is checked against real water paths.
>
> **Beam search** stays as an independent planner and takes over if ALNS fails. With the same inputs on 17 lakes, ALNS found a higher-value route than beam search on 16 and tied on one.

## Testing an agent without going fishing

> A simulator plays whole fishing days through the public API, with GPS, weather, bites and catches. I use it to compare agent versions and measure their cost. The live version can be changed or rolled back without a new deployment.

## CI/CD

> Every release starts from one approved commit. For the backend, GitHub Actions runs the full test suite, builds one Docker image and deploys it to staging with AWS CDK. Production gets **the same image**, not a new build. A failed rollout goes back to the previous version.

![CI/CD diagram: one approved commit, separate backend and app paths, approvals, rollback and failure paths](./ci-cd.png)

# Measured improvements

> These are test and staging measurements from December 2026, not figures from live users. Each one says where it was measured.

## Better routes

> - **Boat trips: 88 → 20 unused minutes** on average, after replacing beam search with ALNS. *17 lakes on staging, same inputs for both planners.*
> - **Ice trips: 1 → 6 stops** in an 8-hour walk on Rice Lake, after moving ice fishing to the shared optimizer. *Local test, same candidate spots and limits.*

## Faster server and data pipeline

> - **Lake list: 3.0–3.6 s → 0.06–0.20 s**, by no longer loading every shoreline. Compression also cut the download from **1.14 MB to 0.10 MB**. *Local test with 3,157 made-up lakes.*
> - **Ice route step: 10.4 s → 1.6 s** for the first plan after a restart, by indexing the lake outline once. *Local test with the real Lake Simcoe outline and half a CPU, like staging.*
> - **Grouping fishing spots into zones: 22.6 s → 1.8 s** on Golden Lake, with identical zones. *Local test with real lake data.* Poohbah Lake, with 55,369 spots, had not finished after 50 minutes on staging. The new code took 34 seconds on my test machine.

## An agent that suggests moves sooner

> - **Suggested moves: 4 → 12** over the same four simulated fishing days. The old version almost always said "stay".
> - **Longest quiet spell before a move: 56 → 32 minutes** on the two boat days. On the shore and ice days, the old version never suggested moving.
>
> *One simulated run of each day per version, with the real model. Real trips have not confirmed this yet.*

## Scale and tests

> - **3,158 Ontario lakes** were ready on staging after the December import. The checks held back 102 of the 3,252 lakes processed, mostly for poor source data. The live app offers fewer lakes for now.
> - **2,262 automated backend tests** ran on the 28 December staging release, with no failures and 13 skipped.

# Tradeoffs

> **Simple infrastructure.** Tasks run on Fargate without a NAT gateway, and the database runs in a single zone. This keeps the fixed cost low, at the price of a less hardened setup.
>
> **Not certified marine navigation.** Routes depend on the available map data. Ice plans are not an ice-safety assessment.

# Release

> Version 1.2 is on the App Store. Version 2.0, with ice fishing, the new route planner and an optional Premium subscription, has been submitted to Apple for review. The pictures above are from 2.0.

[App Store](https://apps.apple.com/app/anglerpilot-ai-fishing-guide/id6810367672) · [Website](https://anglerpilot.taobowen.com/)
