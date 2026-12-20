## Review setup
- **Input scope** Full manuscript text (abstract, introduction, materials and methods, results, discussion) without figures, tables, or supplementary materials
- **Assessment boundary** Scientific content, methodological soundness, claims versus evidence, and presentation quality as inferable from the text alone
- **Shared manuscript claim summary** The authors present KDM, a framework representing DNA/RNA motifs and sequences as probability distributions over a shared k-mer dictionary embedded via the Hellinger transformation. They build four tools (KDMMap, KDMMatch, KDMFind, KDM-LRLM) covering motif scoring, enrichment, annotation, discovery, and binding prediction, and benchmark them against PWM-based and deep-learning methods across large TF and RBP datasets. They report that deep-learning methods overtake k-mer methods only in the top quartile of training-set size.
- **Visible evidence base** Text descriptions of methods and results, including reported percentages, counts, and statistical test outcomes; references to figures and supplementary tables not visible to this reviewer
- **Missing materials affecting confidence** All figures, tables, supplementary materials, and the GitHub/Zenodo code repository; exact benchmark protocols for external methods; full statistical outputs; dataset composition details beyond what is described in text

## Reviewer
- **Overall assessment** This manuscript presents a conceptually appealing unification of motif representation and analysis within a single geometric framework. The idea of embedding both motifs and sequences in a shared k-mer probability space and using the Bhattacharyya coefficient as a universal primitive is elegant and potentially useful. The reported benchmark results are extensive in scale. However, the manuscript as provided has several critical gaps that prevent full evaluation: the core mathematical definitions are incomplete, the benchmarking methodology is underspecified, and the central claim about deep learning versus k-mer methods rests on an observational stratification that the authors themselves acknowledge cannot be causal. The writing is generally clear but the technical depth is uneven, with some sections reading as overview rather than methods. The work is potentially significant for the regulatory genomics community, but the current evidence base is insufficient to fully support the strongest claims.
- **Who would be interested in the results, and why** Computational biologists and bioinformaticians working on regulatory genomics, specifically those developing or using motif discovery tools, transcription factor binding site prediction, and RNA-protein interaction models. The unified representation could simplify workflows that currently require switching between PWM-based and k-mer-based tools. The finding about training-set size and deep-learning performance is relevant to practitioners deciding between model families. The open-source implementation and tutorial lower the barrier for adoption.
- **Major strengths** The conceptual unification of motif and sequence representation is genuinely novel and well motivated. The breadth of the benchmark evaluation across TF ChIP-seq and RBP eCLIP datasets is impressive in scale. The authors address interpretability directly, a known weakness of deep-learning approaches, and provide a concrete mechanism for tracing predictions back to specific motifs. The acknowledgment of limitations, particularly the observational nature of the training-set-size analysis, is honest. The inclusion of a step-by-step tutorial and public code repository is commendable for reproducibility.
- **Major Concerns**
  - **R1-M1** (Blocking: Yes)
  - **R1-M2** (Blocking: Yes)
  - **R1-M3** (Blocking: Yes)
  - **R1-M4** (Blocking: No)
  - **R1-M5** (Blocking: No)
- **Minor Comments**
  - **R1-m1**
  - **R1-m2**
  - **R1-m3**
  - **R1-m4**
  - **R1-m5**
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3
- **Assessment against Nature-style criteria** Originality: high. The shared k-mer embedding with Hellinger transformation and Bhattacharyya coefficient as a universal primitive is a novel contribution. Scientific importance: moderate to high. If the framework performs as claimed, it could simplify and unify motif analysis workflows. However, the importance depends on the strength of the benchmark evidence, which is currently incompletely visible. Interdisciplinary readership: moderate. The work is primarily of interest to computational biologists; the conceptual framing is accessible but the technical details require specialized knowledge. Technical soundness: currently not fully assessable due to missing mathematical definitions and benchmark details. Readability for nonspecialists: the introduction and discussion are well written and accessible, but the methods and results sections assume substantial prior knowledge of the field.
- **Recommendation posture** Supportive if technical concerns are resolved. The core idea is promising and the scale of evaluation is commendable, but the manuscript in its current form does not provide sufficient detail to verify the claims. Major revisions are required to make the methods fully reproducible and the evidence fully evaluable.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The manuscript claims that KDM-LRLM performs comparably to or better than most deep-learning and k-mer-based competitors on binding prediction, and that deep-learning methods overtake k-mer methods only in the top quartile of training-set size.
- **Evidence pointer** Results section, "Binding-sites predictions" subsection; Figure 6; Supplementary Figures S6-S9
- **Concern** The benchmark methodology is critically underspecified. The text states that KDM-LRLM was compared against ten deep-learning and three k-mer-based methods across four datasets, but does not describe how these methods were configured, whether hyperparameters were tuned per dataset, how training and test splits were constructed beyond the stated percentages, or whether any form of cross-validation was used. The reported performance metrics (auROC, auPRC, accuracy) are standard, but without knowing the variance across runs or the statistical testing framework, the claim of "comparable or better" cannot be evaluated. The comparison against published performance numbers for some methods (e.g., RNAProt, DeepRAM) is particularly problematic if those numbers were obtained under different evaluation protocols.
- **Why it matters** The central quantitative claim of the manuscript rests on these benchmarks. If the comparison is not apples-to-apples, the conclusion that KDM-LRLM is competitive with deep learning is unsupported. The training-set-size stratification analysis, which is a key finding, depends entirely on the reliability of the per-dataset performance estimates.
- **Resolution test** Provide a complete description of the benchmark protocol for each dataset and each method, including hyperparameter selection, validation strategy, and statistical significance testing. If performance numbers are taken from published studies, specify the exact source and confirm that the evaluation protocol matches. Report confidence intervals or variance across runs for all performance metrics.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The manuscript defines the KDM representation, the PWM2KDM conversion, the sequence encoding, and the similarity measures used throughout.
- **Evidence pointer** Results section, "KDM representation and encoding" subsection; Equations 1-5
- **Concern** The mathematical definitions are incomplete. Equation 1 defines the Bhattacharyya coefficient, but the actual computation of the KDM from a PWM (PWM2KDM) is described only in words: "we estimate the probability of each k-mer in D by sliding the k-mer across PWM positions." The exact formula for this estimation is not given. How are gaps handled in the k-mer to PWM alignment? How are probabilities normalized across alignments? What is the background model, if any? Similarly, the sequence encoding is described as "the relative frequency of k-mer i observed in that sequence," but it is unclear whether overlapping k-mers are counted, whether both strands are considered for DNA, and how the optional N symbol in the dictionary is treated in sequence encoding. The Hellinger transformation is stated but the precise form used (square root of probabilities) is only implicit in Equation 3.
- **Why it matters** The entire framework rests on these definitions. Without exact formulas, the method cannot be reproduced, and the theoretical properties claimed (e.g., that the embedding enables direct comparison) cannot be verified. The choice of background model and gap handling can substantially affect results.
- **Resolution test** Provide complete mathematical definitions for PWM2KDM conversion, sequence encoding, and the Hellinger embedding, including all normalization steps and handling of gaps and ambiguous characters. Include pseudocode or a reference to the exact implementation in the code repository.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The manuscript claims that KDMFind, combined with KDMMap-based selection and KDMMatch-based annotation, identifies cognate motifs at least as effectively as established PWM workflows, with a particular advantage for RBPs.
- **Evidence pointer** Results section, "KDMFind: de novo unsupervised KDM discovery" subsection; Figure 5
- **Concern** The evaluation of KDMFind's de novo discovery performance is described only in terms of rank-based recovery of the cognate motif. The text reports that KDMFind + KDMMatch recovered the cognate target as top-ranked in 129 TF experiments versus 85 for MEME + Tomtom, and 111 versus 50 for RBPs. However, the criteria for a "correct" match are not defined. What constitutes a match between a discovered KDM and a reference motif? Is it based on the KDMMatch q-value, and if so, what threshold was used? How were the reference motifs for each experiment determined, given that the reference collection was built from a subset of the same experiments? The potential circularity of building a reference collection from the same dataset used for evaluation is not addressed. Additionally, the text mentions that the factorization rank was chosen by maximizing average silhouette width, but the range of ranks considered and the computational cost for large datasets are not discussed.
- **Why it matters** De novo discovery is a core claimed capability of the framework. If the evaluation criteria are not clearly defined, the reported advantage over MEME/Tomtom cannot be interpreted. The potential circularity in reference construction could inflate the apparent performance.
- **Resolution test** Define the exact matching criteria between discovered KDMs and reference motifs. Describe how the reference collection was constructed and confirm that the evaluation experiments were independent of the reference construction. Provide a sensitivity analysis of the rank selection procedure and its impact on discovery performance.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Scientific importance
- **Claim pointer** The manuscript claims that the finding that deep-learning methods overtake k-mer methods only in the top quartile of training-set size suggests that data scale, rather than architecture, largely drives the recent dominance of AI approaches.
- **Evidence pointer** Results section, "KDM-LRLM: Binding-sites prediction based on KDMs derived features" subsection; Figure 6G-H
- **Concern** This is a strong claim drawn from an observational stratification. The authors acknowledge that training-set size cannot be randomized and that protein-level covariates could be confounded. They attempt to address this by testing whether expression or motif IC correlates with peak count, but this analysis is described only briefly and the results are not fully reported. The claim that "data scale, rather than architecture, largely drives recent dominance" is a broad generalization from a single benchmark suite. The comparison is also complicated by the fact that the deep-learning methods were trained on the same data, whereas some published performance numbers may have been obtained with additional data augmentation or transfer learning.
- **Why it matters** This claim is likely to attract attention and could influence method choices in the field. If it is overstated, it could mislead. The evidence presented is suggestive but not conclusive.
- **Resolution test** Soften the claim to reflect the observational nature of the analysis. Provide the full results of the covariate analysis, including effect sizes and confidence intervals. Discuss alternative explanations, such as differences in model capacity or optimization difficulty, that could explain the observed scaling behavior.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** Technical soundness
- **Claim pointer** The manuscript claims that KDMMap matches CentriMo's rankings in 84% of TF and 79% of RBP experiments, and that KDMMatch agrees with Tomtom's annotation in 74.9% of TFs.
- **Evidence pointer** Results section, "Benchmarking KDMMap against CentriMo" and "Motif matching with Tomtom and KDMMatch" subsections; Figures 3C-D, 4C
- **Concern** The agreement metrics are reported as percentages of experiments with concordant classifications, but the definition of "concordant" is not fully specified. For the KDMMap versus CentriMo comparison, concordance appears to mean that both methods either ranked the target motif in the top five or not, but the text is ambiguous about whether the same ranking threshold was used for both methods. For the KDMMatch versus Tomtom comparison, the text reports agreement on the rank category, but the categories are defined differently for TFs (five bins) and RBPs (apparently fewer bins). The statistical significance of the agreement rates is not reported.
- **Why it matters** These benchmarks are used to establish that the KDM-based tools are comparable to established PWM-based tools. If the concordance definition is not precise, the reported percentages are difficult to interpret.
- **Resolution test** Provide exact definitions of concordance for each comparison. Report the full contingency tables and the results of appropriate statistical tests (e.g., Cohen's kappa) for agreement beyond chance.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Readability for nonspecialists
- **Affected element** Introduction, Figure 1
- **Evidence pointer** Introduction section, paragraphs 1-3
- **Issue** The introduction does a good job motivating the problem but the description of Figure 1 is not self-contained. The text refers to "Fig. 1A-C" without explaining what each panel shows in sufficient detail for a reader who cannot see the figure.
- **Required correction** Add a sentence or two in the text describing the content of each panel of Figure 1, or ensure the figure legend is fully self-explanatory.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Methods, "Citation analysis" subsection
- **Evidence pointer** Materials and Methods, "Citation analysis" paragraph
- **Issue** The citation analysis is described in a single paragraph but the results of this analysis are not presented in the main text. It is unclear whether this analysis is a minor supporting point or a major contribution. If it is used to motivate the problem, the key findings should be summarized in the Introduction or Results.
- **Required correction** Either present the key results of the citation analysis in the main text or remove it from the Methods and place it in the Supplementary Materials.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Methods, "Definition of k-mer dictionaries" subsection
- **Evidence pointer** Materials and Methods, "Definition of k-mer dictionaries and factorization ranks for RBPs" paragraph
- **Issue** The grid search for RBP parameters was performed on the RBP-grid dataset, and the chosen parameters were then applied to RBP-ENCODE and RBP-benchmark. It is not stated whether the RBP-grid dataset overlaps with the other datasets, which could lead to optimistic bias if the same experiments appear in both.
- **Required correction** Clarify whether RBP-grid is disjoint from RBP-ENCODE and RBP-benchmark, and if not, discuss the potential for parameter overfitting.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Readability for nonspecialists
- **Affected element** Results, "KDM-LRLM" subsection
- **Evidence pointer** Results section, "KDM-LRLM: Binding-sites prediction based on KDMs derived features" subsection
- **Issue** The description of the feature construction for KDM-LRLM is dense and assumes familiarity with the earlier definitions. A brief summary of how a sequence is converted into a feature vector would help readers who are not deeply familiar with the framework.
- **Required correction** Add one or two sentences summarizing the feature construction pipeline, possibly with a small illustrative example.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Results, "Consistency across independent experiments" subsection
- **Evidence pointer** Results section, "Consistency across independent experiments" paragraph
- **Issue** The text reports that pairs of experiments sharing target and cell line showed the highest fraction of matching motifs and the highest cross-experiment auROC, with adjusted p-values below 10^-4. However, the effect sizes are not reported, and it is unclear how large the differences are between groups.
- **Required correction** Report the median or mean values for each group and the magnitude of the differences, not just the p-values.

## Risk / unsupported claims
- The claim that "data scale, rather than architecture, largely drives the recent dominance of AI approaches" is not fully supported by the observational analysis presented. The authors acknowledge this limitation but the strength of the claim in the abstract and discussion exceeds what the evidence can support.
- The claim that KDM-LRLM "performs comparably to or better than most" deep-learning methods is not fully evaluable without the complete benchmark protocol and statistical testing details.
- The claim that KDMFind identifies motifs "at least as effectively" as MEME/Tomtom is based on rank-based recovery metrics whose matching criteria are not fully defined.
- The performance of KDMMap and KDMMatch relative to CentriMo and Tomtom is reported as percentage agreement, but the statistical significance of these agreement rates is not established.
- The computational efficiency claims (e.g., "less than 5 minutes for 1000 TF sequences") are presented without hardware specifications or comparison to baseline methods, making them difficult to interpret.
- The generalizability of the framework to applications beyond the tested benchmarks (e.g., splice-site analysis, enhancer dissection) is speculative and not supported by data in this manuscript.