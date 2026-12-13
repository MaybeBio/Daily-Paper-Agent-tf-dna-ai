## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and conclusions as presented in the abstract; no access to methods, figures, tables, or supplementary material
- **Shared manuscript claim summary** The authors propose a structural model for Ikaros dimerization mediated by its C2H2 zinc finger dimerization domain, based on AlphaFold modeling, molecular dynamics simulations, and experimental mutational analysis. They claim that consecutive zinc fingers form a specific monomer fold enabling dimer assembly through beta-sheet and alpha-helix interactions, that key residues are conserved across Ikaros-like dimerization domains, that similar dimerization mechanisms are predicted across the family, and that sequences upstream of the zinc fingers contribute to dimerization in Ikaros but not in distant homologs. They further suggest the model explains how mutations in the dimerization domain may lead to human pathologies.
- **Visible evidence base** Abstract text only; no figures, tables, methods, or numerical results provided
- **Missing materials affecting confidence** Full manuscript, all figures and tables, methods details, simulation parameters, experimental mutation data, conservation analysis details, and any statistical or validation information

## Reviewer
- **Overall assessment** The abstract presents a potentially interesting structural hypothesis for Ikaros dimerization, combining computational prediction with experimental validation. The claim that upstream sequences contribute to dimerization in a lineage-specific manner is notable. However, the abstract provides insufficient detail to evaluate the technical soundness of the modeling, the robustness of the simulations, the quality of the experimental validation, or the strength of the conservation and cross-family predictions. The pathological relevance claim is speculative without specific mutation data. The work may be of interest to structural biologists and researchers studying transcription factor dimerization, but the evidence base as presented is too limited to establish the central claims.
- **Who would be interested in the results, and why** Structural biologists studying zinc finger proteins and transcription factor dimerization mechanisms would be the primary audience. Researchers working on Ikaros family transcription factors in hematopoiesis and neurogenesis would find the structural model relevant to understanding function and disease-associated mutations. Computational biologists interested in AlphaFold-based predictions of protein-protein interactions and their experimental validation may also find the work useful.
- **Major strengths** The combination of computational prediction (AlphaFold, molecular dynamics) with experimental mutational analysis is a sound overall strategy for addressing a structural question. The identification of a potential role for sequences upstream of the zinc fingers in dimerization is a novel observation that could distinguish Ikaros from related proteins. The focus on conserved residues and cross-family predictions gives the work broader relevance beyond a single protein.
- **Major Concerns**  
  - R1-M1  
  - R1-M2  
  - R1-M3  
  - R1-M4
- **Minor Comments**  
  - R1-m1  
  - R1-m2  
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3
- **Assessment against Nature-style criteria** Originality: the proposed mechanism, particularly the involvement of upstream sequences, appears novel, but the abstract does not allow assessment of how distinct this is from prior structural models of zinc finger dimerization. Scientific importance: Ikaros is a key regulator, and a structural model of its dimerization would be valuable, but the abstract does not demonstrate the breadth of functional implications. Interdisciplinary readership: the work bridges computational and experimental structural biology, which could attract a broad audience, but the abstract is written in a way that assumes familiarity with the system. Technical soundness: cannot be evaluated from the abstract alone; no details on simulation convergence, experimental controls, or statistical analysis are provided. Readability for nonspecialists: the abstract is concise but uses domain-specific terminology without sufficient context for a general scientific audience.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness of computational modeling
- **Claim pointer** The authors claim that AlphaFold modeling and molecular dynamics simulations show that residues from consecutive zinc fingers interact to generate a specific monomer fold enabling dimer assembly.
- **Evidence pointer** Abstract only; no methods or figures provided
- **Concern** The abstract provides no information on the confidence of the AlphaFold predictions, the length or convergence of the molecular dynamics simulations, the force field used, or whether multiple independent simulations were performed. Without these details, it is impossible to assess whether the predicted monomer fold and dimer interface are robust or artifacts of the modeling approach.
- **Why it matters** The central structural claims rest entirely on computational predictions. If the simulations are under-sampled or the AlphaFold models are low-confidence in the relevant regions, the proposed dimerization mechanism may not be reliable.
- **Resolution test** Provide AlphaFold confidence metrics (pLDDT, PAE) for the dimerization domain, simulation lengths with convergence analysis, and evidence that the predicted dimer interface is stable across independent simulations.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Experimental validation strength
- **Claim pointer** The authors claim that experimental mutational analysis supports the computational model of monomer folding and dimer association.
- **Evidence pointer** Abstract only; no experimental data provided
- **Concern** The abstract states that mutational analysis was performed but gives no information on which residues were mutated, how many mutants were tested, what assays were used to assess dimerization, or whether the mutations were designed to specifically disrupt the predicted interface. Without this information, the experimental support for the model cannot be evaluated.
- **Why it matters** The experimental validation is the key evidence that the computational predictions are biologically meaningful. If the mutations are few, poorly characterized, or not directly targeted to the predicted interface, the case for the proposed mechanism is weak.
- **Resolution test** Describe the mutant panel, the dimerization assay (e.g., co-immunoprecipitation, size exclusion chromatography, fluorescence), and show that mutations in predicted interface residues specifically reduce dimerization without disrupting monomer folding.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Support for cross-family predictions
- **Claim pointer** The authors claim that similar mechanisms of dimerization are predicted across the Ikaros-like family and that upstream sequences contribute to dimerization in Ikaros but not in distant homologs.
- **Evidence pointer** Abstract only; no alignment or prediction data provided
- **Concern** The abstract asserts conservation of key residues and cross-family predictions without presenting any sequence alignment, phylogenetic analysis, or structural predictions for the homologs mentioned. The claim that upstream sequences are not involved in distant homologs is presented as a negative result with no supporting data.
- **Why it matters** The generality of the proposed mechanism is a major part of the paper's significance. If the conservation analysis is superficial or the cross-family predictions are based on low-confidence models, these claims are not established.
- **Resolution test** Show a multiple sequence alignment with conservation scores for the key residues, present AlphaFold models for Pegasus, Trps1, and Hunchback with confidence metrics, and demonstrate that the upstream sequences in these homologs do not contribute to dimerization experimentally or through clear structural predictions.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Pathological relevance
- **Claim pointer** The authors claim that the structural model provides a better understanding of how some mutations within the Ikaros DD may lead to human pathologies.
- **Evidence pointer** Abstract only; no mutation-disease data provided
- **Concern** The abstract mentions human pathologies but provides no specific examples of disease-associated mutations, no mapping of these mutations onto the structural model, and no functional data linking specific mutations to dimerization defects.
- **Why it matters** The pathological relevance claim is likely to attract clinical interest, but without concrete examples and functional validation, it remains speculative and does not add evidentiary weight to the structural model.
- **Resolution test** List known disease-associated mutations in the Ikaros DD, map them onto the proposed structure, and show experimentally that these mutations disrupt dimerization in a manner consistent with the model.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity of terminology
- **Affected element** Abstract text
- **Evidence pointer** Abstract, first sentence
- **Issue** The term "C2H2 zinc finger (ZF) dimerization domain (DD)" is used without explaining what distinguishes this domain from other zinc finger domains or why it is specifically called a dimerization domain.
- **Required correction** Briefly define the dimerization domain in the context of Ikaros and note its position within the protein.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Specificity of experimental description
- **Affected element** Abstract text
- **Evidence pointer** Abstract, methods sentence
- **Issue** The phrase "experimental mutational analysis" is vague and does not indicate the scale or nature of the experiments.
- **Required correction** Specify the number of mutants and the type of assay used, even briefly, to give readers a sense of the experimental scope.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Precision of cross-family claims
- **Affected element** Abstract text
- **Evidence pointer** Abstract, cross-family sentence
- **Issue** The claim that upstream sequences contribute to dimerization "a feature not predicted for distant homologs" is stated as a definitive finding, but the abstract does not indicate whether this was tested experimentally or only predicted computationally.
- **Required correction** Clarify whether the absence of upstream sequence involvement in homologs is based on computational prediction, experimental data, or both.

## Risk / unsupported claims
- The claim that residues from consecutive zinc fingers generate a specific monomer fold enabling dimer assembly is unsupported without details on model confidence and simulation convergence.
- The claim that experimental mutational analysis supports the model is unsupported without specific mutation and assay data.
- The claim that similar dimerization mechanisms are predicted across the Ikaros-like family is unsupported without alignment or prediction data.
- The claim that upstream sequences contribute to dimerization in Ikaros but not in distant homologs is unsupported without comparative data.
- The claim that the model explains how mutations lead to human pathologies is speculative and unsupported without specific mutation-disease examples.