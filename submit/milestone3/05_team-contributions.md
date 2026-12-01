# Milestone 3 — Team Contributions & AI-Use Disclosure

**Adaptive Workspaces** · CS 546 (Prof. Solovey) · 2026-12-01

## Team Contributions (Milestone 3)

- **Julian Mariscal** — Artifact lead, measurement/behavioral-analysis lead, and lead author
  of the Milestone 3 written deliverables. Designed and built the instrumented browser
  spreadsheet with all three conditions (no copilot / prompt-based / automatic), the
  deterministic repeat miner (length-3–12 sequences, counted once per sheet, support
  threshold K = 3), the local-LLM naming step (qwen3:8b, offline), the proposal-card →
  one-click reuse loop that re-targets columns by header, per-action logging with
  copilot-event markers, the automatic correctness checker, the NASA-TLX flow, and LSL
  markers for EEG synchronization. Froze and verified the materials for formal evaluation
  (automated end-to-end browser test against the live LLM + 77 passing unit tests). Built the
  behavioral analysis pipeline (`analyze.py`: completion time, manual vs. tool steps,
  correctness, proposal accept/dismiss/remove, NASA-TLX by condition) and validated it
  end-to-end on the pilot/demo logs. Wrote the status document, abstract revision, and
  analysis notes.
- **Gary DeVilbiss** — EEG and calibration lead; owner of the empirical thread actually
  executed this term. Stood up and ran the EEG + n-back calibration pipeline end-to-end:
  dry-electrode recording on a g.tec Unicorn Hybrid Black (8-ch / 250 Hz), LSL time-sync to
  copilot/task events, the visual single-letter n-back calibration block (0-, 1-, and 2-back
  with rest), and the PSD workload-index analysis (frontal theta Fz ↑ / parietal alpha Pz ↓).
  Found that the dry-electrode n-back did not cleanly separate load levels and drove the
  decision to move to wet electrodes for the main study.
- **Joshua Joubert** — Study-design and stimulus lead. Owned the within-subject protocol,
  condition/task Latin-square counterbalancing (Table 1), the two matched task families
  (plotting/labeling, formatting), the skill-screen design (graded score as a continuous
  moderator), the NASA-TLX analysis plan, and recruiting/scheduling preparation for the
  behavioral sessions.

> **Scope note (honest).** The ≥ 7-participant copilot user study was **not run** this term.
> The team's data-collection effort went into standing up and running the EEG + n-back
> calibration pipeline (the hardest-to-de-risk measure, and our Milestone 2 #1 risk). The
> behavioral study materials are frozen and verified; running those sessions is the immediate
> next step (see the status document).

## Generative-AI Disclosure

**In the system (studied, not incidental).** A local `qwen3:8b` model *names* the routines
the deterministic miner finds and writes the proposal-card text. It runs on-device, sees
only abstract operation names (never cell values), and never chooses the steps — a model
error can mislabel a tool but cannot corrupt a sheet. This is part of the artifact under
study, disclosed as a design choice grounded in our Milestone 1 interviews (local-only,
notify-first).

**In our process.** We used **Claude Code (Anthropic)** for prototype implementation,
debugging, test scaffolding, and drafting/editing of our written deliverables (this status
document, the abstract revision, and analysis notes). All AI output was reviewed and
validated by the team against our own code, our Milestone 1 user data, and the actual
session logs. No participant data was sent to any hosted model; the study application is
local-only by design, and no collected data is used to train any model.
