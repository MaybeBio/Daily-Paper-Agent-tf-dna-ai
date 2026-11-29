# GBP1 Facilitates Th17 Differentiation via the NOD/NF‐κB Signaling Pathway to Exacerbate the Inflammation of Intestinal Epithelial Cells


## Objective
  Ulcerative colitis (UC) is a long‐term inflammatory condition affecting the bowel. Understanding its causes and finding new treatment targets is crucial.


## Methods
  Using proteomics, bioinformatics, and machine learning, we identified GBP1 and GBP5 as potential pathogenic molecules linked to UC. Furthermore, we evaluated the effects of GBP1 on inflammation in intestinal epithelial cells.


## Results
  Immunohistochemistry showed increased GBP1 and GBP5 expression in UC patients' intestinal tissues compared to healthy controls. The ROC curve demonstrated their diagnostic significance for UC. Western blot analysis revealed that GBP1 and GBP5 overexpression significantly elevated NOD1, NOD2, and p‐RIP2 protein levels, with GBP1 showing a greater increase. Similarly, the NF‐κB luciferase reporter assay indicated that GBP1 or GBP5 overexpression significantly boosted NF‐κB transcriptional activity. ELISA results revealed that GBP1 or GBP5 overexpression significantly raised IL‐6 levels, with GBP1 showing a greater increase. qRT‐PCR showed that while GBP1 or GBP5 overexpression did not alter NOD1 and NOD2 RNA levels, it did elevate IL‐6 RNA levels, especially with GBP1. Co‐immunoprecipitation confirmed interactions between GBP1 and NOD1, and GBP5 and NOD2. Decreasing GBP1 levels reduced IL‐6, TNF‐α, and IL‐17A cytokines, as well as NOD1, NOD2, phosphorylated RIP2, and phosphorylated NF‐κB p65 proteins. Flow cytometry revealed that MC38 cells overexpressing GBP1 significantly raised CD4 + IL17A+ cell levels when co‐cultured with mouse primary CD4+ naïve T cells. ELISA showed elevated IL‐17A in the GBP1 overexpression group supernatant, and qRT‐PCR indicated increased IL‐17A and RORγt mRNA levels in T cells.


## Conclusions
  These findings indicate that GBP1 overexpression may promote Th17 cell differentiation, activate the NOD/NF‐κB pathway and aggravated UC, potentially providing a novel therapeutic target.


## Introduction
  Ulcerative colitis (UC) is a chronic inflammatory disease affecting the colon and rectum, with unclear causes but a significant immune system involvement [1] Disruption of intestinal mucosal balance may contribute to UC [2] Its global incidence is rising, especially among younger people, due to lifestyle changes, increasing the medical burden and highlighting the need for research into its causes and treatments [3].

  Proteomics is a scientific approach to studying numerous proteins in biological systems, offering insights crucial for early disease diagnosis. Recently, it's been widely used in precision medicine, pharmaceuticals, biotechnology, and forensic science [4] In precision medicine, combining proteomics and nanotechnology has advanced disease pattern identification, clarified molecular mechanisms, and aided drug development [5] Proteomics helps identify new targets and understand drug activities. Our research group previously analyzed 14 intestinal mucosa samples (9 UC patients, 5 healthy controls) from Guizhou Provincial People's Hospital, using 5D label‐free proteomics to screen for differentially expressed proteins in UC patients.

  Bioinformatics and machine learning are crucial in modern medical research, offering innovative approaches for disease diagnosis, treatment, and prevention. For instance, in Alzheimer's research [6] combining gene expression analysis and machine learning has helped identify key genes, a method also applied to breast cancer [7] staging and classification.

  Guanylate Binding Protein 1 (GBP1), a member of the GBP family on chromosome 1q22, is primarily expressed in response to interferons and plays a role in antiviral and antibacterial immune responses [8] GBP1 expression is triggered by type 1 and type 2 interferons (including IFN‐λ), interleukin‐1β (IL‐1β), IL‐1α, and tumor necrosis factor‐α (TNF‐α). GBP1 enhances immune response by promoting inflammasome assembly and forms complexes with other GBP proteins to boost antibacterial activity [9, 10]. Its role extends beyond direct viral inhibition to regulating the immune response [11].

  Immune dysfunction is key in UC development, with CD4+ helper T (Th) cells, especially Th17 cells, being vital [12] Th17 cells, identified by transcription factors RORγt and RoRα, are influenced by extracellular signals, transcription factors, RNA, and post‐translational modifications [13, 14]. Their pro‐inflammatory cytokines, such as IL‐17A and IL‐17F, are crucial for defending mucosal and epithelial tissues against extracellular microbes [15, 16]. When immune regulation fails, Th17 cells abnormally proliferate and produce excess pro‐inflammatory cytokines, attracting other inflammatory cells and triggering autoimmune diseases like UC. GBP1 targets intracellular pathogens, causing membrane rupture to release microbial molecules and activate inflammasomes [17] GBP1 also binds to intracellular bacteria surfaces, enhancing inflammasome assembly and activation [18] However, the contribution of GBP1 to the development of intestinal epithelial inflammation remains unclear.

  This study preliminarily identified potential target molecules (GBP1) linked to UC using clinical samples, proteomics, bioinformatics and machine learning. We found that GBP1 was upregulated in the intestinal tissues of UC patients, as shown by the Gene Expression Omnibus (GEO) dataset and clinical samples. Furthermore, evidence suggested that the overexpression of GBP1 promoted Th17 differentiation and increased IL‐6 expression, thereby enhancing NF‐κB activity. Our findings highlight GBP1's crucial role in mediating intestinal epithelial inflammation through the NOD/NF‐κB pathway.


## Materials and Methods

### Human Colon Samples
  Two cohorts of human tissue samples were obtained from Guizhou Provincial People's Hospital in Guiyang, China. The first cohort comprised intestinal inflammatory tissues collected from patients with ulcerative colitis (UC) (n = 9) via endoscopic biopsy, which were subsequently utilized for five‐dimensional (5D) label‐free proteomic analysis. Intestinal tissues from healthy individuals (n = 5) who underwent endoscopy and exhibited no gastrointestinal diseases served as normal controls. The second cohort included paraffin‐embedded intestinal tissues (n = 30 from UC patients and n = 30 from healthy controls) sourced from the Department of Pathology, which were employed for immunohistochemical (IHC) analysis. Relevant clinical data were extracted from clinicopathological records and are presented in Table 1. The Ethics Committee of the Guizhou provincial people's hospital (No.2022‐039) and (No.2024‐154) approved this study protocol, which was conducted in compliance with the 2000 revised version of the Declaration of Helsinki of 1975. This informed consent had been required from the patients.


### 5D Label‐Free Proteomic Analysis
  The primary experimental procedures for 5D label‐free proteomics analysis encompass protein extraction, trypsin digestion, liquid chromatography‐tandem mass spectrometry (LC‐MS/MS) analysis, and subsequent data analysis. The resultant MS/MS data were processed utilizing the timsTOF Pro instrument (Bruker, Bremen, Germany), which was operated in Parallel Accumulation–Serial Fragmentation mode. The database search was conducted using the PaSER2023 software. The proteomics analysis conducted in this study is supported by GeneChem (Shanghai, China). To ensure the statistical consistency of quantitative results from biological or technical replicate samples, in this study, three statistical analysis methods—Pearson's Correlation Coefficient, Principal Component Analysis (PCA), and Dendrogram analysis—were employed to assess the reproducibility of protein quantification.


### Bioinformatics Analysis

#### Expression Matrix Acquisition and Preprocessing
  The transcription dataset associated with UC, identified as GSE224758, was obtained from the Gene Expression Omnibus (GEO) database. Following the exclusion of low‐quality samples, the dataset comprised five control (Ctrl) cases and twelve UC cases. In the self‐testing protein dataset (proteomics), after the removal of outlier samples (specifically UC No. 8 and Ctrl No.3), there were eight UC cases and four control cases.


#### Differential Analysis of Transcriptome and Proteomics Data
  The DESeq. 2 package (version 1.38.3) was employed for differential gene expression analysis. Genes exhibiting an absolute log2 fold change greater than 1 and an adjusted p value less than 0.05 were identified as differentially expressed. Among these, 1972 genes were up‐regulated and 719 were down‐regulated, as visualized by a volcano plot.

  A t‐test was employed for differential analysis of proteomics data, and the false discovery rate (FDR) was utilized to adjust the p‐values. Differential proteins were identified based on an absolute log2 fold change greater than 1 and an FDR less than 0.05, which were visualized using a volcano plot.


### Weighted Gene Co‐Expression Network Analysis (WGCNA)
  WGCNA is a powerful analytical method used to characterize correlation patterns among genes across microarray samples, enabling the identification of modules composed of highly correlated genes. In this study, we utilized the R package ‘WGCNA’ (version 1.72‐5) to perform WGCNA on the GSE224758 dataset, as well as an accompanying proteomics dataset, with the aim of analyzing all genes and proteins. This approach allowed us to classify phenotypes into control and UC groups and to examine modules associated with UC.


### Gene Set Enrichment Analysis (GSEA)
  GSEA was performed for all identified genes using clusterProfiler (4.10.0) and all significantly enriched pathways (q < 0.05) were visualized.


### GO Annotation and KEGG Analysis
  Gene annotation and pathway enrichment analyses were performed as previously described [19] To elucidate the functions of the intersecting genes, Gene Ontology (GO) and Kyoto Encyclopedia of Genes and Genomes (KEGG) enrichment analyses were conducted using the clusterProfiler package (v. 4.10.0). Significant enrichment results were identified based on a p.adjust value of less than 0.05 and a count value greater than 1.


### Protein‐Protein Interaction (PPI) Analysis
  The STRING database was utilized to annotate the intersecting proteins and construct the PPI network. Subsequently, the PPI network was analyzed using the CytoHubba plugin within Cytoscape version 3.9.0. The top ten genes were ranked in descending order based on the Maximal Clique Centrality (MCC) score and identified as hub genes.


### Machine Learning
  We employed machine learning techniques to identify the key genes associated with the aforementioned hub genes. Specifically, the randomForest package was utilized to develop a random forest model, selecting genes with a median MeanDecreaseGini greater than the MeanDecreaseGini as key genes. Subsequently, the LASSO regression regularization method was applied using the glmnet package to identify significant feature genes. Concurrently, the SVM‐RFE algorithm, implemented via the caret package, was used to determine key genes through the recursive elimination of non‐essential features.


### Validation of GBP1 and GBP5 Expression Levels
  The mRNA and protein expression levels of GBP1 and GBP5 in UC were analyzed and visualized utilizing the ggplot2 package, based on datasets GSE224758, GSE75214, and proteomic data.


### Receiver Operating Characteristic (ROC) Analysis
  Utilizing data from the GSE75214 dataset, this study conducted a receiver operating characteristic (ROC) analysis to assess the predictive capacity of GBP1 and GBP5 expression in the diagnosis of UC.


### Immunohistochemical (IHC)
  To evaluate the expression levels of GBP1 and GBP5 proteins in the colon tissues of patients with UC, immunohistochemical analysis was performed. Following the processes of deparaffinization, hydration, antigen retrieval, and serum blocking, the colon tissue sections were incubated overnight at 4°C with primary antibodies against GBP1 (ab119236, Abcam 1:200) and GBP5 (ab313390, Abcam 1:200). Subsequently, goat anti‐mouse horseradish peroxidase (Aspen Pharmacare, Durban, South Africa) was applied to the tissue sections.


### Mouse
  C57BL/6 mice were procured from the Laboratory Animal Center at Kunming Medical University. The mice were maintained under specific pathogen‐free conditions in compliance with the Institutional Animal Care. All procedures were reviewed, approved and carried out according to the Ethics Committee of Guizhou Provincial People's hospital (No.2022‐039). After the final treatment of the experiment, all the mice were euthanized with isoflurane and then sacrificed by cervical dislocation.


### Induction of Colitis
  C57BL/6 mice were exposed to 2.5% DSS (MP Biomedicals) in their drinking water for 7 days to induce colitis. Daily observations focused on body weight, fecal consistency, and blood in the feces and anus. The mice were sacrificed on the eighth day, and their colons were collected for analysis. The terminal part of the colon was fixed in paraformaldehyde, embedded in paraffin, and sectioned for histological staining, while the rest was frozen for Western blot. Colonic injury was scored as previously described [20].


### Cell Culture and Flow Cytometry Analysis
  MC38 cell line (FH0644) was purchased from the FuHeng biology science and technology Co. Ltd., (Shanghai, china). MC38 cells were culture in DMEM supplemented with 10% fetal bovine serum (FBS; Gibco, Waltham, MA, USA). Spleen were collected from C57BL/6 mice and homogenized through a 70‐μm filter. CD4 + T cells were enriched using a MagniSortTM mouse CD4 + T‐cell kit (Thermo Fisher, 8804‐6821‐74) according to the manufacturer's protocol.

  Subsequent to isolation, CD4+ naïve T cells were sorted via fluorescence‐activated cell sorting (FACS). These naïve CD4 + T cells were cultured in RPMI 1640 medium, supplemented with 1% L‐glutamine, 1% HEPES, 1% penicillin‐streptomycin, 1% sodium pyruvate, gentamicin, 0.05 mM 2‐mercaptoethanol, and 10% fetal bovine serum (FBS). The cells were incubated in a humidified atmosphere at 37°C. Following this, the CD4 + T cells were cultured on IgG‐coated plates in the presence of anti‐CD3 (Abcam, ab135372) and anti‐CD28 antibodies (Abcam, ab243228), a neutralizing anti‐IL‐4 antibody (Abcam, ab225638), recombinant mouse TGF‐beta 1 protein (Abcam, ab208466), and IFN‐gamma polyclonal antibody (Proteintech, 15365‐1‐AP) for 96 h. Flow cytometry and cell sorting were conducted using a FACSAria flow cytometer (BD Biosciences). The data are presented as the absolute number of cells per milligram of tissue and were analyzed using FlowJo software. Experiments were performed with a minimum of three biological replicates.


### Cell Transfection
  Transfections with overexpressing plasmid pcDNA3.1‐GBP1 (OE‐GBP1) and pcDNA3.1‐GBP5 (OE‐GBP5) (Hanheng Biotechnology Co. Ltd., Shanghai, China) were performed using Lipofectamine 3000 following the manufacturer's instructions.

  The siRNA were purchased from Sangon Biotech (Shanghai, China) including the siRNA targeting the human GBP1 gene (si‐GBP1) and nontargeting siRNAs (si‐NC). The siRNA‐GBP1‐1 sequences were: sense 5′ GAACUCCGGUGAGCAGUUG −3′, siRNA‐GBP1‐2: GCAGCAAAUAGAGCAUUGG, siRNA‐GBP1‐3: GAGUUAAUGGCAGAGCAAC, siRNA‐NC:GAAGAGCCUCAGUCGGUUG. After transfection, the cells were utilized for subsequent experiments within a time frame of 24–72 h.


### Protein Preparation and Western Blot Analysis
  Western blot analysis was conducted in accordance with previously established protocols [21] After electrophoresis, proteins were transferred to polyvinylidene fluoride membranes and blocked, following which, membranes were incubated for 12 h at 4°C with the following antibodies: including RIP2 (ab8428, Abcam), Phospho‐RIP2 (Ser176) (PA5‐11849, Thermofisher), NOD1(ab215726, Abcam), NOD2 (MA1‐16611, Thermofisher), GBP1 (15303‐1‐AP, proteintech), GBP5 (ab313390, Abcam), and Actin (ab179467, Abcam). Experiments were performed with a minimum of three biological replicates.


### RNA Extraction and Real‐Time PCR
  RNA preparation and qRT‐PCR were performed as previously described [21] Relative expression levels or fold changes were determined using the ΔΔCt method. The primer sequences utilized in this study are:GBP1:F‐CCCAGTGTGCCTCATCAAGAA, R‐GCTACGACCACCACAGGATTTT; GBP5:F‐CAGACCTATTTGAACGCCAAAGA, R‐TGCCTTGATTCTATCAGCCTCT；NOD1: F‐GAAGGCACCCCATTGGGTT, R‐AATCTCTGCATCTTCGGCTGA; NOD2:F‐CAGGTCTCCGAGAGGGTACTG, R‐GCTACGGATGAGCCAAATGAAG； IL‐6: F‐CTGCAAGAGACTTCCATCCAG, R‐AGTGGTATAGACAGGTCTGTTGG; IL‐17A: F‐TCAGCGTGTCCAAACACTGAG, R‐CGCCAAGGGAGTTAAAGACTT；RORγt:F‐CGCGGAGCAGACACACTTA, R‐CCCTGGACCTCTGTTTTGGC.


### Co‐Immunoprecipitation Assays
  Co‐immunoprecipitation was conducted using the Pierce™ Classic Magnetic IP/Co‐IP Kit (Thermo Fisher −26149). MC38 cells were lysed in SDS buffer on ice for 30 min, and supernatants were obtained by centrifugation at 4°C and 14,000 × g for 15 min. The protein lysates were incubated overnight at 4°C with anti‐GBP1, anti‐NOD1, anti‐NOD2, and anti‐GBP5 antibodies. The mixtures were then incubated with protein A/G beads at 4°C for 2 h. Beads were collected by centrifugation at 3000 × g for 2 min and washed five times with IP wash buffer. SDS loading buffer was added, and samples were denatured at 95°C for 8–10 min. Supernatants were either stored at −80°C or immediately analyzed by Western blot. Experiments were performed with a minimum of three biological replicates.


### NF‐κB Luciferase Reporter Gene Assay
  To assess relative NF‐κB activity, an NF‐κB luciferase reporter assay was employed. In this procedure, cells were seeded in a 24‐well plate and cultured to achieve a confluency of 70%–80%. Upon adherence, the cells were co‐transfected with 500 ng of NF‐κB luciferase reporter gene constructs (Beyotime, China) and 50 ng of Renilla luciferase (Beyotime, China), the latter serving as a control to normalize transfection efficiency. Following a 24‐h transfection period, the cells were subjected to treatment with OE‐GBP1 and OE‐GBP5 or an equivalent volume of PBS. Subsequently, the cells were incubated for an additional 24 h, after which cell lysates were analyzed using a dual luciferase reporter assay kit (RG027, Beyotime, China). Experiments were performed with a minimum of three biological replicates.


### Enzyme‐Linked Immunosorbent Assay
  MC38 cells were transfected with OE‐GBP1 and OE‐GBP5, and the concentration of IL‐6 in the culture supernatant was quantified using an ELISA assay. GBP1‐overexpressing MC38 cells were co‐cultured with primary CD4+ naïve T cells, and the concentration of IL‐17A in the culture supernatant was similarly determined using an ELISA assay. The supernatant was stored at −80°C for subsequent analyses. IL‐17A and TNF‐α levels were quantified using the Mouse ELISA Kit (EK0431, FEK0527, Boster Biological Technology Ltd., Wuhan, China) in accordance with the manufacturer's instructions. Optical densities were measured at 450 nm using a microplate reader following the addition of the stop solution.


### Statistical Analysis
  Statistical analyses were conducted utilizing R software version 3.6.1 and GraphPad Prism version 7 (GraphPad Software Inc., San Diego, CA, USA). Each experiment was performed a minimum of three times. Quantitative data are expressed as mean ± SEM. Comparative analyses were executed using one‐way ANOVA and Student's t‐tests. Statistical significance was determined at a threshold of p < 0.05, with significance levels denoted as follows: *p < 0.05, **p < 0.01, ***p < 0.001, and ****p < 0.0001.


## Results

### Proteomic Analysis Revealed Proteins With Differential Expression in UC
  In this study, alterations in protein expression within colonic tissue biopsies from both healthy individuals and patients with UC were analyzed using 5D label‐free proteomic techniques. The quantitative findings suggest that the protein quality is high and the total quantity is adequate. The results from SDS‐PAGE demonstrate clear protein bands, facilitating subsequent experimental procedures (Supporting Information S1: Figure S1A). The graph depicting the dynamic distribution range of proteins illustrates the ordered sequence of protein signal intensities in the UC sample group, following a log10 transformation. It also highlights the top 10 proteins exhibiting the highest and lowest signal intensities (Supporting Information S1: Figure S1B). Pearson's correlation coefficient (Supporting Information S1: Figure S1C), principal component analysis (Supporting Information S1: Figure S1D), and cluster dendrogram analysis (Supporting Information S1: Figure S1E) collectively confirm that the reproducibility of protein quantification in this experiment aligns with statistical standards. The list of the top 10 deferentially expressed protein was shown in the Table 2. The flowchart of the research process in this study is shown in Figure 1.


#### Screening of UC‐Related DEGs and Proteins and GSEA Analysis
  Upon analyzing the data from GSE224758, a total of 2691 DEGs were identified, comprising 1972 upregulated and 719 downregulated genes, through a comparative analysis of UC colon tissues and control colon tissues. A volcano plot was generated to visually represent the upregulated and downregulated DEGs (Figure 2A). Similarly, the proteomic data analysis revealed 684 differentially expressed proteins, with 432 proteins being upregulated and 252 downregulated (Figure 2B). GSEA analysis indicated that the differentially expressed proteins might be linked to the IL‐17 signaling pathway, inflammatory bowel disease, rheumatoid arthritis, leishmaniasis, and viral protein interactions with cytokine pathways (Figure 2C).


#### Screening of UC‐Related Genes and Proteins From WGCNA
  The WGCNA package was employed to analyze all UC‐related DEGs from dataset GSE224758. Associations between clinical traits and gene modules were determined by examining the correlations between these modules and the clinical traits. The tan module exhibited the highest correlation with UC (r = 0.62, p = 0.008), resulting in the identification of 469 genes (Figure 2D). Similarly, the WGCNA package was utilized to analyze all UC‐related proteins, categorizing phenotypes into control and UC groups, and identifying modules associated with UC. Subsequent analyses were conducted using a soft threshold of 14. The blue module demonstrated the highest correlation with UC (r = 0.89, P = 1E‐04), leading to the identification of 873 genes (Figure 2E).


#### Enrichment Analysis of Intersection Genes and Proteins
  A total of 210 intersecting genes were identified following the intersection of DEGs with UC‐related genes obtained from WGCNA (GSE224758) (Figure 2F, left). To elucidate the functional roles of these intersecting genes, KEGG enrichment analysis revealed the top 20 KEGG pathways, which include cytokine‐cytokine receptor interaction, epstein‐barr virus infection, tuberculosis, NOD‐like receptor signaling pathway, phagosome, coronavirus disease (COVID‐19), leishmaniasis, toxoplasmosis, influenza A, chemokine signaling pathway, antigen processing and presentation, lipid and atherosclerosis, viral protein interaction with cytokine and cytokine receptor, c‐type lectin receptor signaling pathway, cell adhesion molecules, Inflammatory bowel disease, pertussis, PD‐L1 expression and PD‐1 checkpoint pathway in cancer, and Th17 cell differentiation (Figure 2F, right).

  Subsequently, 371 intersection proteins were identified by intersecting the differential proteins with the UC‐related proteins derived from WGCNA (Figure 2G, left). To elucidate the functions of these intersection proteins, KEGG enrichment analysis was conducted. The top 20 KEGG pathways identified were oxidative phosphorylation, diabetic cardiomyopathy, thermogenesis, non‐alcoholic fatty liver disease, prion disease, chemical carcinogenesis involving reactive oxygen species, Parkinson's disease, amyotrophic lateral sclerosis, Huntington's disease, carbon metabolism, pathways of neurodegeneration encompassing multiple diseases, degradation of valine, leucine, and isoleucine, Alzheimer's disease, the citrate cycle (TCA cycle), Coronavirus disease (COVID‐19), pyruvate metabolism, cardiac muscle contraction, glyoxylate and dicarboxylate metabolism, 2‐oxocarboxylic acid metabolism, and the NOD‐like receptor signaling pathway (Figure 2G, right).

  Following the intersection of genes and proteins associated with UC, 15 common intersecting gene‐protein entities were identified (Figure 2H, left). Analysis of the KEGG pathways indicates that these intersecting gene‐protein entities may play a role in the pathogenesis of UC through their involvement in the NOD‐like receptor signaling pathway (Figure 2H, right).


#### Protein‐Protein Interaction (PPI) Analysis of Common Intersection Proteins
  The STRING database was utilized to annotate the above 15 intersecting proteins and construct the PPI network. Subsequently, the PPI network was analyzed using CytoHubba. The top 10 genes, identified based on descending MCC scores, were designated as hub genes:STAT1(score:82), GBP5(score:74), GBP1(score:74), SAMD9L(score:54), PARP14(score:30), IFITM3(score:26), IDO1(score:26), WARS1(score:24), RNF213(score:6) and NAMPT (score:3) (Supporting Information S1: Figure S2, Table 3).


#### Screening of UC‐Related Candidate Genes
  We employed machine learning techniques to identify the candidate genes associated with the aforementioned hub genes. Subsequently, we utilized the regularization approach of LASSO regression, implemented via the glmnet package, to identify significant feature genes. Concurrently, the SVM‐RFE algorithm from the caret package was applied to perform recursive elimination of non‐essential features, thereby isolating candidate genes (Figure 3A–C). The candidate genes identified by these three models were intersected, resulting in the identification of GBP1 and GBP5 (Figure 3D).


#### GBP1 and GBP5 Were Highly Expressed in UC
  The data from GSE224758, along with our proteomic analysis, indicate that both mRNA and protein expression levels of GBP1 and GBP5 are significantly upregulated in UC (Figure 3E,F). Additionally, the dataset GSE75214 corroborates these findings, demonstrating elevated mRNA expression of GBP1 and GBP5 in UC patients (Figure 4A). In our samples, IHC results further support these findings, revealing that GBP1 and GBP5 are overexpressed in UC patients, which is consistent with the aforementioned results (Figure 4C,D). Furthermore, ROC curve analysis suggests that both GBP1 (AUC = 0.990) and GBP5 (AUC = 0.873) may serve as diagnostic biomarkers for UC (Figure 4B).


#### Overexpression of GBP1 and GBP5 Upregulated the NOD/NF‐kB Signaling
  Our previous KEGG analysis suggested that GBP1 and GBP5 are implicated in the pathogenesis of UC through the NOD‐like receptor signaling pathway. Consequently, we overexpressed GBP1 and GBP5 in the intestinal epithelial cells of mice to examine alterations in the expression of downstream molecules within the NOD signaling pathway. Western blot analysis revealed that the overexpression of GBP1 did not influence the protein level of GBP5, nor did the overexpression of GBP5 affect the protein level of GBP1. Notably, the overexpression of both GBP1 and GBP5 led to a significant increase in the protein levels of NOD1, NOD2, and phosphorylated RIP2, with the GBP1 overexpression group exhibiting even higher levels (Figure 5A).

  To evaluate the influence of GBP1 and GBP5 on the transcriptional activity of NF‐κB, we employed a luciferase reporter assay. The findings indicated that the overexpression of GBP1 or GBP5 significantly enhanced NF‐κB transcriptional activity, with the GBP1 overexpression group exhibiting a notably higher level (Figure 5B). Furthermore, ELISA results demonstrated that the overexpression of GBP1 or GBP5 markedly elevated IL‐6 levels, with a more pronounced increase observed in the GBP1 overexpression group (Figure 5C). RT‐qPCR analysis revealed that while the overexpression of GBP1 or GBP5 did not alter the RNA levels of NOD1 and NOD2, it did result in an increased RNA level of IL‐6, with the GBP1 overexpression group showing a greater elevation (Figure 5D). To investigate potential interactions between GBP1, GBP5, and NOD1/NOD2, we conducted a co‐immunoprecipitation assay. The results demonstrated that GBP1 interacts with both NOD1 and NOD2, and similarly, GBP5 binds to NOD1 and NOD2 (Figure 5E).


#### Knocking Down of GBP1 Reduces Inflammation in Intestinal Epithelial Cells
  To elucidate the role of GBP1 in promoting UC, we examined the effects of GBP1 knockdown on colitis. Mice treated with dextran sulfate sodium (DSS) exhibited significant weight loss (Figure 6A), increased disease activity index (Figure 6B), cecal edema (Figure 6C), colon shortening (Figure 6D), and reduced histological scores (Figure 6E,F). Western blot analysis demonstrated elevated GBP1 protein levels in DSS‐induced colitis (Figure 6G). Furthermore, MC38 cells were transfected with GBP1‐targeting siRNA (si‐GBP1) or non‐targeting siRNA (si‐NC). The knockdown of GBP1 resulted in decreased levels of pro‐inflammatory cytokines IL‐6 TNF‐α, and IL‐17A (Figure 7A–C). Western blot analysis further revealed that GBP1 protein levels were increased in lipopolysaccharide (LPS)‐induced MC38 cells, and downregulation of GBP1 led to reduced protein expression of NOD1, NOD2, phosphorylated RIP2, and phosphorylated NF‐κB p65. These findings suggest that GBP1 knockdown could inhibit inflammation in colon epithelial cells through the NOD/NF‐κB signaling pathway (Figure 7D).


#### Overexpression of GBP1 Promotes Th17 Differentiation
  To investigate the potential role of GBP1 in promoting Th17 differentiation, we conducted co‐culture experiments using the mouse colon epithelial cell line MC38 engineered to overexpress GBP1, alongside mouse primary CD4+ naïve T cells. Our findings indicated a significant increase in the proportion of CD4 + IL17A+ cells following GBP1 overexpression (Figure 8A). ELISA results further corroborated these findings, revealing a marked elevation in IL‐17A levels within the culture supernatant of the GBP1‐overexpressing group (Figure 8B). Additionally, RT‐qPCR analysis demonstrated that co‐culture of the GBP1‐overexpressing MC38 cells with mouse primary CD4+ naïve T cells resulted in a significant upregulation of IL‐17A and RORγt mRNA levels in the T cells (Figure 8C).


## Discussions
  Ulcerative colitis (UC) is a challenging disease lacking specific treatments. Identifying target molecules for precise therapy is crucial. Using bioinformatics and machine learning, we identified GBP1 and GBP5 as key target molecules.

  Guanylate binding proteins (GBPs) are large GTPases induced by cytokines. Human guanylate binding protein‐1 (hGBP1) is a farnesylated GTPase activated by the immunomodulatory cytokine interferon‐γ [22] Researches indicate that GBP1 is key in inflammatory pyroptosis, and inhibiting it can reduce pyroptosis effects [23, 24, 25]. Inhibiting GBP5 can improve collagen‐induced arthritis in mice by affecting the NLRP3 signaling pathway [26] while profiling colonic mucosal response to fecal microbiota transplantation reveals GBP5's harmful role in colitis [27] This study found that GBP1 and GBP5 are highly expressed in the intestinal mucosa of UC patients based on GSE224758 and our proteomics data. Analysis of the GSE75214 dataset confirmed their upregulation. Immunohistochemistry further validated these findings in clinical samples, suggesting GBP1 and GBP5 might have a promoting effect on intestinal inflammation and server as a potential UC diagnostic marker.

  GSEA analysis indicates that GBP1 may affect UC development through the NOD receptor signaling pathway by interacting with pathogens to regulate NOD1 and NOD2 receptors. This insight supports further functional studies. Previous research indicates that GBP1 boosts its antibacterial activity through synergy with other GBP family members, forming supramolecular complexes [10] Our initial task is to assess if GBP1 and GBP5 influence each other's expression in intestinal epithelial cells. Western blot analysis showed that overexpressing GBP1 and GBP5 in MC38 cells did not impact each other's expression, suggesting minimal interaction. However, overexpression of GBP1 or GBP5 significantly elevated NOD1, NOD2, and p‐RIP2 protein levels, with GBP1 having a more pronounced effect. Additionally, overexpressing GBP1 or GBP5 significantly enhanced NF‐κB activity, with GBP1 having a greater effect. The results show that GBP1 and GBP5 both enhance intestinal inflammation via NOD/NF‐κB, with GBP1 having a stronger impact. To determine if GBP1 and GBP5 interact with NOD1 and NOD2, we performed an immunoprecipitation experiment. The results showed interactions between GBP1 and NOD1/NOD2, and GBP5 and NOD1/NOD2, indicating GBP1's involvement in intestinal inflammation development via the NOD/NF‐κB pathway. This suggests that GBP1 and GBP5 play a role in intestinal inflammation through the NOD/NF‐κB pathway, aligning with previous GSEA analysis. Drawing upon prior literature, we initially select GBP1 for subsequent functional verification. The study further revealed that DSS‐induced colitis resulted in increased GBP1 protein levels. The knockdown of GBP1 caused a decline in pro‐inflammatory cytokines and reduced protein expression associated with the NOD/NF‐κB pathway.

  CD4+ helper T (Th) cells play a crucial role in colonic inflammation. Immune dysregulation leads to excessive proliferation of Th17 cells, which produce pro‐inflammatory cytokines and cause autoimmune diseases like UC [28, 29]. To investigate how GBP1 affects NOD/NF‐κB, we co‐cultured intestinal epithelial cells MC38 with overexpressed GBP1 and mouse CD4+ naive T cells. After 4 days, flow cytometry showed an increased proportion of Th17 cells, and ELISA confirmed significantly elevated IL‐17A levels in the GBP1 overexpression group. In the MC38 mouse colon epithelial cell line overexpressing GBP1, qRT‐PCR results showed increased mRNA levels of IL‐17A and RORγt in T cells after co‐culture with mouse primary CD4+ naive T cells. This suggests that GBP1 could boost IL‐6 gene expression and other pro‐inflammatory genes. The secreted IL‐6 then interacts with IL‐6 receptors on nearby T cells, working with other cytokines like TGF‐β to drive naive T cell differentiation into the Th17 lineage. In differentiated Th17 cells, IL‐6 boosts activation and effector functions, leading to the production of IL‐17 and other pro‐inflammatory factors. This triggers an inflammatory cycle affecting intestinal epithelial and immune cells, ultimately impairing the intestinal barrier. This damage may activate stress responses in epithelial cells, maintaining high GBP1 levels. Our findings indicate that increasing GBP1 expression could promote Th17 differentiation and exacerbate colonic cell injury.

  In conclusion, we provide evidence that GBP1 exacerbates the development of colonic cell injury by facilitating Th17 differentiation via NOD/NF‐κB pathway activation. GBP1 might represent a promising therapeutic target for UC.


## Author Contributions
  Qian Yang: conceptualization, funding acquisition, writing – original draft. Peng Zhang: funding acquisition, data curation. Kunqiao Hong: writing – review and editing, software. Zhifang Zhao: methodology, validation, funding acquisition. Fang Yan: funding acquisition, data curation. Yu Li: resources, project administration. Zhong Zhu: investigation, formal analysis. Pengshuang Shi: resources, investigation. Dejun Cui: supervision.


## Ethics Statement
  This study was performed in accordance with the ethical guidelines and the Notification of the Result for Ethical Approval for Research Involving Animals was obtained from the Laboratory Animal Welfare and Ethics Committee (2022‐039) and (No. 2024‐154).


## Conflicts of Interest
  The authors declare no conflicts of interest.


## Supporting information

## Data Availability Statement
  The original contributions presented in the study are included in the article/Supporting Information; further inquiries can be directed to the corresponding author/s.


## Acknowledgments
  This research was supported by the Guizhou Provincial Science and Technology Projects (QKHJC‐ZK (2022)−264), gzwjrs2024‐005, QKHJC‐ZK (2023)−207, gzwkj2025‐268 and Z.K. (2024)−455. We thank Home for Researchers (www.home-for-researchers.com) and (https://www.helixlife.cn/) for optimizing the figures.