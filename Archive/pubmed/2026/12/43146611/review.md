## Review setup

- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no figures, methods, or supplementary material were provided
- **Shared manuscript claim summary** The authors propose, based on domain annotation and structural comparisons of AlphaFold models, that the chromatin-side components of two meiotic telomere-attachment systems, the Bqt1-Bqt2 bridge of fission yeast and the TERB1-TERB2-MAJIN complex of animals, may share a common ancestor. Specific claims include detection of a TERB2 domain in the choanoflagellate Salpingoeca rosetta, structural similarity between the N-terminal globular domain of MAJIN and Bqt1 above unrelated controls, weaker similarity between Bqt2 and the N-terminal region of TERB2, and placement of Bqt1 and MAJIN in a restricted structural family extending across several fungal phyla.
- **Visible evidence base** Abstract text only; no figures, tables, methods, statistical details, or accession numbers were provided
- **Missing materials affecting confidence** Full manuscript, all figures and tables, methods for structural comparison and domain annotation, statistical thresholds and controls, AlphaFold model identifiers, sequence accession numbers, and any validation of structural alignments

## Reviewer

- **Overall assessment** The abstract presents an intriguing hypothesis with potentially broad evolutionary implications, but the evidence base visible in the abstract is insufficient to evaluate the technical soundness of the structural comparisons or the robustness of the domain annotations. The claims are plausible but currently rest on assertions without accessible quantitative support. The evolutionary inference, particularly the suggestion of a common ancestor for components of two systems previously considered unrelated, is significant if correct, but the abstract alone does not establish it.
- **Who would be interested in the results, and why** Researchers studying meiotic chromosome dynamics, telomere biology, nuclear envelope architecture, and evolutionary cell biology would be interested. The claim of a deep evolutionary link between fungal and metazoan meiotic telomere attachment systems challenges current textbook views and could reshape understanding of how this conserved process evolved. Structural biologists interested in divergent protein families and the limits of sequence-based homology detection would also find the results relevant.
- **Major strengths** The hypothesis is clearly stated and addresses a genuine gap in current knowledge. The use of AlphaFold models for structural comparison is a modern and appropriate approach for detecting homology beyond sequence similarity. The claim is framed with appropriate caution, explicitly noting that experimental tests are needed. The evolutionary scope of the claim, extending from choanoflagellates to multiple fungal phyla, is ambitious and potentially transformative.
- **Major Concerns** The abstract provides no quantitative evidence for the claimed structural similarities. No similarity scores, statistical significance values, or comparison to unrelated controls are reported. The domain annotation of TERB2 in Salpingoeca rosetta is stated without supporting evidence such as sequence identity, domain boundaries, or confidence scores. The claim that Bqt1 and MAJIN form a restricted family across multiple fungal phyla is made without any indication of the number of sequences, the search methodology, or the thresholds used. The abstract does not describe how the structural comparisons were performed, including alignment methods, model quality filtering, or correction for multiple testing.
- **Minor Comments** The abstract would benefit from stating the number of species or sequences examined in the structural search. The phrase "well above unrelated controls" is vague and should be replaced with specific statistical measures. The relationship between the choanoflagellate TERB2 domain and the metazoan complex is not clarified, specifically whether this represents a complete complex or only a single component. The abstract does not indicate whether the structural similarity between MAJIN and Bqt1 is confined to the N-terminal globular domain or extends to other regions.
- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3, R1-M4
- **Assessment against Nature-style criteria** Originality is high, as the claim of common ancestry for these two systems is novel and challenges established views. Scientific importance is potentially substantial, as it would revise understanding of a conserved meiotic process and demonstrate the power of structural approaches in detecting deep homology. Interdisciplinary readership is plausible, spanning cell biology, evolutionary biology, and structural biology. Technical soundness cannot be assessed from the abstract alone, as no methods or quantitative results are provided. Readability for nonspecialists is adequate, though the abstract assumes familiarity with meiotic telomere attachment systems and structural comparison terminology.
- **Recommendation posture** Currently not established from the provided evidence. The hypothesis is interesting and worth pursuing, but the abstract does not provide sufficient technical detail to evaluate the validity of the structural comparisons or the evolutionary inference. A revised version with full methods, quantitative results, and access to the underlying data would be required to assess the claims properly.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The N-terminal globular domain of MAJIN is structurally similar to Bqt1, well above unrelated controls, and a weaker similarity is detected between Bqt2 and the N-terminal region of TERB2.
- **Evidence pointer** Abstract text; location not provided
- **Concern** The abstract reports structural similarities without providing any quantitative measures such as TM-scores, RMSD values, Z-scores, or statistical significance thresholds. The phrase "well above unrelated controls" is not operationalized, and no information is given about the nature of the controls, the number of comparisons performed, or how multiple testing was handled.
- **Why it matters** Structural similarity claims are only meaningful when accompanied by rigorous statistical thresholds and appropriate controls. Without these, the reader cannot distinguish genuine homology signals from artifacts of the comparison method or chance similarities among globular domains.
- **Resolution test** Provide specific similarity scores with statistical significance values, describe the control set and how it was matched for size and complexity, and report the distribution of scores for unrelated proteins to demonstrate that the observed similarities exceed this distribution.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** A TERB2 domain is detected in the choanoflagellate Salpingoeca rosetta, indicating that part of the metazoan complex predates animals.
- **Evidence pointer** Abstract text; location not provided
- **Concern** The detection of a TERB2 domain in Salpingoeca rosetta is stated as a finding, but no evidence is provided for how this domain was identified, its sequence boundaries, its confidence score, or its relationship to metazoan TERB2 sequences. The evolutionary inference depends entirely on the reliability of this annotation.
- **Why it matters** Domain annotation errors are common, particularly for divergent sequences, and a false positive would invalidate the claim that the metazoan complex predates animals. The evolutionary conclusion is only as strong as the domain detection.
- **Resolution test** Provide the domain annotation method, the specific region identified, alignment of the choanoflagellate sequence with metazoan TERB2, and confidence metrics such as those from InterPro, Pfam, or equivalent tools.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** An unbiased structural search places Bqt1 and MAJIN in a restricted family extending beyond fission yeast to Basidiomycota, Chytridiomycota, Zoopagomycota, and Glomeromycota.
- **Evidence pointer** Abstract text; location not provided
- **Concern** The abstract claims a restricted family across multiple fungal phyla but provides no information about the search database, the search algorithm, the number of hits, the score thresholds, or the phylogenetic distribution of the identified sequences. The term "restricted" is undefined.
- **Why it matters** The breadth of the proposed family is central to the evolutionary claim. Without details on the search methodology and results, the reader cannot assess whether the family is genuinely restricted or whether the search parameters artificially limited the results.
- **Resolution test** Describe the structural search protocol, report the number of significant hits per phylum, provide the score distributions, and show that the identified family is distinct from other structural families in the same database.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Reproducibility
- **Claim pointer** Domain annotation and structural comparisons of AlphaFold models suggest that the chromatin-side components of two meiotic telomere-attachment systems may share a common ancestor.
- **Evidence pointer** Abstract text; location not provided
- **Concern** The abstract does not identify which AlphaFold models were used, their version, their confidence metrics, or how model quality was assessed before structural comparison. No accession numbers or database identifiers are provided for any of the sequences or models.
- **Why it matters** Reproducibility is a core requirement for scientific claims. Without identifiers for the models and sequences, other researchers cannot verify the findings or extend the analysis. Low-quality regions of AlphaFold models can produce spurious structural similarities.
- **Resolution test** Provide AlphaFold model identifiers, sequence accession numbers, per-residue confidence scores for the regions compared, and a description of how model quality was filtered before analysis.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract text
- **Evidence pointer** Abstract text; location not provided
- **Issue** The abstract does not state how many species or sequences were included in the structural search, making it difficult to gauge the breadth of the analysis.
- **Required correction** Add the number of species and sequences examined in the structural search.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Precision
- **Affected element** Abstract text
- **Evidence pointer** Abstract text; location not provided
- **Issue** The phrase "well above unrelated controls" is imprecise and does not convey the magnitude or statistical basis of the difference.
- **Required correction** Replace with specific scores and statistical measures, such as Z-scores or empirical p-values.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Scope
- **Affected element** Abstract text
- **Evidence pointer** Abstract text; location not provided
- **Issue** The abstract does not clarify whether the choanoflagellate TERB2 domain is part of a complete TERB1-TERB2-MAJIN complex or represents an isolated component.
- **Required correction** State whether other components of the complex were detected in Salpingoeca rosetta or whether only TERB2 was found.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Abstract text
- **Evidence pointer** Abstract text; location not provided
- **Issue** The abstract does not indicate whether the structural similarity between MAJIN and Bqt1 is limited to the N-terminal globular domain or extends to other regions of the proteins.
- **Required correction** Specify the extent of the structural similarity and whether it covers the full domain or only a subregion.

## Risk / unsupported claims

- The claim that the N-terminal globular domain of MAJIN is structurally similar to Bqt1 "well above unrelated controls" is unsupported in the abstract because no quantitative measures or control descriptions are provided.
- The claim that a TERB2 domain is detected in Salpingoeca rosetta is unsupported because no annotation evidence or confidence metrics are provided.
- The claim that Bqt1 and MAJIN form a restricted family across multiple fungal phyla is unsupported because no search methodology or results are described.
- The broader claim of common ancestry for the two systems is not established from the abstract alone, as it depends on the three unsupported sub-claims above.
- The evolutionary inference that part of the metazoan complex predates animals is not assessable without details on the choanoflagellate domain detection and its phylogenetic context.