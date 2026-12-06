## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no methods, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors propose that two bacterial multidrug regulators, RamR and MtrR, serve as generalizable and evolvable scaffolds for small-molecule biosensor engineering. They report profiling responses to over 3,000 pharmaceuticals, benchmarking four computational prediction approaches, mapping mutational space with over 10⁶ variants per regulator, and achieving improved biosensors for 13 chiral drug targets from RamR and 9 steroid or chiral targets from MtrR after a single round of evolution.
- **Visible evidence base** Abstract text only; no experimental details, datasets, computational benchmarks, or variant characterizations are accessible
- **Missing materials affecting confidence** Full manuscript, methods, all figures and tables, supplementary data, computational model details, evolution protocol, and raw or processed datasets

## Reviewer
- **Overall assessment** The abstract presents a compelling and ambitious concept with potentially broad utility in synthetic biology. The scale of profiling and mutational analysis is impressive, and the reported success in generating enantioselective biosensors is notable. However, the abstract alone does not provide sufficient technical detail to evaluate the robustness of the computational benchmarks, the rigor of the evolution outcomes, or the generalizability claims. The case is promising but not yet established from the supplied material.
- **Who would be interested in the results, and why** Researchers in synthetic biology, biosensor engineering, protein engineering, and chemical biology would be interested. The work offers a potential shortcut to biosensor development for diverse small molecules, which is relevant for metabolic engineering, diagnostics, and environmental sensing. The computational benchmarking component may also appeal to those developing machine learning tools for protein-ligand prediction.
- **Major strengths** The concept of using multidrug regulators as scaffolds is novel and addresses a known bottleneck in biosensor development. The scale of chemical profiling and mutational assessment is substantial. The demonstration of enantioselective sensing is a significant advance with practical implications. The use of two complementary scaffolds strengthens the generalizability argument.
- **Major Concerns** The abstract lacks quantitative details on sensor performance, such as dynamic range, limit of detection, or fold improvement. The computational benchmarking is described but not evaluated with any metrics. The mutational mapping is mentioned but no functional outcomes are tied to specific variants. The evolution results are listed but not contextualized against starting sensor properties. The claim of generalizability is supported only by two scaffolds and a limited set of targets.
- **Minor Comments** The abstract would benefit from clarifying how "improved" is defined for sensitivity and selectivity. The distinction between "both enantiomers" and "only one enantiomer" sensors is useful but not explained mechanistically. The choice of 3,000 pharmaceuticals as a representative chemical space is not justified. The relationship between the computational predictions and the evolution outcomes is not stated.
- **Technical failings that need to be addressed before the case is established** No quantitative performance data for the evolved biosensors; no validation of computational predictions against experimental results; no evidence that the mutational mapping informed the evolution strategy; no statistical or reproducibility measures for the evolution outcomes.
- **Assessment against Nature-style criteria** Originality is high, as the scaffold-based approach is a fresh angle on biosensor design. Scientific importance is potentially high, given the broad applicability. Interdisciplinary readership is plausible, spanning protein engineering, computational biology, and synthetic biology. Technical soundness cannot be assessed from the abstract alone. Readability for nonspecialists is adequate, though some terms such as "co-folding" and "learned-embedding space" may require clarification in the full text.
- **Recommendation posture** Supportive if technical concerns are resolved. The concept is attractive, but the abstract does not provide enough evidence to confirm the claims. A full manuscript with detailed methods and results is required to establish the case.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "A single round of evolution identified biosensors that improved in sensitivity and/or selectivity for 13 chiral drug targets from RamR, and 8 steroid targets and 1 chiral drug target from MtrR."
- **Evidence pointer** Abstract only; location not provided
- **Concern** The abstract reports improvements in sensitivity and selectivity but provides no quantitative metrics, such as fold change in response, dynamic range, or selectivity ratios. Without these data, the magnitude and significance of the improvements cannot be evaluated.
- **Why it matters** The core value of the work rests on the claim that these scaffolds yield useful biosensors. If the improvements are marginal or inconsistent, the generalizability claim is weakened.
- **Resolution test** Provide quantitative performance data for representative evolved sensors, including dose-response curves, limits of detection, and selectivity indices, compared to the parental regulators.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** "We benchmarked four classes of computational approaches for predicting compound response from chemical structure: structure-based co-folding, similarity in fingerprint and learned-embedding space, classical supervised learning, and a deep learning model."
- **Evidence pointer** Abstract only; location not provided
- **Concern** The benchmarking is described but no results are given. There is no indication of which approach performed best, how accuracy was measured, or whether any approach was used to guide the evolution experiments.
- **Why it matters** The computational component is a major part of the claimed contribution. Without performance metrics, the utility of these methods for biosensor design is unsubstantiated.
- **Resolution test** Report benchmark metrics such as area under the receiver operating characteristic curve, precision-recall, or correlation coefficients, and clarify whether computational predictions were validated experimentally.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "To map the mutational space available for engineering, we assessed over 10⁶ binding-pocket variants for each regulator and identified the substitutions that disrupt DNA binding."
- **Evidence pointer** Abstract only; location not provided
- **Concern** The abstract states that substitutions disrupting DNA binding were identified, but it does not specify how many substitutions were tolerated, whether this information was used in the evolution, or how the assessment was performed (e.g., experimental or computational).
- **Why it matters** This mapping is presented as a key resource for engineering. Without details on its scope and utility, its contribution to the evolution outcomes is unclear.
- **Resolution test** Describe the method for variant assessment, report the fraction of tolerated substitutions, and show how this map informed the design of the evolved sensors.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Generalizability
- **Claim pointer** "Our methods present RamR and MtrR as two complementary scaffolds for biosensor engineering and establish a route towards a broader panel of promiscuous, highly evolvable scaffolds for chemical-agnostic biosensor design."
- **Evidence pointer** Abstract only; location not provided
- **Concern** The generalizability claim is based on two scaffolds and a limited set of targets. It is not clear whether the success with RamR and MtrR would extend to other multidrug regulators or to chemically distinct target classes.
- **Why it matters** The title and conclusion emphasize generalizability, but the evidence is insufficient to support a broad claim beyond the two tested systems.
- **Resolution test** Provide a rationale for why RamR and MtrR are representative, or include preliminary data on additional scaffolds to support the generalizability claim.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Definition of "improved"
- **Evidence pointer** Abstract; location not provided
- **Issue** The term "improved in sensitivity and/or selectivity" is vague. It is unclear what threshold defines an improvement.
- **Required correction** Define improvement criteria, such as a minimum fold change in half-maximal effective concentration or a selectivity ratio threshold.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Enantioselectivity description
- **Evidence pointer** Abstract; location not provided
- **Issue** The abstract lists enantioselective sensors for both enantiomers of some drugs and only one enantiomer for others, but does not explain the mechanistic basis for this difference.
- **Required correction** Briefly state whether the enantioselectivity arises from binding pocket geometry or from differential stabilization of ligand conformations.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Chemical profiling scope
- **Evidence pointer** Abstract; location not provided
- **Issue** The abstract states "over 3,000 diverse pharmaceuticals" but does not specify the source or selection criteria for this library.
- **Required correction** Describe the library composition and any filtering criteria used to define "diverse."

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Computational method terminology
- **Evidence pointer** Abstract; location not provided
- **Issue** Terms such as "co-folding" and "learned-embedding space" may be unclear to nonspecialist readers.
- **Required correction** Provide brief definitions or examples in the full text to improve accessibility.

## Risk / unsupported claims
- The claim that RamR and MtrR are "broadly binding" is not supported by quantitative binding data in the abstract.
- The claim that the computational benchmarking is useful for biosensor design is unsupported without performance metrics.
- The claim that the mutational mapping is a resource for engineering is unsupported without details on its application.
- The claim of "chemical-agnostic biosensor design" is overstated given the limited number of scaffolds and targets tested.
- The claim of "single round of evolution" success is not contextualized with starting sensor properties or evolution efficiency.