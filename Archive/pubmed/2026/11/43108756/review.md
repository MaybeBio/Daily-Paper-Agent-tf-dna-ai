## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no full text, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors propose EpiTADformer, a Transformer-based model that uses epigenomic signal embeddings from neighboring regions around TAD boundaries to predict boundary locations at higher resolution than current Hi-C-based methods. They report superior performance over feed-forward neural networks, CNNs, BiLSTMs, and established TAD callers. They also identify transcription factor motifs (Zf, ETS, bZIP) and nominate ZZZ3 and UBTF as previously unrecognized contributors to TAD boundary establishment.
- **Visible evidence base** Abstract text only; no quantitative results, performance metrics, dataset descriptions, or methodological details are provided
- **Missing materials affecting confidence** Full manuscript, all figures and tables, supplementary data, code repository contents, benchmark definitions, dataset specifications, and statistical analyses

## Reviewer
- **Overall assessment** The abstract presents a potentially interesting application of Transformer architectures to TAD boundary detection using epigenomic signals. The core hypothesis, that epigenomic signal patterns can serve as embeddings for genomic regions near TAD boundaries, is reasonable and could be of value to the 3D genomics community. However, the abstract as provided contains no quantitative evidence, no clear benchmark comparisons, and no methodological detail sufficient to evaluate the validity of the performance claims. The biological findings regarding ZZZ3 and UBTF are intriguing but are presented without supporting experimental or computational evidence. At this stage, the case is not established from the supplied material.
- **Who would be interested in the results, and why** Computational biologists and bioinformaticians working on 3D genome organization, TAD calling, and deep learning applications to genomics. Researchers studying transcriptional regulation and chromatin architecture may also be interested in the proposed role of specific transcription factors in boundary establishment. The methodological framework could appeal to those developing epigenomic embedding approaches for regulatory genomics.
- **Major strengths** The hypothesis is clearly stated and biologically motivated. The use of epigenomic signals at 100-200 bp resolution to overcome the resolution limitations of Hi-C-based TAD detection is a sensible and potentially impactful direction. The inclusion of interpretability elements, such as attention-based prioritization of transcription factors, is a positive feature. The availability statement with code and data repositories is commendable.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
  - R1-M4
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
  - R1-m4
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3
- **Assessment against Nature-style criteria** Originality: the idea of using epigenomic embeddings for TAD boundary detection at high resolution is moderately original, though Transformer applications in genomics are increasingly common. Scientific importance: if validated, the approach could improve TAD boundary resolution and reveal regulatory determinants of boundary formation, which would be of interest to the chromatin biology community. Interdisciplinary readership: the work sits at the intersection of machine learning and genomics, which has broad appeal, but the abstract does not currently make the case accessible to nonspecialists due to missing context on TAD biology and model evaluation. Technical soundness: cannot be assessed from the abstract alone; no metrics, baselines, or statistical tests are reported. Readability for nonspecialists: the abstract is reasonably clear in its motivation but lacks sufficient detail on methods and results to be fully comprehensible to a broad audience.
- **Recommendation posture** Currently not established from the provided evidence. The abstract suggests a promising direction, but the absence of quantitative results and methodological detail precludes a supportive recommendation. A revised submission with full evidence would be required for further consideration.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The claim that EpiTADformer outperforms feed-forward neural network, CNN, BiLSTM architectures, and established TAD calling methods.
- **Evidence pointer** Results section, abstract; location not provided
- **Concern** The abstract states that EpiTADformer outperforms several baseline architectures and established TAD calling methods, but no quantitative results, performance metrics, dataset descriptions, or statistical significance tests are provided. It is impossible to evaluate the magnitude of improvement, the benchmarks used, or whether the comparisons were fair and appropriately configured.
- **Why it matters** Performance claims are the central contribution of the work. Without numerical evidence, the reader cannot assess whether the proposed model offers a meaningful advance over existing methods or whether the reported improvements are within noise or due to favorable evaluation conditions.
- **Resolution test** Provide a table or figure with performance metrics (e.g., precision, recall, F1, AUC) for EpiTADformer and all baselines on the same benchmark datasets, with confidence intervals or significance tests. Specify the TAD calling methods used for comparison and the exact evaluation protocol.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodological transparency
- **Claim pointer** The claim that epigenomic signal embeddings and their positional relationships can be effectively modeled using deep learning to achieve more precise boundary prediction.
- **Evidence pointer** Methods section, abstract; location not provided
- **Concern** The abstract does not describe the model architecture, input representation, training procedure, hyperparameters, or how positional relationships are encoded. The term "embeddings" is used without specifying how they are constructed from epigenomic signals. Without this information, the methodological contribution cannot be evaluated or reproduced.
- **Why it matters** Reproducibility is a core requirement for computational biology work. The absence of methodological detail prevents other researchers from understanding what was done, assessing its validity, or building upon it.
- **Resolution test** Include a detailed methods section describing the model architecture, input feature construction, embedding generation, positional encoding scheme, training details, and hyperparameter choices. Provide code that reproduces the reported results.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Biological claim support
- **Claim pointer** The claim that ZZZ3 and UBTF have previously unrecognized roles in establishing TAD boundaries.
- **Evidence pointer** Results section, abstract; location not provided
- **Concern** The abstract states that ZZZ3 and UBTF were uncovered as having roles in TAD boundary establishment, but no evidence is presented. It is unclear whether this is based on attention weights, differential binding analysis, perturbation experiments, or other analyses. The claim is presented as a finding without supporting data.
- **Why it matters** Nominating specific transcription factors as functional contributors to TAD boundary formation is a strong biological claim that requires robust evidence. Without experimental validation or at least convergent computational evidence, the claim is speculative and could mislead readers.
- **Resolution test** Provide the analysis that led to the identification of ZZZ3 and UBTF, including statistical support, and ideally independent validation such as ChIP-seq enrichment analysis, motif analysis, or perturbation data. Clarify whether these are predictions or experimentally confirmed roles.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Resolution claim clarity
- **Claim pointer** The claim that the method achieves higher resolution TAD boundary detection than current methods limited to 1 kb-10 kb resolution.
- **Evidence pointer** Motivation and Results sections, abstract; location not provided
- **Concern** The abstract implies that EpiTADformer achieves higher resolution boundary detection, but it does not specify the resolution achieved, how resolution is defined in this context, or how it is measured. It is unclear whether the model predicts boundaries at base-pair resolution, at the resolution of the input epigenomic data, or at some intermediate level.
- **Why it matters** The resolution improvement is a key selling point of the work. Without a clear definition and quantification of resolution, the claimed advantage over existing methods cannot be assessed.
- **Resolution test** Define the output resolution of the model explicitly and provide a comparison of boundary localization accuracy at matched resolutions against existing methods. Include metrics such as boundary displacement error or overlap with validated boundaries.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract wording
- **Evidence pointer** Motivation section, abstract; location not provided
- **Issue** The phrase "epigenomic signal embeddings" is used without defining what constitutes an embedding in this context. It is unclear whether this refers to learned vector representations, raw signal windows, or some other construct.
- **Required correction** Define the term "embedding" explicitly in the abstract or methods, and clarify how the epigenomic signals are transformed into the model input.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Baseline selection
- **Evidence pointer** Results section, abstract; location not provided
- **Issue** The abstract mentions "established TAD calling methods" as comparators but does not name them. Without knowing which methods were used, the comparison is difficult to contextualize.
- **Required correction** List the specific TAD calling methods used for comparison in the abstract or methods.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Interpretability
- **Affected element** Transcription factor prioritization
- **Evidence pointer** Results section, abstract; location not provided
- **Issue** The abstract states that transcription factors most attentive to TAD boundaries were prioritized, but the method for prioritization is not described. It is unclear whether this is based on attention weights, feature importance, or another mechanism.
- **Required correction** Briefly describe how transcription factor prioritization was performed, or refer to a methods section that provides this detail.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Accessibility
- **Affected element** Data availability
- **Evidence pointer** Availability section, abstract; location not provided
- **Issue** The abstract states that code and data are available, but it does not specify the data types, formats, or whether processed datasets are included. This limits the immediate usability of the resources.
- **Required correction** Provide a brief description of the data included in the repository, such as input features, trained models, and example datasets.

## Risk / unsupported claims
- The claim of superior performance over multiple baseline architectures and established TAD calling methods is unsupported by any quantitative evidence in the abstract.
- The claim that ZZZ3 and UBTF have previously unrecognized roles in TAD boundary establishment is unsupported by any presented evidence.
- The claim of achieving higher resolution TAD boundary detection than existing methods is not quantified or defined.
- The general statement that epigenomic region embeddings and positional relationships form a "powerful framework" is an assertion without demonstrated evidence in the abstract.