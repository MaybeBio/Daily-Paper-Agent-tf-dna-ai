## Review setup
- **Input scope** Full manuscript text
- **Assessment boundary** Scientific content, methodology, data interpretation, and claims as presented in the provided manuscript text
- **Shared manuscript claim summary** The authors report the in vitro selection of VHH antibodies that recognize the tertiary structure of a single-stranded DNA aptamer that binds oxytetracycline (OTC). Using a cDNA display method with a VHH library, they identify several VHH candidates, express them in E. coli, and characterize binding via surface plasmon resonance (SPR). They report that VHH6 shows specific, structure-dependent binding to the OTC-bound aptamer, with a Kd of 3.06 × 10⁻⁷ M, and use AlphaFold3 to support structural predictions of the interaction.
- **Visible evidence base** Methods sections 2.1–2.11; Results sections 3.1–3.5; Figures 1–5 as referenced; Supplementary Figures S1–S14 as referenced
- **Missing materials affecting confidence** Raw SPR sensorgrams for all conditions; NGS data and full sequence counts; purification yields and quality metrics; negative control data for SPR (e.g., unrelated proteins); AlphaFold3 confidence metrics beyond pTM/iPTM; experimental replicates and statistical analysis; details of the VHH library diversity and size; full CDR sequences for all VHH variants

## Reviewer
- **Overall assessment** The manuscript addresses an interesting and relatively underexplored question: whether VHH antibodies can be selected to recognize the tertiary structure of a single-stranded DNA aptamer. The concept is novel and potentially useful for developing sandwich-type assays. However, the evidence presented is insufficient to firmly establish the central claim. The SPR data are described qualitatively, with no raw sensorgrams shown for the key comparisons, and the reported Kd values are not accompanied by replicates or error estimates. The AlphaFold3 predictions are used as supporting evidence but with modest confidence scores (pTM 0.5, iPTM 0.48), which limits their interpretive weight. The manuscript also contains internal inconsistencies in the methods (e.g., conflicting descriptions of selection rounds and target concentrations) and a section in Results (3.2) that appears to contain discussion text rather than results. The writing is often unclear, with abrupt topic shifts and incomplete sentences. While the core idea has merit, the current evidence does not convincingly demonstrate that the selected VHHs specifically recognize the tertiary structure of the aptamer in an OTC-dependent manner.

- **Who would be interested in the results, and why** Researchers working on aptamer-based diagnostics, particularly those developing sandwich assays for small molecules; investigators interested in nucleic acid–protein interactions beyond canonical double-stranded DNA binding; and groups working on VHH or nanobody engineering for novel targets. The concept of generating antibodies against nucleic acid tertiary structures could also interest structural biologists and synthetic biologists.

- **Major strengths** The study addresses a genuinely novel question with potential practical applications. The use of cDNA display for VHH selection against a nucleic acid target is technically appropriate. The inclusion of negative controls (shuffled ssDNA) and the comparison of OTC(+) versus OTC(−) conditions in SPR are thoughtful experimental designs. The use of AlphaFold3 to complement experimental data is a modern approach. The authors acknowledge limitations in their discussion, such as the need for shorter aptamers for conformational switching.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** The authors claim that VHH6 shows specific binding to the OTC–DNA aptamer complex with a Kd of 3.06 × 10⁻⁷ M, and that this binding depends on the aptamer's tertiary structure.
- **Evidence pointer** Section 3.4, Figure 5A–D
- **Concern** The SPR data are presented only as summary statistics and qualitative descriptions. No raw sensorgrams are shown for VHH6 under the three conditions (OTC+, OTC−, shuffled ssDNA). The Kd value is reported as a single number without replicates, standard errors, or confidence intervals. The claim that the interaction is structure-dependent relies on comparing kon and koff values across conditions, but the actual sensorgram shapes and fitting quality are not shown.
- **Why it matters** Without raw data and replicates, the reader cannot assess the reliability of the kinetic parameters or the specificity of the interaction. A single Kd value without error estimates is insufficient to support the central claim of structure-specific binding.
- **Resolution test** Provide raw SPR sensorgrams for VHH6 under all conditions, with at least three independent replicates. Report mean ± SD for kon, koff, and Kd. Show that the binding is saturable and that the response is concentration-dependent in a manner consistent with a 1:1 or appropriate binding model.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Internal consistency
- **Claim pointer** The methods describe four rounds of selection, but the target concentrations and selection conditions are described inconsistently across sections.
- **Evidence pointer** Sections 2.4, 2.5, 3.2, Figure 2B, Figure 4A
- **Concern** Section 2.4 states that four consecutive rounds of in vitro selection were performed, with preselection from round 2 onward and negative selection in rounds 3 and 4. Section 2.5 repeats this but adds that round 1 was conducted at Epsilon Molecular Engineering. Section 3.2 states that the third round included an additional condition targeting SA beads, which contradicts Section 2.4 where negative selection against SA beads is described for rounds 3 and 4. The target DNA aptamer concentration is given as 600 nM in one sentence and then described as 1 µM for primary selection and 200 µM for secondary selection, with no clear explanation of the relationship between these values. Figure 4A is referenced but not described in the text.
- **Why it matters** The selection strategy is central to the validity of the results. Inconsistent descriptions of rounds, concentrations, and negative selection conditions make it impossible to reproduce the experiments or to interpret the enrichment data.
- **Resolution test** Provide a clear, consistent table or flowchart of the selection rounds, including target concentrations, preselection and negative selection conditions, and the number of washes. Ensure that the text in Sections 2.4, 2.5, and 3.2 agree with each other and with Figure 2B and Figure 4A.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Data interpretation
- **Claim pointer** The authors state that VHH1–VHH5 showed no confirmed specific binding to aptamers, and that VHH6 is unique in its binding properties.
- **Evidence pointer** Section 3.4, Figures S11–S14
- **Concern** The SPR results for VHH1–VHH5 are described only as "similar results" with negative responses attributed to nonspecific adsorption. No quantitative data are provided for these VHHs. The claim that VHH6 is unique relies on a comparison with VHHs that are not adequately characterized. Additionally, the text states that VHH1–VHH5 may be capable of interacting with nucleic acids regardless of sequence or structure, which contradicts the claim that they show no specific binding.
- **Why it matters** The central conclusion that VHH6 is a specific binder depends on demonstrating that the other VHHs are not. Without quantitative SPR data for VHH1–VHH5, the specificity claim is not established.
- **Resolution test** Provide SPR data for VHH1–VHH5 under the same conditions as VHH6, including sensorgrams and kinetic parameters. Show that their binding responses are significantly different from VHH6 in a quantitative manner.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Evidence sufficiency
- **Claim pointer** The authors use AlphaFold3 predictions to support the structural basis of the VHH6–aptamer interaction.
- **Evidence pointer** Section 3.5, Figure 5E
- **Concern** The AlphaFold3 model has pTM of 0.5 and iPTM of 0.48, which are low confidence scores. The authors interpret the model as showing a canonical VHH fold and specific interactions, but these scores indicate that the prediction is unreliable. No experimental validation (e.g., mutagenesis, truncation, or biophysical characterization) is provided to support the predicted interface.
- **Why it matters** The structural interpretation is used to explain the binding mechanism and the role of specific residues. Low-confidence predictions cannot support such mechanistic claims without experimental corroboration.
- **Resolution test** Either provide experimental validation of the predicted interface (e.g., alanine scanning, competition assays) or temper the structural claims to reflect the low confidence of the prediction. Clearly state the limitations of the AlphaFold3 model in the text.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** Completeness
- **Claim pointer** The authors conclude that the selected VHHs recognize the tertiary structure of the aptamer, and that this could enable a pseudo-sandwich ELISA.
- **Evidence pointer** Sections 3.4, 3.5, 4
- **Concern** The functional relevance of the VHH–aptamer interaction is not demonstrated beyond SPR. No data are shown for the ability of VHH6 to detect OTC in a sandwich format, nor is there any evidence that the VHH can distinguish between the OTC-bound and unbound aptamer in a functional assay. The discussion of a pseudo-sandwich ELISA is speculative.
- **Why it matters** The potential application is a key motivation for the study. Without functional data, the practical significance of the findings remains unsubstantiated.
- **Resolution test** Provide proof-of-concept data for a sandwich assay, or clearly state that such experiments are beyond the scope of the current study and remove or temper the application claims.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Section 3.2, paragraph 2
- **Evidence pointer** Section 3.2
- **Issue** The paragraph beginning "This is an inherent characteristic of in vitro selection systems..." contains discussion and interpretation rather than results. It appears misplaced in the Results section.
- **Required correction** Move this text to the Discussion section, or clearly label it as interpretation within the Results.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Section 2.2
- **Evidence pointer** Section 2.2
- **Issue** The calculation of bound aptamer is described as "the difference was calculated to determine the amount bound to OTC," but the actual calculation method and the units are not specified. The statement "the amount of unbound DNA aptamer was measured from the band-intensity ratio relative to 0.5 pmol of DNA aptamer" is unclear.
- **Required correction** Provide a clear description of the quantification method, including how band intensities were converted to amounts and how the bound fraction was calculated.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Section 2.5
- **Evidence pointer** Section 2.5
- **Issue** The sentence "The third round included an additional condition targeting the SA beads used to immobilize the DNA aptamer" appears in Section 3.2 but is also relevant to the methods. The methods section does not clearly describe the negative selection conditions for round 3.
- **Required correction** Clarify in the methods which rounds included negative selection and what the negative selection targets were.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Accuracy
- **Affected element** Section 3.1, Figure 3A
- **Evidence pointer** Section 3.1, Figure 3A
- **Issue** The text states "The peak area for 4 mM OTC was 6.28 × 10⁷ shown in Figure 3A (left)." The concentration of the OTC standard is given as 4 mM, but the text later refers to "4mM OTC" without a space. The relationship between the standard concentration and the measured unbound OTC concentration is not explained.
- **Required correction** Clarify the concentration units and the calibration method used for HPLC quantification.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Section 2.3
- **Evidence pointer** Section 2.3
- **Issue** The VHH library is described as "designed and synthesized by Epsilon Molecular Engineering Inc. (EME) according to Murakami et al. (2022) [10]." The reference [10] is cited in the Introduction as a VHH structure paper, not as a library construction method. The library diversity and size are not reported.
- **Required correction** Provide the correct reference for the library construction method and report the library size and diversity.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Section 2.10
- **Evidence pointer** Section 2.10
- **Issue** The SPR method description is confusing. The text states "when SBP flows over the sensor chip surface and binds, the mass of the immobilized ligand molecules increases," but SBP is not defined. The description of the SPR principle is unnecessary and the term SBP appears to be an error.
- **Required correction** Remove the redundant SPR principle description and define all acronyms. Correct the apparent typo.

- **Concern ID** R1-m7
- **Severity** Minor
- **Axis** Accuracy
- **Affected element** Section 3.4, Figure 5D
- **Evidence pointer** Section 3.4, Figure 5D
- **Issue** The text states "The affinity analysis results of VHH6 under each condition are shown in Figure 5D." However, the Kd value is reported as 3.06 × 10⁻⁷ M, but it is unclear which condition this corresponds to and whether this is the only Kd reported.
- **Required correction** Clearly report the Kd values for all conditions tested and specify which condition each value corresponds to.

- **Technical failings that need to be addressed before the case is established** The SPR data must be presented with raw sensorgrams and replicates. The selection methodology must be described consistently and in sufficient detail for reproduction. The AlphaFold3 predictions should be either experimentally validated or presented with appropriate caveats. The functional application claims should be supported by data or removed.

- **Assessment against Nature-style criteria** Originality: The concept of selecting VHH antibodies against the tertiary structure of a DNA aptamer is original and addresses a gap in the literature. Scientific importance: The potential to create antibodies against nucleic acid structures could enable new assay formats, but the current evidence does not yet demonstrate the practical utility. Interdisciplinary readership: The topic bridges immunology, nucleic acid chemistry, and diagnostics, which could appeal to a broad audience if the claims are substantiated. Technical soundness: The experimental design is reasonable in principle, but the lack of raw data, replicates, and consistent methodology undermines the technical rigor. Readability for nonspecialists: The manuscript is difficult to follow in places, with unclear transitions and incomplete explanations of key methods and results.

- **Recommendation posture** Currently not established from the provided evidence. The core idea is interesting and potentially publishable, but the evidence presented is insufficient to support the central claims. Major revisions are required, including full presentation of SPR data with replicates, consistent methodology descriptions, and either experimental validation or tempering of the structural predictions.

## Risk / unsupported claims
- The claim that VHH6 specifically recognizes the tertiary structure of the OTC-bound aptamer is not fully supported, as the SPR data lack replicates and raw sensorgrams.
- The claim that VHH1–VHH5 show no specific binding is unsupported, as no quantitative data are provided for these variants.
- The structural interpretation based on AlphaFold3 with pTM 0.5 and iPTM 0.48 is not reliable and should not be used to support mechanistic claims without experimental validation.
- The statement that "there may be proteins that recognize the tertiary structure of nucleic acids" is presented as a general conclusion but is based on a single VHH candidate with limited characterization.
- The potential application to pseudo-sandwich ELISA is speculative and not supported by any functional data.