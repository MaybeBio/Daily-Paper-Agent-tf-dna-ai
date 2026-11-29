## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no methods, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors report training a genomic foundation model (GPN) via masked-nucleotide reconstruction on 455 apicomplexan genome assemblies, fine-tuning it to predict epigenomic features in Plasmodium falciparum, and observing improved prediction performance relative to task-specific models trained from scratch, particularly for datasets with fewer than 3,000 training examples. They further report that a human-pretrained model transferred poorly, attributing the benefit to phylogenetically relevant pretraining.
- **Visible evidence base** Abstract text only; no quantitative results, model architecture details, dataset descriptions, or evaluation metrics are provided
- **Missing materials affecting confidence** Full manuscript, methods section, all figures and tables, supplementary information, model code, and detailed benchmark results

## Reviewer
- **Overall assessment** The abstract presents a potentially valuable question about the utility of self-supervised pretraining in data-sparse genomes, and the apicomplexan-specific focus is timely given the biomedical importance of Plasmodium falciparum. However, the abstract provides insufficient quantitative detail to evaluate the strength of the reported improvements, the comparability of baselines, or the robustness of the conclusions. The central claim that pretraining benefits are concentrated in low-data regimes is plausible but not substantiated with effect sizes, confidence intervals, or statistical tests. The comparison with a human-pretrained model is intriguing but lacks detail on how transfer was performed and evaluated. As presented, the case is not fully established from the abstract alone.
- **Who would be interested in the results, and why** Researchers working on genomic deep learning, particularly those applying foundation models to non-model organisms or compact genomes, would find the results relevant. The malaria research community, including those studying gene regulation in Plasmodium falciparum, would also be interested given the potential for improved regulatory element prediction in a genome with limited annotated data. Methodologists interested in the conditions under which self-supervised pretraining provides measurable benefits would also find the study pertinent.
- **Major strengths** The question is well-posed and addresses a gap in the literature, namely whether pretraining advantages observed in mammalian genomes extend to small, A/T-rich genomes. The use of a clade-specific pretraining corpus spanning 76 apicomplexan species is a thoughtful design choice. The inclusion of a human-pretrained model as a phylogenetic control is a useful comparison that strengthens the interpretation.
- **Major Concerns** The abstract lacks quantitative results, making it impossible to assess the magnitude or statistical significance of the reported improvements. The definition of "improved prediction" is unclear, and no metrics are given. The threshold of 3,000 training examples is stated without justification or sensitivity analysis. The comparison with the human-pretrained model is described only qualitatively, and it is unclear whether the same fine-tuning protocol was used. The abstract does not specify how chromatin states were defined or how many tasks were evaluated, which limits the generalizability of the claims.
- **Minor Comments** The abstract would benefit from stating the number of epigenomic features evaluated and the range of performance improvements observed. The phrase "most of the benefit concentrated" is vague and should be quantified. The abstract does not mention whether the fine-tuned models were compared against a non-pretrained baseline with identical architecture and training budget, which is a critical control. The term "foundation model" is used without defining the scale or architecture of the model, which is relevant for reproducibility.
- **Technical failings that need to be addressed before the case is established** The absence of any quantitative performance metrics, statistical significance testing, or baseline comparison details means the core claim of improved prediction cannot be evaluated. The lack of information on the fine-tuning protocol and evaluation setup prevents assessment of whether the comparison was fair.
- **Assessment against Nature-style criteria** Originality: The question of whether pretraining helps in small, data-sparse genomes is a reasonable extension of existing work, but the abstract does not clearly differentiate the approach from prior GPN applications. Scientific importance: The potential for improved regulatory modeling in Plasmodium falciparum is significant, but the abstract does not demonstrate the magnitude of the benefit. Interdisciplinary readership: The work bridges machine learning and parasitology, which could attract a broad audience, but the abstract is too technical for nonspecialists without more context on the biological relevance. Technical soundness: Cannot be assessed from the abstract alone; the lack of metrics and baselines is a major concern. Readability for nonspecialists: The abstract is concise but assumes familiarity with foundation models and epigenomic assays; a brief explanation of why A/T-richness matters would improve accessibility.
- **Recommendation posture** Currently not established from the provided evidence. The abstract presents a plausible and interesting hypothesis, but the lack of quantitative detail prevents a supportive recommendation. If the full manuscript provides rigorous comparisons, effect sizes, and statistical analyses, the work could be of interest, but the case is not made in the abstract.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence quality
- **Claim pointer** "Pretraining followed by fine tuning improved prediction of most features, with most of the benefit concentrated on datasets with relatively little labeled data (fewer than 3,000 training examples)."
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract reports improved prediction but provides no quantitative metrics, such as AUROC, AUPRC, or correlation coefficients, nor any measure of variance or statistical significance. Without these, the magnitude and reliability of the improvement cannot be assessed.
- **Why it matters** The central claim of the paper rests on the demonstration that pretraining provides a measurable benefit. Without effect sizes and confidence intervals, readers cannot determine whether the improvement is meaningful in practice or within the range of noise.
- **Resolution test** Provide performance metrics for each task, with confidence intervals and statistical tests comparing pretrained fine-tuned models against from-scratch baselines.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Experimental design
- **Claim pointer** "In contrast, a human-pretrained model transferred poorly, indicating that phylogenetically relevant pretraining, not foundation model status alone, drives beneficial performance."
- **Evidence pointer** Abstract, location not provided
- **Concern** The comparison with a human-pretrained model is described only qualitatively. It is unclear whether the human model was fine-tuned with the same protocol, whether the same tasks were evaluated, and what "transferred poorly" means quantitatively.
- **Why it matters** This comparison is the key evidence for the claim that phylogenetic relevance, rather than pretraining per se, is responsible for the benefit. If the comparison is not controlled, the conclusion is not supported.
- **Resolution test** Describe the human-pretrained model, the fine-tuning protocol, and report quantitative results for both models on the same tasks, with appropriate controls.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Reproducibility
- **Claim pointer** "We trained a Genomic Pretrained Network (GPN) via masked-nucleotide reconstruction on 455 genome assemblies spanning 76 apicomplexan species."
- **Evidence pointer** Abstract, location not provided
- **Concern** The abstract does not specify the model architecture, training hyperparameters, or the composition of the pretraining corpus. It is also unclear how the 455 assemblies were selected and whether they are publicly available.
- **Why it matters** Reproducibility is a core requirement for any methodological claim. Without these details, other researchers cannot replicate the pretraining or assess potential biases in the corpus.
- **Resolution test** Provide full model and training details in the methods, and make the pretraining corpus and code publicly available.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract, threshold definition
- **Evidence pointer** Abstract, location not provided
- **Issue** The threshold of 3,000 training examples is stated without justification or sensitivity analysis.
- **Required correction** Explain how this threshold was determined and whether the pattern holds across a range of dataset sizes.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Abstract, task description
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract lists several epigenomic features but does not specify how many tasks were evaluated or how chromatin states were defined.
- **Required correction** State the number of tasks and briefly describe the chromatin state definitions or cite the relevant source.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Readability
- **Affected element** Abstract, terminology
- **Evidence pointer** Abstract, location not provided
- **Issue** The term "foundation model" is used without defining the model scale or architecture, which may be unclear to readers outside the machine learning field.
- **Required correction** Add a brief parenthetical description of the model type and scale.

## Risk / unsupported claims
- The claim that pretraining improves prediction for most features is unsupported without quantitative metrics.
- The claim that the benefit is concentrated in low-data regimes is unsupported without a breakdown of results by dataset size.
- The claim that phylogenetic relevance drives the benefit is unsupported without a controlled comparison of the human-pretrained model.
- The generalizability of the findings to other small genomes is asserted but not demonstrated.