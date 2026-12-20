# 6PPD-quinone exposure impairs erectile function through dysregulation of the HIF-1α/eNOS/NO axis: multi-omics and in vivo evidence


## Background
  6PPD-quinone (6PPD-Q), a transformation product of the tire antioxidant 6PPD, has emerged as an environmental contaminant with potential reproductive toxicity. However, its role in erectile dysfunction (ED) and the underlying mechanisms remain unclear.


## Methods
  This study integrated network toxicology, transcriptomics, single-cell RNA sequencing, machine learning, Mendelian randomization, molecular docking, molecular dynamics simulation, and animal experiments to investigate the potential mechanisms linking 6PPD-Q exposure to ED.


## Results
  A total of 134 genes were identified at the intersection of the 6PPD-Q- and ED-related gene sets. Integration of bulk and single-cell transcriptomic data, followed by LASSO and SVM-RFE analyses, prioritized ACO1, HIF1A, PDK4, and PTPN11. Among these genes, only HIF1A showed a significant association with ED risk in the Mendelian randomization analysis. Molecular docking and a 100-ns molecular dynamics simulation supported the structural plausibility of an interaction between 6PPD-Q and HIF-1α. In rats, 6PPD-Q exposure reduced the ICPmax/MAP ratio and cavernosal NO levels without affecting testosterone. These changes were accompanied by increased HIF-1α and decreased p-eNOS, eNOS, and p-eNOS/eNOS levels in the corpus cavernosum. PX-478 partially restored eNOS/NO signaling and erectile function.


## Conclusion
  These findings suggest that 6PPD-Q may contribute to ED by activating HIF1A-related stress responses and impairing eNOS/NO-mediated endothelial relaxation.


## Introduction
  Environmental pollution has become a major determinant of human disease burden, and traffic-derived contaminants represent an increasingly important component of urban exposure (1). Tire abrasion releases complex mixtures of chemicals as well as particulate material into the surrounding environment (2). Among these chemicals, 6PPD-quinone (6PPD-Q) is formed by atmospheric oxidation of the tire antioxidant 6PPD and has attracted concern because of its high toxicity in sensitive species (3). Its occurrence has been documented in air, dust, soil, road runoff, sediment, surface water, and edible plants, creating several potential routes of human contact (4). Detection in human urine and cerebrospinal fluid further indicates that environmental exposure can translate into internal exposure (5).

  The reproductive system appears to be one of the potential targets of 6PPD-Q. In ovarian granulosa cells, the compound has been reported to suppress PI3K/AKT/FOXO1 signaling and promote apoptosis (6). Chronic exposure in male mice disrupted endocrine balance, impaired sperm quality, increased germ-cell death, and altered sphingolipid signaling (7). An independent multi-omics study of non-obstructive azoospermia also implicated oxidative injury, abnormal cell-cycle regulation, apoptosis, and loss of germ-cell homeostasis in 6PPD-Q-associated testicular damage (8). These observations raise concern about broader effects on male reproductive health, but penile erectile function has received little direct investigation.

  ED is characterized by a persistent inability to achieve or sustain an erection adequate for sexual activity (9). Growing evidence indicates that environmental pollution may adversely affect male sexual and reproductive health through multiple mechanisms, including oxidative stress, endocrine disruption, vascular endothelial injury, and impaired nitric oxide signaling (10). These effects may not only compromise spermatogenesis and sperm quality but also disturb the vascular, neural, and endocrine processes required for normal erectile function. Environmental and occupational exposures have therefore received increasing attention as potentially modifiable contributors to male sexual dysfunction. Occupational bisphenol A exposure has shown an exposure-response relationship with impaired sexual function (11), while lead, arsenic, mixed heavy metals, and organophosphate metabolites have also been associated with ED (12, 13).Nevertheless, whether 6PPD-Q, an emerging transformation product of tire antioxidants, directly impairs erectile function remains unclear.

  We therefore investigated whether 6PPD-Q exposure impairs erectile function and sought to identify a biologically coherent mechanism (Figure 1). Candidate molecular links were first derived from toxicological target resources and evaluated against ED transcriptomic datasets. Single-cell data were then used to place the resulting signals within the cellular architecture of the corpus cavernosum, while genetic and structural analyses were used to prioritize and characterize the leading candidate. Finally, erectile hemodynamics and HIF-1α/eNOS-related changes were examined in rats, and the effects of PX-478 intervention were further evaluated.


## Methods

### Collection of 6PPD-Q–ED-related genes
  The three-dimensional records for 6PPD-Q were retrieved from PubChem (14). Potential 6PPD-Q targets were obtained from SwissTargetPrediction (Homo sapiens; probability > 0), SEA (statistically significant predictions), TargetNet (probability > 0.6), and CTD (curated chemical–gene interactions), followed by merging and deduplication. After gene-name standardization and removal of duplicates, these entries constituted the 6PPD-Q target set. ED-associated genes were obtained from GeneCards with the query term “erectile dysfunction”; the upper half of genes ranked by relevance score was retained (15). Genes present in both collections were designated 6PPD-Q-ED-related genes. Database addresses and access details are provided in Supplementary Table 1.


### Construction of the PPI network and enrichment analysis
  The shared gene set was submitted to STRING to retrieve human protein-protein associations (16). Interactions with a confidence score of at least 0.4 were retained, and unconnected proteins were omitted (15). The resulting network was imported into Cytoscape, where node degree was calculated for visualization (17).Functional interpretation was performed with clusterProfiler, enrichplot, and org.Hs.eg.db by testing Gene Ontology (GO) terms and Kyoto Encyclopedia of Genes and Genomes (KEGG) pathways. Enrichment results with an adjusted P value below 0.05 were considered significant.


### Single-cell RNA sequencing data processing and cell annotation
  Five ED corpus cavernosum samples from GSE206528 (GSM6255910–GSM6255914) were analyzed using Seurat (18). Cells with 800–7,000 genes, <30,000 UMIs, and <10% mitochondrial transcripts were retained. The retained matrix underwent LogNormalize normalization, identification of highly variable features, scaling, and principal component analysis (19). Harmony was applied to reduce sample-related technical variation. A shared nearest-neighbor graph was generated from the corrected embedding, and unsupervised clusters were resolved at 0.5. Uniform manifold approximation and projection (UMAP) was used to display the cellular landscape.

  Cluster identities were assigned manually from established marker combinations (20): S100B and MPZ for Schwann cells; CD3D and CD3E for T cells; CD163 and CD68 for macrophages; LUM, COL1A1, and PDGFRA for fibroblasts; VWF, PECAM1, and ENG for endothelial cells; and ACTA2 and MYH11 for smooth muscle cells. UMAP maps summarized the annotated populations, and a DotPlot was used to confirm the expected marker-expression pattern.


### Gene set scoring and cell composition analysis
  Activity of the 6PPD-Q-ED gene set was quantified at single-cell resolution with AUCell (21). Scores were projected onto the UMAP embedding and visualized descriptively across annotated cell types using violin plots. Cell composition was summarized descriptively by sample and cell type. Individual cells were not treated as independent biological replicates for statistical inference.


### Integration and screening of ED transcriptomic datasets
  Three rat corpus cavernosum datasets were downloaded from the Gene Expression Omnibus: GSE2457 for diabetes-associated ED, GSE285267 for hypertension-associated ED, and GSE31247 for neurogenic ED. Because each study contained relatively few samples and was generated on a distinct experimental platform, the matrices were combined to create an exploratory bulk-transcriptomic ED cohort (22).Probe-to-gene mapping was performed according to the corresponding GEO platform annotation files, unannotated probes were removed, and expression values of multiple probes mapping to the same gene were averaged using limma package.Only genes shared across all three datasets were retained for integration.Expression matrices were log2-transformed as needed, normalized using limma, and batch-corrected with ComBat using dataset source as the batch variable and disease status as a biological covariate. Boxplots and principal component analysis were used to assess data integration (23). Given the exploratory nature of this study, differentially expressed genes were defined as genes with |log2FC| >0 and P <0.05 (22).Rat genes were mapped to human orthologs using msigdbr, with unmatched genes excluded. Candidate genes were subsequently obtained by intersecting these genes with the 6PPD-Q–ED-related gene set.


### Core gene screening and diagnostic value assessment
  Core gene was performed independently with least absolute shrinkage and selection operator (LASSO) regression and support vector machine-recursive feature elimination (SVM-RFE) (24). LASSO was implemented using the glmnet package with 10-fold cross-validation, with lambda.min selected as the optimal penalty parameter and predictors standardized using the default settings. SVM-RFE was implemented using the caret package with a radial basis function kernel and fivefold cross-validation for feature selection and parameter tuning (25). Genes retained by both procedures were carried forward. Their ability to distinguish ED from control samples within the integrated cohort was described using receiver operating characteristic curves.


### Mendelian randomization analysis
  Two-sample Mendelian randomization was conducted to evaluate the association between genetically predicted expression of the prioritized genes and ED risk. Cis-eQTLs from eQTLGen located within ±500 kb of each gene were selected at P < 5 × 10-8 and pruned at r² < 0.1 (26). Instruments with F statistics > 10 were considered sufficiently strong. FinnGen summary data included 1,154 ED cases and 94,024 controls.The inverse-variance weighted method was used as the primary estimator, with MR-Egger, weighted-median, simple-mode, and weighted-mode methods used for comparison. Heterogeneity, pleiotropy, and result stability were examined using Cochran’s Q test, the MR-Egger intercept, MR-PRESSO, and leave-one-out analysis. Analyses were performed using TwoSampleMR and MR-PRESSO, with P < 0.05 considered significant.


### HIF1A expression localization
  HIF1A transcript distribution was mapped across the annotated single-cell populations using FeaturePlot and violin plots (19). Intercellular signaling was inferred using CellChat, with the manual annotations supplied as group labels (27).


### Molecular docking
  A putative 6PPD-Q-HIF-1α binding pose was explored with AutoDock Vina (28). The crystal structure of human HIF-1α was obtained from the RCSB Protein Data Bank (PDB ID: 4H6J), and Chain A was used for docking. Polar hydrogen atoms were added, Gasteiger charges were assigned, and the receptor was converted to PDBQT format. The three-dimensional structure of 6PPD-Q was obtained from PubChem and prepared for docking following hydrogen addition and energy minimization. Blind docking was performed using a search grid centered at x = 18.097, y = −9.652, and z = −28.711 Å, with dimensions of 126 × 126 × 126 Å. The pose with the most favorable Vina score was selected for visualization and structural inspection in PyMOL. A Vina score below −5 kcal/mol was interpreted as suggestive of potentially favorable binding rather than confirmation of a physical interaction (29).


### Molecular dynamics simulation
  The docked HIF-1α–6PPD-Q complex was simulated for 100 ns in GROMACS 2022.3. AMBER99SB-ILDN was applied to HIF-1α, whereas 6PPD-Q was parameterized with GAFF and RESP charges generated using AmberTools 22 and Gaussian 16W. The solvated and ion-neutralized system was minimized, equilibrated under NVT and NPT conditions, and simulated at 300 K and 1 bar. Trajectory stability and conformational behavior were assessed using RMSD, RMSF, radius of gyration, solvent-accessible surface area, hydrogen-bond analysis, and free-energy mapping (30).


### Animal experiments and grouping
  Eight-week-old male Sprague-Dawley rats were obtained from the Laboratory Animal Center of Southwest Medical University. All procedures were reviewed and approved by the Laboratory Animal Welfare and Ethics Committee of Southwest Medical University (swmu20250193).Twenty-four male Sprague-Dawley rats were allocated to four groups using a random-number table (n = 6 per group): control, 6PPD-Q, 6PPD-Q plus PX-478, and PX-478. The group size was selected with reference to previous ED animal studies and similar experimental designs. No animals or samples were excluded from the final analysis. 6PPD-Q (Zhengzhou Alfa Chemical Co., Ltd., Henan, China; purity >95%) was suspended in corn oil and given by gavage at 4 mg/kg once daily (31).6PPD-Q was administered by daily oral gavage at 4 mg/kg, a dose selected based on previous in vivo studies of 6PPD-Q and used to establish a stable exposure model for mechanistic validation.PX-478 was prepared in 0.9% sodium chloride and administered orally at 10 mg/kg three times per week (32). Vehicle volumes were matched in the corresponding control conditions, and treatment continued for 6 weeks.


### Measurement of ICP/MAP
  Rats were anesthetized with inhaled isoflurane, and ICP measurements were performed by investigators blinded to group allocation. A carotid catheter connected to a BL-420S acquisition system (Techman Technology, Chengdu, China) was used to monitor mean arterial pressure (MAP) (9). After exposure of the penis and pelvic ganglion, a needle was placed in the corpus cavernosum for intracavernosal pressure (ICP) recording. The pelvic ganglion was stimulated at 5 V, 12 Hz, and 5-ms pulse width for 30 s. Maximum ICP was normalized to MAP (ICPmax/MAP) as the functional endpoint. Carotid blood was collected after the recording session.


### Measurement of testosterone and NO levels
  Serum testosterone levels were measured using a rat testosterone ELISA kit. Corpus cavernosum tissue was homogenized, and NO levels were measured using a colorimetric assay kit according to the manufacturer’s instructions.


### Immunohistochemistry
  Paraffin sections of penile tissue were deparaffinized, rehydrated, subjected to antigen retrieval, and treated to block endogenous peroxidase activity and nonspecific binding. Sections were incubated overnight at 4 °C with an anti-HIF-1α primary antibody, followed by an HRP-linked secondary antibody and DAB development. HIF-1α staining was quantified as mean optical density in ImageJ.


### Western blot analysis
  Corpus cavernosum tissue was lysed in RIPA buffer, and protein content was determined by the BCA assay. Equal protein quantities were resolved by SDS-PAGE, transferred to PVDF membranes, blocked, and incubated overnight at 4 °C with antibodies against HIF-1α, eNOS, P-,eNOS or β-actin. HRP-conjugated secondary antibodies and enhanced chemiluminescence were used for detection. Densitometric values were obtained in ImageJ and normalized to β-actin. Antibody sources and dilutions are listed in Supplementary Table 2.


### Statistical analysis
  GraphPad Prism was used for statistical analyses. Data are presented as mean ± standard deviation. For comparisons among more than two groups, normally distributed data were analyzed using one-way analysis of variance followed by Tukey’s multiple-comparison test, whereas data not meeting parametric assumptions were analyzed using the Kruskal–Wallis test followed by Dunn’s multiple-comparison test. All statistical tests were two-sided, and P < 0.05 was considered statistically significant.


## Results

### Identification of 6PPD-Q–ED-related genes
  We identified 1,645 6PPD-Q-related genes and 1,601 ED-related genes. Among them, 134 genes overlapped and were selected for subsequent analysis (Figure 2A).


### PPI network construction and enrichment analysis
  Of the 134 shared genes, 120 were included in the STRING interaction network (Supplementary Table S3). The network was visualized in Cytoscape, with node size and color representing degree values (Figure 2B). GO enrichment analysis showed that these genes were mainly involved in responses to peptides and peptide hormones, responses to xenobiotic stimuli, and negative regulation of transport (Figure 2C). KEGG analysis identified several metabolism-, signaling-, and cancer-related pathways (Figure 2D).


### Single-cell RNA sequencing data processing and cell annotation
  UMAP visualization showed no clear sample-specific clustering after data integration (Figure 3A). Nineteen clusters were identified and annotated as six major cell types based on established marker expression: fibroblasts, endothelial cells, smooth muscle cells, macrophages, Schwann cells, and T cells (Figures 3B–D).


### Cell composition analysis and gene set scoring
  Fibroblasts were the predominant cell type, accounting for 48.98% of all cells, followed by endothelial cells (22.91%) and smooth muscle cells (22.49%). Macrophages, Schwann cells, and T cells accounted for 3.29%, 1.30%, and 1.02%, respectively (Figures 3E, F).AUCell visualization showed distinct distribution patterns of the 6PPD-Q–ED-related gene set across cell types (Figures 3G, H). Descriptively, higher scores were observed in macrophages, followed by fibroblasts and endothelial cells, whereas lower scores were observed in T cells.


### Processing of the integrated bulk ED dataset
  Before batch correction, the three datasets showed clear differences in expression distribution and separated according to dataset source in the PCA plot (Figures 4A, C). After correction, the sample distributions became more comparable and dataset-related separation was reduced (Figures 4B, D). Differential expression analysis of the corrected dataset identified 1,003 genes (Figure 4E).


### Identification of key genes and assessment of diagnostic potential
  Seventeen genes overlapped between the differentially expressed genes in the integrated ED dataset and the 6PPD-Q–ED-related gene set (Figure 5A). LASSO identified eight candidate genes (Figures 5B, C), while SVM-RFE selected four genes (Figure 5D). ACO1, HIF1A, PDK4, and PTPN11 were identified by both methods (Figure 5E). ROC analysis showed that the AUC values of all four genes were greater than 0.70 (Figure 5F).


### Mendelian randomization analysis
  Mendelian randomization analysis showed that genetically predicted HIF1A expression was significantly associated with ED risk (IVW OR = 1.384, 95% CI: 1.022–1.874, P = 0.035), whereas no significant associations were found for ACO1, PDK4, or PTPN11 (Figure 6A). Sensitivity analyses supported the stability of the HIF1A result, and leave-one-out analysis indicated that the association was not driven by any single SNP (Figures 6B–E). HIF1A was therefore selected for further analysis.


### HIF1A expression localization and cell–cell communication analysis
  HIF1A was expressed in multiple cell types in the corpus cavernosum (Figure 7A). Its expression was highest in macrophages and was also observed in fibroblasts, endothelial cells, and smooth muscle cells, whereas lower expression was detected in Schwann cells and T cells (Figure 7B).


### Molecular docking
  Molecular docking predicted that 6PPD-Q could bind to a pocket in HIF-1α, with a binding energy of −6.8 kcal/mol (Figure 8A). The docked complex also showed hydrogen-bond interactions between 6PPD-Q and nearby amino acid residues.


### Molecular dynamics simulation
  The 6PPD-Q-HIF-1α complex reached a relatively stable trajectory during the 100-ns simulation. RMSD rose during early structural accommodation and subsequently fluctuated around a plateau (Figure 8B). Most residues had limited RMSF values, with greater mobility confined mainly to flexible loops and terminal regions (Figure 8C). Radius of gyration and solvent-accessible surface area decreased modestly before stabilizing, consistent with a more compact ensemble (Figures 8D, E). Intermittent hydrogen bonds persisted throughout the trajectory (Figure 8F), and the free-energy landscape contained a dominant low-energy basin (Figure 8G).


### Effects of 6PPD-Q exposure on erectile function
  Electrical stimulation at 5 V elicited a lower ICPmax/MAP ratio in 6PPD-Q-exposed rats than in controls (P < 0.05) (Figure 9A). Co-treatment with PX-478 increased this ratio relative to 6PPD-Q alone (P < 0.05), indicating partial recovery of the erectile response.


### Immunohistochemical analysis of HIF1α expression
  HIF-1α staining was observed in endothelial and smooth muscle cells of the corpus cavernosum. Quantitative analysis showed increased HIF-1α staining in the 6PPD-Q group, which was reduced by PX-478 treatment (Figure 9B).


### Western blot analysis
  Western blot analysis showed increased HIF-1α expression and decreased p-eNOS and eNOS expression, together with a reduced p-eNOS/eNOS ratio, in the 6PPD-Q group compared with the control group. PX-478 treatment reduced HIF-1α expression and partially restored p-eNOS, eNOS, and the p-eNOS/eNOS ratio in 6PPD-Q-exposed rats (Figure 9C).


### Cavernosal NO and serum testosterone levels
  Cavernosal NO levels were decreased following 6PPD-Q exposure and increased after PX-478 treatment (Figure 9D). Serum testosterone levels did not differ significantly among the four groups (Figure 9E).


## Discussion
  6PPD-Q has recently raised concern because of its widespread environmental occurrence and potential toxicity (3). Previous studies have reported adverse effects of 6PPD-Q on the liver, nervous system, cardiovascular system, and male reproductive function (7, 33, 34). However, whether 6PPD-Q participates in the development of ED and the underlying molecular mechanisms remain insufficiently investigated. Our findings suggest that 6PPD-Q may impair eNOS/NO-mediated endothelial relaxation by activating HIF1A-related stress responses, ultimately contributing to cavernosal vascular dysfunction and reduced erectile function.

  In this study, 134 6PPD-Q–ED-related genes were identified. PPI network analysis and enrichment analysis showed that these genes were mainly involved in responses to peptide hormones, responses to xenobiotic stimuli, regulation of transport, and multiple metabolism- and signal transduction-related pathways. Single-cell RNA sequencing further revealed the distribution characteristics of 6PPD-Q–ED-related genes within the corpus cavernosum microenvironment at the cell-type level. Gene set scoring showed that the 6PPD-Q–ED-related gene set was relatively enriched in macrophages and was also moderately enriched in fibroblasts and endothelial cells. This finding has potential biological relevance, suggesting that 6PPD-Q exposure may disrupt the corpus cavernosum microenvironment through mechanisms related to inflammatory responses, extracellular matrix remodeling, and endothelial dysfunction.

  Integration of the three ED transcriptomic datasets, followed by LASSO and SVM-RFE analyses, identified ACO1, HIF1A, PDK4, and PTPN11 as candidate genes. Among them, HIF1A showed an AUC of 0.926 and was the only gene supported by Mendelian randomization analysis. Single-cell analysis showed that HIF1A was expressed in several cavernosal cell types, with the highest expression in macrophages and detectable expression in fibroblasts, endothelial cells, and smooth muscle cells. These findings support HIF1A as a candidate gene for further investigation in 6PPD-Q-related ED (35, 36). Molecular docking predicted a possible interaction between 6PPD-Q and HIF-1α, with a binding energy of −6.8 kcal/mol, and the complex remained generally stable during the 100-ns simulation. These findings suggest that 6PPD-Q may form a relatively stable interaction with HIF-1α, providing a potential structural basis for its influence on HIF-1α-related signaling.

  HIF1A encodes HIF-1α, a central transcriptional regulator involved in cellular responses to hypoxia and stress stimuli (37). In addition to hypoxia, oxidative stress, inflammatory responses, mitochondrial dysfunction, and certain exogenous stimuli may modulate the stabilization and activation of HIF-1α (35, 38, 39). Excessive activation of HIF-1α may enhance the release of inflammatory mediators and activate tissue remodeling-related signals, thereby contributing to endothelial injury and smooth muscle dysfunction (35, 36). In addition, chronic hypoxia or stress conditions may reduce NO bioavailability and impair eNOS-mediated vasodilatory responses. Previous ED-related studies have shown that cavernosal nerve injury or hypoxic conditions are accompanied by increased HIF-1α expression, elevated fibrosis-related factors, and reduced eNOS/nNOS expression, whereas interventions that improve erectile function are often associated with downregulation of HIF-1α and restoration of the NOS system (38, 40). These findings are consistent with the present results and suggest that HIF-1α may play an important role in 6PPD-Q-induced cavernosal dysfunction.

  The eNOS/NO signaling pathway is a core mechanism responsible for maintaining normal erectile responses (41). Endothelial cell-derived NO promotes relaxation of corpus cavernosum smooth muscle and sinusoidal filling, thereby supporting normal erectile function (41). In this study, after 6 weeks of 6PPD-Q exposure, serum testosterone levels showed no obvious changes, whereas ICPmax/MAP was significantly decreased. This suggests that erectile impairment in this model may be mainly attributable to local vascular dysfunction in the penis rather than alterations in androgen levels. Further immunohistochemical and Western blot analyses showed that 6PPD-Q exposure significantly increased HIF-1α expression and decreased eNOS expression in corpus cavernosum tissue, indicating that abnormal activation of HIF-1α may be closely associated with impaired endothelium-dependent relaxation (42, 43). More importantly, after intervention with the HIF-1α inhibitor PX-478, cavernosal HIF-1α expression was reduced, eNOS expression was partially restored, and ICPmax/MAP was significantly improved (44). These pharmacological findings further support the involvement of HIF-1α activation in 6PPD-Q-induced ED.

  To our knowledge, this study extends the reproductive toxicological effects of 6PPD-Q to penile erectile function for the first time. Nevertheless, several limitations should be acknowledged. First, only a single 6PPD-Q dose and a 6-week exposure period were evaluated in rats, precluding assessment of dose-response relationships and long-term low-dose effects and limiting direct extrapolation of the findings to human environmental exposure.Second, although three ED transcriptomic datasets were integrated, all were derived from rat models, and differences in experimental platforms, etiological heterogeneity, and the relatively permissive screening criteria may still introduce potential bias.Third, the MR analysis was limited by the currently available public genetic data, the relatively small number of ED cases, the mismatch between the eQTL source and corpus cavernosum tissue, and the lack of colocalization analysis, warranting further validation in larger populations.Fourth, downstream cGMP signaling was not evaluated, limiting a more comprehensive assessment of the NO-cGMP pathway.Finally, the potential 6PPD-Q–HIF-1α interaction was supported by computational analyses but lacked direct validation by surface plasmon resonance, isothermal titration calorimetry, or co-immunoprecipitation, and further biochemical and cell-type-specific studies are warranted.


## Conclusion
  In conclusion, 6PPD-Q exposure impaired erectile function in rats and was associated with increased HIF-1α and decreased eNOS expression in the corpus cavernosum. These findings support disruption of HIF1A-related eNOS/NO signaling as a potential mechanism of 6PPD-Q-induced ED.


## Data availability statement
  The original contributions presented in the study are included in the article/Supplementary Material. Further inquiries can be directed to the corresponding author.


## Ethics statement
  The animal study was approved by the Laboratory Animal Welfare and Ethics Committee of Southwest Medical University. The study was conducted in accordance with the local legislation and institutional requirements.


## Author contributions
  CM: Methodology, Conceptualization, Validation, Writing – review & editing, Visualization, Writing – original draft, Project administration. YuL: Writing – original draft, Writing – review & editing, Methodology, Validation, Visualization. XZ: Writing – review & editing, Validation, Writing – original draft, Methodology, Visualization, Software. YuL: Writing – original draft, Methodology, Writing – review & editing, Validation. YD: Writing – review & editing, Writing – original draft, Methodology, Visualization. ZX: Writing – review & editing, Writing – original draft, Validation, Methodology.


## Conflict of interest
  The author(s) declared that this work was conducted in the absence of any commercial or financial relationships that could be construed as a potential conflict of interest.


## Generative AI statement
  The author(s) declared that generative AI was not used in the creation of this manuscript.

  Any alternative text (alt text) provided alongside figures in this article has been generated by Frontiers with the support of artificial intelligence and reasonable efforts have been made to ensure accuracy, including review by the authors wherever possible. If you identify any issues, please contact us.


## Publisher’s note
  All claims expressed in this article are solely those of the authors and do not necessarily represent those of their affiliated organizations, or those of the publisher, the editors and the reviewers. Any product that may be evaluated in this article, or claim that may be made by its manufacturer, is not guaranteed or endorsed by the publisher.


## Supplementary material
  The Supplementary Material for this article can be found online at: https://www.frontiersin.org/articles/10.3389/fendo.2026.1912092/full#supplementary-material