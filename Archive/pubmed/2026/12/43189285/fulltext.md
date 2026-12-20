# The IRE1–CHOP–BAX axis macrophage fate reprogramming during tuberculosis: from patient transcriptome analysis to host-directed interventions


## Background
  Tuberculosis (TB) remains a leading infectious cause of death worldwide, and macrophage apoptosis and its coupling to inflammation are key host responses that determine the outcome of Mycobacterium tuberculosis (M. tuberculosis) infection. Endoplasmic reticulum (ER) stress and the unfolded protein response (UPR) may link infection stress to cell death; however, the clinical transcriptomic features of the IRE1–CHOP–BAX axis in TB patients and its druggability remain unclear.


## Methods
  This study integrated six layers of evidence: single-cell RNA sequencing (scRNA-seq) of 146,345 cells from healthy controls and patients with drug-sensitive (DS) or drug-resistant (DR) tuberculosis; bulk transcriptomes from two independent TB cohorts; causal discovery based on the PC algorithm; virtual perturbation of a ridge-regularised gene regulatory network; molecular docking; and mechanistic validation in Bacillus Calmette‑Guérin (BCG)-infected THP-1 macrophages at a multiplicity of infection of 10:1. Given the higher biosafety containment requirements for virulent M. tuberculosis, wet-lab experiments used the BCG strain, which requires a lower level of biosafety containment, as a surrogate for mycobacterial infection; this model supports the reproducibility of conserved host responses and is not equivalent to virulent M. tuberculosis infection.


## Results
  Apoptosis module scores were higher in the DR group than in healthy controls (Δ = + 0.031), whereas inflammation scores were only marginally higher in absolute terms (Δ = + 0.004), despite a very small p-value. The single ER stress score was slightly lower in DR; however, dual-arm separation revealed an exhausted adaptive arm and an activated apoptotic arm. Both bulk cohorts supported upregulation of DDIT3 (CHOP) and IL1B and downregulation of BCL2. Cell-level causal discovery recovered a DDIT3→BAX edge, but this edge was lost after within-donor centering. None of the six candidate edges was significant in models with donor as a random effect (DDIT3→BAX β = − 0.012, p = 0.77); donor-level pseudobulk nevertheless showed strong CHOP–BAX covariation (r = 0.962), and computational knockdown of DDIT3 decreased BAX and increased BCL2. Molecular docking showed that the inositol‑requiring enzyme 1 (IRE1) inhibitor 4μ8C bound the IRE1 kinase domain, with a binding energy of − 5.629 kcal/mol and a hydrogen bond involving Lys907. In the BCG surrogate model, p-IRE1, CHOP, and caspase-3 increased with infection time, whereas both 4μ8C and si-CHOP reduced apoptosis and proinflammatory cytokine levels.


## Conclusion
  Patient-derived transcriptomic data support an association between the IRE1–CHOP–BAX axis and the apoptotic and inflammatory states of macrophages in tuberculosis, and experiments in BCG-infected THP-1 macrophages—a surrogate model that is not equivalent to infection with virulent M. tuberculosis or studies involving primary human macrophages—show that both 4μ8C treatment and CHOP knockdown reduce apoptosis and proinflammatory cytokine production. The axis is therefore a candidate host-directed target rather than an established causal driver; validation in virulent M. tuberculosis, primary human macrophages, and clinical samples is required.


## Introduction
  Tuberculosis, caused by Mycobacterium tuberculosis (M. tuberculosis), remains one of the deadliest infectious diseases worldwide (1), and the World Health Organisation reports that the global burden continues to rise (2). Macrophages serve both as the primary niche of the pathogen and as the main effector cells for mycobacterial control; the pathogen survives by disrupting innate immune defences within these cells (3, 4). Among cell-intrinsic host responses, programmed cell death is a key determinant of infection outcome, because apoptotic clearance of infected macrophages restricts bacterial replication and dissemination (5, 6). Consistently, host cell death and its immunomodulatory effects are now regarded as central to the outcome of M. tuberculosis infection (7).

  Endoplasmic reticulum (ER) stress is a conserved response to the accumulation of unfolded proteins, and sustained stress couples the unfolded protein response (UPR) to apoptosis (8, 9). This “ER stress–apoptosis” link has been documented in settings ranging from osteoarthritis and hypertension to cellular senescence (9–11). In mycobacterial infection, ER stress has been shown to participate in apoptosis and autophagy of infected cells (12), and modulating ER stress signalling can alter the fate of M. tuberculosis-infected macrophages (13, 14).

  Within the UPR, the inositol-requiring enzyme 1 (IRE1) branch is an attractive candidate at the ER stress–apoptosis interface. IRE1α (encoded by ERN1) splices XBP1 to initiate adaptive signaling, but also participates in prodeath programs when stress is unresolved (8). The IRE1–CHOP axis has been implicated in apoptosis in tumor models (15, 16), and CHOP has been linked to inflammatory cytokine production in macrophages (17). However, in mycobacterial systems, pharmacological targeting of the UPR has focused largely on the PERK branch (18) or on transcriptional regulators such as ATF3 (19), whereas pathogen-driven apoptosis has largely been attributed to bacterial virulence factors (20). It remains unclear whether the IRE1–CHOP branch couples ER stress to the apoptotic effector BAX in M. tuberculosis-associated host responses and whether this axis can be targeted in the host. BCG is an attenuated bovine mycobacterial vaccine strain that shares several host-response features with M. tuberculosis, including responses involving phagocytosis, inflammation, ER stress, and cell death; previous studies using BCG infection have examined macrophage UPR, inflammation, and programmed cell death. Therefore, this study uses BCG as a surrogate model with lower biosafety requirements to test the conserved host signalling axis suggested by clinical data, without treating it as a complete substitute for virulent M. tuberculosis.

  This study tests the hypothesis that clinical tuberculosis transcriptomic data support an IRE1–CHOP–BAX axis that can be mechanistically investigated in the BCG surrogate model. We combine single-cell profiles from clinical TB subgroups, bulk transcriptome validation, causal discovery, virtual perturbation, molecular docking of the IRE1 inhibitor 4μ8C, and experiments in BCG-infected THP-1 macrophages to evaluate the clinical relevance, causal evidence, and druggability of this axis.


## Materials and methods

### Single-cell RNA-seq dataset and preprocessing
  We analyzed single-cell RNA sequencing (scRNA-seq) data from peripheral blood mononuclear cells (PBMCs) of 15 donors (24,574 genes and 146,345 cells), comprising five healthy controls (HC), five patients with drug-sensitive tuberculosis (DS), and five patients with drug-resistant tuberculosis (DR). Per-donor cell counts were: HC1–HC5, 10,643, 9,827, 11,024, 3,854, and 9,604; DR1–DR5, 11,872, 8,217, 9,687, 8,733, and 9,825; DS1–DS5, 13,231, 9,587, 11,243, 9,731, and 9,267. The data file is tb_15samples.h5ad. Donor-level grouping, recruitment site, number of cells passing quality control, and the applicable ethics approval for each participant are listed in Supplementary Table S1.

  The donors were recruited at two collaborating institutions, and none of the samples were obtained from a public database or a previously published dataset. Patients with pulmonary tuberculosis attending the Infectious Disease Hospital of Xinjiang Uygur Autonomous Region were consecutively screened for eligibility; tuberculosis was confirmed by standard microbiological methods (acid-fast bacilli smear, culture and/or molecular testing), and patients were classified as drug-sensitive or drug-resistant on the basis of drug susceptibility testing. Healthy controls were drawn from the health-examination population of Xinjiang Uygur Autonomous Region Children’s Hospital and were adults without evidence of active tuberculosis or other acute infectious or inflammatory disease. All blood samples were residual clinical specimens.

  Before sample collection, each participant received a plain-language explanation of the purpose of the study, procedures, potential risks and benefits, and their rights, and was given the opportunity to ask questions; participants were informed that participation was voluntary, that they could withdraw at any time without any effect on their clinical care, and that their samples and data would be de-identified and used only for the approved research purposes. All participants provided written informed consent using the ethics-committee-approved informed-consent form (version 1.0). The study was conducted under the ethics approvals covering this research program: the Ethics Committee of the Infectious Disease Hospital of Xinjiang Uygur Autonomous Region (Approval Ethics Review Approval No. (2025)026, dated 16 January 2025) and the Medical Ethics Committee of Xinjiang Uygur Autonomous Region Children’s Hospital (Approval No. KY2025022719, dated 26 May 2025).

  Preprocessing, quality control, normalisation, dimensionality reduction, clustering, and visualisation were performed using the Seurat pipeline (21). Apoptosis, inflammation, and ER stress module scores were computed using the Seurat AddModuleScore function. In addition to cell-level Wilcoxon rank-sum tests, we performed a donor-level pseudobulk sensitivity analysis, treating donors as independent units; multiple testing was adjusted using the Benjamini–Hochberg method. Myeloid cells (Monocyte, CD16 Monocyte and Macrophage) were reclustered with the same pipeline (vst selection of 3,000 variable features, 30 principal components, 15 dimensions for neighbour finding and Uniform Manifold Approximation and Projection (UMAP), and a resolution of 1), and the resulting 28 subclusters were visualised using UMAP and DotPlot. Gene detection rates were computed as the percentage of cells with nonzero expression in the RNA assay. Feature plots were displayed with min.cutoff = 0 and max.cutoff at the 99th percentile of detected expression (“q99”) so that expression outliers did not flatten the colour scale.


### Bulk transcriptome datasets
  We used two independent bulk transcriptome cohorts: GSE83456 (active pulmonary TB, PTB) and GSE34608 (TB). Differential expression was computed with the limma package (22). We focused on the core axis genes DDIT3 (CHOP), IL1B, BCL2, CASP3, and ERN1. A third cohort, GSE19491, was excluded from quantitative analysis because cross-platform probe matching produced implausible log2 fold changes (up to several hundred), indicating a technical mapping artefact.


### Causal discovery
  We randomly sampled 8,000 cells from the DR group and selected ten core genes (ERN1, DDIT3, HSPA5, ATF4, XBP1, BAX, BCL2, CASP3, IL1B, and TNF), and inferred a directed network using the Peter–Clark (PC) algorithm implemented in the pcalg package (23) at a significance level of α = 0.01. Key network edges included DDIT3→BAX, ERN1→XBP1, and HSPA5→ERN1; DDIT3→BAX was interpreted as a directional regulatory clue rather than as standalone proof of direct causality. To assess potential dropout effects and account for the nonindependence of cells from the same donor, the PC analysis was repeated after within-donor centering of each gene, and each candidate edge was additionally tested with a linear mixed-effects model (edge target ~ edge source + (1 | donor)) fitted to all DR cells.


### UPR dual-arm separation score
  To distinguish the prosurvival and proapoptotic arms of the UPR, we defined 18 adaptive genes (XBP1 targets, ER chaperones and ER-associated degradation components: HSPA5, HSP90B1, CALR, CANX, PDIA4, PDIA6, DNAJB9, DNAJC3, ERP27, ERP44, HYOU1, SIL1, EDEM1, HERPUD1, SEL1L, SYVN1, XBP1, ATF6) as the adaptive arm and 14 proapoptotic genes (DDIT3, PPP1R15A, TRIB3, ERO1A, TNFRSF10B, BBC3, PMAIP1, BCL2L11, BAX, CASP3, CASP8, CASP9, ATF4, EIF2AK3) as the apoptotic arm, computed the two arm scores separately using the Seurat AddModuleScore function, and defined the UPR imbalance index as the apoptotic-arm score minus the adaptive-arm score (a positive value indicating fate bias toward apoptosis). To avoid single-cell pseudoreplication, group comparisons were reported both at the cell level and using donor-level pseudobulk data (n = 5 per group).


### Donor-level correlation analysis
  Given the extensive dropout of core genes at the single-cell level (e.g., DDIT3 detected in only 1.9% of all cells and 3.3% of myeloid cells) and the nonindependence of cells from the same donor, we aggregated single-cell expression to donor-level pseudobulk, computed Pearson correlations among core genes, and validated key regulatory relationships with linear mixed-effects models (lmer, with donor as a random effect). This strategy mitigates the effects of dropout and accounts for pseudoreplication.


### Mediation analysis
  To test the indirect coupling from IRE1 to CHOP, we performed mediation analysis (using the Baron–Kenny framework) using donor-level pseudobulk, with XBP1, HSPA5, and ATF4 as candidate mediators. We estimated the indirect effect (a × b) and calculated 95% confidence intervals from 2,000 bootstrap resamples.


### Virtual perturbation
  We reconstructed a ridge-regularised gene regulatory network (Ridge GRN) from the GSE83456 active pulmonary TB expression matrix, using the ten core genes as input and performing three-step signal-propagation perturbation. We simulated knockdown of DDIT3 and ERN1 and recorded normalised expression changes in BAX, BCL2, and IL1B. This analysis assesses the computational consistency of directional regulation and is not equivalent to a real gene-knockout experiment.


### Pseudotime trajectory
  We reconstructed a pseudotime trajectory for 5,000 DR macrophages using Monocle3 (24) and examined the expression dynamics of core pathway genes along pseudotime. This trajectory reflects continuous changes in transcriptional state and is not interpreted as actual infection time or a developmental sequence.


### Molecular docking
  The IRE1 kinase domain structure was retrieved from the PDB: 4Z7G. The ligand 4μ8C was docked using AutoDock Vina (25), with the search grid centered on the ATP-binding pocket. The best-scoring conformation was selected based on its binding energy, and intermolecular contacts were analyzed.


### Cell culture and BCG infection
  The human monocytic cell line THP-1 was differentiated into macrophages and infected with Mycobacterium bovis BCG at a multiplicity of infection (MOI) of 10:1. BCG is an attenuated mycobacterial surrogate model used to assess mycobacterium-induced conserved host signalling under lower biosafety conditions; the results do not directly represent virulent M. tuberculosis infection. Samples were collected for time-course analysis at 0, 6, 12, 24, and 36 h postinfection.


### Inhibitor and siRNA treatment
  Pharmacological inhibition: cells were pretreated with 10 μM 4μ8C (an IRE1 inhibitor) (26) for 3 h before BCG infection. This intervention evaluates the pharmacological tractability of the IRE1 axis in the BCG surrogate infection model. Genetic knockdown: cells were transfected with small interfering RNA targeting DDIT3 (si-CHOP) or a non-targeting control before infection. Knockdown efficiency was verified in parallel in the same cultures, both by qRT-PCR (DDIT3 mRNA normalised to GAPDH and expressed as 2–ΔΔCt relative to si-NC) and by immunoblot with glyceraldehyde‑3‑phosphate dehydrogenase (GAPDH) as the loading control.


### Western blot
  Western blotting was used to detect protein levels of phosphorylated IRE1 (p-IRE1), CHOP, caspase-3, Bcl-2 and Bax, with the Bcl-2/Bax ratio serving as an indicator of the apoptotic balance. The experimental records indicate that wet-lab experiments were conducted using three biological replicates; uncropped membrane images are provided in the Supplementary material.


### Apoptosis detection and cytokine assays
  Apoptosis was quantified by Annexin V-FITC/PI flow cytometry on a BD Accuri C6 Plus flow cytometer; approximately 1 × 105 cells were analyzed per sample, and gating plots and raw FCS files are provided as Supplementary Material. Secreted interleukin-1β (IL-1β) and tumour necrosis factor-α (TNF-α) were measured by ELISA.


### Statistical analysis
  Group comparisons used the Wilcoxon rank-sum test or Student’s t-test depending on data distribution; p < 0.05 was considered significant. All analyses were performed in R 4.6.1 and Python, using the Seurat, Monocle3, limma, pcalg, lme4, and AutoDock Vina packages. For the in vitro experiments, comparisons among three or more groups used one-way ANOVA followed by Tukey’s post hoc test, and comparisons between two groups used Student’s t-test; data are shown as mean ± SD, and the number of independent experiments and the significance thresholds are given in each figure legend.


## Results

### Single-cell localisation of ER stress and apoptosis programs in tuberculosis clinical subgroups
  To localise ER stress and apoptosis programs at single-cell resolution, we profiled 146,345 cells from HC, DS, and DR groups across 15 donors (Figure 1). Apoptosis module scores were higher in DR than in HC (Δ = + 0.031, p < 2.2 × 10−16), with the largest increase in the DS group (Δ = + 0.165) (Figure 1A). Inflammation module scores differed only marginally in absolute terms (DR − HC Δ = + 0.004; DS − HC Δ = − 0.010); significance reflected the large cell count rather than a substantial shift, and we therefore do not interpret it as a biologically meaningful inflammatory difference. ER stress scores were slightly lower in DR (Δ = − 0.020) and more markedly lower in DS (Δ = − 0.100) (Figure 1A), a pattern examined below by separating the two UPR arms. Transcriptome-wide comparison of DR versus HC identified 6,370 differentially expressed genes (FDR < 0.05; 3,618 higher and 2,752 lower in DR) (Figure 1B); within the core axis, BAX showed the largest increase (log2FC = 0.80, FDR = 1.2 × 10−8) and DDIT3 a smaller but consistent increase (log2FC = 0.08, FDR = 2.3 × 10−4), while XBP1 decreased (log2FC = − 0.24, FDR = 9.5 × 10−3). Core axis genes were detectable in a variable fraction of cells, ranging from 1.9% (DDIT3) to 34.5% (XBP1) (Supplementary Figure S3B). To examine the myeloid compartment at higher resolution, we reclustered the myeloid compartment into 28 subclusters (Figure 1E); DDIT3 detection was confined to a minority of these subclusters (0%–9.7%, with the highest rate in subcluster 21). Overall, DDIT3 detection was higher in DS (4.22%) than in DR (0.94%) or HC (0.23%) (Figure 1F). These subgroup fractions were calculated using group-specific myeloid cell denominators and therefore differ from the rates of 3.3% across all myeloid cells and 1.9% across all cells reported in the Methods. Cell-level results were cross-checked against donor-level pseudobulk throughout.


### Bulk transcriptome validation across independent tuberculosis cohorts
  We next examined whether this axis is altered in bulk transcriptomes at the population level. GSE83456, GSE34608, and GSE19491 were all included in the initial data assessment; the first two cohorts were used for the primary quantitative validation. In both GSE83456 (PTB) and GSE34608 (TB), DDIT3 (CHOP) was upregulated (log2FC values of 0.45 and 1.16, respectively), accompanied by upregulation of IL1B (1.04 and 1.22) and CASP3 (0.13 and 1.40), whereas antiapoptotic BCL2 was downregulated (− 0.20 and − 0.53) (Figure 2A). ERN1 was mildly upregulated (0.10 and 0.36; p = 0.19 in GSE83456). BAX was discordant between the two cohorts (− 1.78 in GSE34608 versus + 0.15 in GSE83456), as were XBP1 (− 0.05 versus + 0.81) and HSPA5 (− 0.04 versus + 0.89); the CHOP–BAX relationship is therefore supported by donor-level single-cell data and the BCG surrogate model rather than by the bulk transcriptomes. Single-gene discrimination was at best moderate (AUC 0.54–0.78; DDIT3 highest at 0.778; Figure 2B), indicating that individual axis genes are not stand-alone diagnostic classifiers. GSE19491 was excluded from quantification owing to implausible cross-platform fold changes.


### Cell-level causal discovery and virtual perturbation suggest a CHOP–BAX link
  To move beyond correlation, we inferred the causal structure among core genes in DR cells using the PC algorithm (α = 0.01). At the cell level (where cells are treated as independent), the network contained an apparent DDIT3→BAX edge, accompanied by ERN1→XBP1 and HSPA5→ERN1 edges (Figure 3A). Because cells from the same donor are not independent and core genes are strongly affected by dropout, we repeated the analysis after within-donor centering. The donor-centred network no longer recovered the DDIT3→BAX edge (Figure 3B), and none of the six candidate edges was significant in linear mixed-effects models with donor as a random effect (all p > 0.36; DDIT3→BAX β = − 0.012; 95% CI, − 0.093 to 0.069, p = 0.77; Figure 3C). A computational perturbation of the Ridge GRN nevertheless reproduced the direction expected for a CHOP–BAX relationship: simulated knockdown of DDIT3 decreased BAX (− 0.064) and IL1B (− 0.110) while increasing BCL2 (+ 0.057), whereas knockdown of ERN1 produced only a weak effect (Figure 3D). These analyses do not establish a direct causal edge; they define DDIT3→BAX as a directional regulatory hypothesis that is consistent with donor-level CHOP–BAX covariation (Section 3.5) and requires experimental confirmation.


### UPR dual-arm separation reveals adaptive-arm exhaustion and apoptotic-arm activation
  To investigate the paradoxical decrease in the single ER stress score in the DR group (Figure 1A), we separated the UPR into adaptive and apoptotic arms for individual assessment. The adaptive-arm score was significantly lower in DR than in HC (− 0.093 vs. − 0.016, donor-level p = 5 × 10−4), the apoptotic-arm score was significantly higher in DR (0.031 vs. − 0.023, p = 2 × 10−4), and the integrated imbalance index was significantly biased toward apoptosis in DR (0.123 vs. − 0.004, p = 3 × 10−4) (Supplementary Figure S6). This decomposition explains the paradoxical decrease in the single score: prosurvival and prodeath arms moved in opposite directions and offset one another, masking the underlying UPR fate imbalance in drug-resistant TB.


### Donor-level correlation validates CHOP–BAX covariation
  At donor-level pseudobulk (with dropout and pseudoreplication removed), DDIT3 and BAX were strongly positively correlated (r = 0.962, p = 1.04 × 10−8), DDIT3 and XBP1 were strongly negatively correlated (r = − 0.859), and DDIT3 was also negatively correlated with BCL2 (r = − 0.662) (Supplementary Figure S7). In contrast, the single-cell DDIT3–BAX correlation was weak (Spearman ρ = 0.008), indicating that the DDIT3→BAX edge identified by the earlier single-cell PC causal network was substantially influenced by dropout and pseudoreplication, whereas CHOP–BAX covariation was robust at the donor level.


### Mediation analysis reveals IRE1 indirectly suppresses CHOP through XBP1
  Mediation analysis showed that the direct effect of IRE1 on CHOP was close to zero (c′ = 0.044), whereas the total effect was negative (c = − 0.220), with the indirect effect mediated by XBP1 estimated at − 0.263 (bootstrap 95% CI, − 0.704 to 0.087, Sobel p = 0.105). This suggests that IRE1 mainly suppresses the CHOP death arm indirectly by activating the XBP1 adaptive arm, rather than directly activating CHOP (Supplementary Figure S8).


### Pseudotime trajectory reveals coordinated dynamics of the IRE1–CHOP–BAX program
  Monocle3 trajectory analysis of 5,000 DR macrophages revealed an inferred developmental trajectory along which pathway-gene expression changed dynamically (Figure 4). Axis-gene expression varied across distinct pseudotime branches, consistent with progressive activation of the IRE1–CHOP–BAX program during macrophage maturation or activation (Figure 4B).


### 4μ8C docks to the IRE1 kinase domain
  To evaluate the druggability of the upstream node, we docked the IRE1 inhibitor 4μ8C to the IRE1 kinase domain (PDB: 4Z7G). 4μ8C adopted a conformation within the ATP-binding pocket with a predicted binding energy of − 5.629 kcal/mol (Figure 5A). The ligand formed a hydrogen bond between its lactone carbonyl oxygen and the NZ of Lys907 (3.28 Å), an additional weak contact with Asp885 (3.41 Å), and hydrophobic stacking with LEU882, ILE878, and ALA903 (Figure 5A). These contacts are consistent with the known selectivity of 4μ8C for IRE1.


### BCG infection induces time-dependent activation of the IRE1–CHOP–BAX axis
  In THP-1 macrophages infected with BCG (MOI 10:1) as a surrogate, p-IRE1 peaked at 12 h, CHOP and caspase-3 peaked at 24 h, and the Bcl-2/Bax ratio reached a minimum at 24–36 h (Figure 6). This temporal order supports IRE1 activation preceding CHOP induction and downstream apoptotic execution, although consistency in virulent M. tuberculosis remains to be validated.


### Pharmacological and genetic inhibition of the axis both suppress apoptosis
  Pretreatment with 10 μM 4μ8C reduced p-IRE1, CHOP, and caspase-3, and correspondingly reduced the apoptosis rate and the secretion of IL-1β and TNF-α (Figure 7). Likewise, siRNA-mediated DDIT3 knockdown (si-CHOP) reduced caspase-3, reduced apoptosis, and lowered IL-1β and TNF-α (Figure 8). Both interventions therefore converged on the same functional outcome: attenuation of BCG surrogate infection-induced macrophage apoptosis. Knockdown was documented rather than assumed: DDIT3 mRNA fell to 21.4%, 10.9%, and 26.5% of the si-NC value for the three si-DDIT3 sequences (73%–89% knockdown; n = 3; one-way ANOVA with Tukey’s post hoc test, p < 0.0001 for each sequence), and CHOP densitometry gave 0.90, 0.75, and 0.86 of the NC signal (10%–25% reduction; p < 0.001 for sequence 2 and p < 0.05 for sequence 3, one-way ANOVA with Tukey’s post hoc test) (Figure 8A).


## Discussion
  This study identified clinical signals consistent with the IRE1–CHOP–BAX axis in patient-derived tuberculosis transcriptomes and obtained mechanistic support for its role in macrophage apoptosis in the BCG surrogate infection model. The core finding is a reproducible CHOP–BAX relationship: DDIT3 and BAX were strongly positively correlated at the donor level (r = 0.962), the PC algorithm recovered a DDIT3→BAX edge at the cell level, computational knockdown of DDIT3 decreased BAX while increasing BCL2, and both pharmacological (4μ8C) and genetic (si-CHOP) inhibition suppressed apoptosis in infected macrophages. We emphasise that the cell-level PC edge alone does not establish directionality: after within-donor centering, the edge was no longer recovered, and none of the candidate edges was significant in donor-random-effects models. The causal framing has therefore been deliberately restricted to a directional regulatory hypothesis. The convergence of single-cell, bulk, donor-level, perturbation, docking, and wet-lab evidence provides support for this axis that no single layer could provide alone.

  The positioning of IRE1 upstream of CHOP is consistent with prior work implicating the IRE1–CHOP branch in apoptosis in tumour cells (15, 16) and CHOP in inflammatory cytokine production in macrophages (17). Our data add the apoptotic effector BAX as a downstream target—a point that has been missing in mycobacterial infection, where UPR pharmacology has focused on the PERK branch (18) or on transcriptional regulators such as ATF3 (19). The BAX connection also distinguishes this axis from pathogen-encoded apoptosis drivers (20), placing the decision point in the host UPR rather than in bacterial effectors.

  Two observations warrant cautious interpretation. First, the ER stress transcriptional score differed statistically between DR and HC but was slightly lower, rather than higher, in DR. The UPR dual-arm separation score provides an explanation: the adaptive arm (chaperones and ER-associated degradation components) is exhausted in DR, while the apoptotic arm (CHOP and proapoptotic effectors) is activated; the single score exhibits a net decrease because the two arms move in opposite directions and cancel, whereas the UPR imbalance index (apoptotic arm minus adaptive arm) clearly shows a fate bias toward apoptosis in DR. Second, the relay from IRE1 to CHOP is indirect: mediation analysis shows that XBP1 almost completely mediates the effect of IRE1 on CHOP, in an inhibitory direction (IRE1 activates the XBP1 adaptive arm, which suppresses the CHOP death arm), rather than the linear cascade previously assumed. These boundaries do not weaken the CHOP→BAX effector connection, which is the most robust and reproducible element of the axis—DDIT3 and BAX were strongly positively correlated at the donor level (r = 0.962).

  The docking results show that 4μ8C binds the IRE1 kinase domain and forms a hydrogen bond with Lys907, a contact consistent with its mechanism of action (26). The influence of infected-macrophage death mode on bacterial clearance, inflammation, and tissue damage (5–7) underscores the potential of the axis identified here, suggesting a host-directed strategy: modulating IRE1–CHOP–BAX activity could reshape the inflammatory and cell-death responses of tuberculosis patients beyond antimicrobial therapy. The 4μ8C results only demonstrate pharmacological tractability of this node in the BCG surrogate model and do not equate to proven clinical efficacy.

  Several limitations should be noted. The clinical data suggest that the axis correlates with tuberculosis status but do not by themselves prove that it is directly driven by M. tuberculosis; the model experiments supplement mechanistic and interventional evidence. The single-cell dataset derives from clinical subgroups, in which confounding by treatment status and disease course cannot be fully excluded. The causal and perturbation analyses are computational inferences that require direct experimental confirmation of the DDIT3→BAX regulatory relationship, such as CHOP chromatin occupancy or reporter-gene assays. The wet-lab experiments were performed in a single THP-1 cell line and with BCG (rather than virulent M. tuberculosis), so extension to primary human macrophages and M. tuberculosis infection remains to be established. Finally, the reversal of the ER stress score direction and the indirect coupling from IRE1 to CHOP indicate that the upstream half of the axis is more complex than the downstream CHOP→BAX effector connection.

  Patient-derived single-cell and bulk transcriptome data support an association of the IRE1–CHOP–BAX axis with tuberculosis-associated macrophage apoptosis and inflammatory status; UPR dual-arm separation analysis further shows that in drug-resistant TB the adaptive arm is exhausted while the apoptotic arm is activated and the fate is biased toward apoptosis, with CHOP–BAX covariation robustly established at the donor level (r = 0.962). In BCG surrogate-infected THP-1 macrophages, both 4μ8C and si-CHOP reduced apoptosis and inflammatory cytokine production. These results suggest that CHOP→BAX may be a candidate node for host-directed therapy, with particular potential to modulate infection-associated cell death and inflammation; moreover, the imbalance between the IRE1–XBP1 adaptive arm and the CHOP–BAX death arm—rather than a single linear cascade—constitutes the core feature of this regulation. As BCG is not virulent M. tuberculosis, the relevant mechanisms and therapeutic effects still require validation in virulent M. tuberculosis, primary cells, and clinical samples.


## Data availability statement
  The single-cell RNA-seq data analyzed in this study are stored in the tb_15samples.h5ad file (comprising 15 donors, 24,574 genes and 146,345 cells) and are available from the corresponding author upon reasonable request. The bulk transcriptome datasets GSE83456 and GSE34608 are publicly available from the NCBI Gene Expression Omnibus. The IRE1 kinase domain structure is available from the Protein Data Bank under accession 4Z7G. The analysis code is available upon reasonable request. Uncropped Western blot membrane images, flow-cytometry gating plots and raw FCS files are provided as Supplementary Material.


## Ethics statement
  The present work uses only the commercially available THP‑1 cell line and bioinformatic analysis. No human participants, human tissue samples, or animal experiments were performed in this study. Therefore, no human or animal ethics approval is required.


## Author contributions
  YG: Methodology, Conceptualization, Validation, Writing – original draft, Data curation, Investigation. XZ: Methodology, Writing – original draft, Investigation, Data curation, Conceptualization. QL: Writing – original draft, Conceptualization, Methodology, Investigation, Data curation, Writing – review & editing. JW: Data curation, Writing – original draft, Investigation, Conceptualization. YX: Investigation, Data curation, Conceptualization, Writing – original draft, Formal analysis. TL: Resources, Writing – original draft, Project administration, Data curation, Supervision, Methodology. ZZ: Conceptualization, Data curation, Methodology, Writing – original draft, Project administration.


## Conflict of interest
  The author(s) declared that this work was conducted in the absence of any commercial or financial relationships that could be construed as a potential conflict of interest.


## Generative AI statement
  The author(s) declared that generative AI was used in the creation of this manuscript. Generative AI was used solely for language editing to improve the clarity and readability of the manuscript. It was not used to design the study, generate, collect or analyze data, produce figures, or draft scientific content. All AI-assisted edits were reviewed and verified by all authors.

  Any alternative text (alt text) provided alongside figures in this article has been generated by Frontiers with the support of artificial intelligence and reasonable efforts have been made to ensure accuracy, including review by the authors wherever possible. If you identify any issues, please contact us.


## Publisher’s note
  All claims expressed in this article are solely those of the authors and do not necessarily represent those of their affiliated organizations, or those of the publisher, the editors and the reviewers. Any product that may be evaluated in this article, or claim that may be made by its manufacturer, is not guaranteed or endorsed by the publisher.


## Supplementary material
  The Supplementary Material for this article can be found online at: https://www.frontiersin.org/articles/10.3389/fimmu.2026.1983133/full#supplementary-material


## Acknowledgments
  We thank the participants and clinical staff who contributed samples to the transcriptomic datasets analyzed in this study, and the core facilities and technical staff who assisted with sequencing, imaging, and data processing.