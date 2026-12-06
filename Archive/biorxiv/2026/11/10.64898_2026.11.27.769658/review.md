## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no access to full manuscript, figures, tables, or supplementary materials
- **Shared manuscript claim summary** The authors present SIMBA, a sequence-based model for predicting protein-protein binding affinity and mutation effects. The model combines a frozen protein language model, fixed-size partner memory, and a lightweight Pairformer to refine residue-memory interactions before energy regression. The authors claim consistent generalisation under strict splits, outperformance of standard baselines, improvement over existing methods for absolute affinity and mutation effect prediction, and that residue attributions highlight experimentally defined interface regions, supporting the claim that the architecture captures partner-specific interaction signals from sequence alone.
- **Visible evidence base** Abstract text only; no quantitative results, benchmark details, dataset descriptions, or methodological specifics are provided
- **Missing materials affecting confidence** Full manuscript, all figures and tables, dataset construction and split details, baseline definitions, hyperparameter settings, evaluation metrics, statistical significance tests, and code or model availability

## Reviewer
- **Overall assessment** The abstract presents a plausible and potentially useful approach to sequence-based binding affinity prediction, with a sensible architectural combination of frozen language model representations and partner conditioning. However, the abstract provides no quantitative evidence, no benchmark comparisons, and no methodological detail sufficient to evaluate the validity of the claims. The central claims of generalisation, outperformance, and interpretability are currently unverifiable from the supplied material. The work may be of interest to the computational biology community, but the case is not established from the abstract alone.
- **Who would be interested in the results, and why** Computational biologists and bioinformaticians working on protein-protein interaction prediction, protein engineering, and variant effect prediction would be interested. The approach could be relevant for large-scale affinity screening where structural data are unavailable, and for mutation effect prediction in therapeutic antibody design or directed evolution. The use of a frozen language model with partner memory may also interest researchers developing efficient sequence-based predictors.
- **Major strengths** The architectural concept is clear and well motivated, combining a frozen protein language model with fixed-size partner memory and pairwise refinement. The focus on sequence-only prediction addresses a practical scalability limitation of structure-based methods. The claim that residue attributions highlight interface regions suggests an interpretability component that could be valuable for hypothesis generation.
- **Major Concerns**  
  - **Concern ID** R1-M1  
  - **Severity** Major  
  - **Blocking** Yes  
  - **Axis** Evidence sufficiency  
  - **Claim pointer** The model demonstrates consistent generalisation under strict splits, outperforms standard baselines, and improves on existing methods for predicting absolute affinity and mutation effects.  
  - **Evidence pointer** Abstract only; location not provided  
  - **Concern** The abstract makes strong quantitative claims about generalisation and performance but provides no numerical results, no comparison table, no dataset description, and no statistical significance assessment. No metrics such as Pearson correlation, RMSE, or concordance are reported. No baseline names or performance values are given.  
  - **Why it matters** Without quantitative evidence, the claims of outperformance and consistent generalisation cannot be assessed. The reader cannot determine whether the improvements are meaningful, whether the baselines are appropriate, or whether the strict splits are truly non-redundant.  
  - **Resolution test** Provide a results section with performance metrics on standard benchmarks, including baseline comparisons, confidence intervals, and statistical tests. Describe the split construction and demonstrate that no sequence or structural leakage occurs.  
  - **Concern ID** R1-M2  
  - **Severity** Major  
  - **Blocking** Yes  
  - **Axis** Methodological transparency  
  - **Claim pointer** The model combines a frozen protein language model representation with fixed-size partner memory and a lightweight Pairformer, refining residue-memory interactions before energy regression.  
  - **Evidence pointer** Abstract only; location not provided  
  - **Concern** The abstract does not specify which protein language model is used, how the partner memory is constructed, what the Pairformer architecture entails, how the energy regression is performed, or how the model is trained. No details on input representation, sequence length handling, or computational cost are provided.  
  - **Why it matters** Reproducibility is a core requirement for computational biology methods. Without architectural and training details, the method cannot be reimplemented or compared fairly. The claim that the architecture captures partner-specific interaction signals cannot be evaluated without understanding the mechanism.  
  - **Resolution test** Provide a full methods section with architecture diagrams, hyperparameters, training procedure, and code availability.  
  - **Concern ID** R1-M3  
  - **Severity** Major  
  - **Blocking** Yes  
  - **Axis** Interpretability claim support  
  - **Claim pointer** Residue attributions highlight experimentally defined interface regions, supporting the conclusion that the model’s architecture captures partner-specific interaction signals from the sequence alone.  
  - **Evidence pointer** Abstract only; location not provided  
  - **Concern** The abstract claims that attribution analysis highlights interface regions but provides no details on the attribution method, the datasets used for validation, the quantitative overlap between attributions and experimental interfaces, or a comparison against control models.  
  - **Why it matters** The interpretability claim is used to support the mechanistic conclusion that the model captures partner-specific signals. Without quantitative evaluation of attribution accuracy and specificity, this conclusion is speculative.  
  - **Resolution test** Provide attribution analysis with quantitative metrics such as enrichment of interface residues, comparison to random or single-sequence baselines, and visual examples.
- **Minor Comments**  
  - **Concern ID** R1-m1  
  - **Severity** Minor  
  - **Axis** Clarity  
  - **Affected element** Model name expansion  
  - **Evidence pointer** Abstract, first sentence  
  - **Issue** The acronym SIMBA is expanded as Sequence-Informed Model for Binding Affinity Prediction, but the title states Sequence based prediction of protein binding affinity and mutation effects via interface memory. The expansion in the abstract does not match the title description.  
  - **Required correction** Align the acronym expansion with the title or revise the title to match the abstract expansion.  
  - **Concern ID** R1-m2  
  - **Severity** Minor  
  - **Axis** Scope clarity  
  - **Affected element** Claim of mutation effect prediction  
  - **Evidence pointer** Abstract, first and third sentences  
  - **Issue** The abstract mentions mutation effects in the title and in the claim of improvement over existing methods, but the model description focuses on binding affinity prediction. The relationship between affinity prediction and mutation effect prediction is not clarified.  
  - **Required correction** Clarify whether mutation effect prediction is a direct output of the model or a downstream application, and specify the evaluation protocol for mutation effects.  
  - **Concern ID** R1-m3  
  - **Severity** Minor  
  - **Axis** Benchmark specificity  
  - **Affected element** Baseline comparisons  
  - **Evidence pointer** Abstract, third sentence  
  - **Issue** The abstract states the model outperforms standard baselines and improves on existing methods, but no baseline names or benchmark datasets are mentioned.  
  - **Required correction** Name the baselines and benchmarks in the abstract or indicate that these details are in the full manuscript.
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3. The absence of quantitative results, methodological detail, and interpretability validation means the central claims are not currently supported by the provided evidence.

## Assessment against Nature-style criteria
- **Originality** The combination of a frozen language model with fixed-size partner memory and a lightweight Pairformer is a reasonable architectural contribution, but the abstract does not establish clear novelty over existing sequence-based affinity prediction methods. The originality is plausible but not demonstrated from the abstract alone.
- **Scientific importance** Sequence-based binding affinity prediction is a relevant problem for large-scale screening and protein engineering. If the claims are substantiated, the work could be of practical value. However, the abstract does not provide evidence of the magnitude of improvement or the breadth of applicability.
- **Interdisciplinary readership** The work is likely to appeal primarily to computational biologists and bioinformaticians. The abstract does not frame the results in a way that would attract a broader biological or clinical audience.
- **Technical soundness** The architectural concept is sensible, but the abstract provides insufficient detail to assess training procedures, evaluation protocols, or statistical rigor. The technical soundness cannot be evaluated from the supplied material.
- **Readability for nonspecialists** The abstract is reasonably clear for a specialist audience but uses technical terms such as Pairformer and partner memory without sufficient explanation for nonspecialists. The significance of the results is not contextualised for a general scientific readership.

## Recommendation posture
Currently not established from the provided evidence. The abstract presents a plausible approach but lacks all quantitative and methodological support. A supportive recommendation would require the full manuscript to demonstrate rigorous benchmarking, clear methodological description, and validated interpretability analysis.