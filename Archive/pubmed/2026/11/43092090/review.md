## Review setup
- **Input scope** Full manuscript text (Abstract, Introduction, Results, Discussion, Materials and Methods, Conclusions)
- **Assessment boundary** Scientific content, methodological rigor, evidence consistency, and interpretational validity as presented in the supplied text
- **Shared manuscript claim summary** The authors propose a candidate regulatory axis linking gut microbiota (specifically Eubacterium rectale) to butyrate production and subsequent AP-1 (JUN/FOS) transcriptional activity in esophageal squamous cell carcinoma (ESCC), based on integrative multi-omics analysis including transcriptomics, Mendelian randomization, database mining, and computational structural biology
- **Visible evidence base** Two public transcriptomic datasets (GSE161533, GSE264503), MR analysis using Dutch Microbiome Project and ESCC GWAS data, gutMDisorder and gutMGene database queries, molecular docking and 100 ns molecular dynamics simulations
- **Missing materials affecting confidence** Supplementary tables (S1–S10) referenced but not provided; figure contents not fully described; no experimental validation data; no details on GWAS ancestry harmonization beyond a brief statement; no information on sensitivity analyses for the single-SNP MR result

## Reviewer
- **Overall assessment** This manuscript presents a hypothesis-generating integrative analysis that combines transcriptomic, genetic association, database, and computational structural evidence to propose a gut microbiota–butyrate–AP-1 axis in ESCC. The analytical workflow is logical and the authors are appropriately cautious in framing the findings as candidate and exploratory. However, the evidence chain contains several weak links: the MR associations are nominal only and do not survive multiple testing correction; the database-driven prioritization of E. rectale and butyrate depends on limited coverage; and the molecular docking and dynamics simulations, while technically executed, do not establish biological relevance. The manuscript is well written and the methods are described in sufficient detail for reproducibility, but the overall claim remains speculative and would benefit from experimental validation or at least a more rigorous sensitivity framework.
- **Who would be interested in the results, and why** Researchers studying the gut microbiota–cancer axis, particularly those interested in esophageal squamous cell carcinoma, short-chain fatty acid signaling, and transcription factor regulation in the tumor microenvironment. The integrative methodology may also interest methodologists working on multi-omics data integration and Mendelian randomization applications in cancer research.
- **Major strengths** 1) The study addresses a clinically relevant and under-explored question regarding gut microbial metabolites and ESCC transcriptional regulation. 2) The analytical pipeline is transparent and reproducible, with clear descriptions of thresholds, software versions, and statistical methods. 3) The authors appropriately acknowledge limitations and avoid overstating causal claims. 4) The use of two independent transcriptomic datasets with concordant TF activity inference strengthens the transcriptional component of the analysis. 5) The integration of multiple evidence types (genetic, transcriptomic, database, structural) is methodologically ambitious and provides a template for similar hypothesis-generating studies.
- **Major Concerns**  
  - R1-M1  
  - R1-M2  
  - R1-M3  
  - R1-M4  
  - R1-M5  
- **Minor Comments**  
  - R1-m1  
  - R1-m2  
  - R1-m3  
  - R1-m4  
  - R1-m5  
- **Technical failings that need to be addressed before the case is established** R1-M1 (MR multiple testing), R1-M2 (database coverage bias), R1-M3 (docking/simulation biological relevance), R1-M4 (ancestry mismatch in MR)
- **Assessment against Nature-style criteria**  
  **Originality** The conceptual framing of a gut microbiota–butyrate–AP-1 axis in ESCC is novel, although individual components (microbiota alterations in ESCC, AP-1 activity in cancer, butyrate signaling) have been studied separately. The integrative approach is creative but does not introduce fundamentally new biological concepts.  
  **Scientific importance** The question is of moderate to high importance given the global burden of ESCC and the growing interest in microbiota–cancer interactions. However, the evidence presented is hypothesis-generating rather than definitive, limiting immediate translational impact.  
  **Interdisciplinary readership** The manuscript bridges microbiology, cancer biology, bioinformatics, and computational structural biology, which could attract a broad readership. However, the technical depth in each area may limit accessibility for non-specialists.  
  **Technical soundness** The methods are generally appropriate and well described, but the MR analysis has a critical multiple testing issue, and the database-driven prioritization is vulnerable to coverage bias. The molecular dynamics simulation is technically sound but its biological interpretation is overextended.  
  **Readability for nonspecialists** The manuscript is clearly written with logical flow, but the methods section assumes familiarity with MR, TF activity inference, and molecular dynamics terminology. The abstract is accessible, but the results section may be challenging for readers without bioinformatics background.
- **Recommendation posture** Supportive if technical concerns are resolved, particularly the MR multiple testing issue and the biological relevance of the docking/simulation results. Currently not established from the provided evidence as a definitive regulatory axis, but acceptable as a hypothesis-generating framework with appropriate caveats.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Statistical rigor  
- **Claim pointer** "Seven microbial traits showed nominal associations with ESCC, but none passed FDR correction" (Abstract and Section 2.2)  
- **Evidence pointer** Section 2.2, Supplementary Tables S5 and S6  
- **Concern** The MR analysis identified seven microbial traits with nominal p-values between 0.010 and 0.049, but none survived multiple testing correction. The authors proceed to use these nominal associations as the basis for downstream prioritization and network construction. This is a critical methodological weakness because the entire microbiota component of the proposed axis rests on associations that are statistically indistinguishable from chance after correction. The authors acknowledge this in the text but do not provide a clear justification for why nominal associations are sufficient for hypothesis generation in this context, nor do they present a sensitivity analysis that would strengthen confidence in these specific taxa.  
- **Why it matters** The central claim of a gut microbiota–butyrate–AP-1 axis depends on the validity of the microbial associations. If these associations are false positives, the entire downstream analysis (E. rectale prioritization, butyrate focus, network construction) loses its foundation. The manuscript would be substantially strengthened by a more rigorous approach, such as a pre-specified hypothesis for E. rectale based on prior literature, or a Bayesian framework that incorporates prior probabilities.  
- **Resolution test** The authors should either (a) provide a clear biological or statistical rationale for why nominal associations are acceptable for hypothesis generation, (b) present a sensitivity analysis using a more lenient but defensible threshold (e.g., FDR < 0.2) and show that the key taxa remain, or (c) reframe the manuscript to explicitly state that the microbial component is purely exploratory and does not contribute to the central claim.

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Evidence chain integrity  
- **Claim pointer** "Database integration prioritized Eubacterium rectale and butyrate; metabolite-target intersection identified JUN and FOS" (Abstract and Section 2.3)  
- **Evidence pointer** Section 2.3, Supplementary Table S10  
- **Concern** The prioritization of E. rectale and butyrate relies entirely on database coverage in gutMDisorder and gutMGene. The authors state that "only Eubacterium rectale had species-level metabolite information available" among the candidate taxa. This is a coverage artifact, not a biological signal. The fact that E. rectale happens to have metabolite data in a database does not mean it is more likely to be causally related to ESCC than other taxa without such data. Similarly, the identification of JUN and FOS as butyrate targets depends on what is curated in gutMGene, which may be incomplete or biased toward well-studied targets.  
- **Why it matters** The proposed axis is built on a chain of evidence where each link depends on the previous one. If the database-driven prioritization is arbitrary (i.e., determined by data availability rather than biological relevance), the resulting axis is not a discovery but an artifact of database coverage. This undermines the claim that the study "suggests" a candidate axis, as the suggestion is not grounded in independent biological evidence.  
- **Resolution test** The authors should either (a) demonstrate that the database prioritization is robust to alternative databases or manual literature curation, (b) provide independent evidence (e.g., published experimental data) that E. rectale and butyrate are relevant to ESCC, or (c) explicitly acknowledge that the database-driven prioritization is a limitation and that the axis is one of many possible configurations.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Interpretational validity  
- **Claim pointer** "Molecular docking and molecular dynamics simulations supported a relatively stable, energetically favorable interaction of butyrate at the AP-1–DNA interface" (Abstract and Section 2.4)  
- **Evidence pointer** Section 2.4, Figure 4  
- **Concern** The molecular docking and dynamics simulations are presented as supporting evidence for the proposed axis, but the biological relevance of these computational results is unclear. A docking score of −4.4 kcal/mol is weak (typically, scores below −7 kcal/mol are considered meaningful for drug-like molecules), and the binding free energy of −25.15 kcal/mol from MM/PBSA is not directly comparable to experimental binding affinities. The simulation shows that butyrate can occupy a site at the AP-1–DNA interface, but this does not demonstrate that butyrate binding has any functional consequence on AP-1 transcriptional activity. The authors do not discuss whether the binding site overlaps with DNA contact residues in a way that would plausibly affect DNA binding, nor do they compare the binding mode with known AP-1 inhibitors or cofactors.  
- **Why it matters** The structural simulations are the only evidence that directly links butyrate to AP-1 function. If these results are not biologically meaningful, the proposed axis loses its mechanistic plausibility. The authors should either temper their claims about the structural evidence or provide additional analysis (e.g., comparison with known AP-1 binding partners, mutational analysis of the binding site, or free energy perturbation) to strengthen the case.  
- **Resolution test** The authors should either (a) provide a more detailed analysis of the binding mode and its potential functional implications, (b) compare the docking score and binding free energy with known protein–ligand interactions to contextualize the results, or (c) explicitly state that the structural simulations are purely speculative and do not constitute evidence for a functional interaction.

- **Concern ID** R1-M4  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Population validity  
- **Claim pointer** "Bidirectional two-sample Mendelian randomization (MR) evaluated associations between gut microbial traits and ESCC" (Abstract and Section 2.2)  
- **Evidence pointer** Section 2.2, Section 4.3  
- **Concern** The MR analysis uses gut microbiota GWAS data from the Dutch Microbiome Project (European participants) and ESCC outcome data from a GWAS combining African and Chinese populations. This ancestry mismatch is acknowledged in the text but is a fundamental problem for causal inference. Genetic instruments identified in European populations may not be valid in African or Chinese populations due to differences in allele frequencies, linkage disequilibrium patterns, and gene–environment interactions. The authors do not discuss how this mismatch might bias the results, nor do they present any sensitivity analyses (e.g., using ancestry-matched instruments or stratified analyses) to address this issue.  
- **Why it matters** The MR results are a key component of the proposed axis. If the instruments are invalid due to ancestry mismatch, the causal estimates are unreliable, and the entire microbial component of the axis is called into question. The authors should either use ancestry-matched data, present a formal analysis of instrument validity across populations, or explicitly state that the MR results are not generalizable and should be interpreted with extreme caution.  
- **Resolution test** The authors should either (a) repeat the MR analysis using ancestry-matched GWAS data, (b) provide a formal assessment of instrument validity (e.g., F-statistics, pleiotropy tests) stratified by ancestry, or (c) downgrade the MR results to a purely exploratory finding with no causal interpretation.

- **Concern ID** R1-M5  
- **Severity** Major  
- **Blocking** No  
- **Axis** Completeness of evidence  
- **Claim pointer** "These findings support a candidate E. rectale–butyrate–JUN/FOS–AP-1 axis in ESCC" (Abstract and Section 5)  
- **Evidence pointer** Entire manuscript  
- **Concern** The manuscript presents a purely computational and database-driven analysis with no experimental validation. While the authors acknowledge this limitation, the conclusion that the findings "support" a candidate axis is overstated. The evidence chain is entirely correlational and in silico, and each link (microbiota association, metabolite production, target identification, structural binding) is based on indirect or computational evidence. The authors do not provide any experimental data (e.g., butyrate treatment of ESCC cells, knockdown of E. rectale in animal models, measurement of butyrate levels in patient samples) that would strengthen the claim.  
- **Why it matters** The term "support" implies a degree of evidential weight that is not justified by the data presented. The manuscript would be more accurate if it stated that the analysis "generates a hypothesis" rather than "supports a candidate axis." This distinction is important for readers who may be misled into thinking that the axis has empirical backing.  
- **Resolution test** The authors should either (a) add at least one experimental validation (e.g., butyrate treatment of ESCC cell lines and measurement of AP-1 target gene expression), or (b) revise the language throughout the manuscript to clearly state that the findings are hypothesis-generating and not supportive of a functional axis.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Clarity  
- **Affected element** Abstract  
- **Evidence pointer** Abstract  
- **Issue** The abstract states "Seven microbial traits showed nominal associations with ESCC, but none passed FDR correction" but does not specify which traits these are. This is important information for readers assessing the relevance of the findings.  
- **Required correction** Include the names of the seven microbial traits in the abstract or refer to the relevant supplementary table.

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Methodological transparency  
- **Affected element** Section 4.3  
- **Evidence pointer** Section 4.3  
- **Issue** The MR analysis uses a p-value threshold of 5 × 10⁻⁸ for instrument selection, but for taxa without eligible instruments at this threshold, a more lenient threshold of 1 × 10⁻⁵ is used. The authors do not specify how many of the seven significant traits were identified using the lenient threshold.  
- **Required correction** State explicitly which of the seven traits were instrumented using the lenient threshold and discuss the implications for instrument strength and validity.

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Interpretational caution  
- **Affected element** Section 3 (Discussion)  
- **Evidence pointer** Section 3  
- **Issue** The discussion cites colorectal and murine studies as biological context for the proposed axis but does not clearly distinguish between evidence from ESCC and evidence from other cancer types or model systems.  
- **Required correction** Add a sentence clarifying that the cited studies are from other tissues or model systems and that their relevance to ESCC is speculative.

- **Concern ID** R1-m4  
- **Severity** Minor  
- **Axis** Figure quality  
- **Affected element** Figure 4  
- **Evidence pointer** Section 2.4, Figure 4  
- **Issue** The text describes hydrogen bonding interactions and binding free energy values, but the figure is not provided in the manuscript text. It is unclear whether the figure clearly shows the binding site and key interactions.  
- **Required correction** Ensure that Figure 4 includes clear labels for the binding site, hydrogen bonds, and key residues, and that the figure legend explains all panels.

- **Concern ID** R1-m5  
- **Severity** Minor  
- **Axis** Language precision  
- **Affected element** Section 2.2  
- **Evidence pointer** Section 2.2  
- **Issue** The phrase "taxonomically concordant microbial pairs" is used to describe the overlap between MR results and gutMDisorder. This is somewhat ambiguous because the MR results are at the genus or species level, while gutMDisorder may use different taxonomic levels.  
- **Required correction** Clarify the taxonomic levels used in each source and how concordance was determined.

## Risk / unsupported claims
- The claim that "database integration prioritized Eubacterium rectale and butyrate" is not supported by independent evidence; it is an artifact of database coverage in gutMDisorder and gutMGene.
- The molecular docking and dynamics simulations are presented as supporting evidence for a functional interaction between butyrate and AP-1, but the biological relevance of these computational results is not established.
- The MR results are based on ancestry-mismatched GWAS data (European exposure, African/Chinese outcome), and the authors do not provide a formal assessment of instrument validity across populations.
- The statement that the findings "support a candidate E. rectale–butyrate–JUN/FOS–AP-1 axis" is overstated given the purely computational and correlational nature of the evidence.
- The claim that "TF activity inference using CollecTRI and ULM revealed high consistency between GSE161533 and GSE264503" is based on Spearman correlation values, but the significance of these correlations is not reported.
- The statement that "conformational changes during the simulation indicate no appreciable structural expansion or unfolding" is based on mean RMSD and Rg values, but the thresholds for "appreciable" are not defined.