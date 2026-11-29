## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no access to full-text methods, figures, or statistical details
- **Shared manuscript claim summary** The authors report that MdVQ24, a VQ-motif protein in apple, positively regulates resistance to Botryosphaeria dothidea through a module involving MdWRKY31 and the negative immune regulator MdHIR4. They further claim that the conserved VQ domain, specifically residues V(70) and Q(71), is structurally and functionally required for the MdVQ24-MdWRKY31 interaction and for immune activation.
- **Visible evidence base** Transcriptome screening; transient fruit transformation; stable transgenic apple seedlings and calli; Y2H, pull-down, BiFC, LCI; site-directed mutagenesis; molecular docking; EMSA; LUC/GUS assays; ROS staining; antioxidant enzyme and secondary metabolite detection
- **Missing materials affecting confidence** Full methods, statistical analyses, sample sizes, replicate numbers, quantification of phenotypes, docking parameters, EMSA controls, transgenic line characterization, and any supplementary figures or tables

## Reviewer
- **Overall assessment** The abstract presents a coherent and mechanistically plausible model for MdVQ24-mediated resistance to apple ring rot. The combination of genetic, biochemical, and structural approaches is ambitious and potentially valuable. However, the abstract alone does not provide sufficient detail to evaluate the robustness of the data, the statistical rigor, or the strength of the structural claims. Several key assertions, particularly regarding the VQ domain alpha-helix conformation and the partial dependence on MdWRKY31, require full experimental evidence to be assessed.
- **Who would be interested in the results, and why** Plant pathologists studying fungal disease resistance in woody perennials; molecular biologists interested in VQ-WRKY regulatory networks; researchers working on structural aspects of transcriptional co-regulator interactions; apple breeders seeking molecular targets for disease-resistant cultivars.
- **Major strengths** The study addresses a relevant and under-explored question in woody fruit tree immunity. The use of multiple complementary assays (Y2H, pull-down, BiFC, LCI) for interaction validation is rigorous. The combination of site-directed mutagenesis with molecular docking and EMSA provides a multi-layered approach to structure-function analysis. The inclusion of stable transgenic lines and transient assays strengthens the genetic evidence.
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** "MdVQ24 bound MdWRKY31 via VQ domain alpha-helix; V(70)/Q(71) mutation destroyed helix conformation, abolished interaction and lost capacity to strengthen MdWRKY31 repression on negative immune regulator MdHIR4."
  - **Evidence pointer** Methods section (Y2H, pull-down, BiFC, LCI, site-directed mutagenesis, molecular docking, EMSA); location not provided
  - **Concern** The abstract claims that the VQ domain forms an alpha-helix and that V(70)/Q(71) mutation "destroyed helix conformation." This structural assertion is based on molecular docking predictions, which are computational and not experimentally validated. No experimental structural data (e.g., NMR, crystallography, or circular dichroism) are mentioned. Furthermore, the claim that the mutation "abolished interaction" is presented without quantitative binding data or controls for protein stability or expression levels of the mutant.
  - **Why it matters** The central mechanistic conclusion depends on the structural interpretation. If the helix disruption is only predicted in silico and not confirmed experimentally, the causal link between V(70)/Q(71) and interaction loss remains correlative. Additionally, if the mutant protein is unstable or misfolded for reasons unrelated to the specific helix, the interaction loss could be a non-specific artifact.
  - **Resolution test** Provide experimental validation of secondary structure (e.g., circular dichroism) for wild-type and mutant VQ domains. Include quantitative binding affinity measurements (e.g., ITC or SPR) for both variants. Confirm equivalent expression and stability of mutant and wild-type proteins in all interaction assays.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** "MdVQ24-conferred resistance is partially dependent on MdWRKY31."
  - **Evidence pointer** Methods section (transient fruit transformation, stable transgenic apple seedlings); location not provided
  - **Concern** The abstract states that resistance is "partially dependent" on MdWRKY31, but no data are shown to support this claim. It is unclear whether this conclusion is based on genetic epistasis experiments (e.g., silencing MdWRKY31 in MdVQ24-overexpressing lines), or on correlative expression data. The degree of partial dependence and the statistical significance of the effect are not reported.
  - **Why it matters** This claim defines the architecture of the regulatory module. Without explicit genetic evidence showing that loss of MdWRKY31 reduces MdVQ24-mediated resistance, the proposed module remains speculative. The term "partially dependent" is ambiguous and requires quantitative phenotypic data.
  - **Resolution test** Provide genetic interaction data, such as MdVQ24 overexpression combined with MdWRKY31 silencing or knockout, with quantitative lesion area measurements and statistical comparison to single-gene manipulations.
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** No
  - **Axis** Reproducibility and rigor
  - **Claim pointer** "Mutant transient overexpression failed to activate ROS burst, callose deposition and defense gene expression, with lesion areas equivalent to control."
  - **Evidence pointer** Methods section (ROS staining, antioxidant enzyme and secondary metabolite detection); location not provided
  - **Concern** The abstract reports that the VQ mutant failed to activate immune responses, but no quantitative data are provided. It is unclear how ROS burst, callose deposition, and defense gene expression were measured, how many biological replicates were used, and whether the "equivalent to control" statement is based on statistical equivalence testing or simply a lack of significant difference.
  - **Why it matters** The conclusion that the VQ domain is functionally required rests on the phenotypic equivalence between mutant-expressing and control tissues. A lack of significant difference is not evidence of equivalence unless an equivalence margin and appropriate statistical test are specified.
  - **Resolution test** Provide quantitative data with effect sizes, confidence intervals, and explicit equivalence testing for all phenotypic assays. Specify the number of independent biological replicates and the statistical methods used.
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Clarity
  - **Affected element** Abstract, Results section
  - **Evidence pointer** Location not provided
  - **Issue** The abstract states that MdVQ24 was "strongly pathogen-induced" but does not specify the time course or magnitude of induction relative to other VQ family members.
  - **Required correction** Provide induction kinetics and, if possible, a comparison to other VQ genes from the transcriptome screen to justify the selection of MdVQ24.
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Reproducibility
  - **Affected element** Methods, molecular docking
  - **Evidence pointer** Location not provided
  - **Issue** The docking parameters, scoring function, and validation of the docking model are not described in the abstract.
  - **Required correction** In the full manuscript, specify the docking software, force field, and any validation steps (e.g., re-docking or comparison to known structures).
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Completeness
  - **Affected element** Abstract, Conclusion
  - **Evidence pointer** Location not provided
  - **Issue** The abstract mentions "target genes for disease-resistant apple breeding" but does not specify whether MdVQ24 or MdWRKY31 is the proposed target, or whether the mutant allele could be used.
  - **Required correction** Clarify the proposed breeding application and whether the wild-type allele or a modified version is intended for deployment.
- **Technical failings that need to be addressed before the case is established** R1-M1 (structural claim without experimental validation), R1-M2 (partial dependence claim without genetic evidence), R1-M3 (equivalence claim without statistical rigor)
- **Assessment against Nature-style criteria**  
  Originality: The study addresses a specific VQ-WRKY module in a woody fruit tree, which is relatively underexplored compared to model systems. The focus on the structural role of the VQ domain adds a novel angle. However, the general concept of VQ-WRKY interactions in plant immunity is established, so the novelty is incremental rather than paradigm-shifting.  
  Scientific importance: Apple ring rot is an economically significant disease, and identifying resistance mechanisms has practical value. The proposed module is plausible but not yet fully validated. The importance is moderate and largely dependent on the robustness of the structural and genetic claims.  
  Interdisciplinary readership: The work bridges plant pathology, molecular biology, and structural biology. The abstract is accessible to specialists in these fields but may be less engaging for a broader readership due to the narrow focus on a single crop-pathogen system.  
  Technical soundness: The multi-assay approach is commendable, but the abstract reveals gaps in structural validation, genetic epistasis, and statistical rigor. These need to be resolved.  
  Readability for nonspecialists: The abstract is clearly written and logically structured, but the heavy use of acronyms and the lack of context for VQ-WRKY biology may limit accessibility.
- **Recommendation posture** Supportive if technical concerns are resolved. The conceptual framework is sound and the experimental design is ambitious, but the current abstract does not provide sufficient evidence to fully establish the structural and genetic claims. Full manuscript review is necessary to assess data quality and statistical rigor.

## Risk / unsupported claims
- The claim that V(70)/Q(71) mutation "destroyed helix conformation" is unsupported without experimental structural data.
- The claim that MdVQ24-conferred resistance is "partially dependent on MdWRKY31" is unsupported without genetic interaction data.
- The claim that mutant-expressing tissues had "lesion areas equivalent to control" is unsupported without equivalence testing.
- The claim that MdVQ24 is "strongly pathogen-induced" is unquantified in the abstract.
- The claim that the VQ domain is a "structural and functional prerequisite" is overstated given the lack of experimental structural validation.