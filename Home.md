# EdgeLoop Fork — Local-Only HereSphere / VLC & Multi-Axis SR6 Edition

Welcome! This repository (`big-gamer-777/edgeloop-hs-n-multi-axis`) is a **local-only** personal fork of [marshallmims/edgeloop](https://github.com/marshallmims/edgeloop) built on top of upstream `main` (`d3c5df3`).

This wiki documents **what changed in this fork, why it runs as a local application, how it was developed and tested, and how it compares to upstream** — both as a guide for anyone running this branch locally and as context for discussing potential upstream integration with the maintainer.

## Why This Fork Is Local-Only

The primary goal of this fork is seamless **HereSphere / VLC video playback paired with a multi-axis T-Code stroker (SR6) and an additional Intiface vibrator** — including automatic per-video script switching, 60 Hz multi-axis streaming, smooth peak-HR micro-stroke modes, a read-only LAN timestamp relay for MultiFunPlayer, and a desktop sticky cockpit.

Because web browsers cannot open raw TCP sockets to HereSphere/DeoVR (`23554`), bind a listening TCP server for a LAN timestamp relay, or automatically scan a local video/funscript library on disk, **this fork is intended to be run locally via Node.js (`npm run app` on `http://127.0.0.1:8787/`) rather than as a hosted website**.

## At a Glance

- **Runtime model:** Local-only desktop app (`npm run app`, Node 22+, Chrome/Edge desktop — zero runtime `node_modules` dependencies, zero build step)
- **Base commit:** `marshallmims/edgeloop` `main` (`d3c5df3`)
- **Primary branch:** `main` / `heresphere-multi-axis-sr6`
- **Primary test rig:** SR6 (Web Serial T-Code v0.3) + Intiface vibrator (secondary channel) + Meta Quest 2 running HereSphere

## Wiki Pages

1. **[What Changed — Feature Breakdown](What-Changed-Feature-Breakdown)** — Detailed walkthrough of every feature group and its design rationale.
2. **[How This Fork Was Built](How-This-Fork-Was-Built)** — Transparent overview of the AI-assisted workflow, backlog/ADR process, and protocol references used.
3. **[Workflow Templates & Task Log Examples](Workflow-Templates-and-Task-Log-Examples)** — Concrete backlog and task-log templates plus two real archived task logs from this fork.
4. **[Completed Task Archive](Completed-Task-Archive)** — Chronological index of all 26 completed tasks in this fork.
5. **[Safety Guardrails & Verification](Safety-Guardrails-and-Verification)** — Hardware safety invariants, automated testing, and live testing setup (SR6 + Intiface vibrator + Quest 2 / HereSphere).
6. **[Upstream Alignment & Integration Notes](Upstream-Alignment-and-Integration-Notes)** — Honest comparison against `upstream/main` and `upstream/dev`, conflict audit, and ideas for cherry-picking or splitting features.
7. **[Running This Fork](Running-This-Fork)** — Quick local setup for trying out the branch (`npm run app`, `EDGELOOP_LIBRARY`, HereSphere/MFP relay, and running tests).
