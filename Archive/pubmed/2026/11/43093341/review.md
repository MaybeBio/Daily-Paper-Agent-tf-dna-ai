## Review setup
- **Input scope** Full manuscript text (abstract, introduction, results, discussion, methods, conclusions) without supplementary figures or raw data files
- **Assessment boundary** Scientific content, experimental design, data interpretation, and internal consistency of the reported findings; not editorial or formatting issues
- **Shared manuscript claim summary** Two novel heteronuclear Ru(II)-p-cymene complexes bearing ferrocenyl thioether ligands (differing by one methylene group in the alkyl spacer) were synthesized, characterized, and evaluated for anticancer and antimicrobial activity. The complexes showed pronounced antiproliferative effects in 2D cancer cell lines (IC50 8.42–24.62 μM), predominantly cytostatic rather than apoptotic mechanisms, weak-to-moderate non-intercalative DNA binding, moderate-to-high HSA binding with different site preferences, and modest antimicrobial activity. Activity was substantially reduced in 3D multicellular tumor spheroids.
- **Visible evidence base** Full text including synthesis procedures, characterization data (NMR, HRMS, HPLC), biological assay descriptions, results narrative, and tables/figures referenced but not fully visible in the provided text
- **Missing materials affecting confidence** Actual figures and tables (Figures 1–18, Tables 1–7, Schemes 1), supplementary data (Figures S1–S12), raw dose-response curves, statistical output details, and experimental replicates for biophysical measurements

## Reviewer

- **Overall assessment** This manuscript reports the synthesis and biological evaluation of two closely related Ru(II)-p-cymene/ferrocenyl thioether complexes. The work is competently executed within a well-established research area, and the authors are appropriately cautious in their interpretations, particularly regarding the cytostatic versus apoptotic mechanism and the limitations of the 3D model results. However, the study is largely incremental, building on the authors' own prior work with Ru(II)-terpyridine-ferrocene complexes, and the biological findings are predominantly negative or modest in magnitude: no apoptosis, weak DNA binding, no tumor selectivity, and poor 3D activity. The most interesting observation, the different HSA binding-site preferences between complexes differing by one methylene group, is not mechanistically resolved. The manuscript would benefit from a more critical discussion of whether these compounds offer any advantage over existing Ru-arene systems and from addressing several technical concerns regarding assay design and data presentation.

- **Who would be interested in the results, and why** Researchers in the field of medicinal inorganic chemistry, specifically those working on ruthenium-arene anticancer agents and heterobimetallic complexes. The study provides additional structure-activity data points for ferrocenyl-functionalized Ru(II)-arene systems and confirms the often-observed disconnect between 2D potency and 3D efficacy. The HSA binding data may be of interest to those studying protein-drug interactions, though the lack of mechanistic resolution limits its impact.

- **Major strengths**
  1. The synthesis is straightforward, high-yielding, and the complexes are thoroughly characterized by multiple complementary techniques (NMR, HRMS, HPLC, FT-IR).
  2. The biological evaluation is reasonably comprehensive, covering antiproliferative activity, mechanism of action, antimicrobial activity, and biomolecular interactions.
  3. The authors are appropriately cautious in their interpretation, particularly in acknowledging the limitations of the 3D model and the lack of tumor selectivity.
  4. The inclusion of molecular docking to complement experimental biophysical data is a useful addition.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The manuscript claims that the complexes exhibit "pronounced antiproliferative activity" comparable to cisplatin, with IC50 values of 8.42–24.62 μM.
- **Evidence pointer** Section 2.4, Table 3, Figure 2
- **Concern** The IC50 values reported (8.42–24.62 μM) are modest and only marginally within the range typically considered promising for metal-based anticancer agents. More critically, the claim of activity "corresponding to the level of activity of standard cisplatin treatment" requires scrutiny. The text does not provide the cisplatin IC50 values for the same cell lines under identical conditions, nor does it report statistical comparisons. Without these data, the comparative claim is not substantiated. Additionally, the manuscript does not report the activity of the free ligands or the Ru(II) precursor [Ru(p-cym)Cl2]2, which are essential controls to establish that the observed activity is due to the intact complexes rather than their components.
- **Why it matters** The central claim of the manuscript is that these complexes are promising anticancer candidates. This claim rests entirely on the antiproliferative data. If the activity is not superior to the components or to established Ru-arene complexes, the rationale for further development is weakened. The lack of appropriate controls and statistical comparison undermines the validity of the comparative claim.
- **Resolution test** Provide IC50 values for cisplatin, free ligands, and the dimeric precursor under identical experimental conditions. Perform and report statistical analysis comparing the complexes to cisplatin. If the complexes are not significantly different from or superior to the components, revise the claims accordingly.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The manuscript states that the complexes "predominantly exert a cytostatic rather than strongly cytotoxic effect" based on the absence of apoptosis and only moderate ROS elevation.
- **Concern** The conclusion that the mechanism is cytostatic is based on negative evidence: no apoptosis by Annexin V, no morphological changes, and modest ROS. However, the manuscript does not report any positive control for the Annexin V assay (e.g., a known apoptosis inducer) to demonstrate that the assay is capable of detecting apoptosis in HeLa cells under the experimental conditions used. Furthermore, the trypan blue exclusion assay, which is used to support the cytostatic conclusion, is described only briefly, and the growth curves in Figure 6 are not shown in the provided text. The distinction between cytostatic and cytotoxic is important, but the evidence presented is insufficient to firmly establish a cytostatic mechanism. Alternative explanations, such as senescence or autophagy, are not explored.
- **Why it matters** The mechanistic claim is a key differentiator of this work from cisplatin. If the mechanism is not rigorously established, the significance of the finding is diminished. Negative results are only meaningful if the assays are validated with appropriate controls.
- **Resolution test** Include a positive control (e.g., cisplatin or staurosporine) in the Annexin V assay to demonstrate assay sensitivity. Provide the trypan blue growth curves and quantitative data. Consider additional experiments to distinguish cytostasis from other non-apoptotic fates, such as senescence-associated beta-galactosidase staining or autophagy markers.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Scientific importance
- **Claim pointer** The manuscript highlights that the single methylene spacer difference results in "distinct albumin binding-site preferences" and suggests this is a significant finding.
- **Concern** While the observation of different HSA site preferences is interesting, the manuscript does not provide a mechanistic explanation for this difference. The molecular docking results are used to support the experimental findings, but the docking was performed only for the HSA complex, not for the DNA interaction, and the docking methodology is described only briefly. The biological relevance of the different HSA site preferences is not discussed. Does it affect drug delivery, release, or activity? Without addressing these questions, the observation remains descriptive.
- **Why it matters** The claim of distinct site preferences is presented as a key result, but its significance is unclear. For the finding to be scientifically important, the authors need to explain why this difference matters for the therapeutic potential of the complexes.
- **Resolution test** Provide a more detailed analysis of the docking results, including figures of the predicted binding modes. Discuss the potential biological implications of the different site preferences, such as effects on drug half-life, distribution, or interaction with other plasma proteins. If no functional consequence can be identified, temper the claim.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Technical soundness
- **Claim pointer** The manuscript reports that the complexes showed "substantially lower activity" in 3D multicellular tumor spheroids compared to 2D monolayers.
- **Concern** The 3D spheroid experiments are presented as an important part of the evaluation, but the methods section provides limited detail. The text states that spheroids were treated for 72 h and assessed by MTT, but it does not specify the spheroid size at the time of treatment, the range of concentrations tested, or how the MTT assay was adapted for 3D cultures. The MTT assay in 3D cultures is known to be problematic due to limited penetration of the reagent. The manuscript reports that complex 1 showed "limited influence" with viability above 95%, but it is unclear if this is due to poor penetration, low intrinsic activity, or assay limitations.
- **Why it matters** The 3D data are used to emphasize the need for improved tumor penetration, which is a reasonable conclusion. However, if the assay methodology is flawed, the conclusion may be an artifact. The scientific community increasingly values 3D data, and it is important that these experiments are rigorously designed and reported.
- **Resolution test** Provide detailed methods for spheroid generation, treatment, and viability assessment. Include information on spheroid size, concentration range, and validation of the MTT assay for 3D cultures (e.g., comparison with alternative viability assays such as CellTiter-Glo 3D). If the assay is not suitable, acknowledge this limitation.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Section 2.1, synthesis
- **Evidence pointer** Section 2.1, Section 3.2
- **Issue** The synthesis section states that the reaction mixture was "left to stand at room temperature overnight without stirring" for complex 1, while complex 2 required stirring for 24 h. The reason for this difference is not explained.
- **Required correction** Briefly explain why different reaction conditions were used for the two complexes, or state that the conditions were optimized empirically.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Data presentation
- **Affected element** Section 2.4, Table 3
- **Evidence pointer** Table 3
- **Issue** The IC50 values are reported with two decimal places (e.g., 8.42 μM). Given the inherent variability of cell-based assays, this level of precision is likely not justified.
- **Required correction** Report IC50 values with one decimal place or with appropriate 95% confidence intervals, as is standard in the field.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Section 2.10.1, fluorescence quenching
- **Evidence pointer** Section 2.10.1, Equation (1)
- **Issue** The text states that the apparent quenching rate constants exceed the diffusion-controlled limit, which is used to infer static quenching. However, the calculation of kq is not shown, and the value of τ0 is only mentioned later in Section 3.5.2.
- **Required correction** Show the calculation of kq and state the value of τ0 used in the calculation in the results section.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Section 2.10.4, molecular docking
- **Evidence pointer** Section 2.10.4, Table 6, Table 7
- **Issue** The docking results for DNA are described, but the docking methodology for DNA is not described in the methods section. The methods section only describes the HSA docking.
- **Required correction** Add a description of the DNA docking methodology, including the DNA structure used, the grid box parameters, and the docking protocol.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Interpretation
- **Affected element** Section 2.3, antimicrobial activity
- **Evidence pointer** Table 1, Table 2
- **Issue** The antimicrobial activity is described as "modest" and the MIC values are high (0.16–10 mg/mL). The discussion of these results is brief and does not compare the activity to other Ru-arene complexes or discuss the potential clinical relevance, if any.
- **Required correction** Expand the discussion of the antimicrobial results, placing them in the context of the broader literature and addressing whether the observed activity is sufficient to warrant further investigation.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Section 2.2, solution stability
- **Evidence pointer** Section 2.2, Figure S9
- **Issue** The stability study was performed in DMSO and DMSO-water mixtures, but the biological assays were performed in cell culture media. The stability of the complexes in the assay media is not reported.
- **Required correction** Acknowledge this limitation and, if possible, include a brief statement about the stability of the complexes under cell culture conditions.

## Risk / unsupported claims
- The claim that the complexes exhibit activity "corresponding to the level of activity of standard cisplatin treatment" is not supported by the data presented, as no cisplatin IC50 values or statistical comparisons are provided.
- The conclusion that the mechanism is "predominantly cytostatic" is based on negative evidence (no apoptosis) without appropriate positive controls for the apoptosis assay.
- The claim that the complexes interact with DNA via a "groove-associated and external binding mode" is supported by the data, but the authors correctly acknowledge that the precise contributions cannot be distinguished.
- The claim that the different HSA binding-site preferences are significant is not supported by any mechanistic or functional data.
- The 3D spheroid data are difficult to interpret without detailed methodology, and the conclusion that the complexes have poor tumor penetration may be premature.
- The molecular docking results are presented as supportive evidence, but the methodology is incomplete, and the results are not validated by independent methods.