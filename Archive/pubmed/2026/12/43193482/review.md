## Review setup
- **Input scope** Full manuscript text, including Abstract, Introduction, Results, Discussion, Methods, and figure legends. No supplementary files, source data files, or figures were provided for direct inspection.
- **Assessment boundary** This review evaluates the scientific claims, methodological soundness, and evidentiary support based solely on the supplied manuscript text. Figure content is assessed only through the descriptions provided in the legends and body text.
- **Shared manuscript claim summary** The authors claim that Evo2, a genomic language model, can predict bidirectional promoter (BDP) activity from DNA sequence alone across four plant species, outperforming k-mer, TFBS, and CNN baselines. They further claim cross-species transferability proportional to phylogenetic relatedness, experimental validation in Spartina alterniflora, and interpretability via sparse autoencoder analysis linking latent features to nucleosome positioning and transcription factor binding landscapes.
- **Visible evidence base** Results sections describing BDP identification, PCC-based activity quantification, model training and evaluation, cross-species generalization, experimental validation, and SAE interpretability analyses. Figure legends for Figures 1-6. Methods sections for data sources, feature extraction, model training, and experimental procedures.
- **Missing materials affecting confidence** Supplementary Figures 1-8, Supplementary Data 1-2, Source Data files, and the actual figures themselves. Statistical details of model comparisons, exact performance numbers for individual species, and the full SAE feature correlation results are not fully visible in the text.

## Reviewer

### Overall assessment
This manuscript addresses a timely and important question in plant regulatory genomics, namely whether sequence-based deep learning models can decode bidirectional promoter activity. The use of Evo2, a state-of-the-art genomic language model, is well motivated and the benchmarking against multiple baselines is commendable. The cross-species transfer experiments and in planta validation in a non-model species are notable strengths that elevate the work beyond purely computational analysis. However, several methodological concerns need to be addressed, particularly regarding the definition of BDP activity, the potential for data leakage in cross-species experiments, the statistical rigor of model comparisons, and the interpretability claims drawn from the SAE analysis. The manuscript is well written and accessible, but the current evidence does not fully establish all claims as presented.

### Who would be interested in the results, and why
Plant molecular biologists studying promoter architecture and gene regulation would find the predictive models and identified regulatory patterns directly useful. Computational biologists working on genomic language models and their interpretability would be interested in the SAE-based analysis linking latent features to nucleosome positioning and TF binding. Researchers working on non-model plant species, particularly grasses, would value the demonstrated cross-species transferability and the potential for BDP identification in genomes lacking extensive transcriptomic data. The work also has relevance for synthetic biology efforts aimed at designing bidirectional promoters for transgene expression.

### Major Strengths
1. The use of a genomic language model (Evo2) to address BDP prediction is novel and timely, representing a meaningful advance over traditional motif-based or k-mer-based approaches.
2. The benchmarking against multiple baseline methods (k-mer, TFBS, CNN) across four diverse plant species provides a rigorous comparative framework.
3. The cross-species transfer experiments, including leave-one-species-out validation, directly test generalizability, which is a critical and often overlooked aspect of regulatory genomics models.
4. The experimental validation in Spartina alterniflora, a non-model halophytic grass, is a significant strength that demonstrates real-world applicability beyond well-annotated model systems.
5. The SAE-based interpretability analysis attempts to bridge the gap between black-box predictions and biological mechanisms, which is essential for building trust in deep learning approaches in biology.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness / Data leakage
- **Claim pointer** "Models trained on one or multiple species transfer to held-out species" and the cross-species generalization results shown in Fig. 3c-f.
- **Evidence pointer** Methods, "Supervised model training and cross-species evaluation"; Fig. 3c-f
- **Concern** The cross-species validation protocol may suffer from data leakage due to sequence homology. Orthologous promoter regions between related species (e.g., rice and wheat, both Poaceae) can share substantial sequence similarity. If the training set contains sequences highly similar to those in the held-out test set, the reported AUROC values would be inflated and would not reflect true generalization to novel regulatory logic. The manuscript does not describe any sequence-similarity filtering (e.g., CD-HIT or identity-based exclusion) between training and test sets.
- **Why it matters** The central claim of the paper is that Evo2 captures conserved regulatory grammar that transfers across species. If the observed transfer is partly due to sequence homology rather than learned regulatory principles, the conclusion would be substantially weakened.
- **Resolution test** The authors should perform a sequence-identity-based filtering step (e.g., removing test sequences with >80% identity to any training sequence) and repeat the cross-species evaluation. If AUROC values remain comparable after filtering, the generalization claim would be strongly supported.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness / Label definition
- **Claim pointer** "BDP activity, defined here as coordinated transcription from both flanking genes" and the use of PCC as the activity metric.
- **Evidence pointer** Methods, "Expression data and BDP activity quantification"; Fig. 2c-f
- **Concern** The use of Pearson correlation coefficient (PCC) between flanking gene expression profiles as the sole measure of BDP activity is problematic. PCC captures linear co-variation but does not account for the magnitude of expression. Two genes that are both lowly expressed but co-vary would receive a high PCC, yet their promoter may not be "active" in any meaningful sense. Conversely, two highly expressed genes with slightly different dynamics would receive a low PCC. The manuscript does not justify why PCC, rather than alternative measures (e.g., geometric mean of expression, mutual information, or a composite score), is the most appropriate operationalization of BDP activity.
- **Why it matters** The entire supervised learning framework depends on the validity of the labels. If the PCC-based labels do not faithfully represent biologically meaningful BDP activity, the models may be learning to predict an artifact of the metric rather than a genuine regulatory property.
- **Resolution test** The authors should demonstrate that their PCC-based classification is robust to alternative activity definitions. For example, they could re-run the analysis using a threshold on minimum expression level, or use a rank-based composite score, and show that model performance and conclusions are consistent.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Statistical rigor / Model comparison
- **Claim pointer** "Evo2 embeddings outperform all baselines" and the performance comparisons in Fig. 3b.
- **Evidence pointer** Fig. 3b; Methods, "Supervised model training and cross-species evaluation"
- **Concern** The manuscript reports mean AUROC with standard deviation across five cross-validation folds, but no statistical significance testing is described for the comparison between Evo2 embeddings and baseline methods. Given that the differences between Evo2 and TFBS features appear modest in some regimes (based on the text description), it is unclear whether these differences are statistically meaningful. Additionally, the hyperparameter tuning procedure for the baselines is not described in sufficient detail to rule out suboptimal baseline configurations.
- **Why it matters** The claim that Evo2 embeddings are superior to existing approaches is a key contribution. Without proper statistical testing and assurance that baselines were fairly optimized, this claim is not fully established.
- **Resolution test** The authors should perform paired statistical tests (e.g., Wilcoxon signed-rank test across folds) comparing Evo2 against each baseline at each label ratio, and report the resulting p-values. They should also describe the hyperparameter search space for LightGBM and CNN baselines to demonstrate that these models were given a fair chance to perform well.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Interpretability / Claim support
- **Claim pointer** "Sparse autoencoder analysis links Evo2 embeddings to nucleosome positioning and species-specific transcription factor landscapes"
- **Evidence pointer** Methods, "Sparse autoencoder analysis of gLM latent features"; Fig. 5
- **Concern** The SAE analysis identifies correlations between latent features and nucleosome affinity or TFBS occupancy, but the manuscript does not establish causality or even directionality. A correlation between a latent feature and nucleosome affinity does not demonstrate that the model uses nucleosome positioning to make predictions. Furthermore, the selection of "representative features" with the highest absolute correlation coefficients is potentially cherry-picking, and the manuscript does not report how many features were tested or how the significance of these correlations was assessed.
- **Why it matters** The interpretability analysis is presented as providing "insight into sequence determinants underlying BDP activity." If the analysis only shows correlational structure without demonstrating that these features are causally involved in predictions, the interpretability claim is overstated.
- **Resolution test** The authors should perform ablation or intervention experiments, such as perturbing the identified SAE features and measuring the change in model predictions, or using attribution methods (e.g., gradient-based saliency) to confirm that nucleosome-related features contribute to predictions. They should also report the full distribution of correlation coefficients and the false discovery rate.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** Experimental validation / Statistical power
- **Claim pointer** "in planta validation in Spartina alterniflora confirms predicted high-activity BDPs"
- **Evidence pointer** Fig. 4; Methods, "Experimental validation in Spartina alterniflora"
- **Concern** The experimental validation uses only 20 predicted high-activity and 20 predicted low-activity candidates, with at least 4 independent experiments per construct. The manuscript reports that 15 of 16 validated high-activity BDPs showed bidirectional expression, and 10 of 13 low-activity candidates showed little or no dual-strand regulation. However, the criteria for "validated" versus "failed" are not clearly defined. Specifically, what fluorescence intensity threshold distinguishes "comparable bidirectional expression" from "substantially different fluorescence between strands"? The manuscript also does not report the false positive and false negative rates in a confusion-matrix format, which would be more informative.
- **Why it matters** The experimental validation is a critical component of the paper, as it claims to confirm the model's predictions in a real biological system. Without clear, pre-specified criteria for success and a more complete reporting of outcomes, the validation is difficult to assess.
- **Resolution test** The authors should provide a clear definition of what constitutes a "successful" validation (e.g., both reporters above a threshold relative to negative control), report the full 2x2 contingency table of predictions versus outcomes, and discuss the implications of the observed false positive and false negative rates.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity / Reproducibility
- **Affected element** BDP identification criteria
- **Evidence pointer** Methods, "Genomic data and bidirectional promoter (BDP) identification"
- **Issue** The criteria for defining "overlapping genes" versus "non-overlapping pairs" are not fully specified. It is unclear how overlapping genes are defined at the genomic level (e.g., any overlap in exonic or genic regions?) and whether the 1 kb threshold applies to the intergenic distance between the two TSSs or to the distance between the gene bodies.
- **Required correction** Please provide explicit definitions of overlapping and non-overlapping gene pairs, and clarify the exact genomic interval used to define the promoter region for each pair.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Technical detail
- **Affected element** CNN architecture
- **Evidence pointer** Methods, "CNN-based BDP activity prediction"
- **Issue** The CNN architecture is described only in general terms ("convolutional layers served as de novo motif detectors; max-pooling reduced dimensionality; fully connected layers integrated features"). The number of layers, filter sizes, pooling strategies, and regularization techniques are not specified.
- **Required correction** Please provide a detailed description of the CNN architecture, including layer dimensions, activation functions, dropout rates, and training hyperparameters, to ensure reproducibility.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Performance metrics
- **Evidence pointer** Fig. 3b; Methods
- **Issue** The manuscript reports AUROC, F1-score, and accuracy, but does not report precision and recall separately. Given that the dataset is balanced by construction, F1-score is informative, but precision and recall would help understand the types of errors the model makes.
- **Required correction** Please report precision and recall alongside F1-score, or provide a precision-recall curve for the main model configuration.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Interpretability / Clarity
- **Affected element** SAE feature selection
- **Evidence pointer** Fig. 5b-e; Methods
- **Issue** The manuscript states that "representative features" with the highest absolute correlation coefficients are shown, but it is unclear how many features were examined and whether the chosen features are robust across species or specific to individual species.
- **Required correction** Please report the total number of SAE features tested, the distribution of correlation coefficients, and whether the same features are consistently correlated across all four species.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Experimental detail
- **Affected element** S. alterniflora validation
- **Evidence pointer** Methods, "Experimental validation in Spartina alterniflora"
- **Issue** The manuscript states that "measurements affected by tissue damage or detection failure were not included" but does not specify how these cases were identified or how many were excluded. This introduces potential selection bias.
- **Required correction** Please describe the criteria for excluding measurements and report the number of excluded data points per construct.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Literature context
- **Affected element** Discussion
- **Evidence pointer** Discussion section
- **Issue** The discussion of previous BDP identification methods is brief. A more thorough comparison with existing computational approaches for promoter prediction (e.g., PromoterExplorer, CNNPromoter) would help position the novelty of this work.
- **Required correction** Please expand the discussion to include a more detailed comparison with prior computational methods for promoter and BDP prediction.

### Technical failings that need to be addressed before the case is established
1. Potential data leakage in cross-species validation due to sequence homology between training and test sets (R1-M1).
2. Lack of statistical significance testing for model comparisons (R1-M3).
3. Unclear criteria for experimental validation success in S. alterniflora (R1-M5).
4. The PCC-based label definition requires robustness checks against alternative activity measures (R1-M2).

### Assessment against Nature-style criteria
- **Originality**: The application of a genomic language model to BDP activity prediction is novel. While language models have been applied to promoter prediction before, the specific focus on bidirectional promoters and the cross-species transfer analysis represent a meaningful advance. The SAE-based interpretability approach is also timely.
- **Scientific importance**: Understanding the sequence determinants of BDP activity has implications for gene regulation, genome annotation, and synthetic promoter design. The demonstrated cross-species transferability, if confirmed, would be valuable for non-model species. The importance is moderate to high, though the work is incremental in its conceptual framing.
- **Interdisciplinary readership**: The work bridges deep learning, regulatory genomics, and plant biology. The writing is accessible to a broad audience, though some sections (particularly the SAE analysis) may be challenging for non-specialists. The potential readership spans computational biologists and plant molecular biologists.
- **Technical soundness**: The overall framework is sound, but the concerns raised above regarding data leakage, statistical testing, and label definition need to be addressed. The experimental validation is a strength, but the reporting of outcomes needs to be more rigorous.
- **Readability for nonspecialists**: The manuscript is generally well written. The figures, based on the legends, appear well designed. The abstract and introduction are clear. The methods section is appropriately detailed, though the SAE section could benefit from a brief conceptual explanation for non-experts.

### Recommendation posture
Supportive if technical concerns are resolved. The core idea is promising and the experimental validation is a significant strength. However, the potential data leakage issue in cross-species validation and the lack of statistical rigor in model comparisons must be addressed before the claims can be fully accepted. The interpretability analysis, while interesting, needs to be strengthened to support the causal claims made in the discussion.

## Risk / unsupported claims
1. The claim that Evo2 embeddings "capture conserved regulatory patterns across plant species" is not fully supported without addressing the potential data leakage issue in cross-species validation.
2. The claim that SAE analysis "links Evo2 embeddings to nucleosome positioning and species-specific transcription factor landscapes" is based on correlational evidence only and does not establish that these features are causally involved in model predictions.
3. The claim that "in planta validation confirms predicted high-activity BDPs" is based on a relatively small sample size (20 candidates per class) and lacks clearly pre-specified success criteria.
4. The statement that "Evo2 embeddings outperform all baselines" is not supported by statistical significance testing.
5. The claim that the workflow "could incorporate complementary modalities such as chromatin accessibility or methylation embeddings" is speculative and not demonstrated in this work.