## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no methods, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors introduce SOLARIS, a zero-parameter physical framework that derives calibrated single- and multi-site binding free-energy change (ΔΔG) landscapes from a single short wild-type explicit-solvent molecular dynamics ensemble. The method is claimed to outperform parameter-trained models, AMBER thermodynamic integration, and FEP+ at substantially reduced computational cost, and to improve binder hit rates in AlphaFold 3-filtered designs.
- **Visible evidence base** Abstract text only; no figures, tables, methods, or data files were supplied
- **Missing materials affecting confidence** Full manuscript, methods description, all figures and tables, benchmark definitions, statistical analyses, and code or data availability statements

## Reviewer
- **Overall assessment** The abstract presents an ambitious and potentially impactful claim: a zero-parameter, physics-based method that extracts accurate binding free-energy changes from a single short simulation. The reported performance metrics are striking, including order-of-magnitude computational savings and broad benchmark coverage. However, the abstract alone provides insufficient detail to evaluate the physical basis, the calibration procedure, the benchmark construction, or the statistical robustness of the reported comparisons. Several claims are stated without supporting quantitative context, and the absence of methodological detail precludes verification of the central mechanism. The work is likely of interest to the computational biophysics and protein engineering communities, but the case is not established from the supplied material.
- **Who would be interested in the results, and why** Computational biophysicists and cheminformaticians developing or benchmarking free-energy methods; protein engineers and antibody designers seeking rapid mutational triage tools; structural biologists using AlphaFold 3 for design pipelines who require downstream energetic filtering; and method developers interested in continuum electrostatics and dielectric scaling approaches.
- **Major strengths** The proposed framework is conceptually elegant, requiring no fitted parameters and using only a single short wild-type ensemble. The reported benchmark breadth, covering 544 substitutions across 41 complexes and eight residue classes, is substantial. The computational cost reductions relative to established methods, if reproducible, would be practically significant. The claimed separation of binding energetics from monomer stability addresses a known limitation in data-driven scoring.
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** "Dipolar-ionic screening and pre-exponential scaling of electrostatic and Lennard-Jones energies by water's inverse optical dielectric constant calibrate all residue types"
  - **Evidence pointer** Methods section not provided
  - **Concern** The physical mechanism underlying the calibration is described only at a high level. The use of the inverse optical dielectric constant as a pre-exponential scaling factor for both electrostatic and Lennard-Jones terms is unusual and not standard in molecular mechanics force fields. No derivation, validation, or sensitivity analysis is presented.
  - **Why it matters** The central novelty of the method rests on this calibration scheme. Without a clear derivation and demonstration that the scaling is physically justified and robust across residue types and environments, the method's generality cannot be assessed.
  - **Resolution test** Provide a detailed derivation of the scaling factors, show how they arise from continuum electrostatics, and present sensitivity analyses demonstrating that results are not critically dependent on the specific dielectric value chosen.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** "SOLARIS lowers error across all eight residue classes, outperforms parameter-trained models without shrinkage bias and preserves energetic signs"
  - **Evidence pointer** Benchmark results not provided
  - **Concern** The abstract reports aggregate performance improvements but provides no error metrics, no definition of "error," no comparison baselines with specific values, and no statistical significance testing. The claim of outperforming "parameter-trained models" is vague, as the identity and training of these models are not specified.
  - **Why it matters** Without quantitative error values, baseline definitions, and uncertainty estimates, the performance claims cannot be evaluated or reproduced. The absence of statistical testing leaves open the possibility that reported improvements are within noise.
  - **Resolution test** Report per-residue-class error metrics (e.g., RMSE, Pearson correlation) with confidence intervals, specify all comparator models and their training data, and include statistical tests for significance of differences.
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** "It outperforms AMBER thermodynamic integration at 55.6-fold lower logged GPU cost, matches 10- and 100-ns FEP+ with 137- to 1,368-fold less molecular dynamics sampling"
  - **Evidence pointer** Computational cost comparisons not provided
  - **Concern** The computational cost comparisons are presented as precise ratios, but the underlying measurements, hardware specifications, software versions, and simulation protocols are not described. The phrase "logged GPU cost" is ambiguous, and the basis for the sampling reduction factors is unclear.
  - **Why it matters** Computational efficiency is a major selling point of the method. If the cost comparisons are not rigorously defined and measured under controlled conditions, the claimed advantages cannot be verified or compared against other methods.
  - **Resolution test** Provide a detailed table of computational costs with hardware, software, wall-clock time, and GPU-hours for each method, and describe the exact protocol used for each comparison.
  - **Concern ID** R1-M4
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Scientific importance
  - **Claim pointer** "Paired with trajectory pose stability across 92 AlphaFold 3-filtered designs, it nearly doubles binder hit rates across five held-out targets"
  - **Evidence pointer** Design validation results not provided
  - **Concern** The claim of nearly doubling binder hit rates is potentially the most impactful result for the protein design community, but no details are given on the design pipeline, the definition of "hit," the experimental validation method, or the statistical significance of the improvement.
  - **Why it matters** If this claim is robust, it would represent a significant advance in computational binder design. However, without experimental details and statistical context, the result cannot be distinguished from a small-sample artifact.
  - **Resolution test** Provide the full design and validation protocol, including the number of designs tested per target, the hit criteria, the experimental assay, and confidence intervals or p-values for the hit-rate improvement.
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Readability for nonspecialists
  - **Affected element** Abstract terminology
  - **Evidence pointer** Abstract, first paragraph
  - **Issue** Terms such as "dipolar-ionic screening," "pre-exponential scaling," and "inverse optical dielectric constant" are used without definition or context, which may limit accessibility for readers outside computational biophysics.
  - **Required correction** Add brief parenthetical explanations or a schematic figure in the full manuscript to clarify these concepts for a broader audience.
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Technical soundness
  - **Affected element** Benchmark composition
  - **Evidence pointer** Abstract, "544 substitutions in 41 soluble and membrane complexes"
  - **Issue** The abstract does not specify how many of the 41 complexes are membrane proteins versus soluble, nor whether the substitution set is balanced across residue types and positions.
  - **Required correction** Provide a breakdown of the benchmark composition in the full manuscript, including the distribution of substitutions across complexes and residue types.
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Technical soundness
  - **Affected element** Multi-site claim
  - **Evidence pointer** Abstract, "resolves 209 multi-site combinations"
  - **Issue** The nature of the "multi-site combinations" is not described, including the number of simultaneous mutations per combination and whether these are additive or synergistic cases.
  - **Required correction** Specify the composition of the multi-site benchmark and how non-additive coupling is quantified and validated.
  - **Concern ID** R1-m4
  - **Severity** Minor
  - **Axis** Reproducibility
  - **Affected element** Data and code availability
  - **Evidence pointer** Not stated in abstract
  - **Issue** No statement is made regarding availability of the SOLARIS code, input files, or benchmark datasets, which is essential for reproducibility.
  - **Required correction** Include a data and code availability statement in the full manuscript.
- **Technical failings that need to be addressed before the case is established** R1-M1 (calibration mechanism not derived or validated), R1-M2 (performance claims lack quantitative metrics and statistical testing), R1-M3 (computational cost comparisons not rigorously defined), R1-M4 (binder hit-rate claim lacks experimental and statistical detail)
- **Assessment against Nature-style criteria**  
  *Originality*: The concept of a zero-parameter, single-ensemble approach to binding energetics is novel and distinct from both data-driven scoring and alchemical free-energy methods.  
  *Scientific importance*: If validated, the method could substantially lower the computational barrier to accurate mutational scanning, with broad implications for protein engineering and drug discovery.  
  *Interdisciplinary readership*: The work bridges molecular simulation, machine learning, and protein design, and would appeal to multiple communities, though the abstract's technical density may limit initial accessibility.  
  *Technical soundness*: Not assessable from the abstract alone; the central calibration mechanism and all performance claims require detailed methodological and statistical support.  
  *Readability for nonspecialists*: The abstract is dense and uses specialized terminology without explanation; improvements are needed for broader comprehension.
- **Recommendation posture** Currently not established from the provided evidence. The conceptual framework is promising and the reported results are potentially significant, but the abstract alone does not provide sufficient methodological detail, quantitative results, or statistical validation to support the central claims. A full manuscript with detailed methods, benchmark definitions, and statistical analyses would be required to assess whether the case can be made.

## Risk / unsupported claims
- The claim that SOLARIS "calibrates all residue types" via the described dielectric scaling is unsupported without a derivation and validation.
- The claim of outperforming "parameter-trained models" is unsupported because the comparator models are not identified.
- The specific computational cost ratios (55.6-fold, 137- to 1,368-fold) are unsupported without measurement details.
- The claim of "nearly doubles binder hit rates" is unsupported without experimental protocol and statistical context.
- The claim of "preserves energetic signs" is unsupported without a definition of sign accuracy and error rates.
- The generalizability of the method to membrane proteins is asserted but not separately quantified.