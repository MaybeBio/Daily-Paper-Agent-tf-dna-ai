## Review setup

- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no figures, methods, or supplementary material were provided for review
- **Shared manuscript claim summary** The authors used AlphaFold3 modeling and all-atom molecular dynamics simulations with AMBER to study the barnacle shell formation protein bsf, reporting calcium binding to an aspartate-rich region, chitin binding predominantly to disordered linkers, and self-healing behavior after force release in steered molecular dynamics simulations
- **Visible evidence base** Abstract text only; no quantitative results, simulation parameters, convergence metrics, or validation data were provided
- **Missing materials affecting confidence** Full manuscript, all figures, simulation methods and parameters, force field details, system setup, convergence criteria, statistical analyses, and supplementary information

## Reviewer

- **Overall assessment** The abstract presents a plausible computational study of a biologically interesting protein, but the evidence base available for review is limited to the abstract alone. The claims regarding calcium binding, chitin binding, and self-healing are stated without quantitative support, making it impossible to assess the technical quality of the simulations or the robustness of the conclusions. The work addresses a relevant question in biomineralization and bioadhesion, and the combination of AlphaFold3 with MD simulations is appropriate in principle, but the current evidence does not establish the case.
- **Who would be interested in the results, and why** Researchers in biomineralization, biomimetic materials, and antifouling technologies would be interested. The bsf protein connects organic and inorganic components in barnacle shells, and understanding its dynamics and binding properties could inform bioinspired materials design and strategies to disrupt barnacle adhesion. Computational biophysicists interested in protein-carbohydrate and protein-mineral interactions may also find the approach relevant.
- **Major strengths** The study addresses a previously unexplored aspect of bsf dynamics, filling a gap between structural prediction and experimental characterization. The combination of AlphaFold3 with all-atom MD and steered MD is a reasonable approach for probing both equilibrium dynamics and mechanical response. The focus on self-healing behavior is an interesting and potentially significant observation if properly supported.
- **Major Concerns** 
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** The authors claim that calcium ions frequently interact with an aspartate-rich region of bsf and that chitin interacts predominantly with the disordered linkers
  - **Evidence pointer** Abstract; location not provided
  - **Concern** No quantitative data are presented to support the binding claims. The abstract does not report interaction frequencies, binding free energies, residence times, or any statistical measure of binding preference. Without such data, the claims of "frequent" and "predominant" interactions cannot be evaluated.
  - **Why it matters** Binding specificity is a central claim of the paper. If the interaction preferences are not robustly quantified and compared against appropriate controls, the conclusions about bsf function in shell assembly are not established.
  - **Resolution test** Provide quantitative metrics such as radial distribution functions, contact frequencies, residence times, or binding free energies, with error estimates from replicate simulations. Show that the aspartate-rich region and disordered linkers are statistically preferred over other regions.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** The authors claim that bsf demonstrated self-healing capacity by returning toward its original state and reforming hydrogen bonds after force release in steered MD simulations
  - **Evidence pointer** Abstract; location not provided
  - **Concern** The self-healing claim is based on a single simulation type with no details on the pulling speed, force constant, number of replicates, or the criteria used to define "return toward its original state." The abstract does not report the extent of structural recovery, the timescale of recovery, or whether the recovered state is thermodynamically stable.
  - **Why it matters** Self-healing is a strong and potentially impactful claim. If the recovery is partial, transient, or an artifact of the simulation protocol, the conclusion would be misleading. The claim requires demonstration that the recovered state is energetically and structurally meaningful.
  - **Resolution test** Report the pulling protocol, show structural overlap metrics such as RMSD or native contact fraction before force application, at maximum extension, and after release, with multiple replicates. Demonstrate that the recovered state persists over extended simulation time and is not a kinetic trap.
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Reproducibility
  - **Claim pointer** The study used AlphaFold3 protein modeling and all-atom MD simulations with AMBER
  - **Evidence pointer** Abstract; location not provided
  - **Concern** No simulation details are provided. The abstract does not state which AMBER force field was used, how the system was solvated and ionized, how the chitin molecule was parameterized, what water model was used, how long the simulations were, or how many replicates were performed. The AlphaFold3 model confidence and the choice of which regions were modeled are also not described.
  - **Why it matters** Reproducibility is a core requirement for computational studies. Without these details, the results cannot be reproduced or independently verified, and the technical quality of the simulations cannot be assessed.
  - **Resolution test** Provide full simulation parameters in the methods section, including force field versions, water model, ion concentration, simulation length, temperature and pressure coupling, number of replicates, and AlphaFold3 confidence metrics.
- **Minor Comments** 
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Clarity
  - **Affected element** Abstract wording
  - **Evidence pointer** Abstract; location not provided
  - **Issue** The phrase "silk-like fibers encoded by the recently discovered barnacle shell formation gene, bsf" conflates the gene, the protein, and the fiber morphology. It is unclear whether the fibers are composed of bsf protein or whether bsf encodes a component of the fibers.
  - **Required correction** Clarify the relationship between the bsf gene product and the observed silk-like fibers, and use consistent terminology for the protein and the gene.
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Scientific context
  - **Affected element** Abstract background
  - **Evidence pointer** Abstract; location not provided
  - **Issue** The abstract states that bsf structure is known to organize into two fourteen-stranded beta sheets, but does not cite the experimental or computational source of this structural information or indicate the confidence level of this assignment.
  - **Required correction** Provide a citation for the structural model and state whether it is experimentally determined or computationally predicted, with appropriate confidence metrics.
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Completeness
  - **Affected element** Abstract conclusions
  - **Evidence pointer** Abstract; location not provided
  - **Issue** The abstract claims the work provides "new insights into its interactions with barnacle shell components beyond what experimental and AI-based protein modeling tools alone can provide," but does not specify what these insights are or how they extend beyond existing knowledge.
  - **Required correction** State explicitly what new mechanistic or functional insights were obtained and how they differ from what experimental or static structural methods would reveal.

## Risk / unsupported claims

- The claim that calcium ions "frequently interact" with an aspartate-rich region is unsupported without quantitative interaction data
- The claim that chitin interacts "predominantly" with disordered linkers is unsupported without quantitative binding data
- The claim of self-healing capacity is unsupported without structural recovery metrics and replicate simulations
- The claim that this is "the first study of bsf dynamics" is unverifiable from the abstract alone and would require a thorough literature search to substantiate
- The claim that the work provides insights "beyond what experimental and AI-based protein modeling tools alone can provide" is not supported by specific examples in the abstract