## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; full text not provided
- **Shared manuscript claim summary** The authors investigate how intrinsically disordered regions (IDRs) flanking structured DNA-binding domains (DBDs) in three paralogous yeast transcription factors (Msn2, Msn4, Com2) affect DNA binding. Using high-throughput microfluidic assays measuring over 17 million TF–DNA binding energies, they report that IDRs do not alter core motif specificity but modulate binding affinity through two mechanisms: autoinhibition of the DBD by IDRs, and weak, avid binding of di-arginine pairs in the Msn2 IDR to low-complexity homopolymeric DNA. They further claim that neural-network models trained on in vivo ChEC-seq data support a role for this weak binding in genomic localization via intermolecular avidity.
- **Visible evidence base** Abstract text only; no figures, tables, methods, or supplementary materials provided
- **Missing materials affecting confidence** Full text, all figures and tables, experimental protocols, statistical details, model architecture and training details, raw data, and any supplementary information

## Reviewer
- **Overall assessment** The abstract presents a potentially interesting and mechanistically nuanced contribution to the understanding of IDR function in transcription factor DNA binding. The scale of the dataset (over 17 million measurements) is impressive, and the proposed dual mechanism (autoinhibition and independent weak binding) is conceptually appealing. However, the abstract alone provides insufficient detail to evaluate the rigor of the experimental design, the statistical treatment of the large dataset, the validity of the neural-network modeling, or the strength of the in vivo relevance claims. Several key claims, particularly regarding the biological significance of the weak homopolymeric binding, are not adequately supported by the evidence described in the abstract.
- **Who would be interested in the results, and why** Researchers studying transcription factor biology, intrinsically disordered proteins, protein–DNA interactions, gene regulation, and quantitative biophysics. The work may also appeal to computational biologists interested in sequence-based models of protein–DNA binding and to yeast geneticists studying stress-responsive transcription.
- **Major strengths** The study addresses a timely and under-explored question about the role of IDRs in DNA binding. The use of three paralogous TFs with similar DBDs but divergent IDRs is a clever design that enables mechanistic dissection. The large-scale quantitative dataset is a significant resource. The combination of in vitro biophysics with in vivo modeling is a commendable integrative approach.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1 (statistical rigor of the binding measurements), R1-M2 (validation of the neural-network model), R1-M3 (support for the in vivo relevance claim)
- **Assessment against Nature-style criteria** 
  - Originality: The work appears conceptually original in proposing two distinct IDR-mediated mechanisms for modulating DNA binding. However, the abstract does not clearly situate these findings against prior work on IDR-mediated autoinhibition or weak multivalent interactions, so the degree of novelty is difficult to fully assess.
  - Scientific importance: If the claims are fully supported, the findings would be important for understanding how IDRs contribute to TF function beyond simple tethering or regulation. The potential link to genomic localization via weak avidity is intriguing but requires stronger evidence.
  - Interdisciplinary readership: The topic bridges biophysics, molecular biology, and computational biology, and the findings would likely interest readers across these fields. The abstract is written in a way that is largely accessible to a broad scientific audience.
  - Technical soundness: The abstract describes a large-scale experimental approach and a computational model, but the lack of methodological detail prevents assessment of technical soundness. Key questions about data quality, controls, and model validation remain unanswered.
  - Readability for nonspecialists: The abstract is clearly written and the main concepts are explained adequately for a general scientific audience. The distinction between the two mechanisms is presented in an understandable manner.
- **Recommendation posture** Currently not established from the provided evidence. The abstract presents an interesting hypothesis and a large dataset, but the evidence described is insufficient to support the central claims, particularly the in vivo relevance of the weak homopolymeric binding. A full review of the manuscript would be required to determine whether the technical concerns can be resolved.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The authors claim to have quantified over 17,000,000 TF–DNA relative binding energies using high-throughput microfluidic binding assays.
- **Evidence pointer** Abstract, "Using high-throughput microfluidic binding assays, we quantified >17,000,000 TF–DNA relative binding energies"
- **Concern** The abstract provides no information about the experimental design, controls, replicates, or statistical methods used to derive these binding energies. With such a large dataset, the potential for systematic errors, batch effects, or artifacts is substantial. No details are given on how binding energies were normalized, how non-specific binding was accounted for, or how measurement noise was characterized.
- **Why it matters** The central quantitative claims of the paper rest entirely on the reliability of these measurements. Without evidence of reproducibility and appropriate statistical treatment, the reported free-energy penalties and the distinction between the two proposed mechanisms cannot be evaluated.
- **Resolution test** The full text must provide detailed methods for the microfluidic assays, including experimental replicates, controls, data processing pipelines, and statistical analyses. Ideally, the authors should demonstrate reproducibility across independent experiments and provide error estimates for the reported binding energies.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The authors claim that neural-network models trained on in vivo Msn2 binding data (ChEC-seq) reveal similar preferences for clustered homopolymeric sequences.
- **Evidence pointer** Abstract, "Neural-network models trained on in vivo Msn2 binding data (ChEC-seq) reveal similar preferences for clustered homopolymeric sequences"
- **Concern** The abstract does not describe the architecture, training data, feature representation, or validation of the neural-network model. It is unclear how the model was trained, what genomic features were used as input, how the model was evaluated, and whether the model's predictions were validated against independent data. The claim that the model "reveals similar preferences" is vague and does not specify the quantitative agreement between the in vitro and in vivo findings.
- **Why it matters** The in vivo relevance claim is a key part of the paper's significance. If the neural-network model is not properly validated or if the agreement with in vitro data is weak, the biological interpretation of the weak homopolymeric binding would be substantially weakened.
- **Resolution test** The full text must provide a complete description of the neural-network model, including architecture, training and test sets, hyperparameters, and performance metrics. The authors should also show a direct quantitative comparison between model predictions and the in vitro binding data, ideally with statistical significance tests.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Support for claims
- **Claim pointer** The authors claim that the weak binding of di-arginine pairs to low-complexity homopolymeric DNA "impacts genomic localization in cells via intermolecular avidity."
- **Evidence pointer** Abstract, "suggesting this weak binding impacts genomic localization in cells via intermolecular avidity"
- **Concern** The abstract provides no direct evidence that the weak homopolymeric binding observed in vitro actually influences Msn2 localization in cells. The claim is based solely on the neural-network model's predictions, which are themselves not described in sufficient detail. No experimental validation in cells (e.g., mutagenesis of the di-arginine pairs followed by localization assays) is mentioned.
- **Why it matters** This is the most biologically significant claim in the abstract. If it is not supported by direct experimental evidence, the paper's impact is considerably reduced. The use of the word "suggesting" indicates that this is an inference rather than a demonstrated finding, but the abstract does not make clear what evidence would be needed to support it.
- **Resolution test** The full text must include direct experimental evidence linking the di-arginine pairs to genomic localization, such as mutations that disrupt the weak binding and show a corresponding change in ChEC-seq or imaging data. Alternatively, the authors should clearly state that this is a hypothesis requiring further testing, and temper the claim accordingly.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract, description of the two mechanisms
- **Evidence pointer** Abstract, "First, the Msn2 and Msn4 IDRs autoinhibit their cognate DBDs, imposing a uniform free-energy penalty that depends on the combination of DNA-binding domain and IDR. Second, di-arginine pairs within the Msn2 IDR selectively bind low-complexity, homopolymeric DNA"
- **Issue** The abstract states that the autoinhibition imposes a "uniform free-energy penalty" but does not explain what "uniform" means in this context. Does it mean the penalty is the same for all DNA sequences, or that it is constant across the tested conditions? This is ambiguous.
- **Required correction** Clarify the meaning of "uniform" in the context of the free-energy penalty, and specify whether the penalty varies with DNA sequence or binding conditions.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Abstract, description of the DNA libraries
- **Evidence pointer** Abstract, "DNA libraries comprised of systematic substitutions or genomic sequences"
- **Issue** The abstract does not specify the composition or size of the DNA libraries beyond the total number of measurements. It is unclear how many unique DNA sequences were tested and whether the genomic sequences were derived from the yeast genome or from another source.
- **Required Correction** Provide details on the number of unique DNA sequences in each library and the source of the genomic sequences.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract, description of the third TF
- **Evidence pointer** Abstract, "Msn2, Msn4, and Com2"
- **Issue** The abstract states that three TFs were investigated, but the detailed findings focus on Msn2 and Msn4. The role of Com2 in the study is not described, and it is unclear whether Com2 was used as a control or exhibited different behavior.
- **Required Correction** Briefly describe the findings for Com2 or explain why it was included in the study.

## Risk / unsupported claims
- The claim that weak homopolymeric DNA binding "impacts genomic localization in cells via intermolecular avidity" is unsupported by the evidence described in the abstract. No direct cellular experiments are mentioned.
- The claim that the neural-network models "reveal similar preferences" is unsupported because the model details and validation are not provided.
- The quantitative reliability of the 17 million binding energy measurements cannot be assessed without methodological details on controls, replicates, and statistical analysis.
- The generalizability of the findings beyond the three yeast TFs studied is not discussed and cannot be evaluated from the abstract.