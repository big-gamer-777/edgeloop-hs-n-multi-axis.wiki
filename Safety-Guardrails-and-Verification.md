# Safety Guardrails & Verification

Because EdgeLoop drives physical hardware, every change in this fork treated **hardware safety** as the top priority.

---

## Hardware Safety Invariants Preserved

1. **Immediate single-line stop on `STOP`, manual Pause, and Disconnect:**
   - `stopTCode()` rests every axis on one atomic serial line (`L0` at bottom of envelope, centred axes `L1/L2/R0/R1/R2` at their range midpoint, `V0`/scalar axes at `0`).
   - `holdL0: true` is used *only* for internal auto-follow video swaps while Glans Protector / Head Play is already triggered — manual `STOP`, manual `Pause`, disconnect, and safety pauses always use default `holdL0: false` (full rest to bottom).
2. **File-change lock during active sessions:**
   - `canChangeFiles` remains locked for manual script picks while a session is running.
   - Only internal auto-follow transitions swap scripts mid-session, using the fixed **pause → swap → 1 s hold → 2 s ramp** sequence.
3. **Safe defaults unchanged:**
   - T-Code axis roles default to `L0` Primary, `V0` Secondary, all other axes OFF.
   - Centred multi-axis script playback stays gated on first connect until the user explicitly confirms axis limits.
   - LAN timestamp relay defaults to **OFF** and is strictly **read-only**.
4. **Fail-safe serial & safety-pause handling:**
   - Only W3C Web Serial's non-fatal receive errors (`BufferOverrunError`, `FramingError`, `ParityError`, `BreakError`) trigger reader recovery (capped at 5 consecutive recoveries). Real disconnects, `NetworkError`, closed streams, and write failures still tear down the port and pause the session immediately.
   - `beginSettle()` never un-pauses a safety-paused session back to `RUNNING`.

---

## Live Hardware Testing Setup

Live bench and session testing was performed using:

- **Primary stroker:** **SR6** connected directly via desktop Edge/Chrome Web Serial (T-Code v0.3, multi-axis `L0/L1/L2/R0/R1/R2`)
- **Secondary channel:** Additional **Intiface vibrator** driven through Intiface Central
- **VR player:** **Meta Quest 2** running **HereSphere** over LAN, connected to EdgeLoop's local app host (`app/host.mjs`)

Real session testing on this rig directly caught and drove fixes for:
- Oracle Purgatory persisting when timer endgame fired, and repeat Finish clicks resetting the settle countdown
- `L0` dropping back to `0%` bottom during an auto-follow video swap while Glans Protector was active
- Web Serial `BufferOverrunError` firing a false `"2 assigned axes unreachable"` alert when `window.confirm()` blocked the main thread on *Accidental Came Early*
- Voice picker layout overflow and Edge TTS `synthesis-failed` feedback

---

## Automated Verification

Every module added or modified in this fork includes unit and/or host integration tests run under Node 22:

- **CI syntax check:** `node --check` passes across every tracked JS module (`src/js/**/*.js`, `src/js/*.js`, `sw.js`).
- **Automated test suite (`npm test`):** Covers `tcode.js`, `tcode-streamer.js`, `tcode-protocol.js`, `auto-follow.js`, `video-pause-gate.js`, `script-governor.js`, `script-feed.js`, `player.js`, `player-rules.js`, `sync-protocol.js`, `session-rules.js`, `session-telemetry.js`, `engine.js`, `voice.js`, `app/host.mjs`, `app/timestamp-server.mjs`, plus `docs.test.js` and `version.test.js`.
- **Note on Windows test runs:** One untouched upstream test in `vacuglide.test.js` occasionally hits a Windows 15.6 ms timer-resolution flake under heavy parallel load; `vacuglide.js` and `vacuglide.test.js` are completely unmodified relative to `upstream/main`.
