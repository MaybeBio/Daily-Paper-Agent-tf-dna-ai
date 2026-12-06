## Review setup
- **Input scope** Full manuscript text (Abstract, Introduction, Computational methodology, Results and discussion, Conclusion, Supporting information list)
- **Assessment boundary** Scientific soundness, methodological rigor, internal consistency, and validity of conclusions based solely on the provided manuscript text. No external literature or data verification performed.
- **Shared manuscript claim summary** The authors use duplicate 100 ns all-atom MD simulations and MM/PBSA calculations to claim that five clinically relevant ETV6 point mutations (Q347P, R396G, R399C, R418G, W380R) destabilize larotrectinib binding relative to wild-type ETV6, with Q347P, W380R, and R418G being most disruptive, and that this provides a mechanistic basis for potential therapeutic resistance in Ewing sarcoma.
- **Visible evidence base** Abstract, Introduction, Computational methodology, Results and discussion sections, Tables 1-3 (referenced), Figures 1-11 (referenced), Supporting information S1-S42 (referenced, not provided)
- **Missing materials affecting confidence** Figures 1-11, Tables 1-3, all Supporting information files, structural coordinates, simulation input files, force field parameters, MM/PBSA detailed output, convergence analysis, and any experimental validation data. The manuscript text alone is insufficient to verify quantitative claims.

## Reviewer
- **Overall assessment** The manuscript addresses a potentially interesting question regarding the effect of ETV6 mutations on larotrectinib binding, which could have clinical relevance for NTRK fusion-positive tumors. However, the study has fundamental methodological and conceptual issues that undermine the validity of its central claims. The most critical problem is the lack of a clear biological rationale for why larotrectinib, a kinase inhibitor targeting TRK proteins, would bind to ETV6, a transcription factor. The authors do not provide any experimental evidence for this interaction, nor do they justify the choice of binding site. The docking and simulation results are presented descriptively without sufficient quantitative rigor, and the MM/PBSA values reported are not placed in the context of known limitations of this method. The manuscript also contains internal inconsistencies, including a mismatch between the title and abstract (Q347P) and the results section (Q347A), and the conclusion overreaches by suggesting clinical implications that are not supported by the computational evidence presented.

- **Who would be interested in the results, and why** Computational biophysicists and structural biologists studying protein-ligand interactions and mutation effects might find the methodological approach of interest. Researchers in the field of NTRK inhibitor resistance could potentially be interested if the ETV6-larotrectinib interaction were experimentally validated. However, the lack of experimental validation and the questionable biological premise significantly narrow the potential audience. Clinicians using larotrectinib would not be able to act on these findings without experimental confirmation.

- **Major strengths**
  1. The study addresses a clinically relevant topic, namely resistance mechanisms to a FDA-approved targeted therapy.
  2. The use of duplicate 100 ns MD simulations and multiple analysis metrics (RMSD, RMSF, Rg, SASA, hydrogen bonds, MM/PBSA) represents a standard and comprehensive computational workflow.
  3. The authors include multiple in silico pathogenicity prediction tools and stability estimators, which strengthens the characterization of the mutations.
  4. The manuscript is generally well-structured and the writing is clear in most sections.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Biological premise and target validity
- **Claim pointer** The manuscript claims that larotrectinib binds to ETV6 and that ETV6 mutations affect this binding, with implications for drug response in Ewing sarcoma.
- **Evidence pointer** Abstract, Introduction, Molecular docking section
- **Concern** The central premise of the study is that larotrectinib, a highly selective inhibitor of TRKA/B/C kinases, binds to ETV6, a transcription factor with no reported kinase activity or known small-molecule binding pocket for this class of inhibitors. The authors do not provide any experimental evidence (e.g., co-crystallization, surface plasmon resonance, isothermal titration calorimetry, cellular assays) that larotrectinib actually binds to ETV6. The docking was performed against the full ETV6 structure without a defined or validated binding site, and the choice of the binding pocket is not justified.
- **Why it matters** If larotrectinib does not bind to ETV6 in reality, the entire simulation study is built on a false premise, and all conclusions about mutation effects on binding affinity are meaningless. The clinical relevance of the study depends entirely on the validity of this interaction, which is not established.
- **Resolution test** The authors must provide experimental evidence of larotrectinib-ETV6 binding, or at minimum, a strong structural and biochemical rationale for why this interaction is expected. Alternatively, they should clearly reframe the study as a purely hypothetical computational exercise without clinical implications.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Methodological rigor of docking and binding site definition
- **Claim pointer** The manuscript claims that molecular docking revealed stable ligand-protein interactions with key residues forming favorable binding contacts, and that the docking pose was used for subsequent MD simulations.
- **Evidence pointer** Molecular docking section, Molecular dynamics simulations section
- **Concern** The docking methodology is described in only two sentences. No information is provided on the docking software version, scoring function, search algorithm, grid box dimensions and center, number of poses generated, or the criteria used to select the final pose. Critically, the binding site is not defined or validated. For a transcription factor like ETV6, the identification of a drug-binding pocket is non-trivial and requires justification. The authors do not report docking scores for the mutants, nor do they validate that the docking pose is stable or physiologically relevant before proceeding to MD simulations.
- **Why it matters** Without a properly defined and validated binding site, the docking results and all subsequent MD simulations may be simulating an artifact. The reported binding modes and interaction energies cannot be considered reliable. This is a fundamental methodological flaw that affects the validity of all downstream analyses.
- **Resolution test** The authors must provide a detailed description of the docking protocol, including binding site identification (e.g., using cavity detection algorithms, comparison with known binding sites, or conservation analysis), docking validation (e.g., redocking of a known ligand if available), and a clear rationale for the chosen binding site. Docking scores for all systems should be reported.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Internal consistency and data reporting
- **Claim pointer** The manuscript claims to study the Q347P mutation, but the results section repeatedly refers to Q347A.
- **Evidence pointer** Abstract, Introduction, Computational methodology, Results and discussion (Protein sequence conservation and structural modeling section)
- **Concern** The title, abstract, and methodology consistently state that the Q347P mutation is studied. However, in the "Protein sequence conservation and structural modeling" section, the text refers to "Q347A" on multiple occasions. This is not a minor typographical error; it creates confusion about which mutation was actually modeled and simulated. If the simulations were performed with Q347A instead of Q347P, the results for this variant are invalid. If the text is simply erroneous, it indicates a lack of careful proofreading that undermines confidence in the entire manuscript.
- **Why it matters** Scientific reproducibility requires precise reporting of the exact systems studied. The discrepancy between Q347P and Q347A makes it impossible to determine what was actually simulated. This ambiguity affects the interpretation of all results attributed to this variant and raises questions about the accuracy of other reported details.
- **Resolution test** The authors must clarify which mutation was actually studied and correct all instances of the error. If Q347A was simulated instead of Q347P, the simulations must be repeated with the correct mutation and all results re-analyzed.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** MM/PBSA methodology and interpretation
- **Claim pointer** The manuscript claims that MM/PBSA analysis demonstrated weakened binding affinities and higher energetic variability in mutant systems relative to wild type, with specific values reported in Table 3.
- **Evidence pointer** Free energy calculation section, MM/PBSA binding free energy analysis section, Table 3
- **Concern** The MM/PBSA methodology is described in a single sentence, with no details on the entropy contribution, dielectric constants, or the specific parameters used. The reported binding free energy values (e.g., wild type at -15.62 kcal/mol) are unusually favorable for a protein-ligand interaction and are not placed in the context of known MM/PBSA limitations, which typically overestimate binding affinities. The manuscript does not report standard errors or confidence intervals for the MM/PBSA estimates, making it impossible to assess whether the differences between wild type and mutants are statistically significant. The text also states that the entire 100 ns trajectory was used for MM/PBSA calculations, which is generally not recommended as the method assumes a single conformational state.
- **Why it matters** MM/PBSA is an approximate method with known systematic errors. Without proper error analysis, entropy contributions, and a discussion of the method's limitations, the reported binding free energies cannot be interpreted as reliable measures of relative binding affinity. The claim that mutations "weaken" binding is not supported without statistical significance testing.
- **Resolution test** The authors must provide a detailed description of the MM/PBSA protocol, including entropy calculations, dielectric constants, and error estimates. They should report standard deviations or confidence intervals for all binding free energy values and perform appropriate statistical tests to support claims of significant differences between systems.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** Interpretation of simulation metrics
- **Claim pointer** The manuscript claims that RMSD, RMSF, SASA, and Rg analyses reveal mutation-induced destabilization and that these structural behaviors align closely with the MM/PBSA binding free energy trend.
- **Evidence pointer** MD simulations section, RMSD, RMSF, SASA, Rg, Hydrogen bond analysis sections
- **Concern** The results are presented descriptively without quantitative comparisons. For example, the RMSD values are described as "low" or "elevated" without reporting the actual numerical values for each system in the main text. The claim that "structural behaviors align closely with the MM/PBSA trend" is not supported by any correlation analysis or statistical test. The hydrogen bond analysis is only presented for R1, not for both replicates, which is inconsistent with the stated use of duplicate simulations. The manuscript does not report whether the observed differences between wild type and mutants are statistically significant.
- **Why it matters** Descriptive statements without quantitative support and statistical testing do not constitute rigorous scientific evidence. The claim of alignment between structural metrics and binding free energies requires a formal correlation analysis. The selective reporting of only one replicate for hydrogen bond analysis is a significant omission.
- **Resolution test** The authors must report quantitative values for all metrics in the main text, perform statistical comparisons between wild type and mutants, and provide a formal correlation analysis between structural metrics and binding free energies. Hydrogen bond analysis should be presented for both replicates.

- **Concern ID** R1-M6
- **Severity** Major
- **Blocking** No
- **Axis** Overreach of conclusions
- **Claim pointer** The conclusion states that the findings "provide a mechanistic foundation that can guide future experimental validation" and "support ETV6 as a promising therapeutic target" with implications for "therapeutic response in Ewing sarcoma."
- **Evidence pointer** Conclusion section
- **Concern** The study is purely computational and based on a hypothetical protein-ligand interaction that has not been experimentally validated. The leap from MD simulation results to clinical implications for Ewing sarcoma treatment is not justified. The authors themselves acknowledge in the introduction that ETV6 is a transcription factor, not a kinase, and the relevance of larotrectinib binding to ETV6 in the context of NTRK fusion-driven tumors is speculative. The conclusion overstates the significance of the findings.
- **Why it matters** Overstated conclusions can mislead readers and potentially influence clinical decision-making. The scientific community requires that conclusions be commensurate with the evidence presented. Computational predictions without experimental validation should be framed as hypotheses, not as mechanistic foundations for clinical guidance.
- **Resolution test** The authors must temper their conclusions to reflect the speculative and computational nature of the study. Claims about therapeutic implications should be removed or clearly framed as hypotheses requiring experimental validation.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity and completeness of methodology
- **Affected element** Molecular dynamics simulations section
- **Evidence pointer** Molecular dynamics simulations section
- **Issue** The simulation protocol is described in general terms but lacks specific details. The temperature and pressure coupling methods, the equilibration protocol, the number of steps for each phase, and the specific commands used are not provided. The statement "CHARMM-GUI generated Python workflows supporting system setup" is vague.
- **Required correction** Provide a complete description of the simulation protocol, including all parameters, coupling constants, equilibration steps, and production run settings. This is essential for reproducibility.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Figure and table quality
- **Affected element** Figures 1-11, Tables 1-3
- **Evidence pointer** Results and discussion sections
- **Concern** The figures and tables are referenced but not provided in the manuscript text. It is impossible to assess the quality of the data presentation, the clarity of the figures, or the completeness of the tables. The text descriptions of the figures are brief and do not provide sufficient detail to interpret the data.
- **Required correction** Ensure that all figures and tables are included in the manuscript with clear labels, legends, and sufficient detail. The text should reference specific panels and describe the key findings in each figure.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Language and terminology
- **Affected element** Multiple sections
- **Evidence pointer** Computational methodology section, Results and discussion sections
- **Issue** Some sentences are awkwardly phrased or contain grammatical errors. For example, "Molecular docking a computational which predicts the preferred binding orientation" is grammatically incorrect. The phrase "your energetic analyses" in the RMSD section appears to address the reader directly, which is inappropriate for a scientific manuscript.
- **Required correction** The manuscript should be carefully proofread and edited for grammar and clarity. Direct address to the reader should be removed.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Referencing and citation
- **Affected element** Introduction, Results and discussion
- **Evidence pointer** Introduction section, Results and discussion sections
- **Concern** The manuscript states that "previous studies have primarily focused on clinical associations and static structural characteristics" but does not provide specific citations for these studies. The claim that ETV6 mutations are "clinically relevant" and "recurrently identified in germline leukemia-predisposition cohorts" is made without specific references.
- **Required correction** Provide specific citations for all claims about previous studies and clinical relevance. The reference list should be complete and accurately cited.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Data availability
- **Affected element** Computational methodology, Supporting information
- **Evidence pointer** Computational methodology section, Supporting information list
- **Concern** The manuscript does not state where the simulation input files, topology files, or analysis scripts can be accessed. The supporting information is listed but not provided. For reproducibility, these materials should be made available.
- **Required correction** Provide a data availability statement and make all simulation inputs, outputs, and analysis scripts publicly available in a repository.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Statistical analysis
- **Affected element** Results and discussion sections
- **Evidence pointer** RMSD, RMSF, SASA, Rg, Hydrogen bond analysis sections
- **Concern** No statistical analysis is reported for any of the metrics. The manuscript reports mean values and qualitative descriptions but does not provide standard deviations, confidence intervals, or statistical tests comparing wild type and mutants.
- **Required correction** Perform appropriate statistical analyses for all reported metrics and include the results in the manuscript.

## Risk / unsupported claims
- The claim that larotrectinib binds to ETV6 is entirely unsupported by experimental evidence and is the foundational assumption of the study.
- The claim that the five mutations are "clinically relevant" and associated with Ewing sarcoma is not supported by specific citations or clinical data.
- The claim that "point mutations substantially reshape the dynamic architecture of the binding pocket, reducing larotrectinib stability" is not supported by quantitative statistical analysis.
- The claim that the findings "highlight the importance of time-resolved, residue-level analyses for accurately deciphering the mechanistic basis of mutation-driven drug resistance" overreaches, as no drug resistance phenotype is demonstrated.
- The MM/PBSA binding free energy values are reported without error estimates or statistical significance testing, making the claimed differences between systems unverifiable.
- The alignment between structural metrics (RMSD, SASA, Rg) and binding free energy trends is claimed but not quantitatively demonstrated.
- The clinical implications for "therapeutic response in Ewing sarcoma" are speculative and not supported by the computational data presented.
- The internal inconsistency between Q347P (title, abstract, methods) and Q347A (results) makes the results for this variant uninterpretable.