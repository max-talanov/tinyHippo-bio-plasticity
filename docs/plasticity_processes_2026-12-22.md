# The plasticity processes: one list, and which are implemented in tinyCA3

Dec 22, 2026 · Max Talanov

This page lists the 23 plasticity processes of the [upscaling and downscaling model](plasticity_up_down_model_2026-11-06.md):
8 upscaling (U1–U8) and 15 downscaling (D1–D14, with D4 split into a and b). It marks the ones that
[tinyCA3](https://github.com/max-talanov/tinyCA3) already implements. The numbering and timescales are those of
the model document, which also has the mechanisms, equations and sources. The evidence for each process is in
the [literature grades](plasticity_literature_grades_2026-12-07.md).

## The processes overlap in time

![All 23 processes on one logarithmic time axis from 1 ms to 10 years, upscaling in hot colours and downscaling
in cold colours. A bold label marks the fourteen processes implemented in tinyCA3; a filled green circle marks the
twelve that are on in its main runs: U1–U7, D1, D2, D3, D4a and D8. The upscaling chain U1–U7 is covered from milliseconds to a day; of the downscaling processes
depletion (D1), presynaptic A1R inhibition (D2), ripple-triggered depression (D3), calcium-driven LTD (D4a) and tag decay (D8) run, and none of the
slow processes that lower a stored weight over days to months does. An open circle marks D5 and D6, implemented in
tinyCA3 and tested in 5-seed runs but off by default.](figures/plasticity_timescales_tinyCA3.png)

**Figure 1.** All upscaling and downscaling processes on one logarithmic time axis. This is Figure 1 of the
model document, with the same spans, order and colours, plus a bold label for each process implemented in tinyCA3, with a filled circle when it is on in the
main runs and an open circle when it is an option, off by default. D3 is marked since 2026-12-23,
when it was switched on in the main runs; the same day it was made selective, and D2, D5 and D6 were added as
options (open circles). D2 is on in the main runs since 2026-12-28.

Dotted tails mark recurring or extended effects, and the dashed line is the 6 h behavioural window. The bars are
order-of-magnitude summaries, not fitted values. The figure is drawn by `make_fig_plasticity_overview.py`.

No process stands alone in time. From about 10 ms to months, something raises a synapse while something else
lowers it. tinyCA3 covers the upscaling chain from release to replay (U1–U7), which runs from milliseconds to
about a day. On the downscaling side it covers four processes that act within hours: depletion, ripple-triggered
depression, calcium-driven LTD and tag decay. Nothing that acts over days lowers a stored weight in tinyCA3.

## The list

**Table 1.** The 23 processes, upscaling from fastest to slowest and downscaling by onset, as in Tables 1 and 2
of the model document. Two columns give tinyCA3's status:
- **Implemented in tinyCA3:** ✅ coded and tested in tinyCA3 (14 processes), — not in the model;
- **On in main runs:** "on" runs in every main simulation (12); "off (option)" is coded, tested in 5-seed runs
  and switched on by a flag (D5, D6).

The last column gives this repository's status, for comparison. In the "How tinyCA3 implements it" column,
results are colour-coded by protocol, as in Figure 2: 🟩 with replay (the main runs), 🟧 without replay
(`--no-replay`).

| # | Process | Timescale | What it does | Implemented in tinyCA3 | On in main runs | How tinyCA3 implements it | tinyHippo-bio-plasticity (CA1) |
| --- | --- | --- | --- | :---: | :---: | --- | --- |
| U1 | Neurotransmission | ms (AMPA) to 100s of ms (NMDA) | Receptor gating carries each synaptic event | ✅ | on | AMPA and NMDA on every synapse (P1 NMDA/AMPA 0.3) | Running: AMPA, GABA_A; NMDA planned |
| U2 | Short-term facilitation | 10 ms–1 s | Each spike raises the release fraction u | ✅ | on | Tsodyks–Markram on every synapse | Running, verified (`TMSyn`) |
| U3 | Ca²⁺ / kinase cascades | 1 s–5 min | Calcium decides whether a weight update happens | ✅ | on | Abstract calcium c, which jumps at pre- and postsynaptic spikes; potentiation above θ_p = 3. Not computed from the NMDA current | Planned, S4–S5 |
| U4 | AMPAR trafficking, early LTP | 1–30 min; decays over 1–3 h | Receptors added without new protein, fading unless captured | ✅ | on | Early weight T̃ | Planned, S4 |
| U5 | Synaptic tagging and capture | tag lasts under 3 h | A tag is captured if PRPs arrive before it decays | ✅ | on | Tag \|T̃\| > 0.2; one PRP pool per cell; DA and 5-HT open a synthesis window | Planned, S4 |
| U6 | Transcription, late LTP | onset 30–60 min; stable by 4–8 h | The potentiated state stops decaying | ✅ | on | Captured weight z (τ_z = 60 min); weight W = 1 + T̃ + z | Planned, S4 |
| U7 | SWR replay | ripple 40–100 ms; recurs for hours to days | Repeated reactivation drives capture | ✅ | on | SWR trigger cells start replay in the recurrent network. 🟩 with replay vs 🟧 without (D3 + D2 vs D2): X and + end the same (1.56–1.57), the cross-pattern synapses 1.29 vs 1.39, the controls 0.83 vs 1.00, contrast 0.59 vs 0.48 | Planned, S4 (imposed input) |
| U8 | System consolidation | days to years | Memory stops depending on the hippocampus | — |  | | None |
| D1 | Vesicle-pool depletion | 10 ms–10 s | Each release uses up part of the pool | ✅ | on | Resources x in Tsodyks–Markram | Running, verified |
| D3 | SWR-triggered NMDAR depression | ripple; effect lasts hours | Ripples depress inputs that are not replayed | ✅ | on | `downscale.py`, on in the main runs since 2026-12-23: after each replay event, a synapse whose presynaptic cell fired and postsynaptic cell did not has its scale pulled toward 0.75 by 0.2·f(W) per spike, where f falls to 0 at W ≥ 1.5, so captured synapses are spared. 🟩 Control synapses lose ~17% by 8 h, captured ones nothing; 🟧 without replay it never acts and the controls stay at 1.00 ([report](https://github.com/max-talanov/tinyCA3/blob/main/reports/DOWNSCALING_D2_D3_D5_D6_2026-12-23.md)) | Candidate |
| D2 | Presynaptic GPCR inhibition | 50 ms–min; tonic for hours | A1R, GABA_B, mGluR II/III lower release probability | ✅ | on | `--a1r 0.15`, on in the main runs since 2026-12-28 (`--a1r 0` for off): tonic A1R, release probability U of the recurrent synapses × 0.85, normalised to the original U, and the presynaptic calcium step c_pre × 0.85 with it (since 2026-12-25). Weaker tagging at encoding, so every class starts lower; by 8 h X and + and the controls are back where they were, but the cross-pattern synapses X→+ and +→X end lower: 🟧 11% without replay (1.56 → 1.39), 🟩 9% with replay and D3 off, 16% with D3 on (below D3's sparing threshold); stored-pattern replays 79 → 41 (D3 off), 59 → 37 (D3 on) | A1R verified (`TMSynPI`), not in circuit |
| D4a | NMDAR → calcineurin/PP1 LTD | induction s–min | Moderate calcium favours phosphatases: AMPARs removed | ✅ | on | Depression above θ_d = 1.2; a depressed tag can be captured (z → −0.5) | Candidate |
| D4b | Endocannabinoid → CB1 t-LTD | induction s–min | Post-before-pre lowers release via retrograde CB1 | — |  | | Candidate (developmental) |
| D5 | PP1 depotentiation | min–tens of min | LFS soon after induction resets the tag | ✅ | off (option) | `--lfs --d5` (`depression.py`): 1 Hz × 30 pulses onto the X cells 5 min after encoding reset every tag set ≤ 15 min before on their synapses. The X memory is erased (W 1.53 → 1.00); with D3 on it is then downscaled to 0.80 | Candidate |
| D6 | IP3R/calcineurin heterosynaptic depression | min–hours | Potentiation shrinks inactive neighbours | ✅ | off (option) | `--d6 0.5` (`depression.py`): per episode, a cell with ≥ 2 potentiated inputs lowers its silent inputs' tags by 0.5 × the summed potentiation, shared. Captured weights −5 to −13% at η 0.5, −2.5 to −5% at η 0.25; with D3 on, −7 to −20% and −3 to −7% | Candidate |
| D7 | mGluR5 → local-translation LTD | min–1 day | Local Arc translation raises AMPAR endocytosis | — |  | | Deferred |
| D9 | PRP competition | 30 min–8 h | Tagged inputs compete for a finite PRP pool | — |  | (one pool per cell, but capture does not consume it) | Not in the equations yet |
| D10 | GluN2A/2B threshold shift | 30 min–days | Recent activity moves the LTD/LTP crossover | — |  | (θ_p and θ_d are fixed) | Candidate |
| D11 | Homer1a–mGluR5 sleep scaling | hours, each sleep cycle | Sleep removes AMPARs, sparing large synapses | — |  | | Deferred |
| D8 | Constitutive GluA2 endocytosis | under 3 h; weeks for old memory | Without capture, added AMPARs are removed | ✅ | on | Tag relaxation at rate k_rel | Planned, S4 |
| D14 | Proteasome degradation and turnover | hours to weeks | Proteins holding a weight are replaced or degraded | — |  | (z never decays) | Candidate |
| D12 | CaMKIV/TNFα synaptic scaling | hours to days | Firing-rate homeostasis scales all weights | — |  | | Candidate |
| D13 | Complement pruning, Rac1/cofilin | days to months | Weak synapses are removed | — |  | | Deferred |

**Counts.** tinyCA3 implements **14 of the 23** processes and runs **12** of them in its main simulations
(U1–U7, D1, D2, D3, D4a, D8); D5 and D6 are options, off by default. This repository runs 4 (U1, U2,
D1, and D2 as a verified mechanism) and plans 9. The [model comparison](plasticity_model_comparison_2026-12-17.md)
of 2026-12-17 counts 10 for tinyCA3, from before D3 was switched on. With D2, D5 and D6 it implements 14.

## What the list shows

- **tinyCA3 covers the upscaling chain, not the slow downscaling.** It implements 7 of 8 upscaling processes
  but 7 of 15 downscaling ones (5 on, 2 options), and all seven act within hours (D1, D2, D3, D4a, D5, D6, D8).
- **Nothing bounds or erodes a captured weight.** In tinyCA3, z saturates at +1 through its capture equation,
  but it never decays (D14) and never competes for PRPs (D9). Selective D3 lowers only the unstored weights; D5
  can erase a fresh memory, but only within ~15 min of encoding.
- **The four fast downscaling processes compared** (23 December, [report](https://github.com/max-talanov/tinyCA3/blob/main/reports/DOWNSCALING_D2_D3_D5_D6_2026-12-23.md)): selective D3 widens the
  gap between captured and uncaptured weights (0.53 → 0.71), D5 erases the stimulated memory, D6 trims captured
  weights by 5–13% (half that at η 0.25), and D2, with c_pre scaled by release, weakens tagging at encoding and costs the cross-pattern synapses 16% by 8 h when D3 is on ([D2, D5, D6 on top of D3](https://github.com/max-talanov/tinyCA3/blob/main/reports/DOWNSCALING_D2_D5_D6_ON_D3_2026-12-25.md), 25 December).

## With and without replay

![W at 8 h per synapse class with and without replay, STC condition, 5 seeds. Orange bars: no replay events, so
U7 and D3 never act (light: no process, dark: D2). Green bars: with replay (light: no process, middle: D3, dark:
D3 + D2, the main runs). X and + end at 1.54–1.59 in every run. The cross-pattern synapses X→+ and +→X are lowered
by D2 alone (1.56 → 1.39) and further by replay with D3 (1.29). The controls drop below 1 (0.82–0.85) only with
replay and D3.](figures/replay_vs_norep_tinyCA3.png)

**Figure 2.** W at 8 h per synapse class, with and without replay (tinyCA3, layout B, STC condition, 5 seeds;
bars: mean, whiskers: range over seeds). Colour code: 🟧 **orange = no replay** (`--no-replay`; replay U7 and
D3, which acts after replay events, never act); 🟩 **green = replay** (the main protocol, four replay epochs at
0.5, 1.5, 3 and 6 h). Light bars have no fast downscaling process; dark bars have D2 (orange) or D3 + D2 (green),
the current defaults. Drawn by `baseline_fig.py` in tinyCA3 ([report](https://github.com/max-talanov/tinyCA3/blob/main/reports/BASELINE_D3_D2_2026-12-28.md), 28 December).

| W at 8 h | X, + | X→+, +→X | controls (=, ‖, none) | capture contrast |
| --- | :---: | :---: | :---: | :---: |
| 🟧 no replay, no process | 1.59 | 1.56 | 1.00 | 0.57 |
| 🟧 no replay, D2 | 1.57 | 1.39 | 1.00 | 0.48 |
| 🟩 replay, no process | 1.54–1.55 | 1.53 | 1.00 | 0.53 |
| 🟩 replay, D3 | 1.56 | 1.54 | 0.82–0.85 | 0.71 |
| 🟩 replay, D3 + D2 (main runs) | 1.56–1.57 | 1.29 | 0.82–0.85 | 0.59 |

- **D2 acts at encoding, so it needs no replay.** Without replay, it lowers the cross-pattern synapses by 11%,
  and X, + and the controls end where they started.
- **D3 needs replay.** Without replay events, the controls stay at 1.0. With replay, D3 brings them to
  0.82–0.85 and takes the cross-pattern synapses that D2 left below W_max = 1.5 a further step down.
- **Replay plus D3 is what separates captured from uncaptured weights.** With D3 + D2, replay raises the capture
  contrast from 0.48 to 0.59. Without either process, replay slightly lowered it (0.57 → 0.53).

## Sources

- **Processes, timescales and equations:** [plasticity_up_down_model_2026-11-06.md](plasticity_up_down_model_2026-11-06.md).
- **Process counts:** [plasticity_model_comparison_2026-12-17.md](plasticity_model_comparison_2026-12-17.md).
- **tinyCA3 status:** read from its code on 22 December 2026; D3, D2, D5 and D6 updated on 23–28 December, in
  [max-talanov/tinyCA3](https://github.com/max-talanov/tinyCA3): `neuron/TMExp2SynNMDA_STC.mod` (calcium, tag,
  capture), `stc.py` (PRP pool and neuromodulator gate), `downscale.py` (D3), `circuit.py`
  (`set_release_scale`, D2) and `depression.py` (D5, D6).
- **The marked sets** are `TINYCA3_RUNNING` and `TINYCA3_BENCH` in `make_fig_plasticity_overview.py`.
