# This project against the most bio-plausible plasticity models and Michele Migliore's recent work

Dec 17, 2026 · Max Talanov · Moved out of [the literature grades report](plasticity_literature_grades_2026-12-07.md), where it was added on Dec 15, 2026, and extended from the two level-10 models to the five highest positions of Table 3a · Khan 2023 added after a full-text check · Models on Izhikevich point neurons excluded (Arslan 2026) · Table 1 restricted to models with a neuron (Chindemi 2022, Ecker 2025 and Li 2016 added); models without a neuron moved to Table 1b · Updated Dec 28, 2026: recurrent wiring and memory storage compared with the CA1 network of Migliore's group (Table 2a)

## What this report compares

This project has two parts:

- **tinyHippo-bio-plasticity**: the specification graded in the literature report ([source document](https://github.com/max-talanov/tinyHippo-bio-plasticity/blob/main/docs/plasticity_up_down_model_2026-11-06.md)). It is one CA1 pyramidal cell with three interneurons in NEURON. Only short-term plasticity runs today. Tag and capture (S4–S6) are specified but not built.
- **[tinyCA3](https://github.com/max-talanov/tinyCA3)**: it carries the same three levels (release, tag, stored weight) into a small CA3 recurrent network and runs them.

The project is compared with two groups of work:

- **The five most bio-plausible models that have a neuron** (Table 3a of the literature report): [Rodrigues et al. 2023](https://pubmed.ncbi.nlm.nih.gov/37589251/) and [Mäki-Marttunen et al. 2020](https://pubmed.ncbi.nlm.nih.gov/32729828/) at level 10, [Chindemi et al. 2022](https://pubmed.ncbi.nlm.nih.gov/35650191/) and [Ecker et al. 2025](https://pubmed.ncbi.nlm.nih.gov/40608402/) at level 5, and [Li, Kulvicius & Tetzlaff 2016](https://pubmed.ncbi.nlm.nih.gov/27560350/) at level 4 (Table 1). Only models with a neuron are compared, because this project is built from neurons. Within a level, Table 3a ranks models by the number of processes, so Li 2016 (7) comes before [Kastellakis 2016](https://pmc.ncbi.nlm.nih.gov/articles/PMC5149530/) (5). Li 2016 uses a point neuron and is marked 🟥. Models whose plasticity runs on Izhikevich point neurons are excluded as not bio-plausible enough; this removes [Arslan et al. 2026](https://pubmed.ncbi.nlm.nih.gov/42331308/), at level 8.
- **High-ranking models without a neuron** (Table 1b), kept as molecular references: [Graupner & Brunel 2007](https://pubmed.ncbi.nlm.nih.gov/18052535/), [Antunes & Simoes-de-Souza 2018](https://pubmed.ncbi.nlm.nih.gov/29985438/) and [Khan, Kulasiri & Samarasinghe 2023](https://pubmed.ncbi.nlm.nih.gov/36279957/) at level 7, and [Smolen, Baxter & Byrne 2012](https://pubmed.ncbi.nlm.nih.gov/22876169/) at level 6. The Khan 2023 article is paywalled; we read its model in Chapter 3 of the first author's thesis and in a companion methods paper (see Sources). The full text gives it 3 processes, not the 4 its abstract suggested: its calcium is imposed, so it does not count for U1. That takes it out of Tables 3 and 3a of the literature report, which list models with 4 or more.
- **Michele Migliore's recent work** (2025–2026).

The project's entries come from its documents and code on 15 December 2026. Its process counts use the same rules as Table 3 of the literature report, applied by us to our own models. They are a self-assessment, not a published result.

**Table 0.** Bio-plausibility scale, in short (full definitions in the literature report). Colour runs from red, least bio-plausible, to green, most bio-plausible: 🟥 0–1, 🟧 2–3, 🟨 4–6, 🟩 7–10.

| Level | Meaning |
| --- | --- |
| 🟥 0 | Phenomenological rule on one weight, rate or binary units |
| 🟥 1 | Spike-based rule on point neurons |
| 🟧 2 | Rule plus abstract slow variables |
| 🟧 3 | Calcium rule with no enzymes |
| 🟨 4 | Calcium rule with abstract tags and PRPs |
| 🟨 5 | Calcium from receptor and channel currents in multicompartment Hodgkin–Huxley cells |
| 🟨 6 | Lumped biochemistry |
| 🟩 7 | Mass-action network at a synapse only |
| 🟩 8 | Network coupled to a spiking point neuron |
| 🟩 9 | Deterministic network with a compartmental neuron |
| 🟩 10 | Stochastic or spatial network with a compartmental neuron |

## The most bio-plausible models against this project

**Table 1.** The five most bio-plausible models of Table 3a that have a neuron (Izhikevich models excluded) against this project. 🟧 **None** marks a feature the model lacks; 🟥 marks a point neuron. Process counts use the bio-plausibility colours: 🟥 0–1, 🟧 2–3, 🟨 4–6, 🟩 7–10. The table is wider than the page: scroll it sideways.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [Rodrigues et al. 2023](https://pubmed.ncbi.nlm.nih.gov/37589251/)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [Mäki-Marttunen et al. 2020](https://pubmed.ncbi.nlm.nih.gov/32729828/)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [Chindemi et al. 2022](https://pubmed.ncbi.nlm.nih.gov/35650191/)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [Ecker et al. 2025](https://pubmed.ncbi.nlm.nih.gov/40608402/)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [Li, Kulvicius & Tetzlaff 2016](https://pubmed.ncbi.nlm.nih.gov/27560350/)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | tinyHippo-bio-plasticity<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | tinyCA3<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Region and synapse | CA3→CA1 (Schaffer collateral) spine | Neocortex, layer 2/3 pyramidal cell; data from visual and other cortical areas | Neocortex (rat somatosensory): pyramidal-to-pyramidal connections of several types, sampled from a microcircuit model | Neocortex: seven-column subvolume of rat somatosensory cortex with thalamic input | Generic synapses; protocols from hippocampal slice experiments on early and late LTP and LTD | CA1 pyramidal cell, Schaffer collateral input, with PV basket, bistratified and O-LM interneurons | CA3 recurrent collaterals (all-to-all, 600 synapses) |
| Neuron | Two compartments (soma and dendrite) plus a spine; Hodgkin–Huxley channels, stochastic | Multicompartment layer 2/3 pyramidal cell (Markram et al. 2015) | Detailed multicompartment pyramidal cells with Hodgkin–Huxley channels | Detailed multicompartment cells with Hodgkin–Huxley channels | 🟥 MAT point neuron; synapses placed along a dendritic branch for the heterosynaptic runs | Bezaire et al. 2016 cells, calibrated at 34 °C | Pyramidal cell with soma, dendrite and axon and Bezaire channels; Bezaire basket cells |
| Network | 🟧 **None** | 🟧 **None** | 🟧 **None**: connected pairs taken from a microcircuit model, stimulated as in slice protocols | 211,712 neurons and 312 million plastic synapses | 🟧 **None**: one neuron with a few synapses | Four cells and 11 projections, pilot only | 72 cells: 25 pyramidal, 25 basket, EC and DG inputs, SWR trigger cells |
| Release | Stochastic vesicle release from docked and reserve pools | Not modelled; calcium inputs are imposed | Stochastic release with vesicle depletion | Stochastic Tsodyks–Markram release; long-term change also updates the release probability U_SE | Not modelled | Tsodyks–Markram STP, verified to 8e-14; A1R and GABA_B presynaptic inhibition | Tsodyks–Markram STP on every synapse |
| Induction signal | Calcium from stochastic AMPA, NMDA (GluN2A, GluN2B) and VGCC (R, T, L) channels, with backpropagating action potentials | NMDAR calcium flux computed in the multicompartment cell, then fed to the biochemical model | Calcium in each spine from NMDARs and voltage-gated calcium channels, integrated over time | The Chindemi 2022 calcium rule, run under in vivo-like conditions | Calcium that jumps at pre- and postsynaptic spikes, plus calcium spreading from neighbouring synapses | Planned: an abstract segment signal through an NMDAR-like sigmoid (Eq. 2), no calcium yet | Abstract calcium that jumps at each pre- and postsynaptic spike ([Luboeinski & Tetzlaff 2021](https://doi.org/10.1038/s42003-021-01778-y)); not computed from the NMDA current |
| Enzymes and molecules | CaMKII and calcineurin | CaMKII, PKA, PKC, calcineurin and PP1, with β-adrenergic, cholinergic and mGluR inputs | 🟧 **None**: calcium rule with no named enzymes | 🟧 **None**: calcium rule with no named enzymes | 🟧 **None**: calcium rule with abstract tags and proteins | 🟧 **None** | 🟧 **None** |
| Weight readout | Geometric readout of the joint CaMKII–calcineurin trajectory into a stochastic LTP/LTD switch | GluA1 and GluA2 subunit counts, assembled into AMPAR tetramers | Bistable efficacy ρ that changes both the AMPAR conductance and the release probability | Bistable efficacy ρ that sets the AMPAR conductance and U_SE | Early-phase weight plus late-phase weight | Planned: base weight plus tag plus captured weight (Eq. 18) | W = 1 + T + z: early weight T and captured weight z |
| Time covered | Milliseconds to about one minute of induction | Induction protocols with neuromodulator pulses of minutes | Induction protocols and about 40 minutes after | 10 minutes of stimulation; most changes in the first 1–2 minutes | Minutes to more than 8 hours | Milliseconds to seconds today; hours planned | Milliseconds to 8 hours, in real time |
| Tag, PRPs and late phase | 🟧 **None** | 🟧 **None** (no protein synthesis) | 🟧 **None** | 🟧 **None** | Tags and protein synthesis; early changes captured into late LTP and LTD | Planned (S4) | Tags, one PRP pool per cell, capture into z; DA and 5-HT open a synthesis window |
| Heterosynaptic change | 🟧 **None** | 🟧 **None** | 🟧 **None** | 🟧 **None** | Calcium spreading to neighbouring synapses induces and consolidates heterosynaptic change within a few micrometres | 🟧 **None** | 🟧 **None** |
| Replay and sleep | 🟧 **None** | 🟧 **None** | 🟧 **None** | 🟧 **None** | 🟧 **None** | Imposed input, planned | SWR-triggered replay through the CA3 → EC loop; replay depresses through the calcium rule; sleep downscaling on a test bench |
| Validation | Nine published ex vivo experiments with one parameter set, including age, temperature and external calcium and magnesium | Neuromodulator-gated STDP in visual cortex; fitted to data from several cortical areas | One parameter set fitted to two L5 datasets, then tested on held-out datasets of other pyramidal-cell types | Uses the rule fitted in Chindemi 2022; compares it with an STDP rule in the same network | Qualitative: reproduces homosynaptic early- and late-phase experiments; predicts heterosynaptic change | Closed-form checks of each mechanism; cells fitted to Bezaire targets | Numpy reference of the STC equations; pilot runs over 5 seeds |
| Processes of the 23 | 🟨 5: U1, U2, U3, D1, D4a | 🟨 4: U1, U3, U4, D7 | 🟨 5: U1, U2, U3, D1, D4a | 🟨 5: U1, U2, U3, D1, D4a | 🟩 7: U3, U4, U5, U6, D4a, D6, D8 | Running: 🟨 4 (U1, U2, D1, D2); with S4–S6: 🟩 9 (adds U3–U7) | 🟩 10: U1–U7, D1, D4a, D8 |
| Bio-plausibility level | 🟩 10 | 🟩 10 | 🟨 5 | 🟨 5 | 🟨 4 | No long-term rule yet; S4 as planned about 🟧 3, and 🟨 5 once the segment signal reads NMDAR calcium (Limit 1 of the source document) | 🟨 4: calcium rule with abstract tags and PRPs, on compartmental cells |
| Software | Julia (Catalyst.jl) | NeuroRD and NEURON RxD | NEURON (Blue Brain tools) | NEURON and CoreNEURON through Neurodamus (Blue Brain) | Not checked | NEURON | NEURON, with offline numpy integration between spiking blocks |

**What the five models have that this project lacks.**

- **Calcium from currents.** Rodrigues 2023, Mäki-Marttunen 2020, Chindemi 2022 and Ecker 2025 compute calcium from NMDA receptors in compartmental cells, and all but Mäki-Marttunen 2020 also from voltage-gated calcium channels. In tinyCA3, as in Li 2016, calcium jumps by a fixed amount at each spike, so dendritic voltage does not change it, although the cells have the Bezaire channels that could supply it.
- **Biochemistry.** Rodrigues 2023 (CaMKII and calcineurin) and Mäki-Marttunen 2020 (CaMKII, PKA, PKC, calcineurin and PP1) produce plasticity from named enzymes. Chindemi 2022, Ecker 2025 and Li 2016 use calcium rules, like tinyCA3.
- **Noise.** Rodrigues 2023, Chindemi 2022 and Ecker 2025 release vesicles stochastically, and Rodrigues 2023 shows that noise changes the outcome of some protocols. This project is deterministic.
- **Validation over many protocols.** Rodrigues 2023 fits nine ex vivo experiments with one parameter set. Chindemi 2022 fits two datasets and predicts held-out datasets of other pyramidal-cell types. This project has not yet compared its induction to any LTP or LTD protocol.
- **Release and weight together.** In Chindemi 2022 and Ecker 2025 one efficacy variable changes both the AMPAR conductance and the release probability, so short- and long-term plasticity are coupled. In tinyCA3 the stored weight scales the conductance only.
- **Scale.** Ecker 2025 runs its rule in 211,712 detailed neurons. tinyCA3 has 72 cells.

**What this project has that they lack.**

- **Time.** Rodrigues 2023 and Mäki-Marttunen 2020 stop at induction, Chindemi 2022 follows about 40 minutes after it and Ecker 2025 runs 10 minutes. Li 2016 reaches more than 8 hours, on one point neuron. tinyCA3 runs tags, PRPs and capture over 8 hours in real time, in a network of compartmental cells.
- **Tag and capture in cells with ion channels.** Only Li 2016 has tags and PRPs, and its neuron is a point neuron. None of the five has tags and PRPs in compartmental cells, as tinyCA3 does.
- **Neuromodulation and replay.** None of the five has neuromodulated PRP synthesis or replay. In tinyCA3, DA and 5-HT gate PRP synthesis, and replay acts on tags.
- **Breadth.** tinyCA3 has 10 of the 23 processes; the five have 4–7.

**What each of the five offers this project.**

- **Rodrigues 2023** models the same synapse as tinyHippo-bio-plasticity (Schaffer collateral to CA1). Its calcium sources and its CaMKII–calcineurin readout could replace the calcium rule, and its nine protocols could test the result.
- **Mäki-Marttunen 2020** shows how neuromodulators act through PKA and PKC on induction. tinyCA3 uses DA and 5-HT only on PRP synthesis.
- **Chindemi 2022** has the rule closest to the one tinyCA3 needs next: a calcium-threshold rule like the one tinyCA3 uses, but with calcium computed from NMDARs and voltage-gated calcium channels in each spine, and a procedure for fitting it to several connection types.
- **Ecker 2025** shows that the same rule works in a large network under in vivo-like conditions. Its coupling of long-term change to the release probability could be applied to the Tsodyks–Markram synapses of tinyCA3.
- **Li 2016** is the origin of the rule family tinyCA3 uses ([Luboeinski & Tetzlaff 2021](https://doi.org/10.1038/s42003-021-01778-y) build on it). Its calcium spreading between neighbouring synapses gives heterosynaptic change that is then captured (D6), which tinyCA3 does not have.

**How to close the gap.** Two steps take this project up the scale:

1. Compute calcium from the NMDA current, and later from VGCCs, in the Bezaire compartments, as Chindemi 2022 does. This reaches level 5.
2. Drive a CaMKII–calcineurin pair from that calcium and set the tag from their readout, as in Rodrigues 2023. This reaches level 9, or 10 with stochastic or spatial biochemistry.

Each step would be tested against the nine protocols of Rodrigues 2023 and the datasets of Chindemi 2022. The cost of biochemistry at 600 synapses over 8 hours has not been estimated. A deterministic, lumped version at each synapse, as in Smolen 2012 or Khan 2023 (Table 1b), may be needed for tinyCA3.

### Molecular models without a neuron

Four models rank above Chindemi 2022 on the scale but have no neuron: their calcium or stimulus is imposed, or comes from spike times without a membrane. Since this project is built from neurons, they are not compared with it, but they are kept here as molecular references for the tag, the PRP and the stored state.

**Table 1b.** High-ranking models without a neuron. 🟧 **None** marks a feature the model lacks. The table is wider than the page: scroll it sideways.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [Graupner & Brunel 2007](https://pubmed.ncbi.nlm.nih.gov/18052535/)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [Antunes & Simoes-de-Souza 2018](https://pubmed.ncbi.nlm.nih.gov/29985438/)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [Smolen, Baxter & Byrne 2012](https://pubmed.ncbi.nlm.nih.gov/22876169/)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [Khan, Kulasiri & Samarasinghe 2023](https://pubmed.ncbi.nlm.nih.gov/36279957/)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| --- | --- | --- | --- | --- |
| Region and synapse | Generic synapse; STDP protocols from hippocampal and cortical experiments | Dendritic segment with 5 spines; motivated by CA3→CA1 synapses | CA3→CA1 synapses: two synapses and their shared dendrite | One CA1 dendritic spine |
| Neuron | 🟧 **None** | 🟧 **None**; no electrical activity | 🟧 **None**: synapse and dendrite compartments | 🟧 **None**; one well-mixed spine with cytoplasm and nucleus compartments |
| Network | 🟧 **None**: one synapse | 🟧 **None**: 5 neighbouring spines | 🟧 **None**: two synapses sharing a dendrite | 🟧 **None**: one spine |
| Release | Not modelled; short-term depression named only as an unpublished extension | Not modelled | Not modelled | Not modelled |
| Induction signal | Calcium transients from presynaptic spikes (NMDAR) and backpropagating spikes, summed supralinearly; no neuron | Changes of AMPAR phosphorylation and trafficking rates set LTP and LTD; no calcium | Strong or weak tetanus and low-frequency stimulation, imposed as time courses of Ca²⁺-driven kinase and phosphatase activity; no NMDAR kinetics, so no STDP (as the authors state) | Imposed calcium: three square pulses of 12 µM for 3 s, 5 min apart, said to represent NMDAR influx; no receptor modelled |
| Enzymes and molecules | Six-subunit CaMKII holoenzyme, PP1, inhibitor-1, PKA and calcineurin | AMPARs in the membrane, endosomes and the PSD, moving by exocytosis, endocytosis and lateral diffusion (MCell particles) | CaMKII, ERK, a Ca²⁺-dependent phosphatase and PKMζ with its synthesis; reactions lumped into Hill functions | CaM, CaMKII, calcineurin, inhibitor-1, PP1, cAMP–PKA, Raf–MAPKK–MAPK (synaptic, somatic and nuclear), CaMKII–F-actin; 83 species, 61 reactions |
| Weight readout | Bistable UP and DOWN states of CaMKII phosphorylation | Number of AMPARs in each PSD | Phosphorylated AMPARs incorporated into the synapse, maintained by PKMζ | Synaptic strength W grows with the product of the tag and the gene product |
| Time covered | One STDP protocol (60 pairs at 1 Hz) and the stable states after it | The first minutes of LTP and LTD | Minutes of induction to 3 days of maintenance | 25 minutes (1500 s) |
| Tag, PRPs and late phase | 🟧 **None**; bistability stores the change | 🟧 **None** | LTP and LTD tags; dendritic PKMζ synthesis captured by tagged synapses; cross capture | Four tag candidates (CaMKII, PKA, MAPK, CaMKII–F-actin) multiplied into one tag; a gene product from PKA- and MAPK-driven transcription factors; protein-synthesis block tested |
| Heterosynaptic change | 🟧 **None** | Neighbouring spines lose AMPARs when others gain them | Cross capture between the two synapses only | 🟧 **None** |
| Replay and sleep | 🟧 **None** | 🟧 **None** | 🟧 **None** | 🟧 **None** |
| Validation | Qualitative: STDP and presynaptic stimulation protocols | Qualitative: compared with control runs, no fit to data | Qualitative: tagging and capture, cross capture, LTD, and PKMζ and CaMKII inhibition; stochastic runs show both stable states last 3 days | Qualitative: tag time courses against published data; PP1 and protein-synthesis-block runs; no fit |
| Processes of the 23 | 🟨 4: U1, U3, D4a, D5 | 🟨 4: U4, D4a, D6, D8 | 🟨 5: U3, U4, U5, U6, D4a | 🟧 3: U3, U5, U6 |
| Bio-plausibility level | 🟩 7 | 🟩 7 | 🟨 6 | 🟩 7 |
| Software | Not checked | CellBlender and MCell | Not checked; ODEs (Euler and Runge–Kutta) and Gillespie simulation | Virtual Cell (VCell); SBML code shared |

## Michele Migliore's recent work against this project

We searched PubMed and Europe PMC (preprints included) for Michele Migliore's papers of 2025–2026 and read the three closest to this project in full:

- **[Fiasconaro, Arenare, Migliore & Migliore 2026](https://doi.org/10.21203/rs.3.rs-11597553/v1)**, his latest: a Research Square preprint of 24 November 2026, not yet peer-reviewed.
- **[Librizzi et al. 2026](https://pubmed.ncbi.nlm.nih.gov/42889214/)**: his latest with long-term plasticity.
- **[Manara, Mele & Migliore 2025](https://pubmed.ncbi.nlm.nih.gov/40998967/)**: dopamine and plasticity in a CA1 pyramidal cell.

Other 2026 papers with him as co-author have no synaptic plasticity: a web tool for point-neuron circuits (Ali et al. 2026, *Sci Rep*) and two bioRxiv preprints, on the axon initial segment and on model degeneracy. None of the three papers below was in the search behind the literature report. By the rules of its Table 3 they would have 3, 3 and 2 processes, so none would enter that table, and they are not added to its counts.

**Table 2.** Michele Migliore's recent work against this project. 🟧 **None** marks a feature the model lacks. The table is wider than the page: scroll it sideways.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [Fiasconaro 2026](https://doi.org/10.21203/rs.3.rs-11597553/v1) (preprint)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [Librizzi 2026](https://pubmed.ncbi.nlm.nih.gov/42889214/)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [Manara 2025](https://pubmed.ncbi.nlm.nih.gov/40998967/)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | tinyHippo-bio-plasticity<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | tinyCA3<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| --- | --- | --- | --- | --- | --- |
| Question | How many co-active synapses fire each principal cell along EC → DG → CA3 → CA1 | Whether blocking GluN2B in part restores memory storage and recall in early Alzheimer's disease | Why lower dopamine prevents LTP although it raises CA1 excitability | Upscaling and downscaling at a CA1 synapse; tag and capture | Tag and capture with replay in a CA3 recurrent network |
| Cells | Morphologically detailed granule cell, CA3 pyramidal cell (after Hemond) and CA1 pyramidal cell, with many channel types; three CA3 firing types | 100 CA1 pyramidal cells with 15 compartments each, and basket, axo-axonic, bistratified and O-LM interneurons ([Bianchi et al. 2014](https://modeldb.science/151126)) | One reconstructed rat CA1 pyramidal cell; Na, KDR, KA, Ih, Ca and BK/SK channels | Bezaire et al. 2016 CA1 cells | Bezaire channels in a soma–dendrite–axon pyramidal cell; Bezaire basket cells |
| Network | 🟧 **None**: single presynaptic–postsynaptic pairs, no inhibition | CA1 network; CA3, EC and septum as spike sources | 🟧 **None** | Four cells, pilot | 72 cells with a CA3 → EC → DG → CA3 loop |
| Short-term plasticity | Tsodyks–Markram, fitted per stage (EC→DG, mossy fibre, Schaffer collateral) | Not stated | 🟧 **None** | Tsodyks–Markram, verified | Tsodyks–Markram on every synapse |
| Long-term rule | 🟧 **None** | Rule driven by GluN2B (LTP) and GluN2A (LTD) NMDAR currents and voltage (Dainauskas et al. 2023), on CA3→CA1 synapses only | Instantaneous STDP update; the authors state that it leaves out the biochemistry to keep network use affordable | Planned: segment signal, tag, PRP pool, capture | Two-threshold calcium rule with tags, PRP pools and capture |
| Tag, PRPs, replay | 🟧 **None** | 🟧 **None**; recall is pattern completion within a theta cycle | 🟧 **None** | Planned | Yes |
| Neuromodulation | 🟧 **None** | 🟧 **None** | Static dopamine level acting on KA, SK and BK channels | 🟧 **None** | DA and 5-HT open a PRP synthesis window |
| Processes of the 23 | 🟧 3: U1, U2, D1 | 🟧 3: U1, U3, D4a | 🟧 2: U1, U3 | Running 🟨 4; planned 🟩 9 | 🟩 10 |
| Bio-plausibility level | No long-term rule | 🟨 about 5: the rule reads NMDAR subunit currents in compartmental cells, not calcium | 🟥 1 | No long-term rule yet; planned about 🟧 3 | 🟨 4 |
| Code | ModelDB 2041699 | Built on ModelDB 151126 | ModelDB and EBRAINS-Italy, announced | GitHub | GitHub |

**Recurrent excitation and where the memory is stored.**

The storage-and-recall network of Migliore's group is the CA1 microcircuit of [Bianchi et al. 2014](https://pubmed.ncbi.nlm.nih.gov/24123649/), which Librizzi 2026 reuses. It is not organised by bidirectional excitatory projections between pyramidal cells; tinyCA3 is.

**Table 2a.** Pyramidal-to-pyramidal (PC→PC) wiring and memory storage. The first column is read from the published [model code](https://github.com/ModelDBRepository/151126) of Bianchi 2014.

| | CA1 network (Bianchi 2014) | tinyCA3 |
| --- | --- | --- |
| Pyramidal cells | 100 | 25 |
| PC→PC wiring | Each cell receives 1 input from another, randomly chosen cell | All-to-all, in both directions |
| PC→PC connections | 100 of 9,900 possible (about 1%) | 600 of 600 |
| Bidirectional pairs | Only by chance: about 0.5 expected in the whole network | Every pair |
| PC→PC plasticity | None: fixed weight (0.001 µS) | Release, tag and capture |
| Where a memory is stored | Feedforward CA3→CA1 synapses | Recurrent PC→PC synapses |
| What drives recall | CA3 input, in the theta half-cycle without EC input | A partial cue, completed through the recurrent synapses |

- **Type of memory.** tinyCA3 is auto-associative: the cells of a pattern excite each other. The CA1 network has minimal recurrent excitation that plays no part in storage, so it is closer to a hetero-associative memory, which maps a CA3 input onto a CA1 pattern.
- **Consequence.** Recall quality in the two networks measures different things, so the values should not be compared directly.

**What Migliore's group has that this project lacks.**

- **Cell models.** Their cells are morphologically detailed and checked against firing data, including a CA3 pyramidal cell with three firing types. tinyCA3 uses Bezaire channels, which were fitted for CA1, in a three-section CA3 cell.
- **Calibrated synaptic thresholds.** Fiasconaro 2026 gives the number of synchronous contacts that fires each cell type.
  - **CA1:** about 5 Schaffer collateral synapses at 0.886 nS give half-activation. tinyHippo-bio-plasticity borrows 0.6 nS from PC → PC, and asks Migliore for a CA1 value (question 3 of [questions_for_michele_migliore.md](https://github.com/max-talanov/tinyHippo-bio-plasticity/blob/main/docs/questions_for_michele_migliore.md)).
  - **CA3:** about 63–68 mossy-fibre contacts in one volley, more than the roughly 37 contacts of one granule cell. Repeated input at 10–20 Hz lowers this to 20–30, through facilitation. tinyCA3 treats each DG unit as detonator-like, so its DG drive can be checked against these numbers.
- **NMDAR subunits.** Librizzi 2026 separates GluN2B-driven LTP from GluN2A-driven LTD. This project has NMDA without subunits: the tinyCA3 synapse has an NMDA current, while tinyHippo-bio-plasticity plans one. Subunit currents would be a step towards D10, the GluN2A/2B threshold shift.
- **Dopamine on excitability.** Manara 2025 shows that dopamine changes dendritic channels, and through them back-propagation and LTP. In tinyCA3, dopamine acts only on PRP synthesis.

**What this project has that their recent work lacks.**

- **Time.** None of the three papers goes beyond induction or one recall session. tinyCA3 runs tags, PRPs and capture over 8 hours.
- **Tag and capture, replay and gated PRP synthesis.** None of the three papers has any of these.
- **Breadth.** tinyCA3 has 10 of the 23 processes; the three papers have 2–3 each.

**What could be taken over.**

1. The Fiasconaro 2026 CA3 pyramidal cell (ModelDB 2041699), in place of the Bezaire-channel cell in tinyCA3.
2. Their synaptic thresholds, as targets for the drive in tinyCA3 and for the SC conductance in tinyHippo-bio-plasticity.
3. The GluN2A/GluN2B split, as the source of the calcium signal once it is computed from currents. This is step 1 under "How to close the gap" above.

## Limits

- The project's process counts and levels are our own assessment of our own code and specification.
- Models on Izhikevich point neurons are excluded from this comparison, not from the literature report, whose Table 3a still ranks Arslan 2026 at level 8.
- The columns for Chindemi 2022, Ecker 2025, Li 2016, Graupner & Brunel 2007, Antunes 2018 and Smolen 2012 were added on 17 December 2026 from the full texts already read for the literature report. Fields marked "Not checked" were not found in those texts.
- Table 1 ranks models with a neuron by the bio-plausibility scale, which sets the level by the plasticity mechanism first. A calcium rule in detailed cells (level 5) therefore ranks below biochemistry without a neuron (levels 6–7); this is why Table 1b exists.
- The Khan 2023 article itself is paywalled. Its column comes from Chapter 3 of the first author's thesis and from the *MethodsX* paper, which describe the same model. The published article may differ from the thesis.
- Table 2a describes the 2014 code. Bianchi 2014 itself was read only as an abstract. Librizzi 2026 states that the connections other than CA3→CA1 are modelled as in Bianchi 2014; its own code was not checked.

## Sources

**The most bio-plausible models with a neuron (Table 1).** Read in full.

- Rodrigues et al. 2023 †, *eLife* 12:e80152; full text. [PMID 37589251](https://pubmed.ncbi.nlm.nih.gov/37589251/)
- Mäki-Marttunen et al. 2020 †, *eLife* 9:e55714; full text. [PMID 32729828](https://pubmed.ncbi.nlm.nih.gov/32729828/)
- Chindemi et al. 2022 †, *Nat Commun* 13:3038; full text. [PMID 35650191](https://pubmed.ncbi.nlm.nih.gov/35650191/)
- Ecker et al. 2025 †, *eLife* 13:RP101850; full text. [PMID 40608402](https://pubmed.ncbi.nlm.nih.gov/40608402/)
- Li, Kulvicius & Tetzlaff 2016 †, *PLoS One* 11:e0161679; full text. [PMID 27560350](https://pubmed.ncbi.nlm.nih.gov/27560350/)

**Models without a neuron (Table 1b).** Read in full, Khan 2023 through its thesis and methods paper.

- Smolen, Baxter & Byrne 2012 †, *PLoS Comput Biol* 8:e1002620; full text. [PMID 22876169](https://pubmed.ncbi.nlm.nih.gov/22876169/)
- Graupner & Brunel 2007, *PLoS Comput Biol* 3:e221; full text. [PMID 18052535](https://pubmed.ncbi.nlm.nih.gov/18052535/)
- Antunes & Simoes-de-Souza 2018 †, *Sci Rep* 8:10349; full text. [PMID 29985438](https://pubmed.ncbi.nlm.nih.gov/29985438/)
- Khan, Kulasiri & Samarasinghe 2023 †, *J Theor Biol* 556:111326; abstract. [PMID 36279957](https://pubmed.ncbi.nlm.nih.gov/36279957/)
  - Its model in full: Khan 2021, *Mathematical modelling of synaptic tagging and capture mechanisms to investigate morphological changes during synaptic plasticity*, PhD thesis, Lincoln University, Chapter 3. [Research archive](https://researcharchive.lincoln.ac.nz/entities/publication/43e36d2a-ac8b-464d-b547-f77184db662b)
  - Khan, Kulasiri & Samarasinghe 2023 †, *MethodsX* 10:102070; full text. [PMID 36879764](https://pubmed.ncbi.nlm.nih.gov/36879764/)

**Michele Migliore's recent work, and the 2014 network of Table 2a.** Read in full, except Bianchi 2014; not part of the counts in the literature report.

- Fiasconaro, Arenare, Migliore & Migliore 2026 †, Research Square preprint, posted 24 November 2026, not peer-reviewed; full text. [doi:10.21203/rs.3.rs-11597553/v1](https://doi.org/10.21203/rs.3.rs-11597553/v1)
- Librizzi, Seppälä, Linne, Migliore & Saudargiene 2026 †, *Front Comput Neurosci*; full text. [PMID 42889214](https://pubmed.ncbi.nlm.nih.gov/42889214/)
- Manara, Mele & Migliore 2025 †, *Sci Rep*; full text. [PMID 40998967](https://pubmed.ncbi.nlm.nih.gov/40998967/)
- Bianchi et al. 2014 †, *Hippocampus* 24:165–177; abstract and model code. [PMID 24123649](https://pubmed.ncbi.nlm.nih.gov/24123649/), [ModelDB 151126](https://modeldb.science/151126)

† published 2012 or later.
