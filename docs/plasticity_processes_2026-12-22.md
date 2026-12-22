# The plasticity processes, one by one, with diagrams

Dec 22, 2026 · Max Talanov

This is a list of the 23 plasticity processes of the [upscaling and downscaling model](plasticity_up_down_model_2026-11-06.md):
8 upscaling (U1–U8) and 15 downscaling (D1–D14, with D4 split into a and b). Each one gets a short diagram of
what triggers it, what senses the trigger, what changes, and which state of the model it acts on. Each one also
says where it stands in this repository and in [tinyCA3](https://github.com/max-talanov/tinyCA3).

Timescales, mechanisms, equations and sources are in the model document. The evidence for each process is in
the [literature grades](plasticity_literature_grades_2026-12-07.md). This page only collects them, and it uses
the same numbering throughout.

## How to read the diagrams

Every diagram runs left to right: **trigger → sensor → effector → model state**.

- Red boxes raise a synapse (upscaling), blue boxes lower it (downscaling), and grey boxes are the model state
  the process acts on.
- A dashed arrow is a link the model document marks as a hypothesis, or one whose mechanism is unresolved.
- The model states are the chain of Figure 2 of the model document: release (u, x, U), segment signal
  (g_Ca, or calcium c in tinyCA3), tag T, PRP pool P, and stored weight w_cap (z in tinyCA3).

Status words: **running** means the process is in the simulation and is used in results. **Bench** means it is
coded and tested, but off in the main runs. **Planned** means it is in `docs/plan.md`. **Candidate** means it is
proposed in the model document only. **None** means it is not in the model.

## The whole chain

All 23 processes, attached to the state they act on. Read down the middle for the chain, and across each row for
what raises or lowers that state.

```mermaid
flowchart TB
    classDef up fill:#f6d0c4,stroke:#c0392b,color:#000
    classDef down fill:#cfe0f3,stroke:#2c6aa0,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000,font-weight:bold

    R["Release<br/>u, x, U"]:::state
    S["Segment signal<br/>g_Ca / calcium c"]:::state
    T["Tag T"]:::state
    P["PRP pool P"]:::state
    W["Stored weight<br/>w_cap / z"]:::state
    H["Hippocampal<br/>dependence"]:::state

    R --> S --> T --> W
    P -->|gates capture| W
    W --> H

    U1["U1 neurotransmission"]:::up --> R
    U2["U2 STP facilitation"]:::up --> R
    D1["D1 vesicle depletion"]:::down --> R
    D2["D2 presynaptic GPCR"]:::down --> R
    D4b["D4b eCB / CB1 t-LTD"]:::down --> R

    U3["U3 Ca²⁺ / kinase"]:::up --> S
    D4a["D4a calcineurin / PP1 LTD"]:::down --> S
    D10["D10 GluN2A/2B threshold"]:::down --> S

    U4["U4 AMPAR insertion, early LTP"]:::up --> T
    U5["U5 tagging and capture"]:::up --> T
    D8["D8 GluA2 endocytosis"]:::down --> T
    D5["D5 PP1 depotentiation"]:::down --> T

    D9["D9 PRP competition"]:::down --> P
    D7["D7 mGluR5 local-translation LTD"]:::down --> P
    D14a["D14 proteasome, PRP side"]:::down --> P

    U6["U6 transcription, late LTP"]:::up --> W
    U7["U7 SWR replay"]:::up --> W
    D3["D3 SWR NMDAR depression"]:::down --> W
    D6["D6 heterosynaptic depression"]:::down --> W
    D11["D11 Homer1a sleep scaling"]:::down --> W
    D12["D12 synaptic scaling"]:::down --> W
    D13["D13 complement pruning"]:::down --> W
    D14b["D14 protein turnover"]:::down --> W

    U8["U8 system consolidation"]:::up --> H
```

D14 appears twice because it acts on both P and w_cap, as in Figure 2 of the model document.

## Summary table

**Table 1.** The 23 processes, their timescale and the state they act on, with their status here and in
tinyCA3. Order is as in Tables 1 and 2 of the model document: upscaling from fastest to slowest, downscaling
by onset.

| # | Process | Timescale | Acts on | tinyHippo-bio-plasticity (CA1) | tinyCA3 |
| --- | --- | --- | --- | --- | --- |
| U1 | Neurotransmission | ms (AMPA) to 100s of ms (NMDA) | release → conductance | Running: AMPA, GABA_A; NMDA planned | Running: AMPA + NMDA |
| U2 | Short-term facilitation | 10 ms–1 s | release, u | Running, verified (`TMSyn`) | Running (Tsodyks–Markram on every synapse) |
| U3 | Ca²⁺ / kinase cascades | 1 s–5 min | segment signal | Planned, S4–S5 | Running: abstract calcium c, potentiation threshold θ_p |
| U4 | AMPAR trafficking, early LTP | 1–30 min, decays over 1–3 h | tag / early weight | Planned, S4 | Running: early weight T̃ |
| U5 | Synaptic tagging and capture | tag under 3 h | tag, PRP pool | Planned, S4 | Running: tag \|T̃\| > 0.2, PRP pool per cell, DA/5-HT gate |
| U6 | Transcription, late LTP | onset 30–60 min, stable by 4–8 h | stored weight | Planned, S4 | Running: captured weight z |
| U7 | SWR replay | ripple 40–100 ms; recurs for hours | stored weight, via tags | Planned, S4 (imposed input) | Running: SWR trigger cells start the replay |
| U8 | System consolidation | days to years | hippocampal dependence | None | None |
| D1 | Vesicle-pool depletion | 10 ms–10 s | release, x | Running, verified | Running |
| D3 | SWR-triggered NMDAR depression | ripple; lasts hours | stored weight of non-replayed inputs | Candidate | Bench (`downscale.py`, Norimoto rule) |
| D2 | Presynaptic GPCR inhibition | 50 ms–min; tonic for hours | release, U | A1R verified (`TMSynPI`), not in circuit | None |
| D4a | NMDAR → calcineurin/PP1 LTD | induction s–min | segment signal (sign) | Candidate | Running: depression threshold θ_d; LTD can be captured |
| D4b | Endocannabinoid → CB1 t-LTD | induction s–min | release, U | Candidate (developmental) | None |
| D5 | PP1 depotentiation | min–tens of min | tag | Candidate | None |
| D6 | IP3R/calcineurin heterosynaptic depression | min–hours | stored weight of inactive neighbours | Candidate | None |
| D7 | mGluR5 → local-translation LTD | min–1 day | PRP machinery | Deferred | None |
| D9 | PRP competition | 30 min–8 h | PRP pool | Not in the equations yet | None: one pool per cell, but capture does not consume it |
| D10 | GluN2A/2B threshold shift | 30 min–days | segment signal, θ_p | Candidate | None: thresholds fixed |
| D11 | Homer1a–mGluR5 sleep scaling | hours, each sleep cycle | stored weight | Deferred | None (the bench scaling factor s could carry it) |
| D8 | Constitutive GluA2 endocytosis | under 3 h; weeks for old memory | tag | Planned, S4 | Running: tag decay, k_rel |
| D14 | Proteasome degradation and turnover | hours to weeks | PRP pool, stored weight | Candidate | None: z does not decay |
| D12 | CaMKIV/TNFα synaptic scaling | hours to days | stored weight, multiplicative | Candidate | None |
| D13 | Complement pruning, Rac1/cofilin | days to months | whole synapse | Deferred | None |

Counted per model: this repository runs **4** (U1, U2, D1, D2 as a verified mechanism) and plans 9. tinyCA3
runs **10** (U1–U7, D1, D4a, D8), with D3 on a bench. These are the counts of the
[model comparison](plasticity_model_comparison_2026-12-17.md).

## Upscaling

### U1 Neurotransmission

Every synaptic event opens receptor channels. AMPA carries the fast current. NMDA adds a slow one that needs
depolarization to lift its Mg²⁺ block, and it is the main calcium entry that later steps read.

```mermaid
flowchart LR
    classDef up fill:#f6d0c4,stroke:#c0392b,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["presynaptic spike"]:::up --> B["glutamate release"]:::up --> C["AMPAR and NMDAR open<br/>NMDA needs depolarization"]:::up --> D["synaptic conductance<br/>Δg = w · A_n"]:::state
```

- **Here:** AMPA and GABA_A run; NMDA with Mg²⁺ block is planned for S4.
- **tinyCA3:** AMPA and NMDA on every synapse (P1 NMDA/AMPA ratio 0.3).

### U2 Short-term facilitation

Residual presynaptic calcium raises the fraction u of resources that each spike releases, for tens to hundreds
of milliseconds.

```mermaid
flowchart LR
    classDef up fill:#f6d0c4,stroke:#c0392b,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["spike train"]:::up --> B["residual presynaptic Ca²⁺"]:::up --> C["release fraction u rises<br/>decays with τ_fac"]:::up --> D["release A_n = u · x"]:::state
```

- **Here:** `TMSyn`, verified against the closed form.
- **tinyCA3:** Tsodyks–Markram on every synapse.

### U3 Ca²⁺ / kinase cascades

Calcium in the dendritic segment decides whether a weight update happens. High calcium drives the kinases
(CaMKII) that set potentiation.

```mermaid
flowchart LR
    classDef up fill:#f6d0c4,stroke:#c0392b,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["coincident pre and post activity"]:::up --> B["NMDAR / VGCC Ca²⁺<br/>in the segment"]:::up --> C["CaMKII and other kinases<br/>above θ_p"]:::up --> D["segment signal<br/>g_Ca(V_seg) / calcium c"]:::state
```

- **Here:** lumped into g_Ca(V_seg) with no explicit kinase; planned for S4–S5.
- **tinyCA3:** an abstract calcium c that jumps by c_pre at each presynaptic spike and by c_post at each
  postsynaptic spike (Luboeinski & Tetzlaff 2021). Potentiation runs while c > θ_p = 3. It is not computed from
  the NMDA current.

### U4 AMPAR trafficking, early LTP

Kinase activity inserts AMPARs into the synapse. This needs no new protein, and it fades within hours unless it
is captured.

```mermaid
flowchart LR
    classDef up fill:#f6d0c4,stroke:#c0392b,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["segment signal above θ_p"]:::up --> B["CaMKII phosphorylates<br/>GluA1, TARPs"]:::up --> C["AMPARs inserted<br/>no protein synthesis"]:::up --> D["early weight / tag T"]:::state
```

- **Here:** carried by the tag T in the plan; S4.
- **tinyCA3:** the early weight T̃, which rises while c > θ_p and relaxes back with k_rel.

### U5 Synaptic tagging and capture

Induction leaves a local tag. The tag is kept only if plasticity-related proteins (PRPs) arrive before it
decays. A strong input, or a neuromodulator, can supply the PRPs for a weak input's tag.

```mermaid
flowchart LR
    classDef up fill:#f6d0c4,stroke:#c0392b,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["induction"]:::up --> B["tag set<br/>|T| above θ_tag"]:::state
    M["strong input or<br/>DA (D1/D5), 5-HT (5-HT7)"]:::up --> G["cAMP / PKA<br/>synthesis trigger G"]:::up --> P["PRP pool P"]:::state
    B --> C["capture<br/>tag and PRPs together"]:::up
    P --> C
    C --> W["stored weight"]:::state
```

- **Here:** `SegTag` with T, P and h(P); planned for S4.
- **tinyCA3:** a tag is |T̃| > 0.2. There is one PRP pool per pyramidal cell, and it is made only while the summed
  tag of the cell's synapses exceeds θ_pro = θ0 / (G + 0.001). The synthesis trigger G is opened by DA or 5-HT
  (κ = 1.0 each) and outlasts the modulator. DA and 5-HT reach either their own pattern's cells or, by volume
  transmission, every cell.

### U6 Transcription, late LTP

With PRPs present, the potentiated state stops decaying. In slices it is stable by 4–8 hours.

```mermaid
flowchart LR
    classDef up fill:#f6d0c4,stroke:#c0392b,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["PRPs reach a tagged synapse"]:::up --> B["structural change<br/>new receptors and scaffold"]:::up --> C["weight no longer decays<br/>stable by 4–8 h"]:::up --> D["stored weight<br/>w_cap / z"]:::state
```

- **Here:** w_cap; S4.
- **tinyCA3:** the captured weight z, with τ_z = 60 min. Readout is W = 1 + T̃ + z. z moves toward +1 for a
  potentiated tag, and toward −0.5 for a depressed one.

### U7 SWR replay

Sharp-wave ripples reactivate the cells of recent experience. Each reactivation can drive tags and capture
again.

```mermaid
flowchart LR
    classDef up fill:#f6d0c4,stroke:#c0392b,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["offline state<br/>sleep, quiet rest"]:::up --> B["sharp wave<br/>CA3 population burst"]:::up --> C["replayed cells co-fire<br/>40–100 ms"]:::up --> D["tags refreshed<br/>capture repeated"]:::state
```

- **Here:** an imposed sharp-wave-like input, not emergent; S4.
- **tinyCA3:** SWR trigger cells start each event in the recurrent network. Replay acts on tags through the
  same calcium rule. Captured patterns are replayed about 2.2× as often as chance (tinyCA3 report of
  2026-12-19).

### U8 System consolidation

Over days to years, a memory stops depending on the hippocampus. This is loss of dependence, not proof that
the trace has moved.

```mermaid
flowchart LR
    classDef up fill:#f6d0c4,stroke:#c0392b,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["repeated replay<br/>days to weeks"]:::up --> B["hippocampo-cortical<br/>coordination"]:::up -.-> C["cortical traces strengthen"]:::up --> D["hippocampal dependence falls"]:::state
```

- **Here and in tinyCA3:** out of scope.

## Downscaling

### D1 Vesicle-pool depletion

Each release uses part of the readily releasable pool, so later responses in a train shrink until it recovers.

```mermaid
flowchart LR
    classDef down fill:#cfe0f3,stroke:#2c6aa0,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["spike train"]:::down --> B["VGCC Ca²⁺, release"]:::down --> C["readily releasable pool<br/>depleted, recovers with τ_rec"]:::down --> D["available resources x"]:::state
```

- **Here:** x in `TMSyn`, verified, in the circuit.
- **tinyCA3:** x on every synapse.

### D3 SWR-triggered NMDAR depression

Ripples trigger NMDAR-dependent depression of inputs, and silencing ripples prevents the overnight fall of net
weight (Norimoto 2018). Whether replay content decides which inputs are depressed is our hypothesis.

```mermaid
flowchart LR
    classDef down fill:#cfe0f3,stroke:#2c6aa0,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["SWR"]:::down --> B["NMDAR activation<br/>in non-replayed input"]:::down -.-> C["AMPAR weakening<br/>effector unresolved"]:::down --> D["stored weight of<br/>non-replayed inputs"]:::state
```

- **Here:** candidate.
- **tinyCA3:** bench. `downscale.py` scales a synapse down toward a floor s_min after each event where its
  presynaptic cell fired and its postsynaptic cell did not. It multiplies transmission as W_eff = s · W, and it
  is off in the main runs.

### D2 Presynaptic GPCR inhibition

A1R, GABA_B and group II/III mGluRs lower release probability, tonically and after activity.

```mermaid
flowchart LR
    classDef down fill:#cfe0f3,stroke:#2c6aa0,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["adenosine, GABA,<br/>glutamate spillover"]:::down --> B["A1R, GABA_B,<br/>group II/III mGluR"]:::down --> C["Gi/o inhibits VGCCs<br/>and release machinery"]:::down --> D["release probability U_eff"]:::state
```

- **Here:** A1R verified in `TMSynPI` (tonic plus phasic, Mitchell 1993), not yet in the circuit.
- **tinyCA3:** none. Its 5-HT1A receptor is Gi-coupled too, but it acts postsynaptically through GIRK
  channels, not on release.

### D4a NMDAR → calcineurin/PP1 LTD

Moderate, prolonged calcium favours phosphatases over kinases, and AMPARs are removed. The same calcium signal
can mean potentiation or depression, depending on its level.

```mermaid
flowchart LR
    classDef down fill:#cfe0f3,stroke:#2c6aa0,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["1–3 Hz input"]:::down --> B["moderate NMDAR Ca²⁺<br/>θ_d ≤ Ca < θ_p"]:::down --> C["calcineurin frees PP1<br/>GluA1 dephosphorylated<br/>AMPAR endocytosis"]:::down --> D["segment signal sets<br/>the sign: depression"]:::state
```

- **Here:** candidate, as the two-threshold rule (Eq. 8 of the model document).
- **tinyCA3:** running. Depression acts while c > θ_d = 1.2. A depressed tag (T̃ < −0.2) can be captured too,
  with z moving toward −0.5, which is a late LTD.

### D4b Endocannabinoid → CB1 t-LTD

When a postsynaptic spike precedes a presynaptic one, the postsynaptic cell releases endocannabinoid, which
lowers release through presynaptic CB1. It is lost in adult CA3→CA1.

```mermaid
flowchart LR
    classDef down fill:#cfe0f3,stroke:#2c6aa0,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["post before pre"]:::down --> B["post mGluR, Ca²⁺<br/>eCB synthesis"]:::down --> C["retrograde CB1<br/>with presynaptic NMDAR"]:::down --> D["release U lowered"]:::state
```

- **Here:** candidate, and developmental: the model document lists it as open.
- **tinyCA3:** none.

### D5 PP1 depotentiation

Low-frequency stimulation soon after induction reverses recent LTP, and it can remove the tag itself. The
window runs from under 3 to over 20 minutes, depending on protocol.

```mermaid
flowchart LR
    classDef down fill:#cfe0f3,stroke:#2c6aa0,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["LFS shortly<br/>after induction"]:::down --> B["NMDAR Ca²⁺ and A1R"]:::down --> C["PP1 reverses<br/>phosphorylation"]:::down --> D["tag reset<br/>T → ρ T"]:::state
```

- **Here:** candidate, as a second falsification arm for capture.
- **tinyCA3:** none.

### D6 IP3R/calcineurin heterosynaptic depression

Potentiating several spines on a dendrite shrinks nearby unstimulated ones. Blocking calcineurin, IP3Rs or
group I mGluRs stops the shrinkage but not the potentiation.

```mermaid
flowchart LR
    classDef down fill:#cfe0f3,stroke:#2c6aa0,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["neighbours potentiated"]:::down --> B["group I mGluR,<br/>IP3R Ca²⁺ release"]:::down --> C["calcineurin<br/>inactive spines shrink"]:::down --> D["weight of inactive<br/>synapses on the segment"]:::state
```

- **Here:** candidate (Eq. 13 of the model document).
- **tinyCA3:** none. Its calcium is per synapse and does not spread to neighbours.

### D7 mGluR5 → local-translation LTD

Group I mGluR activation starts local dendritic translation of Arc and other proteins, which raises AMPAR
endocytosis for a long time. That it competes with capture for the same machinery is our hypothesis.

```mermaid
flowchart LR
    classDef down fill:#cfe0f3,stroke:#2c6aa0,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["group I mGluR activation"]:::down --> B["local translation<br/>Arc, STEP, MAP1B"]:::down --> C["AMPAR endocytosis"]:::down
    B -.-> D["PRP / translation machinery"]:::state
```

- **Here:** deferred: no equation until its sign and its tag are decided.
- **tinyCA3:** none.

### D9 PRP competition

When synthesis is limited, new late LTP on one pathway is made at the expense of maintaining earlier LTP on
another. There is no sensor, only a finite pool.

```mermaid
flowchart LR
    classDef down fill:#cfe0f3,stroke:#2c6aa0,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["many tagged synapses"]:::down --> B["finite synthesis"]:::down --> C["capture consumes PRPs<br/>−γ Σ k_cap h(P) T_j"]:::down --> D["PRP pool P shared<br/>within a compartment"]:::state
```

- **Here:** not in the equations yet (Eq. 11 of the model document is the proposed form).
- **tinyCA3:** none. There is one pool per cell, but capture does not consume it, so tagged synapses do not
  compete.

### D10 GluN2A/2B threshold shift

The crossover between depression and potentiation moves with recent activity: the BCM sliding threshold. NMDAR
subunit composition is one possible substrate.

```mermaid
flowchart LR
    classDef down fill:#cfe0f3,stroke:#2c6aa0,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["high recent activity"]:::down --> B["GluN2A/2B ratio rises"]:::down -.-> C["θ_p raised<br/>depression favoured"]:::down --> D["segment signal threshold"]:::state
```

- **Here:** candidate (Eq. 9).
- **tinyCA3:** none. θ_p and θ_d are fixed.

### D11 Homer1a–mGluR5 sleep scaling

During sleep, Homer1a and group I mGluR signalling remove and dephosphorylate AMPARs. Large synapses are
spared, so the scaling is not uniform.

```mermaid
flowchart LR
    classDef down fill:#cfe0f3,stroke:#2c6aa0,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["sleep need<br/>noradrenaline falls, adenosine"]:::down --> B["Homer1a expressed"]:::down --> C["mGluR5 signalling<br/>GluA1 dephosphorylated"]:::down --> D["stored weight,<br/>one step per sleep cycle"]:::state
```

- **Here:** deferred (Eq. 14).
- **tinyCA3:** none. The bench scaling factor s of D3 could carry a global step, but there is no rule for it.

### D8 Constitutive GluA2 endocytosis

With no sensor at all, AMPARs added in early LTP are removed again unless capture keeps them. Over weeks the
same removal also erodes established memories.

```mermaid
flowchart LR
    classDef down fill:#cfe0f3,stroke:#2c6aa0,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["no capture"]:::down --> B["constitutive<br/>GluA2 endocytosis"]:::down --> C["inserted AMPARs removed"]:::down --> D["tag decays<br/>−T / τ_tag"]:::state
```

- **Here:** planned, as τ_tag in S4. Its slower action on captured weight is not in the plan.
- **tinyCA3:** running, as the relaxation of T̃ at rate k_rel.

### D14 Ubiquitin–proteasome degradation and protein turnover

Two parts. Basal turnover replaces the proteins that hold a weight within days to weeks, so a weight outlasts
its molecules only if something rebuilds it. Activity-driven degradation remodels the PSD and is needed for late
LTP.

```mermaid
flowchart LR
    classDef down fill:#cfe0f3,stroke:#2c6aa0,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["NMDAR Ca²⁺ or<br/>sustained activity"]:::down --> B["E3 ligases, e.g. Mdm2<br/>ubiquitinate PSD proteins"]:::down --> C["proteasome"]:::down
    C --> D["PSD composition"]:::state
    C -.-> E["constraint R on capture<br/>(hypothesis, Eq. 17)"]:::state
    F["basal turnover<br/>no sensor"]:::down --> G["captured weight decays<br/>−w_cap / τ_turn"]:::state
```

- **Here:** candidate (Eqs. 16 and 17). The LTD evidence conflicts.
- **tinyCA3:** none. z never decays, so the model assumes perfect maintenance.

### D12 CaMKIV/TNFα synaptic scaling

Sustained changes in firing scale all of a neuron's excitatory synapses together, preserving their relative
sizes.

```mermaid
flowchart LR
    classDef down fill:#cfe0f3,stroke:#2c6aa0,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["firing rate r<br/>above target r*"]:::down --> B["somatic Ca²⁺ → CaMKIV<br/>glial TNFα"]:::down --> C["multiplicative<br/>AMPAR change"]:::down --> D["every weight<br/>of the cell"]:::state
```

- **Here:** candidate (Eq. 15). It needs a stated compression factor for any short run.
- **tinyCA3:** none.

### D13 Complement pruning and Rac1/cofilin forgetting

Over long periods, weak synapses are tagged by complement and removed by microglia, and actin disassembly
erases structure.

```mermaid
flowchart LR
    classDef down fill:#cfe0f3,stroke:#2c6aa0,color:#000
    classDef state fill:#e6e6e6,stroke:#555,color:#000
    A["weak, uncaptured synapse"]:::down --> B["C1q / C3 deposited"]:::down --> C["microglial CR3<br/>engulfment"]:::down --> D["synapse removed"]:::state
    E["Rac1 → cofilin"]:::down --> F["actin disassembly"]:::down --> D
```

- **Here:** deferred: it ends a trace's life, far beyond any planned run.
- **tinyCA3:** none.

## What the list shows

- **Both models cover the fast end and the capture chain, and neither covers the slow downscaling.** Of the 15
  downscaling processes, tinyCA3 runs 3 (D1, D4a, D8) and this repository runs or has verified 2 (D1, D2). The
  processes that lower a stored weight (D3, D6, D11–D14) exist only as candidates or as the tinyCA3 bench.
- **Nothing bounds or erodes a captured weight in either model.** z in tinyCA3 saturates at +1 through its
  capture equation, but never decays (D14), never competes (D9) and is never scaled (D11, D12).
- **The next process in each model follows from this.** For tinyCA3 it is D3 on its existing bench or D6,
  which the comparison report names as what Li 2016 has and tinyCA3 lacks. For this repository it is S4, which
  brings in U3–U7 and D8 together.

## Sources

Processes, timescales and equations: [plasticity_up_down_model_2026-11-06.md](plasticity_up_down_model_2026-11-06.md).
Process counts: [plasticity_model_comparison_2026-12-17.md](plasticity_model_comparison_2026-12-17.md). tinyCA3
mechanisms: `neuron/TMExp2SynNMDA_STC.mod`, `stc.py` and `downscale.py` in
[max-talanov/tinyCA3](https://github.com/max-talanov/tinyCA3), read on 22 December 2026. The diagrams are
schematic summaries of those documents and add no new claims about mechanism; dashed arrows mark links the
model document gives as hypotheses or as unresolved.
