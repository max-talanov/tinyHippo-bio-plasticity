# How far the literature has gone with each plasticity process

Dec 7, 2026 · Max Talanov · Updated Dec 9, 2026: every citation checked in PubMed with its abstract read, a joint-breadth grade added, and grades from papers since 2012 only · Updated Dec 12, 2026: processes counted per single model, checked in full text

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
- **Largest single model.** The highest number of the 23 processes, this one included, that any one published model simulates together. It is a count for one paper and one model, not a total over the literature. Table 3 ranks the models.

**Pooled breadth is kept separately.** Earlier versions of this report gave "joint breadth" here: how many other processes appear with this one in at least one paper, added up over all papers. That total says nothing about what any single model does, so it now has its own table (Table 5), with a strict count for U3 and D4a.

**Two time windows.** Each grade is given twice: once over all years, and once from papers published in 2012 or later only. Papers older than 15 years are treated as outdated for the second set. The cutoff applies to models (levels 3–5). Levels 1–2 rest on experiments, and the experimental papers that the source document cites are kept in both windows.

Colour runs from cold to warm. For the levels: 🟦 1, 🟩 2, 🟨 3, 🟧 4, 🟥 5; a range such as 3–4 takes the colour of its lower level. For the number of processes: 🟦 0–1, 🟩 2–3, 🟨 4–6, 🟧 7–9, 🟥 10 or more.

A level of "2 (partial)" means that the sensor or the effector is still open. The grades describe the general literature, not this project's code; the last column of each table gives the project's own state.

**How a model is counted.** A process counts only if the model represents it explicitly. A generic Hebbian or STDP rule counts as U3 (calcium/kinase induction) and, if it also depresses, as D4a (rate- or calcium-dependent LTD). Decay of early-LTP that is not captured counts as D8. AMPA, NMDA or GABA_A currents count as U1, a slow consolidated weight as U6, and spontaneous reactivation of assemblies as U7. A model therefore gets a high count from simple rules as easily as from molecular detail.

## Summary

- **Rules are well simulated, pathways mostly are not.** Twenty-two of the 23 processes reach level 5 with some model; PRP competition (D9) has no simulation that we found. Only 10 reach level 5 as the named molecular pathway: U1, U2, U3, U4, U6, D1, D4a, D4b, D8 and D14. D4b reaches it only in striatum and cortex.
- **No single model covers even half of the 23 processes.** The largest has 10: Tomé, Sadeh & Clopath 2022, a spiking hippocampus–thalamus–cortex network of systems consolidation. Next are Zenke, Agnes & Gerstner 2015 with 8 and Li, Kulvicius & Tetzlaff 2016 with 7. Seven models have 6. Of the 73 studies counted, 52 have 4 or fewer.
- **The largest models use rules, not pathways.** In the two largest, consolidation is a second, slower weight and LTD is a term in an STDP rule. Models with explicit enzymes stop at 5: Smolen, Baxter & Byrne 2012 and Rodrigues et al. 2023, and Arslan 2026 by its abstract.
- **The 2012 cutoff changes little.** No process loses level 5 under "any model", and the largest model is recent for every process except D5. Under "named pathway" only D5 falls, from 4 to 2, and D7 from "3–4" to 3.
- **The tag–capture chain is modelled, but without fast release.** STC, early-LTP and late-LTP (U4–U6) have been simulated together since 2008, in networks of neurons with dendrites since 2016 (Kastellakis 2016) and in recurrent spiking networks since 2021 (Luboeinski & Tetzlaff 2021; Lehr 2022). STP has been combined with long-term plasticity (Costa 2015; Rodrigues 2023) and with a slow consolidated weight (Zenke 2015; Tomé 2022), but not, as far as we found, with tags and PRPs.
- **The weakest areas are the downscaling pathways that act offline.** SWR-triggered depression (D3), mGluR5 local-translation LTD (D7) and PRP competition (D9) have no named-pathway simulation that we found. Homer1a sleep scaling (D11) and complement pruning (D13) are modelled only as generic downscaling and generic pruning. The exception is new: the ubiquitin–proteasome system (D14) has an explicit model of how synthesis and degradation together set late-LTP (Smolen, Baxter & Byrne 2018).
- **The project's central combination has no precedent that we found.** No published model combines STP, tag and capture, imposed replay that captures replayed inputs, and depression of the inputs that were not replayed. The two nearest each have half of it: Tomé 2022 has STP, reactivation and consolidation but no tags or PRPs, and Li 2016 has tags, PRPs and heterosynaptic change but no STP or replay. Some of its pairs, such as STP with tag and capture, have never been simulated at all. This is a gap in our search, not proven absence (see Limits).

## Upscaling processes

**Table 1.** Grades for the eight upscaling processes, over all years and from 2012 on.

| # | Process | Any model | Named pathway | Largest single model | Any model, 2012+ | Named pathway, 2012+ | Largest single model, 2012+ | Biochemistry | Models and simulations | Joint simulation with | This project |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| U1 | Neurotransmission (AMPA, NMDA, GABA_A) | 🟥 5 | 🟥 5 | 🟥 10 | 🟥 5 | 🟥 5 | 🟥 10 | Receptor gating and Mg²⁺ block known (Jahr & Stevens 1990) | Kinetic receptor models (Destexhe, Mainen & Sejnowski 1994); AMPA and NMDA inside plasticity models (Cui 2016; Chindemi 2022; Rodrigues 2023) | U2, D1 (Markram, Wang & Tsodyks 1998); U3, D4a (Shouval, Bear & Cooper 2002; Arslan 2026); D10, D12 (Yeung 2004); D4b (Cui 2016); U4, U6 (Arslan 2026); U5 (Khan 2023); U2, U7, U8, D6 (Tomé 2022); D7 (Mäki-Marttunen 2020); D5 (Graupner & Brunel 2007) | AMPA, GABA_A run; NMDA planned |
| U2 | Short-term facilitation | 🟥 5 | 🟥 5 | 🟥 10 | 🟥 5 | 🟥 5 | 🟥 10 | Residual Ca²⁺, synaptotagmin 7 | Tsodyks–Markram model with facilitation (Markram, Wang & Tsodyks 1998); residual-calcium model (Dittman, Kreitzer & Regehr 2000) | U1, D1 (Markram 1998); U3, D4a (Chindemi 2022; Rodrigues 2023); D4b, D12 (Costa 2015); U6, D6, D10 (Zenke, Agnes & Gerstner 2015); U7, U8 (Tomé 2022) | Verified |
| U3 | Ca²⁺/kinase cascades | 🟥 5 | 🟥 5 | 🟥 10 | 🟥 5 | 🟥 5 | 🟥 10 | CaMKII, PKA, PKC, MAPK known | Lisman 1985 and 1989; Bhalla & Iyengar 1999; CaMKII–PP1 switch (Zhabotinsky 2000); calcium rules (Shouval 2002; Graupner & Brunel 2012); CaMKII, PKA and PKC (Mäki-Marttunen 2020); CaMKII and calcineurin with a joint readout (Rodrigues 2023); five pathways to ERK during L-LTP induction, with ERK activity as the output and no synaptic weight (Miningou Zobon 2021) | Every process except D2 and D9, mostly through STDP rules: D4a, D5 (Graupner & Brunel 2007); U2, D1 (Rodrigues 2023); U4, U5, U6, D8 (Luboeinski & Tetzlaff 2021); U7, U8 (Wei 2016); D14 (Miller 2005); D7 (Mäki-Marttunen 2020) | Lumped into g_Ca, planned S4–S5 |
| U4 | AMPAR trafficking, early-LTP | 🟥 5 | 🟥 5 | 🟧 7 | 🟥 5 | 🟥 5 | 🟧 7 | GluA1 insertion, PKA and CaMKII sites, lateral diffusion | Earnshaw & Bressloff 2006; receptor clusters (Shouval 2005); AMPAR phosphorylation (Castellani, Bazzani & Cooper 2009); 3D spiny dendrite (Antunes & Simoes-de-Souza 2018); GluA1 insertion by PKA and CaMKII, GluA2 removal by PKC, and a tetramer model for the conductance (Mäki-Marttunen 2020) | U3, U5, U6, D4a, D8 (Clopath 2008; Luboeinski & Tetzlaff 2021); D5 (Barrett 2009; Ziegler 2015); D6 (Triesch 2018; Antunes 2018); D12 (Triesch 2018); D14 (Smolen 2018; Helfer & Shultz 2018); U7, D13 (Iatropoulos 2025); U1 (Arslan 2026); D7 (Mäki-Marttunen 2020) | Carried by T, planned S4 |
| U5 | Synaptic tagging and capture | 🟥 5 | 🟧 4 | 🟧 7 | 🟥 5 | 🟧 4 | 🟧 7 | Tag molecules partly known (CaMKII for LTP, ERK for LTD); PRPs partly known (PKMζ, Arc, BDNF); the tag as a molecule is open | Frey & Morris 1997 (hypothesis); Clopath 2008; Barrett 2009; Smolen, Baxter & Byrne 2012; Ziegler 2015; PRP location (O'Donnell & Sejnowski 2014; Kastellakis 2016); tag candidates CaMKII, PKA and ERK (Khan 2023); actin as the tag (Thomas 2025) | U3, U4, U6, D4a, D8 (Clopath 2008; Luboeinski & Tetzlaff 2021; Lehr 2022); D5 (Barrett 2009; Ziegler 2015); D12 (Kastellakis 2016); U1 (Khan 2023); D6 (Li 2016); U7 as synaptic reactivation (Smolen 2020) | Specified, not built (S4) |
| U6 | Transcription, late-LTP | 🟥 5 | 🟥 5 | 🟥 10 | 🟥 5 | 🟥 5 | 🟥 10 | CREB, PKA, MAPK, PKMζ, BDNF known | Smolen, Baxter & Byrne 2006 and 2012; Jain & Bhalla 2009; PKMζ maintenance (Helfer & Shultz 2018); labile and stable weights on two timescales (Gastaldi 2019; Li & van Rossum 2020) | U3, U4, U5, D4a, D8 (Clopath 2008; Luboeinski & Tetzlaff 2021); D5 (Barrett 2009; Ziegler 2015); D6, D12 (Zenke, Agnes & Gerstner 2015); D14 (Smolen 2018; Helfer & Shultz 2018); U7, D13 (Iatropoulos 2025); U1 (Khan 2023); U2, D1, U8, D10 (Tomé 2022) | w_cap, planned S4 |
| U7 | SWR replay | 🟥 5 | 🟨 3–4 | 🟥 10 | 🟥 5 | 🟨 3–4 | 🟥 10 | Circuit mechanism (CA3 recurrents, PV interneurons) known; no biochemistry needed for the event itself | Replay through STD (Romani & Tsodyks 2015; Pietras 2022); replay learned by STDP (Haga & Fukai 2018; Ecker et al. 2022; Baron 2026) | D1 (Haga & Fukai 2018; Pietras 2022); U3, D4a (Baron 2026; Jauch 2024); U8 (Wei 2016; Singh 2022); U1, U2, D6, D10 (Tomé 2022); U5 (Smolen 2020); U4, U6, D12, D13 (Iatropoulos 2025); D13 with reactivation at rest (Fauth & van Rossum 2019) | Imposed input only, planned S4 |
| U8 | System consolidation | 🟥 5 | 🟩 2 (partial) | 🟥 10 | 🟥 5 | 🟩 2 (partial) | 🟥 10 | Cortical engram maturation and hippocampal disengagement known at the circuit level; molecular cascade mostly open | Alvarez & Squire 1994; McClelland, McNaughton & O'Reilly 1995; Káli & Dayan 2004; Remme et al. 2021; Helfer & Shultz 2020; Singh, Norman & Schapiro 2022 | U3, U7 (Káli & Dayan 2004); D4a, U7 (Wei 2016); U7, D1 (Singh 2022); U3 (Remme 2021; Helfer & Shultz 2020); U1, U2, U6, D1, D6, D10 (Tomé 2022) | Out of scope |

## Downscaling pathways

**Table 2.** Grades for the fifteen downscaling pathways, in the order of Table 2 in the source document, over all years and from 2012 on.

| # | Pathway | Any model | Named pathway | Largest single model | Any model, 2012+ | Named pathway, 2012+ | Largest single model, 2012+ | Biochemistry | Models and simulations | Joint simulation with | This project |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D1 | Vesicle-pool depletion | 🟥 5 | 🟥 5 | 🟥 10 | 🟥 5 | 🟥 5 | 🟥 10 | Readily releasable pool and vesicle cycle known | Tsodyks & Markram 1997; Dittman, Kreitzer & Regehr 2000; mesoscopic network with STD (Pietras 2022) | U1, U2 (Markram 1998); U3, D4a (Deperrois & Graupner 2020); D4b (Costa 2015); U7, D12 (Haga & Fukai 2018); D2 (Saito 2013); U6, D6, D10 (Zenke, Agnes & Gerstner 2015); U8 (Tomé 2022); D13 (Fauth & van Rossum 2019) | Verified, in circuit |
| D3 | SWR-triggered NMDAR depression | 🟥 5 | 🟩 2 (partial) | 🟩 3 | 🟥 5 | 🟩 2 (partial) | 🟩 3 | Sensor known (NMDAR during ripples, Norimoto 2018); effector unresolved | Up-state depression of inputs that do not drive the cell, simulated in cortex (González-Rueda 2018) | U3, D4a: STDP in wake, then the Up-state rule in sleep (González-Rueda 2018). Not ripple-triggered, and no model of the named pathway | Candidate |
| D2 | Presynaptic GPCR inhibition (A1R, GABA_B, mGluR II/III) | 🟥 5 | 🟩 2 | 🟩 2 | 🟥 5 | 🟩 2 | 🟩 2 | Gβγ inhibition of VGCCs and of SNARE release known | Presynaptic inhibition that lowers the paired-pulse ratio, in a cortical network (Saito et al. 2013); no model of a named receptor that we found | D1 (Saito 2013). We found no A1R, GABA_B or mGluR model joined with long-term plasticity | A1R verified, not in circuit |
| D4a | NMDAR → calcineurin/PP1 LTD | 🟥 5 | 🟥 5 | 🟥 10 | 🟥 5 | 🟥 5 | 🟥 10 | Calcineurin, inhibitor-1, PP1, GluA1-S845 known (Mulkey 1994; Lee 2000) | Lisman 1989; Shouval 2002; Graupner & Brunel 2007 and 2012; Castellani, Bazzani & Cooper 2009; calcineurin and CaMKII in a stochastic CA1 spine (Rodrigues 2023); a calcium-activated phosphatase, lumping PP2A and calcineurin, that sets the LTD tag (Smolen, Baxter & Byrne 2012); calcineurin, inhibitor-1 and PP1 acting on GluA1-S845, in a model whose LTD runs through GluA2 (Mäki-Marttunen 2020) | Every process except D2, D4b, D7, D9 and D14 (and D5 from 2012), mostly through STDP rules: U3, D5 (Graupner & Brunel 2007); D10, D12 (Yeung 2004; Zenke 2013); U2, D1 (Rodrigues 2023); U4, U5, U6, D8 (Luboeinski & Tetzlaff 2021); D6 (Zenke 2015; Antunes 2018); D11 (Capone 2019); D3 (González-Rueda 2018); D13 (Deger 2018) | Candidate (two thresholds, Eq. 8) |
| D4b | Endocannabinoid → CB1 t-LTD | 🟥 5 | 🟥 5 (striatum, cortex) | 🟨 5 | 🟥 5 | 🟥 5 (striatum, cortex) | 🟨 5 | eCB synthesis, CB1, presynaptic NMDAR known (Sjöström 2003); astrocyte and calcineurin steps at CA3→CA1 (Andrade-Talavera 2016) | Kinetic eCB model of bidirectional STDP (Cui et al. 2016); eCB and NMDAR pathways in striatal STDP (Vignoud et al. 2018) | U1, U3 (Cui 2016); U3 (Vignoud 2018); U2, D1, D12, with presynaptic LTD as a phenomenological rule (Costa 2015) | Open; developmental in adult CA1 |
| D5 | PP1 depotentiation | 🟥 5 | 🟧 4 | 🟨 6 | 🟥 5 | 🟩 2 | 🟨 5 | LFS, NMDAR, A1R and PP1 known (O'Dell & Kandel 1994; Huang 1999) | Reversal of the CaMKII–PP1 switch (Zhabotinsky 2000; Graupner & Brunel 2007); depotentiation in state and tag models (Barrett 2009; Ziegler 2015) | U3, D4a (Graupner & Brunel 2007); D14 (Miller 2005); U4, U5, U6, D8 (Barrett 2009; Ziegler 2015). Tag reset by LFS (Sajikumar & Frey 2004) has no simulation that we found | Candidate (Eq. 10) |
| D6 | IP3R/calcineurin heterosynaptic depression | 🟥 5 | 🟩 2 | 🟥 10 | 🟥 5 | 🟩 2 | 🟥 10 | IP3R, calcineurin, group I mGluR required (Oh 2015) | Phenomenological heterosynaptic rule (Zenke, Agnes & Gerstner 2015); receptor-pool competition (Triesch, Vo & Hafner 2018); AMPAR trafficking in a spiny dendrite (Antunes & Simoes-de-Souza 2018); adenosine-dependent weight dependence (Bannon et al. 2017) | U1, U2, U3, U6, D1, D4a, D10 (Zenke 2015; Tomé 2022); U5, D8 (Li 2016); D13 (Deger 2018); U4, D12 (Triesch 2018); U4, D4a (Antunes 2018); U3 (Bannon 2017). No model of the IP3R/calcineurin chain that we found | Candidate (Eq. 13) |
| D7 | mGluR5 → local-translation LTD | 🟥 5 | 🟨 3–4 | 🟨 4 | 🟥 5 | 🟨 3 | 🟨 4 | mGluR5, Arc, STEP, MAP1B, FMRP known (Huber 2000; Waung 2008) | mGluR → PKC → GluA2 phosphorylation and endocytosis, without the translation step (Mäki-Marttunen 2020); kinetic models of dendritic translation model synthesis, not the LTD readout (Jain & Bhalla 2009; Khlebodarova 2020) | U1, U3, U4 (Mäki-Marttunen 2020), as mGluR-driven LTD without translation. No model of the Arc translation step joined with other processes that we found | Deferred |
| D9 | PRP competition | 🟩 2 (partial) | 🟩 2 (partial) | 🟦 0 | 🟩 2 (partial) | 🟩 2 (partial) | 🟦 0 | Finite pool and the role of degradation shown (Fonseca 2004, 2006); potentiated inputs compete for PRPs in a winner-take-all phase (Sajikumar, Morris & Korte 2014); the competing proteins are not identified | None that we found. Nearest: a shared PRP pool that capture does not consume (Clopath 2008; Barrett 2009); where PRPs are made (O'Donnell & Sejnowski 2014; Kastellakis 2016); a limited reservoir of stabilising entities (Kastner 2016); competition for receptors, not PRPs (Triesch 2018) | None that we found | Not in the equations (Eq. 11 proposed) |
| D10 | GluN2A/2B threshold shift (BCM) | 🟥 5 | 🟨 3–4 | 🟥 10 | 🟥 5 | 🟨 3–4 | 🟥 10 | Subunit switch shown in visual cortex (Philpot 2001); a CA1 source is missing | BCM (Bienenstock, Cooper & Munro 1982); calcium rule with homeostatic calcium, giving metaplasticity (Yeung et al. 2004); triplet STDP with a homeostatically modulated LTD rate, mapped to BCM (Zenke, Hennequin & Gerstner 2013); explicit GluN2A and GluN2B channels whose ratio shifts the threshold with age, not with activity (Rodrigues 2023) | U1, U3, D4a, D12 (Yeung 2004; Zenke 2013); U2, U6, D1, D6 (Zenke, Agnes & Gerstner 2015); U7, U8 (Tomé 2022) | Candidate (Eq. 9) |
| D11 | Homer1a–mGluR5 sleep scaling | 🟥 5 | 🟩 2 | 🟩 3 | 🟥 5 | 🟩 2 | 🟩 3 | Homer1a, mGluR5, GluA1 dephosphorylation known (Diering 2017) | Sleep-dependent renormalisation (Olcese, Esser & Tononi 2010); down-selection in sleep (Hashmi, Nere & Tononi 2013); STDP during slow oscillations (Capone 2019); which rules depress in NREM sleep (Kinoshita 2025) | U3, D4a (Olcese 2010; Capone 2019; Kinoshita 2025). Homer1a itself not modelled that we found | Deferred (Eq. 14) |
| D8 | Constitutive GluA2 endocytosis | 🟥 5 | 🟥 5 | 🟧 7 | 🟥 5 | 🟥 5 | 🟧 7 | PICK1, GluA2 C-tail, interference peptides known (Migues 2016; Dong 2015) | Constitutive cycling (Earnshaw & Bressloff 2006); decay of unconsolidated LTP in STC models; endocytosis of GluA2-containing AMPARs, inhibited by PKMζ, with rescue of late-LTP when it is blocked (Helfer & Shultz 2018); constitutive endocytosis in a spiny dendrite (Antunes & Simoes-de-Souza 2018) | U4, D4a (Earnshaw & Bressloff 2006); U3, U5, U6 as the decay term (Clopath 2008; Luboeinski & Tetzlaff 2021); D5 (Barrett 2009; Ziegler 2015); D6 (Li 2016; Antunes 2018); U6, D14 (Helfer & Shultz 2018). Slow erosion of established memory (Migues 2016) not modelled that we found | Planned S4 (τ_tag) |
| D14 | Ubiquitin–proteasome system and protein turnover | 🟥 5 | 🟥 5 | 🟨 4 | 🟥 5 | 🟥 5 | 🟨 4 | Mdm2 → PSD-95, proteasome, protein half-lives known (Ehlers 2003; Colledge 2003; Dörrbaum 2018); role in LTD contested (Citri 2009) | Turnover problem (Crick 1984); kinase switch insensitive to turnover (Lisman 1985); CaMKII switch under turnover (Miller et al. 2005); synthesis and proteasomal degradation of positive and negative regulators during E-LTP to L-LTP (Smolen, Baxter & Byrne 2018); PKMζ maintenance despite short-lived molecules (Helfer & Shultz 2018); receptor maintenance by synthesis and recycling (Khlebodarova 2020) | U3, D5 (Miller 2005); U4, U6 with an explicit proteasome, reproducing the Fonseca 2006 paradox (Smolen 2018); U4, U6 (Helfer & Shultz 2018) | Candidate (Eqs. 16, 17) |
| D12 | CaMKIV/TNFα synaptic scaling | 🟥 5 | 🟩 2 (partial) | 🟨 6 | 🟥 5 | 🟩 2 (partial) | 🟨 6 | CaMKIV, TNFα, Arc, β3 integrin implicated; much of it culture data | Multiplicative scaling (van Rossum, Bi & Turrigiano 2000; Tetzlaff 2011); fast scaling from a shared receptor pool (Triesch 2018); scaling that emerges from consolidation with replay (Iatropoulos 2025) | U3, D4a (van Rossum 2000; Zenke 2013); U1, D10 (Yeung 2004; Zenke 2013); U4, D6 (Triesch 2018); U5, U6 (Kastellakis 2016); U2, D1, D4b (Costa 2015); D1, U7 (Haga & Fukai 2018); U4, U6, U7, D13 (Iatropoulos 2025) | Candidate (Eq. 15) |
| D13 | Complement pruning, Rac1/cofilin forgetting | 🟥 5 | 🟩 2 | 🟨 6 | 🟥 5 | 🟩 2 | 🟨 6 | C1q, C3, CR3, microglia (Wang 2020); Rac1/cofilin (Shuai 2010) | Structural plasticity models (Fauth, Wörgötter & Tetzlaff 2015; Deger, Seeholzer & Gerstner 2018; Fauth & van Rossum 2019); pruning from consolidation with replay (Iatropoulos 2025) | U3, D4a, D6 (Deger 2018); U3, U7, D1, D4a (Fauth & van Rossum 2019); U4, U6, U7, D12 (Iatropoulos 2025). No complement or microglia model joined with synaptic plasticity that we found | Deferred |

## How the processes have been combined

**Table 3.** Published models ranked by how many of the 23 processes they simulate in one model. All models with four or more are listed. † marks papers from 2012 on; * marks counts that rest on the abstract only, because the full text is not open.

| Study | Processes in one model | Which | Preparation or network | Missing for this project |
| --- | --- | --- | --- | --- |
| Tomé, Sadeh & Clopath 2022 † | 🟥 10 | U1, U2, U3, U6, U7, U8, D1, D4a, D6, D10 | Hippocampus–thalamus–cortex spiking network; engrams reactivate during consolidation | Tags and PRPs, ripples as events, named pathways |
| Zenke, Agnes & Gerstner 2015 † | 🟧 8 | U1, U2, U3, U6, D1, D4a, D6, D10 | Recurrent E/I spiking network over hours; D10 in a subset of runs | Tags and PRPs, replay, named pathways |
| Li, Kulvicius & Tetzlaff 2016 † | 🟧 7 | U3, U4, U5, U6, D4a, D6, D8 | Neighbouring synapses on a dendrite, calcium rule with tags and proteins | STP, replay, network |
| Clopath et al. 2008 | 🟨 6 | U3, U4, U5, U6, D4a, D8 | Single synapse (TagTriC), with cross-tagging | STP, replay, offline downscaling |
| Barrett et al. 2009 | 🟨 6 | U4, U5, U6, D4a, D5, D8 | Single synapse, state model with depotentiation | STP, sign from calcium, replay |
| Kastner et al. 2016 † | 🟨 6 | U1, U3, U4, U5, U6, D4a | Synapse models with reconsolidation | STP, replay |
| Haga & Fukai 2018 † | 🟨 6 | U1, U2, U3, U7, D1, D12 | CA3 network with reverse replay; D12 is weight normalisation in one set of runs | Tag and capture, offline depression |
| Luboeinski & Tetzlaff 2021 † | 🟨 6 | U3, U4, U5, U6, D4a, D8 | Recurrent spiking network with assemblies | STP, SWR replay, offline downscaling |
| Lehr, Luboeinski & Tetzlaff 2022 † | 🟨 6 | U3, U4, U5, U6, D4a, D8 | The same network, with STC gated by neuromodulators | STP, SWR replay, offline downscaling |
| Iatropoulos, Gerstner & Brea 2025 † | 🟨 6 | U3, U4, U6, U7, D12, D13 | Abstract network with two-factor synapses, consolidated by replay | STP, named pathways, hippocampal circuit |
| Yeung et al. 2004 * | 🟨 5 | U1, U3, D4a, D10, D12 | Calcium rule with NMDAR and homeostatic calcium | Tag and capture, STP |
| Smolen, Baxter & Byrne 2012 † | 🟨 5 | U3, U4, U5, U6, D4a | Biochemical PKMζ model with cross-capture | STP, replay, network |
| Zenke, Hennequin & Gerstner 2013 † | 🟨 5 | U1, U3, D4a, D10, D12 | Recurrent network; metaplasticity and scaling tested as alternatives | Tag and capture, STP, replay |
| Ziegler et al. 2015 † * | 🟨 5 | U4, U5, U6, D5, D8 | Three-layer synapse model, linked to behaviour | STP, replay, network |
| Costa et al. 2015 † | 🟨 5 | U2, U3, D1, D4b, D12 | Pre- and postsynaptic STDP with the TM model; D4b is phenomenological | Tag and capture, replay |
| Kastellakis, Silva & Poirazi 2016 † | 🟨 5 | U3, U5, U6, D4a, D12 | Network with active dendrites; PRPs somatic, local or both | STP, replay, sleep |
| Fauth & van Rossum 2019 † | 🟨 5 | U3, U7, D1, D4a, D13 | Assemblies that reactivate at rest, with synapse turnover | Tag and capture, named pathways |
| Chindemi et al. 2022 † | 🟨 5 | U1, U2, U3, D1, D4a | Detailed neocortical connections, calcium rule | Tag and capture, replay |
| Rodrigues et al. 2023 † | 🟨 5 | U1, U2, U3, D1, D4a | Stochastic CA3→CA1 spine with CaMKII and calcineurin | Tag and capture, replay, network |
| Ecker et al. 2025 † | 🟨 5 | U1, U2, U3, D1, D4a | Large detailed cortical network with the Chindemi rule | Tag and capture, replay |
| Arslan et al. 2026 † * | 🟨 5 | U1, U3, U4, U6, D4a | Biochemical model of early and late LTP and LTD | STP, replay, offline downscaling |
| Graupner & Brunel 2007 | 🟨 4 | U1, U3, D4a, D5 | CaMKII, calcineurin, inhibitor-1 and PP1 switch | Tag and capture, STP, replay |
| Hiratani & Fukai 2014 † | 🟨 4 | U3, D1, D4a, D12 | Recurrent network with assemblies | Tag and capture, replay |
| Wei, Krishnan & Bazhenov 2016 † * | 🟨 4 | U3, U7, U8, D4a | Thalamocortical network in slow-wave sleep; replay as input | Hippocampal capture, named pathways |
| Deger, Seeholzer & Gerstner 2018 † | 🟨 4 | U3, D4a, D6, D13 | Multi-contact synapses with rewiring | Tag and capture, STP, replay |
| Smolen, Baxter & Byrne 2018 † | 🟨 4 | U4, U6, D8, D14 | State model with an explicit proteasome | STP, replay, network |
| Helfer & Shultz 2018 † | 🟨 4 | U4, U6, D8, D14 | PKMζ and GluA2 loops at one synapse | STP, replay, induction |
| Antunes & Simoes-de-Souza 2018 † | 🟨 4 | U4, D4a, D6, D8 | AMPAR trafficking in a 3D spiny dendrite | STP, capture, replay |
| Mäki-Marttunen et al. 2020 † | 🟨 4 | U1, U3, U4, D7 | Biochemical model of cortical spines; D7 without translation | Tag and capture, STP, replay |
| Smolen, Baxter & Byrne 2020 † | 🟨 4 | U3, U5, U6, U7 | Kinase feedback and tagging with synaptic reactivation | STP, network, LTD |
| Khan, Kulasiri & Samarasinghe 2023 † * | 🟨 4 | U1, U3, U5, U6 | Single spine, CaMKII, PKA and ERK as tag candidates | Network, STP, downscaling |

Models with three processes. Before 2012: Markram, Wang & Tsodyks 1998 (U1, U2, D1); van Rossum, Bi & Turrigiano 2000 (U3, D4a, D12); Shouval, Bear & Cooper 2002 (U1, U3, D4a); Káli & Dayan 2004 (U3, U7, U8); Miller et al. 2005 (U3, D5, D14); Earnshaw & Bressloff 2006 (U4, D4a, D8); Smolen, Baxter & Byrne 2006 (U3, U5, U6); Olcese, Esser & Tononi 2010 (U3, D4a, D11); Tetzlaff et al. 2011 (U3, D4a, D12). From 2012: Cui et al. 2016 (U1, U3, D4b); Triesch, Vo & Hafner 2018 (U4, D6, D12); González-Rueda et al. 2018 (U3, D3, D4a); Capone et al. 2019 (U3, D4a, D11); Deperrois & Graupner 2020 (U3, D1, D4a); Ecker et al. 2022 (U1, U3, U7); Fuchsberger et al. 2022 (U3, U6, D4a); Singh, Norman & Schapiro 2022 (U7, U8, D1); Jauch et al. 2024 (U3, U7, D4a); Kinoshita et al. 2025 (U3, D4a, D11); Baron et al. 2026 (U3, U7, D4a).

**Table 4.** What changes when only papers from 2012 on count.

| # | What changes from 2012 | Older models that no longer count | Recent models that carry the grade |
| --- | --- | --- | --- |
| D5 | Named 4 → 2; largest model 6 → 5 | Zhabotinsky 2000; Graupner & Brunel 2007; Miller 2005; Barrett 2009 | Ziegler 2015 only, as a phenomenological depotentiation |
| D7 | Named 3–4 → 3 | Jain & Bhalla 2009 | Khlebodarova 2020 (local translation, not the LTD) |

**Table 5.** Pooled breadth: how many of the other 22 processes appear together with this one in at least one paper, added up over all papers. The strict count uses only models with explicit biochemistry: for U3, named kinases or calcium-driven enzymes; for D4a, LTD produced by an explicit phosphatase. It is given for these two because any STDP rule otherwise counts as both.

| # | Pooled breadth | Pooled breadth, 2012+ | Strict | Strict, 2012+ |
| --- | --- | --- | --- | --- |
| U1 | 🟥 15 | 🟥 14 | – | – |
| U2 | 🟥 11 | 🟥 11 | – | – |
| U3 | 🟥 20 | 🟥 18 | 🟥 12 | 🟥 10 |
| U4 | 🟥 13 | 🟥 13 | – | – |
| U5 | 🟥 10 | 🟥 10 | – | – |
| U6 | 🟥 16 | 🟥 16 | – | – |
| U7 | 🟥 13 | 🟥 13 | – | – |
| U8 | 🟧 9 | 🟧 9 | – | – |
| D1 | 🟥 13 | 🟥 13 | – | – |
| D2 | 🟦 1 | 🟦 1 | – | – |
| D3 | 🟩 2 | 🟩 2 | – | – |
| D4a | 🟥 17 | 🟥 16 | 🟧 8 | 🟧 7 |
| D4b | 🟨 5 | 🟨 5 | – | – |
| D5 | 🟧 8 | 🟨 4 | – | – |
| D6 | 🟥 14 | 🟥 14 | – | – |
| D7 | 🟩 3 | 🟩 3 | – | – |
| D8 | 🟧 8 | 🟧 8 | – | – |
| D9 | 🟦 0 | 🟦 0 | – | – |
| D10 | 🟥 10 | 🟥 10 | – | – |
| D11 | 🟩 2 | 🟩 2 | – | – |
| D12 | 🟥 13 | 🟥 13 | – | – |
| D13 | 🟧 8 | 🟧 8 | – | – |
| D14 | 🟨 5 | 🟩 3 | – | – |

The strict partners from 2012 on are U1, U2, U4, U5, U6, U7, D1, D4a, D4b, D7 for U3, from Smolen 2012 and 2020, Cui 2016, Mäki-Marttunen 2020, Khan 2023, Rodrigues 2023 and Arslan 2026; and U1, U2, U3, U4, U5, U6, D1 for D4a, from Smolen 2012 and Rodrigues 2023.

**Pairs that matter for the next stages.**

- **STP with tag and capture (U2, D1 with U5).** We found no simulation. The nearest, Zenke, Agnes & Gerstner 2015 and Tomé 2022, join STP with a slow consolidated weight, without tags or PRPs. S3e, which tests whether tag amplitude follows B(f), would be the first.
- **Replay with capture (U7 with U5).** We found no model with replay events that drive capture. Recurrent STC networks consolidate through spontaneous activity, not through ripples (Luboeinski & Tetzlaff 2021; Lehr 2022). Iatropoulos 2025 consolidates two-factor synapses by replay, and Tomé 2022 consolidates engrams by reactivation, both without tags or PRPs. Jauch 2024 simulates ripples that strengthen synapses by STDP, also without tags. Smolen 2020 is the closest: reactivation of strong synapses drives repeated tagging, but at a single synapse and not as a replay event.
- **Replay with selective depression (U7 with D3).** No simulation of the named pathway. Up-state depression of non-driving inputs has been simulated in cortex (González-Rueda 2018). In assemblies that reactivate at rest, connections outside the assemblies decay and vanish (Fauth & van Rossum 2019), which is the closest result to Eq. 12.
- **Two-threshold sign with tag and capture (D4a with U5).** Simulated in recurrent networks (Luboeinski & Tetzlaff 2021) and at a single synapse (Clopath 2008; Barrett 2009), so Eq. 8 has a direct precedent.
- **Heterosynaptic change with capture (D6 with U5).** Simulated: Li, Kulvicius & Tetzlaff 2016 tag and consolidate heterosynaptic changes with the same calcium rule, a direct precedent for joining Eq. 13 to capture.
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
- **Breadth** rose for most processes. The current values are in Table 5.

**What the full-text check changed.** On 12 December 2026 we checked the coverage of each model in the full text wherever it is open, and searched by author for larger models. This replaced several counts taken from abstracts:

- **The largest model has 10 processes, not 6.** Zenke, Agnes & Gerstner 2015 also has STP, AMPA and NMDA currents and homeostatic LTD (8, was 5). Eight models are new here: Tomé 2022, Li 2016, Rodrigues 2023, Chindemi 2022, Ecker 2025, Hiratani & Fukai 2014, Smolen 2020 and Jauch 2024.
- **Mäki-Marttunen 2020: our correction of 10 December was wrong.** It relied on a truncated text. The full text does model calcineurin, inhibitor-1 and PP1 acting on GluA1-S845. Its LTD still runs through PKC and GluA2 endocytosis, so it stays under D7.
- **D4a named pathway, 2012+** returns from "3–4" to 5. Rodrigues 2023 simulates LTD with explicit calcineurin, and Smolen 2012 with a lumped calcium-activated phosphatase.
- **D8 named pathway** rises to 5 in both windows: Helfer & Shultz 2018 model GluA2 endocytosis explicitly.
- **D10 named pathway, 2012+** rises from "2 (partial)" to "3–4": Rodrigues 2023 has explicit GluN2A and GluN2B channels, but their ratio changes with age, not activity.
- **Removed.** Deperrois & Graupner 2020 model short-term depression only, not facilitation (U2). Costa 2015 has no postsynaptic LTD (D4a). Ecker 2022 and Haga & Fukai 2018 use a symmetric STDP rule without LTD (D4a). Vignoud 2018 has LTD only through endocannabinoids (D4a). Fuchsberger 2022 has no tag (U5).
- **Miningou Zobon 2021** models ERK activation, not late-LTP itself, and counts for U3 only.

## Limits

- **Depth of the check.** Every citation resolved in PubMed and every abstract was read. Where the full text is open, we searched it for each process and read the passages that mention it; we did not read the papers end to end, and supplementary files were not checked. Five of the models in Table 3 are counted from the abstract only (marked *), so their counts may be too low.
- **The 2012+ search was one pass.** We ran about 25 PubMed queries, one or two per process, and read the top 12–15 hits of each. Models that do not use our keywords in their title or abstract were missed, so the 2012+ grades are lower bounds. The author search of 12 December found the largest model, Tomé 2022, which the keyword searches had missed, so a larger one may still exist.
- **Markram, Wang & Tsodyks 1998.** Its abstract reports facilitation and depression at the same axon but does not mention the model. That this paper added facilitation to the TM model rests on Costa 2015, whose methods cite it for that.
- **Completeness.** "None that we found" means our search found nothing, not that nothing exists. The largest-model and pooled counts are lower bounds: a study we missed can only raise them.
- **Counting rule.** The counts depend on treating a generic STDP rule as U3 and D4a, a slow weight as U6, and decay of uncaptured early-LTP as D8. Under a rule that asks for explicit molecules, the network models at the top of Table 3 would drop sharply.
- **Analogues.** Several 2012+ entries are analogues, not the process itself: reactivation at rest (Fauth & van Rossum 2019), engram reactivation (Tomé 2022), synaptic reactivation (Smolen 2020) and replay in an abstract network (Iatropoulos 2025) count as U7, and generic sleep downscaling counts as D11.
- **Grade boundaries.** "Named pathway" grades are judgement calls. A model counts when it represents the sensor or the effector explicitly, not when it reproduces the same rule.
- **Preparations.** Many level-5 models come from cortex, striatum or abstract networks, not adult CA1. The source document's plausibility column (Table 2 there) still applies.

## Sources

All found in PubMed or at the publisher on 7–12 December 2026, and all read at least at abstract level. Entries marked "full text" were also searched in the full text for the claim this report makes. Papers from 2012 on are marked †.

- Alvarez & Squire 1994, *PNAS* 91:7041; abstract. [PMID 8041742](https://pubmed.ncbi.nlm.nih.gov/8041742/)
- Antunes & Simoes-de-Souza 2018 †, *Sci Rep* 8:10349; full text. [PMID 29985438](https://pubmed.ncbi.nlm.nih.gov/29985438/)
- Arslan et al. 2026 †, *Neurobiol Learn Mem* 226:108184; abstract. [PMID 42331308](https://pubmed.ncbi.nlm.nih.gov/42331308/)
- Bannon et al. 2017 †, *J Neurosci* 37:1439; abstract. [PMID 28028196](https://pubmed.ncbi.nlm.nih.gov/28028196/)
- Baron, Diba & Amarasingham 2026 †, *Hippocampus* 36:e70089; full text. [PMID 41964401](https://pubmed.ncbi.nlm.nih.gov/41964401/)
- Barrett et al. 2009, *PLoS Comput Biol* 5:e1000259; full text. [PMID 19148264](https://pubmed.ncbi.nlm.nih.gov/19148264/)
- Bhalla & Iyengar 1999, *Science* 283:381; abstract. [PMID 9888852](https://pubmed.ncbi.nlm.nih.gov/9888852/)
- Bienenstock, Cooper & Munro 1982, *J Neurosci* 2:32; abstract. [PMID 7054394](https://pubmed.ncbi.nlm.nih.gov/7054394/)
- Capone et al. 2019 †, *Sci Rep* 9:8990; full text. [PMID 31222151](https://pubmed.ncbi.nlm.nih.gov/31222151/)
- Castellani, Bazzani & Cooper 2009, *PNAS* 106:14091; abstract. [PMID 19666550](https://pubmed.ncbi.nlm.nih.gov/19666550/)
- Chindemi et al. 2022 †, *Nat Commun* 13:3038; full text. [PMID 35650191](https://pubmed.ncbi.nlm.nih.gov/35650191/)
- Clopath et al. 2008, *PLoS Comput Biol* 4:e1000248; full text. [PMID 19112486](https://pubmed.ncbi.nlm.nih.gov/19112486/)
- Costa et al. 2015 †, *eLife* 4:e09457; full text. [PMID 26308579](https://pubmed.ncbi.nlm.nih.gov/26308579/)
- Cui et al. 2016 †, *eLife* 5:e13185; full text. [doi:10.7554/eLife.13185](https://doi.org/10.7554/eLife.13185)
- Deger, Seeholzer & Gerstner 2018 †, *Cereb Cortex* 28:1396; full text. [PMID 29300903](https://pubmed.ncbi.nlm.nih.gov/29300903/)
- Deperrois & Graupner 2020 †, *PLoS Comput Biol* 16:e1008265; full text. [PMID 32976516](https://pubmed.ncbi.nlm.nih.gov/32976516/)
- Destexhe, Mainen & Sejnowski 1994, *J Comput Neurosci* 1:195; abstract. [PMID 8792231](https://pubmed.ncbi.nlm.nih.gov/8792231/)
- Dittman, Kreitzer & Regehr 2000, *J Neurosci* 20:1374; abstract. [PMID 10662828](https://pubmed.ncbi.nlm.nih.gov/10662828/)
- Earnshaw & Bressloff 2006, *J Neurosci* 26:12362; abstract. [PMID 17122061](https://pubmed.ncbi.nlm.nih.gov/17122061/)
- Ecker et al. 2022 †, *eLife* 11:e71850; full text. [PMID 35040779](https://pubmed.ncbi.nlm.nih.gov/35040779/)
- Ecker et al. 2025 †, *eLife* 13:RP101850; full text. [PMID 40608402](https://pubmed.ncbi.nlm.nih.gov/40608402/)
- Fauth & van Rossum 2019 †, *eLife* 8:e43717; full text. [PMID 31074745](https://pubmed.ncbi.nlm.nih.gov/31074745/)
- Fauth, Wörgötter & Tetzlaff 2015 †, *PLoS Comput Biol* 11:e1004031, full text ([PMID 25590330](https://pubmed.ncbi.nlm.nih.gov/25590330/)) and 11:e1004684, full text ([PMID 26713858](https://pubmed.ncbi.nlm.nih.gov/26713858/))
- Fuchsberger et al. 2022 †, *eLife* 11:e81071; full text. [PMID 36226826](https://pubmed.ncbi.nlm.nih.gov/36226826/)
- Gastaldi, Muscinelli & Gerstner 2019 †, *Front Comput Neurosci* 13:78; full text. [PMID 31798436](https://pubmed.ncbi.nlm.nih.gov/31798436/)
- González-Rueda et al. 2018 †, *Neuron* 97:1244; full text. [PMID 29503184](https://pubmed.ncbi.nlm.nih.gov/29503184/)
- Graupner & Brunel 2007, *PLoS Comput Biol* 3:e221; full text. [PMID 18052535](https://pubmed.ncbi.nlm.nih.gov/18052535/)
- Graupner & Brunel 2012 †, *PNAS* 109:3991; abstract. [PMID 22357758](https://pubmed.ncbi.nlm.nih.gov/22357758/)
- Haga & Fukai 2018 †, *eLife* 7:e34171; full text. [doi:10.7554/eLife.34171](https://doi.org/10.7554/eLife.34171)
- Hashmi, Nere & Tononi 2013 †, *Front Neurol* 4:148; full text. [PMID 24151486](https://pubmed.ncbi.nlm.nih.gov/24151486/)
- Helfer & Shultz 2018 †, *PLoS Comput Biol* 14:e1006147; full text. [PMID 29813048](https://pubmed.ncbi.nlm.nih.gov/29813048/)
- Helfer & Shultz 2020 †, *Hippocampus* 30:659; abstract. [PMID 31872960](https://pubmed.ncbi.nlm.nih.gov/31872960/)
- Hiratani & Fukai 2014 †, *PLoS One* 9:e101535; full text. [PMID 25007209](https://pubmed.ncbi.nlm.nih.gov/25007209/)
- Iatropoulos, Gerstner & Brea 2025 †, *PNAS* 122:e2422602122; full text. [PMID 41171850](https://pubmed.ncbi.nlm.nih.gov/41171850/)
- Jain & Bhalla 2009, *PLoS Comput Biol* 5:e1000287; full text. [PMID 19242559](https://pubmed.ncbi.nlm.nih.gov/19242559/)
- Jauch et al. 2024 †, *PLoS Comput Biol* 20:e1012218; full text. [PMID 38917228](https://pubmed.ncbi.nlm.nih.gov/38917228/)
- Káli & Dayan 2004, *Nat Neurosci* 7:286; abstract. [PMID 14983183](https://pubmed.ncbi.nlm.nih.gov/14983183/)
- Kastellakis, Silva & Poirazi 2016 †, *Cell Rep* 17:1491; full text. [PMC5149530](https://pmc.ncbi.nlm.nih.gov/articles/PMC5149530/)
- Kastner et al. 2016 †, *Front Neurosci* 10:206; full text. [PMID 27242410](https://pubmed.ncbi.nlm.nih.gov/27242410/)
- Khan, Kulasiri & Samarasinghe 2023 †, *J Theor Biol* 556:111326; abstract. [PMID 36279957](https://pubmed.ncbi.nlm.nih.gov/36279957/)
- Khlebodarova, Kogai & Likhoshvai 2020 †, *BMC Bioinformatics* 21:258; full text. [PMID 32921299](https://pubmed.ncbi.nlm.nih.gov/32921299/)
- Kinoshita et al. 2025 †, *PLoS Biol* 23:e3003198; full text. [PMID 40504782](https://pubmed.ncbi.nlm.nih.gov/40504782/)
- Lehr, Luboeinski & Tetzlaff 2022 †, *Sci Rep* 12:17772; full text. [PMID 36273097](https://pubmed.ncbi.nlm.nih.gov/36273097/)
- Li & van Rossum 2020 †, *eLife* 9:e50804; full text. [PMID 32053106](https://pubmed.ncbi.nlm.nih.gov/32053106/)
- Li, Kulvicius & Tetzlaff 2016 †, *PLoS One* 11:e0161679; full text. [PMID 27560350](https://pubmed.ncbi.nlm.nih.gov/27560350/)
- Lisman 1985, *PNAS* 82:3055; abstract. [PMID 2986148](https://pubmed.ncbi.nlm.nih.gov/2986148/)
- Lisman 1989, *PNAS* 86:9574; abstract. [PMID 2556718](https://pubmed.ncbi.nlm.nih.gov/2556718/)
- Luboeinski & Tetzlaff 2021 †, *Commun Biol* 4:275; full text. [doi:10.1038/s42003-021-01778-y](https://doi.org/10.1038/s42003-021-01778-y)
- Mäki-Marttunen et al. 2020 †, *eLife* 9:e55714; full text. [PMID 32729828](https://pubmed.ncbi.nlm.nih.gov/32729828/)
- Markram, Wang & Tsodyks 1998, *PNAS* 95:5323; abstract. [PMID 9560274](https://pubmed.ncbi.nlm.nih.gov/9560274/)
- McClelland, McNaughton & O'Reilly 1995, *Psychol Rev* 102:419; abstract. [PMID 7624455](https://pubmed.ncbi.nlm.nih.gov/7624455/)
- Miller et al. 2005, *PLoS Biol* 3:e107; full text. [PMID 15819604](https://pubmed.ncbi.nlm.nih.gov/15819604/)
- Miningou Zobon, Jędrzejewska-Szmek & Blackwell 2021 †, *eLife* 10:e64644; full text. [PMID 34374340](https://pubmed.ncbi.nlm.nih.gov/34374340/)
- O'Donnell & Sejnowski 2014 †, *Neuron* 82:398; full text. [PMID 24742462](https://pubmed.ncbi.nlm.nih.gov/24742462/)
- Olcese, Esser & Tononi 2010, *J Neurophysiol* 104:3476; abstract. [doi:10.1152/jn.00593.2010](https://doi.org/10.1152/jn.00593.2010)
- Pietras, Schmutz & Schwalger 2022 †, *PLoS Comput Biol* 18:e1010809; full text. [PMID 36548392](https://pubmed.ncbi.nlm.nih.gov/36548392/)
- Remme et al. 2021 †, *PLoS Comput Biol* 17:e1009681; full text. [PMC8683039](https://pmc.ncbi.nlm.nih.gov/articles/PMC8683039/)
- Rodrigues et al. 2023 †, *eLife* 12:e80152; full text. [PMID 37589251](https://pubmed.ncbi.nlm.nih.gov/37589251/)
- Romani & Tsodyks 2015 †, *Hippocampus* 25:94; abstract. [PMID 25155013](https://pubmed.ncbi.nlm.nih.gov/25155013/)
- Saito et al. 2013 †, *Eur J Neurosci* 38:2999; abstract. [PMID 23841876](https://pubmed.ncbi.nlm.nih.gov/23841876/)
- Sajikumar, Morris & Korte 2014 †, *PNAS* 111:12217; abstract. [PMID 25092326](https://pubmed.ncbi.nlm.nih.gov/25092326/)
- Shouval 2005, *PNAS* 102:14440; abstract. [PMID 16189022](https://pubmed.ncbi.nlm.nih.gov/16189022/)
- Shouval, Bear & Cooper 2002, *PNAS* 99:10831; abstract. [PMID 12136127](https://pubmed.ncbi.nlm.nih.gov/12136127/)
- Singh, Norman & Schapiro 2022 †, *PNAS* 119:e2123432119; full text. [PMID 36279437](https://pubmed.ncbi.nlm.nih.gov/36279437/)
- Smolen, Baxter & Byrne 2006, *Biophys J* 90:2760; abstract. [PMID 16415049](https://pubmed.ncbi.nlm.nih.gov/16415049/)
- Smolen, Baxter & Byrne 2012 †, *PLoS Comput Biol* 8:e1002620; full text. [PMID 22876169](https://pubmed.ncbi.nlm.nih.gov/22876169/)
- Smolen, Baxter & Byrne 2018 †, *J Theor Biol* 457:79; full text. [PMID 30138630](https://pubmed.ncbi.nlm.nih.gov/30138630/)
- Smolen, Baxter & Byrne 2020 †, *Front Comput Neurosci* 14:569349; full text. [PMID 33390922](https://pubmed.ncbi.nlm.nih.gov/33390922/)
- Tetzlaff et al. 2011, *Front Comput Neurosci* 5:47; full text. [PMID 22203799](https://pubmed.ncbi.nlm.nih.gov/22203799/)
- Thomas et al. 2025 †, *Commun Biol* 8:1065; full text. [PMID 40681659](https://pubmed.ncbi.nlm.nih.gov/40681659/)
- Tomé, Sadeh & Clopath 2022 †, *Nat Commun* 13:840; full text. [PMID 35149680](https://pubmed.ncbi.nlm.nih.gov/35149680/)
- Triesch, Vo & Hafner 2018 †, *eLife* 7:e37836; full text. [PMC6181566](https://pmc.ncbi.nlm.nih.gov/articles/PMC6181566/)
- Tsodyks & Markram 1997, *PNAS* 94:719; abstract. [PMID 9012851](https://pubmed.ncbi.nlm.nih.gov/9012851/)
- van Rossum, Bi & Turrigiano 2000, *J Neurosci* 20:8812; abstract. [PMID 11102489](https://pubmed.ncbi.nlm.nih.gov/11102489/)
- Vignoud, Venance & Touboul 2018 †, *PLoS Comput Biol* 14:e1006184; full text. [PMID 30106953](https://pubmed.ncbi.nlm.nih.gov/30106953/)
- Wei, Krishnan & Bazhenov 2016 †, *J Neurosci* 36:4231; abstract. [PMID 27076422](https://pubmed.ncbi.nlm.nih.gov/27076422/)
- Yeung et al. 2004, *PNAS* 101:14943; abstract. [PMID 15466713](https://pubmed.ncbi.nlm.nih.gov/15466713/)
- Zenke, Agnes & Gerstner 2015 †, *Nat Commun* 6:6922; full text. [PMC4411307](https://pmc.ncbi.nlm.nih.gov/articles/PMC4411307/)
- Zenke, Hennequin & Gerstner 2013 †, *PLoS Comput Biol* 9:e1003330; full text. [PMID 24244138](https://pubmed.ncbi.nlm.nih.gov/24244138/)
- Zhabotinsky 2000, *Biophys J* 79:2211; abstract. [PMID 11053103](https://pubmed.ncbi.nlm.nih.gov/11053103/)
- Ziegler et al. 2015 †, *J Neurosci* 35:1319; abstract. [PMID 25609644](https://pubmed.ncbi.nlm.nih.gov/25609644/)

Experimental papers cited for biochemistry (Jahr & Stevens 1990, Mulkey 1994, Lee 2000, Norimoto 2018, Oh 2015, Diering 2017 and others) are listed with their PubMed records in the source document.
