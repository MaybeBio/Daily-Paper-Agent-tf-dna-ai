# Integrated multi-omics analysis identifies ELF1 as a B-Cell-associated prognostic biomarker in breast cancer


## Background
  Breast cancer progression is influenced not only by tumor-intrinsic alterations but also by interactions within the tumor immune microenvironment (TIME). We aimed to identify genetically regulated susceptibility genes associated with immune-related cellular states in breast cancer.


## Methods
  We first performed a transcriptome-wide association study (TWAS) using FinnGen summary statistics to identify candidate genetically regulated genes associated with breast cancer susceptibility. Their transcriptional activity was subsequently mapped onto the GSE176078 single-cell atlas using AUCell, UCell, and AddModuleScore. Because B cells consistently showed the highest enrichment, we further applied hdWGCNA to characterize co-expression modules associated with the high TWAS score (HTS) state. We then integrated LASSO, Random Forest, Boruta, and XGBoost analyses to prioritize candidate hub genes. The prognostic and immunological relevance of ELF1 was further evaluated in GSE96058 (n = 3,273) and METABRIC (n = 2,509). Functional validation was further performed using ELF1-modulated B-cell models, including Raji and GM12878 cells, together with direct co-culture assays with MDA-MB-231 breast cancer cells.


## Results
  TWAS analysis identified 65 candidate genetically regulated genes, and their activity appeared to be preferentially enriched in B cells. hdWGCNA further linked HTS-associated modules to RNA splicing and B-cell activation pathways. Among the candidate genes, ELF1 was the only candidate feature consistently prioritized across all four machine learning algorithms. Low ELF1 expression was associated with inferior overall survival in the GSE96058 cohort, while a consistent survival trend was observed in the METABRIC cohort. ELF1 expression positively correlated with naive B-cell infiltration but showed negative correlations with plasma cells and M0/M1 macrophages. Functional experiments demonstrated that ELF1 modulation affected B-cell proliferation, activation marker expression, RNA splicing-related molecules, and altered the proliferative and invasive behaviors of breast cancer cells in direct co-culture systems.


## Conclusion
  By integrating TWAS, single-cell transcriptomics, machine learning, and preliminary experimental validation, we identified ELF1 as a B-cell-associated prognostic biomarker in breast cancer. These findings suggest that ELF1 may represent a molecular link between genetically regulated expression patterns and B-cell-related immune states within the tumor microenvironment.


## Introduction
  Breast cancer (BC) remains one of the leading causes of cancer-related mortality among women worldwide [1]. Clinical outcomes, however, vary substantially even among patients with similar pathological stage or molecular subtype. This inconsistency has become increasingly difficult to explain using tumor-intrinsic features alone. Traditional prognostic systems mainly rely on variables such as tumor size, lymph-node status, and PAM50 subtype classification, yet these factors incompletely capture the biological heterogeneity that shapes disease progression and treatment response [2]. Over the past several years, growing attention has shifted toward the tumor immune microenvironment (TIME), particularly its role in determining anti-tumor immune surveillance and therapeutic sensitivity [3]. Among immune populations within the TIME, B cells and tertiary lymphoid structures (TLS) have emerged as clinically relevant components associated with favorable prognosis and improved immunotherapy response in multiple cancer types, including BC [4]. Still, an unresolved question remains: what governs the functional state of these immune populations in different patients?

  Genome-wide association studies (GWAS) have uncovered hundreds of germline variants associated with BC susceptibility [5]. Most of these loci are located within non-coding regions, making their biological interpretation challenging. Transcriptome-wide association study (TWAS) was developed in part to bridge this gap by integrating GWAS summary statistics with tissue-specific expression quantitative trait loci (eQTL) reference panels, thereby inferring genes whose genetically regulated expression (GReX) may contribute to disease risk [6]. TWAS has successfully prioritized susceptibility genes across several malignancies [7]. Yet the cellular context of these risk-associated transcriptional programs remains poorly resolved. Bulk transcriptomic approaches cannot determine which cell populations actually harbor TWAS-derived activity signals, particularly within highly heterogeneous tissues such as breast tumors [7]. This limitation matters. eQTL effects are often cell-type-dependent, and immune-related genetic programs may operate very differently across distinct cellular compartments [8]. We therefore considered the possibility that inherited susceptibility signals might partially shape the baseline functional state of immune cells before tumor development, ultimately influencing the architecture of the TIME after malignant transformation [9]. We refer to this conceptual framework as an “innate immune setpoint” [10].

  B cells became a particular focus of our attention. Compared with the extensive literature centered on T-cell exhaustion and immune checkpoint regulation, the contribution of B-cell-associated genetic programs in BC remains less clearly defined. Recent studies increasingly support the view that B cells are not passive bystanders within tumors. Instead, they may participate in antigen presentation, antibody production, cytokine secretion, and organization of TLS structures [11, 12]. However, the upstream regulators that sustain these functions are still incompletely understood [13].

  Among the candidate genes identified in our integrated analysis, ELF1 emerged as especially interesting. ELF1 belongs to the ETS family of transcription factors and is constitutively expressed in lymphoid lineages [14, 15]. Prior studies have produced somewhat conflicting observations regarding its biological role. Some in vitro experiments have suggested that ELF1 may promote migration or proliferation in breast cancer cell lines under specific conditions [16]. On the other hand, its broader role in coordinating immune-related processes in vivo remains largely unexplored [17]. Because ELF1 expression appears closely linked to lymphoid compartments, we considered the possibility that its biological relevance in BC may extend beyond tumor epithelial cells to lymphoid compartments [18]. This discrepancy in the literature made ELF1 worthy of closer examination.

  In the present study, we integrated TWAS, single-cell transcriptomics, and ensemble machine learning-based feature prioritization to investigate the cellular distribution of genetically regulated breast cancer-associated genes and explore the potential association between ELF1 and B-cell-related immune states. Using FinnGen-derived TWAS data together with the GSE176078 single-cell dataset, we mapped TWAS-derived gene activity across major cellular populations within the tumor microenvironment and observed preferential enrichment within B cells. We subsequently applied hdWGCNA and multiple complementary machine learning algorithms, including LASSO, Random Forest, Boruta, and XGBoost, to prioritize candidate feature genes associated with B-cell-related transcriptional programs. Across multiple analytical approaches, ELF1 consistently emerged as the most robust candidate feature. Its prognostic relevance was evaluated in GSE96058 (n = 3,273) and METABRIC (n = 2,509), followed by functional evaluation using ELF1-modulated B-cell models and direct co-culture systems with breast cancer cells. Our findings support an association between ELF1 expression, B-cell-related immune states, and breast cancer prognosis, providing a framework for investigating the relationship between genetically regulated expression patterns and immune heterogeneity within the tumor microenvironment.


## Materials and methods

### Data acquisition and preprocessing
  Breast cancer-associated GWAS summary statistics were obtained from the FinnGen database (Release 12) [19]. The GSE176078 single-cell RNA-seq dataset was downloaded from the Gene Expression Omnibus (GEO) [20]. Bulk RNA-seq data with corresponding clinical annotations were integrated from two independent cohorts: (1) GSE96058 (n = 3,273) and (2) the Molecular Taxonomy of Breast Cancer International Consortium (METABRIC), accessed via cBioPortal [21–23]. Patients with incomplete survival data were excluded.


### Transcriptome-Wide Association Study (TWAS)
  TWAS was performed using the S-PrediXcan framework with GTEx v8 Breast Mammary Tissue prediction models. Among available models, 271 genes with complete prediction weights were included for analysis [6, 24]. Gene-level association signals were integrated with FinnGen R12 GWAS statistics across 6,861 genes [19].


### Single-cell RNA-seq processing and cell-type annotation
  GSE176078 data were processed using Seurat (v4.0) in R v4.2.2. Cells were filtered based on quality control metrics including the number of detected genes (nFeature_RNA), total transcript counts (nCount_RNA), mitochondrial gene percentage, and erythrocyte marker expression.

  Cells with mitochondrial gene percentage > 25% or erythrocyte marker expression > 1% were excluded. Cells with extremely low gene detection or abnormal transcript counts were removed according to the distribution of quality metrics. Doublets were identified and removed using the DoubletFinder algorithm. Following quality control, data normalization was performed using SCTransform. Batch effects among samples were corrected using Harmony [25]. Dimensionality reduction was performed using UMAP, and cell clusters were identified at a resolution of 0.8. Cell identities were assigned based on canonical lineage markers. B cells were subsequently extracted for sub-clustering and downstream ELF1-related analyses.


### Quantification of TWAS-derived gene activity
  The transcriptional activity of the 65-gene TWAS-derived gene set was quantified using three complementary gene signature scoring approaches, including AUCell, UCell, and Seurat AddModuleScore [26–28]. Because these algorithms estimate gene set activity using distinct mathematical strategies, their concordance was evaluated before integration. Spearman correlation analysis demonstrated strong positive correlations among AUCell, UCell, and AddModuleScore scores (all Spearman ρ > 0.89, P < 0.001), indicating high consistency across scoring approaches.

  Therefore, Z-score normalized scores from the three methods were further transformed by min-max scaling to the range of 0–1 and integrated using an arithmetic mean to generate a unified TWAS Score. Cells were stratified into High TWAS Score (HTS, ≥ 75th percentile), Medium TWAS Score (MTS), and Low TWAS Score (LTS, ≤ 25th percentile) groups for downstream analysis.


### High-dimensional WGCNA (hdWGCNA)
  High-dimensional WGCNA was performed using the hdWGCNA R package based on the WGCNA framework [29, 30]. The optimal soft-thresholding power (β) was determined by evaluating scale-free topology fit (R² > 0.8) and connectivity. Modules were identified via dynamic tree cutting and assigned color identifiers (BC-M1 through BC-M5). Module eigengenes (MEs) were calculated as the first principal component; hub genes were identified by highest Module Membership (MM) scores. Modules significantly correlated with HTS were prioritized for intersection with TWAS candidates.


### Ensemble machine learning for feature selection
  The intersecting genes between hdWGCNA hub genes and TWAS-derived genes were subjected to four complementary machine learning approaches for feature prioritization: (1) Least Absolute Shrinkage and Selection Operator (LASSO) regression with 10-fold cross-validation, implemented using the glmnet R package [31]; (2) Random Forest (RF) with Gini-based importance ranking (ntree = 500), implemented via the `randomForest` R package [32]; (3) Boruta all-relevant feature selection (500 iterations), implemented via the `Boruta` R package [33]; and (4) XGBoost importance evaluation (learning rate = 0.1, max_depth = 6, nrounds = 100), implemented via the `xgboost` R package [34]. These algorithms were applied within the GSE96058 cohort to evaluate the relative importance of candidate genes. Genes consistently prioritized across multiple algorithms were considered robust candidate features and were subsequently subjected to clinical validation in independent cohorts.


### Clinical prognosis and subtype analysis
  Survival analyses were performed using the survival (v3.5.5) and survminer (v0.4.9) R packages. Patients were stratified into ELF1-high and ELF1-low groups using the cohort-specific median ELF1 expression value as the predefined cutoff. Kaplan-Meier curves and log-rank tests were used to evaluate overall survival (OS). Univariate and multivariate Cox proportional hazards regression analyses were performed to assess the independent prognostic value of ELF1 after adjustment for age, lymph node status, tumor size, histological grade, and PAM50 subtype.


### Differential expression analysis and Gene Set Enrichment Analysis (GSEA)
  For the GSE96058 bulk transcriptomic cohort, ELF1-high and ELF1-low groups were compared using the limma R package. Differentially expressed genes (DEGs) were identified using an adjusted P value < 0.05 and an absolute log2 fold change (|log2FC|) > 1 as the significance thresholds.For single-cell RNA-seq data, differential expression analysis between cell populations or B-cell subclusters was performed using the FindMarkers function implemented in the Seurat R package. The Wilcoxon rank-sum test was applied, and genes with an adjusted P value < 0.05 and an absolute log2 fold change (|log2FC|) > 0.25 were considered significantly differentially expressed.

  Gene Set Enrichment Analysis (GSEA) was subsequently performed to investigate biological pathways associated with ELF1 expression status. GSEA was conducted using the Hallmark gene set collection (h.all.v2025.2.Hs.symbols.gmt) obtained from the Molecular Signatures Database (MSigDB) [35]. Genes were pre-ranked according to their log2 fold change values derived from the comparison between ELF1-high and ELF1-low groups. Enrichment analysis was performed using the clusterProfiler R package with the fgsea algorithm and 1,000 permutations [36]. Gene sets with nominal P values < 0.05 were considered significantly enriched.


### Immune landscape and microenvironment analysis
  CIBERSORT deconvolution was implemented via the `deconvo_tme` function in the `IOBR` R package (method = “cibersort”, perm = 1,000) [37]. Samples with deconvolution P < 0.05 were retained (n = 3,086). Spearman correlations between ELF1 expression and 22 immune cell fractions were calculated with Bonferroni correction (adjusted threshold P < 0.0023).To characterize the tumor immune microenvironment (TIME), we estimated overall immune and stromal infiltration using the ESTIMATE algorithm [38]. Three metrics—Immune, Stromal, and ESTIMATE scores—were calculated to quantify non-epithelial components. Predicted immunotherapy response was evaluated via the Immunophenoscore (IPS) framework, aggregating gene signatures of effector cells, immunosuppressive subsets, MHC molecules, and immunomodulators. Scores were derived using the R source code from the Cancer Immunome Atlas (TCIA) [39].


### Cell culture and ELF1 modulation
  Human Raji and GM12878 B-cell lines were cultured in RPMI-1640 medium supplemented with 10% FBS and 1% penicillin–streptomycin at 37 °C with 5% CO2.

  For ELF1 overexpression, B cells were transduced with lentiviral vectors encoding full-length ELF1 at a multiplicity appropriate for achieving efficient expression. Empty vector (LV-NC) served as the negative control. After transduction, stable ELF1-overexpressing cells were selected with puromycin.For ELF1 knockdown, cells were transfected with si-ELF1 or scrambled siRNA control (si-NC) using GP-transfect-Mate according to the manufacturer’s protocol. ELF1 expression was evaluated by qRT-PCR and Western blot analysis at indicated time points.


### Quantitative real-time PCR
  Total RNA was extracted using TRIzol reagent (Invitrogen, USA). Complementary DNA was synthesized using a reverse transcription kit (Takara, Japan). qRT-PCR was performed using SYBR Green Master Mix (Applied Biosystems, USA) on a QuantStudio real-time PCR system. GAPDH served as the internal normalization control, and relative expression levels were calculated using the 2^−ΔΔCt method. Primer sequences used for qRT-PCR are provided in Supplementary Table S1.


### Western blot analysis
  Total protein was extracted using RIPA lysis buffer supplemented with protease inhibitors. Protein concentrations were determined, and equal amounts of protein were separated by SDS-PAGE and transferred onto PVDF membranes.

  Following transfer, membranes were cut horizontally according to molecular weight markers prior to antibody incubation to obtain separate membrane fragments corresponding to target protein regions. This procedure was performed to allow independent probing of proteins with different molecular weights while reducing unnecessary antibody consumption.

  Each membrane fragment was blocked with 5% non-fat milk and incubated overnight at 4 °C with primary antibodies against ELF1, SF3B1, ZC3H13, and GAPDH. After washing, membranes were incubated with HRP-conjugated secondary antibodies, and immunoreactive bands were visualized using enhanced chemiluminescence (ECL) reagents.


### Cell viability assay
  Cell viability was assessed using the Cell Counting Kit-8 (CCK-8; Dojindo, Japan). To evaluate the effect of ELF1 modulation on B-cell biological activity, Raji cells transfected with si-ELF1, NC, or OE-ELF1 were seeded into 96-well plates at a density of 3 × 10³ cells/well. Cell viability was measured at 0, 24, 48, and 72 h after incubation with CCK-8 reagent, and absorbance was recorded at 450 nm using a microplate reader. For co-culture experiments, MDA-MB-231 cells obtained from the direct co-culture system described in Sect. "Direct co-culture system of ELF1-modulated B cells and breast cancer cells" were subjected to CCK-8 analysis. Cell viability was measured at 0, 24, 48, 72, and 96 h after seeding.

  All experiments were independently repeated at least three times, with five technical replicates per condition.


### Flow cytometry analysis
  To evaluate B-cell activation status, transfected Raji cells were stained with fluorochrome-conjugated antibodies against CD69 and CD86. After incubation in the dark for 30 min, cells were washed and analyzed using a BD FACSCanto II flow cytometer. Data were analyzed using FlowJo software. The proportion of CD69⁺CD86⁺ double-positive cells was quantified.


### Direct co-culture system of ELF1-modulated B cells and breast cancer cells
  To investigate whether ELF1-modulated B cells influence breast cancer cell behavior, a direct co-culture system was established using ELF1-modulated B cells and MDA-MB-231 breast cancer cells.

  Human B-cell lines Raji and GM12878 were cultured in RPMI-1640 medium supplemented with 10% fetal bovine serum (FBS), whereas MDA-MB-231 cells were maintained in DMEM containing 10% FBS.

  B cells were transfected with si-ELF1, negative control siRNA (si-NC), or ELF1 overexpression plasmids (OE-ELF1). Following confirmation of ELF1 modulation, Raji or GM12878 cells were directly co-cultured with MDA-MB-231 cells at a 1:1 ratio for 24–48 h.

  After co-culture, non-adherent B cells were removed by repeated gentle washing. The remaining adherent MDA-MB-231 cells were used for subsequent functional assays, including cell viability, colony formation, and Transwell invasion assays. The absence of residual suspended B cells was confirmed by microscopic examination before downstream analyses.


### Colony formation assay after co-culture
  Following co-culture and removal of B cells, MDA-MB-231 cells were seeded into six-well plates at low density and cultured for 10–14 days. Colonies were fixed with paraformaldehyde, stained with crystal violet, and quantified using ImageJ software.


### Transwell invasion assay after co-culture
  The invasion ability of MDA-MB-231 cells after interaction with ELF1-modulated B cells was assessed using Matrigel-coated Transwell chambers.

  After removal of B cells, MDA-MB-231 cells were seeded into the upper chamber containing serum-free medium, while complete medium was added to the lower chamber as a chemoattractant. After incubation, invaded cells were fixed, stained with crystal violet, imaged under an inverted microscope, and quantified from randomly selected fields.


### Statistical analysis
  Single-cell RNA-seq data processing was performed in R v4.2.2; all other bioinformatic analyses and visualizations were conducted in R v4.4.1. Key R packages included Seurat (v4.0), Harmony, hdWGCNA, glmnet, randomForest, Boruta, xgboost, survival (v3.5.5), survminer (v0.4.9), rms, clusterProfiler, enrichplot, IOBR, ggplot2, ggpubr, pROC, and limma. For all in vitro experiments, statistical analysis and graphing were carried out using GraphPad Prism 9.0. Data from cell-based assays are presented as mean ± standard deviation (SD) from at least three independent experiments. Comparisons among multiple groups were performed by one-way ANOVA followed by Tukey’s post hoc test. Multiple testing corrections were applied in the 22 CIBERSORT immune-cell correlation analyses. Because the present TWAS analysis was intended as a hypothesis-generating screening step for downstream single-cell mapping and integrative prioritization, a relaxed nominal threshold (P < 0.01) was adopted to retain potentially relevant susceptibility-associated genes.


## Results

### Identification of breast cancer susceptibility genes via TWAS
  A total of 6,861 genes with available GTEx v8 breast mammary tissue expression prediction models were evaluated using TWAS for their association with breast cancer susceptibility. At a nominal significance threshold of P < 0.01, 65 candidate genes associated with breast cancer susceptibility were prioritized for downstream analyses. The Manhattan plot demonstrated the genomic distribution of TWAS association signals across multiple chromosomes, with relatively strong signals observed on chromosomes 5, 13, and 17 (Fig. 1A). Among these candidates, MAP3K1, STK17B, BTG1, ELF1, EIF3J, UTP6, and BABAM1 showed relatively strong association signals. A circular Manhattan plot further illustrated the genomic distribution of TWAS-derived candidate genes across the genome (Fig. 1B).

  Fig. 1Transcriptome-wide association analysis identifies breast cancer susceptibility-associated genes. A Manhattan plot showing gene-level associations between genetically predicted expression and breast cancer risk based on TWAS analysis. The y-axis represents −log10(P), and the x-axis indicates genomic positions across chromosomes 1–22. The dashed line indicates the nominal significance threshold (P < 0.01). Candidate genes prioritized for downstream analyses are highlighted. B Circular Manhattan plot illustrating the genomic distribution of TWAS-derived susceptibility-associated genes across chromosomes. Each point represents an associated gene, with radial position indicating significance and angular position corresponding to chromosomal location


### Single-cell transcriptomic landscape and cell-type annotation
  After stringent quality control, 98,478 high-quality cells from 26 clinical specimens were retained for downstream analysis. The distributions of detected genes (nFeature_RNA), total transcript counts (nCount_RNA), mitochondrial gene proportion, and erythrocyte marker expression demonstrated consistent quality characteristics across retained cells, supporting the reliability of the integrated single-cell dataset (Figure S1A).

  To further improve data quality, potential doublets were identified using DoubletFinder. A total of 6,811 putative doublets were removed, resulting in 95,997 high-confidence singlet cells for subsequent analyses (Figure S1C).

  Batch effects were evaluated before and after Harmony integration using PCA and UMAP visualization. Prior to correction, cells showed partial segregation according to sample origin. Following Harmony integration, sample-associated clustering was substantially reduced while major cellular structures were preserved, indicating effective mitigation of batch-associated variation (Figure S1B).

  UMAP visualization demonstrated well-integrated cellular distributions after Harmony correction (Fig. 2A). Unsupervised clustering at a resolution of 0.8 identified 32 distinct cell clusters (Fig. 2B), which were annotated into nine major cell lineages: Cancer Epithelial, Normal Epithelial, B cells, T cells, Myeloid cells, cancer-associated fibroblasts (CAFs), Endothelial cells, Perivascular-like cells (PVL), and Plasmablasts (Fig. 2C). Considerable inter-patient heterogeneity in cellular composition was observed across the 26 specimens (Fig. 2D). Cell-type identities were further validated by canonical lineage marker expression patterns (Fig. 2E, F).

  Fig. 2Single-cell expression profiling and cell type annotation of breast cancer (GSE176078). A UMAP visualization of all retained cells colored according to patient samples after Harmony integration, demonstrating reduced sample-associated clustering. B UMAP visualization of 32 distinct cell clusters identified at resolution 0.8. C UMAP plot of nine annotated major cell types. D Bar plot showing the relative proportion of major cell types within each individual sample. E Dot plot displaying the top marker genes characteristic of each cell type. Dot size represents the percentage of expressing cells, and color intensity indicates average expression level. F Feature plots of canonical lineage markers across the UMAP projection. See Results for the complete marker list


### Cell-type-specific activity of TWAS-derived genes
  The transcriptional activity of the 65-gene TWAS gene set was evaluated using three complementary gene-set scoring approaches, including AUCell, UCell, and AddModuleScore. These methods showed highly consistent scoring patterns across B cells, with strong pairwise correlations (Spearman ρ = 0.893–0.915, all P < 0.001), supporting their integration into a unified TWAS activity score (Figure S2A-D).

  Despite methodological differences, all three algorithms consistently identified B-cells as the cell type with the highest median enrichment scores, significantly surpassing other lineages (Fig. 3A-C). The integrated TWAS score further demonstrated preferential enrichment of TWAS-derived gene activity in B cells compared with other major cell populations (Fig. 3D, E).

  Fig. 3Cellular distribution of TWAS-derived susceptibility-associated gene activity in breast cancer single-cell data. A-C Violin plots showing TWAS gene-set activity scores calculated by AUCell (A), UCell (B), and AddModuleScore (C) across major cell types. D Violin plot showing integrated TWAS Score after combining three scoring approaches. E Dot plot illustrating the concordance of TWAS activity across cell types. Dot size represents the proportion of high-activity cells, and color indicates mean activity score. F Relative proportions of HTS, MTS, and LTS cells among different cell populations. G UMAP density visualization showing spatial distribution of TWAS-derived gene activity

  Cells were stratified into HTS (≥ 75th percentile), MTS, and LTS (≤ 25th percentile). B-cells harbored the highest proportion of HTS cells among all major cell types (Fig. 3F; χ² test P < 0.001). UMAP density mapping demonstrated that high TWAS-derived gene activity was preferentially distributed within the B-cell cluster (Fig. 3G).


### Sub-clustering of B-cells and hdWGCNA Analysis
  Higher-resolution sub-clustering of B-cells resolved five transcriptionally distinct subpopulations: Activated B cells, Germinal Center B cells, Memory B cells, Naive B cells, and Plasma cells (Fig. 4A, B; marker validation in Figure S3). The HTS signature was consistently observed across all subpopulations (Fig. 4C, D; all Wilcoxon P < 0.05).

  Fig. 4B-cell subpopulation characterization and identification of TWAS-associated co-expression modules using hdWGCNA. A, B UMAP visualization of B-cell subpopulations colored by cluster (A) and biological annotation (B). C UMAP plot of cells categorized by TWAS activity levels (HTS vs. LTS). D Violin plots comparing TWAS scores between HTS and LTS states across B-cell subtypes (Wilcoxon rank-sum test). E Selection of the soft-thresholding power (β) based on scale-free topology fit and mean connectivity. F Dendrogram of co-expression modules (BC-M1 to BC-M5) identified by dynamic tree cutting. G kME plots for selected modules showing hub genes with the highest module membership. H Dot plot of module expression across TWAS activity groups (HTS, MTS, LTS)

  hdWGCNA with soft-thresholding power β = 6 (Fig. 4E) identified five co-expression modules (BC-M1 to BC-M5; Fig. 4F). Hub genes were defined by high kME (Fig. 4G). BC-M3, BC-M1, and BC-M5 were highly active in the HTS group, while BC-M2 was enriched in LTS (Fig. 4H).

  Functional enrichment of HTS-associated modules revealed significant involvement in RNA splicing, ribonucleoprotein complex biogenesis, B cell activation, and translational initiation (Gene Ontology (GO) analysis), as well as enrichment in Spliceosome, Ribosome, and B cell receptor signaling pathways (KEGG analysis) (Figure S4A-D).


### Ensemble machine learning prioritizes ELF1 as a candidate prognostic feature
  Intersection analysis between HTS-module hub genes and the 65 TWAS-derived candidates identified seven overlapping genes, including STK17B, MAP3K1, BTG1, ELF1, EIF3J, UTP6, and BABAM1 (Fig. 5A).

  Fig. 5Selection of the core feature gene ELF1 using integrated machine learning algorithms. A Venn diagram showing the intersection of TWAS-derived genes and hdWGCNA hub genes, yielding seven candidates. B, C LASSO regression: coefficient profiles (B) and 10-fold cross-validation for lambda selection (C). D Random Forest variable importance by Mean Decrease Accuracy and Mean Decrease Gini. E Boruta feature selection; confirmed important features are shown in green. F XGBoost feature importance ranking. G Four-way Venn diagram identifying ELF1 as the only gene selected by all four algorithms

  To further prioritize candidate genes associated with prognosis, four complementary machine learning algorithms were applied within the GSE96058 discovery cohort. LASSO regression selected five prognostic features under the optimal lambda value (Fig. 5B, C). Random Forest analysis ranked ELF1 as the highest-ranking feature based on both Mean Decrease Accuracy and Mean Decrease Gini values (Fig. 5D). Boruta analysis identified ELF1 as the only “Confirmed” important feature among the evaluated candidates (Fig. 5E). XGBoost importance ranking similarly placed ELF1 at the top position (Fig. 5F).

  Consistent prioritization across four complementary machine learning approaches identified ELF1 as the only gene consistently selected by all models (Fig. 5G), suggesting that ELF1 was the most consistently prioritized candidate feature for subsequent clinical and functional validation.


### Pan-cancer expression landscape and clinical significance of ELF1
  Pan-cancer analysis using TIMER 2.0 showed that ELF1 was significantly downregulated in multiple cancers (based on TCGA abbreviations), including BRCA, KICH, PRAD, UCEC, THCA, LIHC, and LUAD, relative to normal tissues (Fig. 6A; all P < 0.05) [40].

  Fig. 6Expression landscape and prognostic association of ELF1 in breast cancer. A Pan-cancer ELF1 expression levels from the TIMER 2.0 database. Asterisks indicate significance (*P < 0.05, **P < 0.01, ***P < 0.001). B, C Kaplan-Meier overall survival curves for ELF1 in the GSE96058 cohort (B) and METABRIC cohort (C). P-values by log-rank test. D ELF1 expression across PAM50 subtypes. E ELF1 expression by age group (<75 vs. ≥75 years). F, G ELF1 expression by T stage (F) and N stage (G); Kruskal-Wallis test. H Multivariate Cox regression forest plot showing hazard ratios (HR) and 95% confidence intervals after mutual adjustment. Reference categories: N0, T1, G1, LumA. HR < 1 indicates a protective effect

  In the GSE96058 cohort, patients were stratified according to the median ELF1 expression level. High ELF1 expression was significantly associated with improved overall survival compared with the ELF1-low group (HR = 0.58, 95% CI: 0.46–0.73, log-rank P < 0.001) (Fig. 6B).

  In the METABRIC cohort, median-based stratification showed a consistent trend toward improved survival in patients with high ELF1 expression; however, the difference did not reach statistical significance (HR = 0.90, 95% CI: 0.81–1.02, log-rank P = 0.093) (Fig. 6C).

  ELF1 expression varied significantly across PAM50 subtypes (Kruskal-Wallis P < 0.001) and declined with advancing age (P = 0.021) and higher T and N stage (Fig. 6D-G; all P < 0.05).

  Multivariate Cox regression confirmed ELF1 as an independent protective factor (HR = 0.70, 95% CI: 0.55–0.90, P = 0.006) after adjusting for age, lymph node status, tumor size, histological grade, and PAM50 subtype (Fig. 6H). Older age, larger tumor size, and Basal-like subtype were also independently associated with worse prognosis.


### ELF1 associates with an immune-active microenvironment and RNA splicing programs
  GSEA against Hallmark gene sets showed that high ELF1 expression drives a distinct molecular signature, specifically enriching for early estrogen response, interferon-alpha signaling, and G2M checkpoint pathways (Fig. 7A, B; all NES P < 0.05). This suggests ELF1 operates at the intersection of hormonal signaling and immune activation.

  Fig. 7ELF1 associates with an immune-active microenvironment and RNA splicing programs. A, B GSEA of Hallmark pathways comparing ELF1-high and ELF1-low groups, displayed as a summary dot plot (A) and representative enrichment curves (B) (all NES P < 0.05). C, D Landscape of 22 immune cell fractions (CIBERSORT) across the GSE96058 cohort (C) and quantitative comparisons between ELF1 groups (D). E Spearman correlation between ELF1 expression and immune cell infiltration; dots are colored by correlation sign (red: positive; blue: negative). F Evaluation of the tumor microenvironment using ESTIMATE scores (Immune, Stromal, and ESTIMATE scores) across ELF1 groups. G Comparison of Immunophenoscore (IPS) identifying the enhanced immunogenicity and potential immunotherapy response in ELF1-high patients. H Differential expression of immune checkpoint genes, showing selective up-regulation of B-cell-related markers in ELF1-high tumors. I Integration of ELF1 with B-cell-specific RNA splicing modules. (*P < 0.05, **P < 0.01, ***P < 0.001, ****P < 0.0001; ns: not significant)

  We then decoded the cellular landscape using CIBERSORT (n = 3,086). The immune composition is complex (Fig. 7C), yet the divergence between groups is most pronounced in the lymphocyte compartments (Fig. 7D). Spearman analysis confirmed a specific affinity for naive B cells (R = 0.130, P < 0.0001) and resting CD4 + memory T cells (R = 0.177, P < 0.0001). Conversely, plasma cells and M0/M1 macrophages were significantly depleted (Fig. 7E). Even after stringent Bonferroni correction, the ELF1–naive B cell axis remains the dominant signal.

  The macro-environment scores provide a broader context. While global ImmuneScores showed only a modest trend (P = 0.28), the Stromal Score was significantly elevated in ELF1-high patients (P < 0.001, Fig. 7F). We suspect this reflects a fundamental shift in the physical architecture of the tumor niche. More importantly, the Immunophenoscore (IPS)—a robust proxy for anti-tumor immunity—was substantially higher in the ELF1-high group (Fig. 7G, P = 2.7e-06). ELF1-high tumors exhibited transcriptomic features suggestive of a relatively immune-active phenotype.

  But what about therapeutic targets? The checkpoint landscape (Fig. 7H) reveals a selective, rather than a blanket, up-regulation. We found that B-cell co-stimulators like CD40LG and CD160 surged (P < 0.001), yet classic targets like CD274 (PD-L1) remained showed no significant difference (P = 0.73). (Of note, this selective induction suggests that ELF1-high tumors might be governed by specialized B-cell-led surveillance rather than broad, non-specific exhaustion.)

  To close the loop on the mechanism, we mapped ELF1 against 455 splicing genes (GO:0008380). The correlation is strikingly uniform across the entire machinery (Fig. 7I). Leading candidates such as ZC3H13 (R = 0.527) and SF3B1 (R = 0.413) show that ELF1 showed coordinated expression patterns with RNA splicing-related molecules. These results dovetail perfectly with our earlier hdWGCNA findings.


### LF1 expression modulation alters B-cell phenotypic features and RNA splicing-associated gene expression in Raji cells
  To preliminarily evaluate the biological relevance of ELF1 expression in B cells, we established ELF1 knockdown (si-ELF1) and overexpression (rh-ELF1) models in the Raji B-cell line. Effective modulation was confirmed at both the mRNA and protein levels by qRT-PCR and western blotting (Fig. 8A). We then assessed the impact of ELF1 expression on B-cell proliferative capacity using the CCK-8 assay. ELF1 silencing modestly reduced proliferative activity relative to the NC group, whereas rh-ELF1 overexpression enhanced cell growth over time; the trend was consistent across independent replicates (Fig. 8B). Flow cytometric analysis of the activation markers CD69 and CD86 revealed that the proportion of CD69⁺CD86⁺ double-positive cells decreased following ELF1 knockdown but increased in the rh-ELF1 group, suggesting that ELF1 expression is associated with B-cell activation marker profiles (Fig. 8C). Given the bioinformatic association between ELF1 and RNA splicing-related transcriptional programs, we further examined the expression of SF3B1 and ZC3H13. Both qRT-PCR and western blot analyses demonstrated that ELF1 knockdown was accompanied by reduced SF3B1 and ZC3H13 expression, whereas ELF1 overexpression produced the opposite trend (Fig. 8D). These findings provide preliminary experimental evidence supporting an association between ELF1 expression and RNA splicing-related molecular features in B cells.

  Fig. 8Experimental validation of ELF1 function and molecular coordination in Raji B cells. A Verification of ELF1 knockdown (si-ELF1) and overexpression (rh-ELF1) efficiency via qRT-PCR and western blot. B CCK-8 assays evaluating the impact of ELF1 modulation on B-cell proliferative activity. C Flow cytometric quantification of B-cell activation markers CD69 and CD86 across experimental groups. D Expression changes of splicing-related molecules (SF3B1 and ZC3H13) following ELF1 perturbation, suggesting an association between ELF1 expression and splicing-related molecules. (*P < 0.05, **P < 0.01, ***P < 0.001,****P < 0.0001; ns: not significant)


### ELF1-modulated B cells are associated with altered breast cancer cell behaviors in a direct co-culture system
  To investigate whether ELF1-associated changes in B-cell states are associated with breast cancer cell behaviors, we established a direct co-culture system using ELF1-modulated B cells and MDA-MB-231 breast cancer cells (Fig. 9A). ELF1 was silenced or overexpressed in two independent B-cell models, Raji and GM12878, followed by direct co-culture with MDA-MB-231 cells at a 1:1 ratio. After 24–48 h of co-culture, non-adherent B cells were removed by gentle washing, and the remaining MDA-MB-231 cells were collected for subsequent functional assays.

  Fig. 9ELF1-modulated B cells influence breast cancer cell malignant phenotypes in a direct co-culture system. A Schematic diagram illustrating the direct co-culture strategy between ELF1-modulated B cells (Raji and GM12878) and MDA-MB-231 breast cancer cells. Following co-culture, B cells were removed and MDA-MB-231 cells were subjected to functional assays. B Representative images and quantitative analysis of colony formation assays in MDA-MB-231 cells after co-culture with control, ELF1-overexpressing, or ELF1-silenced B cells. C, D CCK-8 assays showing the proliferation dynamics of MDA-MB-231 cells following co-culture with ELF1-modulated Raji (C) or GM12878 (D) cells. E Representative images and quantitative analysis of Matrigel-coated Transwell invasion assays showing the invasive ability of MDA-MB-231 cells after interaction with ELF1-modulated B cells

  CCK-8 assays showed that changes in ELF1 expression in B cells were associated with altered MDA-MB-231 cell viability. Compared with control B cells, co-culture with ELF1-silenced Raji or GM12878 cells increased MDA-MB-231 viability, whereas ELF1-overexpressing B cells were associated with reduced viability (Fig. 9C, D). These trends were consistently observed in both independent B-cell models.

  Furthermore, colony formation assays revealed that MDA-MB-231 cells co-cultured with ELF1-deficient B cells displayed increased colony-forming ability, whereas exposure to ELF1-overexpressing B cells reduced colony numbers compared with control conditions (Fig. 9B).

  Consistent with these findings, Transwell invasion assays showed that MDA-MB-231 cells co-cultured with ELF1-knockdown B cells exhibited increased invasive cell numbers, whereas ELF1-overexpressing B cells were associated with reduced invasion in both Raji- and GM12878-based co-culture systems (Fig. 9E).

  Collectively, these findings indicate that ELF1 expression levels in B cells are associated with changes in breast cancer cell proliferation, colony formation, and invasion-related behaviors in a direct co-culture context.


## Discussion
  In this study, we integrated TWAS, single-cell transcriptomics, hdWGCNA, ensemble machine learning, and preliminary in vitro assessment to investigate the potential immunological relevance of ELF1 in breast cancer. Rather than focusing exclusively on tumor epithelial programs, we explored how inherited susceptibility-associated transcriptional signals may be distributed across distinct cellular compartments within the tumor immune microenvironment (TIME). Across multiple gene set scoring approaches, TWAS-derived activity was preferentially enriched in B cells, and ELF1 was consistently prioritized as the core candidate feature across independent machine learning algorithms. We further observed that ELF1 expression was associated with favorable survival outcomes, distinct immune-cell composition patterns, and B-cell activation-associated molecular features. Preliminary functional experiments in Raji cells provided additional evidence supporting a potential relationship between ELF1 expression and B-cell functional states.

  One aspect of the study that we consider particularly important is the integration of germline susceptibility signals with single-cell immune landscapes [7]. Conventional GWAS and TWAS analyses generally rely on bulk tissue measurements, making it difficult to determine which cellular populations actually harbor disease-associated transcriptional activity. By projecting TWAS-derived gene activity onto the GSE176078 single-cell atlas, we observed preferential enrichment of susceptibility-associated transcriptional programs within the B-cell compartment rather than across all major cell populations. This observation does not establish direct causality. However, it raises the possibility that inherited genetic variation may partially influence the baseline functional state of immune populations before tumor progression fully develops [41]. We propose this observation as a potential conceptual framework resembling an “innate immune setpoint” [9]. Although this idea remains speculative, it may provide one explanation for why patients with seemingly similar clinicopathological characteristics can still exhibit markedly different immune phenotypes and clinical outcomes.

  B cells have received increasing attention in breast cancer over recent years, although they remain less extensively studied than T-cell-centered immune programs. Emerging evidence suggests that B cells may contribute to anti-tumor immunity through antigen presentation, cytokine production, antibody secretion, and tertiary lymphoid structure (TLS) formation [12, 13]. In our study, ELF1 expression showed a positive correlation with naive B cells, whereas plasma cells displayed an inverse association. At first glance, this pattern appears somewhat contradictory. One possible interpretation is that ELF1 expression may reflect the presence of B-cell populations that retain the capacity for further functional differentiation—such as naïve or memory B cells—rather than representing terminal plasma-cell commitment. Consistently, ELF1-high tumors may preferentially retain B-cell states associated with naïve or less differentiated phenotypes rather than terminal plasma-cell characteristics. This interpretation remains preliminary. However, it is broadly consistent with the observation that ELF1-high tumors demonstrated features suggestive of a more immunologically active microenvironment, including higher Immunophenoscore values and increased expression of several co-stimulatory immune molecules.

  The relationship between ELF1 and RNA splicing-related pathways also warrants discussion. Our hdWGCNA analyses indicated that HTS-associated B-cell modules were enriched for RNA splicing and ribonucleoprotein-related biological processes. In parallel, ELF1 expression showed coordinated patterns with SF3B1 and ZC3H13, both in bioinformatic analyses and in our preliminary Raji-cell experiments. Following ELF1 knockdown, expression of SF3B1 and ZC3H13 decreased, whereas ELF1 overexpression showed the opposite trend. These findings do not demonstrate that ELF1 directly regulates spliceosome machinery. Still, they support the possibility that ELF1 may participate in transcriptional programs associated with RNA-processing homeostasis in B cells. The nature of this association remains unclear. ELF1 belongs to the ETS family of transcription factors, which typically recognize purine-rich DNA motifs containing a GGAA/T core sequence [42]. Given the DNA-binding properties of ETS family transcription factors, ELF1 may potentially influence the expression of these genes through direct or indirect transcriptional mechanisms [43, 44]. Alternatively, ELF1 may regulate these splicing-related genes indirectly through intermediary transcriptional effectors or through broader chromatin remodeling events [17]. The coordinated changes we observed do not distinguish between these scenarios. Chromatin immunoprecipitation followed by sequencing (ChIP-seq) in ELF1-modulated B cells, together with luciferase reporter assays for candidate promoter regions, will be required to determine whether SF3B1 and ZC3H13 represent direct transcriptional targets of ELF1.

  This observation may be biologically relevant because activated B cells undergo substantial transcriptional remodeling during antigen presentation and antibody production [45, 46]. Efficient RNA processing is likely important for maintaining these transitions [47]. We speculate that alterations in ELF1-associated transcriptional programs may influence the maintenance of activated B-cell states. Supporting this possibility, ELF1 modulation in Raji cells influenced proliferative activity and the expression of activation-associated markers CD69 and CD86. The magnitude of these changes was moderate rather than dramatic, suggesting that ELF1 may represent a regulatory component rather than a dominant determinant of B-cell activation. CD86 is an important co-stimulatory molecule involved in antigen-presenting functions of B cells [48, 49]. Therefore, increased CD86 expression in ELF1-overexpressing B cells suggests that ELF1-associated B-cell states may be accompanied by enhanced antigen-presentation-related features. However, whether these changes directly affect T-cell activation requires further investigation. Given the complexity of immune regulation within the TIME, ELF1 is unlikely to function as a single dominant regulator. Instead, our data support the view that ELF1 represents one component within a broader immune-associated transcriptional network [17, 50]. We acknowledge that Raji cells are derived from a B-cell lymphoma line and may not fully recapitulate the characteristics of primary tumor-infiltrating B cells. Nevertheless, they retain core B-cell molecular programs and provide a commonly used model for studying B-cell biology [51, 52]. In addition to Raji-based analyses, our co-culture experiments using ELF1-modulated B cells and breast cancer cells provided preliminary evidence that ELF1-associated B-cell states are linked to changes in breast cancer cell proliferation, colony formation, and invasion-related behaviors. These findings should be further validated using primary B-cell populations and more physiologically relevant immune interaction models.

  Another notable finding was the prognostic association of ELF1. Using a predefined median-expression cutoff, lower ELF1 expression was associated with poorer overall survival in both GSE96058 and METABRIC cohorts, although the strength of association varied between datasets. Subtype-stratified analyses further suggested that the prognostic relevance of ELF1 may differ across molecular contexts. We interpret these findings cautiously. Because ELF1 expression was closely linked to immune-related transcriptional programs, its prognostic value may partly reflect differences in immune contexture rather than tumor-cell-intrinsic biology alone [53–55]. This interpretation may also help explain previous observations suggesting context-dependent roles of ELF1 in breast cancer cell models. Conventional in vitro systems primarily evaluate tumor-cell intrinsic effects, whereas bulk tumor tissues represent complex interactions among malignant cells, immune populations, and stromal components. Therefore, ELF1 may exert distinct biological associations depending on the cellular context in which it is expressed [17].

  Our immunological analyses further suggested that ELF1 expression was associated with a distinct immune-related transcriptional landscape. ELF1-high tumors exhibited higher immune-related scores and increased expression of several B-cell-associated co-stimulatory molecules, whereas conventional immune checkpoint markers such as CD274 (PD-L1) showed limited differences between groups. These findings suggest that ELF1-associated immune states may reflect aspects of immune organization that are not fully captured by classical T-cell-centered biomarkers alone [56, 57]. However, these observations should not be interpreted as evidence that ELF1 directly predicts immunotherapy response. The current analyses were derived from transcriptomic-based immune estimation and Immunophenoscore (IPS) modeling rather than prospective immunotherapy-treated cohorts. Therefore, the predictive relevance of ELF1 in immunotherapy settings requires validation in independent clinical datasets [39, 58].

  Several limitations should be acknowledged. First, the GTEx reference panel used for TWAS is derived from bulk mammary tissue and therefore cannot completely distinguish epithelial-cell-specific from immune-cell-specific regulatory effects. Future studies incorporating cell-type-resolved eQTL resources will be important for further refining the cellular origin of genetic susceptibility signals. Second, the relatively relaxed TWAS threshold (P < 0.01) may increase the possibility of false-positive candidate genes. However, this strategy was designed as an initial screening approach, and subsequent integration with single-cell localization, hdWGCNA, machine learning prioritization, and independent clinical validation was performed to improve candidate robustness. Third, although single-cell analyses provided cellular resolution for mapping TWAS-associated activity, the present study mainly relied on the GSE176078 cohort. Additional single-cell datasets and spatial transcriptomic cohorts will be required to further validate the cellular distribution and biological relevance of ELF1-associated programs. Fourth, although ELF1 modulation was associated with changes in B-cell activation-related markers and RNA splicing-associated genes, the underlying molecular mechanism remains unresolved. We did not perform direct transcriptional binding assays, such as ChIP-seq or promoter reporter experiments, nor did we investigate ELF1-dependent alternative splicing events. Therefore, the proposed relationship between ELF1 and RNA-processing regulation should be considered a hypothesis requiring further mechanistic validation. Finally, although our additional co-culture experiments using ELF1-modulated B cells and breast cancer cells provided functional evidence supporting the relevance of ELF1-associated B-cell states, these experiments were performed using established B-cell models rather than primary tumor-infiltrating B cells. Future studies using patient-derived B cells, more complex immune co-culture systems, and in vivo models will be necessary to determine whether ELF1 contributes directly to anti-tumor immune regulation in physiological settings.

  In conclusion, our study identified ELF1 as a B-cell-associated prognostic biomarker in breast cancer through an integrated framework combining TWAS, single-cell transcriptomics, machine learning, and experimental validation. Our findings support a potential association between inherited susceptibility-related transcriptional programs and immune functional states within the TIME. Although the precise molecular mechanisms remain to be elucidated, ELF1 may represent a component of B-cell-associated regulatory networks and provides a potential direction for further investigation of immune heterogeneity in breast cancer.


## Supplementary Information
  Supplementary Material 1.

  Supplementary Material 2.

  Supplementary Material 3.

  Supplementary Material 4.

  Supplementary Material 5.

  Supplementary Material 6.

  Supplementary Material 7.

  Supplementary Material 8.

  Supplementary Material 9.

  Supplementary Material 10.

  Supplementary Material 11.

  Supplementary Material 12.

  Supplementary Material 13.

  Supplementary Material 14.

  Supplementary Material 15.

  Supplementary Material 16.

  Supplementary Material 17.

  Supplementary Material 18.

  Supplementary Material 19.

  Supplementary Material 20.

  Supplementary Material 21.

  Supplementary Material 22.

  Supplementary Material 23.

  Supplementary Material 24.

  Supplementary Material 25.

  Supplementary Material 26.

  Supplementary Material 27.

  Supplementary Material 28.


## Acknowledgements
  Not applicable.

  Not applicable.

  Generative AI was used for language editing and code optimization; all content was reviewed by the authors, who retain full responsibility for the manuscript.