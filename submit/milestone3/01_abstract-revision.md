# Milestone 3 — Abstract Revision + Change Log

**Team:** Julian Mariscal · Gary DeVilbiss · Joshua Joubert · CS 546 (Prof. Solovey)
**Prepared:** 2026-11-25 · Revised 2026-11-29 · M2 grade: 100/100

This document (1) lists the revisions we made to the abstract/introduction and (2) gives the
revised text. The change targets below are derived from the instructor's Milestone 2 feedback
and our own rubric self-check; where the instructor gave specific written comments, map to
those directly. **The canonical, submitted abstract is the current team version** (OneDrive
`Milestone_3_Abstract_and_Introduction.docx`); this file is kept in sync with it, including
the honest EEG-pilot result below.

---

## Part 1 — Response to comments (what changed, and where)

| # | Instructor comment | Change made | Where |
|---|---|---|---|
| 1 | Prototype: describe how the system decides what counts as a *repeated sequence*. | Added a sentence stating the mechanism: a deterministic miner counts length-*n* command sequences (n = 3–12), **once per sheet-episode**, keeps those whose support (number of sheets containing them) reaches threshold **K = 3**, keeps only maximal sequences, and surfaces a proposal when an occurrence completes. The LLM only *names* what the miner finds. | Abstract ¶3; §Measures "detection requirement" |
| 2 | Study design: fill in **target N**, explain how **workbooks differ across conditions**, give **session length**. | N stated (recruit 8–10 to analyze ≥7). Workbooks: three equivalent seeded workbooks (A/B/C), same structure and difficulty, **different values**, 2 of 6 sheets with shuffled column order; assigned by Latin square so **no participant sees the same sheet twice**. Session length: **~25 min** (behavioral) / **~60 min** for the EEG subset. | Abstract ¶4 |
| 3 | Measures: **define which EEG measure** you'll compute; **spell out the n-back** (what, which version, how used). | EEG hardware + measure defined: **g.tec Unicorn Hybrid Black** (8-ch, 250 Hz, fixed montage Fz/C3/Cz/C4/Pz/PO7/Oz/PO8); a **PSD workload index — frontal theta (Fz) ↑ relative to parietal/occipital alpha (Pz/PO7/Oz/PO8) ↓** — computed post-session, normalized per participant to their calibration anchors. N-back specified: a **visual, single-letter sequential n-back at 0-, 1-, and 2-back with rest periods**, used to anchor each person's EEG index to known low/medium/high load so the task index is interpretable across people. | Abstract ¶5; §Measures |
| 4 | Hypotheses combine perceived load and neural engagement — **split them** so each can be supported independently; **define the construct and its direction**. | Hypotheses split into four, each falsifiable and directional, with perceived (NASA-TLX) and neural (EEG) **separated**: H1 behavioral, H2 perceived workload, H3 neural workload (exploratory), H4 interruption cost (exploratory). "Workload" defined as momentary cognitive effort; predicted **lower** under copilot, with a **transient rise** at automatic-proposal onset. | §Hypotheses |
| 5 | Scope: EEG + prototype + 3 conditions is ambitious; give **what's realistic by Dec 8**, and decide how central EEG is. | Abstract now states the **primary claims rest on logs, time, correctness, and NASA-TLX**; EEG is a **preliminary thread** (one teammate). We report the real pilot result honestly: the **dry-electrode n-back pilot did not separate load levels**, so we are **moving to wet electrodes** and treat EEG as exploratory. Matches instructor study-suggestion #1. | Abstract ¶1, ¶6; Status doc |
| 6 | Ecological validity: compare your custom spreadsheet to **Excel's built-in shortcuts** (format painter, flash fill). | Added: Excel's Format Painter / Flash Fill replay a *single* formatting or fill action the user triggers each time; they do **not** mine a multi-step routine across sheets, re-target columns by header, or notify-first — and critically, stock Excel exposes none of the per-action logging or EEG event markers the study needs. So the custom environment is a methodological requirement, not a reimplementation of Excel. | §Ecological Validity |
| 7 | Skill screen may **narrow the skill range** needed to see expertise as a moderator. | Changed: the skill screen now **records a graded score used as a continuous moderator** and **excludes only participants who cannot operate the interface at all**, preserving skill variance rather than truncating it. | §Procedure |
| 8 | Strengthen the **introduction** (problem → why → prior work + gap → what we did → contributions). | Abstract rewritten to that arc. | Abstract |
| 9 | Related work: expand to a fuller set, **organized by idea**, ACM format. | Outlined for the final paper (5 themed clusters + gap paragraph). Not part of the abstract but tracked. | §Related-work outline |
| 10 | Small fixes: replace **[N]**, fix **"counterbalanced to so"**. | [N] replaced throughout; the garbled clause rewritten. | Abstract |

---

## Part 2 — Revised Abstract

> *Framing note for the reader: per your study-suggestion #1, this revision makes the
> behavioral and self-report measures the primary evidence and scopes EEG as a preliminary
> thread. Hypotheses are split so perceived and neural effects stand or fall independently.
> We report the EEG pilot honestly: our dry-electrode n-back calibration did not yet separate
> load levels, so EEG is exploratory and we are moving to wet electrodes.*

AI copilots are spreading through everyday productivity software, and they are usually
justified by speed: they make people faster. But a proactive copilot that watches your work
and offers to automate it does not only change *how fast* you work — it changes *how much
effort the work takes* and *when* you are interrupted. Whether that trade is worth it is not
answerable with completion time alone. **We ask whether AI-proposed interface elements, derived
from a user's own repeated actions, reduce the effort of repetitive spreadsheet work relative
to both prompted automation and an unaided baseline — and whether proactive proposals carry a
hidden interruption cost.**

Prior work established the ingredients but not this evaluation. Programming-by-demonstration and
macro systems automate repeated actions but say little about the cognitive experience of being
assisted. Mixed-initiative and proactive-assistance research (e.g., Horvitz's principles;
Amershi et al.'s human-AI guidelines) warns that unsolicited help can interrupt as much as it
aids, yet rarely measures that cost directly. Adaptive-interface work optimizes layouts but
leaves the user's sense of control under-examined, and physiological-workload studies pair EEG
with self-report in other settings. **No prior study evaluates a local, behavior-grounded,
notify-first copilot against both a prompted and an unaided condition using interaction logs,
NASA-TLX, and EEG together.** That is our gap.

We built **Adaptive Workspaces**, a fully instrumented browser spreadsheet in which every action
is logged as a structured command. A **deterministic repeat miner** watches the command stream
and counts length-*n* sequences (n = 3–12), **once per sheet**; when a sequence recurs across
**K = 3** sheets it becomes a candidate, and when an occurrence completes the system surfaces a
**proposal card**. A **local** LLM (qwen3:8b, offline) only *names* the routine the miner found —
it never chooses the steps, so a model error can mislabel a tool but never corrupt a sheet. On
accept, a one-click tool re-applies the routine to any sheet, **re-targeting columns by header**.
Design choices trace directly to our Milestone 1 interviews: notify-first for automatic changes,
a repetition threshold before auto-suggesting, row deletion kept manual, and everything local.

In a **within-subjects** study, participants complete matched spreadsheet tasks under **three
conditions — no copilot, prompt-based copilot, and automatic copilot** — with condition order
counterbalanced by Latin square. **We recruit 8–10 participants to analyze at least 7.** Each
participant works three **equivalent seeded workbooks** (same structure and difficulty, different
values; 2 of 6 sheets have shuffled column order), assigned so **no participant sees the same
sheet twice**. A behavioral session runs **~25 minutes**; the EEG subset runs **~60 minutes** with
cap fitting and calibration.

Our **primary measures** are behavioral and self-reported: rubric-scored correctness, completion
time, manual vs. tool step counts, proposal accept/dismiss/remove events, and **NASA-TLX** after
each task pair. As a **preliminary thread**, one teammate runs **EEG** on a **g.tec Unicorn Hybrid Black** —
an 8-channel, 24-bit, 250 Hz headset (fixed montage Fz, C3, Cz, C4, Pz, PO7, Oz, PO8)
streamed and **time-synchronized to copilot events over Lab Streaming Layer**. We compute a
**power-spectral-density workload index — frontal theta power (Fz) ↑ relative to parietal/
occipital alpha power (Pz, PO7, Oz, PO8) ↓** — post-session, normalized per participant to a
**visual, single-letter sequential n-back calibration (0-, 1-, and 2-back with rest)** that
anchors each person's EEG index to known low/medium/high load so it is comparable across people.
Our **dry-electrode pilot did not yet show the expected separation between load levels**, so we
treat EEG as **exploratory** and are moving to wet electrodes for the main study.

We test four hypotheses, separating perceived from neural effects so each stands alone.
**H1 (behavioral):** both copilot conditions reduce completion time and manual step count on
repetitive task segments versus the no-copilot baseline. **H2 (perceived workload):** both copilot
conditions reduce NASA-TLX effort and frustration versus baseline. **H3 (neural, exploratory):**
the sustained EEG workload index is lower under copilot than baseline. **H4 (interruption cost,
exploratory):** the automatic copilot produces a brief, transient *increase* in the EEG workload
index time-locked to proposal onset, even when overall workload is lower. H1–H2 carry the primary
claims; H3–H4 are exploratory while the EEG pipeline matures. We discuss what interaction logs,
subjective workload, and early EEG can and cannot reveal about the real cost of proactive AI help.

---

## Part 3 — Related-work outline (for the final paper, ACM format)

Organize by idea, not paper-by-paper:
1. **Automating repetitive actions / programming by demonstration** — macro learning, PBD.
2. **Mixed-initiative & proactive assistance, incl. interruption cost** — Horvitz (mixed-
   initiative principles); Amershi et al. (Guidelines for Human-AI Interaction).
3. **Adaptive interfaces & user control** — adaptive layouts; the control/predictability tension.
4. **Measuring workload with physiological sensing** — EEG workload indices; EEG + NASA-TLX
   (Duraisamy 2026); EEG stress markers (Al-Shargie 2016); n-back as a workload calibrator.
5. **Generative / prompted UI** — DynaVis-style user-requested elements.
6. **Closing gap paragraph** — none combine local behavior-grounded notify-first proposals with
   logs + NASA-TLX + EEG across prompted vs. proactive vs. unaided; that is our contribution.
