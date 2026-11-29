## Review setup

- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract, assessed against the stated methodology and results
- **Shared manuscript claim summary** The authors report that combining sequential enzymatic glycan remodeling, composition-resolved variable-temperature native mass spectrometry (vT-nMS), glycosylation analyses, and molecular modelling reveals how specific glycan features, particularly core α1–6 fucosylation and antennary fucosylation, differentially modulate warfarin binding to the F1 and S variants of human α1-acid glycoprotein (AGP), with effects on affinity and thermodynamic signatures that are variant-dependent and influenced by glycan orientation near the binding site.
- **Visible evidence base** Abstract text only; no figures, tables, methods details, or supplementary materials provided
- **Missing materials affecting confidence** Full manuscript, all figures and tables, experimental methods, simulation details, statistical analyses, and supplementary data

## Reviewer

- **Overall assessment** The abstract presents a technically sophisticated and potentially valuable application of composition-resolved vT-nMS to dissect glycan-specific effects on ligand binding in a heterogeneous glycoprotein system. The findings are plausible and the methodological approach is innovative. However, the abstract alone provides insufficient detail to evaluate the robustness of the thermodynamic measurements, the assignment of glycan compositions, the statistical treatment of the data, or the molecular simulation results. The claim that specific glycan features differentially modulate binding is interesting but requires the full evidence base to be assessed rigorously.
- **Who would be interested in the results, and why** Researchers in glycobiology, biophysical chemistry, and structural biology would be interested in the demonstration of composition-resolved vT-nMS for dissecting functional heterogeneity in glycoprotein populations. Those working on drug–protein interactions, particularly involving glycosylated therapeutic targets or serum proteins such as AGP, would find the warfarin binding data relevant. The integration of experimental and computational approaches may also appeal to those developing multiscale models of glycoprotein behavior.
- **Major strengths** The study addresses a genuinely difficult problem, namely resolving glycan-specific contributions to ligand binding within heterogeneous glycoprotein populations. The combination of enzymatic remodeling, vT-nMS, and molecular modelling is well suited to this question. The observation that core fucosylation and antennary fucosylation have distinct and variant-dependent thermodynamic effects is a meaningful advance. The use of thermodynamic signatures rather than affinity alone to interpret binding effects is a strength.
- **Major Concerns** The abstract reports a large number of specific findings, but the evidence base is not visible. Key concerns include the assignment of glycan compositions to individual mass spectral peaks, the precision and accuracy of the affinity and thermodynamic measurements, the statistical significance of the reported differences, and the basis for the molecular simulation conclusions. The claim that bisecting GlcNAc-containing compositions showed no warfarin complexes is striking and requires careful validation. The abstract does not state how many replicates were performed, how errors were propagated, or how the simulations were validated against experimental data.
- **Minor Comments** The abstract is dense and would benefit from a clearer statement of the key novelty relative to prior work on AGP–warfarin interactions. The phrase "partly obscured by comparatively small changes in affinity" is vague and could be quantified. The relationship between the simulation results and the experimental thermodynamic data is stated only qualitatively.
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3, R1-M4
- **Assessment against Nature-style criteria** Originality is high, as the application of composition-resolved vT-nMS to glycan-specific ligand binding appears novel. Scientific importance is potentially substantial for glycobiology and drug development, but the significance depends on the robustness of the thermodynamic assignments. Interdisciplinary readership is plausible, spanning chemistry, biology, and biophysics. Technical soundness cannot be fully assessed from the abstract alone, but the methodological design is reasonable. Readability for nonspecialists is moderate, as the abstract assumes familiarity with glycosylation terminology and native mass spectrometry.
- **Recommendation posture** Supportive if technical concerns are resolved, particularly regarding glycan assignment, measurement precision, and simulation validation. Currently not established from the provided evidence.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The abstract reports measured affinities spanning more than an order of magnitude across glycan compositions and remodeled samples, with specific thermodynamic contributions assigned to core and antennary fucosylation.
- **Evidence pointer** Abstract, Results section not provided
- **Concern** The abstract does not provide information on the number of replicate measurements, the precision of the affinity and thermodynamic values, or the statistical methods used to compare conditions. Without this information, it is not possible to assess whether the reported differences are robust or within experimental error.
- **Why it matters** The central claims of the study depend on quantitative differences in binding affinities and thermodynamic parameters across many glycan compositions. If these differences are not statistically validated, the conclusions are not supported.
- **Resolution test** Provide replicate numbers, error estimates, and statistical tests for all reported affinity and thermodynamic comparisons in the full manuscript.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The abstract states that no warfarin complexes were detected for compositions assigned as containing bisecting GlcNAc.
- **Evidence pointer** Abstract, Results section not provided
- **Concern** The absence of detected complexes for bisecting GlcNAc-containing compositions is a strong negative claim. It is unclear whether this reflects a genuine lack of binding, a detection limit issue, or an assignment problem. The abstract does not state how many such compositions were observed, what their abundances were, or what the detection limits of the vT-nMS method are for weak complexes.
- **Why it matters** This claim is used to support the conclusion that specific glycan features can abolish binding. If the absence is due to technical limitations rather than biology, the interpretation is incorrect.
- **Resolution test** Provide detection limit estimates, abundances of the bisecting GlcNAc-containing compositions, and any control experiments demonstrating that the method would detect weak complexes if present.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The abstract states that molecular simulations and reconstructed glycan ensembles suggested that changes in glycan orientation and glycan–protein interactions near the binding-funnel entrance may contribute to the observed binding effects.
- **Evidence pointer** Abstract, Methods and Results sections not provided
- **Concern** The simulation results are described only qualitatively. No information is given on the force field, sampling methodology, simulation length, convergence criteria, or how the reconstructed glycan ensembles were generated and validated. The connection between the simulations and the experimental thermodynamic data is not quantified.
- **Why it matters** The molecular mechanism proposed for the observed binding effects rests on the simulation results. Without details on the methodology and validation, the mechanistic interpretation is not established.
- **Resolution test** Provide full simulation methods, convergence checks, and a quantitative comparison between simulated and experimental observables.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Reproducibility
- **Claim pointer** The abstract describes sequential enzymatic glycan remodeling and complementary glycosylation analyses as part of the methodology.
- **Evidence pointer** Abstract, Methods section not provided
- **Concern** The abstract does not specify which enzymes were used, the order of the remodeling steps, the efficiency of each step, or how the resulting glycan compositions were verified. The "complementary glycosylation analyses" are not named or described.
- **Why it matters** The interpretation of the binding data depends entirely on the correct assignment of glycan compositions to each sample. If the remodeling was incomplete or the assignments are incorrect, all subsequent conclusions are affected.
- **Resolution test** Provide full details of the enzymatic remodeling protocol, including enzyme sources, reaction conditions, and verification of glycan compositions by orthogonal methods.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract, Results
- **Evidence pointer** Abstract, location not provided
- **Issue** The phrase "partly obscured by comparatively small changes in affinity" is vague and does not convey the magnitude of the effect or the degree of obscuring.
- **Required correction** Quantify the affinity changes and the corresponding thermodynamic changes, and state explicitly how the thermodynamic effects were obscured.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Context
- **Affected element** Abstract, Introduction
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract does not state how the present findings differ from or extend prior studies of AGP–warfarin interactions or previous work on glycosylation effects on ligand binding.
- **Required correction** Add a sentence in the abstract or introduction that places the findings in the context of prior work and states the specific advance.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Readability
- **Affected element** Abstract, Results
- **Evidence pointer** Abstract, location not provided
- **Issue** The term "three-core population" is used without definition, which may confuse readers unfamiliar with glycan nomenclature.
- **Required correction** Define the term or use a more descriptive phrase when first introduced.

## Risk / unsupported claims

- The claim that core α1–6 fucosylation favors binding by both variants is not assessable without the underlying binding data.
- The claim that antennary fucosylation generally weakens binding in F1 is not assessable without the underlying binding data.
- The claim that weaker binding is associated with a less favorable entropic contribution is not assessable without the underlying thermodynamic data.
- The claim that no warfarin complexes were detected for bisecting GlcNAc-containing compositions is not assessable without detection limit information.
- The claim that molecular simulations suggest changes in glycan orientation and glycan–protein interactions contribute to binding effects is not assessable without simulation details.
- The overall conclusion that glycan structure and protein sequence jointly determine affinity and thermodynamic balance is plausible but not established from the abstract alone.