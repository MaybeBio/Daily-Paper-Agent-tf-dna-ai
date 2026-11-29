## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and conclusions as presented in the abstract; no full text, figures, tables, or supplementary materials were provided for evaluation
- **Shared manuscript claim summary** The authors report that the ACDC domains of two female-specific ApiAP2 transcription factors, AP2-O3 and FD3, are dispensable for protein stability, nuclear localization, asexual growth, and gametocyte production in *Plasmodium yoelii*, but are required for efficient gametocyte-to-ookinete conversion. They further report that the AP2-O3 ACDC domain interacts with FD3, while the FD3 ACDC domain preferentially self-associates. Transcriptomic analyses show substantial overlap in downstream gene expression changes following deletion of each domain. In *P. falciparum*, FD3 ACDC deletion does not affect female lineage-specific expression, nuclear localization, asexual growth, or gametocyte maturation. Finally, structure-based virtual screening identified candidate compounds targeting the predicted ACDC interaction interface, with molecular dynamics simulations evaluating top hits.
- **Visible evidence base** Abstract text only; no experimental details, statistical analyses, figures, or supplementary data were provided
- **Missing materials affecting confidence** Full text, all figures and tables, detailed methods, statistical reporting, proteomic and transcriptomic datasets, virtual screening parameters, and molecular dynamics simulation details

## Reviewer
- **Overall assessment** The abstract presents a systematic and potentially valuable dissection of ACDC domain function in two *Plasmodium* species, combining genetic deletion, proteomic interaction mapping, transcriptomics, and structure-based drug discovery. The findings are novel and could have implications for understanding ApiAP2 regulation and for transmission-blocking strategies. However, the abstract alone provides insufficient detail to evaluate the rigor of the experimental approaches, the robustness of the phenotypic and interaction data, or the validity of the computational predictions. Several claims, particularly those regarding interaction specificity and the translational relevance of the virtual screening, require careful scrutiny of the full manuscript.
- **Who would be interested in the results, and why** Researchers studying transcriptional regulation in apicomplexan parasites, particularly those focused on ApiAP2 family function and sexual stage development. The work may also interest investigators working on *Plasmodium* transmission biology and those pursuing structure-based drug discovery for transmission-blocking interventions. The cross-species comparison between rodent and human malaria parasites adds relevance for the broader malaria research community.
- **Major strengths** The study addresses a poorly understood domain family within a key transcriptional regulator class, filling a clear knowledge gap. The use of two parasite species strengthens the translational relevance. The combination of genetic, proteomic, transcriptomic, and computational approaches provides a multi-layered investigation. The identification of candidate compounds for experimental follow-up offers a practical path forward.
- **Major Concerns** The abstract does not provide sufficient quantitative detail to assess the magnitude and statistical robustness of the phenotypic effects. The interaction data are described qualitatively without supporting biochemical evidence. The transcriptomic overlap claim lacks specificity regarding the direction and magnitude of changes. The virtual screening and molecular dynamics results are presented without any validation or context regarding their predictive value. The absence of any discussion of potential off-target effects or compensatory mechanisms in the deletion strains is notable.
- **Minor Comments** The abstract would benefit from stating the number of biological replicates and statistical tests used. The term "preferentially associates" is vague and should be quantified. The abstract does not specify how many transcripts were analyzed in the overlap comparison. The criteria for selecting the seven candidate compounds and the highest-priority ligands are not described. The abstract does not mention whether the ACDC domain deletions affect protein interaction partners other than those reported.
- **Technical failings that need to be addressed before the case is established** The abstract does not provide evidence that the ACDC domain deletions specifically disrupt the intended protein interactions without affecting other functions. The transcriptomic overlap analysis requires demonstration that the observed changes are not due to indirect or secondary effects. The virtual screening results need experimental validation or at least a clear statement that they are purely computational predictions.
- **Assessment against Nature-style criteria** Originality: High, as the function of ACDC domains in ApiAP2 proteins has been largely unexplored. Scientific importance: Potentially high, given the central role of ApiAP2 factors in parasite development and the need for transmission-blocking interventions. Interdisciplinary readership: Moderate, as the work bridges parasitology, molecular biology, and computational chemistry, though the primary audience will be malaria researchers. Technical soundness: Cannot be fully assessed from the abstract; the genetic and biochemical approaches are standard, but the computational components require detailed evaluation. Readability for nonspecialists: The abstract is generally clear, though some domain-specific terminology may limit accessibility.
- **Recommendation posture** Supportive if technical concerns are resolved. The conceptual framework and experimental design are promising, but the abstract alone does not provide sufficient evidence to fully establish the claims. A thorough review of the full manuscript is necessary to assess data quality, statistical rigor, and the validity of the computational predictions.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "deletion of these domains impaired the gametocyte-to-ookinete transition, reducing ookinete conversion efficiency"
- **Evidence pointer** Abstract, results section; location not provided
- **Concern** The abstract reports a reduction in ookinete conversion efficiency but provides no quantitative data, such as the magnitude of the reduction, the statistical significance, or the number of independent experiments. Without these details, it is impossible to assess whether the effect is robust and biologically meaningful or marginal and variable.
- **Why it matters** The central phenotypic claim of the study rests on this observation. If the effect size is small or inconsistent, the conclusion that ACDC domains are required for ookinete development would be weakened. Quantitative rigor is essential for establishing the biological significance of the finding.
- **Resolution test** The full manuscript must provide the conversion efficiency values for wild-type and deletion strains, with appropriate statistical tests and replication details. The data should be presented in a figure with clear error bars and significance indicators.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "the AP2-O3 ACDC domain interacts with FD3, while the FD3 ACDC domain preferentially associates with full-length FD3"
- **Evidence pointer** Abstract, proteomic and biochemical studies; location not provided
- **Concern** The interaction claims are stated without any description of the experimental methods used, the quality of the data, or the specificity of the interactions. The term "preferentially associates" is ambiguous and could mean different things depending on the assay. It is unclear whether these interactions were validated by multiple independent methods or whether they represent a single proteomic hit.
- **Why it matters** The proposed role of ACDC domains in mediating protein interactions is a key mechanistic claim. If the interaction data are not robust or are based on a single method, the conclusion that ACDC domains function through specific protein-protein interactions would be premature.
- **Resolution test** The full manuscript must describe the biochemical and proteomic methods in detail, including controls for specificity, and provide quantitative measures of interaction strength. Ideally, the interactions should be validated by at least two independent approaches, such as co-immunoprecipitation and a recombinant binding assay.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "over 80% of transcripts that increased after FD3 ACDC deletion were also higher following AP2-O3 loss"
- **Evidence pointer** Abstract, transcriptomic data; location not provided
- **Concern** The abstract reports a high degree of overlap in transcriptomic changes but does not provide the total number of differentially expressed genes, the criteria for calling a transcript "increased," or the statistical thresholds used. The overlap could be driven by a small number of genes or by a broad but shallow effect. The direction and magnitude of the changes are not described.
- **Why it matters** This overlap is used to support a functional connection between AP2-O3 and FD3. Without a clear description of the transcriptomic analysis, it is difficult to evaluate whether the overlap is biologically meaningful or a statistical artifact.
- **Resolution test** The full manuscript must provide the complete differential expression analysis, including the number of genes changed in each condition, the overlap statistics with appropriate significance testing, and a description of the biological processes affected.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "Seven compounds ranked among the top candidate inhibitors for both domains, and the highest-priority ligand for each domain was further evaluated by molecular dynamics simulations"
- **Evidence pointer** Abstract, virtual screening and molecular dynamics; location not provided
- **Concern** The virtual screening results are presented as a potential translational outcome, but no details are given about the screening methodology, the scoring functions, the structural models used, or the criteria for selecting the top candidates. The molecular dynamics simulations are mentioned but not described in terms of simulation time, force field, or stability metrics.
- **Why it matters** Computational predictions without experimental validation are inherently uncertain. The abstract does not indicate whether these compounds have been tested in any biological assay, and the lack of methodological detail prevents assessment of the reliability of the predictions.
- **Resolution test** The full manuscript must provide a detailed description of the virtual screening protocol, including the protein structures, ligand libraries, and scoring methods. The molecular dynamics results should include stability analyses and binding free energy estimates. Any experimental validation, even preliminary, would substantially strengthen the claim.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract, results description
- **Evidence pointer** Abstract, results section; location not provided
- **Issue** The abstract states that ACDC domain deletion "preserved AP2-O3 and FD3 protein presence and nuclear localization" but does not specify how these were assessed or whether the levels were quantitatively similar to wild-type.
- **Required correction** Provide a brief description of the methods used to assess protein presence and localization, and state whether any quantitative differences were observed.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Abstract, *P. falciparum* results
- **Evidence pointer** Abstract, results section; location not provided
- **Issue** The abstract reports that FD3 ACDC deletion in *P. falciparum* did not affect several phenotypes but does not mention whether ookinete development was assessed in this species.
- **Required correction** Clarify whether ookinete conversion was examined in *P. falciparum* and, if not, state this explicitly as a limitation.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Precision
- **Affected element** Abstract, virtual screening description
- **Evidence pointer** Abstract, virtual screening section; location not provided
- **Issue** The phrase "top candidate inhibitors" is subjective and could be interpreted in multiple ways.
- **Required correction** Define the ranking criteria used to select the seven compounds and the highest-priority ligands.

## Risk / unsupported claims
- The claim that ACDC domains are required for ookinete development is unsupported without quantitative phenotypic data and statistical analysis.
- The interaction specificity between AP2-O3 and FD3 ACDC domains is not established from the abstract alone.
- The transcriptomic overlap claim is not supported without details on the differential expression analysis and overlap statistics.
- The virtual screening results are presented as potentially actionable but are entirely computational and lack any experimental validation or detailed methodological context.
- The translational relevance of the identified compounds as "transmission-blocking leads" is speculative and not supported by any functional data.