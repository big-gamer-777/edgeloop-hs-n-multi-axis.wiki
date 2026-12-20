# Completed Task Archive

A chronological engineering log of the 26 completed tasks that make up this fork (spanning `2026-12-10` to `2026-12-19`). All tasks were tracked using our backlog-first workflow, verified with unit/host tests, and squashed cleanly onto `upstream/main` (`d3c5df3`) for the public fork build.

For the exact templates and two full-detail archived task logs, see **[Workflow Templates & Task Log Examples](Workflow-Templates-and-Task-Log-Examples)**.

---

## Chronological Task History

| Date | ID | Task | Area | Summary |
| --- | --- | --- | --- | --- |
| 2026-12-10 | — | Automatic HereSphere script selection | Playback / Sync | Indexed library folder in local host (`app/host.mjs`) to match HereSphere/DeoVR playing videos to `.funscript` files |
| 2026-12-10 | — | Dynamic script switching (Part A) | Playback / Sync | Safe mid-session swap (`pause -> swap -> 1 s hold -> 2 s ramp`) for stroke + secondary scripts when a new video starts playing |
| 2026-12-10 | — | Per-axis funscript playback (Part B) | Hardware / Axes | Added `.surge`/`.sway`/`.twist`/`.roll`/`.pitch` matching, per-axis **Follow script** toggles, and first-connect limit confirmation gate |
| 2026-12-10 | 07 | UI redundancy audit & layout consolidation | UI / UX | Consolidated HereSphere/VLC Player card into a cleaner two-column layout, compacted SR6 T-Code modal, and added `EADDRINUSE` host handling |
| 2026-12-10 | 10 | Video pause / stop pauses all generators | Playback / HR Engine | Added `video-pause-gate.js` to hold generator channels at `0` immediately when HereSphere/VLC or a local video pauses, ramping back over 2 s |
| 2026-12-10 | 11 | MFP-style 60 Hz FixedUpdate T-Code streaming | Hardware / T-Code | Added `tcode-streamer.js` packing all dirty script axes onto one T-Code line per tick with `rejoinMs` blending and speed caps |
| 2026-12-11 | 08 | Dual-thumb range sliders for per-axis limits | UI / Hardware | Added dual-thumb `0–100%` min/max range sliders per T-Code axis |
| 2026-12-11 | 09 | Per-video axis script indicator pills | UI / Hardware | Added interactive `L0–R2` + `V0` script/generator indicator pills with quick toggle |
| 2026-12-12 | 05 | Peak HR behavior in Script mode | HR Engine / T-Code | Added bounded `0–35%` (`base-crawl` / Glans Protector) and `75–100%` (`head-crawl` / Head Play) micro-strokes on T-Code `L0` at peak HR |
| 2026-12-12 | 12 | Follow Script (`script-full`) endgame | HR Engine / Script | Added unrestricted Follow Script endgame option for HereSphere / VLC mode |
| 2026-12-12 | 13 | Fix Glans Protector & Play Style script-following | Playback / HR Engine | Fixed live HereSphere/VLC Play Style switching and unscripted generator fallback synchronization |
| 2026-12-12 | 14 | Glans Protector & Head Play range easing | Hardware / T-Code | Added smooth `easeToMs` and `easeFromMs` range easing into and out of triggered peak windows |
| 2026-12-12 | 15 | Enforce default 50% centre for non-L0 axes | Hardware / Axes | Verified and enforced mechanical centre resting for non-`L0` linear and rotation axes |
| 2026-12-12 | 16 | Positive user reporting at endgame ("Finished") | UI / HR Engine | Relabeled action button to positive **Finished** reporting when endgame fires or orgasm mode is active |
| 2026-12-12 | 19 | Edge Training governing Script mode | HR Engine / Games | Wired Edge Training holds and edge counts into HereSphere / VLC Script mode |
| 2026-12-12 | 20 | The Oracle governing Script mode | HR Engine / Games | Wired The Oracle decision gate into HereSphere / VLC Script mode |
| 2026-12-12 | 21 | Configurable settings for The Oracle | HR Engine / UI | Added clamped `climaxBias`, `minEdges`, and `allowSoftLanding` settings for The Oracle |
| 2026-12-12 | 22 | MultiFunPlayer range-midpoint defaults | Hardware / Axes | Adopted `Lerp(min, max, 0.5)` range-midpoint resting for asymmetric centred non-`L0` axes |
| 2026-12-12 | 23 | Rework Simple Ramp to Follow Script playstyle | HR Engine / UI | Reworked default HereSphere/VLC playstyle to **Follow Script** with clean no-edge-rest behavior |
| 2026-12-12 | 26 | Sticky compact live bar & quick HR steppers | UI / UX | Added sticky cockpit header controls and quick HR adjustment steppers |
| 2026-12-12 | 27 | Desktop two-column sticky cockpit layout | UI / UX | Moved transport controls, HR limits (`±2 BPM` / `±5 min` steppers), Output Channel Gauges, and game notices into a sticky left cockpit |
| 2026-12-12 | 28 | Disable session action buttons while idle | UI / Safety | Disabled Stop, Edged, Accidental/Came Early, and Overdrive/Force Orgasm while `IDLE` with matching handler guards |
| 2026-12-16 | 29 | Endgame climax prompts & edge-prompt suppression | Voice / HR Engine | Added periodic climax prompts, persistent `#climaxNotice` banner, and silent edge counting during unrestricted climax endgame |
| 2026-12-19 | 31 | Fix Oracle purgatory & positive Finish button | HR Engine / Games | Cleared stale `THE ORACLE: PURGATORY` on timer endgame, added Script-mode settle easing, guarded repeat Finish clicks, and logged finish telemetry |
| 2026-12-19 | 34 | Fix "2 T-Code axes unreachable" on Came Early | Hardware / T-Code | Added `bufferSize: 4096` and W3C Web Serial recoverable read-error handling (`BufferOverrunError` etc.), plus `beginSettle()` safety-pause guard |
| 2026-12-19 | 33 | Persist Glans Protector & Head Play across swaps | Hardware / Playback | Locked `crawlBlend = 1` on swap resume, kept centred non-`L0` axes at midpoint, and held `L0` in place across triggered video swaps |

*(Also completed & merged into `dev` prior to the fork release: Backlog 01 LAN timestamp server, Backlog 18/24/25 endgame & SR6 peak/rest smoothing, and Backlog 30 Phases 1–2 Edge TTS `synthesis-failed` warning, `utterance.lang`, English-first voice sort, and Preview button layout fix.)*
