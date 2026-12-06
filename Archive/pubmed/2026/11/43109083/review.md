## Review setup
- **Input scope** Full manuscript text (Abstract, Introduction, Materials and Methods, Results, Discussion) without supplementary figures, tables, or methods
- **Assessment boundary** Scientific claims, experimental design, data interpretation, and technical soundness as presented in the main text; supplementary materials referenced but not independently verifiable
- **Shared manuscript claim summary** The authors report that a variational autoencoder (VAE) trained on LuxR-family DNA-binding domains can generate transcriptional activator proteins with hybrid DNA-binding specificity, enabling dual activation of both lux and las promoters. They support this with in vivo reporter assays, sort-seq experiments, structural predictions, and molecular dynamics simulations.
- **Visible evidence base** Main text figures (Figs 1–5) described but not shown; Supplementary Tables S1–S4 and Supplementary Figures S1–S11 referenced; no raw data, sequence lists, or statistical outputs provided in the manuscript text
- **Missing materials affecting confidence** All figures and supplementary materials; raw sort-seq data; VAE training details and hyperparameters; plasmid construction details; statistical test outputs; AlphaFold3 prediction confidence metrics; MD simulation convergence data

## Reviewer
- **Overall assessment** This manuscript presents a conceptually interesting application of variational autoencoders to generate hybrid transcription factor variants with altered promoter specificity. The central claim, that latent-space interpolation between LuxR and LasR DNA-binding domains can yield functional proteins with dual promoter recognition, is potentially significant for synthetic biology. However, the evidence as presented in the text alone is insufficient to fully establish this claim. Key experimental details, quantitative data, and validation metrics are relegated to supplementary materials that were not available for review. The manuscript would benefit from clearer presentation of the screening strategy, more rigorous statistical analysis of the sort-seq data, and direct biochemical evidence of DNA-binding specificity.

- **Who would be interested in the results, and why** Researchers in synthetic biology, protein engineering, and computational protein design would find these results relevant. The demonstration that latent-space interpolation can generate functional hybrid transcription factors addresses a fundamental question about sequence-function relationships in DNA-binding proteins. Those working on genetic circuit design would be interested in the potential for compact regulatory nodes with multi-promoter specificity. The broader protein engineering community may find the VAE-based approach applicable to other protein families.

- **Major strengths**
  1. The conceptual framing is clear and addresses a genuine gap in synthetic biology: the reliance on orthogonal parts limits circuit complexity, and hybrid regulators could expand design space.
  2. The combination of computational design (VAE), high-throughput screening (sort-seq), and structural analysis (AlphaFold3 + MD) represents a comprehensive modern approach.
  3. The authors acknowledge limitations honestly, including the inability to purify LasR DBD and the monomeric behavior of the designed variants.
  4. The comparison with ancestral sequence reconstruction provides useful context for why VAE-based interpolation may offer advantages.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "we show that a variational autoencoder (VAE) trained on LuxR-family DNA-binding domains can generate transcriptional activators with hybrid and partially novel promoter-recognition properties"
- **Evidence pointer** Results section, Figures 2 and 3; location not provided
- **Concern** The central claim of hybrid promoter recognition rests on data presented in figures that were not available for review. The text describes activity measurements for 18 initial constructs and 120 sort-seq variants, but the actual activity values, fold-changes, and statistical significance are not reported in the manuscript text. The statement that "a subset of functional variants exhibited dual promoter activation" is vague without quantitative thresholds for what constitutes "activation" or "dual activation."
- **Why it matters** Without quantitative activity data and clear criteria for classifying variants as "dual activators," the central claim cannot be evaluated. The distinction between genuine dual specificity and weak, non-specific activation is critical.
- **Resolution test** Provide the actual activity measurements for all tested variants, define quantitative thresholds for activation at each promoter, and show statistical comparisons between variants and parental controls.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical validation
- **Claim pointer** "Sort-seq assays together with individual in vivo assays revealed that a subset of functional variants exhibited dual promoter activation while maintaining sequence-selective DNA recognition"
- **Evidence pointer** Results section, Figures 3 and 5; location not provided
- **Concern** The sort-seq methodology is described only briefly. The manuscript states that cells were sorted into eight fluorescence bins and that activity scores were calculated, but the normalization procedure, the number of biological replicates, the sequencing depth, and the statistical framework for comparing activity distributions are not described in the main text. The claim of "sequence-selective DNA recognition" requires demonstration that the variants do not simply bind DNA non-specifically.
- **Why it matters** Sort-seq data can be noisy and prone to artifacts. Without detailed methodology and quality metrics, the reliability of the activity scores and the conclusions drawn from them cannot be assessed.
- **Resolution test** Provide complete sort-seq methodology including replicate numbers, sequencing depth, normalization strategy, and statistical tests. Show that the observed activity differences are reproducible and significant.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Mechanistic interpretation
- **Claim pointer** "Together with structural analyses based on AlphaFold3 predictions and molecular dynamics simulations, we reveal the molecular basis underlying the DNA-binding properties of these hybrid proteins"
- **Evidence pointer** Results section, Figure 3D and Supplementary Figures S6–S7; location not provided
- **Concern** The structural analysis relies entirely on AlphaFold3 predictions without experimental validation. The manuscript reports backbone RMSDs of 0.91–1.28 Å when superposed onto the TraR crystal structure, but AlphaFold3 confidence metrics (pLDDT, PAE) are not reported. The MD simulations are described as showing "reproducible patterns" but no quantitative metrics (e.g., binding free energies, hydrogen bond occupancy) are provided in the text.
- **Why it matters** Computational predictions, especially for protein-DNA complexes, can be unreliable. Without confidence metrics and quantitative MD analysis, the proposed molecular basis for hybrid specificity remains speculative.
- **Resolution test** Report AlphaFold3 confidence scores, provide quantitative MD metrics (e.g., hydrogen bond occupancy, interaction energies), and ideally validate key predictions with mutagenesis experiments.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Scope of validation
- **Claim pointer** "these results provide a data-driven strategy for exploring functional intermediate sequences between closely related proteins"
- **Evidence pointer** Discussion section; location not provided
- **Concern** The manuscript validates the approach on a single pair of parental proteins (LuxR and LuxR). The authors mention that additional pairs were assessed "at the sequence level" (Supplementary Figure S11A), but no functional validation is presented for other pairs. The generality of the approach is therefore not established.
- **Why it matters** The claim of a general strategy requires demonstration across multiple protein pairs. Sequence-level analysis alone cannot confirm functional relevance.
- **Resolution test** Provide functional validation for at least one additional protein pair, or temper the claim to reflect the current scope of validation.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Methods description
- **Evidence pointer** Materials and Methods, "Model building and validation using VAE"; location not provided
- **Issue** The VAE architecture is described only by reference to "previous studies" and supplementary methods. The equation for the loss function is mentioned but not shown in the text.
- **Required correction** Include the loss function equation and a brief description of the architecture in the main text, or provide a more detailed summary in the main text rather than relying entirely on supplementary materials.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Data presentation
- **Affected element** Results section
- **Evidence pointer** Results, "Design of hybrid transcriptional activators"; location not provided
- **Issue** The manuscript states that "only 39 of the 6598 hybrids (0.6%) were pure two-parent mosaics" but does not explain the significance of this metric or how it relates to the functional outcomes.
- **Required correction** Clarify why the proportion of pure mosaics is relevant and how it supports the claim of non-trivial sequence generation.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Interpretation
- **Affected element** Discussion
- **Evidence pointer** Discussion, paragraph 3; location not provided
- **Issue** The discussion of potential applications in genetic circuits is speculative and not directly supported by the data presented. Statements about "signal-integrating AND/OR-like nodes" and "XOR/NOR-type behaviors" are not grounded in any experimental demonstration.
- **Required correction** Either provide proof-of-concept demonstrations of circuit applications or clearly label these as future possibilities rather than implications of the current work.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Methods
- **Evidence pointer** Materials and Methods, "In vivo assays"; location not provided
- **Issue** The manuscript mentions that "some of individual fluorescent colonies were isolated" for the initial 18-construct screen, but the selection criteria and the number of colonies analyzed are not specified.
- **Required correction** Provide details on colony selection, the number of biological replicates, and the criteria for proceeding to quantitative analysis.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Statistical rigor
- **Affected element** Results, sort-seq analysis
- **Evidence pointer** Results, "Screening VAE-designed variants"; location not provided
- **Issue** The manuscript reports activity scores from sort-seq but does not describe the statistical methods used to compare activity distributions across variants or to identify significant differences.
- **Required correction** Describe the statistical framework used to analyze sort-seq data, including any multiple-testing corrections.

## Risk / unsupported claims
- The claim of "hybrid and partially novel promoter-recognition properties" cannot be fully evaluated without the actual activity data and sequence information for the designed variants.
- The statement that variants "maintain sequence-selective DNA recognition" is not supported by direct binding data in the main text; EMSA results are mentioned but not shown.
- The molecular basis for altered specificity, based on AlphaFold3 and MD simulations, is speculative without experimental validation or confidence metrics.
- The claim that the approach represents a general "data-driven strategy" is not established given that functional validation is limited to a single protein pair.
- The comparison with ASR-derived candidates is mentioned but the data are only in supplementary materials, making the claimed advantage of VAE over ASR unverifiable from the main text.
- The potential for applications in genetic circuits is speculative and not demonstrated experimentally.