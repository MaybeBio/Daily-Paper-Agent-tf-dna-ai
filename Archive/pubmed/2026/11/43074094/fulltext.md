# Cigarette smoke exposure upregulates peripheral blood mRNA levels of ITGA2B, TIMP1, JAK2, and STAT3 and increases platelet count in rats: implications for the thrombocytosis and ET-related molecular alterations


## Abstract
  To investigate cigarette smoke exposure as an environmental risk factor in Essential Thrombocythemia(ET) and validate key regulated target genes, we integrated peripheral blood transcriptomic data from ET patients with the Comparative Toxicogenomics Database(CTD) to screen for Environmental pollutants(EPs) and target genes. Key genes were identified via protein-protein interaction(PPI) network analysis, and their binding affinities with Nicotine, a component of cigarette smoke, were simulated through molecular docking. An 8-week cigarette smoke exposure model was established in SD rats to monitor dynamic changes in target gene mRNA expression(qRT-PCR) and platelet counts. Bioinformatics analysis identified 558 differentially expressed genes and 17 EPs, highlighting Nicotine and reactive oxygen species(ROS) as crucial factors. Molecular docking revealed strong binding between Nicotine and ITGA2B(-6.7 kcal/mol) and TIMP1(-6.0 kcal/mol). In rats, cigarette smoke exposure significantly upregulated ITGA2B, TIMP1(from week 6, p < 0.05) and JAK2, STAT3(from week 4, p < 0.05), which correlated with increased platelet counts (p = 0.041). Our study demonstrated that cigarette smoke exposure induced platelet proliferation mediated by ITGA2B and TIMP1. Furthermore, the upregulation of JAK2 and STAT3 might be associated with excessive platelet production. These findings suggest that controlling cigarette smoke exposure might be useful in preventing thrombocytosis both in healthy and ET subjects.


## Introduction
  Essential Thrombocythemia (ET) is a chronic myeloproliferative neoplasm (MPN) characterized by uncontrolled megakaryocyte proliferation and persistently elevated peripheral platelet counts. More than half of ET patients harbor the driver mutation JAK2 V617F [1]. Over the past decade, the incidence of ET has risen to 1.5 per 100,000, with a trend toward younger onset (median age decreased to 59 years) [2]. Since over half of patients are asymptomatic, ET is often discovered incidentally during routine check-ups or upon presentation with acute thrombotic events, suggesting that its true incidence may be significantly underestimated.

  Although driver gene mutations are the core force behind ET pathogenesis, the role of environmental factors in disease initiation and progression is garnering increasing attention. Environmental pollutants(EPs), including heavy metals, persistent organic pollutants, pesticides, and microplastics, have been confirmed to participate in the occurrence of various non-communicable diseases and tumors by interfering with cellular physiological functions, modifying hormone receptor signaling, and regulating epigenetics [3–5]. Among numerous environmental exposure factors, cigarette smoke is one of the most widespread and harmful pollutants. As of 2022, the International Agency for Research on Cancer (IARC) has identified 9,582 compounds in tobacco smoke [6]. Nicotine, the most abundant alkaloid in tobacco (accounting for 98%) [7], although not directly classified as a carcinogen, has been confirmed to broadly regulate immune cell function and mediate inflammatory responses [8]. Epidemiological evidence indicates that smoking is significantly associated with increased incidence and mortality of various diseases among Chinese adults [9].

  Existing studies suggest that tobacco exposure may be a significant risk factor for hematologic malignancies [10]. Smoking is not only associated with increased symptom severity and reduced quality of life in MPN patients [11], but the interstrand DNA cross-linking damage caused by reactive oxygen species(ROS), a byproduct of cigarette smoke in the human body, may also exacerbate genomic instability in a genetic background, such as Fanconi anemia [12]. Furthermore, cigarette smoke exposure during embryonic development not only affects fetal development but also increases susceptibility to metabolic diseases [13] and neurocognitive disorders in adulthood [14]. Beyond tobacco, other EPs also exhibit hematotoxicity: occupational exposure to benzene and petroleum derivatives is significantly associated with MPNs; specific occupations (e.g., chefs, waiters) and long-term use of dark hair dyes are listed as potential risk factors for ET [15]. Regarding atmospheric pollutants, PM2.5, nitrogen dioxide, and carbon monoxide are associated with the occurrence of mantle cell lymphoma, Hodgkin lymphoma, and T-cell lymphoma, respectively [16]; exposure to fine particulate matter is even linked to worsened prognosis in multiple myeloma [17] and increased risk of immune thrombocytopenia (ITP) in children [18].

  However, due to the high heterogeneity of hematologic tumor subtypes and the complexity of environmental exposure assessment, the mechanism of action of EPs, particularly cigarette smoke, in ET pathogenesis remains unclear, and its contribution rate may be severely underestimated. Given the continuous rise in global ET incidence, deeply exploring the association between EP exposure and excessive platelet increase is of significant scientific and clinical value for elucidating ET etiology, identifying high-risk populations, and formulating effective prevention strategies.


## Materials and methods

### Sample collection and transcriptomic analysis
  This study included 12 ET patients and 6 healthy controls. Peripheral blood samples were collected in the morning after an overnight fast. All samples were processed under the identical environmental conditions using the same batch of reagents to minimize technical batch effects. When enrolling samples, we strictly matched the demographic characteristics (such as sex, age, etc.) of the case group and the control group.

  Samples were collected using BD PAXgene Blood RNA tubes (PreAnalytiX, Switzerland), incubated at room temperature for 2 h, and then stored at -20 °C until RNA extraction. Total RNA was extracted using the PAXgene Blood miRNA Kit (Qiagen, Germany) strictly according to the manufacturer’s protocol. RNA integrity was evaluated using the Agilent 4200 TapeStation system, with an RNA Integrity Number (RIN) ≥ 7.0 serving as the quality control threshold. Libraries were constructed and sequenced on the Illumina platform, yielding an average sequencing depth of 15 Gb per sample. The Q20 value for clean data across all samples exceeded 97%. Raw reads were filtered for quality, aligned to the human reference genome, and functionally annotated based on the NONCODE and Ensembl databases. Differential expression analysis was performed using the edgeR package in R. To control the False Discovery Rate (FDR), p-values were adjusted using the Benjamini-Hochberg method. Differentially expressed genes (DEGs) were identified based on an adjusted p-value (q-value) ≤ 0.05 and |Fold Change| ≥ 2.

  This study protocol was approved by the Ethics Committee of Xiyuan Hospital, China Academy of Chinese Medical Sciences (Approval No. 2019XLA024-3).


### Screening of ET-related EPs and target genes
  The Comparative Toxicogenomics Database (CTD; http://ctdbase.org/) was queried for chemical pollutants related to ET. To ensure reliability, the following strict screening criteria were applied: (1) Inference Score ≥ 10: This score comprehensively considers the integrity of the chemical-gene-disease evidence chain, experimental type weights, and pathway matching; a score ≥ 10 represents a high-confidence association. (2) Reference Count ≥ 9: To exclude “isolated evidence” supported by a single study, ensuring the association has sufficient academic reproducibility and validation basis. Based on these criteria, EPs highly related to ET and their potential target gene sets were screened.


### Identification of characteristic and key genes
  The intersection of DEGs screened from transcriptomics and target genes of EPs obtained from the CTD database was taken, and a Venn diagram was plotted. The common genes obtained were defined as “ET EP Characteristic Genes.” Furthermore, the STRING database (https://cn.string-db.org/) was utilized to construct a protein-protein interaction (PPI) network of characteristic genes, and the data were imported into Cytoscape software (v3.9.1). Topological structure analysis was performed using the Network Analyzer plugin. Based on Degree value ranking, the top 10 genes were selected as “Hub Genes” in the regulatory network.


### Construction of EPs-key gene-ET interaction network
  The screened hub genes were fed back into the CTD database to reversely query EPs with significant interactions. An “EPs-Key Gene-ET” multi-dimensional interaction network was constructed to intuitively display the potential pathways through which environmental factors affect ET pathogenesis via core gene networks.


### Molecular docking
  For calculating and predicting the direct binding ability of key EPs to proteins encoded by hub genes, molecular docking simulations were performed. Three-dimensional crystal structures of proteins corresponding to key genes were downloaded from the RCSB PDB database (http://www.rcsb.org/), and 3D structures of small molecule pollutants were obtained from the PubChem database (http://pubchem.ncbi.nlm.nih.gov/). Open Babel software (v3.1.1) was used for format conversion (PDB to Mol2) and preprocessing (dehydration, hydrogen addition, charge calculation). Semi-flexible docking was executed using AutoDock Vina software (v1.5.6), with the search space covering the protein active pocket. A binding energy < -5.0 kcal/mol was considered to indicate potential binding activity. “Pollutant-Gene” pairs meeting this criterion were selected as validation targets for subsequent in vivo experiments. Finally, PyMOL software (v1.8) was used to visualize the optimal binding conformations and key amino acid residue interactions.


### Animal experiments and cigarette smoke exposure model construction

#### Experimental materials
  To mimic Nicotine and ROS exposure, rats were exposed to smoke generated by burning commercial cigarettes. Cigarette brand “Hongtashan (Soft Classic 1956)” cigarettes (tar content 10 mg, Nicotine content 1.1 mg, carbon monoxide level 13 mg).


#### Experimental animals and grouping
  Twelve healthy female SD rats (weight 200 ± 20 g) were purchased from Sibefu (Beijing) Biotechnology Co., Ltd. After one week of adaptive breeding (temperature 22 ± 2 °C, humidity 50 ± 10%, 12 h light-dark cycle), rats were randomly divided into a Control group (n = 6) and a Nicotine exposure group (n = 6).

  Throughout the 8-week cigarette smoke exposure period, no mortality was observed in either group. However, compared with the control group, rats in the experimental group exhibited dull fur, slower weight gain, reduced vitality, coughing, sneezing, open-mouth breathing, and ocular redness with discharge. Based on the AVMA Guidelines for the Euthanasia of Animals, all 12 rats were euthanized via intraperitoneal injection of pentobarbital sodium (150 mg/kg) at the end of the experiment to minimize pain and distress. Following administration, the rats were closely monitored, and death was confirmed by the complete cessation of respiration, absence of a heartbeat upon palpation of the precordium, and loss of corneal and pain reflexes.

  This experimental protocol was reviewed and approved by the Animal Ethics Committee of Beijing Bioscience Healing Biological Technology Co., Ltd. (Approval No. MDL-2025-07-03).


#### Cigarette smoke exposure protocol
  Rats in the exposure group were placed in a dedicated dynamic smoke inhalation cabinet (Model: C-260 Semi-Automatic Cigarette Exposure System, Shanghai Yuyan Scientific Instruments Co., Ltd.) for whole-body smoke exposure. The exposure procedure was referenced from previous literature with slight modifications: exposure to cigarette smoke occurred twice daily (9:00 AM and 3:00 PM, 6 h interval), with 5 cigarettes lit each time for 30 min to stabilize smoke concentration in the cabinet. Exposure occurred 5 days a week (Monday to Friday) for 8 consecutive weeks. Rats in the control group were housed under identical environmental conditions but exposed only to filtered clean air.


#### qRT-PCR detection
  At the end of weeks 2, 4, 6, and 8 of exposure, peripheral blood samples (~ 200 µL) were collected from the orbital venous plexus of rats in both groups, immediately added to TRIzol reagent or PAXgene tubes to lyse red blood cells and stabilize RNA. Total RNA was extracted using the Trizol method or specialized kits, and purity (A260/A280 ratio between 1.8 and 2.1) and concentration were detected via NanoDrop. 1 µg of total RNA was reverse-transcribed to synthesize cDNA (using PrimeScript™ RT Reagent Kit). Using Gapdh or β-actin as internal reference genes, specific primers were designed, and amplification was performed on a Real-time PCR instrument using SYBR Green Premix Pro Taq HS qPCR Kit. Reaction program: 95 °C pre-denaturation for 30 s; 95 °C for 5 s, 60 °C for 30 s, for 40 cycles. The relative expression levels of target genes (ITGA2B, TIMP1, JAK2, STAT3) were calculated using the Livak method.

  Primer sequence Target Name  Primer ActinFAAGATGGTGAAGGTCGGTGTRGCTTCCCATTCTCAGCCTTGITGA2BFGGTGCTGACAATGTGTTGGAGCRCTTCTGAGTGCAGACAAGCCTCTIMP1FTCTTGGTTCCCTGGCGTACTCTRGTGAGTGTCACTCTCCAGTTTGCJAK2FGCTACCAGATGGAAACTGTGCGRGCCTCTGTAATGTTGGTGAGATCSTAT3FAGGAGTCTAACAACGGCAGCCTRGTGGTACACCTCAGTCTCGAAG


#### Complete blood count detection
  At baseline (week 0) and the end of weeks 2, 4, 6, and 8, 30–50 µL of peripheral blood (anticoagulated) was collected from rats. Platelet counts (PLT, ×10⁹/L) were detected using an HLIFE HF-3800 automated hematology analyzer. All samples were tested within 2 h of collection.


### Epidemiological survey
  A cross-sectional questionnaire survey was conducted, recruiting diagnosed ET patients and healthy controls (matched 1:1 for sex and age). The questionnaire covered sex, age, education level, subjective economic income, occupation, and detailed history of cigarette smoke exposure. Chi-square tests were used to compare differences in cigarette smoke exposure rates between the two groups to verify epidemiological associations.


### Statistical analysis
  GraphPad Prism 9.4.0 software was used for statistical data analysis. Normality was evaluated using the Shapiro-Wilk test, and normally distributed continuous data were expressed as mean ± standard deviation(x̅ ± s). Homogeneity of variance was assessed using Levene’s test. Comparisons between two groups were performed using independent samples t-tests; comparisons across multiple time points between groups were performed using Two-way repeated measures ANOVA, followed by Bonferroni post-hoc tests. Categorical data were expressed as frequency and percentage, and compared using χ² tests. Exact P-values, effect sizes, and confidence intervals were reported. A p-value < 0.05 was considered statistically significant.


## Results

### Transcriptomic analysis identified 558 ET-specific differentially expressed genes
  To identify differentially expressed genes (DEGs) between ET patients and healthy individuals, peripheral blood transcriptomic profiles were analyzed in 12 ET patients and 6 healthy controls. A total of 558 DEGs were identified, comprising 267 upregulated and 291 downregulated genes (Fig. 1).

  Fig. 1DEGs in ET patients vs. healthy controls. (A) Heatmap of DEGs. Each row represents a gene, and each column represents a sample. Gene expression values were z-score normalized and displayed using a color gradient, where red indicates high expression and green indicates low expression. (B) Volcano plot of DEGs. The x-axis represents log2(fold-change), and the y-axis represents -log10(q-value). Red dots indicate significantly upregulated DEGs, blue dots represent significantly downregulated DEGs, and gray dots denote non-significant genes. (C) Bar chart summarizing the number of DEGs. The red bar indicates the 267 upregulated genes, and the blue bar represents the 291 downregulated genes


### Screening of 17 ET-related EPs and 8,783 potential targets based on high-confidence criteria
  To understand the association between ET and EPs, we queried the CTD for “Essential Thrombocythemia” under the “Chemical” category, which yielded 1,507 candidate EPs. To ensure high confidence and academic reliability, these candidates were filtered using stringent criteria: an Inference Score ≥ 10 and a Reference Count ≥ 9. Subsequently, the corresponding target genes for the retained EPs were retrieved. This screening process identified 17 robustly associated ET-related EPs—including Chelating Agents, Delphinidin, Dimethylnitrosamine, Emodin, Glucosamine, Lipopolysaccharide (E. coli O55:B5), Lycorine, Melittin, Nicotine, Nitazoxanide, Oleic Acid, Palmitic Acid, Platycodin D, Reactive Oxygen Species (ROS), Simvastatin, Spironolactone, and Vanadium Pentoxide (Table 1)—and a total of 8,783 potential target genes (Supplementary Table 1).

  Table 1ET-related EPsChemical NameChemical IDCAS RNInference ScoreReference CountChelating AgentsD00261412.119delphinidinC01718513270-61-620.749DimethylnitrosamineD00412862-75-910.249EmodinD004642518-82-115.4410GlucosamineD0059443416-24-814.289lipopolysaccharide, E coli O55:B5C48219910.229lycorineC015330476-28-810.779MelittenD00855520449-79-012.719NicotineD00953811.649nitazoxanideC04174755981-09-410.789Oleic AcidD019301112-80-114.4810Palmitic AcidD0193081957/10/315.7410platycodin DC10895358479-68-812.459Reactive Oxygen SpeciesD01738216.849SimvastatinD01982179902-63-914.839SpironolactoneD0131481952/1/711.479vanadium pentoxideC0660751314-62-118.789


### Intersection analysis identified 231 characteristic genes and 10 key targets
  To clarify the correlation between ET DEGs and ET EP target genes, we intersected the 558 DEGs (Sect.  3.1) with the 8,783 EP targets (Sect.  3.2). This yielded 231 ET-EP characteristic genes, comprising 118 upregulated and 113 downregulated genes (Fig. 2). A PPI network was then constructed for these 231 genes. Topological analysis using Cytoscape identified the top 10 key genes based on node degree: FN1, THBS1, EGF, COL1A1, COL1A2, VWF, TIMP1, FGF2, ITGA2B, and ITGB3 (Fig. 3).

  Fig. 2Venn diagram of DEGs and ET-related EP target genes. The blue and yellow circles represent upregulated and downregulated DEGs, respectively, while the green circle denotes EP target genes. A total of 231 overlapping genes were identified

  Fig. 3PPI network of the 231 characteristic genes highlighting the top 10 key targets. Node color intensity and proximity to the center correspond to the node degree calculated via the Network Analyzer tool in Cytoscape. The top 10 hub genes are highlighted


### Construction of the “EPs-key gene-ET” interaction network
  To investigate the relationship between EPs and ET, we integrated the 17 ET-related EPs, their 8,783 target genes, and the 10 previously identified key genes to construct an “EPs-Key Gene-ET” network. This intersection analysis aimed to identify which ET-related EPs regulate these key targets. Among the 17 screened pollutants, 15 were found to share at least one of the 10 key genes: Chelating Agents, Dimethylnitrosamine, Emodin, Glucosamine, Lipopolysaccharide (E. coli O55-B5), Lycorine, Melittin, Nicotine, Oleic Acid, Palmitic Acid, Platycodin D, ROS, Simvastatin, Spironolactone, and Vanadium Pentoxide (Fig. 4, Supplementary Table 2). Delphinidin and Nitazoxanide were unrelated to the key genes. These findings suggest that the vast majority of the screened EPs may participate in the pathological process of ET by modulating these core gene networks.

  Fig. 4EPs-key gene-ET interaction network. The light purple nodes on the left represent the 17 ET-related EPs, while the multi-colored nodes in the center denote the 10 key genes. The brown node on the right represents the disease endpoint, ET. EPs are connected to key genes with solid lines; key genes and ET are connected by dashed lines


### Nicotine and ROS emerge as core EPs targeting key genes
  To further elucidate the potential regulatory mechanisms between the 15 identified EPs and the 10 key genes, “Key Gene-EP” networks were constructed. The results revealed that Nicotine and ROS exhibited the most significant connectivity in this network, with their predicted targets covering 8 out of the 10 key genes (Fig. 5).

  Fig. 5Key gene-EP interaction network. Red circles represent key genes. “V”-shaped nodes denote the corresponding EPs. Nicotine and ROS are highlighted and circled in orange, respectively


### Molecular docking predicts high binding affinity between Nicotine and ITGA2B/TIMP1
  To identify the most promising candidates for validation, we evaluated the binding affinity between Nicotine and the key ET-associated genes using molecular docking. Due to the high structural homology observed between ITGA2B/ITGB3 and COL1A1/COL1A2, and to minimize redundancy while focusing on core targets, FN1, COL1A1, VWF, TIMP1, FGF2, and ITGA2B were selected for docking simulations with Nicotine. The results demonstrated that Nicotine exhibited robust binding affinity towards ITGA2B and TIMP1, with binding energies of -6.7 kcal/mol and − 6.0 kcal/mol, respectively (Table 2; Fig. 6). Consequently, ITGA2B and TIMP1 were identified as the primary targets for subsequent in vivo experimental validation.

  Table 2Binding Energies (kcal/mol) of Nicotine docked with Key GenesFN1COL1A1VWFTIMP1FGF2ITGA2B Nicotine -4.6-5.2-5.2-6.0-4.6-6.7

  Fig. 6Molecular Docking of Nicotine with ITGA2B and TIMP1. (A) Nicotine - ITGA2B; (B) Nicotine - TIMP1


### Changes in ITGA2B and TIMP1 mRNA levels under cigarette smoke exposure
  Based on the molecular docking results, we further validated the regulatory effect of Nicotine on the in vivo expression of target genes ITGA2B and TIMP1 using a cigarette smoke exposure model in SD rats. qRT-PCR results revealed that cigarette smoke exposure induced ITGA2B and TIMP1 mRNA expression in a significant time-dependent manner. At 2 weeks of exposure, no significant differences were observed in the peripheral blood expression levels of these two genes between the experimental and control groups (p > 0.05). At 4 weeks, although both genes showed an upward trend, this did not reach statistical significance (p > 0.05). However, at 6 weeks, the mRNA expression levels of ITGA2B and TIMP1 in the experimental group were significantly higher than those in the control group (ITGA2B: 1.75 ± 0.44 vs. 1.04 ± 0.69, t = 2.29, p = 0.04, 95% CI [0.02 ~ 1.40]; TIMP1: 2.43 ± 0.42 vs. 1.07 ± 0.89, p = 0.01, 95% CI [0.46 ~ 2.27], η² = 0.53). This significant overexpression was sustained at 8 weeks (ITGA2B: 3.01 ± 1.83 vs. 1.09 ± 0.46, t = 2.50, p = 0.03, 95% CI [0.20 ~ 3.63]; TIMP1: 11.58 ± 6.12 vs. 1.02 ± 0.22, p < 0.001, 95% CI [4.98 ~ 16.13], η² = 0.64) (Fig. 7). These findings indicate that long-term exposure to cigarette smoke—an environmental pollutant containing Nicotine and ROS—can lead to the upregulation of key ET-related genes, ITGA2B and TIMP1 mRNA.

  Fig. 7Time-dependent effects of cigarette smoke exposure on ITGA2B and TIMP1 mRNA expression in rat peripheral blood (n = 6). Relative expression levels are shown after (A) 2 weeks, (B) 4 weeks, (C) 6 weeks, and (D) 8 weeks of exposure. Data represent the mean relative expression levels of ITGA2B and TIMP1 mRNA in the experimental and control groups. * indicates p < 0.05, ** indicates p < 0.01; ns, not significant, same below


### Changes in JAK2 and STAT3 mRNA levels under cigarette smoke exposure
  Although ITGA2B and TIMP1 were identified as potential targets of cigarette smoke, JAK2 and STAT3 are equally critical given their established roles in ET pathogenesis [1]. Therefore, we evaluated the mRNA expression levels of JAK2 and STAT3 in rat peripheral blood at various exposure time points. Results demonstrated that, similar to ITGA2B and TIMP1, JAK2 and STAT3 exhibited significant time-dependent upregulation. At 2 weeks of exposure, no statistically significant differences were observed between the experimental and control groups (p > 0.05). However, starting from week 4, the mRNA levels of both genes in the experimental group were significantly higher than those in the control group (JAK2: 1.40 ± 0.34 vs. 1.02 ± 0.21, t = 2.34, p = 0.04, 95% CI [0.02 ~ 0.75], η² = 0.35; STAT3: 1.51 ± 0.44 vs. 1.03 ± 0.26, p = 0.04, 95% CI [0.02 ~ 0.94], η² = 0.35). This elevated expression was sustained at 6 weeks (JAK2: 2.47 ± 0.97 vs. 1.06 ± 0.42, t = 3.26, p = 0.01, 95% CI [0.44 ~ 2.36], η² = 0.52; STAT3: 3.01 ± 1.37 vs. 1.07 ± 0.38, p = 0.01, 95% CI [0.64 ~ 3.24], η² = 0.53) and 8 weeks (JAK2: 4.43 ± 3.19 vs. 1.09 ± 0.44, t = 2.54, p = 0.03, 95% CI [0.41 ~ 6.26], η² = 0.39; STAT3: 5.51 ± 2.91 vs. 1.08 ± 0.43, p < 0.001, 95% CI [1.76 ~ 7.10], η² = 0.58) (Fig. 8). These findings suggest that long-term cigarette smoke exposure enhances the mRNA levels of JAK2 and STAT3.

  Fig. 8Time-dependent effects of cigarette smoke exposure on JAK2 and STAT3 mRNA expression in rat peripheral blood (n = 6). Relative expression levels are shown after (A) 2 weeks, (B) 4 weeks, (C) 6 weeks, and (D) 8 weeks of exposure. Data represent the mean relative expression levels of JAK2 and STAT3 mRNA in the experimental and control groups


### Cigarette smoke exposure induces significant increase in rat peripheral platelet counts
  To determine whether cigarette smoke exposure could reproduce the thrombocytosis phenotype in vivo, we dynamically monitored peripheral blood platelet counts in both experimental and control rats. Baseline assessments at week 0 revealed no significant differences between the two groups (p > 0.05), confirming their comparability. With prolonged cigarette smoke exposure, platelet counts in the control group fluctuated less; in contrast, platelet counts in the experimental group exhibited a significant time-dependent upward trend. Statistical analysis indicated that the platelet levels in the experimental group were significantly higher than in the control group at 8 weeks (619 ± 32 vs. 538 ± 50, p = 0.041, 95% CI [-156.56 ~ -4.94]) (Table 3). This finding confirm that long-term cigarette smoke exposure is sufficient to induce a thrombocytosis phenotype in rats, successfully recapitulating one of a key clinical features of ET.

  Table 3Changes in peripheral platelet counts in SD rats under cigarette smoke exposure (x̅ ± s)Exposure time/wPLT/(10^9/L) p CGEG0496 ± 45498 ± 20 0.923 2523 ± 52539 ± 23 0.593 4538 ± 55568 ± 21 0.346 6534 ± 50585 ± 33 0.139 8538 ± 50619 ± 32 0.041* EG: Experimental group; CG: Control group


### Cigarette smoke exposure rate is significantly higher in ET patients than in healthy controls
  A questionnaire survey was conducted to assess cigarette smoke exposure status in 50 ET patients and 50 healthy controls. Cigarette smoke exposure included active smoking and second-hand smoke exposure. The results showed that demographic characteristics, including sex, age, education level, subjective economic income, and occupation, were comparable between the two groups (p > 0.05). However, a significant difference was observed in the rate of cigarette smoke exposure (χ² =4.105, p = 0.034, OR = 2.30, 95% CI [1.03 ~ 5.15]) (Table 4).

  Table 4Cigarette smoke exposure status in ET patients and healthy individualsET patients(n = 50)Healthy group(n = 50) p Sex/[n(%)]Male20(40.00)24(48.00) 0.273 Female30(60.00)26(52.00)Age(x̅ ± s)45.00 ± 14.0143.34 ± 12.66 0.533 Education Level/[n(%)]None12(0.24)8(0.16) 0.354 High school and below11(0.22)8(0.16)Bachelor’s degree or above27(0.54)34(0.68)Subjective Economic Income/[n(%)]Low9(0.18)6(0.12) 0.513 Medium35(0.70)40(0.80)High6(0.12)4(0.08)Occupation/[n(%)]Unemployed(include Student)14(0.28)20(0.40) 0.342 Employee21(0.42)13(0.26)Freelancer4(0.08)6(0.12)Retired11(0.22)11(0.22)Cigarette Smoke Exposure/[n(%)]34(68.0)24(48.0) 0.034*


## Discussion
  Essential thrombocythemia (ET) is a malignant myeloproliferative neoplasm originating from hematopoietic stem cells, with ET-related driver genes mutation and the activation of signaling pathway being the key mechanism underlying its pathogenesis. Its core pathological features include persistently elevated peripheral blood platelet counts, genomic instability, and uncontrolled megakaryocyte proliferation [19]. Our study identified Nicotine and ROS as the factors most strongly associated with ET, and their common source, EPs, is cigarette smoke. By integrating transcriptomics, network toxicology, and in vivo experiments, this study provides that cigarette smoke exposure upregulates key ET-associated molecules (including TIMP1, ITGA2B, JAK2, and STAT3) and increases platelet counts.


### Cigarette smoke upregulates wild-type JAK2 and STAT3 mRNA expression
  JAK2 and STAT3 serve as pivotal effectors within the JAK2/STAT3 signaling pathway, and their aberrant expression is strongly associated with ET. Previous transcriptomic profiling by Rampal R et al. revealed that JAK2 mRNA expression is significantly elevated in the granulocytes of MPN patients, regardless of their driver mutation status [20], suggesting that JAK2 transcriptional upregulation represents a hallmark molecular feature of MPN. Consistent with these findings, our study observed that the mRNA levels of JAK2 and STAT3 in rat peripheral blood were significantly elevated in a time-dependent manner following cigarette smoke exposure. This observation aligns with the report by Arredondo et al., who found that nicotine treatment markedly upregulated both the mRNA and protein levels of STAT3 in rat oral keratinocytes [21]. Additionally, Krafft PR and Wang L demonstrated that nicotine activates cell surface nicotinic acetylcholine receptors (nAChR), which promotes JAK2 phosphorylation and subsequent STAT3 activation [21–23]. Although our study did not directly quantify phosphorylation or total protein abundance, the observed mRNA upregulation of JAK2 and STAT3 confirms that cigarette smoke exposure effectively promotes the transcriptional accumulation of these key molecules, which might provide an adequate substrate pool for potential subsequent changes in pathological mechanisms.


### ITGA2B and TIMP1 are key molecular targets for cigarette smoke-induced platelet increase
  Molecular docking results in this study predicted that Nicotine has significant binding affinity with ITGA2B (-6.7 kcal/mol) and TIMP1 (-6.0 kcal/mol). Furthermore, in vivo experiments confirmed that exposure to cigarette smoke, the primary source of Nicotine, time-dependently upregulates their mRNA expression.

  ITGA2B encodes platelet membrane glycoprotein IIb, a key receptor for platelet aggregation and thrombosis. Its overexpression not only promotes platelet activation and is significantly upregulated in ET but is also associated with megakaryocyte differentiation and maturation [24–27]. TIMP1, as a multifunctional glycoprotein, is highly expressed in the serum of MPN patients and positively correlated with platelet counts [28–30]. It also plays a crucial role in apoptosis and clonal survival, specifically, TIMP1 can activate the JAK2/PI3K/Akt pathway to inhibit apoptosis by binding to the proMMP-9/CD44 complex [31], or protect platelets from clearance by reducing phosphatidylserine externalization [32]. Additionally, TIMP1 has been reported to enhance STAT3 transcription activation [33]. Consistent with their reported, this study observed that exposure to cigarette smoke led to increased mRNA expression of ITGA2B and TIMP1, both of which might be involved in platelet accumulation. However, since we didn’t measure protein phosphorylation levels, the functional significance of these transcription changes still needs further validation.


### Nicotine and ROS: From inducing an inflammatory microenvironment to mediating genomic instability
  The mechanism by which cigarette smoke induces platelet accumulation is likely multidimensional. Pedersen’s “Smoke-MPN-Cancer Cycle” hypothesis suggests that chronic inflammation and impaired immune surveillance caused by smoking provide a survival advantage for clonal expansion [34]. The increase in TIMP1 may exhibit cytokine-like characteristics in specific tissue regions and participate in inflammation [33]. Based on our research findings, this raises a possibility that Nicotine might start by upregulating TIMP1 mRNA expression, contributing to an inflammatory environment that favors platelet aggregation and elevated ET-related molecules, although this still needs to be confirmed at the protein level.

  Moreover, Nicotine may also interfere with DNA synthesis and repair, increasing genomic instability, and promote the survival of damaged cells by upregulating cell cycle proteins and inhibiting checkpoint kinases. Notably, Nicotine exposure can induce the upregulation of nAChR itself [35] and increase the release of platelet-derived extracellular vesicles [36], further amplifying adverse biological effects.

  ROS is another factor identified in this study as being associated with key ET genes and is a major product of cigarette smoke. ROS overload is a well-established mediator of oxidative DNA damage and offers a direct explanation for smoking-associated somatic mutagenesis [37]. Chronic exposure to cigarette smoke generates excessive ROS, overwhelming cellular antioxidant defense mechanisms and inducing DNA damage and erroneous repair, thereby significantly increasing the risk of acquired mutations [38].

  Beyond its role in mutagenesis, ROS acts as a pivotal regulator in the bone marrow microenvironment. As highlighted in the literature, ROS levels are tightly coupled with megakaryocyte proliferation, differentiation, and platelet release [39]. Some studies also indicate that increasing ROS levels may provide a potential therapeutic approach for thrombocytopenia [40]. Furthermore, studies have found that ROS increases STAT3 phosphorylation levels [41], and combined with our findings, this might follow up on the subsequent steps of STAT3 mRNA elevation.

  Although Nicotine signaling is typically associated with inflammation, we posit that Nicotine may promote the “smoldering” phase of clonal evolution by upregulating the transcription of inflammation- and ET-related genes, thereby providing a survival advantage to ROS-damaged cells. This is consistent with the “smoking–myeloproliferative neoplasm–cancer cycle” hypothesis, which suggests that smoking-induced inflammation impairs immune surveillance, facilitating clonal expansion [34]. However, since our study did not assess protein-level pathway activity, this hypothesis requires further validation.

  In summary, the EPs Nicotine and ROS in cigarette smoke may form a coordinated network that actively promotes platelet accumulation.


### Epidemiological evidence and clinical implications
  Our epidemiological analysis revealed that the rate of cigarette smoke exposure among ET patients (68.0%) was significantly higher than that in healthy controls (48.0%) (p = 0.034), with attempts made to minimize the impact of confounding factors. This aligns with reports from large Danish cohort studies and findings by Kroll et al., indicating that smoking is a significant risk factor for MPN and is associated with the JAK2 V617F mutation burden [34, 42, 43]. These results suggest that exposure to cigarette smoke might be an environmental factor linked to higher platelet counts. Thus, strict control of smoke exposure should be considered an integral part of high platelet count management.


### Limitations and prospects
  This study explores how environmental factors promote and exacerbate the ET-like platelet increases, providing important clues regarding the possible role of cigarette smoke in the elevation in platelet levels.

  However, several limitations should be acknowledged. First, the clinical transcriptomics samples did not differentiate between driver gene mutation types, potentially overlooking mutation heterogeneity. Second, animal experiments did not monitor driver gene mutations and lacked mechanistic validation at the protein level, which means we still can not fully confirm the actual activation status of the signaling pathways. Furthermore, without performing bone marrow pathology examinations, megakaryocyte morphology, spleen lesions, platelet function, thrombosis indicators, and bone marrow driver gene mutation status, this animal model can only show the two phenomena related to cigarette smoke exposure—increased platelets and ET molecular changes—but cannot fully reflect the whole picture of ET. Failure to detect cotinine levels in rat serum is also one of the shortcomings. Additionally, the sample size included in the epidemiological survey was relatively small, consequently, certain confounding factors—such as alcohol consumption, obesity and cardiovascular comorbidities—were not fully accounted for, which may limit the statistical power and generalizability of the results.

  Therefore, the associations observed in this study should be regarded as preliminary and exploratory. Large-scale studies with comprehensive data collection are urgently needed in the future to validate these findings.


## Supplementary Information
  Below is the link to the electronic supplementary material.

  Supplementary Material 1

  Supplementary Material 2