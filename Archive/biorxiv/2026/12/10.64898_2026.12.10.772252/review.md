## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no figures, tables, methods, or supplementary materials were provided
- **Shared manuscript claim summary** The authors use AlphaFold 3 modeling of full-length Smad1 and Smad4 homotetramers bound to 2,746 genomic DNA sequences, combined with statistical-mechanics analysis of in vivo binding data, to propose that intrinsically disordered regions (IDRs) shape the conformational landscape of TF homo-oligomerization on DNA. They report that Smad1, but not Smad4, exhibits two coexisting conformations distinguished by 3D domain swapping of N-terminal α1 helices, that this swapping is GC-content dependent, and that chimeric linker replacement reduces both the fraction of swapping sequences and GC sensitivity. They predict a tight link between DNA sequence specificity, IDR effects on oligomerization, and transcriptional organization.
- **Visible evidence base** Abstract text only; no figures, tables, methods, statistical details, or supplementary information
- **Missing materials affecting confidence** Full manuscript, all figures and tables, methods description, AlphaFold 3 modeling parameters and confidence metrics, statistical analysis details, in vivo data sources and processing, chimeric construct design and validation, sequence selection criteria for the 2,746 DNA sequences

## Reviewer
- **Overall assessment** The abstract presents a potentially interesting hypothesis linking IDR-mediated conformational selection in TF homo-oligomers to DNA sequence features. However, the evidence base is entirely inaccessible from the abstract alone. The central claims regarding conformational coexistence, GC-dependence, and linker-mediated regulation cannot be evaluated without the underlying structural models, quantitative analyses, and experimental validation. The predictive statement at the end extends well beyond the presented data.
- **Who would be interested in the results, and why** Researchers studying transcription factor DNA-binding specificity, intrinsically disordered protein function, protein-DNA co-complex conformational dynamics, and the biophysical basis of gene regulation. The potential link between IDR-controlled oligomerization and genomic organization could interest structural biologists and computational biologists working on protein-DNA interactions.
- **Major strengths** The hypothesis is mechanistically plausible and addresses an important gap in understanding nonconsensus TF-DNA recognition. The combination of AlphaFold 3 structural modeling with in vivo binding data is a modern and potentially powerful approach. The use of chimeric constructs to test linker function is a logical experimental design.
- **Major Concerns** 
  - R1-M1
  - R1-M2
  - R1-M3
  - R1-M4
- **Minor Comments** 
  - R1-m1
  - R1-m2
  - R1-m3
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3, R1-M4
- **Assessment against Nature-style criteria** Originality: the specific claim that IDRs regulate conformational selection in TF homo-oligomerization on DNA in a GC-dependent manner is novel, though the general concept of IDR-mediated allostery is established. Scientific importance: potentially high if validated, as it could link sequence-level DNA features to TF oligomerization and transcriptional output. Interdisciplinary readership: the topic bridges structural biology, biophysics, and genomics, which could attract broad interest. Technical soundness: cannot be assessed from the abstract; AlphaFold 3 predictions require experimental validation and careful confidence assessment. Readability for nonspecialists: the abstract is dense and assumes familiarity with domain swapping, k-mer specificity, and gapped repeats; it would benefit from clearer framing of the biological significance.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "Both homotetramers strongly bend DNA, yet only Smad1 adopts two coexisting conformations, with and without 3D domain swapping of N-terminal α1 helices."
- **Evidence pointer** Location not provided
- **Concern** The claim of two coexisting conformations for Smad1 but not Smad4 is presented without any quantitative metrics. No information is given on how conformational coexistence was defined, how populations were estimated, or what confidence thresholds were applied to the AlphaFold 3 models. Domain swapping is a major structural rearrangement that requires careful validation, particularly when predicted computationally.
- **Why it matters** The central novelty of the paper rests on this conformational difference between Smad1 and Smad4. If the AlphaFold 3 predictions are not validated by independent methods or at least supported by robust confidence metrics, the entire premise is unsupported.
- **Resolution test** Provide per-model confidence scores, population fractions with error estimates, and either experimental validation (for example, crosslinking, SAXS, or NMR) or a clear justification for why AlphaFold 3 predictions are reliable for this specific structural rearrangement.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Statistical rigor
- **Claim pointer** "Domain swapping occurs for a larger fraction of GC-poor than GC-rich sequences."
- **Evidence pointer** Location not provided
- **Concern** The abstract reports a GC-content dependence but provides no statistical measures. No effect sizes, confidence intervals, or significance tests are mentioned. The number of sequences in each GC category is not stated, and it is unclear whether the 2,746 sequences were balanced for GC content or whether the analysis controlled for confounding factors such as sequence length or motif presence.
- **Why it matters** The GC-dependence is the key link between structural predictions and in vivo binding modes. Without statistical rigor, this correlation could be spurious or driven by a small number of outlier sequences.
- **Resolution test** Report the number of sequences per GC category, the effect size with confidence intervals, and the statistical test used. Show that the GC effect persists after controlling for other sequence features.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Causal inference
- **Claim pointer** "Chimeric constructs show that the intrinsically disordered linker regulates this conformational selection indirectly: replacing the Smad1 linker with that of Smad4 halves the fraction of DNA sequences yielding domain swaps and nearly abolishes the GC-content sensitivity of swapping."
- **Evidence pointer** Location not provided
- **Concern** The chimeric construct experiment is described in a single sentence with no details on how the chimera was designed, expressed, or validated. It is unclear whether the chimera folded correctly, whether the swap affected DNA binding affinity independently of conformational selection, or how many replicates were performed. The word "indirectly" is used without explaining the proposed mechanism.
- **Why it matters** This is the only experimental manipulation in the study and the primary evidence for the causal role of the IDR. If the chimera is misfolded or if the effect is due to altered DNA binding rather than conformational regulation, the conclusion is invalid.
- **Resolution test** Provide full experimental details for the chimera, including expression and purification validation, DNA binding affinity measurements, and replicate numbers. Clarify the proposed indirect mechanism and provide evidence that the linker does not directly contact DNA.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Scope of inference
- **Claim pointer** "We predict that the DNA sequence specificity of TFs and the effect of intrinsically disordered regions on TF oligomerization are tightly linked to organize DNA for transcription."
- **Evidence pointer** Location not provided
- **Concern** This final predictive statement extends from Smad1 and Smad4 to TFs generally and to a global role in organizing DNA for transcription. No evidence is presented that this mechanism generalizes beyond the two TFs studied, and the link to transcriptional organization is speculative.
- **Why it matters** The abstract frames this as a major conclusion, but it is a hypothesis without direct support. Overstating the scope could mislead readers and overstate the significance of the findings.
- **Resolution test** Either temper the claim to the specific TFs studied or provide additional evidence from other TF families or from functional assays linking the conformational behavior to transcriptional output.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract background
- **Evidence pointer** Location not provided
- **Issue** The opening statement that "most binding events in vivo occur outside consensus motifs" is presented without citation or context. This is a contested area, and the statement may be overly broad.
- **Required correction** Add a citation or qualify the statement to reflect the specific context of the TFs studied.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Terminology
- **Affected element** "k-mer specificity"
- **Evidence pointer** Location not provided
- **Issue** The term "k-mer specificity" is used without definition. It is unclear whether this refers to a specific sequence motif length or a general property of Smad1 binding.
- **Required correction** Define the term or provide an example of the k-mer features being referenced.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** Sequence selection
- **Evidence pointer** Location not provided
- **Issue** The abstract states that 2,746 genomic DNA sequences were used but does not describe how these were selected. The choice of sequences could bias the results.
- **Required correction** Briefly describe the sequence selection criteria in the abstract or indicate where this is described in the full manuscript.

## Risk / unsupported claims
- The claim that Smad1 but not Smad4 exhibits two coexisting conformations with and without domain swapping is unsupported without quantitative model confidence data and population estimates.
- The claim of GC-content dependence of domain swapping is unsupported without statistical measures.
- The causal role of the IDR in regulating conformational selection is unsupported without full chimera validation and mechanistic detail.
- The general prediction linking TF sequence specificity, IDR effects, and transcriptional organization extends beyond the evidence presented for two TFs.
- The statement that "most binding events in vivo occur outside consensus motifs" is unverified in this abstract.