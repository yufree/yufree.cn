---
title: Recap of CASMI 2026
author: Miao Yu
date: '2026-12-16'
slug: recap-of-casmi-2026
categories: []
tags:
  - metabolomics
---

## 1. Anatomy of the Shake-Up: Harvesting Public-Split Assumptions

![Enveda CASMI 2026 Public-to-Private Shake-Up Landscape](images/fig1_shakeup_landscape.png)

Aligning the final 7,425-team Public LB snapshot with the Private Top-2,600 leaderboard reveals four structural patterns:

### 1.1 The `0.370` Public-Kernel Dam

On Public LB, **`1,249` teams tied at `0.532`** (ranks `#719–#1,967`). On Private LB, a nearly identical **`871`-team plateau stacked up at `0.370`** (`#1,166–#2,036`). `cosmorin` (`0.535 → 0.383`, Private `#312`) barely cleared the `0.382` Silver line through slight upstream tuning, whereas nearly every post-hoc tweak anchored inside the `0.531–0.532` regime was compressed into `0.364–0.370`.

### 1.2 Benchmark Standings Across Key Teams

| Tier / Team | Public Rank | Public LB | Private Rank | Private LB | Shift (`Priv - Pub`) | Diagnosis |
|:---|:--:|:--:|:--:|:--:|:--:|:---|
| **`MarvinTMB`** | `#2,445–2,465` | `0.529` | **`#1`** | **`0.509`** | **`-0.020`** | Near-invariant generalization above `0.50` MRR |
| **`Ignis in Specu`** | `#6–7` | `0.569` | **`#2`** | **`0.486`** | `-0.083` | Strong MS2 modeling tempered against prior blow-up |
| **`Camaro`** | `#15–16` | `0.560` | **`#3`** | **`0.473`** | `-0.087` | Top-tier out-of-split spectral fidelity |
| **`Shehab Alshehabi`** | `#2` | `0.587` | **`#5`** | **`0.463`** | `-0.124` | Genuine signal mixed with `~0.12` Public specialization |
| **`ShunkiKyoya`** | `#4,647–4,650` | `0.427` | **`#11`** | **`0.448`** | **`+0.021`** | **+4,636 rank jump**, completely avoided Public-skew traps |
| **`Francesco Rubbo`** | `#4,768–4,774` | `0.409` | `#69` | `0.409` | `±0.000` | Zero Public→Private drift (Silver anchor) |
| **`LitvinKA`** | `#4,894–4,897` | `0.394` | `#74` | `0.408` | `+0.014` | Positive Private shift into Silver |
| **`Aneesh & Yash & Vamshi`** | **`#1`** | **`0.595`** | `#253` | `0.386` | **`-0.209`** | Heavy overfitting to Public evaluation quirks |
| **`tu tu tu du`** | `#5` | `0.573` | `#2,215` | `0.367` | **`-0.206`** | Collapsed outside Top 2,200 |
| **`cosmorin`** | `#358–553` | `0.535` | `#312` | `0.383` | `-0.152` | Terminal point of the public stack progression |
| **`yufree` (final selection `B45`)** | `#719–1,967` | `0.532` best (`0.530` selected) | `#1,562` | `0.370` | **`-0.160` selected; `-0.162` best-Public comparison** | Landed at the `871`-team `0.370` ceiling (`-0.004` shy of Bronze) |

### 1.3 Exclusion Probe: Class-1 Reference Matching Improved on Private

Before dissecting re-ranking layers, we eliminate the obvious explanation ("maybe Private had fewer Class-1 library matches") using our standalone Route-1 probes:

| Probe | Ref | Scope | Public LB | Private LB | Shift (`Priv - Pub`) |
|:---|:--:|:---|:--:|:--:|:--:|
| `P1_R1_only` | `58922193` | Pure Class-1 spectral library lookup | `0.141` | `0.158` | **`+0.017`** |
| `P1_R1_only_v2` | `59290699` | Class-1 + refined adduct alignment | `0.134` | `0.172` | **`+0.038`** |
| `P1 +In-House Algo` | `59326499` | Class-1 + in-house formula verification algorithm | `0.142` | **`0.182`** | **`+0.040`** |

Reference-library identity matches were actually **more rewarding (`+0.040`) on Private**, ruling out fewer Class-1 library matches as the explanation. The main risk of the `-0.162` to `-0.209` drop therefore sits in **Class 2 / Class 3 unknown ranking** and **Public-tuned heuristic priors**.

------------------------------------------------------------------------

## 2. Five-Act Chronicle of the Community Frontier (`0.149 → 0.535`)

To understand why `871` teams piled onto the exact same `0.370` Private cliff, we need the full 3-month arc of the open Kaggle community baseline--- `alexchilton`'s landmark `231`-submission / `79`-arm public ablation table.

![Community Public Frontier Evolution vs Private Reality](images/fig5_community_history_timeline.png)

### 2.1 Five Eras of Public Stack Evolution

| Era | Window (UTC) | Public Climb | Key Contributors & Innovations | Post-Mortem Private Diagnosis |
|:---|:--:|:--:|:---|:---|
| **Act 1: Multi-Engine Spectral Foundations** | `09-18 ~ 11-01` | `0.333 → 0.480` | `haideptry / alexchilton` (Quad-Channel `0.333`), `ahmedberatozer` & `samanyu1808` (`ICEBERG + GLACIER` union & `[M+H]+` split `0.403`, `Engine-2` GBM depth 7 `0.450`, `PubChemLite` `0.455`), `obstacledeveloper` (`0.433`), `nursrijan` (`0.435`), `flexonafft` (`0.462`), `dmitriigluzdov` (`0.464`), `gwey1025 / sanpier` (neural rerank `0.467`), `romanrozen` (leader-safe consensus `0.472`), `busyaprime` (`0.477`), `bgunshui` (`0.480` dual neural) | **High real signal**: Built genuine dual-engine retrieval, GBDT ranking, and neural spectral embeddings (`0.348–0.360` Private base) |
| **Act 2: External Libraries & Spectral Networks** | `11-06 ~ 11-18` | `0.481 → 0.495` | `popwenman` (Gold Apex V22 / `scorer-train-v80` `0.481`), `ozertuu + alexchilton` (GNPS/MassBank external spectral overlay `TAU=0.80` `0.484`), `analyticaobscura` (`N-1c` test-set molecular networking `0.488`), `rogersjohnson` (`N-1c LAM=0.35` `0.492`), `taeyangg4` (`GNPS extlib + FR 3-25 + P5 Tail + N-1c D-L1` `0.495`) | **Healthy generalization (`r = 0.961`)**: Matching this stack at `B9 (0.495)` on Nov 20 already reached **`0.367` Private** |
| **Act 3: Public-Prior Explosion & `VT0`** | `11-21 ~ 11-28` | `0.498 → 0.512` | `goodpjw2008` (**`APRIOR + UNIQ`** `0.498`, plus **`E180X 1.1`** demoting `enveda-180` `0.501`), `alexchilton` (`_AP_KEEP1=False` `0.505`), `kozykappa / ozertuu` (**`NPXAUC=0.9999` + `NPF`** `0.505`), `ishankarnick` (**`VT0 47.7M`** 1-step biosynthetic derivatives + `STRAT` rules `0.509`, later `vtpid PS` `0.512`), `koushikrudra / junlaii` (`kmax=1` + `v1/v80` + Dual-Mode Neutral Mass Sync `0.511`) | **The Regime Break (`r → 0.072`)**: Our exact reproduction `B9 → B15` jumped `+0.014` Public yet **dropped `-0.010` on Private (`0.367 → 0.357`)** |
| **Act 4: Forward Simulator & `STRAT` Rollbacks** | `11-30 ~ 12-06` | `0.514 → 0.527` | `adityaraj0612` (`ICEBERG 2.1 + GLACIER` isomer reordering `0.514`), `dennis6886 / alexchilton` (`V66AG` 269k analog rebuild `0.517`), `kozykappa` (`formula-consensus overlay` `0.520→0.521`), `jiyuhao1213` (`FUSE_KEEP1=True` `0.522`), `omerfarukmerey` (**`STRAT` weak-group rollback** `0.524`), `jnliang` (**`e160` 6-paradigm fusion covering negative mode** `0.526`), `yunlong / dennis6886` (`TOP_NEIGHBOURS 8→12` `0.527`) | `V66AG` and `e160` plugged negative-mode blindspots, yet stayed trapped inside Act 3's prior cage (`B31 0.524 → 0.364 Priv`) |
| **Act 5: Bounded Rank-1 Swap & `Iter17`** | `12-07 ~ 12-14` | `0.531 → 0.535` | `sanpier` (**Neural Rank-1 Swap**: 4-voter unanimous swap capped at 15 ICE/GL-blind queries with `lib<0.825`, `0.531`), `cosmorin` (**`Iter17` 12-arch Ranks 2--25 `KEEP1` fusion**, `0.532 → 0.535`) | `cosmorin` finished Private **`0.383 (#312 Silver)`**; our **`B39 (Iter17)` & `B45 (18-arch)`** hit **`0.370`** Private |

### 2.2 Why the Community Fell Into a Public-Feedback Funnel

1.  **The Public Noise Ruler Disguised Overfitting**:  
    As quantified in `alexchilton`'s 231-run audit, the effective discriminating slice on Public LB was roughly `125–132` molecules (`1` Rank-2→1 flip ≈ `+0.004 to +0.008`, rerun jitter `±0.002`, and random `+0.005` false positives occurring `45%` of the time). Across `79` single-knob ablations, `42` hurt and `28` were flat; once true Act-2 spectral gains saturated, the only easy `+0.004` Public levers left were **distribution-skew priors (`NPX`, `E180X`, `APRIOR_KEEP1`, `UNIQ`)**. Meanwhile, custom neural models (`guhongbin`'s attempts, `B14/B16/B25a`) repeatedly showed negative Public deltas because they disturbed brittle prior chains---so the entire community systematically selected priors over genuine generalization.
2.  **Our Own Frontier Cadence Lesson**:  
    We matched the public frontier twice (`Nov 20 B9 0.495`, `Dec 06 B31 0.524`), trailed `sanpier 0.531` by 3 days due to our strict `KEEP1` assumption (`LB_HISTORY_REVIEW` caught it on `Dec 10`), and caught up cleanly at `0.532`. In hindsight, **Act 2 (`B9`, `0.367` Private) had already captured almost the entire generalizable Private upside of the public pipeline**---the remaining `+0.037` Public climb across 25 days netted only `+0.003` Private.

------------------------------------------------------------------------

## 3. Code-Level Autopsy of Track B: What Happened After `0.509`?

![Dual-Track Evolution and 0.509 Regime Break](images/fig2_dual_track_trajectories.png)

Grouping all **171 scored submissions** (`postmortem_metrics_summary.json`) exposes a striking phase transition:

| Submission Cohort | `n` | Public Mean (Max) | Private Mean (Max) | Mean Shift `Priv - Pub` | `Pearson r (Pub, Priv)` |
|:---|:--:|:--:|:--:|:--:|:--:|
| `Probe_R1_Early` | 10 | `0.1450` (`0.154`) | `0.1656` (`0.182`) | **`+0.0206`** | `0.5310` |
| `TrackA_Clean_R2v4` | 14 | `0.2206` (`0.264`) | `0.1953` (`0.244`) | **`-0.0254`** | **`0.9629`** |
| `TrackA_Unified` | 82 | `0.2670` (`0.324`) | `0.2355` (`0.277`) | `-0.0314` | **`0.9494`** |
| `TrackB_0.455_0.495` | 21 | `0.4647` (`0.495`) | `0.3476` (`0.367`) | `-0.1170` | **`0.9610`** |
| **`TrackB_0.509_0.514`** | 18 | `0.5068` (`0.513`) | `0.3619` (`0.370`) | `-0.1449` | **`0.0715`** |
| **`TrackB_0.524_omer`** | 5 | `0.5230` (`0.524`) | `0.3640` (`0.364`) | `-0.1590` | `N/A` (zero variance) |
| **`TrackB_0.531_0.532`** | 8 | `0.5311` (`0.532`) | `0.3690` (`0.370`) | **`-0.1621`** | **`0.1420`** |

Between Nov 20 (`B9`, Public `0.495`, Private **`0.367`**, regime `r = 0.961`) and the best-Public `0.532` versions (`B39/B40/B41/B42/B44`, Private **`0.370`**), **25 days of `+0.037` Public optimization produced just `+0.003` on Private**, with `r` collapsing from `0.961` to `0.072–0.142`. Final selected `B45` also reached Private `0.370` from Public `0.530`.

![Track B Controlled Progression](images/fig3_trackb_waterfall.png)

Auditing the decoded `cosmorin_0532` notebook and our `B45` Commit runtime logs pinpoints **five explicit Public-overfitting mechanisms**:

1.  **`NPF` (`Cell 24`) --- Fitting Pathway Log-Odds Directly on 204 `enveda-np-examples`**:  
    Commit logs print:  
    `[NPF] calibrated pathway_weights on 204 labeled np_examples: {'Terpenoids': -0.612, 'Polyketides': -0.444, 'Alkaloids': +0.666, 'Shikimates and Phenylpropanoids': +0.441, 'Carbohydrates': +0.832, ...}`  
    This hard-codes a severe biosynthetic skew (`+0.67/+0.83` boost for Alkaloids/Carbohydrates, `-0.61/-0.44` penalty on Terpenoids/Polyketides) calibrated on the tiny Public example subset. Any shift in natural-product taxonomic composition on Private systematically misranks entire chemical classes.
2.  **`NPX` (`Cell 23`) + `E180X 1.1` (`Cell 25`) --- Source-Origin Classifiers**:  
    `NPX` trains a LightGBM discriminator on `enveda-np-examples` achieving **`holdout AUC = 0.9999`** (with `_NPX_RANK1 = True` permitting Rank-1 overrides!), while `E180X 1.1` demotes `enveda-180` (`182,941` keys) and commercial libraries (`pluskal_ms2`, `drug_plus`). An AUC of `0.9999` learns *database provenance*, not mass-spectral physics. **Direct proof**: adding `E180X + VT0 + NPX + APRIOR` from `B9 (0.495)` to `B15 (0.509)` gained `+0.014` on Public yet **dropped `-0.010` on Private (`0.367 → 0.357`)**.
3.  **`UNIQ 1.1` (`Cell 22`) --- Split-Size-Dependent Global Uniqueness**:  
    Resolves cross-query Rank-1 collisions across the test batch. Collision density scales with `N_test` and duplicate acquisition rates; thresholds tuned on the 400-molecule Public preview behave differently on the full hidden test split.
4.  **`STRAT` (`Cells 38–39`) inside `VT0 (47.7M)` --- Hard-Tuned to *"ishankarnick's board probes"***:  
    Code comments explicitly calibrate `_weak_group` and `strat = 'notrestpos'` against ~130 community board probes, assuming `weak / restpos` targets belong at Rank 1 while restricting open-set virtual insertions to tight precursor tolerances (`[-3.0, +4.6] ppm`).
5.  **`APRIOR` (`Cell 21`) --- Positional Anchoring (`-1.5 * ln(rank) + 0.5 * loglik`)**:  
    Turns upstream rank indices into steep logarithmic priors, causing genuine downstream spectral models (`5-GNN`) to drop Public scores whenever they perturb Rank 2 (`B16: 0.509 → 0.502`; `B25a: 0.513 → 0.509`).

### The Irony Confirmed by Private Scores: True Spectral Models *Did* Gain on Private

Look at the two runs whose **MS2 structural modeling** clashed with Public priors vs strengthened rank-level consensus:

- **`B24 → B25a (+5-GNN in ICE+GL)`**: Rejected mid-competition because Public fell `0.513 → 0.509 (-0.004)`. On Private, **`B25a` actually jumped `+0.006` (`0.362 → 0.368`)**!
- **`B38 (c2a 0.531) → B39 (+Iter17 12-arch Z-RRF, 0.532)`**: Public crept up `+0.001`, while **Private jumped `+0.006` (`0.364 → 0.370`)**. Rank-level Z-RRF across diverse model families transferred robustly without disturbing Rank 1.

------------------------------------------------------------------------

## 4. Track A Autonomous Pipeline: Why `r = 0.963` Still Capped at `0.277`

![Track A Diagnostics: Pool Coverage vs Online Generalization](images/fig4_tracka_offline_vs_online.png)

In parallel with Track B, we engineered an end-to-end independent pipeline (`96` submissions) combining an **in-house C++ fragment/subformula verification algorithm** (filtering **`94.7%`** of false noise peaks across 2.54M spectra in `59.73s`, boosting `PMD_FPNet` by `+46%`), **`Spec2FP-IH`**, **`5-GNN V5/V4`**, **`Graph2Spec-IH`**, **`Route-3` hard-negative fine-tuning**, and **`MetFrag-UF`**.

Offline full-pool benchmarking on `harness_c22` (`n=396`) pins down both its strength and its ceiling:

| Method (`harness_c22`, Full-Pool) | Class 2 Top-25 | Class 2 MRR | Class 3 Top-25 | Class 3 MRR |
|:---|:--:|:--:|:--:|:--:|
| `MetFrag-UF` | `64.4%` | `0.182` | `28.2%` | `0.103` |
| `Graph2Spec-IH` | `78.8%` | `0.293` | `34.1%` | `0.153` |
| `GNN V5 (S1 / S2)` | `80.8% / 79.8%` | `0.298 / 0.264` | `34.1% / 31.8%` | `0.156 / 0.146` |
| `Spec2FP-IH` | `81.7%` | `0.294` | `34.1%` | `0.164` |
| `3-Pillar RRF10` | **`83.7%`** | `0.344` | **`35.3%`** | **`0.177`** |
| `3P + 0.50 R2-S2` | `81.6%` | **`0.393`** | `31.2%` | `0.172` |

Two takeaways stand out:

1.  **Within-pool ranking was competitive (`0.393` Class 2 MRR, `83.7%` Class 2 coverage)**, and **Clean `v4 Stage B + Stage 3 (22d)` yielded just `-0.011` Pub→Priv shift (`0.255 → 0.244`)**, proving near-zero overfitting.
2.  **Class 3 candidate recall hit a hard `~34%` wall**, capping standalone Private performance (`0.277` at `A68/A70`) without an exhaustive `VT0`-scale 1-step biosynthetic universe or large multi-model forward-spectra libraries (`ICEBERG + GLACIER`). Meanwhile, pushing `A70 → A84 (0.324 Pub)` via PubChemLite/LOTUS priors only reproduced the Track B trap in miniature---Private dropped from `0.277` back down to `0.266` (`-0.058` gap).

------------------------------------------------------------------------

## 5. Final-Day Engineering Discipline (`B43 v2`, `B44`, `B45`, & `TIMING-0532`)

In the final stretch, we enforced strict hidden-test reliability:

- **Full-Run Timing Audit (`TIMING_VALIDATION_20261212`)**: Verified full 400-molecule Commit execution (no fast-skip shortcuts) completed in **`4.47h`** on a single T4 GPU (`~3.0h` safety headroom under Kaggle's runtime cap).
- **Controlled Final-Stretch Submissions**:
  - `B39` (`59694192`, stable baseline): `0.532 Pub → 0.370 Priv`
  - `B43 v2` (`59838357`, post-hoc `4m_50_50` Track A add-on): `0.528 → 0.369` (post-hoc blending slightly trailed native Z-RRF)
  - `B44` (`59846222`, unanimous 4-family Rank-1 swap): `0.532 → 0.369` (strong offline `scaf_mc +0.0046` / `np +0.0323`, slight `-0.001` Private cost from touching Rank 1)
  - `B45` (`59859687`, **final selected submission**; Cell 41 native 18-architecture Z-RRF, `KEEP1=True` uniting `8 neon + 4 jn + 2 ICE/GL + 4 TrackA`): `0.530 → 0.370` --- matched our Private best with clean integration of all 4 Track A architectures and finished at Private `#1,562`.

Kaggle's final leaderboard confirms `B45` as the selected submission (`LastSubmissionDate = 2026-12-14 09:45:04 UTC`, Private `0.370`). Since `B39/B40/B41/B42` also scored `0.370` Private, the final selection did not change the rank; it did validate the engineering completeness of integrating Track A into the native `KEEP1` Z-RRF stack. The medal gap was not decided by the last 2% of RRF weights, but by upstream candidate recall, polarity/adduct coverage, and distribution-shifting priors.

------------------------------------------------------------------------

## 6. Broader Significance for the Mass Spectrometry & Computational Metabolomics Community

Beyond leaderboard standings, Enveda CASMI 2026---with `7,425` teams, `2.54M` training spectra, and a stark Public-to-Private divergence---offers five critical takeaways for **mass spectrometry informatics, natural-product discovery, and computational metabolomics**:

### 6.1 Static Benchmark Illusions & Provenance Overfitting in Metabolomics

Across computational MS/MS benchmarks (from classic CASMI editions to GNPS and MassSpecGym leaderboards), evaluating annotation algorithms on single-split public previews of `125–400` molecules invites unintended leakage of curation artifacts. Adding biosynthetic pathway log-odds (`NPF`), sample-source classifiers (`NPX`, `holdout AUC = 0.9999`), or library exclusion rules (`E180X`) inflated Public scores toward `0.53–0.60`, yet collapsed by `-0.16 to -0.21` MRR (`r = 0.072`) on the hidden Private split.

- **Takeaway for Benchmark Designers**: Community evaluations must enforce **scaffold-disjoint, taxonomic-family-disjoint, and cross-instrument / cross-laboratory held-out splits** paired with prior-free control baselines (`Track A Clean v4`, `r = 0.963`). Otherwise, leaderboard gains reward library provenance detection rather than transferable fragmentation physics.

### 6.2 In-House Formula/Subformula Denoising & Cross-Polarity Calibration as Foundational Hygiene

Our controlled Track A ablation revealed that raw untargeted training spectra contained up to **`94.7%` unexplainable noise peaks** (background ions, matrix contamination, co-eluting chimeras, electronic artifacts). Training a 23.5M-parameter deep model (`PMD_FPNet`) on raw spectra degraded Public score to `0.104`; filtering spectra through our **in-house C++ subformula verification algorithm** (`59.73s` across `2.54M` spectra) raised performance by **`+46%` (`0.104 → 0.152`)**.

- **Takeaway for MS Tooling**: Unlike unstructured text or vision tokens, high-resolution MS/MS obeys strict **exact mass conservation and valence/RDB rules**. Pre-filtering spectra via physics-based subformula verification (our in-house denoising algorithm), cross-polarity neutral-mass alignment (`Dual-Mode Sync`), and unified multi-collision-energy (`All-CE`) merging should precede heavy neural training---not merely sit as optional heuristics.

### 6.3 Closed-Set Reranking Is Saturating; Open-Set "Chemical Dark Matter" (Class 3) Is the True Frontier

Our decomposition pins down where current computational MS/MS succeeds and where it breaks:

- **Known reference compounds (Class 1)** transferred seamlessly across splits (`P1 +In-House Algo` *increased* `+0.040` on Private, `0.142 → 0.182`).
- **Known natural-product / chemical pools (Class 2)** already achieved **`81.6%–83.7%` Top-25 pool coverage** and **`0.393` MRR** on `harness_c22`.
- **Unmapped "chemical dark matter" (Class 3)** remained trapped at a **`31%–35%` Top-25 ceiling** without open-set candidate generation.
- **Takeaway for Discovery Workflows**: Real-world biological, plant, microbial, and exposome annotation rarely fails because a ranker ranks the true isomer #3 instead of #1---it fails because **enzyme-modified derivatives are absent from reference structure databases**. Scaling reaction-aware biochemical expansion (like `VT0`'s `47.7M` 1-step derivative index or `PATHR`/`Reactomics` SMARTS transformations) alongside de novo structure generation and multi-paradigm spectral matching (`ICEBERG / GLACIER / MetFrag / N-1c`) *without* benchmark-skew hacks is the decisive path forward.

### 6.4 Treating Negative Mode (`[M-H]-`) and Non-Canonical Adducts as First-Class Citizens

Both Act 4 (`jnliang e160` negative-mode cross-physical scorers) and Act 5 (`sanpier` Neural Rank-1 Swap targeted at `ICE/GL`-blind spectra) underscored how historically `[M+H]+`-centric MS/MS tooling leaves major blind spots on negative polarity and alternative adducts (`GLACIER` initially scored only `[M+H]+`). Equal modeling fidelity across ion polarities, adduct series, and **multi-formula hypothesis retention** (rather than forcing all 25 slots into one brittle formula) aligns directly with actionable wet-lab structural elucidation.

### 6.5 Lessons for Academic Computational Metabolomics & Why Academia Looked "Quiet" on the LB

Comparing classic academic CASMI editions (2012--2022, anchored to Metabolomics Society workshops and *Metabolites* special issues) against the 2026 Kaggle Code Competition format (`7,425` teams, `$50k` prize, offline `T4 / 9h / 1MB` sandbox constraints) explains why academic groups looked sparse at the top---and what academia should take away:

- **Academic Foundations Power Every Stack Behind the Scenes**: Early post-competition writeups already prove it---from `#34 Oikantik Basu` (`0.421` counted vs `0.438` unselected Private!) pairing a contrastive `32-state` decoder with `0.5 mDa` fine-grained mass-bucket sampling, to `#58 pjmathematician` (`0.575 Pub → 0.412 Priv`) gaining **`+0.031`** from a specialized `N-acyl amino-acid / amine conjugate` Class-3 generator. Underneath, virtually every strong team builds on academic pillars (`SIRIUS/CSI:FingerID`, `ICEBERG`, `DreaMS`, `MetFrag`, `COCONUT/LOTUS`, `GNPS/MassBank`). Academic labs simply face different incentives: clean single-idea papers vs 3 months of `5-sub/day` 18-model Z-RRF engineering under `1MB` notebook limits.
- **Public Overfitting Masked Clean Academic Approaches Until Private Reveal**: Principled researchers naturally avoid provenance classifiers (`NPX AUC=0.9999`) and class-skew priors (`NPF`), causing clean pipelines to look uncompetitive on Public LB (`#34` selected his `0.561` Public fork over his `0.542/0.544` runs---missing an unselected `0.438` Gold-threshold score!).
- **Three Actionable Takeaways for Academia**: (1) Shift attention from incremental closed-set ranker tweaks toward **open-set reaction-aware candidate generation (`+0.031` from conjugates)** and **physics-guided spectral denoising (`+46%` from removing 94.7% peaks)**; (2) Adopt **truly hidden server-side blind splits** in academic benchmarks (*MassSpecGym*, future CASMI) to end chronic public-split hill-climbing; and (3) Leverage LLM coding agents to validate full multi-paradigm ensembles cleanly and feed validated open-set mechanisms back into community platforms (`SIRIUS`, `MZmine`, `GNPS`).

------------------------------------------------------------------------

## 7. Five Hard-Won Principles for Future Scientific ML Competitions

1.  **Enforce Cross-Split Correlation Guards Early**: When +0.03 Public climbs show near-zero correlation (`r < 0.2`) against clean multi-scaffold/cross-instrument benchmarks, halt prior tuning immediately---you are fitting split quirks, not chemistry.
2.  **Audit Every `0.99+ AUC` Metadata Discriminator**: Pathway log-odds (`NPF`), database blacklists (`E180X`), and batch-size-sensitive uniqueness rules (`UNIQ`) exploit dataset curation artifacts that fail under Private evaluation shift.
3.  **Prefer Rank-Level Invariant Ensembling Over Steep Positional Priors**: Both `B25a (+0.006 Priv)` and `Iter17 (+0.006 Priv)` proved multi-architecture spectral consensus generalizes when freed from brittle `-1.5 * ln(rank)` positional cascades.
4.  **Solve Open-Set Recall Before Over-Optimizing Closed-Set Rerankers**: Cleaning `94.7%` instrument noise via our in-house physical denoising algorithm unlocked `+46%` deep model gains and `0.393` Class 2 MRR, yet `34%` Class 3 pool recall capped final MRR. The Gold zone (`0.432–0.509`) belongs to clean, broad unknown-molecule universe generation + bidirectional spectral matching.
5.  **Always Keep a Clean Prior-Free Shadow Baseline Alive**: `Track A Clean v4` (`r = 0.963`) acted as an uncorrupted attitude indicator throughout the final two weeks---identifying `A84` and `B15` overfitting long before Private LB became visible.
