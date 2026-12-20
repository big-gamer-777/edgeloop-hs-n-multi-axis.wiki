# Upstream Alignment & Integration Notes

This page is intended as a quick, honest reference for discussing this fork with `marshallmims` (the upstream maintainer of [marshallmims/edgeloop](https://github.com/marshallmims/edgeloop)).

---

## Current Baseline & Divergence

- **Runtime scope:** This fork is built and tested as a **local-only desktop app** (`npm run app` on `127.0.0.1:8787`), since HereSphere/DeoVR TCP sync, auto-follow library scanning, and the LAN timestamp relay require a local Node host. However, the multi-axis SR6 / T-Code modules (`tcode-streamer.js`, per-axis limits, peak crawl modes, Web Serial `BufferOverrunError` recovery) are 100% browser-native and could also be separated for hosted `edgeloop.app` if desired.
- **Fork base:** `upstream/main` (`d3c5df3`)
- **Upstream `main`:** `0` commits behind (clean fast-forward base, zero merge conflicts)
- **Upstream `dev` (`deed25f`):** Upstream `dev` has moved significantly ahead of `main`, notably introducing:
  - Top-level **Solo / Video Player / Share Control** page modes (`index.html`, `app.js`)
  - Share Control controller/controllee split & per-toy manual boxes
  - AI agent companion live session socket (`session-telemetry.js`, `app.js`)
  - Soft-landing and Edge Training ending updates (`engine.js`, `app.js`)

---

## Dry-Run Conflict Audit vs. `upstream/dev`

Running a non-destructive `git merge-tree` between `heresphere-multi-axis-sr6` and `upstream/dev` shows a very clean split:

- **36 of 44 changed files merge with ZERO conflicts** — upstream `dev` has not touched:
  - `app/host.mjs`, `app/timestamp-server.mjs`
  - `src/js/hardware/tcode-streamer.js`, `src/js/hardware/tcode-protocol.js`
  - `src/js/player/auto-follow.js`, `video-pause-gate.js`, `player.js`, `script-feed.js`, `script-governor.js`, `sync-protocol.js`
  - `src/js/voice.js`, `src/js/session-rules.js`
- **8 overlapping files with merge conflicts:**
  - **Small/localized:** `src/js/hardware/tcode.js`, `src/js/engine.js`, `src/js/session-telemetry.js`, `src/js/player/player.test.js`, `README.md`, `CHANGELOG.md`
  - **Substantial (layout/page-mode divergence):** `index.html` and `src/js/app.js` (our desktop two-column sticky cockpit vs. `upstream/dev`'s top-level Solo / Video Player / Share Control page modes)

---

## Possible Paths for Upstream Integration

If any part of this fork is useful upstream, it naturally decomposes into clean, reviewable slices:

1. **Small, zero-UI-conflict bugfixes & reliability wins:**
   - Web Serial `bufferSize: 4096` + recoverable `BufferOverrunError` handling (`tcode.js`)
   - `beginSettle()` safety-pause guard (`app.js`)
   - Oracle Purgatory endgame fix, Script settle easing, and Finish-button settle guard
   - Edge TTS `utterance.lang`, `synthesis-failed` warning, and English-first voice sort
2. **Standalone HereSphere / LAN Relay backend:**
   - Auto-follow script switching (`auto-follow.js`, `app/host.mjs`)
   - Read-only LAN timestamp relay (`app/timestamp-server.mjs`)
   - Video-pause generator hold (`video-pause-gate.js`)
3. **Multi-axis SR6 60 Hz streaming & peak modes:**
   - `tcode-streamer.js`, per-axis range limits & midpoint resting, Glans Protector / Head Play with swap persistence
4. **UI layout changes (optional / separate discussion):**
   - Desktop sticky two-column cockpit & HR steppers — easiest to evaluate separately against `upstream/dev`'s new page-mode layout.
