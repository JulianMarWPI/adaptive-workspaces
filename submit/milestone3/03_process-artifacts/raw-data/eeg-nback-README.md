# EEG / n-back raw data — the empirical thread executed this term

This is the data-collection thread the team actually ran for Milestone 3 (see status document
§1–2). The copilot user study (behavioral + NASA-TLX, ≥ 7 participants) was **not** run this term.

## What was collected
- Dry-electrode EEG (g.tec Unicorn Hybrid Black, 8-ch / 250 Hz) during a visual single-letter
  n-back calibration block: **0-back, 1-back, 2-back, with rest periods**.
- LSL (Lab Streaming Layer) markers time-synchronizing the n-back task events to the EEG stream.

## Early result (exploratory)
The post-hoc PSD workload index (frontal theta ↑ / parietal alpha ↓) did **not** cleanly
separate the 0/1/2-back load levels. We read this as a dry-electrode signal-quality limit and
are moving to **wet electrodes** for the main study. See `../analysis/analysis-notes.md` §EEG.

## Where the raw recordings + task code live
- N-back task + recordings: https://github.com/gadevilbiss-wpi/n_back
- **TODO before final submission:** Gary to drop the raw n-back EEG recordings (+ his
  calibration/recording notes) into this folder (`raw-data/eeg-nback/`) so the executed thread's
  raw data ships with the bundle, not only by reference.
