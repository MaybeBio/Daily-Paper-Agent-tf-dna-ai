## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no full text, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors report a systematic computational study of cancer-associated histone mutations, combining mutation-frequency profiling, spatial clustering, alanine-scanning free energy predictions, and molecular dynamics simulations. They identify mutational hotspots, show limited overlap between energetically important sites and hotspots, and report mutation-specific dynamic perturbations in nucleosome dynamics and symmetry that are not captured by energetic sensitivity alone.
- **Visible evidence base** Abstract text only; no methodological details, quantitative results, or figure/table references are available
- **Missing materials affecting confidence** Full manuscript, all figures and tables, supplementary information, simulation protocols, statistical analysis details, and raw data

## Reviewer
- **Overall assessment** The abstract presents a potentially interesting hypothesis that cancer-associated histone mutations exert functional effects through dynamic perturbations rather than solely through energetic destabilization. However, the current evidence base is insufficient to evaluate the validity of the central claims. The abstract reports qualitative findings without quantitative support, and the relationship between the different analytical components is not clearly established. The work may be of interest to the chromatin biology and computational biophysics communities, but the case as presented is not yet established.
- **Who would be interested in the results, and why** Researchers studying chromatin structure and dynamics, cancer genomics, and epigenetic regulation would be interested. The proposed distinction between energetic sensitivity and dynamic consequences could inform how cancer-associated histone mutations are prioritized for functional studies. Computational biophysicists working on nucleosome simulations may also find the methodological framework relevant.
- **Major strengths** The study addresses an important and under-explored question regarding the structural and dynamic consequences of cancer-associated histone mutations in globular regions. The integration of multiple computational approaches is commendable. The finding that dynamic perturbations can occur despite modest global conformational changes is a potentially valuable insight that could reframe how such mutations are evaluated.
- **Major Concerns**  
  - **Concern ID** R1-M1  
  - **Severity** Major  
  - **Blocking** Yes  
  - **Axis** Evidence sufficiency  
  - **Claim pointer** The abstract claims that molecular dynamics simulations revealed mutation-specific changes in local and inter-chain conformational fluctuations and hydrogen bonding, with increased dynamic asymmetry between dyad-related histone halves in selected mutants.  
  - **Evidence pointer** Abstract only; no figure or table references provided  
  - **Concern** The abstract provides no quantitative metrics to support the claimed dynamic changes. No measures of fluctuation magnitude, hydrogen bond occupancy differences, or asymmetry indices are reported. The phrase "selected mutants" is vague and does not indicate how many or which mutations were analyzed.  
  - **Why it matters** Without quantitative evidence, the reader cannot assess the magnitude or statistical significance of the reported dynamic perturbations. The central claim that these changes are functionally relevant requires demonstration that they exceed simulation noise and are robust across replicates or conditions.  
  - **Resolution test** Provide quantitative values for conformational fluctuation changes, hydrogen bond occupancy differences, and asymmetry metrics for each simulated mutant, with appropriate error estimates and statistical comparisons against wild-type controls.  
  - **Concern ID** R1-M2  
  - **Severity** Major  
  - **Blocking** Yes  
  - **Axis** Statistical validity  
  - **Claim pointer** The abstract states that no statistically significant association was detected between energetically important sites and mutational hotspots under the tested definitions.  
  - **Evidence pointer** Abstract only; statistical methods not described  
  - **Concern** The abstract does not specify what statistical test was used, how the "tested definitions" were constructed, or what the statistical power was. The phrase "under the tested definitions" leaves open the possibility that alternative reasonable definitions would yield different conclusions.  
  - **Why it matters** The absence of a significant association is a key negative result that motivates the paper's central hypothesis. If the definitions are arbitrary or the test is underpowered, the conclusion that energetic sensitivity does not capture mutational consequences is not robust.  
  - **Resolution test** Describe the statistical framework, justify the definitions of hotspot and energetically important site, report effect sizes and confidence intervals, and include a power analysis or sensitivity analysis across alternative definitions.  
  - **Concern ID** R1-M3  
  - **Severity** Major  
  - **Blocking** Yes  
  - **Axis** Methodological transparency  
  - **Claim pointer** The abstract claims systematic integration of mutation-frequency profiling, spatial clustering, alanine-scanning free energy predictions, and molecular dynamics simulations.  
  - **Evidence pointer** Abstract only; no methods section available  
  - **Concern** No details are provided on the datasets used for mutation-frequency profiling, the criteria for defining hotspots, the force field and simulation length for molecular dynamics, the system setup, or the analysis protocols. The alanine-scanning method is not specified.  
  - **Why it matters** Reproducibility is a core requirement for computational studies. Without methodological details, the results cannot be independently verified, and the choice of parameters could substantially influence the conclusions.  
  - **Resolution test** Provide a complete methods section with dataset identifiers, simulation parameters, convergence criteria, and analysis scripts or detailed protocols.  
  - **Concern ID** R1-M4  
  - **Severity** Major  
  - **Blocking** No  
  - **Axis** Interpretive overreach  
  - **Claim pointer** The abstract concludes that mutation-induced dynamic perturbations may influence nucleosome interactions and regulatory-protein recognition, providing testable hypotheses for understanding their potential roles in chromatin regulation.  
  - **Evidence pointer** Abstract only; no functional or experimental data  
  - **Concern** The leap from simulated dynamic changes to potential effects on protein recognition and chromatin regulation is speculative. No experimental validation or even in silico binding predictions are presented to support this extrapolation.  
  - **Why it matters** While the authors appropriately frame this as hypothesis generation, the wording could be interpreted as implying a functional connection that is not demonstrated. The distinction between hypothesis and finding should be clearer.  
  - **Resolution test** Either temper the language to clearly indicate speculation or provide additional computational or experimental evidence linking the observed dynamic changes to altered binding or recognition.
- **Minor Comments**  
  - **Concern ID** R1-m1  
  - **Severity** Minor  
  - **Axis** Clarity  
  - **Affected element** Terminology  
  - **Evidence pointer** Abstract, "unilateral hotspot mutations"  
  - **Issue** The term "unilateral" is not standard in this context and its meaning is unclear. It could refer to mutations in one copy of a histone gene, mutations on one side of the nucleosome, or something else.  
  - **Required correction** Define the term explicitly or replace it with more standard terminology.  
  - **Concern ID** R1-m2  
  - **Severity** Minor  
  - **Axis** Precision  
  - **Affected element** Quantitative reporting  
  - **Evidence pointer** Abstract, "relatively modest alterations in global octamer conformation"  
  - **Issue** "Relatively modest" is subjective and not quantified. The reader cannot judge what constitutes modest in this context.  
  - **Required correction** Provide quantitative measures of global conformational change, such as root-mean-square deviation values, for the simulated systems.  
  - **Concern ID** R1-m3  
  - **Severity** Minor  
  - **Axis** Completeness  
  - **Affected element** Scope of mutations studied  
  - **Evidence pointer** Abstract, "representative unilateral hotspot mutations"  
  - **Issue** The abstract does not indicate how many mutations were simulated or how they were selected as representative. This limits the generalizability of the findings.  
  - **Required correction** State the number of mutations simulated and the criteria for selecting them as representative.  
  - **Concern ID** R1-m4  
  - **Severity** Minor  
  - **Axis** Context  
  - **Affected element** Literature framing  
  - **Evidence pointer** Abstract, opening sentence  
  - **Issue** The abstract does not situate the work within prior computational or experimental studies of histone mutations, making it difficult to assess novelty.  
  - **Required correction** Add brief context on what is already known about the structural effects of cancer-associated histone mutations.

## Technical failings that need to be addressed before the case is established
R1-M1, R1-M2, R1-M3. The absence of quantitative evidence, statistical detail, and methodological transparency prevents evaluation of the central claims. R1-M4 is a concern about interpretation but is not a technical failing per se.

## Assessment against Nature-style criteria
- **Originality** The idea that dynamic perturbations, rather than energetic destabilization, may underlie the effects of cancer-associated histone mutations is a potentially novel framing. However, the abstract does not clearly distinguish this from prior work on histone mutation effects, so the degree of originality cannot be fully assessed.
- **Scientific importance** If substantiated, the findings could have implications for understanding how cancer-associated mutations perturb chromatin function. The importance is moderate to high, but the current evidence does not yet establish the significance of the proposed dynamic effects.
- **Interdisciplinary readership** The topic bridges cancer genomics, chromatin biology, and computational biophysics, which could attract a broad readership. However, the abstract is written in a way that assumes familiarity with nucleosome structure and simulation methods, which may limit accessibility.
- **Technical soundness** Cannot be assessed from the abstract alone. The lack of methodological detail and quantitative results precludes evaluation of technical rigor.
- **Readability for nonspecialists** The abstract is reasonably clear but uses specialized terminology without sufficient context. The logical flow from methods to findings to implications is understandable, but the significance of the results is not made accessible to a general scientific audience.

## Recommendation posture
Currently not established from the provided evidence. The hypothesis is interesting and the study design is potentially valuable, but the abstract alone does not provide sufficient quantitative or methodological detail to support the central claims. The manuscript could become publishable if the full text addresses the concerns raised, particularly regarding quantitative evidence, statistical rigor, and methodological transparency.