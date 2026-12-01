# Milestone 3 Checkpoint — Submission Bundle

**Adaptive Workspaces** · CS 546 · Julian Mariscal · Gary DeVilbiss · Joshua Joubert
**Due:** 2026-12-01 · **Assembled:** 2026-11-29

This folder holds everything for the Milestone 3 submission. **The copilot user study was not
run this term** (0 / 7 participants); the empirical effort went into executing the EEG + n-back
calibration thread (see status doc §1–2). Items that depend on copilot-study participant data
are marked **PENDING DATA** and are structured to fill in from `analysis/out/` once sessions are
run. **Markdown files in this folder are the source of truth; the `docx/` exports were generated
2026-11-29 and must be regenerated after any edit (pandoc not available on this machine).**

## Contents

| File | What it is | Status |
|---|---|---|
| `00_README.md` | This index | — |
| `01_abstract-revision.md` | Revised abstract + change log + related-work outline (canonical abstract = OneDrive docx) | **Final draft** (team sign-off pending) |
| `02_status-document.md` | The required 1-page status doc (state / findings / remaining work) — **Empirical track** | State + pilot findings final; participant findings **PENDING DATA** |
| `03_process-artifacts/` | Pilot raw data + analysis pipeline + validated outputs + notes | Pipeline validated on pilot; **participant data PENDING** |
| `04_internal-plan.md` | Team working plan (not for submission; included for context) | Final |
| `05_team-contributions.md` | Team Contributions + Generative-AI disclosure (M3) | **Final — verify each member's specifics** |
| `06_readout-notes-julian.md` | Readout talking track + defense for Julian's part | **Draft** |

### `03_process-artifacts/`
- `raw-data/eeg-nback-README.md` — the EEG/n-back calibration thread we **executed** this term:
  what was collected, the early (null) result, and where the raw recordings live (Gary's
  `n_back` repo). Raw EEG recordings to be dropped into `raw-data/eeg-nback/` before final.
- `raw-data/pilot/` — pilot session logs (P01 + DEMO click-throughs) as JSONL.
  Real participant sessions land in `raw-data/P01…P0N/` after the runs.
- `analysis/analyze.py` + `requirements.txt` — the analysis pipeline.
- `analysis/out/` — pipeline-validation CSVs + charts from the pilot run (2026-11-29).
- `analysis/analysis-notes.md` — filled with the pilot-validation run; re-run on participant data.

## How this maps to the M3 rubric
- **Evaluation execution / materials stable** → artifact complete + verified (see §1 of the status
  doc); protocol frozen.
- **Data & analysis underway** → pipeline (`analyze.py`) runs end-to-end; real data + first stats
  added after 11/28–11/30 sessions.
- **Abstract revision (substantive)** → `01_abstract-revision.md` maps every instructor comment to
  a concrete change (hypotheses split + falsifiable, repeat-detection mechanism, target N + session
  length + workbook differences, EEG measure + n-back specified, Excel comparison, skill-screen
  fix, strengthened intro, small fixes).
- **Process artifacts** → raw logs + pipeline + notes in `03_process-artifacts/`.
- **Oral checkpoint (per member)** → ownership split in `04_internal-plan.md` §4e.

## Before submitting — checklist
- [ ] Each member verify their own specifics in `05_team-contributions.md` (roles corrected
      2026-12-01: no copilot-study sessions were run; EEG/n-back is the executed thread).
- [ ] Team sign-off that the OneDrive abstract (honest EEG framing) is the canonical version,
      and that `01` matches it.
- [ ] Regenerate the `docx/` exports from the updated markdown (edited 2026-12-01) before
      handing in, or submit the markdown/PDF directly — the current docx are from 2026-11-29.
- [ ] Each member: rehearse the 2–3 min readout (Julian: `06_readout-notes-julian.md`;
      Gary: defend the EEG/n-back calibration + dry→wet decision; Joshua: study design + TLX).

## After participant sessions (for the final paper, not this checkpoint)
- [ ] Participants ≥ 7 completed; copy their JSONL into `raw-data/P01…P0N/`.
- [ ] Re-run `analyze.py`; paste real figures/numbers into status doc §2 and `analysis-notes.md`.
- [ ] Update the "participant sessions completed: _/7" line in the status doc.
- [ ] Re-run EEG analysis with wet electrodes.
