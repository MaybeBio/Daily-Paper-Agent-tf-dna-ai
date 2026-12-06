## Review setup
- **Input scope** Full manuscript text (Abstract, Introduction, Results, Discussion, Materials and methods) with figure legends referenced but not provided in full; supplementary materials referenced but not provided.
- **Assessment boundary** Scientific claims, methodological soundness, and internal consistency of the simulation study as presented in the provided text. Experimental validation claims are assessed only insofar as they are stated in the manuscript.
- **Shared manuscript claim summary** The authors use coarse-grained molecular dynamics simulations to show that ternary NANOG–SOX2–OCT4 condensates are organized by dominant NANOG–SOX2 CTD interactions, that OCT4 is poorly incorporated in the absence of DNA, that nonspecific DNA is excluded from dense NANOG–SOX2 clusters and localizes to OCT4-enriched regions, and that sequence-specific DNA interactions reverse this pattern by retaining DNA within the condensate and reducing OCT4 dispersion.
- **Visible evidence base** Simulation snapshots (Figs 2A, 5A–B, 6A–C), density profiles (Figs 2C, 5F–G, 6D–F), contact frequency analyses (Figs 2D–J, 5H–J, 6H–J), binding free energy calculations (Supplementary Fig 6), and critical concentration measurements (Supplementary Figs 8–10). Supplementary figures and movies are referenced but not provided for review.
- **Missing materials affecting confidence** Full figure panels and legends; all supplementary figures and movies; simulation parameter files; convergence diagnostics; error analysis details; experimental references cited for calibration (refs 68–70) not accessible in this review context.

## Reviewer
- **Overall assessment** This manuscript presents a systematic computational study of how three pluripotency-associated transcription factors organize into condensates under different DNA conditions. The central claim, that nonadditive TF–TF interactions shape condensate organization and DNA recruitment in a motif-composition-dependent manner, is plausible and potentially interesting. However, the evidence as presented has several gaps that prevent full confidence in the conclusions. The key mechanistic claims rest on contact frequency analyses and density profiles that are described qualitatively in the text; quantitative support with error bars and statistical comparisons is limited. The calibration of sequence-specific interactions is described but the resulting free energy profiles are only in supplementary material. The claim that OCT4 is "poorly incorporated" is supported, but the mechanistic explanation involving weakened OCT4–SOX2 interactions in the ternary system would benefit from a more direct demonstration. The distinction between nonspecific and specific DNA behavior is the most novel aspect, but the interpretation relies heavily on the assumption that the Gō-like contacts accurately capture biologically relevant specificity. Overall, the study is technically competent but the conclusions are somewhat ahead of the evidence presented in the main text.

- **Who would be interested in the results, and why** Researchers studying transcriptional condensates, phase separation in gene regulation, and the biophysics of transcription factor clustering would find this work relevant. The study addresses a gap in understanding how multiple TFs collectively organize condensates, which is of interest to the gene regulation community. The methodological approach, using CGMD with a validated force field combination, will also interest computational biophysicists working on condensate simulations. The specific focus on NANOG, SOX2, and OCT4 connects to the pluripotency and stem cell biology community, though the lack of direct experimental validation limits immediate biological translation.

- **Major Strengths**
  1. The study addresses a timely and important question: how multiple TFs collectively determine condensate organization, moving beyond single-component or binary systems.
  2. The systematic comparison across conditions (no DNA, nsDNA, spDNA) and across binary versus ternary mixtures is well designed to isolate nonadditive effects.
  3. The use of a validated coarse-grained model (AICG2+ for folded domains, CALVADOS for disordered regions, 3SPN.2C for DNA) is appropriate and builds on prior work.
  4. The finding that OCT4 is poorly incorporated into NANOG–SOX2 condensates and that this is modulated by DNA sequence context is a concrete, testable prediction.
  5. The discussion of limitations is honest and thorough, acknowledging the simplifications inherent in the model.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency for mechanistic claims
- **Claim pointer** "NANOG preferentially associated with SOX2 in the ternary condensate, thereby weakening OCT4–SOX2 interactions and reducing the incorporation of OCT4 into the condensate."
- **Evidence pointer** Results section "CTDs of NANOG and SOX2 drive ternary condensation"; Fig 2D–J; location not provided for specific quantitative values
- **Concern** The claim that NANOG preferentially associates with SOX2 and that this weakens OCT4–SOX2 interactions is presented as a mechanistic explanation, but the evidence shown is contact frequency maps. These maps show that NANOG–SOX2 contacts are the strongest, but they do not directly demonstrate a causal chain where NANOG outcompetes OCT4 for SOX2 binding. A more direct test would involve comparing OCT4–SOX2 contact frequencies in the binary versus ternary systems and showing a statistically significant decrease. The text states this comparison was made (binary versus ternary), but the quantitative values and statistical significance are not reported in the main text.
- **Why it matters** The central mechanistic claim of the paper is that nonadditive interactions, specifically competition between NANOG and OCT4 for SOX2, shape condensate composition. Without direct quantitative evidence of this competition, the claim remains suggestive rather than established.
- **Resolution test** Provide quantitative contact frequency values for OCT4–SOX2 in binary versus ternary systems with error bars and statistical tests. Alternatively, perform a control simulation where NANOG is titrated and show a dose-dependent decrease in OCT4–SOX2 contacts.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Validation of sequence-specific interaction model
- **Claim pointer** "When sequence-specific TF–DNA interactions were included, DNA remained within the condensate and OCT4 adopted a less dispersed distribution."
- **Evidence pointer** Results section "Ternary condensate simulations with spDNA"; Fig 5B, D, G; Supplementary Fig 6
- **Concern** The sequence-specific interactions are introduced through Gō-like contacts derived from experimental structures, with interaction strengths calibrated to reproduce experimental binding free energies. However, the calibration is described only briefly, and the resulting free energy profiles are in supplementary material. The key question is whether the calibrated model produces biologically realistic behavior in the multicomponent context. Specifically, the claim that OCT4 becomes less dispersed with spDNA is attributed to enhanced OCT4–DNA binding, but the mechanism by which this reduces dispersion (e.g., DNA-bridged OCT4 oligomerization) is inferred from contact maps. The text mentions DNA-bridged OCT4 assemblies (Fig 5K) but does not quantify the fraction of OCT4 involved in such assemblies or compare this to the nsDNA case.
- **Why it matters** The distinction between nsDNA and spDNA behavior is the most novel and biologically relevant finding. If the sequence-specific model is not adequately validated, or if the observed differences could arise from artifacts of the Gō-like potential rather than biologically meaningful specificity, the conclusions are weakened.
- **Resolution test** Provide a more detailed validation of the sequence-specific model, including comparison of binding free energies to experimental values in a table, and demonstrate that the observed differences between nsDNA and spDNA conditions are robust to reasonable variations in the Gō-like interaction strength. Quantify the fraction of OCT4 in DNA-bridged assemblies for both conditions.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Generalizability of findings
- **Claim pointer** "DNA motif composition shapes NANOG–SOX2–OCT4 condensates through emergent transcription factor interactions" (title and abstract)
- **Evidence pointer** Throughout; specific claim in Discussion: "differences in the local composition of DNA motifs and nonadditive interactions among TFs give rise to distinct molecular organizations"
- **Concern** The study uses a single DNA sequence, (CG)₁₀, for both nsDNA and spDNA conditions. The spDNA condition differs only by the addition of Gō-like contacts at specific positions. This means the "motif composition" is not varied; rather, the presence or absence of specific interactions is varied. The title and abstract imply that different DNA motif compositions would lead to different condensate organizations, but this is not directly tested. The authors acknowledge this limitation in the Discussion ("how different stoichiometries affect condensate formation... remains an important question for future investigation") but do not address the limitation regarding DNA sequence variation.
- **Why it matters** The title makes a strong claim about motif composition shaping condensate properties. If only one sequence is tested, the claim is not directly supported. The study demonstrates that specific versus nonspecific interactions matter, but not that different motif compositions produce different outcomes.
- **Resolution test** Either soften the title and abstract claims to reflect what is actually tested, or add simulations with different DNA sequences (e.g., different spacing, number, or arrangement of binding sites) to directly test the effect of motif composition.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Biological relevance and experimental grounding
- **Claim pointer** "These results suggest that TF–DNA condensates adopt distinct molecular organizations depending on the local composition of DNA motifs, shaped by nonadditive interactions among TFs."
- **Evidence pointer** Discussion section; no direct experimental comparison provided
- **Concern** The study is purely computational. While the authors cite experimental work on individual TFs (e.g., NANOG homodimerization, SOX2 condensation), no experimental validation of the specific predictions is provided. The Discussion section proposes experiments that could test the predictions, which is appropriate, but the lack of any experimental grounding for the specific claims about OCT4 exclusion and DNA-dependent reorganization limits the impact. The authors do not discuss whether existing experimental data on NANOG/SOX2/OCT4 condensates or foci in cells are consistent with their predictions.
- **Why it matters** For a Nature-style audience, the biological significance of the findings depends on their connection to observable phenomena. Without experimental validation or at least a thorough discussion of how existing experimental observations relate to the predictions, the study remains a computational exercise.
- **Resolution test** Add a section discussing how existing experimental observations (e.g., imaging of NANOG/SOX2/OCT4 in embryonic stem cells, in vitro condensate assays) relate to the predictions. If no direct comparisons exist, state this explicitly and outline the most critical experiments needed.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity of methods
- **Affected element** Materials and methods, "Molecular dynamics simulations"
- **Evidence pointer** Location not provided
- **Issue** The description of the equilibration protocol is brief. The authors state that short MD runs with anisotropic pressure were used to compress the system, followed by NVT equilibration. However, the criteria for determining when equilibration is complete are not described. The authors state that NANOG and SOX2 "relaxed into stable, condensate-like assemblies that remained equilibrated throughout the second half of the simulation," but the quantitative criteria for "equilibrated" are not given.
- **Required correction** Provide quantitative equilibration criteria (e.g., convergence of radius of gyration, density profiles, or contact maps over time) or reference a standard protocol.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Results, multiple figures
- **Evidence pointer** Figs 2D–J, 5H–J, 6H–J; location not provided
- **Issue** Contact frequencies and density profiles are presented as averages, but error bars or standard deviations are not visible in the described figures. The text mentions "three independent simulations" for each system, but the variability across these simulations is not reported.
- **Required correction** Add error bars or confidence intervals to all quantitative figures, or state in the text that variability across independent simulations was negligible and provide the values.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Terminology precision
- **Affected element** Abstract and Discussion
- **Evidence pointer** Abstract: "nonspecific DNA (nsDNA)"; Discussion: "nonspecific TF–DNA interactions"
- **Issue** The term "nonspecific DNA" is used to describe the (CG)₁₀ sequence in the absence of Gō-like contacts. However, this sequence is still a specific sequence (poly(dC–dG)), and the interactions are not truly nonspecific in the sense of being sequence-independent. The distinction being made is between interactions that include structure-based specific contacts and those that do not. The terminology could be clarified.
- **Required correction** Consider using "sequence-independent" or "non-sequence-specific" instead of "nonspecific," or define clearly what is meant by "nonspecific" in this context.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Figure accessibility
- **Affected element** All figures
- **Evidence pointer** Figure legends not provided in the manuscript text
- **Issue** The manuscript text refers to figures extensively, but the figure legends are not included in the provided text. This makes it difficult to fully assess the evidence.
- **Required correction** Ensure figure legends are complete and self-explanatory, including definitions of all abbreviations and color schemes.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Discussion of limitations
- **Affected element** Discussion, "limitations" paragraph
- **Evidence pointer** Location not provided
- **Issue** The limitations paragraph is thorough but does not mention the use of a single DNA sequence or the lack of variation in DNA motif composition, which is directly relevant to the title claim.
- **Required correction** Add a sentence acknowledging that only one DNA sequence was tested and that the effect of varying motif composition remains to be explored.

## Risk / unsupported claims
1. The title claim that "DNA motif composition shapes NANOG–SOX2–OCT4 condensates" is not directly supported because only one DNA sequence was used; the study varies the presence of specific interactions, not the motif composition.
2. The mechanistic claim that NANOG "weakens" OCT4–SOX2 interactions in the ternary system is inferred from contact frequency comparisons but not directly demonstrated with quantitative statistical evidence in the main text.
3. The claim that sequence-specific interactions cause OCT4 to adopt a "less dispersed distribution" is supported by density profiles, but the biological significance of this change is not quantified or connected to functional outcomes.
4. The statement that "condensate formation increases the relative nsDNA-binding propensity of OCT4" is based on comparisons between dilute and condensed phases, but the statistical significance of this increase is not reported.
5. The generalizability of the findings to other TF combinations or to the in vivo context is asserted in the Discussion but not tested or supported by experimental evidence.