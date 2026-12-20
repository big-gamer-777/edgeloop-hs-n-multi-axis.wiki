# What Changed — Feature Breakdown

This page walks through the five main areas changed in this fork (relative to `marshallmims/edgeloop` `main` @ `d3c5df3`) and why each change was made.

---

## 1. HereSphere / VLC Auto-Follow & LAN Timestamp Relay

**Why:** Switching videos in VR meant taking off the headset to manually pick matching funscripts, and running MultiFunPlayer alongside EdgeLoop wasn't possible when only one app owned the headset connection.

- **Auto-follow playing video scripts (`src/js/player/auto-follow.js`, `app/host.mjs`):**
  - The local host indexes a video/script library folder (`EDGELOOP_LIBRARY` or picked in-page, persisted in `app/app-state.json`).
  - When HereSphere or DeoVR *starts playing* another video, EdgeLoop automatically loads the matching primary (`.funscript`), secondary (`.v0.funscript`), and per-axis scripts (`.surge`, `.sway`, `.twist`, `.roll`, `.pitch`).
  - Mid-session swaps follow a fixed safety sequence: **pause → swap files → 1 s hold → 2 s ramp** from `0` to normal output.
  - Selecting or pausing a video alone does nothing; a video with no matching script rests the toys without stopping the session.
- **Read-only LAN timestamp relay (`app/timestamp-server.mjs`):**
  - Off by default and strictly read-only. When enabled, relays the upstream HereSphere/DeoVR playhead over the LAN (default port `23554`, sending only the filename in `path`) so MultiFunPlayer or another funscript player can sync its own scripts and devices.
- **Host reliability:**
  - Graceful `EADDRINUSE` handling when the local app is already running on the configured port.

---

## 2. Multi-Axis T-Code (SR6 / OSR2) 60 Hz Streaming & Per-Axis Controls

**Why:** Multi-axis SR6 funscripts have dense motion across `L0/L1/L2/R0/R1/R2`. Leg-by-leg timers work well for generator strokes, but dense multi-axis funscripts feel much smoother with packed FixedUpdate streaming and explicit per-axis range limits.

- **60 Hz MFP-style packed-frame streamer (`src/js/hardware/tcode-streamer.js`):**
  - Streams all dirty script-following axes packed onto a single T-Code line per tick, with smooth `rejoinMs` blending on start/seek/swap and speed capping (`scriptMaxSpeed` + per-axis `maxCap`).
- **Per-axis funscript routing & range limits (`src/js/hardware/tcode.js`):**
  - Independent **Follow script** toggle and dual-thumb `0–100%` range slider per axis (`L0`, `L1`, `L2`, `R0`, `R1`, `R2`).
  - First-connect limit confirmation gate: centred multi-axis script playback stays gated until the user confirms axis limits in the T-Code modal.
  - **MFP range-midpoint resting:** Centred axes (`L1/L2/R0/R1/R2`) rest at `Lerp(min, max, 0.5)` rather than a corner or fixed 50% when an asymmetric range is configured.
  - Missing axis files fall back cleanly to the axis's generator role (or rest at midpoint when OFF).
- **Interactive axis indicator pills & compact SR6 modal:**
  - Live `L0–R2` + `V0` script/generator indicator pills with quick toggle and a consolidated two-column HereSphere/VLC Player card.
- **Video-pause generator hold (`src/js/player/video-pause-gate.js`):**
  - Pausing or stopping playback in HereSphere/VLC (or a loaded local video) immediately holds generator channels at `0` while keeping the session running, ramping smoothly back over 2 s on resume.

---

## 3. Script-Mode Playstyles, Peak HR Modes & Endgames

**Why:** In Script mode, hitting peak HR previously meant either skipping to a full stop or pausing the video. Adding bounded peak micro-stroke modes and smoother endgame transitions makes Script mode feel cohesive with EdgeLoop's HR engine.

- **Live HereSphere/VLC Play Styles:**
  - **Follow Script:** Keeps script shape, ramps down with HR, rests at peak.
  - **Glans Protector (`base-crawl`):** Bounded `0–35%` low-speed micro-stroke on T-Code `L0` at peak HR.
  - **Head Play (`head-crawl`):** Bounded `75–100%` low-speed micro-stroke on T-Code `L0` at peak HR.
  - Smooth `easeToMs` / `easeFromMs` range easing into and out of triggered windows, while Intiface and The Handy stay safely at `0` during T-Code `edgeCrawl`.
- **SR6 Peak & Video-Swap Smoothing:**
  - Centred non-`L0` axes ease to their 50% range midpoint during peak crawl and stay parked there across video swaps.
  - Triggered Glans Protector / Head Play remains active across video/script swaps (governed by standard HR release hysteresis) without `easeToMs` bleed into full-range strokes, and holds `L0` **in place** across internal triggered swaps / HereSphere pauses instead of anchoring back to `0%` bottom.
  - In-session game rests (Oracle Purgatory / Edge Training recover) hold `L0` in place and rejoin smoothly.
- **Endgames, Positive Conclusions & Oracle UX:**
  - **Follow Script** unrestricted endgame (`script-full`) and configurable Oracle settings (`climaxBias`, `minEdges`, `allowSoftLanding`).
  - **Positive endgame conclusion ("Endgame / Finished"):** Once an allowed endgame fires (`endgameFired` or `orgasmMode`), the amber **Accidental / Came Early** button automatically switches to a positive green **Endgame / Finished** button (host-only). Clicking it logs a positive `Climax` outcome without penalizing your Climax HR or bio-learning profile, eases the toys down cleanly over the settle window (including in Script mode), disables repeat Finish clicks while settling (keeping `STOP` active), and records allowlisted finish/settle/Oracle state events in exported session telemetry.
  - Cleared stale `THE ORACLE: PURGATORY` state when timer endgame fires, and added periodic climax voice cues, a persistent `#climaxNotice` banner, and silent edge counting during unrestricted climax endgame.

---

## 4. Cockpit Layout & Voice UX

**Why:** On a desktop screen while running HereSphere/VLC, scrolling back and forth between transport controls, HR limits, gauges, and player/setup panels was awkward mid-session.

- **Desktop two-column sticky cockpit:**
  - Keeps transport controls, HR limits (with larger `±2 BPM` / `±5 min` steppers), Output Channel Gauges, and game notices pinned in a sticky left column alongside the Player / Session Setup column.
- **Idle action button guards:**
  - Disables Stop, Edged, Accidental/Came Early, and Overdrive/Force Orgasm while `IDLE`, with matching click-handler guards.
- **Voice picker & TTS reliability (`src/js/voice.js`):**
  - Sorts English voices first (local before online), keeps the Preview button in bounds, sets `utterance.lang`, and surfaces `synthesis-failed` warnings in Session Setup.

---

## 5. Hardware Safety & Web Serial Reliability

**Why:** Live sessions surfaced an edge case where clicking a synchronous browser `confirm()` dialog (like *Accidental Came Early*) could overflow Chromium's default 255-byte Web Serial receive buffer and falsely disconnect a healthy T-Code device.

- **Recoverable Web Serial read errors (`src/js/hardware/tcode.js`):**
  - Opens Web Serial with `bufferSize: 4096`.
  - Recovers cleanly from W3C Web Serial's non-fatal read errors (`BufferOverrunError`, `FramingError`, `ParityError`, `BreakError`) by releasing the errored reader lock, clearing partial buffer state, and acquiring a fresh `port.readable` reader (capped at 5 consecutive recoveries). Real disconnects, `NetworkError`, closed streams, and write failures still fail safe immediately.
- **Safety-pause settle guard (`src/js/app.js`):**
  - Prevents `beginSettle()` from flipping a safety-paused session back to `RUNNING`; if the settle ends the session, it stops cleanly right away.
