## Review setup

- **Input scope** Abstract only
- **Assessment boundary** Claims and conclusions as stated in the abstract, without access to full-text methods, figures, or supplementary data
- **Shared manuscript claim summary** The authors propose that the BRCA2 Tower domain acts as a nucleation scaffold for RAD51 filament assembly on double-stranded DNA, based on cryo-EM structures, crosslinking mass spectrometry, AlphaFold-guided engineering, and single-molecule analyses of a BRCA2 construct comprising the DNA-binding domain and C-terminal sequence
- **Visible evidence base** Abstract text only; no figures, tables, methods, or supplementary materials provided
- **Missing materials affecting confidence** Full manuscript, all figures and tables, experimental methods, statistical analyses, construct details, cryo-EM validation metrics, mass spectrometry parameters, single-molecule assay conditions, and any control experiments

## Reviewer

- **Overall assessment** The abstract presents a potentially significant finding that the BRCA2 Tower domain, previously not implicated in RAD51 filament formation, may serve as a nucleation scaffold on double-stranded DNA. The claim is mechanistically plausible and would be of interest to the DNA repair and genome stability communities. However, the evidence base available for this review is limited to the abstract, and several critical details cannot be assessed. The central claim that the Tower domain is a nucleation scaffold for RAD51 on dsDNA is stated with confidence, but the abstract does not provide sufficient quantitative or comparative data to evaluate the strength of this conclusion. The relationship between the proposed dsDNA nucleation function and replication fork protection remains correlative rather than demonstrated.
- **Who would be interested in the results, and why** Researchers studying homologous recombination, DNA double-strand break repair, replication fork stability, and genome maintenance would find these results relevant. Structural biologists working on recombinase filament assembly and those interested in BRCA2 functional domains would also be engaged. Clinically oriented investigators studying hereditary breast and ovarian cancer may find the mechanistic link between a specific BRCA2 domain and replication fork protection informative for understanding pathogenic variants.
- **Major strengths** The study combines multiple orthogonal approaches, including cryo-EM, crosslinking mass spectrometry, AlphaFold-guided engineering, and single-molecule analysis, which provides a robust methodological framework. The identification of a previously unrecognized interface for RAD51 filament formation on dsDNA has the potential to advance understanding of BRCA2 function beyond the well-characterized BRC repeat-mediated ssDNA loading. The focus on replication fork protection addresses an area where the mechanistic role of BRCA2 remains incompletely defined.
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence sufficiency
  - **Claim pointer** The abstract states that the Tower domain is a previously-unrecognised interface for RAD51 filament formation and that BRCA2 promotes RAD51 filament nucleation on dsDNA as part of its role in replication fork protection
  - **Evidence pointer** Abstract text; location not provided
  - **Concern** The abstract asserts a functional role for the Tower domain in RAD51 filament nucleation on dsDNA, but the evidence described is indirect. The cryo-EM structures show BRCA2-loaded filaments with RAD51 targeted to the duplex portion of tailed DNA, and the single-molecule analysis shows RAD51 occupancy of ssDNA that is compromised by Tower domain deletion. However, the abstract does not specify whether the cryo-EM structures directly resolve the Tower domain in contact with RAD51, whether the crosslinking mass spectrometry identifies specific crosslinks between the Tower domain and RAD51, or whether the single-molecule assay directly measures nucleation on dsDNA versus subsequent extension onto ssDNA. The causal link between Tower domain function and replication fork protection is stated as a suggestion, but no functional data in cellular or biochemical systems are described to support this connection.
  - **Why it matters** The central novelty of the paper rests on the claim that the Tower domain is a nucleation scaffold for RAD51 on dsDNA. If the structural and biochemical evidence does not directly demonstrate a physical interface between the Tower domain and RAD51, or if the functional assays do not isolate nucleation from elongation, the conclusion would be overstated. The replication fork protection claim requires functional validation that is not evident from the abstract.
  - **Resolution test** The full manuscript must show that the cryo-EM density unambiguously assigns the Tower domain at the RAD51 interface, that crosslinking mass spectrometry identifies specific residue-level contacts between the Tower domain and RAD51, and that the single-molecule assays distinguish nucleation on dsDNA from filament extension. Functional experiments linking Tower domain activity to replication fork protection, such as cellular assays with Tower domain mutants, would be required to support the physiological relevance claim.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Functional relevance
  - **Claim pointer** The abstract concludes that BRCA2 promotes RAD51 filament nucleation on dsDNA as part of its role in replication fork protection
  - **Evidence pointer** Abstract text; location not provided
  - **Concern** The abstract does not describe any experiments that directly test replication fork protection. The connection between the observed biochemical activity and the proposed physiological role is inferred rather than demonstrated. No data on replication fork stability, nascent DNA degradation, or cellular responses to replication stress are mentioned. The phrase "as part of its role" suggests a functional link, but the evidence base described in the abstract does not include any replication-related assays.
  - **Why it matters** The title and abstract frame the finding within the context of replication fork protection, which is a major unresolved question in BRCA2 biology. If the manuscript does not include functional data connecting the Tower domain to fork protection, the conclusion would exceed the evidence. The significance of the finding for the replication field depends on this link being experimentally established.
  - **Resolution test** The full manuscript must include experiments that directly assess replication fork protection, such as DNA fiber assays, degradation assays, or cell-based complementation studies with Tower domain mutants. Alternatively, the abstract should be revised to present the replication fork protection connection as a hypothesis rather than a conclusion.
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Clarity
  - **Affected element** Terminology
  - **Evidence pointer** Abstract text
  - **Issue** The term "nucleation scaffold" is used without definition. It is unclear whether this refers to a role in initiating filament assembly, stabilizing a nucleation complex, or providing a platform for RAD51 recruitment. The distinction matters for interpreting the proposed mechanism.
  - **Required correction** Define "nucleation scaffold" in the context of the proposed mechanism, specifying whether the Tower domain promotes the initial RAD51 nucleation event on dsDNA or stabilizes a pre-nucleation complex.
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Quantitative reporting
  - **Affected element** Kinetic claims
  - **Evidence pointer** Abstract text
  - **Issue** The abstract states that BRCA2DBDC promotes "fast and dynamic" RAD51 filament assembly, but no quantitative parameters are provided. Without rate constants, assembly timescales, or comparison to controls, the claim of speed and dynamism cannot be evaluated.
  - **Required correction** Provide quantitative measures of assembly kinetics, such as rate constants or half-times, and compare these to appropriate controls, including BRCA2 constructs lacking the Tower domain.
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Construct description
  - **Affected element** BRCA2DBDC definition
  - **Evidence pointer** Abstract text
  - **Issue** The construct BRCA2DBDC is described as comprising the DNA-binding domain and adjoined C-terminal sequence, but the abstract does not specify the exact boundaries, whether the Tower domain is included within this construct, or how the construct relates to full-length BRCA2.
  - **Required correction** Specify the amino acid boundaries of BRCA2DBDC, confirm the inclusion of the Tower domain, and clarify the relationship of this construct to full-length BRCA2 and to the BRC repeat region.
  - **Concern ID** R1-m4
  - **Severity** Minor
  - **Axis** Experimental controls
  - **Affected element** Deletion mutant validation
  - **Evidence pointer** Abstract text
  - **Issue** The single-molecule analysis shows compromised RAD51 occupancy with Tower domain deletion, but the abstract does not state whether the deletion mutant was validated for proper folding, stability, or DNA-binding activity. A deletion that disrupts global structure would confound the interpretation.
  - **Required correction** Describe validation of the Tower domain deletion mutant, including biophysical characterization confirming structural integrity and DNA-binding competence.

## Risk / unsupported claims

- The claim that the Tower domain is a nucleation scaffold for RAD51 filament assembly on dsDNA is not fully supported by the abstract-level evidence, as direct structural or biochemical demonstration of the Tower domain-RAD51 interface is not described.
- The conclusion that BRCA2 promotes RAD51 filament nucleation on dsDNA as part of its role in replication fork protection is unsupported by the abstract, as no replication fork-related functional data are described.
- The claim of "fast and dynamic" filament assembly is not quantitatively supported.
- The physiological relevance of the proposed mechanism to replication fork protection is not assessable from the provided material.