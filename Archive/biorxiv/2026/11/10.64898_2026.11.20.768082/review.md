## Review setup

- **Input scope** Full manuscript text including abstract, introduction, materials and methods, results, discussion, conclusion, data availability, and supporting information descriptions
- **Assessment boundary** Scientific validity, methodological rigor, reproducibility, and claims substantiation based solely on the provided manuscript content
- **Shared manuscript claim summary** The authors present an integrative computational framework that combines single-cell CRISPRi perturbation data (GSE224986) with ENCODE ChIP-seq transcription factor binding priors to reconstruct a tripartite TF-enhancer-target gene regulatory network in triple-negative breast cancer (TNBC), identify master transcriptional regulators, benchmark against existing methods, and propose combination epigenetic therapies through in silico perturbation modeling
- **Visible evidence base** Abstract, full introduction, complete materials and methods, complete results, discussion, conclusion, data availability statement, and supporting information inventory
- **Missing materials affecting confidence** Figures 1-8 and Tables 1-7 are referenced but not provided; Supplementary Notes, Data files, and Display files are listed but not accessible; no code repository contents were reviewed; no raw data or intermediate analysis outputs were available for verification

## Reviewer

- **Overall assessment** This manuscript addresses a genuinely important problem in regulatory genomics: the integration of interventional perturbation data with physical binding priors to infer causal gene regulatory networks. The conceptual framework is sound and the motivation is clinically relevant. However, the current version has several critical gaps that prevent full evaluation of the claims. The most significant issues are the absence of all figures and tables from the review package, which makes it impossible to verify the quantitative results, and several methodological ambiguities that need clarification. The benchmarking claims are strong but cannot be fully assessed without seeing the actual performance comparisons. The clinical validation section is promising but the sample sizes and statistical approach need more detail. The in silico therapeutic combination modeling is interesting but the leap from network topology to therapeutic claims requires more careful framing. Overall, this is a potentially valuable contribution that needs substantial revision and additional validation before the claims can be considered established.

- **Who would be interested in the results, and why** Computational biologists and bioinformaticians working on gene regulatory network inference will be interested in the methodological integration of perturbation data with binding priors. Cancer biologists studying TNBC transcriptional regulation will find the prioritized master regulators and network architecture relevant. Researchers in the growing field of single-cell CRISPR screens will be interested in the analytical framework for extracting regulatory information from perturbation datasets. Clinicians and translational researchers focused on epigenetic therapies for TNBC may find the combination therapy predictions of interest, though these require experimental validation. The work also speaks to the broader community interested in causal inference in genomics.

- **Major strengths** The conceptual integration of interventional CRISPRi data with physical binding priors is a thoughtful and methodologically sound approach to a known limitation of observational network inference. The scale of the analysis, with nearly 100,000 cells and over 11,000 sgRNAs, is substantial. The explicit acknowledgment of the distinction between interventional and observational evidence in the causal framework is commendable. The benchmarking against multiple baseline methods is appropriate. The clinical validation in independent cohorts strengthens the translational relevance. The authors are transparent about limitations, particularly regarding the observational nature of TF-enhancer binding data and the need for experimental validation of therapeutic predictions.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence completeness
- **Claim pointer** The manuscript claims specific quantitative results including 5,935 physical TF-enhancer edges, 383,757 functional enhancer-gene edges, 542,760 unique TF-target gene functional pairs, AUROC = 0.8999, AUPRC = 0.8745, and R² = 0.473 for in silico knockout validation
- **Evidence pointer** Figures 1-8, Tables 1-7, location not provided in the review package
- **Concern** All figures and tables referenced in the results section are absent from the provided manuscript package. The quantitative claims listed above cannot be verified without access to the actual data visualizations, performance curves, and statistical summaries. This is a fundamental limitation that prevents assessment of whether the reported numbers are accurate, whether the benchmarking was conducted fairly, and whether the network statistics are biologically meaningful.
- **Why it matters** The central claims of the paper rest entirely on these quantitative results. Without the ability to examine the figures and tables, it is impossible to evaluate whether the reported performance metrics are credible, whether the network reconstruction is biologically plausible, or whether the clinical associations are robust. The absence of this evidence makes the manuscript currently unevaluable in its core claims.
- **Resolution test** The authors must provide all figures and tables in a revised submission. The reviewers must be able to examine the benchmarking curves, the network visualizations, the survival analysis plots, and the summary statistics tables to verify the claims.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodological rigor
- **Claim pointer** The manuscript claims that the tripartite network reconstruction achieves "causal" regulatory inference by integrating interventional enhancer perturbation data with observational TF binding priors
- **Evidence pointer** Materials and Methods, "Triangulated Causal Tripartite Network Inference" section
- **Concern** The causal interpretation of the TF-enhancer-target gene tripartite network is not fully justified. While the enhancer-target gene relationship is indeed interventional under CRISPRi, the TF-enhancer relationship is explicitly acknowledged as observational. The composite weight formula multiplies ChIP-seq binding confidence with perturbation effect sizes, but this does not establish causality for the TF-enhancer edge. The manuscript claims to resolve "causal identifiability" but the framework does not actually identify causal direction for the TF-enhancer relationship. The language throughout the results and discussion sections uses causal terminology that overstates what the evidence supports.
- **Why it matters** The causal framing is central to the paper's contribution. If the TF-enhancer edges are not causally identified, then the "causal network" is actually a hybrid of interventional and correlational evidence. This distinction matters for downstream interpretation, particularly for the therapeutic predictions. Overstating causal certainty could mislead readers about the strength of the regulatory relationships identified.
- **Resolution test** The authors should either provide a formal causal identification argument for the TF-enhancer relationship, or revise the language throughout to accurately reflect that only the enhancer-target gene edges are causally identified while TF-enhancer edges represent physical binding priors that are not causally established.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Validation adequacy
- **Claim pointer** The manuscript claims that in silico knockout simulations correlate with experimental CRISPRi responses (R² = 0.473, Pearson r = 0.688, p = 3.37 × 10⁻¹²², N = 864 target genes) and that this validates the predictive fidelity of the learned causal weights
- **Evidence pointer** Results, "In Silico Knockout Simulation and Clinical Prognostic Validation" section
- **Concern** The in silico knockout validation appears to be circular. The model was trained on the CRISPRi perturbation data, and the in silico knockout simulation sets causal weights to zero and predicts expression changes that are then compared to the same experimental data used for training. This is not an independent validation. The R² = 0.473, while statistically significant, indicates that over half of the variance is unexplained. The manuscript does not describe any held-out validation strategy for this specific analysis, and the benchmarking section mentions held-out test targets but the relationship between that held-out set and the 864 genes used for the knockout correlation is unclear.
- **Why it matters** The validation claim is central to establishing that the network has predictive value. If the validation is circular or confounded by training data overlap, the R² value does not demonstrate generalizable predictive performance. This affects the credibility of the network as a tool for generating testable hypotheses.
- **Resolution test** The authors must clarify whether the 864 genes used for knockout validation were held out from model training. If not, they should provide validation on truly held-out data. They should also describe the cross-validation strategy more precisely and report performance metrics on independent test sets.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Clinical claim support
- **Claim pointer** The manuscript claims that master regulator signatures significantly stratify overall survival in TNBC patients from METABRIC (n = 320) and TCGA-BRCA (n = 160) cohorts, and that combination epigenetic therapy could achieve 93% disruption of oncogenic regulatory connectivity
- **Evidence pointer** Results, "In Silico Knockout Simulation and Clinical Prognostic Validation" and "In Silico Therapeutic Target Vulnerability Mapping" sections
- **Concern** The clinical validation is based on relatively small TNBC subsets (n = 320 and n = 160). The manuscript does not report whether these analyses were pre-specified or exploratory, how multiple testing was handled across the many regulators tested, or whether the survival associations were adjusted for relevant confounders beyond age, stage, and nodal status. The 93% disruption claim is a topological network metric, not a biological efficacy measure, and the manuscript appropriately notes this in limitations, but the framing in the abstract and conclusion could mislead readers into overinterpreting therapeutic potential.
- **Why it matters** Clinical claims require rigorous statistical handling and appropriate caveats. Small sample sizes with multiple comparisons can produce false positives. The therapeutic disruption percentage could be misinterpreted as a measure of treatment efficacy rather than a network topology metric.
- **Resolution test** The authors should report the number of regulators tested, the multiple testing correction method, and the full multivariable model details. They should also clarify in the abstract and conclusion that the 93% figure represents in silico network disruption, not experimental therapeutic efficacy.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** Benchmarking fairness
- **Claim pointer** The manuscript claims that the proposed framework substantially outperforms GENIE3 (AUPRC = 0.6323, FDR = 35.73%) and co-expression correlation (AUPRC = 0.6814, FDR = 32.27%) in recovering held-out CRISPRi ground truth
- **Evidence pointer** Results, "Quantitative Benchmarking Against Baseline GRN Methods" section
- **Concern** The benchmarking comparison may not be entirely fair. GENIE3 and co-expression methods are designed for observational transcriptomic data and do not incorporate perturbation information. The proposed method has access to interventional data, which gives it an inherent advantage. The comparison would be more informative if it included methods that can also utilize perturbation data, such as other causal inference approaches or methods specifically designed for Perturb-seq analysis. Additionally, the manuscript does not describe the hyperparameter tuning process for the baseline methods, which could affect their performance.
- **Why it matters** The benchmarking claims are used to argue for the superiority of the proposed approach. If the comparison is not fair or does not include appropriate state-of-the-art alternatives, the conclusions about relative performance may not hold. This affects the contribution's significance relative to existing methods.
- **Resolution test** The authors should include additional baseline methods that can incorporate perturbation data, describe hyperparameter optimization for all methods, and discuss the inherent advantages and limitations of each approach in the comparison.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Methods description
- **Evidence pointer** Materials and Methods, "Single-Cell CRISPRi Dataset Acquisition" section
- **Issue** The manuscript states that data were acquired from GEO accession GSE224986 but does not provide the specific version or processing pipeline details for the raw data. The description of the quality control thresholds is present but the exact parameters for the "chunked CSR matrix" implementation are not specified.
- **Required correction** Provide the exact software versions, processing parameters, and a more detailed description of the data processing pipeline to ensure full reproducibility.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Survival analysis
- **Evidence pointer** Results, "In Silico Knockout Simulation and Clinical Prognostic Validation" section
- **Issue** The manuscript reports hazard ratios and p-values for survival stratification but does not report confidence intervals for all reported hazard ratios, nor does it describe the proportional hazards assumption testing.
- **Required correction** Report 95% confidence intervals for all hazard ratios and describe the diagnostic tests used to verify the proportional hazards assumption.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Terminology precision
- **Affected element** Abstract and throughout
- **Evidence pointer** Abstract, Results, Discussion
- **Issue** The term "causal" is used liberally throughout the manuscript, including in the title. Given that the TF-enhancer relationships are observational, the overall network is not fully causal. The abstract states "causal regulatory network inference" which overstates the methodology.
- **Required correction** Consider revising the title and abstract to use more precise terminology such as "integrative" or "perturbation-informed" rather than "causal" for the overall framework, while acknowledging the interventional nature of the enhancer-target gene component.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Figure accessibility
- **Affected element** All figures
- **Evidence pointer** Results section, figure callouts
- **Issue** The manuscript references Figures 1-8 but none were provided in the review package. This makes it impossible to assess the quality of the visualizations or the biological interpretations drawn from them.
- **Required correction** Ensure all figures are included in the submission and that they are of sufficient resolution and clarity for review.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Code availability
- **Affected element** GitHub repository
- **Evidence pointer** Data and Code Availability section
- **Issue** The GitHub repository is referenced but its contents were not reviewed. The manuscript claims the repository contains "documented, reproducible scripts" but this cannot be verified.
- **Required correction** Provide the repository contents or a detailed code description in the supplementary materials to allow verification of the computational pipeline.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Literature context
- **Affected element** Introduction and Discussion
- **Evidence pointer** Introduction, Discussion
- **Issue** The manuscript cites relevant literature but the introduction could benefit from a more comprehensive comparison with recent network inference methods that also integrate perturbation data, such as those developed for Perturb-seq analysis in other contexts.
- **Required correction** Expand the introduction and discussion to more thoroughly position this work relative to recent advances in perturbation-based network inference.

## Risk / unsupported claims

- The specific quantitative results (5,935 TF-enhancer edges, 383,757 enhancer-gene edges, 542,760 TF-target gene pairs, AUROC = 0.8999, AUPRC = 0.8745, R² = 0.473) cannot be verified without the figures and tables
- The claim of "causal" network inference is not fully supported for the TF-enhancer component, which relies on observational ChIP-seq binding data
- The in silico knockout validation may be circular if the 864 genes used for validation were included in model training
- The clinical survival stratification claims require additional statistical details to assess robustness
- The 93% therapeutic disruption claim represents network topology metrics, not experimental efficacy, and could be misinterpreted
- The benchmarking comparison may not include appropriate state-of-the-art methods that can utilize perturbation data
- The claim of reducing false discovery rates by 60-70% relative to baselines cannot be assessed without the benchmarking figures
- The generalizability of findings beyond the MDA-MB-231 cell line is not established
- The therapeutic combination predictions require experimental validation before clinical relevance can be claimed