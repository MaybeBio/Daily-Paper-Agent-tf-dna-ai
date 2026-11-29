## Review setup
- **Input scope** Full manuscript text including abstract, introduction, results, discussion, materials and methods, and supplementary figure legends
- **Assessment boundary** Scientific validity, technical rigor, and significance of the claims presented; no assessment of editorial fit or formatting
- **Shared manuscript claim summary** The ACDC domains of the ApiAP2 transcription factors AP2-O3 and FD3 mediate protein-protein interactions and contribute to ookinete development in Plasmodium, with computational docking identifying candidate small-molecule ligands targeting these domains
- **Visible evidence base** Results sections describing transgenic parasite generation, phenotypic analyses, pull-down proteomics, transcriptomics, structural predictions, virtual screening, and molecular dynamics simulations; supplementary figures S1-S6 and tables S1-S3 referenced
- **Missing materials affecting confidence** Supplementary figures and tables not provided; raw proteomics data not available for independent assessment; no experimental validation of predicted compound binding; no direct binding assays between AP2-O3 and FD3

## Reviewer
- **Overall assessment** This manuscript addresses a significant gap in understanding the function of ACDC domains in ApiAP2 transcription factors. The genetic experiments in P. yoelii are carefully executed and the phenotypic data are convincing. However, the central claim that ACDC domains mediate protein interactions is supported primarily by pull-down experiments with recombinant domains, and the direct interaction between AP2-O3 and FD3 is not rigorously established. The computational screening component, while interesting, is entirely predictive and lacks experimental validation. The P. falciparum experiments are limited to confirming that ACDC deletion does not affect gametocyte maturation, which is a negative result that does not strengthen the transmission-blocking hypothesis. The manuscript would benefit from direct binding assays, identification of specific interaction partners, and experimental validation of at least one compound.

- **Who would be interested in the results, and why** Researchers studying transcriptional regulation in Plasmodium and related apicomplexans, particularly those focused on stage-specific gene expression and sexual development. The work also has relevance for those interested in protein interaction domains in transcription factors and structure-based drug discovery targeting protein-protein interfaces. The potential translational angle for transmission-blocking interventions would interest malaria drug discovery groups.

- **Major strengths** The genetic approach is rigorous, with proper controls including scarless domain deletion and full knockout comparators. The phenotypic analyses cover multiple developmental stages and include both asexual and sexual stages. The use of a matched negative-control bait (GST-LOTUS) in pull-down experiments is methodologically sound. The cross-species comparison between P. yoelii and P. falciparum adds evolutionary perspective. The computational pipeline from structure prediction to virtual screening to molecular dynamics is comprehensive.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence strength for direct interaction
- **Claim pointer** The manuscript claims that "the AP2-O3 ACDC domain interacts with FD3" and that these proteins "interact in P. yoelii gametocytes"
- **Evidence pointer** Results section "The AP2-O3 ACDC domain interacts with FD3"; Figure 2
- **Concern** The co-immunoprecipitation experiment demonstrates co-enrichment of AP2-O3 with FD3 from gametocyte lysates, but this does not establish direct binding. The pull-down experiments use isolated ACDC domains as baits, which may behave differently from the full-length proteins. The claim of interaction is further weakened by the observation that the FD3 ACDC bait did not recover AP2-O3, suggesting the interaction may be indirect or mediated by other regions of FD3. No direct binding assays (e.g., surface plasmon resonance, isothermal titration calorimetry, or even GST pull-down with purified proteins) are presented.
- **Why it matters** The central mechanistic claim of the paper is that ACDC domains mediate protein interactions. If the interaction between AP2-O3 and FD3 is indirect or requires additional factors, the interpretation of the phenotypic data changes substantially. The title and abstract emphasize this interaction as a key finding, so the evidence must be definitive.
- **Resolution test** Provide direct binding evidence using purified full-length proteins or defined minimal interaction domains. Alternatively, identify the specific interaction partner(s) of each ACDC domain and demonstrate that the phenotypic effects of ACDC deletion correlate with loss of a specific interaction.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Functional significance of ACDC domain
- **Claim pointer** The manuscript claims that ACDC deletion "impaired the gametocyte-to-ookinete transition" and that this supports "a role for ACDC domains in ApiAP2 protein interactions"
- **Evidence pointer** Results sections "Deletion of the AP2-O3 ACDC impairs ookinete development" and "The FD3 ACDC domain supports ookinete development"; Figures 1E and 3E
- **Concern** The phenotypic effect of ACDC deletion is partial, with reduced but not abolished ookinete conversion. The manuscript does not provide a mechanistic link between the observed protein interactions and the ookinete phenotype. It is unclear whether the phenotype results from loss of protein interactions, altered protein stability, changes in DNA binding, or other effects of the domain deletion. The transcriptomic data show overlap between ACDC deletion and full knockout effects, but the interpretation is complicated by the different experimental approaches used for AP2-O3 and FD3.
- **Why it matters** Without a mechanistic connection between the molecular function of the ACDC domain and the developmental phenotype, the significance of the findings remains correlative. The partial phenotype could result from many causes, and the manuscript does not distinguish between them.
- **Resolution test** Demonstrate that the ookinete defect in ACDC deletion mutants is rescued by restoring protein interactions (e.g., by expressing a chimeric protein with a heterologous interaction domain). Alternatively, identify specific transcriptional targets affected by ACDC deletion and show that these changes are due to loss of a specific protein interaction.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Computational predictions without experimental validation
- **Claim pointer** The manuscript claims that virtual screening "prioritizes candidate ligands" and that the top compounds "may disrupt protein interactions mediated by ACDC domains"
- **Evidence pointer** Results section "Structure-guided virtual screening of conserved ACDC domains"; Tables 1 and 2; Figure 7
- **Concern** The virtual screening and molecular dynamics simulations are entirely computational. No experimental validation of compound binding is presented, and the manuscript does not test whether any compound affects ACDC-mediated interactions or parasite development. The predicted binding cavities are based on AlphaFold-style predictions without experimental structural confirmation. The molecular dynamics results are descriptive but do not establish that the compounds would bind in a cellular context.
- **Why it matters** The translational claim of identifying "potential transmission-blocking leads" is premature without any experimental evidence of compound efficacy. The computational results are hypothesis-generating but do not constitute evidence of druggability.
- **Resolution test** Validate at least one compound in a biochemical binding assay (e.g., thermal shift, ITC, or NMR) and test its effect on ACDC-mediated interactions or parasite development. Alternatively, clearly frame the computational results as predictions requiring validation.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Cross-species conservation claims
- **Claim pointer** The manuscript claims that "high sequence and structural conservation, especially for FD3 ACDC domains between Py and Pf, suggests the potential for cross-species ligand binding"
- **Evidence pointer** Results section "Structure-guided virtual screening"; Figure S5
- **Concern** The sequence identity values (58% for AP2-O3, 80% for FD3) are presented without statistical context. More importantly, the functional significance of the P. falciparum experiments is limited. The Pf FD3 ACDC deletion showed no phenotype in gametocyte maturation, which is presented as consistent with the P. yoelii data but actually represents a failure to demonstrate functional conservation. The manuscript does not test whether Pf AP2-O3 or Pf FD3 ACDC domains interact with the same partners as their Py counterparts.
- **Why it matters** The claim of cross-species conservation is used to justify the potential of these domains as drug targets. Without functional evidence in P. falciparum, this claim is speculative.
- **Resolution test** Demonstrate that Pf ACDC domains interact with orthologous partners or show that the Pf FD3 ACDC deletion affects later transmission stages (e.g., ookinete formation, oocyst development) that were not examined.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Ookinete conversion assays
- **Evidence pointer** Figures 1E and 3E
- **Issue** The manuscript states that ACDC deletion caused "significant but partial reduction" in ookinete conversion, but the statistical methods and exact p-values are not reported in the results text. The number of biological replicates and the specific statistical test used are not stated.
- **Required correction** Report the statistical test used, the number of replicates, and exact p-values for all phenotypic comparisons.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Data presentation
- **Affected element** RNA-seq analysis
- **Evidence pointer** Figure 4
- **Issue** The RNA-seq analysis is described in the text, but the figure legends are not provided. It is unclear what the axes represent, what the color coding indicates, and whether the data shown are from individual replicates or pooled samples.
- **Required correction** Provide complete figure legends for all panels in Figure 4, including the number of replicates, the normalization method, and the criteria for calling differentially expressed genes.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Methodological clarity
- **Affected element** Proteomics analysis
- **Evidence pointer** Results section "The AP2-O3 ACDC domain interacts with FD3"; Table S1
- **Issue** The criteria for defining "significantly enriched" proteins in the pull-down experiments are not described in the main text. The threshold for enrichment relative to the GST-LOTUS control is not stated, and the false discovery rate or other statistical controls are not mentioned.
- **Required correction** Describe the statistical criteria for defining enriched proteins, including the fold-change threshold and the statistical test used.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Interpretation of transcriptomic data
- **Affected element** Overlap analysis between ACDC deletion and full knockout
- **Evidence pointer** Figure 4I
- **Issue** The manuscript states that over 80% of genes increased after FD3 ACDC deletion were also higher after AP2-O3 loss, but the significance of this overlap is not assessed. A hypergeometric test or similar statistical approach would strengthen this claim.
- **Required correction** Provide a statistical assessment of the significance of the overlap between gene sets.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Compound selection rationale
- **Affected element** Virtual screening library
- **Evidence pointer** Results section "Structure-guided virtual screening"; Tables 1 and 2
- **Issue** The manuscript states that 283 compounds were screened but does not explain the selection criteria for the seven previously reported ACDC-targeting compounds or the diversity of the TCAMS library subset. The rationale for choosing these specific compounds is unclear.
- **Required correction** Describe the criteria for compound selection and the diversity of the screening library.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Figure quality
- **Affected element** Molecular dynamics results
- **Evidence pointer** Figure 8
- **Issue** The RMSD, RMSF, and radius of gyration plots are described in the text, but the figure itself is not provided. The text states that ligand binding "reduced fluctuations" but does not provide quantitative comparisons between ligand-bound and ligand-free states.
- **Required correction** Provide the figure and include quantitative comparisons (e.g., mean RMSF values with standard deviations) between conditions.

## Risk / unsupported claims
- The claim that AP2-O3 and FD3 "interact" in gametocytes is not supported by direct binding evidence; co-immunoprecipitation demonstrates co-enrichment but not direct interaction
- The claim that ACDC domains "facilitate the formation of a regulatory complex" is speculative and not directly tested
- The claim that the identified compounds are "potential transmission-blocking leads" is unsupported without any experimental validation of compound activity
- The claim of "cross-species ligand binding" potential is speculative given the lack of functional data in P. falciparum
- The statement that ACDC deletion "preserves selected female markers" is based on targeted qRT-PCR of only six genes and does not constitute a comprehensive assessment of the female transcriptome
- The molecular dynamics results are presented as supporting "sustained ligand binding" but the simulation timescales and force field parameters are not described in sufficient detail to assess the reliability of these conclusions