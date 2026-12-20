# Workflow Templates & Task Log Examples

This page shows the exact templates used during development of this fork — kept outside the app repo so planning notes never clutter EdgeLoop's git tree — followed by two real, sanitized task logs from this fork. For the full chronological list of all 26 completed tasks, see **[Completed Task Archive](Completed-Task-Archive)**.

---

## 1. Backlog Item Template

Every new feature or bugfix starts as a numbered stub (`NN-<slug>.md`) with open questions resolved *before* any branch is cut or code is edited:

````markdown
# Backlog: [Short Title]

- **ID:** NN
- **Track:** HereSphere / VLC (Primary) | Standalone / Tease (Secondary)
- **Status:** Stub | Design | Ready | Blocked | Pending Verification
- **Area:** HR Engine | Playback / Sync | Hardware / Axes | UI / UX
- **Depends On:** None | [Link to task](./NN-other.md)
- **Logged:** YYYY-MM-DD

## Goal

[One short paragraph describing the user-facing problem or capability.]

## Context & Verified Facts

- [Verified code paths, line numbers, or interactions with existing features.]

## Decisions Confirmed

- [Any approved scope/behavior decisions, or "None yet — open for design."]

## Open Questions

- [ ] [Unresolved design points to clarify before promoting to active.]

## Draft Acceptance Criteria

- [ ] [Observable behavior or test/hardware verification condition.]
````

---

## 2. Active Task Log Template

Once approved, a backlog item is promoted into a single live task log that tracks architectural decisions (`ADR-NN`), verified code facts (`F-NN`), command/test evidence (`E-NN`), and quarantined assumptions across sessions:

````markdown
# Task Log: [Task / Feature / Bug Title]
- **Status:** In Progress | Blocked | Complete
- **Branch / Commit:** `branch-name` (`short-sha`)
- **Last Updated:** YYYY-MM-DD HH:MM

## 1. Objective & Acceptance Criteria
- [ ] Primary goal or bug fix requirement
- [ ] Verification condition (e.g., passing unit/integration tests, clean lint)

## 2. Architectural Decisions & Constraints (ADRs)
- **ADR-01:** [Decision made, e.g., library choice, pattern, API contract] — *Rationale:* [Why]

## 3. Verified Technical Facts
- **F-01:** [Confirmed behavior, schema, or root cause] *(Ref: E-01)*

## 4. Evidence & Terminal Citations
- **E-01:** `path/to/file.ext:10-25` or `command executed`
  > Exact output, error trace, or test summary snippet

## 5. Unverified Claims & Assumptions (Quarantine)
- [ ] [AI hypothesis, untested edge case, or unverified assumption to validate]

## 6. Work Executed & File Diffs
- `path/to/modified_file.ext` — Summary of changes made and why

## 7. Open Questions & Next Steps
- **Open Question:** [Unresolved ambiguity or blocker]
- **Next Step:** [Exact next file edit or terminal command to run]
````

---

## 3. Real Task Log Example A — Bugfix (Web Serial `BufferOverrunError` & Settle Safety Guard)

This is a real archived task log showing how a live-session bug report ("selecting Accidental Came Early showed 2 T-Code axes unreachable while the device stayed connected") was traced, fixed, and verified:

> ### Task Log: Investigate "2 T-Code Axes Unreachable" Alert on Accidental Came Early
> - **Status:** Complete — Merged into `dev`
> - **Branch:** `fix/34-came-early-tcode-axes-unreachable`
>
> #### 1. Objective & Acceptance Criteria
> - [x] Identify root cause of why selecting **Accidental Came Early** displayed `"TCode Serial device lost: 2 assigned axes unreachable. Motors paused for safety."` while the device stayed connected and the session stayed active.
> - [x] Implement a safe fix that eliminates false-positive unreachable-axis alerts without weakening real hardware-safety disconnect/write-failure alerts.
> - [x] Add unit tests reproducing the bug and verifying the fix.
> - [x] Targeted unit tests + `docs.test.js` + `version.test.js` pass with 0 failures.
>
> #### 2. Architectural Decisions & Constraints (ADRs)
> - **ADR-01:** Open Web Serial with `bufferSize: 4096` (up from Chromium's 255-byte default) and recover from W3C Web Serial's non-fatal read errors (`BufferOverrunError`, `FramingError`, `ParityError`, `BreakError`) in `runReadLoop()` by releasing the errored reader lock, clearing partial `s.buffer`, and acquiring a fresh reader from `s.port.readable` (capped at 5 consecutive recoveries without a successful read). Fatal errors (`NetworkError`, generic read failures, `port.readable === null`, closed stream, write failures, unplug) still fail safe via `markLost()`.
> - **ADR-02:** Guard `beginSettle()` in `app.js` so it never flips a safety-paused session (`state.sessionStatus === 'PAUSED'` with a safety `pauseReason` other than `button`/`remote`/`edged`) back to `RUNNING`; if `endsSession` is true, stop cleanly immediately via `stopSession()`.
>
> #### 3. Verified Technical Facts
> - **F-01:** The exact alert `"TCode Serial device lost: 2 assigned axes unreachable. Motors paused for safety."` comes from `app.js:6073-6076` (`onClose` with `intentional: false` and default 2 assigned axes `L0` + `V0`).
> - **F-02:** `cameEarlyBtn` (`app.js:3400`) calls synchronous `window.confirm(...)`, freezing JS while Web Serial stays open; `tcode.js:472` previously omitted `bufferSize` (defaulting to 255 bytes) and `tcode.js:198-204` called `markLost()` on *every* `reader.read()` rejection including non-fatal `BufferOverrunError`.
> - **F-03:** `beginSettle()` (`app.js:2961-2965`) previously flipped any `PAUSED` session unconditionally back to `RUNNING`, overriding a safety pause.
>
> #### 4. Evidence & Terminal Citations
> - **E-01:** `node --test src/js/hardware/tcode.test.js src/js/hardware/tcode-streamer.test.js src/js/session-rules.test.js src/js/docs.test.js src/js/version.test.js` → all targeted tests passed (0 failures).
>
> #### 5. Work Executed & File Diffs
> - `src/js/hardware/tcode.js` — Added `bufferSize: 4096` and recoverable Web Serial read-error handling.
> - `src/js/app.js` — Guarded `beginSettle()` against un-pausing safety-paused sessions.
> - `src/js/hardware/tcode.test.js`, `src/js/session-rules.test.js` — Added unit tests for `BufferOverrunError` recovery, fail-safe when `port.readable` is null, and `beginSettle()` safety-pause guard.

---

## 4. Real Task Log Example B — Feature + Live-Test Refinement (Glans Protector / Head Play Swap Persistence)

This archived task log shows the full loop from design questions → initial implementation → a live SR6/HereSphere session catching `L0` anchoring back to `0%` bottom → follow-up fix (`ADR-04`):

> ### Task Log: Persist Glans Protector & Head Play Triggered Mode Across Script Swaps
> - **Status:** Complete — Merged into `dev`
> - **Branch:** `feature/33-peak-mode-script-swap-persistence`
>
> #### 1. Objective & Acceptance Criteria
> - [x] Keep **Glans Protector** and **Head Play** triggered (peak HR) mode active when a new video/script is selected or auto-loaded (governed by standard HR release hysteresis).
> - [x] Stay locked in triggered mode (`crawlBlend = 1`) on resume from rest/pause/swap without playing full-range new-script strokes over `easeToMs` (while preserving `rejoinMs` smooth glide and the 1 s hold + 2 s safety ramp).
> - [x] Hold `L0` **in place** across triggered video swaps / HereSphere pauses instead of anchoring `L0` back to `0%` bottom (while manual `STOP`, manual `Pause`, and disconnect still rest `L0` at bottom).
> - [x] Keep centred non-`L0` axes parked at their 50% range midpoint while triggered mode is active across swaps, and ease out normally (`easeFromMs`) into the new script once HR drops below release.
> - [x] Targeted unit tests + `docs.test.js` + `version.test.js` pass with 0 failures.
>
> #### 2. Architectural Decisions & Constraints (ADRs)
> - **ADR-01:** In `tcode-streamer.js`, when `crawlMode` (`base`, `head`, or `center`) is active on a tick resuming from rest/pause (`st.atRest || st.pos === null`), lock `st.crawlBlend = 1` immediately instead of ramping `0 -> 1` over `easeToMs`. Live transitions while already playing a script (`!st.atRest`) continue to ease smoothly over `easeToMs`.
> - **ADR-02:** Standard HR release hysteresis (`state.isEdged` / `hasReleasedEdge`) governs whether triggered mode remains active on resume; once released, `crawlBlend` eases smoothly `1 -> 0` over `easeFromMs` into the newly loaded funscript.
> - **ADR-03:** Centred non-`L0` axes (`crawlKind = 'center'`, `crawlBlend = 1`) stay parked at `restPos` (50% range midpoint) across swaps while triggered mode is active.
> - **ADR-04:** *(Added after live SR6 + HereSphere session)* During an internal auto-follow video swap pause (`followPlayingScript` → `pauseSession(null, 'player', { holdL0: holdTriggeredL0 })`) or HereSphere video pause / no-script hold while Glans Protector or Head Play is triggered, hold `L0` **in place** (`stopTCode({ holdL0: true })` / `setTCodeHoldInPlace(true)`) instead of anchoring `L0` to bottom (`0%`), while manual `STOP`, manual `Pause`, and disconnect still rest `L0` to bottom (`holdL0 = false`).
>
> #### 3. Evidence & Terminal Citations
> - **E-01:** `node --test src/js/hardware/tcode.test.js src/js/hardware/tcode-streamer.test.js src/js/session-rules.test.js src/js/player/auto-follow.test.js src/js/docs.test.js src/js/version.test.js` → all targeted tests passed (0 failures).
>
> #### 4. Work Executed & File Diffs
> - `src/js/hardware/tcode-streamer.js`, `src/js/hardware/tcode-streamer.test.js` — Lock `crawlBlend = 1` on resume from rest into active crawl + unit tests.
> - `src/js/hardware/tcode.js`, `src/js/hardware/tcode.test.js`, `src/js/app.js` — Add `{ holdL0 = false }` option to `stopTCode()`/`dispatchTCode()`, wire triggered swap hold + HereSphere pause hold, and add unit test verifying `holdL0: true` vs. normal `stopTCode()`.
