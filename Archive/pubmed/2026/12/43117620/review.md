## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no access to full methods, figures, tables, or supplementary data
- **Shared manuscript claim summary** The authors report that NaCl stress (4 mM added at 32 h) increases welan gum yield in Sphingomonas sp. FM01 by 63%, up-regulates 11 biosynthetic genes and the QS-related luxR gene, and that a cyclic dipeptide, cyclo(L-Leu-L-Pro), putatively identified during fermentation, interacts with LuxR and enhances welan gum production when added exogenously.
- **Visible evidence base** Abstract text only; no experimental details, statistical analyses, or raw data are provided
- **Missing materials affecting confidence** Full methods, strain and culture details, RT-qPCR primer sequences and normalization, GC-MS and HPLC identification criteria, molecular docking parameters, EMSA conditions and controls, gene expression data after dipeptide addition, fermentation replicates, and statistical treatment

## Reviewer
- **Overall assessment** The abstract presents an interesting and potentially useful observation that NaCl stress and a cyclic dipeptide may enhance welan gum production through a quorum sensing-related mechanism. However, the evidence as presented is largely correlative and several key claims are not supported by sufficient detail. The identification of the signal molecule is only putative, the LuxR interaction is based on a single computational prediction with modest binding energy, and the causal link between cyclo(L-Leu-L-Pro), LuxR, and increased welan gum yield is not established. The work may be of interest to researchers in microbial polysaccharide production and quorum sensing, but the current abstract does not provide enough evidence to support the mechanistic conclusions.
- **Who would be interested in the results, and why** Researchers in microbial fermentation and biopolymer production, particularly those working on welan gum or related exopolysaccharides, would be interested in the practical yield improvement. Those studying quorum sensing in non-pathogenic bacteria and its role in metabolic regulation may also find the proposed QS-related mechanism of interest. The potential use of cyclic dipeptides as fermentation modulators could attract applied microbiologists and bioprocess engineers.
- **Major strengths** The reported yield increase of 63% is substantial and practically relevant. The combination of fermentation optimization, gene expression analysis, and putative signal molecule identification represents a multi-pronged approach. The use of multiple techniques (RT-qPCR, GC-MS, HPLC, molecular docking, EMSA) suggests a broad experimental effort.
- **Major Concerns**  
  - R1-M1  
  - R1-M2  
  - R1-M3  
  - R1-M4  
  - R1-M5
- **Minor Comments**  
  - R1-m1  
  - R1-m2  
  - R1-m3  
  - R1-m4
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3, R1-M4, R1-M5
- **Assessment against Nature-style criteria** Originality is moderate; the concept of using cyclic dipeptides to modulate polysaccharide production via QS is not entirely new but the specific application to welan gum under NaCl stress has some novelty. Scientific importance is limited by the lack of mechanistic depth and the correlative nature of the evidence. Interdisciplinary readership is possible but narrow, mainly spanning applied microbiology and bioprocess engineering. Technical soundness cannot be fully assessed from the abstract alone, but several claims are under-supported. Readability for nonspecialists is acceptable, though some terms and abbreviations are used without definition.
- **Recommendation posture** Currently not established from the provided evidence. The abstract suggests promising observations, but the mechanistic claims require substantial additional evidence and clarification before the case is convincing.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Evidence sufficiency  
- **Claim pointer** The authors claim that cyclo(L-Leu-L-Pro) was putatively identified as a QS-related signal molecule during welan gum fermentation.  
- **Evidence pointer** Abstract text, GC-MS and HPLC analyses  
- **Concern** The identification is described only as "putative" and no details are given on the criteria used for identification, such as retention time matching, mass spectral library scores, or comparison with authentic standards. Without these details, the identity of the molecule is not established.  
- **Why it matters** The entire mechanistic framework depends on the presence and identity of this cyclic dipeptide. If the identification is incorrect or ambiguous, the subsequent docking, EMSA, and gene expression experiments lose their foundation.  
- **Resolution test** Provide full GC-MS and HPLC data, including chromatograms, mass spectra, and comparison with authentic cyclo(L-Leu-L-Pro) standards, with clear acceptance criteria for identification.

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Causal inference  
- **Claim pointer** The authors suggest a possible association between QS-related regulation and enhanced welan gum production under NaCl stress, and later imply that cyclo(L-Leu-L-Pro) addition increases welan gum production.  
- **Evidence pointer** Abstract text, RT-qPCR and fermentation results  
- **Concern** The abstract reports that NaCl stress increases luxR expression and welan gum yield, and separately that cyclo(L-Leu-L-Pro) addition increases yield. However, no experiment is described that directly links NaCl stress to cyclo(L-Leu-L-Pro) production, or that shows the dipeptide is produced in response to NaCl. The causal chain from NaCl to QS signal to LuxR to welan gum production is not demonstrated.  
- **Why it matters** The central hypothesis is that NaCl stress acts through a QS mechanism involving cyclo(L-Leu-L-Pro). Without direct evidence connecting these elements, the proposed mechanism remains speculative.  
- **Resolution test** Measure cyclo(L-Leu-L-Pro) levels under control and NaCl stress conditions, and perform experiments where the dipeptide is added or QS is disrupted to show a direct effect on welan gum yield and gene expression.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Technical validity  
- **Claim pointer** Molecular docking predicted a possible interaction between cyclo(L-Leu-L-Pro) and LuxR with a binding energy of -3.73 kcal/mol.  
- **Evidence pointer** Abstract text, molecular docking analysis  
- **Concern** A binding energy of -3.73 kcal/mol is weak and may not indicate a specific or biologically relevant interaction. No details are given on the docking method, protein structure used, or validation of the docking protocol. The abstract does not state whether this interaction was confirmed experimentally beyond the computational prediction.  
- **Why it matters** The claim of a LuxR interaction is a key part of the proposed mechanism. A weak predicted binding energy without experimental validation is insufficient to support a functional interaction.  
- **Resolution test** Provide docking parameters and validation, and ideally confirm the interaction experimentally using methods such as isothermal titration calorimetry, surface plasmon resonance, or a bacterial reporter assay.

- **Concern ID** R1-M4  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Evidence sufficiency  
- **Claim pointer** EMSA supported the binding of LuxR to target DNA fragments related to welan gum biosynthesis.  
- **Evidence pointer** Abstract text, EMSA  
- **Concern** The abstract states that EMSA supported binding, but no details are given on the DNA fragments used, the LuxR protein source, the specificity controls, or the extent of the shift. Without these details, it is not possible to assess whether the binding is specific or biologically meaningful.  
- **Why it matters** This experiment is intended to link LuxR to the regulation of welan gum biosynthetic genes. If the EMSA is not properly controlled or the DNA fragments are not clearly defined, the conclusion is not reliable.  
- **Resolution test** Provide EMSA images with appropriate controls, including unlabeled competitor DNA and a negative control protein, and specify the DNA sequences used.

- **Concern ID** R1-M5  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Quantitative rigor  
- **Claim pointer** Welan gum yield increased to 17.77 g/L by addition of 100 mg/L cyclo(L-Leu-L-Pro), and NaCl stress increased yield from 11.87 to 19.35 g/L.  
- **Evidence pointer** Abstract text, fermentation results  
- **Concern** The abstract reports yield values but provides no information on the number of replicates, standard deviations, or statistical significance. It is unclear whether the differences are reproducible and significant. Additionally, the yield with cyclo(L-Leu-L-Pro) addition (17.77 g/L) is lower than that with NaCl stress alone (19.35 g/L), which is not discussed.  
- **Why it matters** Quantitative claims without statistical support cannot be evaluated. The relationship between the two yield enhancement conditions is also unclear and may affect the interpretation of the mechanism.  
- **Resolution test** Provide replicate data with measures of variability and appropriate statistical tests, and discuss the relationship between the NaCl and dipeptide effects.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Clarity  
- **Affected element** Abstract text, "4 mM NaCl, added at 32 h"  
- **Evidence pointer** Abstract text  
- **Issue** The timing of NaCl addition is stated but the rationale for this specific time point is not given.  
- **Required correction** Briefly explain why 32 h was chosen, or state that it was optimized.

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Terminology  
- **Affected element** Abstract text, "QS-related luxR gene"  
- **Evidence pointer** Abstract text  
- **Issue** The term "QS-related" is vague. It is not clear whether this is a canonical luxR homolog or a related regulator.  
- **Required correction** Specify the gene name and its annotation, and clarify its known or predicted role in quorum sensing.

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Completeness  
- **Affected element** Abstract text, "11 key genes related to welan gum biosynthesis"  
- **Evidence pointer** Abstract text  
- **Issue** The abstract does not indicate which genes were examined or how they were selected.  
- **Required correction** List the genes or refer to a supplementary table, and state the selection criteria.

- **Concern ID** R1-m4  
- **Severity** Minor  
- **Axis** Interpretation  
- **Affected element** Abstract text, "cyclic dipeptides may serve as potential modulators"  
- **Evidence pointer** Abstract text  
- **Issue** The conclusion is broad and goes beyond the data, which only address one cyclic dipeptide in one strain.  
- **Required correction** Soften the claim to reflect that this is a single example and that broader applicability requires further testing.

## Risk / unsupported claims
- The identification of cyclo(L-Leu-L-Pro) as a QS-related signal molecule is unsupported because the identification is only putative and no criteria are provided.
- The causal link between NaCl stress, cyclo(L-Leu-L-Pro) production, LuxR interaction, and welan gum yield is not established from the abstract.
- The claim that LuxR binds to target DNA fragments is not supported without EMSA details and controls.
- The quantitative yield improvements are not supported without replicate data and statistical analysis.
- The statement that cyclic dipeptides may serve as potential modulators of microbial polysaccharide biosynthesis is an overgeneralization from a single case.