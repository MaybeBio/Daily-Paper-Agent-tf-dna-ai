## Review setup
- **Input scope** Full manuscript text, including abstract, introduction, methods, results, discussion, and conclusion. Figures and tables are referenced but not directly viewable; supplementary materials are not provided.
- **Assessment boundary** This review evaluates the scientific claims, methodological rigor, and interpretive validity of the in silico study as presented in the manuscript text. It does not assess the quality of figures, tables, or supplementary data beyond what is described in the text.
- **Shared manuscript claim summary** The authors claim to have identified 22 deleterious nsSNPs in DNMT1 through a consensus of three prediction tools, characterized their structural and functional impacts, and identified five plant-derived compounds with high binding affinity to wild-type and mutant DNMT1. They further claim that molecular dynamics simulations support the stability of four protein–ligand complexes, suggesting these compounds are promising candidates for DNMT1-targeted therapy.
- **Visible evidence base** The manuscript provides tables of prediction scores, docking affinities, and ADMET properties, as well as descriptions of MD simulation results. Figures are referenced but not directly assessable. No experimental validation data are presented.
- **Missing materials affecting confidence** Supplementary tables (S1–S3) are not provided. The actual figures (1–13) are not viewable. No structural coordinates, simulation input files, or trajectory data are available. No experimental validation data are presented.

## Reviewer
- **Overall assessment** This manuscript presents a comprehensive in silico pipeline for assessing DNMT1 nsSNPs and identifying potential natural inhibitors. The workflow is logical and the use of multiple prediction tools is commendable. However, the study is entirely computational, and the claims of "promising candidates" and "potential therapeutic relevance" are overstated given the absence of experimental validation. The manuscript also contains several methodological ambiguities and interpretive leaps that need to be addressed. The novelty is limited, as similar in silico pipelines for DNMT1 and other epigenetic targets have been published extensively. The study would benefit from a more cautious framing of its conclusions and a clearer articulation of what is genuinely new.

- **Who would be interested in the results, and why** Researchers in computational biology, epigenetics, and natural product drug discovery may find this study of interest. Those working on DNMT1 as a therapeutic target in cancer and neurological disorders may appreciate the catalog of potentially deleterious variants and the identification of natural compounds with predicted binding affinity. However, the lack of experimental validation limits the audience to those interested in hypothesis generation rather than actionable therapeutic insights.

- **Major strengths**
  1. The study employs a multi-step consensus approach using three independent prediction tools (SIFT, PolyPhen-2, MutationAssessor) to identify deleterious nsSNPs, which reduces the risk of tool-specific bias.
  2. The integration of multiple layers of analysis, from variant prediction to protein–DNA docking, virtual screening, ADMET profiling, and MD simulations, provides a comprehensive in silico workflow.
  3. The authors acknowledge the limitations of their approach, including the static nature of docking and the lack of experimental validation, which is commendable.
  4. The selection of the 3PTA DNA structure and the 4WXX DNMT1 structure is justified, and the authors note the autoinhibited conformation of 4WXX as a limitation.

- **Major Concerns**

  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Scientific importance / Novelty
  - **Claim pointer** The authors claim that the identified nsSNPs and natural compounds represent "promising candidates" for DNMT1-targeted therapy and that the study provides "a deeper understanding of the molecular mechanisms underlying these genetic mutations."
  - **Evidence pointer** Section 3.3.2, Section 3.4, Section 4
  - **Concern** The study is entirely computational and provides no experimental validation. The claim that these compounds are "promising candidates" is not supported by any in vitro or in vivo data. Furthermore, the novelty of the approach is questionable. Numerous in silico studies have already applied similar pipelines to DNMT1 and other epigenetic targets. The authors do not clearly articulate what is new about their findings compared to existing literature. The identification of 22 nsSNPs and five compounds is presented as a result, but without experimental follow-up, the biological relevance remains speculative.
  - **Why it matters** For a study to be publishable in a high-impact venue, it must offer either methodological novelty or biological insight that advances the field. This manuscript offers neither in its current form. The claims of therapeutic potential are not justified by the evidence presented, and the lack of novelty undermines the scientific importance of the work.
  - **Resolution test** The authors should either (a) provide experimental validation of at least one or two key findings, such as enzymatic assays for the identified compounds or functional assays for the nsSNPs, or (b) substantially reframe the manuscript as a hypothesis-generating study and clearly state that no therapeutic claims can be made without experimental support. They should also conduct a more thorough literature review to position their work relative to existing in silico studies on DNMT1.

  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** The authors claim that "molecular dynamics simulations performed using GROMACS on four of the five selected protein–ligand complexes indicated structural stability and persistence of protein–ligand interactions over time."
  - **Evidence pointer** Section 2.6, Section 3.4, Figures 9–13
  - **Concern** The MD simulation methodology is described in insufficient detail to assess its validity. The authors state that GROMACS 2021.3 with the CHARMM27 force field was used, and that ligand topologies were generated using SwissParam with the MMFF-based approach and the CHARMM22/27-compatible (c27) option. However, several critical details are missing: the specific water model and box size are mentioned (SPC/E, 1.0 nm minimum distance), but the equilibration protocol is only briefly described (NVT for 100 ps, NPT for 100 ps). No information is provided on the number of steps, the thermostat/barostat coupling parameters beyond time constants, the treatment of long-range electrostatics beyond PME with a 1.2 nm cutoff, or the criteria for determining that the simulations reached equilibrium. Furthermore, the authors state that "complete and exploitable trajectories were obtained for only four complexes" due to computational constraints, but do not explain what made the fifth trajectory incomplete or unexploitable. This raises concerns about the reliability of the MD results.
  - **Why it matters** MD simulations are a central component of the study's claims about stability and persistence of interactions. If the methodology is not reproducible or the simulations are not properly equilibrated, the conclusions drawn from them are not reliable. The lack of detail also prevents other researchers from replicating the work.
  - **Resolution test** The authors should provide a complete description of the MD simulation protocol, including all parameters, the equilibration procedure, and the criteria for assessing convergence. They should also explain why the alpha-amyrin complex was excluded and whether this exclusion introduces bias. If possible, they should provide the simulation input files or a link to a repository where they can be accessed.

  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** The authors claim that "several mutations located in the catalytic and CXXD domains, essential to DNMT1 enzymatic activity, could significantly alter DNA binding" based on HADDOCK docking results.
  - **Evidence pointer** Section 3.3.1, Table 6
  - **Concern** The HADDOCK results are presented as a table of scores, but the authors do not provide a clear statistical or structural criterion for what constitutes a "significant" alteration in DNA binding. The differences in HADDOCK scores between wild-type and mutant complexes are not tested for significance, and the authors do not discuss whether the observed differences are within the expected variability of the docking method. Furthermore, the authors state that "a variation in HADDOCK scores or electrostatic energies was considered significant only when the standard deviations did not overlap with those of the native complex," but this criterion is applied inconsistently. For example, the G1222S mutant has a HADDOCK score of −105.7 ± 9.8, which does not overlap with the wild-type score of −131.4 ± 2.8, yet the authors do not discuss this mutant in the text. Conversely, the R1424H mutant has a score of −123.7 ± 5.5, which does overlap with the wild-type, yet it is selected for MD simulations. The selection criteria for which mutants to discuss and which to carry forward to MD are not clearly articulated.
  - **Why it matters** The interpretation of docking results is central to the study's conclusions about the functional impact of nsSNPs. Without clear criteria for significance and a consistent application of those criteria, the conclusions are not robust. The selection of mutants for MD simulations appears arbitrary, which undermines the credibility of the downstream analysis.
  - **Resolution test** The authors should clearly define their criteria for identifying significant changes in DNA binding, apply these criteria consistently across all mutants, and justify their selection of mutants for MD simulations. They should also discuss the limitations of using HADDOCK scores as a proxy for binding affinity.

  - **Concern ID** R1-M4
  - **Severity** Major
  - **Blocking** No
  - **Axis** Interdisciplinary readership
  - **Claim pointer** The authors claim that the identified compounds "may represent potentially more effective, less toxic, and more stable alternatives under physiological conditions" compared to nucleoside analogs.
  - **Evidence pointer** Section 3.3.2, Section 3.3.3, Section 4
  - **Concern** This claim is speculative and not supported by the data presented. The ADMET predictions are based on computational tools and do not constitute evidence of safety or efficacy. The comparison to nucleoside analogs is made without any direct comparative analysis. The authors do not discuss the known toxicity profiles of the identified compounds, nor do they address the fact that many natural compounds with high binding affinity in silico fail in later stages of drug development.
  - **Why it matters** Overstated claims can mislead readers and detract from the credibility of the study. The manuscript should clearly distinguish between computational predictions and experimentally validated findings.
  - **Resolution test** The authors should temper their language and clearly state that these are preliminary computational predictions that require experimental validation. They should also provide a more balanced discussion of the limitations of in silico drug discovery.

- **Minor Comments**

  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Readability for nonspecialists
  - **Affected element** Section 2.1, Figure 1
  - **Evidence pointer** Section 2.1
  - **Issue** The workflow description in Section 2.1 is presented as a single paragraph with numbered steps, which is difficult to follow. The figure is referenced but not viewable.
  - **Required correction** Consider presenting the workflow as a bulleted list or a more structured format. Ensure that the figure is self-explanatory and that the text provides sufficient context for readers who cannot view the figure.

  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Technical soundness
  - **Affected element** Section 2.5.3.1
  - **Evidence pointer** Section 2.5.3.1
  - **Issue** The authors state that "the docking grid box was specifically configured to cover the binding site residues identified via PDBsum." However, the specific residues used to define the binding site are not listed, and it is unclear whether the same grid was used for all mutants. This is important because mutations can alter the binding site geometry.
  - **Required correction** Provide a list of the binding site residues used to define the grid box and clarify whether the grid was adjusted for each mutant.

  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Scientific importance
  - **Affected element** Section 3.1.2, Table 2
  - **Evidence pointer** Section 3.1.2
  - **Issue** The authors note that some variants are reported in ClinVar in a germline context of congenital disorders, but they do not discuss the potential relevance of these findings. The connection between the identified nsSNPs and the diseases mentioned in the introduction is not clearly established.
  - **Required correction** Add a brief discussion of the potential clinical relevance of the identified variants, even if speculative, to strengthen the scientific importance of the study.

  - **Concern ID** R1-m4
  - **Severity** Minor
  - **Axis** Readability for nonspecialists
  - **Affected element** Section 3.3.2
  - **Evidence pointer** Section 3.3.2
  - **Issue** The text states that "the five compounds selected in our study exhibited binding energies ranging from −9.7 to −10.3 kcal/mol, suggesting a potential biological affinity." The term "potential biological affinity" is vague and not well-defined.
  - **Required correction** Define what constitutes "potential biological affinity" in the context of docking scores and provide context for how these values compare to known DNMT1 inhibitors.

  - **Concern ID** R1-m5
  - **Severity** Minor
  - **Axis** Technical soundness
  - **Affected element** Section 2.6
  - **Evidence pointer** Section 2.6
  - **Issue** The authors state that "all selected ligands were parameterized as neutral species (net charge = 0 e)." This is a significant simplification, as some of the compounds may be ionized at physiological pH. This could affect the accuracy of the MD simulations.
  - **Required correction** Justify the choice of neutral species or discuss the potential impact of ionization state on the simulation results.

- **Assessment against Nature-style criteria**
  - **Originality** The study applies a standard in silico pipeline to a well-studied target. The combination of nsSNP analysis with virtual screening and MD is not novel. The specific compounds and variants may be new, but the approach is not.
  - **Scientific importance** The study addresses a relevant topic, but the lack of experimental validation limits its impact. The findings are hypothesis-generating at best and do not provide definitive insights into DNMT1 function or therapeutic potential.
  - **Interdisciplinary readership** The study may appeal to computational biologists and natural product researchers, but the lack of experimental data and the narrow focus on a single target may limit broader interest.
  - **Technical soundness** The methodology is generally sound but lacks sufficient detail in several areas, particularly MD simulations and the criteria for interpreting docking results. The selection of mutants for MD simulations appears arbitrary.
  - **Readability for nonspecialists** The manuscript is generally well-written but contains some jargon and lacks clear explanations of the significance of the findings for a broader audience.

- **Recommendation posture** Currently not established from the provided evidence. The study is a competent in silico analysis, but it does not provide sufficient evidence to support the claims of therapeutic potential or significant biological insight. The manuscript would require substantial revisions, including experimental validation or a significant reframing of the claims, before it could be considered for publication. The technical concerns regarding MD simulation methodology and the interpretation of docking results must also be addressed.