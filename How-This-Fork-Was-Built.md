# How This Fork Was Built

This fork was developed using an **AI-assisted, spec-and-test-driven engineering workflow**. I want to be transparent about how the code was written, structured, and verified.

---

## Architecture & Constraints Respected

Every change in this fork was held to EdgeLoop's core architectural rules:

- **Zero runtime dependencies & zero build step:** Pure ESM JavaScript, HTML, and Node 22+ local host (`node:http`, `node:net`, `node:fs`) — no bundler, no `node_modules` added.
- **Evidence-based changes:** Code paths, DOM IDs, protocol formats, and test assertions were verified directly against the codebase before editing.
- **Existing repo guards kept green:**
  - `src/js/docs.test.js` (no hardcoded test counts in `README.md` or `CHANGELOG.md`)
  - `src/js/version.test.js` (single synchronized version across `package.json`, `version.js`, `index.html`, and `CHANGELOG.md`)
  - `.github/workflows/test.yml` (`node --check` on every tracked JS module + `npm test`)

---

## Workflow Used

To keep changes organized across many sessions without cluttering the app repository:

1. **Backlog-first & design gate:**
   - Every feature or bugfix started as a short numbered backlog spec with a goal, open design questions, and draft acceptance criteria — kept in a local workspace folder *outside* the EdgeLoop git repository so no planning scratch files ever enter the app repo.
   - Open behavioral questions (e.g., midpoint math, peak-mode swap behavior, safety pause rules) were resolved before writing code.
2. **Branch-per-task on local `dev`:**
   - Each task ran on its own short-lived feature or fix branch off `dev`.
   - Targeted unit tests were added and run before committing checkpoints; once verified, branches were merged cleanly into `dev` and archived.
3. **Protocol reference:**
   - **MultiFunPlayer** (read-only reference) was consulted for HereSphere/DeoVR timestamp packet conventions, 60 Hz FixedUpdate streaming concepts, and multi-axis range-midpoint (`Lerp(min, max, 0.5)`) conventions.
4. **Live hardware feedback loop:**
   - Features were tested on real hardware (**SR6 + Intiface vibrator + Meta Quest 2 running HereSphere**), and issues discovered in live sessions (such as Oracle Purgatory staying stuck on endgame, `L0` anchoring back to `0%` on a triggered video swap, or Web Serial `BufferOverrunError` during `confirm()`) were logged, reproduced in unit tests, and fixed.
5. **Pre-upload hygiene & privacy pass:**
   - Before pushing `heresphere-multi-axis-sr6` to this fork, local-only launcher artifacts and personal paths were stripped, the branch was cleanly squashed onto `upstream/main` (`d3c5df3`), and the full commit history was scanned to verify zero personal identifying information.

---

## Templates & Real Examples

See **[Workflow Templates & Task Log Examples](Workflow-Templates-and-Task-Log-Examples)** for the exact backlog and active task-log templates used here, along with two real archived task logs from this fork.
