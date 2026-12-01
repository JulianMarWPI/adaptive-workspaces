# Milestone 3 — Status Document (1 page)

**Project:** Adaptive Workspaces — Evaluating AI-Proposed Interface Elements with Interaction
Logs, NASA-TLX, and EEG
**Team:** Julian Mariscal · Gary DeVilbiss · Joshua Joubert · CS 546 (Prof. Solovey)
**Track:** Empirical (user study + analysis; interactive system as the study instrument)
**Date:** 2026-12-01 · **Repo:** https://github.com/JulianMarWPI/adaptive-workspaces

---

## 1. Current state of the project

**Artifact — complete, verified, and frozen.** The study instrument is fully implemented: a
local, instrumented browser spreadsheet with all three conditions (no copilot / prompt-based /
automatic), a deterministic repeat miner (length-3–12 sequences, counted once per sheet,
support threshold K = 3) feeding a **local** LLM (qwen3:8b, offline) that only *names* the
mined routine, a proposal card (accept / edit / not-now / never), one-click reuse that
re-targets columns by header, per-action logging with copilot-event markers, an automatic
correctness checker, NASA-TLX after each task pair, and LSL markers for EEG sync. Verified by
an automated end-to-end browser test against the live LLM plus 77 unit tests, all passing.
**The protocol and materials are frozen for data collection** (3 conditions × 2 task families,
Latin-square counterbalancing, per-stream consent, NASA-TLX).

**Analysis pipeline — built and validated on pilot logs.** `analysis/analyze.py` runs
end-to-end and emits per-condition completion time, manual vs. tool step counts, correctness,
proposal accept/dismiss/remove with later reuse, and NASA-TLX — plus charts. Validated on the
pilot/demo session logs (see §2); it is ready to run on participant data unchanged.

**Study — behavioral materials final; the EEG/n-back thread is what we executed this term.**
Per the instructor's M2 study-suggestion #1, behavioral + NASA-TLX carry the primary claims and
EEG is a **preliminary thread**. Our data-collection effort this term went into standing up and
running the hardest-to-de-risk measure — the **EEG + n-back calibration pipeline** (our
Milestone 2 #1 risk) — end-to-end: dry-electrode recording on a g.tec Unicorn Hybrid Black
(8-ch / 250 Hz), LSL time-synchronization to task events, and a visual single-letter n-back
calibration block (0-, 1-, and 2-back with rest). The honest result: the dry-electrode n-back
did **not** show the expected frontal-theta / parietal-alpha separation across load levels, so
we are moving to **wet electrodes** and treat EEG as exploratory.

> **Copilot user-study participants completed as of submission: 0 / 7 target.** The behavioral
> protocol and materials are frozen and verified and the analysis pipeline is proven on pilot
> logs; **running the ≥ 7 behavioral + NASA-TLX sessions (recruit 8–10 to analyze ≥ 7) is the
> immediate next step.** This is the known, acknowledged gap at this checkpoint.

## 2. Preliminary findings / observations

*Two strands this term: (A) the EEG/n-back calibration thread we actually ran, and (B)
validation of the behavioral instrument + analysis pipeline on pilot + demo logs (P01 pilot +
DEMO click-throughs). These establish the measurement path and surface an early EEG result —
**they are not copilot user-study findings**, and most pilot NASA-TLX values are form defaults.*

- **EEG / n-back (the thread we executed; exploratory).** We recorded the dry-electrode n-back
  calibration block (0-, 1-, and 2-back with rest) and confirmed clean LSL time-sync to task
  events, so the record → analysis path works. The workload index did **not** cleanly separate
  the 0/1/2-back load levels (no reliable frontal-theta / parietal-alpha difference), which we
  read as a signal-quality limit of dry electrodes rather than of the method; we are moving to
  wet electrodes. Exploratory, not a primary claim this term.
- **Pipeline validation.** Across 32 pilot/demo sessions the behavioral pipeline extracted 141
  per-sheet rows, 6 proposal events, and 16 NASA-TLX records without manual cleanup —
  confirming the log → metric path for every primary measure.
- **Proposal → adoption loop works and is logged.** The 6 pilot proposals were decided
  **5 accepted / 1 edited**, with decision latency 0.5–28 s and **later tool reuse recorded**
  (up to 8 reuses after one accept) — exactly the RQ2 adoption signal the study will measure.
- **Instrumentation sanity.** Per-sheet time, manual-step, tool-step, and correctness fields
  populate correctly and separate by condition, so H1's time/step comparison is computable the
  moment real sessions land.

## 3. Remaining work before the final paper

- **Run data collection to n ≥ 7** (recruit 8–10); this is the top priority and the main open
  item from this checkpoint.
- Full analysis run on participant data + first statistics on time/steps/TLX/adoption; finalize
  figures and `analysis-notes.md`.
- Re-run the EEG preliminary analysis with wet electrodes (PSD workload index normalized to
  n-back anchors; event-locked window at proposal onset); write up as exploratory.
- Build the plotting/labeling task family's automatic chart checker to match the formatting
  family.
- Expand related work (themed, ACM format) and write the full introduction/discussion.

*Process artifacts (raw pilot logs + analysis pipeline + notes) accompany this document in
`03_process-artifacts/`.*
