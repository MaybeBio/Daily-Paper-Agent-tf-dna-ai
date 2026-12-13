## Review setup

- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no figures, tables, methods, or supplementary materials were provided
- **Shared manuscript claim summary** The authors used AlphaFold 3 and molecular dynamics simulations to model substrate complexes of the intramembrane protease RseP from two species. They report that the predicted Aa RseP–CyoE complex reproduces the substrate backbone arrangement of a post-training-cutoff cryo-EM structure, provides missing side chains, and that simulations of both complexes show conserved substrate backbone hydrogen bonds with the membrane-reentrant β sheet, TM3 asparagine, and PCT loop. They further report stable C-terminal binding in the PDZ-C groove, with the scissile bond near the catalytic zinc, despite prior reports that C-terminal interaction does not contribute to substrate selection.
- **Visible evidence base** Abstract text only; no structural models, simulation parameters, trajectory analyses, or statistical validations are visible
- **Missing materials affecting confidence** Full manuscript, all figures, methods details, simulation convergence criteria, force field parameters, system setup, replicate details, and any quantitative comparisons to the cryo-EM structure

## Reviewer

- **Overall assessment** The abstract presents a plausible computational study with potentially interesting implications for substrate recognition by an intramembrane protease. However, the evidence base available for review is limited to the abstract, which precludes verification of the central claims. The claim that AlphaFold 3 reproduces a post-training-cutoff cryo-EM structure is notable and, if robust, would be of interest. The simulation findings are described qualitatively, and the relationship between the observed C-terminal binding and the prior functional data is not fully resolved. The work is likely to interest structural biologists and enzymologists studying intramembrane proteolysis, but the case is not established from the abstract alone.
- **Who would be interested in the results, and why** Structural biologists studying intramembrane proteases, computational biologists using AlphaFold for protein complexes, and biochemists investigating substrate recognition mechanisms in regulated intramembrane proteolysis. The potential demonstration that AlphaFold 3 can predict a structure that postdates its training data would also interest method developers.
- **Major strengths** The study addresses a genuine gap in the cryo-EM model, namely missing side chains and the C-terminal substrate segment. The use of two orthologous systems provides a comparative element. The explicit acknowledgment that C-terminal binding may not contribute to substrate selection, while showing stable binding in simulations, is a nuanced position.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3
- **Assessment against Nature-style criteria** Originality is moderate; the application of AlphaFold 3 to this specific protease is new, but the general approach is not. Scientific importance is potentially significant if the structural predictions are validated, but the abstract does not provide sufficient evidence. Interdisciplinary readership is plausible, spanning structural biology and computational biophysics. Technical soundness cannot be assessed from the abstract alone. Readability for nonspecialists is adequate, though some terms such as "PCT loop" and "PDZ-C groove" are used without definition.
- **Recommendation posture** Currently not established from the provided evidence. The abstract is promising, but the central claims require the full manuscript for verification. A supportive posture would be contingent on the technical concerns being resolved.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** "The predicted Aa RseP–CyoE complex reproduced the substrate backbone arrangement in the cryo-EM structure, which postdates the AlphaFold 3 training cutoff"
- **Evidence pointer** Location not provided
- **Concern** The abstract states that the AlphaFold 3 prediction reproduces the substrate backbone arrangement of a cryo-EM structure that postdates the training cutoff. This is a strong claim that requires quantitative comparison, such as root-mean-square deviation values, per-residue comparisons, and a description of how the comparison was performed. Without these details, the claim cannot be evaluated.
- **Why it matters** This claim is central to the novelty of the study. If the prediction is not quantitatively accurate, the value of the modeling approach is substantially diminished.
- **Resolution test** Provide a quantitative comparison between the AlphaFold 3 model and the cryo-EM structure, including the metric used, the region compared, and the statistical significance of the agreement.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** "In three simulations of each complex, the substrate formed backbone hydrogen bonds with the membrane-reentrant β sheet, the conserved asparagine on TM3, and the PCT loop at corresponding positions in both systems"
- **Evidence pointer** Location not provided
- **Concern** The abstract reports hydrogen bonding patterns from three simulations per complex but provides no quantitative data, such as occupancy percentages, hydrogen bond distances, or time series. The phrase "at corresponding positions" implies a structural alignment that is not described. Without these data, the reproducibility and stability of the interactions cannot be assessed.
- **Why it matters** The hydrogen bonding pattern is the primary evidence for a conserved substrate binding mode. If the interactions are transient or not consistently observed, the conclusion is weakened.
- **Resolution test** Provide occupancy values, distance distributions, and a description of the structural alignment used to define "corresponding positions" across the two systems.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** "The models also placed the substrate C terminus in the PDZ-C groove... with the scissile bond restrained near the catalytic zinc"
- **Evidence pointer** Location not provided
- **Concern** The abstract states that the scissile bond was "restrained" near the catalytic zinc. This wording suggests that a restraint was applied during the simulation, which would compromise the claim that the C-terminal binding is stable and that the scissile bond position is a natural outcome of the simulation. The nature of the restraint, if any, must be clarified.
- **Why it matters** If the scissile bond position was enforced by a restraint, the observation that it remains near the zinc is not informative. This would undermine the conclusion that the model supports a functional geometry.
- **Resolution test** Clarify whether any restraints were applied to the substrate or the scissile bond during the simulations. If restraints were used, describe their nature and justify how the conclusions remain valid.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Readability for nonspecialists
- **Affected element** Abstract text
- **Evidence pointer** Location not provided
- **Issue** The terms "PCT loop" and "PDZ-C groove" are used without definition or context. Nonspecialist readers may not understand these structural features.
- **Required correction** Define these terms on first use, or provide a brief description of their location and function in RseP.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Scientific importance
- **Affected element** Abstract text
- **Evidence pointer** Location not provided
- **Issue** The abstract states that C-terminal binding "has been reported not to contribute to substrate selection" but does not cite the specific study or describe the experimental context. This makes it difficult to assess the significance of the simulation finding.
- **Required correction** Provide a citation and a brief description of the prior experimental evidence, and explain how the simulation results relate to that evidence.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Technical soundness
- **Affected element** Abstract text
- **Evidence pointer** Location not provided
- **Issue** The abstract mentions "contacts in the segment connecting the PCT region and PDZ-C varied among runs" but does not specify the nature of this variability or its potential functional relevance.
- **Required correction** Provide a brief description of the variability, such as which contacts were stable and which were not, and discuss whether this variability is expected given the simulation length.

## Risk / unsupported claims

- The claim that the AlphaFold 3 model reproduces the cryo-EM structure is unsupported without quantitative comparison data.
- The claim that the substrate forms conserved hydrogen bonds in simulations is unsupported without occupancy or distance data.
- The claim that the scissile bond is "restrained" near the zinc is ambiguous and may indicate a methodological artifact that undermines the conclusion.
- The claim that the C-terminal binding is stable is unsupported without trajectory analysis details.
- The relationship between the simulation findings and prior functional data on C-terminal binding is not clearly established.