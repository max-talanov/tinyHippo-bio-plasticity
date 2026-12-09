# How far the literature has gone with each plasticity process

Dec 7, 2026 · Max Talanov · Updated Dec 9, 2026: every citation checked in PubMed, abstracts read for all of them, and a joint-breadth grade added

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
- **Named pathway.** The highest level reached by a model of the specific sensor→effector chain named in Table 2 of the source document, such as Homer1a–mGluR5 rather than generic sleep downscaling.
- **Joint breadth.** How many of the other 22 processes it has been simulated together with, in at least one published model. The count is the union over all the studies in Table 3, so two processes that were each simulated with a third, but in different papers, do not count for each other.

Colour runs from cold to warm. For the levels: 🟦 1, 🟩 2, 🟨 3, 🟧 4, 🟥 5; a range such as 3–4 takes the colour of its lower level. For joint breadth: 🟦 0, 🟩 1–3, 🟨 4–6, 🟧 7–9, 🟥 10 or more.

A level of "2 (partial)" means that the sensor or the effector is still open. The grades describe the general literature, not this project's code; the last column of each table gives the project's own state.

**How a model is counted.** A process counts only if the model represents it explicitly. A generic Hebbian or STDP rule counts as U3 (calcium/kinase induction) and, if it also depresses, as D4a (rate- or calcium-dependent LTD). This is why U3 and D4a have the highest breadth: almost every network model has an STDP rule.

## Summary

- **Rules are well simulated, pathways mostly are not.** Twenty of the 23 processes reach level 5 with some model. D2 and D7 stop at level 4, and PRP competition (D9) has no simulation that we found. Only 8 reach level 5 as the named molecular pathway: U1, U2, U3, U4, U6, D1, D4a and D4b, and D4b only in striatum and cortex.
- **Breadth is concentrated in the induction rule.** U3 has been simulated with 19 other processes and D4a with 18, because of STDP. Next come U4, U6 and D12 with 8 each. D2, D7 and D9 have never been joined with anything, and the offline downscaling pathways D3, D11, D13 and D14 only with 2 each.
- **The tag–capture chain is modelled, but without fast release.** STC, early-LTP and late-LTP (U4–U6) have been simulated together since 2008, in networks of neurons with dendrites since 2016 (Kastellakis 2016) and in recurrent spiking networks since 2021 (Luboeinski & Tetzlaff 2021). STP has been combined with long-term plasticity (Costa 2015; Deperrois & Graupner 2020), but not, as far as we found, with tag and capture.
- **The weakest areas are the downscaling pathways that act offline.** SWR-triggered depression (D3), mGluR5 local-translation LTD (D7), PRP competition (D9) and the ubiquitin–proteasome system (D14) have no named-pathway simulation that we found. Complement pruning (D13) and Homer1a sleep scaling (D11) have known biochemistry, but they are modelled only as generic pruning or generic downscaling.
- **The project's central combination has no precedent that we found.** No published model combines STP, tag and capture, imposed replay that captures replayed inputs, and depression of the inputs that were not replayed. Some of its pairs, such as STP with tag and capture, have never been simulated at all. This is a gap in our search, not proven absence (see Limits).

## Upscaling processes

**Table 1.** Grades for the eight upscaling processes.

| # | Process | Any model | Named pathway | Joint breadth | Biochemistry | Models and simulations | Joint simulation with | This project |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| U1 | Neurotransmission (AMPA, NMDA, GABA_A) | 🟥 5 | 🟥 5 | 🟧 7 | Receptor gating and Mg²⁺ block known (Jahr & Stevens 1990) | Kinetic receptor models (Destexhe, Mainen & Sejnowski 1994) | U2, D1 (Markram, Wang & Tsodyks 1998); U3, D4a (Shouval, Bear & Cooper 2002); D10, D12 (Yeung 2004); D4b (Cui 2016) | AMPA, GABA_A run; NMDA planned |
| U2 | Short-term facilitation | 🟥 5 | 🟥 5 | 🟨 5 | Residual Ca²⁺, synaptotagmin 7 | Tsodyks–Markram model with facilitation (Markram, Wang & Tsodyks 1998); residual-calcium model (Dittman, Kreitzer & Regehr 2000) | U1, D1 (Markram 1998); U3, D4a (Deperrois & Graupner 2020); D4b (Costa 2015) | Verified |
| U3 | Ca²⁺/kinase cascades | 🟥 5 | 🟥 5 | 🟥 19 | CaMKII, PKA, PKC, MAPK known | Lisman 1985 and 1989; Bhalla & Iyengar 1999; CaMKII–PP1 switch (Zhabotinsky 2000); calcium rules (Shouval 2002; Graupner & Brunel 2012) | Every process except D2, D7 and D9, mostly through STDP rules: D4a, D5 (Graupner & Brunel 2007); U2, D1 (Deperrois & Graupner 2020); U5, U6 (Clopath 2008; Luboeinski & Tetzlaff 2021); U7, U8 (Wei 2016); D14 (Miller 2005) | Lumped into g_Ca, planned S4–S5 |
| U4 | AMPAR trafficking, early-LTP | 🟥 5 | 🟥 5 | 🟧 8 | GluA1 insertion, PKA and CaMKII sites, lateral diffusion | Earnshaw & Bressloff 2006 (trafficking during LTP and LTD); receptor clusters (Shouval 2005); AMPAR phosphorylation switch (Castellani, Bazzani & Cooper 2009) | U3, U5, U6, D4a, D8 (Clopath 2008; Barrett 2009); D5 (Barrett 2009; Ziegler 2015); D6, D12 (Triesch, Vo & Hafner 2018) | Carried by T, planned S4 |
| U5 | Synaptic tagging and capture | 🟥 5 | 🟧 4 | 🟧 7 | Tag molecules partly known (CaMKII for LTP, ERK for LTD); PRPs partly known (PKMζ, Arc, BDNF); the tag as a molecule is open | Frey & Morris 1997 (hypothesis); Clopath 2008; Barrett 2009; Smolen, Baxter & Byrne 2012; Ziegler 2015; PRP location (O'Donnell & Sejnowski 2014; Kastellakis 2016) | U3, U4, U6, D4a, D8 (Clopath 2008); D5 (Barrett 2009; Ziegler 2015); D12 in a dendritic network (Kastellakis 2016); U3, D4a in a recurrent network (Luboeinski & Tetzlaff 2021) | Specified, not built (S4) |
| U6 | Transcription, late-LTP | 🟥 5 | 🟥 5 | 🟧 8 | CREB, PKA, MAPK, PKMζ, BDNF known | Smolen, Baxter & Byrne 2006 and 2012; Jain & Bhalla 2009 (dendritic translation, mTOR gate) | U3, U4, U5, D4a, D8 (Clopath 2008); D5 (Barrett 2009; Ziegler 2015); D6, D12, with consolidation as a slow reference weight (Zenke, Agnes & Gerstner 2015); D12 (Kastellakis 2016) | w_cap, planned S4 |
| U7 | SWR replay | 🟥 5 | 🟨 3–4 | 🟨 4 | Circuit mechanism (CA3 recurrents, PV interneurons) known; no biochemistry needed for the event itself | Replay through STD (Romani & Tsodyks 2015); replay learned by STDP (Haga & Fukai 2018; Ecker et al. 2022) | D1 (Romani & Tsodyks 2015; Haga & Fukai 2018); U3, D4a (Haga & Fukai 2018; Ecker 2022); U8 (Káli & Dayan 2004; Wei, Krishnan & Bazhenov 2016) | Imposed input only, planned S4 |
| U8 | System consolidation | 🟥 5 | 🟩 2 (partial) | 🟩 3 | Cortical engram maturation and hippocampal disengagement known at the circuit level; molecular cascade mostly open | Alvarez & Squire 1994; complementary learning systems (McClelland, McNaughton & O'Reilly 1995); Káli & Dayan 2004; parallel pathways (Remme et al. 2021) | U3, U7 (Káli & Dayan 2004); D4a, U7 (Wei 2016); U3 (Alvarez & Squire 1994; Remme 2021) | Out of scope |

## Downscaling pathways

**Table 2.** Grades for the fifteen downscaling pathways, in the order of Table 2 in the source document.

| # | Pathway | Any model | Named pathway | Joint breadth | Biochemistry | Models and simulations | Joint simulation with | This project |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D1 | Vesicle-pool depletion | 🟥 5 | 🟥 5 | 🟨 6 | Readily releasable pool and vesicle cycle known | Tsodyks & Markram 1997; Dittman, Kreitzer & Regehr 2000 | U1, U2 (Markram 1998); U3, D4a (Deperrois & Graupner 2020); D4b (Costa 2015); U7 (Romani & Tsodyks 2015; Haga & Fukai 2018) | Verified, in circuit |
| D3 | SWR-triggered NMDAR depression | 🟥 5 | 🟩 2 (partial) | 🟩 2 | Sensor known (NMDAR during ripples, Norimoto 2018); effector unresolved | Up-state depression of inputs that do not drive the cell, simulated in cortex (González-Rueda 2018) | U3, D4a: STDP in wake, then the Up-state rule in sleep (González-Rueda 2018). Not ripple-triggered, and no model of the named pathway | Candidate |
| D2 | Presynaptic GPCR inhibition (A1R, GABA_B, mGluR II/III) | 🟧 4 | 🟧 4 | 🟦 0 | Gβγ inhibition of VGCCs and of SNARE release known | Release-probability scaling in TM models; kinetic G-protein models | None that we found | A1R verified, not in circuit |
| D4a | NMDAR → calcineurin/PP1 LTD | 🟥 5 | 🟥 5 | 🟥 18 | Calcineurin, inhibitor-1, PP1, GluA1-S845 known (Mulkey 1994; Lee 2000) | Calcium-control hypothesis (Lisman 1989); Shouval 2002; Graupner & Brunel 2007 and 2012; Castellani, Bazzani & Cooper 2009 | Every process except D2, D7, D9 and D14, mostly through STDP rules: U3, D5 (Graupner & Brunel 2007); D10, D12 (Yeung 2004); U2, D1 (Deperrois & Graupner 2020); U4, U5, U6, D8 (Clopath 2008); D6 (Zenke 2015); D11 (Olcese 2010); D3 (González-Rueda 2018); D13 (Deger 2018) | Candidate (two thresholds, Eq. 8) |
| D4b | Endocannabinoid → CB1 t-LTD | 🟥 5 | 🟥 5 (striatum, cortex) | 🟨 5 | eCB synthesis, CB1, presynaptic NMDAR known (Sjöström 2003); astrocyte and calcineurin steps at CA3→CA1 (Andrade-Talavera 2016) | Cui et al. 2016, kinetic eCB model of bidirectional STDP | U1, U3 (Cui 2016, corticostriatal); U2, D1, D4a, with presynaptic LTD as a phenomenological rule (Costa 2015) | Open; developmental in adult CA1 |
| D5 | PP1 depotentiation | 🟥 5 | 🟧 4 | 🟧 7 | LFS, NMDAR, A1R and PP1 known (O'Dell & Kandel 1994; Huang 1999) | Reversal of the CaMKII–PP1 switch (Zhabotinsky 2000; Graupner & Brunel 2007); depotentiation in state and tag models (Barrett 2009; Ziegler 2015) | U3, D4a (Graupner & Brunel 2007); D14 (Miller 2005); U4, U5, U6, D8 (Barrett 2009). Tag reset by LFS (Sajikumar & Frey 2004) has no simulation that we found | Candidate (Eq. 10) |
| D6 | IP3R/calcineurin heterosynaptic depression | 🟥 5 | 🟩 2 | 🟨 5 | IP3R, calcineurin, group I mGluR required (Oh 2015) | Phenomenological heterosynaptic rule (Zenke, Agnes & Gerstner 2015); receptor-pool competition (Triesch, Vo & Hafner 2018) | U3, D4a, U6, D12 (Zenke 2015); U4, D12 (Triesch 2018). No model of the IP3R/calcineurin chain that we found | Candidate (Eq. 13) |
| D7 | mGluR5 → local-translation LTD | 🟧 4 | 🟨 3–4 | 🟦 0 | mGluR5, Arc, STEP, MAP1B, FMRP known (Huber 2000; Waung 2008) | Kinetic models of dendritic translation (Jain & Bhalla 2009) model synthesis, not the LTD readout | None that we found | Deferred |
| D9 | PRP competition | 🟩 2 (partial) | 🟩 2 (partial) | 🟦 0 | Finite pool and the role of degradation shown (Fonseca 2004, 2006); potentiated inputs compete for PRPs in a winner-take-all phase (Sajikumar, Morris & Korte 2014); the competing proteins are not identified | None that we found. Nearest: a shared PRP pool that capture does not consume (Clopath 2008; Barrett 2009); where PRPs are made (O'Donnell & Sejnowski 2014; Kastellakis 2016); competition for receptors, not PRPs (Triesch 2018) | None that we found | Not in the equations (Eq. 11 proposed) |
| D10 | GluN2A/2B threshold shift (BCM) | 🟥 5 | 🟨 3–4 | 🟨 4 | Subunit switch shown in visual cortex (Philpot 2001); a CA1 source is missing | BCM (Bienenstock, Cooper & Munro 1982); calcium-dependent rule with homeostatic calcium, giving metaplasticity (Yeung et al. 2004); triplet STDP with a homeostatically modulated LTD rate, mapped to BCM (Zenke, Hennequin & Gerstner 2013) | U1, U3, D4a, D12 (Yeung 2004); U3, D4a, D12 (Zenke 2013) | Candidate (Eq. 9) |
| D11 | Homer1a–mGluR5 sleep scaling | 🟥 5 | 🟩 2 | 🟩 2 | Homer1a, mGluR5, GluA1 dephosphorylation known (Diering 2017) | Sleep-dependent renormalisation, thalamocortical (Olcese, Esser & Tononi 2010) | U3, D4a: STDP in wake with sleep downscaling (Olcese 2010). Homer1a itself not modelled that we found | Deferred (Eq. 14) |
| D8 | Constitutive GluA2 endocytosis | 🟥 5 | 🟧 4 | 🟨 6 | PICK1, GluA2 C-tail, interference peptides known (Migues 2016; Dong 2015) | Constitutive cycling (Earnshaw & Bressloff 2006); decay of unconsolidated LTP in STC models | U4, D4a (Earnshaw & Bressloff 2006); U3, U5, U6 as the decay term (Clopath 2008); D5 (Barrett 2009). Erosion of established memory (Migues 2016) not modelled that we found | Planned S4 (τ_tag) |
| D14 | Ubiquitin–proteasome system and protein turnover | 🟥 5 | 🟨 3 | 🟩 2 | Mdm2 → PSD-95, proteasome, protein half-lives known (Ehlers 2003; Colledge 2003; Dörrbaum 2018); role in LTD contested (Citri 2009) | Turnover problem (Crick 1984); kinase switch insensitive to turnover (Lisman 1985); CaMKII switch under turnover, Monte Carlo (Miller et al. 2005) | U3, D5 (Miller 2005: turnover against a CaMKII–PP1 switch). Activity-driven UPS and the synthesis–degradation balance of late-LTP (Fonseca 2006) not simulated that we found | Candidate (Eqs. 16, 17) |
| D12 | CaMKIV/TNFα synaptic scaling | 🟥 5 | 🟩 2 (partial) | 🟧 8 | CaMKIV, TNFα, Arc, β3 integrin implicated; much of it culture data | Multiplicative scaling (van Rossum, Bi & Turrigiano 2000; Tetzlaff 2011); fast scaling from a shared receptor pool (Triesch 2018) | U3, D4a (van Rossum 2000; Tetzlaff 2011); D10 (Zenke, Hennequin & Gerstner 2013; Yeung 2004); U1 (Yeung 2004); U4, D6 (Triesch 2018); U5, U6 (Kastellakis 2016); D6, U6 (Zenke 2015) | Candidate (Eq. 15) |
| D13 | Complement pruning, Rac1/cofilin forgetting | 🟥 5 | 🟩 2 | 🟩 2 | C1q, C3, CR3, microglia (Wang 2020); Rac1/cofilin (Shuai 2010) | Structural plasticity models (Fauth, Wörgötter & Tetzlaff 2015, two papers; Deger, Seeholzer & Gerstner 2018) | U3, D4a: STDP with synapse creation and removal (Deger 2018); U3 (Fauth 2015). No complement or microglia model joined with synaptic plasticity that we found | Deferred |

## How the processes have been combined

**Table 3.** Published simulations that join four or more processes, by number of processes. The coverage of each study is the basis of the joint-breadth grade.

| Study | Processes covered | Preparation or network | Missing for this project |
| --- | --- | --- | --- |
| Clopath et al. 2008 (TagTriC) | U3, U4, U5, U6, D4a, D8 | Single synapse, phenomenological, with cross-tagging | STP, replay, offline downscaling |
| Barrett et al. 2009 | U4, U5, U6, D4a, D5, D8 | Single synapse, state model with depotentiation | STP, sign from calcium, replay |
| Luboeinski & Tetzlaff 2021 | U3, U4, U5, U6, D4a | Recurrent spiking network with assemblies | STP, SWR replay, offline downscaling |
| Yeung et al. 2004 | U1, U3, D4a, D10, D12 | Calcium rule with NMDAR and homeostatic calcium | Tag and capture, STP |
| Zenke, Agnes & Gerstner 2015 | U3, D4a, D6, D12, U6 (as consolidation) | Recurrent E/I network over days | Named pathways, tag and capture, replay |
| Costa et al. 2015 | U2, D1, U3, D4a, D4b (phenomenological) | Pre- and postsynaptic STDP with the TM model | Tag and capture, replay |
| Deperrois & Graupner 2020 | U2, D1, U3, D4a | Cortical synapses, calcium rule with STD | Tag and capture, replay |
| Zenke, Hennequin & Gerstner 2013 | U3, D4a, D10, D12 | Recurrent network with triplet STDP, metaplasticity and scaling | Tag and capture, STP, replay |
| Smolen, Baxter & Byrne 2012 | U3, U5, U6, D4a | PKMζ model with cross-capture | STP, replay, network |
| Ziegler et al. 2015 | U4, U5, U6, D5 | Three-layer synapse model, linked to behaviour | STP, replay, network |
| Kastellakis, Silva & Poirazi 2016 | U3, U5, U6, D12 | Network of neurons with active dendrites; PRPs somatic, local or both | STP, replay, sleep |
| Haga & Fukai 2018 | D1, U3, D4a, U7 | CA3 network with reverse replay | Tag and capture, offline depression |
| Wei, Krishnan & Bazhenov 2016 | U3, D4a, U7 (as input), U8 | Thalamocortical network in slow-wave sleep | Hippocampal capture, named pathways |

Studies with three processes: Markram, Wang & Tsodyks 1998 (U1, U2, D1); Shouval, Bear & Cooper 2002 (U1, U3, D4a); Graupner & Brunel 2007 (U3, D4a, D5); Miller et al. 2005 (U3, D5, D14); Earnshaw & Bressloff 2006 (U4, D4a, D8); Cui et al. 2016 (U1, U3, D4b); Triesch, Vo & Hafner 2018 (U4, D6, D12); van Rossum, Bi & Turrigiano 2000 and Tetzlaff et al. 2011 (U3, D4a, D12); Smolen, Baxter & Byrne 2006 (U3, U5, U6); Ecker et al. 2022 (U3, D4a, U7); Káli & Dayan 2004 (U3, U7, U8); Olcese, Esser & Tononi 2010 (U3, D4a, D11); González-Rueda et al. 2018 (U3, D4a, D3); Deger, Seeholzer & Gerstner 2018 (U3, D4a, D13).

**Pairs that matter for the next stages.**

- **STP with tag and capture (U2, D1 with U5).** We found no simulation. S3e, which tests whether tag amplitude follows B(f), would be the first.
- **Replay with capture (U7 with U5).** We found no model with replay events that drive capture. Recurrent STC networks consolidate through spontaneous activity, not through ripples (Luboeinski & Tetzlaff 2021). O'Donnell & Sejnowski 2014 propose a role in sleep for where PRPs are made, without replay events.
- **Replay with selective depression (U7 with D3).** No simulation of the named pathway. Up-state depression of non-driving inputs has been simulated in cortex (González-Rueda 2018), and generic sleep downscaling in a thalamocortical model (Olcese 2010).
- **Two-threshold sign with tag and capture (D4a with U5).** Simulated in recurrent networks (Luboeinski & Tetzlaff 2021) and at a single synapse (Clopath 2008; Barrett 2009), so Eq. 8 has a direct precedent.
- **PRP competition with capture (D9 with U5).** Not simulated that we found. Eq. 11 would be new.
- **Turnover with capture (D14 with U5, U6).** Not simulated that we found. Eq. 16 would be new.

## What the PubMed check changed

On 9 December 2026 every citation that had not been checked resolved in PubMed, and we read all their abstracts, plus the full text where the abstract did not settle a claim. The abstracts read last, of 18 sources first matched only by title, changed no grade or count. They added coverage to three studies (Smolen 2006: U5; Tetzlaff 2011: D4a; Zenke, Hennequin & Gerstner 2013: D10) and confirmed that inputs compete for PRPs (Sajikumar, Morris & Korte 2014). The check changed seven entries:

- **STP with facilitation.** Tsodyks & Markram 1997 models depression only. Facilitation entered the model in Markram, Wang & Tsodyks 1998, which is now cited for U2.
- **Depotentiation.** The Clopath 2008 abstract does not report depotentiation. It is now cited from Barrett 2009, which reports it, and Ziegler 2015, which links depotentiation protocols to behaviour.
- **Ziegler 2015** is a three-layer model of one synapse linked to behaviour, not a recurrent network. Luboeinski & Tetzlaff 2021 remains the recurrent STC network.
- **BCM threshold (D10).** The Shouval 2002 abstract does not include a sliding threshold. The D10 credit now goes to Yeung 2004, whose abstract reports metaplasticity and synaptic scaling.
- **PRP competition (D9)** dropped from level 5 to "2 (partial)". Neither Barrett 2009 nor Kastellakis 2016 reports competition for PRPs, and we found no other model of it.
- **Kastellakis 2016** includes homeostatic synaptic scaling (D12), confirmed in the full text.
- **SWR-triggered depression (D3)** rose from level 4 to 5 for "any model". González-Rueda 2018 simulates STDP in wake followed by its Up-state rule in sleep, confirmed in the full text.

## Limits

- **Depth of the check.** Every citation resolved in PubMed and every abstract was read. Full texts were searched for five papers: Kastellakis 2016, González-Rueda 2018, Costa 2015, Triesch 2018 and Zenke, Hennequin & Gerstner 2013. Other details inside the papers remain unchecked.
- **Markram, Wang & Tsodyks 1998.** Its abstract reports facilitation and depression at the same axon but does not mention the model. That this paper added facilitation to the TM model rests on Costa 2015, whose methods cite it for that.
- **Completeness.** "None that we found" means our search found nothing, not that nothing exists. The joint-breadth counts are lower bounds: a study we missed can only raise them.
- **Counting rule.** Breadth depends on counting a generic STDP or Hebbian rule as U3 and D4a. Without that rule, U3 and D4a would drop sharply and most network studies would add only one or two processes.
- **Grade boundaries.** "Named pathway" grades are judgement calls. A model counts when it represents the sensor or the effector of Table 2 explicitly, not when it reproduces the same rule.
- **Preparations.** Many level-5 models come from cortex, striatum or abstract networks, not adult CA1. The source document's plausibility column (Table 2 there) still applies.

## Sources

All found in PubMed or at the publisher on 7–9 December 2026, and all read at least at abstract level. Entries marked "full text" were also searched in the full text for the claim this report makes.

- Alvarez & Squire 1994, *PNAS* 91:7041; abstract. [PMID 8041742](https://pubmed.ncbi.nlm.nih.gov/8041742/)
- Barrett et al. 2009, *PLoS Comput Biol* 5:e1000259; abstract. [PMID 19148264](https://pubmed.ncbi.nlm.nih.gov/19148264/)
- Bhalla & Iyengar 1999, *Science* 283:381; abstract. [PMID 9888852](https://pubmed.ncbi.nlm.nih.gov/9888852/)
- Bienenstock, Cooper & Munro 1982, *J Neurosci* 2:32; abstract. [PMID 7054394](https://pubmed.ncbi.nlm.nih.gov/7054394/)
- Castellani, Bazzani & Cooper 2009, *PNAS* 106:14091; abstract. [PMID 19666550](https://pubmed.ncbi.nlm.nih.gov/19666550/)
- Clopath et al. 2008, *PLoS Comput Biol* 4:e1000248; abstract. [PMID 19112486](https://pubmed.ncbi.nlm.nih.gov/19112486/)
- Costa et al. 2015, *eLife* 4:e09457; full text. [PMID 26308579](https://pubmed.ncbi.nlm.nih.gov/26308579/)
- Cui et al. 2016, *eLife* 5:e13185; abstract. [doi:10.7554/eLife.13185](https://doi.org/10.7554/eLife.13185)
- Deger, Seeholzer & Gerstner 2018, *Cereb Cortex* 28:1396; abstract. [PMID 29300903](https://pubmed.ncbi.nlm.nih.gov/29300903/)
- Deperrois & Graupner 2020, *PLoS Comput Biol* 16:e1008265; abstract. [PMID 32976516](https://pubmed.ncbi.nlm.nih.gov/32976516/)
- Destexhe, Mainen & Sejnowski 1994, *J Comput Neurosci* 1:195; abstract. [PMID 8792231](https://pubmed.ncbi.nlm.nih.gov/8792231/)
- Dittman, Kreitzer & Regehr 2000, *J Neurosci* 20:1374; abstract. [PMID 10662828](https://pubmed.ncbi.nlm.nih.gov/10662828/)
- Earnshaw & Bressloff 2006, *J Neurosci* 26:12362; abstract. [PMID 17122061](https://pubmed.ncbi.nlm.nih.gov/17122061/)
- Ecker et al. 2022, *eLife* 11:e71850; abstract. [PMID 35040779](https://pubmed.ncbi.nlm.nih.gov/35040779/)
- Fauth, Wörgötter & Tetzlaff 2015, *PLoS Comput Biol* 11:e1004031, abstract ([PMID 25590330](https://pubmed.ncbi.nlm.nih.gov/25590330/)) and 11:e1004684, abstract ([PMID 26713858](https://pubmed.ncbi.nlm.nih.gov/26713858/))
- González-Rueda et al. 2018, *Neuron* 97:1244; full text. [PMID 29503184](https://pubmed.ncbi.nlm.nih.gov/29503184/)
- Graupner & Brunel 2007, *PLoS Comput Biol* 3:e221; abstract. [PMID 18052535](https://pubmed.ncbi.nlm.nih.gov/18052535/)
- Graupner & Brunel 2012, *PNAS* 109:3991; abstract. [PMID 22357758](https://pubmed.ncbi.nlm.nih.gov/22357758/)
- Haga & Fukai 2018, *eLife* 7:e34171; abstract. [doi:10.7554/eLife.34171](https://doi.org/10.7554/eLife.34171)
- Jain & Bhalla 2009, *PLoS Comput Biol* 5:e1000287; abstract. [PMID 19242559](https://pubmed.ncbi.nlm.nih.gov/19242559/)
- Káli & Dayan 2004, *Nat Neurosci* 7:286; abstract. [PMID 14983183](https://pubmed.ncbi.nlm.nih.gov/14983183/)
- Kastellakis, Silva & Poirazi 2016, *Cell Rep* 17:1491; full text. [PMC5149530](https://pmc.ncbi.nlm.nih.gov/articles/PMC5149530/)
- Lisman 1985, *PNAS* 82:3055; abstract. [PMID 2986148](https://pubmed.ncbi.nlm.nih.gov/2986148/)
- Lisman 1989, *PNAS* 86:9574; abstract. [PMID 2556718](https://pubmed.ncbi.nlm.nih.gov/2556718/)
- Luboeinski & Tetzlaff 2021, *Commun Biol* 4:275; abstract. [doi:10.1038/s42003-021-01778-y](https://doi.org/10.1038/s42003-021-01778-y)
- Markram, Wang & Tsodyks 1998, *PNAS* 95:5323; abstract. [PMID 9560274](https://pubmed.ncbi.nlm.nih.gov/9560274/)
- McClelland, McNaughton & O'Reilly 1995, *Psychol Rev* 102:419; abstract. [PMID 7624455](https://pubmed.ncbi.nlm.nih.gov/7624455/)
- Miller et al. 2005, *PLoS Biol* 3:e107; abstract. [PMID 15819604](https://pubmed.ncbi.nlm.nih.gov/15819604/)
- O'Donnell & Sejnowski 2014, *Neuron* 82:398; abstract. [PMID 24742462](https://pubmed.ncbi.nlm.nih.gov/24742462/)
- Olcese, Esser & Tononi 2010, *J Neurophysiol* 104:3476; abstract. [doi:10.1152/jn.00593.2010](https://doi.org/10.1152/jn.00593.2010)
- Remme et al. 2021, *PLoS Comput Biol* 17:e1009681; abstract. [PMC8683039](https://pmc.ncbi.nlm.nih.gov/articles/PMC8683039/)
- Romani & Tsodyks 2015, *Hippocampus* 25:94; abstract. [PMID 25155013](https://pubmed.ncbi.nlm.nih.gov/25155013/)
- Sajikumar, Morris & Korte 2014, *PNAS*; abstract. [PMID 25092326](https://pubmed.ncbi.nlm.nih.gov/25092326/)
- Shouval, Bear & Cooper 2002, *PNAS* 99:10831; abstract. [PMID 12136127](https://pubmed.ncbi.nlm.nih.gov/12136127/)
- Shouval 2005, *PNAS* 102:14440; abstract. [PMID 16189022](https://pubmed.ncbi.nlm.nih.gov/16189022/)
- Smolen, Baxter & Byrne 2006, *Biophys J* 90:2760; abstract. [PMID 16415049](https://pubmed.ncbi.nlm.nih.gov/16415049/)
- Smolen, Baxter & Byrne 2012, *PLoS Comput Biol* 8:e1002620; abstract. [PMID 22876169](https://pubmed.ncbi.nlm.nih.gov/22876169/)
- Tetzlaff et al. 2011, *Front Comput Neurosci* 5:47; abstract. [PMID 22203799](https://pubmed.ncbi.nlm.nih.gov/22203799/)
- Triesch, Vo & Hafner 2018, *eLife* 7:e37836; full text. [PMC6181566](https://pmc.ncbi.nlm.nih.gov/articles/PMC6181566/)
- Tsodyks & Markram 1997, *PNAS* 94:719; abstract. [PMID 9012851](https://pubmed.ncbi.nlm.nih.gov/9012851/)
- van Rossum, Bi & Turrigiano 2000, *J Neurosci* 20:8812; abstract. [PMID 11102489](https://pubmed.ncbi.nlm.nih.gov/11102489/)
- Wei, Krishnan & Bazhenov 2016, *J Neurosci* 36:4231; abstract. [PMID 27076422](https://pubmed.ncbi.nlm.nih.gov/27076422/)
- Yeung et al. 2004, *PNAS* 101:14943; abstract. [PMID 15466713](https://pubmed.ncbi.nlm.nih.gov/15466713/)
- Zenke, Hennequin & Gerstner 2013, *PLoS Comput Biol* 9:e1003330; full text. [PMID 24244138](https://pubmed.ncbi.nlm.nih.gov/24244138/)
- Zenke, Agnes & Gerstner 2015, *Nat Commun* 6:6922; abstract. [PMC4411307](https://pmc.ncbi.nlm.nih.gov/articles/PMC4411307/)
- Zhabotinsky 2000, *Biophys J* 79:2211; abstract. [PMID 11053103](https://pubmed.ncbi.nlm.nih.gov/11053103/)
- Ziegler et al. 2015, *J Neurosci* 35:1319; abstract. [PMID 25609644](https://pubmed.ncbi.nlm.nih.gov/25609644/)

Experimental papers cited for biochemistry (Jahr & Stevens 1990, Mulkey 1994, Lee 2000, Norimoto 2018, Oh 2015, Diering 2017 and others) are listed with their PubMed records in the source document.
