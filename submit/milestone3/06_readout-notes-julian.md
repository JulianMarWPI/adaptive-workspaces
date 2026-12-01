# Readout Notes — Julian (my part)

**Role in the readout:** the artifact + the behavioral analysis.
**Target:** 2–3 minutes of talking track + be ready to defend "why this measure / why this
decision." Fill the bracketed numbers from `analysis/out/` right before the readout.

---

## 30-second frame (what I built and why it's the study instrument)
Adaptive Workspaces is a fully instrumented browser spreadsheet. Every action is logged as
a structured command, so the log *is* the measurement — I don't need a separate tracker.
Three conditions share one codebase: **no copilot**, **prompt-based copilot**, and
**automatic copilot**. A deterministic miner watches the command stream, counts length-3–12
sequences once per sheet, and when one recurs across **K = 3** sheets it surfaces a proposal
card. A **local** LLM (qwen3:8b, offline) only *names* the routine — it never picks the
steps, so a model error can mislabel a tool but can't corrupt a sheet. On accept, one click
re-applies the routine to any sheet and re-targets columns by header.

## The behavioral analysis (my deliverable)
**Honest headline for the readout:** no copilot-study participants ran this term (0 / 7). What I
can defend is the *measurement path* — the pipeline turns raw logs into every primary measure,
proven on pilot/demo logs — plus the proposal-adoption signal below. Present the per-condition
numbers as **pipeline-validation values, not findings** (most demo TLX values are form
defaults); do not read them as results. The EEG/n-back thread (Gary) is the empirical work we
executed; mine is the instrument + analysis that is ready the moment real sessions land.

From the session logs, `analyze.py` produces, by condition:
- **Completion time** per sheet — [fill: default __ s / prompted __ s / automatic __ s]
- **Manual vs. tool step counts** — [fill]
- **Correctness** (rubric-scored, automatic checker) — [fill]
- **Proposal adoption** — shown / accepted / edited / not-now / never — [fill], plus later
  tool reuses after an accept — [fill]
- **NASA-TLX** effort & frustration by condition — [fill]

**H1 (behavioral) read:** copilot conditions [reduce / don't reduce] time and manual steps
vs. baseline — [supported / mixed / not], n = [__].
**RQ2 (adoption) read:** [one sentence on what people accepted vs. dismissed].

## Why these measures (defense)
- **Why logs + time + correctness as primary, not EEG?** Per the instructor's M2
  study-suggestion #1, behavioral + self-report carry the primary claims while EEG matures;
  our dry-electrode EEG pilot was inconclusive, so leaning on EEG for a primary claim this
  term would be unsound. Logs/time/TLX map cleanly to H1–H2 and stand on their own.
- **Why manual vs. tool steps, not just time?** Time conflates thinking and doing. Step
  counts show *where* the copilot removes work (the repeated routine) vs. where it doesn't.
- **Why a local LLM that only names?** It isolates the research question (does a
  behavior-grounded, notify-first proposal help?) from LLM correctness, and it matches the
  local-only / notify-first deployment our Milestone 1 interviewees said they'd accept.
- **Why K = 3 before proposing?** P2 said he'd accept auto-tools only if a pattern is caught
  within ~2–3 repetitions; below threshold the prompt-based condition covers it.

## Likely questions + answers
- *"n is small — what can you actually claim?"* → Directional, within-subjects, with each
  participant as their own control; we report effect direction and per-participant deltas,
  not population inference. First analysis, not the final claim.
- *"How do you know the automatic proposal fired comparably across participants?"* → It's
  gated deterministically on K = 3 across structurally-matched seeded workbooks, and the
  `proposal_shown` event is in the log, so I can check onset timing per participant.
- *"Isn't this just Format Painter / Flash Fill?"* → Those replay a single action the user
  triggers each time; they don't mine a multi-step routine across sheets, re-target by
  header, or notify-first — and stock Excel exposes none of the logging/event markers the
  study needs.

## One honest limitation to volunteer
Single session, synthetic workbooks, small n, EEG preliminary. The design is a tractable
proxy for a habit that is really multi-session; the in-the-wild version is the ideal study.
