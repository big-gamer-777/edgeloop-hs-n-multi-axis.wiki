# EdgeLoop Fork — HereSphere / VLC & Multi-Axis SR6

Welcome! This repository (`big-gamer-777/edgeloop-hs-n-multi-axis`) is a personal fork of [marshallmims/edgeloop](https://github.com/marshallmims/edgeloop) built on top of upstream `main` (`d3c5df3`).

This wiki documents **what changed in this fork, why each feature was built, how it was developed and tested, and how it compares to upstream** — both as a guide for anyone trying this branch and as context for discussing potential upstream integration with the maintainer.

## Why This Fork Exists

The primary goal of this fork was to make EdgeLoop feel seamless for **HereSphere / VLC video playback paired with a multi-axis T-Code stroker (SR6) and a secondary Intiface vibrator** — including automatic per-video script switching, 60 Hz multi-axis streaming, smooth peak-HR micro-stroke modes, and a desktop layout that keeps live controls visible without scrolling.

## At a Glance

- **Base commit:** `marshallmims/edgeloop` `main` (`d3c5df3`)
- **Clean branch:** `heresphere-multi-axis-sr6` (zero runtime `node_modules` dependencies, zero build step — preserving EdgeLoop's architecture)
- **Primary test rig:** SR6 (Web Serial T-Code v0.3) + Intiface vibrator (secondary channel) + Meta Quest 2 running HereSphere

## Wiki Pages

1. **[What Changed — Feature Breakdown](What-Changed-Feature-Breakdown)** — Detailed walkthrough of every feature group and its design rationale.
2. **[How This Fork Was Built](How-This-Fork-Was-Built)** — Transparent overview of the AI-assisted workflow, backlog/ADR process, and protocol references used.
3. **[Workflow Templates & Task Log Examples](Workflow-Templates-and-Task-Log-Examples)** — Concrete backlog and task-log templates plus two real archived task logs from this fork.
4. **[Safety Guardrails & Verification](Safety-Guardrails-and-Verification)** — Hardware safety invariants, automated testing, and live testing setup (SR6 + Intiface vibrator + Quest 2 / HereSphere).
5. **[Upstream Alignment & Integration Notes](Upstream-Alignment-and-Integration-Notes)** — Honest comparison against `upstream/main` and `upstream/dev`, conflict audit, and ideas for cherry-picking or splitting features.
6. **[Running This Fork](Running-This-Fork)** — Quick local setup for trying out the branch (`npm run app`, `EDGELOOP_LIBRARY`, HereSphere/MFP relay, and running tests).
