# Milestone 3 Plan — Adaptive Workspaces

**Prepared:** 2026-11-25 · **Due:** 2026-12-01 (6 days) · **Points:** 130
**Team:** Julian Mariscal · Gary DeVilbiss · Joshua Joubert · CS 546 (Prof. Solovey)

---

## 1. Where we actually stand (be honest)

| M3 requirement | Status | Gap |
|---|---|---|
| Artifact: core functionality implemented | **Done & verified** (3 conditions, mining→LLM-name→proposal→reuse, logging, checker, TLX, LSL markers; 77 unit tests + e2e) | None |
| Artifact: ready for formal evaluation | **Done** (materials run end-to-end) | Freeze + one clean dry-run |
| Empirical: ≥7 participants completed | **Not met** — only pilot (P01 partial + DEMO seeds) | **This is the whole ballgame** |
| Empirical: materials complete & stable | Mostly — piloted, bugs fixed | Freeze, no more changes |
| Empirical: first analysis underway | Pipeline exists (`analysis/analyze.py`), no real data | Needs real sessions |
| Status document (1 page) | Not started | Draft after first data |
| Abstract revision (addresses instructor comments) | **Blocked** — need the instructor's comments | Paste comments |
| Process artifacts (raw data + analysis notes) | Pipeline ready | Produced by the runs |
| Oral checkpoint (per-member) | Not prepped | Assign + rehearse |

**Bottom line:** the artifact is in good shape. The empirical side is at zero real
participants with six days left, and your own M2 flagged **EEG throughput** as the #1
risk. The plan below is built around that single reality.

---

## 2. The central decision: EEG is a preliminary thread — INSTRUCTOR-ENDORSED

**Update (11/25): the instructor's M2 feedback recommends exactly this.** Study-suggestion #1:
*"Scope the EEG as a preliminary thread. With one teammate focused on it… lean on logs, time,
correctness, and NASA-TLX for your primary claims while the EEG matures."* So this is no longer
a decision to negotiate — it is the graded direction. Just execute it.

**Plan.** Run **behavioral + NASA-TLX** sessions for all 7+ participants this
week. Run **EEG on a 1–3 person pilot subset** (Gary) to prove the PSD/calibration pipeline
end-to-end. Report EEG as *instrumented, piloted, and scaling* for the final paper.

**Why this is the right call for M3 (not a cop-out):**

- The M3 rubric asks for *"at least 7 participants completed the study"* and *"a first
  statistical or qualitative analysis underway."* A behavioral + NASA-TLX session
  satisfies both. It does **not** require full EEG on all participants.
- A session **without** the EEG cap is ~20–25 min; **with** EEG it is ~60 min plus
  fitting/calibration. Seven EEG setups in six days, across three people's schedules, is
  exactly the throughput risk you already named. Seven behavioral sessions is realistic.
- You keep the EEG contribution **alive and credible** by collecting a small EEG pilot and
  showing the full analysis path (n-back/rest calibration → PSD workload index → event-lock
  at proposal onset) on that data. That is what the oral checkpoint rewards: each member
  can *defend a real part of the evaluation*.
- Risk reduction: the behavioral measures (time, steps, proposal accept/dismiss, NASA-TLX)
  already map to RQ1/RQ2 and H1. They stand on their own even if EEG slips.

**This is a team + instructor decision, not mine to make.** Action: get team sign-off
(Task 1), then send the instructor a 3-sentence heads-up framing M3 scope as "behavioral +
TLX at n≥7, EEG piloted on a subset, full EEG in progress for the final." Better to state
it than to be quietly short on EEG.

> If the team insists on full EEG for all 7: the only way that fits is booking all sessions
> by ~Nov 27 and running 2–3/day with two people operating the cap. I don't recommend it,
> but if you choose it, Task 3 timeline compresses hard and everything else slips.

---

## 3. Six-day schedule

| Day | Focus | Owner(s) |
|---|---|---|
| **Tue 11/25** | Team sign-off on EEG scope (Task 1). Send instructor note. Paste abstract comments to start Task 6. Freeze materials; one clean dry-run (Task 2). | All / Julian |
| **Wed 11/26** | Open recruiting; book 8–10 slots. First 2–3 real sessions. Run EEG pilot subject #1. | Joshua (recruit), all (run) |
| **Thu 11/27** | Run sessions (holiday — may be light). First analysis pass on whatever data exists so the pipeline is proven on real logs. | Julian (analysis) |
| **Fri 11/28** | Push sessions to 7+ completed. EEG pilot subject #2–3. | All |
| **Sat 11/29** | Lock data collection. Full analysis run; figures + analysis_notes.md. Draft status doc. | Julian / Gary |
| **Sun 11/30** | Finish status doc + abstract revision. Assemble process-artifact bundle. Rehearse oral parts. | All |
| **Mon 12/01** | Buffer + submit. In-class demo/readout. | All |

Recruiting target is **8–10 booked to land 7 completed** (no-shows, failed skill screen,
tech issues). Over-book.

---

## 4. Deliverables and owners

### 4a. Empirical: ≥7 participants + first analysis
- **Freeze** (Task 2): no code changes after the dry-run except a showstopper. Confirm
  condition counterbalancing, consent per stream, TLX after each pair, and clean JSONL.
- **Run** (Task 3): save to `data/sessions/P##/`. Keep a scheduling tracker.
- **Analyze** (Task 4): `python analysis/analyze.py` → CSVs + charts; write
  `analysis/analysis_notes.md` with the H1 direction check (TLX & time/steps:
  no-copilot vs prompt vs automatic) and proposal accept/dismiss rates.

### 4b. Status document (Task 5) — the required 1-pager
Three sections, one page: (1) current state, (2) preliminary findings/observations,
(3) remaining work before the final paper. Written after first real data so the findings
are real, not projected.

### 4c. Abstract revision (Task 6) — **blocked on instructor comments**
Substantive, not surface. For each instructor comment, make a visible change and note how
it was addressed. Pressure-test against the rubric:
- **Hypothesis falsifiable?** H1/H2 currently predict a *direction*; make the test and the
  comparison explicit (which conditions, which measure, what would count as disconfirmation).
- **Novelty vs. cited work?** State plainly what the behavior-mining + notify-first + local
  framing adds over DynaVis [6] and the EEG-workload work (Duraisamy 2026, Al-Shargie [7]).
- If EEG scope changes per §2, the abstract must honestly reflect behavioral+TLX as the M3
  evidence with EEG as the instrumented, in-progress measure.

### 4d. Process artifacts
Bundle for submission: raw `data/sessions/P##/*.jsonl`, `analysis/out/*` (CSVs + PNGs),
`analysis/analysis_notes.md`, and the EEG pilot recording notes. These are graded.

### 4e. Oral checkpoint (per-member, 15 pts, assessed live)
Each member must present and **defend** a real part of the evaluation/analysis:
- **Julian** — the artifact + behavioral analysis (time/steps/proposal-adoption by condition).
- **Gary** — EEG calibration design (n-back/rest anchoring) + PSD workload pipeline run on
  the EEG pilot subset + preliminary workload readout. *This is why the EEG pilot matters —
  it gives Gary a real artifact to defend.*
- **Joshua** — study design, counterbalancing, task/stimulus design, and NASA-TLX analysis.

Each prepares a 2–3 min talking track + can answer "why this measure / why this decision."

---

## 5. Immediate blockers I need from you

1. **Paste the instructor's comments on the abstract** — Task 6 cannot start without them.
2. **Team decision on §2 (EEG scope)** — gates all scheduling.
3. **Confirm who runs/recruits when** — so I can turn the schedule into concrete slots.

Once I have #1 and #2, I can draft the abstract revision and the status-doc skeleton
immediately, and wire the analysis to emit exactly the figures the status doc will cite.
