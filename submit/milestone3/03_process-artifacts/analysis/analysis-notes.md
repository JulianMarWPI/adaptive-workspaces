# Analysis Notes — Adaptive Workspaces

**Last run:** 2026-11-29 (pilot validation) · **Sessions analyzed:** 32 pilot/demo
(0 participant) · **Analyst:** Julian

> **Status:** This is a *pipeline-validation* run on pilot + demo logs, not a participant
> analysis. It proves the log → metric path for every primary measure. Participant sessions
> (target n ≥ 7) are the next step; re-run this file unchanged once their logs are in.

## How to reproduce
```bash
python -m pip install -r requirements.txt
python analyze.py --data <path-to>/data/sessions --out out
```
Outputs: `out/summary.csv` (per-sheet time + manual/tool steps + correctness),
`out/proposals.csv` (per-proposal decision + later reuse), `out/tlx.csv` (NASA-TLX by
condition), `out/gaze.csv` (AOI dwell, if gaze logged), and PNG charts.

## Dataset (this run)
- **Pilot/demo only:** P01 (partial pilot) + DEMO click-throughs. 32 sessions, 141 per-sheet
  rows, 6 proposals, 16 TLX records.
- **Participants included:** none yet. **Excluded + why:** n/a — collection not started.
- **Caveat:** most demo NASA-TLX values are form defaults (50/50/…); do not read them as data.

## Pipeline-validation results (what the run confirms)
### Behavioral — RQ1 / H1 (path validated, not a finding)
- Per-sheet `time_s`, `manual_steps`, `tool_steps`, `correctness` populate and group by
  condition correctly. H1's no-copilot vs. prompt vs. automatic comparison is computable as
  soon as real sessions exist.

### Perceived workload — H2 (path validated)
- `tlx.csv` emits all six NASA-TLX subscales per condition/block. Pilot values are mostly
  defaults; no inference drawn.

### Adoption — RQ2 (real pilot signal)
- 6 proposals decided **5 accepted / 1 edited**; decision latency 0.5–28 s; **later tool
  reuse logged** (1–8 reuses after an accept). This is the exact adoption measure the study
  reports — confirmed working.

### EEG — H3 / H4 (exploratory)
- Dry-electrode n-back calibration recorded + LSL-synced but did **not** separate 0/1/2-back
  as expected (no discernible frontal-theta / parietal-alpha difference). Moving to wet
  electrodes for the main study. Treated as exploratory.

## Observations / notes
- The miner correctly gated proposals on K = 3 and the proposal cards produced structured
  decision + reuse events — the instrument behaves as designed on real click-throughs.

## Known limitations this term
- No participant data yet; pilot n and demo defaults are not findings. Single session,
  synthetic workbooks, EEG preliminary. Primary claims will rest on logs + time + correctness
  + NASA-TLX once sessions are collected.
