# The plasticity processes: one list, and which run in tinyCA3

Dec 22, 2026 · Max Talanov

This page lists the 23 plasticity processes of the [upscaling and downscaling model](plasticity_up_down_model_2026-11-06.md):
8 upscaling (U1–U8) and 15 downscaling (D1–D14, with D4 split into a and b). It marks the ones that
[tinyCA3](https://github.com/max-talanov/tinyCA3) already implements. The numbering and timescales are those of
the model document, which also has the mechanisms, equations and sources. The evidence for each process is in
the [literature grades](plasticity_literature_grades_2026-12-07.md).

## The processes overlap in time

![All 23 processes on one logarithmic time axis from 1 ms to 10 years, upscaling in hot colours and downscaling
in cold colours. A filled green circle and a bold label mark the eleven processes that run in tinyCA3: U1–U7, D1,
D3, D4a and D8. The upscaling chain U1–U7 is covered from milliseconds to a day; of the downscaling processes
depletion (D1), ripple-triggered depression (D3), calcium-driven LTD (D4a) and tag decay (D8) run, and none of the
slow processes that lower a stored weight over days to months does.](figures/plasticity_timescales_tinyCA3.png)

**Figure 1.** All upscaling and downscaling processes on one logarithmic time axis. This is Figure 1 of the
model document, with the same spans, order and colours, plus a filled circle and a bold label for each process that runs in tinyCA3. D3 is marked since 2026-12-23,
when it was switched on in the main runs.

Dotted tails mark recurring or extended effects, and the dashed line is the 6 h behavioural window. The bars are
order-of-magnitude summaries, not fitted values. The figure is drawn by `make_fig_plasticity_overview.py`.

No process stands alone in time. From about 10 ms to months, something raises a synapse while something else
lowers it. tinyCA3 covers the upscaling chain from release to replay (U1–U7), which runs from milliseconds to
about a day. On the downscaling side it covers four processes that act within hours: depletion, ripple-triggered
depression, calcium-driven LTD and tag decay. Nothing that acts over days lowers a stored weight in tinyCA3.

## The list

**Table 1.** The 23 processes, upscaling from fastest to slowest and downscaling by onset, as in Tables 1 and 2
of the model document. The tinyCA3 column uses:
- ✅ running in the main simulations;
- — not in the model.

The last column gives this repository's status, for comparison.

| # | Process | Timescale | What it does | tinyCA3 | How tinyCA3 implements it | tinyHippo-bio-plasticity (CA1) |
| --- | --- | --- | --- | :---: | --- | --- |
| U1 | Neurotransmission | ms (AMPA) to 100s of ms (NMDA) | Receptor gating carries each synaptic event | ✅ | AMPA and NMDA on every synapse (P1 NMDA/AMPA 0.3) | Running: AMPA, GABA_A; NMDA planned |
| U2 | Short-term facilitation | 10 ms–1 s | Each spike raises the release fraction u | ✅ | Tsodyks–Markram on every synapse | Running, verified (`TMSyn`) |
| U3 | Ca²⁺ / kinase cascades | 1 s–5 min | Calcium decides whether a weight update happens | ✅ | Abstract calcium c, which jumps at pre- and postsynaptic spikes; potentiation above θ_p = 3. Not computed from the NMDA current | Planned, S4–S5 |
| U4 | AMPAR trafficking, early LTP | 1–30 min; decays over 1–3 h | Receptors added without new protein, fading unless captured | ✅ | Early weight T̃ | Planned, S4 |
| U5 | Synaptic tagging and capture | tag lasts under 3 h | A tag is captured if PRPs arrive before it decays | ✅ | Tag \|T̃\| > 0.2; one PRP pool per cell; DA and 5-HT open a synthesis window | Planned, S4 |
| U6 | Transcription, late LTP | onset 30–60 min; stable by 4–8 h | The potentiated state stops decaying | ✅ | Captured weight z (τ_z = 60 min); weight W = 1 + T̃ + z | Planned, S4 |
| U7 | SWR replay | ripple 40–100 ms; recurs for hours to days | Repeated reactivation drives capture | ✅ | SWR trigger cells start replay in the recurrent network | Planned, S4 (imposed input) |
| U8 | System consolidation | days to years | Memory stops depending on the hippocampus | — | | None |
| D1 | Vesicle-pool depletion | 10 ms–10 s | Each release uses up part of the pool | ✅ | Resources x in Tsodyks–Markram | Running, verified |
| D3 | SWR-triggered NMDAR depression | ripple; effect lasts hours | Ripples depress inputs that are not replayed | ✅ | `downscale.py`, on in the main runs since 2026-12-23: after each replay event, a synapse whose presynaptic cell fired and postsynaptic cell did not is scaled by (1 − 0.1) per spike, floor 0.75. In practice it scales every class down by about 15%, captured ones included ([report](https://github.com/max-talanov/tinyCA3/blob/main/reports/D3_REPLAY_DOWNSCALING_2026-12-23.md)) | Candidate |
| D2 | Presynaptic GPCR inhibition | 50 ms–min; tonic for hours | A1R, GABA_B, mGluR II/III lower release probability | — | (its 5-HT1A is Gi-coupled but postsynaptic, through GIRK) | A1R verified (`TMSynPI`), not in circuit |
| D4a | NMDAR → calcineurin/PP1 LTD | induction s–min | Moderate calcium favours phosphatases: AMPARs removed | ✅ | Depression above θ_d = 1.2; a depressed tag can be captured (z → −0.5) | Candidate |
| D4b | Endocannabinoid → CB1 t-LTD | induction s–min | Post-before-pre lowers release via retrograde CB1 | — | | Candidate (developmental) |
| D5 | PP1 depotentiation | min–tens of min | LFS soon after induction resets the tag | — | | Candidate |
| D6 | IP3R/calcineurin heterosynaptic depression | min–hours | Potentiation shrinks inactive neighbours | — | (calcium is per synapse and does not spread) | Candidate |
| D7 | mGluR5 → local-translation LTD | min–1 day | Local Arc translation raises AMPAR endocytosis | — | | Deferred |
| D9 | PRP competition | 30 min–8 h | Tagged inputs compete for a finite PRP pool | — | (one pool per cell, but capture does not consume it) | Not in the equations yet |
| D10 | GluN2A/2B threshold shift | 30 min–days | Recent activity moves the LTD/LTP crossover | — | (θ_p and θ_d are fixed) | Candidate |
| D11 | Homer1a–mGluR5 sleep scaling | hours, each sleep cycle | Sleep removes AMPARs, sparing large synapses | — | | Deferred |
| D8 | Constitutive GluA2 endocytosis | under 3 h; weeks for old memory | Without capture, added AMPARs are removed | ✅ | Tag relaxation at rate k_rel | Planned, S4 |
| D14 | Proteasome degradation and turnover | hours to weeks | Proteins holding a weight are replaced or degraded | — | (z never decays) | Candidate |
| D12 | CaMKIV/TNFα synaptic scaling | hours to days | Firing-rate homeostasis scales all weights | — | | Candidate |
| D13 | Complement pruning, Rac1/cofilin | days to months | Weak synapses are removed | — | | Deferred |

**Counts.** tinyCA3 runs **11 of the 23** processes (U1–U7, D1, D3, D4a, D8). This repository runs 4 (U1, U2,
D1, and D2 as a verified mechanism) and plans 9. The [model comparison](plasticity_model_comparison_2026-12-17.md)
of 2026-12-17 counts 10 for tinyCA3, from before D3 was switched on.

## What the list shows

- **tinyCA3 covers the upscaling chain, not the slow downscaling.** It runs 7 of 8 upscaling processes but 4 of
  15 downscaling ones, and those four act within hours (D1, D3, D4a, D8).
- **Nothing bounds or erodes a captured weight.** In tinyCA3, z saturates at +1 through its capture equation,
  but it never decays (D14) and never competes for PRPs (D9). D3 scales transmission down, but by the same
  fraction in every class, so it lowers stored and unstored weights alike rather than selecting between them.
- **The next step for tinyCA3's downscaling** is to make D3 selective, sparing captured synapses, as phase 2 of
  its replay plasticity plan proposes. The alternative is D6, the heterosynaptic change that the comparison
  report names as the one Li 2016 has and tinyCA3 lacks.

## Sources

- **Processes, timescales and equations:** [plasticity_up_down_model_2026-11-06.md](plasticity_up_down_model_2026-11-06.md).
- **Process counts:** [plasticity_model_comparison_2026-12-17.md](plasticity_model_comparison_2026-12-17.md).
- **tinyCA3 status:** read from its code on 22 December 2026; D3 updated on 23 December, in
  [max-talanov/tinyCA3](https://github.com/max-talanov/tinyCA3): `neuron/TMExp2SynNMDA_STC.mod` (calcium, tag,
  capture), `stc.py` (PRP pool and neuromodulator gate) and `downscale.py` (D3).
- **The marked sets** are `TINYCA3_RUNNING` and `TINYCA3_BENCH` in `make_fig_plasticity_overview.py`.
