# How far the literature has gone with each plasticity process

Dec 7, 2026 · Max Talanov

## What this report grades

This report takes the 23 processes of [plasticity_up_down_model_2026-11-06.md](plasticity_up_down_model_2026-11-06.md): eight upscaling processes (U1–U8) and fifteen downscaling pathways (D1–D14, with D4 split into D4a and D4b). For each one it gives the highest level the published literature has reached. The levels build on each other:

| Grade | Meaning |
| --- | --- |
| 🟦 1 | **Listed.** The process is named and described in experiments, but its signal transduction is not resolved. |
| 🟩 2 | **Biochemistry known.** The sensor, the signalling chain and the effector are identified. |
| 🟨 3 | **Theoretical model.** Someone has proposed equations or a formal model for it. |
| 🟧 4 | **Simulation.** The model has been simulated, and the simulation reproduces the process. |
| 🟥 5 | **Joint simulation.** The process has been simulated together with other processes from the list, which are named in the table. |

Colour runs from cold to warm with the grade: 🟦 1, 🟩 2, 🟨 3, 🟧 4, 🟥 5. A range such as 3–4 takes the colour of its lower grade.

Each process gets two grades, because the gap between them matters for this project:

- **Any model.** The highest grade reached by any model, including phenomenological rules such as STDP, BCM or "multiplicative scaling".
- **Named pathway.** The highest grade reached by a model of the specific sensor→effector chain named in Table 2 of the source document, such as Homer1a–mGluR5 rather than generic sleep downscaling.

For grade 2, a grade of "2 (partial)" means that the sensor or the effector is still open. Grades describe the general literature, not this project's code. The last column of each table gives the project's own state for comparison.

## Summary

- **Rules are well simulated, pathways mostly are not.** Twenty of the 23 processes reach grade 5 with some model; D2, D3 and D7 stop at grade 4. Only 8 reach grade 5 at the level of the named molecular pathway: U1, U2, U3, U4, U6, D1, D4a and D4b, and D4b only in striatum and cortex.
- **The tag–capture chain is modelled, but without fast release.** STC, early-LTP and late-LTP (U4–U6) have been simulated together since 2008, and inside recurrent networks since 2015. Short-term plasticity has been combined with calcium-based long-term plasticity (Deperrois & Graupner 2020), but not, as far as we found, with tag and capture.
- **The weakest areas are the downscaling pathways that act offline.** SWR-triggered depression (D3), mGluR5 local-translation LTD (D7) and the ubiquitin–proteasome system (D14) have no named-pathway simulation that we found. Complement pruning (D13) and Homer1a sleep scaling (D11) have known biochemistry, but they are modelled only as generic pruning or generic downscaling.
- **The project's central combination has no precedent that we found.** No published model combines STP, tag and capture, imposed replay that captures replayed inputs, and depression of the inputs that were not replayed. Each pair has been simulated at least once; the full chain has not. This is a gap in our search, not proven absence (see Limits).

## Upscaling processes

**Table 1.** Grades for the eight upscaling processes.

| # | Process | Any model | Named pathway | Biochemistry | Models and simulations | Joint simulation with | This project |
| --- | --- | --- | --- | --- | --- | --- | --- |
| U1 | Neurotransmission (AMPA, NMDA, GABA_A) | 🟥 5 | 🟥 5 | Receptor gating and Mg²⁺ block known (Jahr & Stevens 1990) | Kinetic receptor models (Destexhe, Mainen & Sejnowski 1994) | U2, D1 (Tsodyks & Markram 1997); U3, D4a (Shouval, Bear & Cooper 2002; Graupner & Brunel 2012) | AMPA, GABA_A run; NMDA planned |
| U2 | Short-term facilitation | 🟥 5 | 🟥 5 | Residual Ca²⁺, synaptotagmin 7 | Tsodyks–Markram model (Tsodyks & Markram 1997) | D1 (same model); U3, D4a (Deperrois & Graupner 2020, calcium rule with STD); U7 (Haga & Fukai 2018, replay with STD and STDP) | Verified |
| U3 | Ca²⁺/kinase cascades | 🟥 5 | 🟥 5 | CaMKII, PKA, PKC, MAPK known | Lisman 1985 and 1989; Bhalla & Iyengar 1999; CaMKII–PP1 switch (Zhabotinsky 2000); calcium rules (Shouval 2002; Graupner & Brunel 2012) | D4a, D5 (Graupner & Brunel 2007, CaMKII and PP1); D10 (Shouval 2002; Yeung 2004); U2 (Deperrois & Graupner 2020); U5 (Luboeinski & Tetzlaff 2021) | Lumped into g_Ca, planned S4–S5 |
| U4 | AMPAR trafficking, early-LTP | 🟥 5 | 🟥 5 | GluA1 insertion, PKA and CaMKII sites, lateral diffusion | Earnshaw & Bressloff 2006 (trafficking during LTP and LTD); receptor-cluster models (Shouval 2005) | D8, D4a (Earnshaw & Bressloff 2006); U5, U6 (Clopath 2008; Barrett 2009); D9-like competition for receptors, D6 (Triesch, Vo & Hafner 2018) | Carried by T, planned S4 |
| U5 | Synaptic tagging and capture | 🟥 5 | 🟧 4 | Tag molecules partly known (CaMKII for LTP, ERK for LTD); PRPs partly known (PKMζ, Arc, BDNF); the tag as a molecule is open | Frey & Morris 1997 (hypothesis); Clopath et al. 2008; Barrett et al. 2009; Smolen et al. 2012 | U4, U6, D8 (Clopath 2008); U3, D4a in a recurrent network (Ziegler 2015; Luboeinski & Tetzlaff 2021); PRP location, soma versus branch (Kastellakis 2016) | Specified, not built (S4) |
| U6 | Transcription, late-LTP | 🟥 5 | 🟥 5 | CREB, PKA, MAPK, PKMζ, BDNF known | Smolen et al. 2006 and 2012; Jain & Bhalla 2009 (dendritic translation, mTOR gate) | U4, U5 (Clopath 2008; Barrett 2009; Luboeinski & Tetzlaff 2021); D14-like turnover with U3 (Miller et al. 2005) | w_cap, planned S4 |
| U7 | SWR replay | 🟥 5 | 🟨 3–4 | Circuit mechanism (CA3 recurrents, PV interneurons) known; no biochemistry needed for the event itself | Replay through STD (Romani & Tsodyks 2015); replay learned by STDP (Haga & Fukai 2018; Ecker et al. 2022) | U2, D1, STDP (Haga & Fukai 2018); STDP and assembly formation (Ecker 2022); U8 with STDP in cortex (Wei, Krishnan & Bazhenov 2016) | Imposed input only, planned S4 |
| U8 | System consolidation | 🟥 5 | 🟩 2 (partial) | Cortical engram maturation and hippocampal disengagement known at the circuit level; molecular cascade mostly open | Alvarez & Squire 1994; complementary learning systems (McClelland, McNaughton & O'Reilly 1995); Káli & Dayan 2004; parallel pathways (Remme et al. 2021) | U7, STDP (Wei 2016); timing-dependent plasticity in parallel pathways (Remme 2021) | Out of scope |

## Downscaling pathways

**Table 2.** Grades for the fifteen downscaling pathways, in the order of Table 2 in the source document.

| # | Pathway | Any model | Named pathway | Biochemistry | Models and simulations | Joint simulation with | This project |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D1 | Vesicle-pool depletion | 🟥 5 | 🟥 5 | Readily releasable pool and vesicle cycle known | Tsodyks & Markram 1997; Dittman, Kreitzer & Regehr 2000 | U2 (same model); U3, D4a (Deperrois & Graupner 2020); U7 (Romani & Tsodyks 2015; Haga & Fukai 2018) | Verified, in circuit |
| D3 | SWR-triggered NMDAR depression | 🟧 4 | 🟩 2 (partial) | Sensor known (NMDAR during ripples, Norimoto 2018); effector unresolved | Depression of non-driving inputs during Up states, cortex (González-Rueda 2018) | None at the named-pathway level; generic downscaling during sleep with STDP (Olcese 2010) | Candidate |
| D2 | Presynaptic GPCR inhibition (A1R, GABA_B, mGluR II/III) | 🟧 4 | 🟧 4 | Gβγ inhibition of VGCCs and of SNARE release known | Release-probability scaling in TM models; kinetic G-protein models | U2, D1 when U is scaled, usually with no named receptor; we found no published A1R model joined with long-term plasticity | A1R verified, not in circuit |
| D4a | NMDAR → calcineurin/PP1 LTD | 🟥 5 | 🟥 5 | Calcineurin, inhibitor-1, PP1, GluA1-S845 known (Mulkey 1994; Lee 2000) | Calcium-control hypothesis (Lisman 1989); Shouval 2002; Graupner & Brunel 2007 and 2012; Castellani, Bazzani & Cooper 2009 | U3, D5 (Graupner & Brunel 2007); D10 (Shouval 2002; Yeung 2004); U2, D1 (Deperrois & Graupner 2020); U5, U6 (Luboeinski & Tetzlaff 2021) | Candidate (two thresholds, Eq. 8) |
| D4b | Endocannabinoid → CB1 t-LTD | 🟥 5 | 🟥 5 (striatum, cortex) | eCB synthesis, CB1, presynaptic NMDAR known (Sjöström 2003); astrocyte and calcineurin steps at CA3→CA1 (Andrade-Talavera 2016) | Cui et al. 2016, kinetic eCB model of bidirectional STDP | U3 (CaMKII LTP), U1 (Cui 2016, corticostriatal); presynaptic LTD with U2 (Costa et al. 2015) | Open; developmental in adult CA1 |
| D5 | PP1 depotentiation | 🟥 5 | 🟧 4 | LFS, NMDAR, A1R and PP1 known (O'Dell & Kandel 1994; Huang 1999) | Reversal of the CaMKII bistable switch (Graupner & Brunel 2007); depotentiation in tag models (Clopath 2008) | U3, D4a (Graupner & Brunel 2007); U4, U5 (Clopath 2008, phenomenological). Tag reset by LFS (Sajikumar & Frey 2004) has no simulation that we found | Candidate (Eq. 10) |
| D6 | IP3R/calcineurin heterosynaptic depression | 🟥 5 | 🟩 2 | IP3R, calcineurin, group I mGluR required (Oh 2015) | Phenomenological heterosynaptic rules; receptor-pool competition (Triesch 2018) | Triplet STDP, homeostasis, consolidation (Zenke, Agnes & Gerstner 2015); U4 (Triesch 2018). No model of the IP3R/calcineurin chain that we found | Candidate (Eq. 13) |
| D7 | mGluR5 → local-translation LTD | 🟧 4 | 🟨 3–4 | mGluR5, Arc, STEP, MAP1B, FMRP known (Huber 2000; Waung 2008) | Kinetic models of dendritic translation (Jain & Bhalla 2009) model synthesis, not the LTD readout | None that we found | Deferred |
| D9 | PRP competition | 🟥 5 | 🟨 3 | Finite pool and the role of degradation shown (Fonseca 2004, 2006); the competing proteins are not identified | Competition in STC models (Barrett 2009; Kastellakis 2016 compares somatic and branch PRP sources) | U5, U6 (Barrett 2009; Kastellakis 2016). Competition for receptors rather than PRPs with U4, D6 (Triesch 2018) | Not in the equations (Eq. 11 proposed) |
| D10 | GluN2A/2B threshold shift (BCM) | 🟥 5 | 🟧 4 | Subunit switch shown in visual cortex (Philpot 2001); a CA1 source is missing | BCM (Bienenstock, Cooper & Munro 1982); NMDAR-based sliding threshold (Shouval 2002; Yeung 2004) | U3, D4a, U1 (Shouval 2002; Yeung 2004); homeostasis in networks (Zenke, Hennequin & Gerstner 2013) | Candidate (Eq. 9) |
| D11 | Homer1a–mGluR5 sleep scaling | 🟥 5 | 🟩 2 | Homer1a, mGluR5, GluA1 dephosphorylation known (Diering 2017) | Sleep-dependent renormalisation, thalamocortical (Olcese, Esser & Tononi 2010) | STDP in wake with sleep downscaling (Olcese 2010); U7, U8 with STDP (Wei 2016). Homer1a itself not modelled that we found | Deferred (Eq. 14) |
| D8 | Constitutive GluA2 endocytosis | 🟥 5 | 🟧 4 | PICK1, GluA2 C-tail, interference peptides known (Migues 2016; Dong 2015) | Constitutive cycling (Earnshaw & Bressloff 2006); decay of unconsolidated LTP in STC models | U4 (Earnshaw & Bressloff 2006); U5, U6 as the decay term (Clopath 2008; Barrett 2009). Erosion of established memory (Migues 2016) not modelled that we found | Planned S4 (τ_tag) |
| D14 | Ubiquitin–proteasome system and protein turnover | 🟥 5 | 🟨 3 | Mdm2 → PSD-95, proteasome, protein half-lives known (Ehlers 2003; Colledge 2003; Dörrbaum 2018); role in LTD contested (Citri 2009) | Turnover problem (Crick 1984); self-maintaining kinase switch (Lisman 1985); CaMKII stable under turnover (Miller et al. 2005) | U3, D5 (Miller 2005: turnover against a CaMKII–PP1 switch). Activity-driven UPS and the synthesis–degradation balance of late-LTP (Fonseca 2006) not simulated that we found | Candidate (Eqs. 16, 17) |
| D12 | CaMKIV/TNFα synaptic scaling | 🟥 5 | 🟩 2 (partial) | CaMKIV, TNFα, Arc, β3 integrin implicated; much of it culture data | Multiplicative scaling (van Rossum, Bi & Turrigiano 2000; Tetzlaff 2011) | STDP (van Rossum 2000); triplet STDP (Zenke 2013); U5 in dendritic networks (Kastellakis 2016, unchecked); fast scaling through U4 (Triesch 2018) | Candidate (Eq. 15) |
| D13 | Complement pruning, Rac1/cofilin forgetting | 🟥 5 | 🟩 2 | C1q, C3, CR3, microglia (Wang 2020); Rac1/cofilin (Shuai 2010) | Structural plasticity models (Fauth, Wörgötter & Tetzlaff 2015; Deger, Seeholzer & Gerstner 2018) | STDP and synapse creation and removal (Fauth 2015; Deger 2018). No complement or microglia model joined with synaptic plasticity that we found | Deferred |

## How the processes have been combined

The models that combine the most processes from our list are below. A process is counted only if the model represents it explicitly.

**Table 3.** Published simulations that join several processes.

| Study | Processes covered | Preparation or network | Missing for this project |
| --- | --- | --- | --- |
| Clopath et al. 2008 (TagTriC) | U3, U4, U5, U6, D4a, D5, D8 | Single synapse, phenomenological | STP, replay, offline downscaling |
| Barrett et al. 2009 | U4, U5, U6, D8, D9 | Single synapse, state model | STP, sign from calcium, replay |
| Graupner & Brunel 2007 | U3, D4a, D5 | Single synapse, CaMKII–PP1 biochemistry | Tag, PRP, STP |
| Miller et al. 2005 | U3, D5, D14 | CaMKII under protein turnover | Tag, PRP, STP |
| Shouval, Bear & Cooper 2002; Yeung et al. 2004 | U1, U3, D4a, D10 | Calcium rule with NMDAR | Tag and capture, STP |
| Deperrois & Graupner 2020 | U1, U2, D1, U3, D4a | Cortical synapses, calcium rule with STD | Tag and capture, replay |
| Ziegler et al. 2015; Luboeinski & Tetzlaff 2021 | U3, U4, U5, U6, D4a | Recurrent spiking network with assemblies | STP, SWR replay, offline downscaling |
| Kastellakis et al. 2016 | U5, U6, D9; D12 to be checked | Network of neurons with active dendrites | STP, replay, sleep |
| Zenke, Agnes & Gerstner 2015 | Triplet STDP (U3, D4a-like), D6, D12, consolidation (U6-like) | Recurrent E/I network over days | Named pathways, tag and capture, replay |
| Triesch, Vo & Hafner 2018 | U4, D6, D12, receptor competition (D9-like) | Dendrite with a shared receptor pool | Tag and capture, STP |
| Haga & Fukai 2018 | U2, D1, STDP, U7 | CA3 network with reverse replay | Tag and capture, offline depression |
| Wei, Krishnan & Bazhenov 2016 | U7 input, U8, STDP | Thalamocortical network in slow-wave sleep | Hippocampal capture, named pathways |
| Olcese, Esser & Tononi 2010 | STDP, D11-like sleep downscaling | Thalamocortical network over wake and sleep | Hippocampus, tag and capture |

**Pairs that matter for the next stages.**

- **STP with tag and capture (U2, D1 with U5).** We found no simulation. S3e, which tests whether tag amplitude follows B(f), would be the first.
- **Replay with capture (U7 with U5).** We found no model with replay events that drive capture. Recurrent STC networks consolidate through spontaneous activity, not through ripples (Luboeinski & Tetzlaff 2021).
- **Replay with selective depression (U7 with D3).** No simulation of the named pathway. Depression of non-driving inputs during Up states has been shown in cortex (González-Rueda 2018), and generic sleep downscaling has been simulated (Olcese 2010).
- **Two-threshold sign with tag and capture (D4a with U5).** Simulated in recurrent networks (Luboeinski & Tetzlaff 2021), so Eq. 8 has a direct precedent.
- **Turnover with capture (D14 with U5, U6).** Not simulated that we found. Eq. 16 would be new.

## Limits

- **Search depth.** These grades come from one pass of literature knowledge, with 13 papers checked against PubMed, PMC or the publisher's abstract in this session. The others are cited from memory and must be checked in PubMed before any of them is quoted. "None that we found" means our search found nothing; it does not prove that nothing exists.
- **Checked in this session, abstract level at most:** Deperrois & Graupner 2020; Cui et al. 2016; Luboeinski & Tetzlaff 2021; Kastellakis, Silva & Poirazi 2016; Triesch, Vo & Hafner 2018; Olcese, Esser & Tononi 2010; Jain & Bhalla 2009; Haga & Fukai 2018; Earnshaw & Bressloff 2006; Remme et al. 2021; Zenke, Agnes & Gerstner 2015; Graupner & Brunel 2007; Wei, Krishnan & Bazhenov 2016.
- **Not checked:** Tsodyks & Markram 1997; Destexhe, Mainen & Sejnowski 1994; Shouval, Bear & Cooper 2002; Shouval 2005; Graupner & Brunel 2012; Clopath et al. 2008; Barrett et al. 2009; Smolen et al. 2006 and 2012; Ziegler et al. 2015; Miller et al. 2005; van Rossum, Bi & Turrigiano 2000; Zenke, Hennequin & Gerstner 2013; Yeung et al. 2004; Tetzlaff et al. 2011; Bienenstock, Cooper & Munro 1982; McClelland, McNaughton & O'Reilly 1995; Alvarez & Squire 1994; Káli & Dayan 2004; Romani & Tsodyks 2015; Ecker et al. 2022; Fauth, Wörgötter & Tetzlaff 2015; Deger, Seeholzer & Gerstner 2018; González-Rueda et al. 2018 (whether it includes a simulation); Costa et al. 2015; Zhabotinsky 2000; Bhalla & Iyengar 1999; Castellani, Bazzani & Cooper 2009; Dittman, Kreitzer & Regehr 2000.
- **Kastellakis 2016.** The PRP setups (somatic, branch, both) are confirmed from the abstract. Whether the model also includes homeostatic scaling (D12) and competition (D9) is not; the full text (PMC5149530) settles it.
- **Grade boundaries.** "Named pathway" grades are judgement calls. A model counts when it represents the sensor or the effector of Table 2 explicitly, not when it reproduces the same rule.
- **Preparations.** Many grade-5 models come from cortex, striatum or abstract networks, not adult CA1. The source document's plausibility column (Table 2 there) still applies.
