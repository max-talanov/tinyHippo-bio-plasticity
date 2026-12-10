# How far the literature has gone with each plasticity process

Dec 7, 2026 · Max Talanov · Updated Dec 9, 2026: every citation checked in PubMed with its abstract read, a joint-breadth grade added, and grades from papers since 2012 only

## What this report grades

This report takes the 23 processes of [plasticity_up_down_model_2026-11-06.md](plasticity_up_down_model_2026-11-06.md): eight upscaling processes (U1–U8) and fifteen downscaling pathways (D1–D14, with D4 split into D4a and D4b). For each one it gives the highest level the published literature has reached. The levels build on each other:

| Grade | Meaning |
| --- | --- |
| 🟦 1 | **Listed.** The process is named and described in experiments, but its signal transduction is not resolved. |
| 🟩 2 | **Biochemistry known.** The sensor, the signalling chain and the effector are identified. |
| 🟨 3 | **Theoretical model.** Someone has proposed equations or a formal model for it. |
| 🟧 4 | **Simulation.** The model has been simulated, and the simulation reproduces the process. |
| 🟥 5 | **Joint simulation.** The process has been simulated together with other processes from the list, which are named in the table. |

Each process gets three grades:

- **Any model.** The highest level reached by any model, including phenomenological rules such as STDP, BCM or "multiplicative scaling".
- **Named pathway.** The highest level reached by a model of the specific molecular chain that the source document names for the process, from what senses the trigger to what changes the synapse. For D11 that chain is Homer1a–mGluR5. A generic "scale all weights down during sleep" rule counts under "Any model" but not here.
- **Joint breadth.** How many of the other 22 processes it has been simulated together with, in at least one published model. The count is the union over the studies in Tables 3 and 4, so two processes that were each simulated with a third, but in different papers, do not count for each other.

**Joint breadth is pooled, not one paper.** A breadth of 17 means that 17 other processes appear in at least one paper together with this one, across all its papers. No single paper models more than 6 of the 23 processes: Clopath 2008, Barrett 2009, Luboeinski & Tetzlaff 2021 and Lehr 2022 each model 6 (Table 3). No paper, and no pooling of papers, covers all 23.

**Two time windows.** Each grade is given twice: once over all years, and once from papers published in 2012 or later only. Papers older than 15 years are treated as outdated for the second set. The cutoff applies to models (levels 3–5). Levels 1–2 rest on experiments, and the experimental papers that the source document cites are kept in both windows.

Colour runs from cold to warm. For the levels: 🟦 1, 🟩 2, 🟨 3, 🟧 4, 🟥 5; a range such as 3–4 takes the colour of its lower level. For joint breadth: 🟦 0, 🟩 1–3, 🟨 4–6, 🟧 7–9, 🟥 10 or more.

A level of "2 (partial)" means that the sensor or the effector is still open. The grades describe the general literature, not this project's code; the last column of each table gives the project's own state.

**How a model is counted.** A process counts only if the model represents it explicitly. A generic Hebbian or STDP rule counts as U3 (calcium/kinase induction) and, if it also depresses, as D4a (rate- or calcium-dependent LTD). Decay of early-LTP that is not captured counts as D8. This is why U3 and D4a have the highest breadth: almost every network model has an STDP rule.

## Summary

- **Rules are well simulated, pathways mostly are not.** Twenty-two of the 23 processes reach level 5 with some model; PRP competition (D9) has no simulation that we found. Only 9 reach level 5 as the named molecular pathway: U1, U2, U3, U4, U6, D1, D4a, D4b and D14. D4b reaches it only in striatum and cortex.
- **The 2012 cutoff barely touches "any model", but it removes named pathways.** No process loses level 5 under "any model". Under "named pathway", D4a falls from 5 to "3–4", D5 from 4 to 2, D8 from 4 to "3–4" and D10 from "3–4" to "2 (partial)". The biochemical models behind those grades date from 1989–2009: the CaMKII–PP1 switches, constitutive AMPAR cycling and NMDAR-based sliding thresholds.
- **Breadth is concentrated in the induction rule.** U3 has been simulated with 20 other processes and D4a with 18, because of STDP. Next come U4 with 13, U6 with 12, and U1 and D12 with 10. D9 has never been joined with anything; D2 only with D1, and D7 only with U3 and U4. Since 2012, the largest losses are U1 (10 to 6), D5 (7 to 4) and D14 (4 to 2).
- **The tag–capture chain is modelled, but without fast release.** STC, early-LTP and late-LTP (U4–U6) have been simulated together since 2008, in networks of neurons with dendrites since 2016 (Kastellakis 2016) and in recurrent spiking networks since 2021 (Luboeinski & Tetzlaff 2021; Lehr 2022). STP has been combined with long-term plasticity (Costa 2015; Deperrois & Graupner 2020), but not, as far as we found, with tag and capture.
- **The weakest areas are the downscaling pathways that act offline.** SWR-triggered depression (D3), mGluR5 local-translation LTD (D7) and PRP competition (D9) have no named-pathway simulation that we found. Homer1a sleep scaling (D11) and complement pruning (D13) are modelled only as generic downscaling and generic pruning. The exception is new: the ubiquitin–proteasome system (D14) has an explicit model of how synthesis and degradation together set late-LTP (Smolen, Baxter & Byrne 2018).
- **The project's central combination has no precedent that we found.** No published model combines STP, tag and capture, imposed replay that captures replayed inputs, and depression of the inputs that were not replayed. Some of its pairs, such as STP with tag and capture, have never been simulated at all. This is a gap in our search, not proven absence (see Limits).

## Upscaling processes

**Table 1.** Grades for the eight upscaling processes, over all years and from 2012 on.

| # | Process | Any model | Named pathway | Joint breadth | Any model, 2012+ | Named pathway, 2012+ | Joint breadth, 2012+ | Biochemistry | Models and simulations | Joint simulation with | This project |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| U1 | Neurotransmission (AMPA, NMDA, GABA_A) | 🟥 5 | 🟥 5 | 🟥 10 | 🟥 5 | 🟥 5 | 🟨 6 | Receptor gating and Mg²⁺ block known (Jahr & Stevens 1990) | Kinetic receptor models (Destexhe, Mainen & Sejnowski 1994); AMPA and NMDA inside plasticity models (Cui 2016; Khan 2023; Arslan 2026) | U2, D1 (Markram, Wang & Tsodyks 1998); U3, D4a (Shouval, Bear & Cooper 2002; Arslan 2026); D10, D12 (Yeung 2004); D4b (Cui 2016); U4, U6 (Arslan 2026); U5 (Khan 2023) | AMPA, GABA_A run; NMDA planned |
| U2 | Short-term facilitation | 🟥 5 | 🟥 5 | 🟨 5 | 🟥 5 | 🟥 5 | 🟨 4 | Residual Ca²⁺, synaptotagmin 7 | Tsodyks–Markram model with facilitation (Markram, Wang & Tsodyks 1998); residual-calcium model (Dittman, Kreitzer & Regehr 2000) | U1, D1 (Markram 1998); U3, D4a (Deperrois & Graupner 2020); D1, D4b (Costa 2015) | Verified |
| U3 | Ca²⁺/kinase cascades | 🟥 5 | 🟥 5 | 🟥 20 | 🟥 5 | 🟥 5 | 🟥 18 | CaMKII, PKA, PKC, MAPK known | Lisman 1985 and 1989; Bhalla & Iyengar 1999; CaMKII–PP1 switch (Zhabotinsky 2000); calcium rules (Shouval 2002; Graupner & Brunel 2012); CaMKII, PKA and PKC, with calcium as an input and NMDARs left out (Mäki-Marttunen 2020); five pathways to ERK during L-LTP induction, with ERK activity as the output and no synaptic weight (Miningou Zobon 2021) | Every process except D2 and D9, mostly through STDP rules: D4a, D5 (Graupner & Brunel 2007); U2, D1 (Deperrois & Graupner 2020); U4, U5, U6, D8 (Luboeinski & Tetzlaff 2021); U7, U8 (Wei 2016); D14 (Miller 2005); D7 (Mäki-Marttunen 2020) | Lumped into g_Ca, planned S4–S5 |
| U4 | AMPAR trafficking, early-LTP | 🟥 5 | 🟥 5 | 🟥 13 | 🟥 5 | 🟥 5 | 🟥 13 | GluA1 insertion, PKA and CaMKII sites, lateral diffusion | Earnshaw & Bressloff 2006; receptor clusters (Shouval 2005); AMPAR phosphorylation (Castellani, Bazzani & Cooper 2009); 3D spiny dendrite (Antunes & Simoes-de-Souza 2018); GluA1 insertion by PKA and CaMKII, GluA2 removal by PKC, and a tetramer model for the conductance (Mäki-Marttunen 2020) | U3, U5, U6, D4a, D8 (Clopath 2008; Luboeinski & Tetzlaff 2021); D5 (Barrett 2009; Ziegler 2015); D6 (Triesch 2018; Antunes 2018); D12 (Triesch 2018); D14 (Smolen 2018; Helfer & Shultz 2018); U7, D13 (Iatropoulos 2025); U1 (Arslan 2026); D7 (Mäki-Marttunen 2020) | Carried by T, planned S4 |
| U5 | Synaptic tagging and capture | 🟥 5 | 🟧 4 | 🟧 8 | 🟥 5 | 🟧 4 | 🟧 8 | Tag molecules partly known (CaMKII for LTP, ERK for LTD); PRPs partly known (PKMζ, Arc, BDNF); the tag as a molecule is open | Frey & Morris 1997 (hypothesis); Clopath 2008; Barrett 2009; Smolen, Baxter & Byrne 2012; Ziegler 2015; PRP location (O'Donnell & Sejnowski 2014; Kastellakis 2016); tag candidates CaMKII, PKA and ERK (Khan 2023); actin as the tag (Thomas 2025) | U3, U4, U6, D4a, D8 (Clopath 2008; Luboeinski & Tetzlaff 2021; Lehr 2022); D5 (Barrett 2009; Ziegler 2015); D12 (Kastellakis 2016); U1 (Khan 2023) | Specified, not built (S4) |
| U6 | Transcription, late-LTP | 🟥 5 | 🟥 5 | 🟥 12 | 🟥 5 | 🟥 5 | 🟥 12 | CREB, PKA, MAPK, PKMζ, BDNF known | Smolen, Baxter & Byrne 2006 and 2012; Jain & Bhalla 2009; PKMζ maintenance (Helfer & Shultz 2018); labile and stable weights on two timescales (Gastaldi 2019; Li & van Rossum 2020) | U3, U4, U5, D4a, D8 (Clopath 2008; Luboeinski & Tetzlaff 2021); D5 (Barrett 2009; Ziegler 2015); D6, D12 (Zenke, Agnes & Gerstner 2015); D14 (Smolen 2018; Helfer & Shultz 2018); U7, D13 (Iatropoulos 2025); U1 (Khan 2023) | w_cap, planned S4 |
| U7 | SWR replay | 🟥 5 | 🟨 3–4 | 🟧 8 | 🟥 5 | 🟨 3–4 | 🟧 8 | Circuit mechanism (CA3 recurrents, PV interneurons) known; no biochemistry needed for the event itself | Replay through STD (Romani & Tsodyks 2015; Pietras 2022); replay learned by STDP (Haga & Fukai 2018; Ecker et al. 2022; Baron 2026) | D1 (Haga & Fukai 2018; Pietras 2022); U3, D4a (Ecker 2022; Baron 2026); U8 (Wei 2016; Singh 2022); U4, U6, D12, D13 (Iatropoulos 2025); D13 with reactivation at rest (Fauth & van Rossum 2019) | Imposed input only, planned S4 |
| U8 | System consolidation | 🟥 5 | 🟩 2 (partial) | 🟩 3 | 🟥 5 | 🟩 2 (partial) | 🟩 3 | Cortical engram maturation and hippocampal disengagement known at the circuit level; molecular cascade mostly open | Alvarez & Squire 1994; McClelland, McNaughton & O'Reilly 1995; Káli & Dayan 2004; Remme et al. 2021; Helfer & Shultz 2020; Singh, Norman & Schapiro 2022 | U3, U7 (Káli & Dayan 2004); D4a, U7 (Wei 2016); U7 (Singh 2022); U3 (Remme 2021; Helfer & Shultz 2020) | Out of scope |

## Downscaling pathways

**Table 2.** Grades for the fifteen downscaling pathways, in the order of Table 2 in the source document, over all years and from 2012 on.

| # | Pathway | Any model | Named pathway | Joint breadth | Any model, 2012+ | Named pathway, 2012+ | Joint breadth, 2012+ | Biochemistry | Models and simulations | Joint simulation with | This project |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D1 | Vesicle-pool depletion | 🟥 5 | 🟥 5 | 🟧 7 | 🟥 5 | 🟥 5 | 🟨 6 | Readily releasable pool and vesicle cycle known | Tsodyks & Markram 1997; Dittman, Kreitzer & Regehr 2000; mesoscopic network with STD (Pietras 2022) | U1, U2 (Markram 1998); U3, D4a (Deperrois & Graupner 2020); D4b (Costa 2015); U7 (Haga & Fukai 2018; Pietras 2022); D2 (Saito 2013) | Verified, in circuit |
| D3 | SWR-triggered NMDAR depression | 🟥 5 | 🟩 2 (partial) | 🟩 2 | 🟥 5 | 🟩 2 (partial) | 🟩 2 | Sensor known (NMDAR during ripples, Norimoto 2018); effector unresolved | Up-state depression of inputs that do not drive the cell, simulated in cortex (González-Rueda 2018) | U3, D4a: STDP in wake, then the Up-state rule in sleep (González-Rueda 2018). Not ripple-triggered, and no model of the named pathway | Candidate |
| D2 | Presynaptic GPCR inhibition (A1R, GABA_B, mGluR II/III) | 🟥 5 | 🟩 2 | 🟩 1 | 🟥 5 | 🟩 2 | 🟩 1 | Gβγ inhibition of VGCCs and of SNARE release known | Presynaptic inhibition that lowers the paired-pulse ratio, in a cortical network (Saito et al. 2013); no model of a named receptor that we found | D1 (Saito 2013). We found no A1R, GABA_B or mGluR model joined with long-term plasticity | A1R verified, not in circuit |
| D4a | NMDAR → calcineurin/PP1 LTD | 🟥 5 | 🟥 5 | 🟥 18 | 🟥 5 | 🟨 3–4 | 🟥 17 | Calcineurin, inhibitor-1, PP1, GluA1-S845 known (Mulkey 1994; Lee 2000) | Lisman 1989; Shouval 2002; Graupner & Brunel 2007 and 2012; Castellani, Bazzani & Cooper 2009; biochemical LTD with early and late phases, enzymes not named in the abstract (Arslan 2026) | Every process except D2, D7, D9 and D14 (and D5 from 2012), mostly through STDP rules: U3, D5 (Graupner & Brunel 2007); D10, D12 (Yeung 2004; Zenke 2013); U2, D1 (Deperrois & Graupner 2020); U4, U5, U6, D8 (Luboeinski & Tetzlaff 2021); D6 (Zenke 2015; Antunes 2018); D11 (Capone 2019); D3 (González-Rueda 2018); D13 (Deger 2018) | Candidate (two thresholds, Eq. 8) |
| D4b | Endocannabinoid → CB1 t-LTD | 🟥 5 | 🟥 5 (striatum, cortex) | 🟨 5 | 🟥 5 | 🟥 5 (striatum, cortex) | 🟨 5 | eCB synthesis, CB1, presynaptic NMDAR known (Sjöström 2003); astrocyte and calcineurin steps at CA3→CA1 (Andrade-Talavera 2016) | Kinetic eCB model of bidirectional STDP (Cui et al. 2016); eCB and NMDAR pathways in striatal STDP (Vignoud et al. 2018) | U1, U3 (Cui 2016); U3, D4a (Vignoud 2018); U2, D1, D4a, with presynaptic LTD as a phenomenological rule (Costa 2015) | Open; developmental in adult CA1 |
| D5 | PP1 depotentiation | 🟥 5 | 🟧 4 | 🟧 7 | 🟥 5 | 🟩 2 | 🟨 4 | LFS, NMDAR, A1R and PP1 known (O'Dell & Kandel 1994; Huang 1999) | Reversal of the CaMKII–PP1 switch (Zhabotinsky 2000; Graupner & Brunel 2007); depotentiation in state and tag models (Barrett 2009; Ziegler 2015) | U3, D4a (Graupner & Brunel 2007); D14 (Miller 2005); U4, U5, U6, D8 (Barrett 2009; Ziegler 2015). Tag reset by LFS (Sajikumar & Frey 2004) has no simulation that we found | Candidate (Eq. 10) |
| D6 | IP3R/calcineurin heterosynaptic depression | 🟥 5 | 🟩 2 | 🟨 5 | 🟥 5 | 🟩 2 | 🟨 5 | IP3R, calcineurin, group I mGluR required (Oh 2015) | Phenomenological heterosynaptic rule (Zenke, Agnes & Gerstner 2015); receptor-pool competition (Triesch, Vo & Hafner 2018); AMPAR trafficking in a spiny dendrite (Antunes & Simoes-de-Souza 2018); adenosine-dependent weight dependence (Bannon et al. 2017) | U3, D4a, U6, D12 (Zenke 2015); U4, D12 (Triesch 2018); U4, D4a (Antunes 2018); U3 (Bannon 2017). No model of the IP3R/calcineurin chain that we found | Candidate (Eq. 13) |
| D7 | mGluR5 → local-translation LTD | 🟥 5 | 🟨 3–4 | 🟩 2 | 🟥 5 | 🟨 3 | 🟩 2 | mGluR5, Arc, STEP, MAP1B, FMRP known (Huber 2000; Waung 2008) | mGluR → PKC → GluA2 phosphorylation and endocytosis, without the translation step (Mäki-Marttunen 2020); kinetic models of dendritic translation model synthesis, not the LTD readout (Jain & Bhalla 2009; Khlebodarova 2020) | U3, U4 (Mäki-Marttunen 2020), as mGluR-driven LTD without translation. No model of the Arc translation step joined with other processes that we found | Deferred |
| D9 | PRP competition | 🟩 2 (partial) | 🟩 2 (partial) | 🟦 0 | 🟩 2 (partial) | 🟩 2 (partial) | 🟦 0 | Finite pool and the role of degradation shown (Fonseca 2004, 2006); potentiated inputs compete for PRPs in a winner-take-all phase (Sajikumar, Morris & Korte 2014); the competing proteins are not identified | None that we found. Nearest: a shared PRP pool that capture does not consume (Clopath 2008; Barrett 2009); where PRPs are made (O'Donnell & Sejnowski 2014; Kastellakis 2016); a limited reservoir of stabilising entities (Kastner 2016); competition for receptors, not PRPs (Triesch 2018) | None that we found | Not in the equations (Eq. 11 proposed) |
| D10 | GluN2A/2B threshold shift (BCM) | 🟥 5 | 🟨 3–4 | 🟨 4 | 🟥 5 | 🟩 2 (partial) | 🟩 3 | Subunit switch shown in visual cortex (Philpot 2001); a CA1 source is missing | BCM (Bienenstock, Cooper & Munro 1982); calcium rule with homeostatic calcium, giving metaplasticity (Yeung et al. 2004); triplet STDP with a homeostatically modulated LTD rate, mapped to BCM (Zenke, Hennequin & Gerstner 2013) | U1, U3, D4a, D12 (Yeung 2004); U3, D4a, D12 (Zenke 2013) | Candidate (Eq. 9) |
| D11 | Homer1a–mGluR5 sleep scaling | 🟥 5 | 🟩 2 | 🟩 2 | 🟥 5 | 🟩 2 | 🟩 2 | Homer1a, mGluR5, GluA1 dephosphorylation known (Diering 2017) | Sleep-dependent renormalisation (Olcese, Esser & Tononi 2010); down-selection in sleep (Hashmi, Nere & Tononi 2013); STDP during slow oscillations (Capone 2019); which rules depress in NREM sleep (Kinoshita 2025) | U3, D4a (Olcese 2010; Capone 2019; Kinoshita 2025). Homer1a itself not modelled that we found | Deferred (Eq. 14) |
| D8 | Constitutive GluA2 endocytosis | 🟥 5 | 🟧 4 | 🟨 6 | 🟥 5 | 🟨 3–4 | 🟨 6 | PICK1, GluA2 C-tail, interference peptides known (Migues 2016; Dong 2015) | Constitutive cycling (Earnshaw & Bressloff 2006); decay of unconsolidated LTP in STC models; PKMζ and GluA2-containing AMPARs in late-LTP maintenance (Helfer & Shultz 2018) | U4, D4a (Earnshaw & Bressloff 2006); U3, U5, U6 as the decay term (Clopath 2008; Luboeinski & Tetzlaff 2021); D5 (Barrett 2009; Ziegler 2015). Erosion of established memory (Migues 2016) not modelled that we found | Planned S4 (τ_tag) |
| D14 | Ubiquitin–proteasome system and protein turnover | 🟥 5 | 🟥 5 | 🟨 4 | 🟥 5 | 🟥 5 | 🟩 2 | Mdm2 → PSD-95, proteasome, protein half-lives known (Ehlers 2003; Colledge 2003; Dörrbaum 2018); role in LTD contested (Citri 2009) | Turnover problem (Crick 1984); kinase switch insensitive to turnover (Lisman 1985); CaMKII switch under turnover (Miller et al. 2005); synthesis and proteasomal degradation of positive and negative regulators during E-LTP to L-LTP (Smolen, Baxter & Byrne 2018); PKMζ maintenance despite short-lived molecules (Helfer & Shultz 2018); receptor maintenance by synthesis and recycling (Khlebodarova 2020) | U3, D5 (Miller 2005); U4, U6 with an explicit proteasome, reproducing the Fonseca 2006 paradox (Smolen 2018); U4, U6 (Helfer & Shultz 2018) | Candidate (Eqs. 16, 17) |
| D12 | CaMKIV/TNFα synaptic scaling | 🟥 5 | 🟩 2 (partial) | 🟥 10 | 🟥 5 | 🟩 2 (partial) | 🟧 9 | CaMKIV, TNFα, Arc, β3 integrin implicated; much of it culture data | Multiplicative scaling (van Rossum, Bi & Turrigiano 2000; Tetzlaff 2011); fast scaling from a shared receptor pool (Triesch 2018); scaling that emerges from consolidation with replay (Iatropoulos 2025) | U3, D4a (van Rossum 2000; Zenke 2013); U1, D10 (Yeung 2004; Zenke 2013); U4, D6 (Triesch 2018); U5, U6 (Kastellakis 2016); D6, U6 (Zenke 2015); U4, U6, U7, D13 (Iatropoulos 2025) | Candidate (Eq. 15) |
| D13 | Complement pruning, Rac1/cofilin forgetting | 🟥 5 | 🟩 2 | 🟨 6 | 🟥 5 | 🟩 2 | 🟨 6 | C1q, C3, CR3, microglia (Wang 2020); Rac1/cofilin (Shuai 2010) | Structural plasticity models (Fauth, Wörgötter & Tetzlaff 2015; Deger, Seeholzer & Gerstner 2018; Fauth & van Rossum 2019); pruning from consolidation with replay (Iatropoulos 2025) | U3, D4a (Deger 2018); U3, U7 (Fauth & van Rossum 2019); U4, U6, U7, D12 (Iatropoulos 2025). No complement or microglia model joined with synaptic plasticity that we found | Deferred |

## How the processes have been combined

**Table 3.** Published simulations that join four or more processes, by number of processes. The coverage of each study is the basis of the joint-breadth grade. Studies from 2012 on are marked †.

| Study | Processes covered | Preparation or network | Missing for this project |
| --- | --- | --- | --- |
| Clopath et al. 2008 (TagTriC) | U3, U4, U5, U6, D4a, D8 | Single synapse, phenomenological, with cross-tagging | STP, replay, offline downscaling |
| Barrett et al. 2009 | U4, U5, U6, D4a, D5, D8 | Single synapse, state model with depotentiation | STP, sign from calcium, replay |
| Luboeinski & Tetzlaff 2021 † | U3, U4, U5, U6, D4a, D8 | Recurrent spiking network with assemblies | STP, SWR replay, offline downscaling |
| Lehr, Luboeinski & Tetzlaff 2022 † | U3, U4, U5, U6, D4a, D8 | The same network, with STC gated by neuromodulators | STP, SWR replay, offline downscaling |
| Yeung et al. 2004 | U1, U3, D4a, D10, D12 | Calcium rule with NMDAR and homeostatic calcium | Tag and capture, STP |
| Ziegler et al. 2015 † | U4, U5, U6, D5, D8 | Three-layer synapse model, linked to behaviour | STP, replay, network |
| Costa et al. 2015 † | U2, D1, U3, D4a, D4b (phenomenological) | Pre- and postsynaptic STDP with the TM model | Tag and capture, replay |
| Zenke, Agnes & Gerstner 2015 † | U3, D4a, D6, D12, U6 (as consolidation) | Recurrent E/I network over days | Named pathways, tag and capture, replay |
| Iatropoulos, Gerstner & Brea 2025 † | U4, U6 (as two-factor synapses), U7, D12, D13 | Network consolidated by replay; scaling and pruning emerge | STP, named pathways, hippocampal circuit |
| Arslan et al. 2026 † | U1, U3, U4, U6, D4a | Biochemical model of early and late LTP and LTD | STP, replay, offline downscaling |
| Deperrois & Graupner 2020 † | U2, D1, U3, D4a | Cortical synapses, calcium rule with STD | Tag and capture, replay |
| Smolen, Baxter & Byrne 2012 † | U3, U5, U6, D4a | PKMζ model with cross-capture | STP, replay, network |
| Kastellakis, Silva & Poirazi 2016 † | U3, U5, U6, D12 | Network of neurons with active dendrites; PRPs somatic, local or both | STP, replay, sleep |
| Zenke, Hennequin & Gerstner 2013 † | U3, D4a, D10, D12 | Recurrent network with triplet STDP, metaplasticity and scaling | Tag and capture, STP, replay |
| Haga & Fukai 2018 † | D1, U3, D4a, U7 | CA3 network with reverse replay | Tag and capture, offline depression |
| Wei, Krishnan & Bazhenov 2016 † | U3, D4a, U7 (as input), U8 | Thalamocortical network in slow-wave sleep | Hippocampal capture, named pathways |
| Khan, Kulasiri & Samarasinghe 2023 † | U1, U3, U5, U6 | Single spine, CaMKII, PKA and ERK as tag candidates | Network, STP, downscaling |

Studies with three processes. Before 2012: Markram, Wang & Tsodyks 1998 (U1, U2, D1); Shouval, Bear & Cooper 2002 (U1, U3, D4a); Graupner & Brunel 2007 (U3, D4a, D5); Miller et al. 2005 (U3, D5, D14); Earnshaw & Bressloff 2006 (U4, D4a, D8); van Rossum, Bi & Turrigiano 2000 and Tetzlaff et al. 2011 (U3, D4a, D12); Smolen, Baxter & Byrne 2006 (U3, U5, U6); Káli & Dayan 2004 (U3, U7, U8); Olcese, Esser & Tononi 2010 (U3, D4a, D11). From 2012: Cui et al. 2016 (U1, U3, D4b); Triesch, Vo & Hafner 2018 (U4, D6, D12); Antunes & Simoes-de-Souza 2018 (U4, D4a, D6); Smolen, Baxter & Byrne 2018 and Helfer & Shultz 2018 (U4, U6, D14); Kastner et al. 2016 (U4, U5, U6); Fuchsberger et al. 2022 (U5, U6, D4a); Mäki-Marttunen et al. 2020 (U3, U4, D7); Vignoud et al. 2018 (U3, D4a, D4b); Ecker et al. 2022 and Baron et al. 2026 (U3, D4a, U7); Fauth & van Rossum 2019 (U3, U7, D13); Capone et al. 2019 and Kinoshita et al. 2025 (U3, D4a, D11); González-Rueda et al. 2018 (U3, D4a, D3); Deger, Seeholzer & Gerstner 2018 (U3, D4a, D13).

**Table 4.** What the 2012+ grades rest on, for the processes whose grades change with the cutoff.

| # | What changes from 2012 | Older models that no longer count | Recent models that carry the grade |
| --- | --- | --- | --- |
| U1 | Breadth 10 → 6 | Markram 1998; Shouval 2002; Yeung 2004 | Cui 2016; Khan 2023; Arslan 2026 |
| U2 | Breadth 5 → 4 | Markram 1998 | Costa 2015 |
| U3 | Breadth 20 → 18 (loses D5 and D14) | Graupner & Brunel 2007; Miller 2005 | Mäki-Marttunen 2020; Miningou Zobon 2021; Graupner & Brunel 2012 |
| D1 | Breadth 7 → 6 (loses U1) | Markram 1998 | Costa 2015; Deperrois & Graupner 2020; Pietras 2022; Saito 2013 |
| D4a | Named 5 → 3–4; breadth 18 → 17 (loses D5) | Lisman 1989; Graupner & Brunel 2007; Castellani 2009 | Graupner & Brunel 2012 (calcium thresholds, no enzymes); Arslan 2026 (biochemical, enzymes not named in the abstract). No calcineurin or PP1 model since 2012 that we found |
| D5 | Named 4 → 2; breadth 7 → 4 | Zhabotinsky 2000; Graupner & Brunel 2007; Miller 2005; Barrett 2009 | Ziegler 2015 only, as a phenomenological depotentiation |
| D8 | Named 4 → 3–4 | Earnshaw & Bressloff 2006 | Helfer & Shultz 2018 (GluA2-containing AMPARs; whether endocytosis is explicit is not in the abstract) |
| D10 | Named 3–4 → 2 (partial); breadth 4 → 3 | Yeung 2004; BCM 1982 | Zenke, Hennequin & Gerstner 2013, as a rule without NMDAR subunits |
| D12 | Breadth 10 → 9 (loses U1) | Yeung 2004 | Zenke 2013, 2015; Triesch 2018; Kastellakis 2016; Iatropoulos 2025 |
| D14 | Breadth 4 → 2 (loses U3, D5) | Miller 2005 | Smolen 2018; Helfer & Shultz 2018 |
| D7 | Named 3–4 → 3 | Jain & Bhalla 2009 | Khlebodarova 2020 (local translation, not the LTD) |

**Pairs that matter for the next stages.**

- **STP with tag and capture (U2, D1 with U5).** We found no simulation. S3e, which tests whether tag amplitude follows B(f), would be the first.
- **Replay with capture (U7 with U5).** We found no model with replay events that drive capture. Recurrent STC networks consolidate through spontaneous activity, not through ripples (Luboeinski & Tetzlaff 2021; Lehr 2022). Iatropoulos 2025 consolidates two-factor synapses by replay, but without tags or PRPs.
- **Replay with selective depression (U7 with D3).** No simulation of the named pathway. Up-state depression of non-driving inputs has been simulated in cortex (González-Rueda 2018). In assemblies that reactivate at rest, connections outside the assemblies decay and vanish (Fauth & van Rossum 2019), which is the closest result to Eq. 12.
- **Two-threshold sign with tag and capture (D4a with U5).** Simulated in recurrent networks (Luboeinski & Tetzlaff 2021) and at a single synapse (Clopath 2008; Barrett 2009), so Eq. 8 has a direct precedent.
- **PRP competition with capture (D9 with U5).** Not simulated that we found. Eq. 11 would be new.
- **Synthesis against degradation (D14 with U6).** Simulated: Smolen, Baxter & Byrne 2018 reproduce the Fonseca 2006 paradox with a negative-regulator protein that the proteasome degrades. This is the mechanism our Eq. 17 proposes, so Eq. 17 has a direct precedent and its parameters can be compared with theirs.
- **Turnover with capture (D14 with U5).** Not simulated that we found. Eq. 16 would be new.

## What the PubMed check changed

On 9 December 2026 every citation that had not been checked resolved in PubMed, and we read all their abstracts, plus the full text where the abstract did not settle a claim. The abstracts read last, of 18 sources first matched only by title, changed no grade or count. They added coverage to three studies (Smolen 2006: U5; Tetzlaff 2011: D4a; Zenke, Hennequin & Gerstner 2013: D10) and confirmed that inputs compete for PRPs (Sajikumar, Morris & Korte 2014). The check changed seven entries:

- **STP with facilitation.** Tsodyks & Markram 1997 models depression only. Facilitation entered the model in Markram, Wang & Tsodyks 1998, which is now cited for U2.
- **Depotentiation.** The Clopath 2008 abstract does not report depotentiation. It is now cited from Barrett 2009, which reports it, and Ziegler 2015, which links depotentiation protocols to behaviour.
- **Ziegler 2015** is a three-layer model of one synapse linked to behaviour, not a recurrent network. Luboeinski & Tetzlaff 2021 remains the recurrent STC network.
- **BCM threshold (D10).** The Shouval 2002 abstract does not include a sliding threshold. The D10 credit now goes to Yeung 2004, whose abstract reports metaplasticity and synaptic scaling.
- **PRP competition (D9)** dropped from level 5 to "2 (partial)". Neither Barrett 2009 nor Kastellakis 2016 reports competition for PRPs, and we found no other model of it.
- **Kastellakis 2016** includes homeostatic synaptic scaling (D12), confirmed in the full text.
- **SWR-triggered depression (D3)** rose from level 4 to 5 for "any model". González-Rueda 2018 simulates STDP in wake followed by its Up-state rule in sleep, confirmed in the full text.

**What the search for 2012+ models changed.** A PubMed search for models from 2012 on, run on 9 December 2026, found 26 more studies, all read at abstract level. Besides the 2012+ columns, they changed three grades over all years:

- **D14 named pathway** rose from 3 to 5. Smolen, Baxter & Byrne 2018 model the proteasome explicitly, together with early- and late-LTP.
- **D2** rose from 4 to 5 for "any model", with Saito 2013 as a generic presynaptic inhibition joined with depletion. Its named-pathway grade fell from 4 to 2: the earlier 4 cited no specific model, and we found none for A1R, GABA_B or mGluR.
- **Two papers read in full on 10 December** model less than their abstracts suggested. Mäki-Marttunen 2020 depresses synapses through mGluR → PKC → GluA2 endocytosis, with no calcineurin or PP1 in the text we could read. It now counts for D7 (mGluR-driven LTD, without translation) instead of D4a, which raises D7 to level 5 under "any model" and lowers D4a's 2012+ named-pathway grade to "3–4". Miningou Zobon 2021 models ERK activation, not late-LTP itself, and now counts for U3 only.
- **Breadth** rose for U1, U4, U5, U6, U7, D1, D2, D12, D13 and D14, mostly through Iatropoulos 2025, Arslan 2026, Khan 2023, Saito 2013, Smolen 2018 and Helfer & Shultz 2018.

## Limits

- **Depth of the check.** Every citation resolved in PubMed and every abstract was read. Full texts were searched for seven papers: Kastellakis 2016, González-Rueda 2018, Costa 2015, Triesch 2018, Zenke, Hennequin & Gerstner 2013, Mäki-Marttunen 2020 (first part only) and Miningou Zobon 2021. Other details inside the papers remain unchecked.
- **The 2012+ search was one pass.** We ran about 25 PubMed queries, one or two per process, and read the top 12–15 hits of each. Models that do not use our keywords in their title or abstract were missed, so the 2012+ grades are lower bounds, like the breadth counts.
- **Markram, Wang & Tsodyks 1998.** Its abstract reports facilitation and depression at the same axon but does not mention the model. That this paper added facilitation to the TM model rests on Costa 2015, whose methods cite it for that.
- **Completeness.** "None that we found" means our search found nothing, not that nothing exists. The joint-breadth counts are lower bounds: a study we missed can only raise them.
- **Counting rule.** Breadth depends on counting a generic STDP or Hebbian rule as U3 and D4a, and decay of uncaptured early-LTP as D8. Without the first rule, U3 and D4a would drop sharply and most network studies would add only one or two processes.
- **Analogues.** Several 2012+ entries are analogues, not the process itself: reactivation at rest (Fauth & van Rossum 2019) and replay in an abstract network (Iatropoulos 2025) count as U7, and generic sleep downscaling counts as D11.
- **Grade boundaries.** "Named pathway" grades are judgement calls. A model counts when it represents the sensor or the effector explicitly, not when it reproduces the same rule.
- **Preparations.** Many level-5 models come from cortex, striatum or abstract networks, not adult CA1. The source document's plausibility column (Table 2 there) still applies.

## Sources

All found in PubMed or at the publisher on 7–9 December 2026, and all read at least at abstract level. Entries marked "full text" were also searched in the full text for the claim this report makes. Papers from 2012 on are marked †.

- Alvarez & Squire 1994, *PNAS* 91:7041; abstract. [PMID 8041742](https://pubmed.ncbi.nlm.nih.gov/8041742/)
- Antunes & Simoes-de-Souza 2018 †, *Sci Rep* 8:10349; abstract. [PMID 29985438](https://pubmed.ncbi.nlm.nih.gov/29985438/)
- Arslan et al. 2026 †, *Neurobiol Learn Mem* 226:108184; abstract. [PMID 42331308](https://pubmed.ncbi.nlm.nih.gov/42331308/)
- Bannon et al. 2017 †, *J Neurosci* 37:1439; abstract. [PMID 28028196](https://pubmed.ncbi.nlm.nih.gov/28028196/)
- Baron, Diba & Amarasingham 2026 †, *Hippocampus* 36:e70089; abstract. [PMID 41964401](https://pubmed.ncbi.nlm.nih.gov/41964401/)
- Barrett et al. 2009, *PLoS Comput Biol* 5:e1000259; abstract. [PMID 19148264](https://pubmed.ncbi.nlm.nih.gov/19148264/)
- Bhalla & Iyengar 1999, *Science* 283:381; abstract. [PMID 9888852](https://pubmed.ncbi.nlm.nih.gov/9888852/)
- Bienenstock, Cooper & Munro 1982, *J Neurosci* 2:32; abstract. [PMID 7054394](https://pubmed.ncbi.nlm.nih.gov/7054394/)
- Capone et al. 2019 †, *Sci Rep* 9:8990; abstract. [PMID 31222151](https://pubmed.ncbi.nlm.nih.gov/31222151/)
- Castellani, Bazzani & Cooper 2009, *PNAS* 106:14091; abstract. [PMID 19666550](https://pubmed.ncbi.nlm.nih.gov/19666550/)
- Clopath et al. 2008, *PLoS Comput Biol* 4:e1000248; abstract. [PMID 19112486](https://pubmed.ncbi.nlm.nih.gov/19112486/)
- Costa et al. 2015 †, *eLife* 4:e09457; full text. [PMID 26308579](https://pubmed.ncbi.nlm.nih.gov/26308579/)
- Cui et al. 2016 †, *eLife* 5:e13185; abstract. [doi:10.7554/eLife.13185](https://doi.org/10.7554/eLife.13185)
- Deger, Seeholzer & Gerstner 2018 †, *Cereb Cortex* 28:1396; abstract. [PMID 29300903](https://pubmed.ncbi.nlm.nih.gov/29300903/)
- Deperrois & Graupner 2020 †, *PLoS Comput Biol* 16:e1008265; abstract. [PMID 32976516](https://pubmed.ncbi.nlm.nih.gov/32976516/)
- Destexhe, Mainen & Sejnowski 1994, *J Comput Neurosci* 1:195; abstract. [PMID 8792231](https://pubmed.ncbi.nlm.nih.gov/8792231/)
- Dittman, Kreitzer & Regehr 2000, *J Neurosci* 20:1374; abstract. [PMID 10662828](https://pubmed.ncbi.nlm.nih.gov/10662828/)
- Earnshaw & Bressloff 2006, *J Neurosci* 26:12362; abstract. [PMID 17122061](https://pubmed.ncbi.nlm.nih.gov/17122061/)
- Ecker et al. 2022 †, *eLife* 11:e71850; abstract. [PMID 35040779](https://pubmed.ncbi.nlm.nih.gov/35040779/)
- Fauth, Wörgötter & Tetzlaff 2015 †, *PLoS Comput Biol* 11:e1004031, abstract ([PMID 25590330](https://pubmed.ncbi.nlm.nih.gov/25590330/)) and 11:e1004684, abstract ([PMID 26713858](https://pubmed.ncbi.nlm.nih.gov/26713858/))
- Fauth & van Rossum 2019 †, *eLife* 8:e43717; abstract. [PMID 31074745](https://pubmed.ncbi.nlm.nih.gov/31074745/)
- Fuchsberger et al. 2022 †, *eLife* 11:e81071; abstract. [PMID 36226826](https://pubmed.ncbi.nlm.nih.gov/36226826/)
- Gastaldi, Muscinelli & Gerstner 2019 †, *Front Comput Neurosci* 13:78; abstract. [PMID 31798436](https://pubmed.ncbi.nlm.nih.gov/31798436/)
- González-Rueda et al. 2018 †, *Neuron* 97:1244; full text. [PMID 29503184](https://pubmed.ncbi.nlm.nih.gov/29503184/)
- Graupner & Brunel 2007, *PLoS Comput Biol* 3:e221; abstract. [PMID 18052535](https://pubmed.ncbi.nlm.nih.gov/18052535/)
- Graupner & Brunel 2012 †, *PNAS* 109:3991; abstract. [PMID 22357758](https://pubmed.ncbi.nlm.nih.gov/22357758/)
- Haga & Fukai 2018 †, *eLife* 7:e34171; abstract. [doi:10.7554/eLife.34171](https://doi.org/10.7554/eLife.34171)
- Hashmi, Nere & Tononi 2013 †, *Front Neurol* 4:148; abstract. [PMID 24151486](https://pubmed.ncbi.nlm.nih.gov/24151486/)
- Helfer & Shultz 2018 †, *PLoS Comput Biol* 14:e1006147; abstract. [PMID 29813048](https://pubmed.ncbi.nlm.nih.gov/29813048/)
- Helfer & Shultz 2020 †, *Hippocampus* 30:659; abstract. [PMID 31872960](https://pubmed.ncbi.nlm.nih.gov/31872960/)
- Iatropoulos, Gerstner & Brea 2025 †, *PNAS* 122:e2422602122; abstract. [PMID 41171850](https://pubmed.ncbi.nlm.nih.gov/41171850/)
- Jain & Bhalla 2009, *PLoS Comput Biol* 5:e1000287; abstract. [PMID 19242559](https://pubmed.ncbi.nlm.nih.gov/19242559/)
- Káli & Dayan 2004, *Nat Neurosci* 7:286; abstract. [PMID 14983183](https://pubmed.ncbi.nlm.nih.gov/14983183/)
- Kastellakis, Silva & Poirazi 2016 †, *Cell Rep* 17:1491; full text. [PMC5149530](https://pmc.ncbi.nlm.nih.gov/articles/PMC5149530/)
- Kastner et al. 2016 †, *Front Neurosci* 10:206; abstract. [PMID 27242410](https://pubmed.ncbi.nlm.nih.gov/27242410/)
- Khan, Kulasiri & Samarasinghe 2023 †, *J Theor Biol* 556:111326; abstract. [PMID 36279957](https://pubmed.ncbi.nlm.nih.gov/36279957/)
- Khlebodarova, Kogai & Likhoshvai 2020 †, *BMC Bioinformatics* 21:258; abstract. [PMID 32921299](https://pubmed.ncbi.nlm.nih.gov/32921299/)
- Kinoshita et al. 2025 †, *PLoS Biol* 23:e3003198; abstract. [PMID 40504782](https://pubmed.ncbi.nlm.nih.gov/40504782/)
- Lehr, Luboeinski & Tetzlaff 2022 †, *Sci Rep* 12:17772; abstract. [PMID 36273097](https://pubmed.ncbi.nlm.nih.gov/36273097/)
- Li & van Rossum 2020 †, *eLife* 9:e50804; abstract. [PMID 32053106](https://pubmed.ncbi.nlm.nih.gov/32053106/)
- Lisman 1985, *PNAS* 82:3055; abstract. [PMID 2986148](https://pubmed.ncbi.nlm.nih.gov/2986148/)
- Lisman 1989, *PNAS* 86:9574; abstract. [PMID 2556718](https://pubmed.ncbi.nlm.nih.gov/2556718/)
- Luboeinski & Tetzlaff 2021 †, *Commun Biol* 4:275; abstract. [doi:10.1038/s42003-021-01778-y](https://doi.org/10.1038/s42003-021-01778-y)
- Mäki-Marttunen et al. 2020 †, *eLife* 9:e55714; full text, first part (the PMC record holds only the start of the methods). [PMID 32729828](https://pubmed.ncbi.nlm.nih.gov/32729828/)
- Markram, Wang & Tsodyks 1998, *PNAS* 95:5323; abstract. [PMID 9560274](https://pubmed.ncbi.nlm.nih.gov/9560274/)
- McClelland, McNaughton & O'Reilly 1995, *Psychol Rev* 102:419; abstract. [PMID 7624455](https://pubmed.ncbi.nlm.nih.gov/7624455/)
- Miller et al. 2005, *PLoS Biol* 3:e107; abstract. [PMID 15819604](https://pubmed.ncbi.nlm.nih.gov/15819604/)
- Miningou Zobon, Jędrzejewska-Szmek & Blackwell 2021 †, *eLife* 10:e64644; full text. [PMID 34374340](https://pubmed.ncbi.nlm.nih.gov/34374340/)
- O'Donnell & Sejnowski 2014 †, *Neuron* 82:398; abstract. [PMID 24742462](https://pubmed.ncbi.nlm.nih.gov/24742462/)
- Olcese, Esser & Tononi 2010, *J Neurophysiol* 104:3476; abstract. [doi:10.1152/jn.00593.2010](https://doi.org/10.1152/jn.00593.2010)
- Pietras, Schmutz & Schwalger 2022 †, *PLoS Comput Biol* 18:e1010809; abstract. [PMID 36548392](https://pubmed.ncbi.nlm.nih.gov/36548392/)
- Remme et al. 2021 †, *PLoS Comput Biol* 17:e1009681; abstract. [PMC8683039](https://pmc.ncbi.nlm.nih.gov/articles/PMC8683039/)
- Romani & Tsodyks 2015 †, *Hippocampus* 25:94; abstract. [PMID 25155013](https://pubmed.ncbi.nlm.nih.gov/25155013/)
- Saito et al. 2013 †, *Eur J Neurosci* 38:2999; abstract. [PMID 23841876](https://pubmed.ncbi.nlm.nih.gov/23841876/)
- Sajikumar, Morris & Korte 2014 †, *PNAS* 111:12217; abstract. [PMID 25092326](https://pubmed.ncbi.nlm.nih.gov/25092326/)
- Shouval, Bear & Cooper 2002, *PNAS* 99:10831; abstract. [PMID 12136127](https://pubmed.ncbi.nlm.nih.gov/12136127/)
- Shouval 2005, *PNAS* 102:14440; abstract. [PMID 16189022](https://pubmed.ncbi.nlm.nih.gov/16189022/)
- Singh, Norman & Schapiro 2022 †, *PNAS* 119:e2123432119; abstract. [PMID 36279437](https://pubmed.ncbi.nlm.nih.gov/36279437/)
- Smolen, Baxter & Byrne 2006, *Biophys J* 90:2760; abstract. [PMID 16415049](https://pubmed.ncbi.nlm.nih.gov/16415049/)
- Smolen, Baxter & Byrne 2012 †, *PLoS Comput Biol* 8:e1002620; abstract. [PMID 22876169](https://pubmed.ncbi.nlm.nih.gov/22876169/)
- Smolen, Baxter & Byrne 2018 †, *J Theor Biol* 457:79; abstract. [PMID 30138630](https://pubmed.ncbi.nlm.nih.gov/30138630/)
- Tetzlaff et al. 2011, *Front Comput Neurosci* 5:47; abstract. [PMID 22203799](https://pubmed.ncbi.nlm.nih.gov/22203799/)
- Thomas et al. 2025 †, *Commun Biol* 8:1065; abstract. [PMID 40681659](https://pubmed.ncbi.nlm.nih.gov/40681659/)
- Triesch, Vo & Hafner 2018 †, *eLife* 7:e37836; full text. [PMC6181566](https://pmc.ncbi.nlm.nih.gov/articles/PMC6181566/)
- Tsodyks & Markram 1997, *PNAS* 94:719; abstract. [PMID 9012851](https://pubmed.ncbi.nlm.nih.gov/9012851/)
- van Rossum, Bi & Turrigiano 2000, *J Neurosci* 20:8812; abstract. [PMID 11102489](https://pubmed.ncbi.nlm.nih.gov/11102489/)
- Vignoud, Venance & Touboul 2018 †, *PLoS Comput Biol* 14:e1006184; abstract. [PMID 30106953](https://pubmed.ncbi.nlm.nih.gov/30106953/)
- Wei, Krishnan & Bazhenov 2016 †, *J Neurosci* 36:4231; abstract. [PMID 27076422](https://pubmed.ncbi.nlm.nih.gov/27076422/)
- Yeung et al. 2004, *PNAS* 101:14943; abstract. [PMID 15466713](https://pubmed.ncbi.nlm.nih.gov/15466713/)
- Zenke, Hennequin & Gerstner 2013 †, *PLoS Comput Biol* 9:e1003330; full text. [PMID 24244138](https://pubmed.ncbi.nlm.nih.gov/24244138/)
- Zenke, Agnes & Gerstner 2015 †, *Nat Commun* 6:6922; abstract. [PMC4411307](https://pmc.ncbi.nlm.nih.gov/articles/PMC4411307/)
- Zhabotinsky 2000, *Biophys J* 79:2211; abstract. [PMID 11053103](https://pubmed.ncbi.nlm.nih.gov/11053103/)
- Ziegler et al. 2015 †, *J Neurosci* 35:1319; abstract. [PMID 25609644](https://pubmed.ncbi.nlm.nih.gov/25609644/)

Experimental papers cited for biochemistry (Jahr & Stevens 1990, Mulkey 1994, Lee 2000, Norimoto 2018, Oh 2015, Diering 2017 and others) are listed with their PubMed records in the source document.
