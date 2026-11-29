## Review setup

- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no full text, figures, tables, or supplementary materials were provided
- **Shared manuscript claim summary** The authors present a comparative-genomic pipeline (Motif-Miner) that partitions genes within BiG-FAM BGC families into orthologous clusters and discovers conserved upstream motifs. Applied to 994 families (>660,000 BGCs), the pipeline recovered characterised operators (EctR1, Fur, IdeR) and mapped pathway-specific regulators across 921 families using curated TF family profiles. Sequence similarity networks and motif clustering resolved TF subfamilies with motifs matching characterised binding sites. A web resource (BGC-TFBS) and open-source code are provided.
- **Visible evidence base** Abstract text only; URLs and DOIs for code, data, and web resource
- **Missing materials affecting confidence** Full manuscript, all figures, tables, supplementary materials, benchmark details, statistical validations, and method descriptions

## Reviewer

- **Overall assessment** The abstract describes a potentially valuable bioinformatics resource for linking transcription factors to binding sites in microbial biosynthetic gene clusters. The scale of the analysis (994 families, >660,000 BGCs) is impressive, and the recovery of known regulatory elements provides a useful sanity check. However, the abstract alone does not provide sufficient methodological detail to assess the robustness of the motif discovery approach, the statistical significance of the findings, or the biological validity of the predicted TF binding site pairs. The claims are plausible but not fully verifiable from the supplied material.
- **Who would be interested in the results, and why** Researchers in microbial secondary metabolism, synthetic biology, and regulatory genomics would be interested. Those working on BGC activation for natural product discovery would benefit from prioritised candidate TF binding site pairs. The resource could also serve the broader community studying transcriptional regulation in bacteria.
- **Major strengths** The scale of the analysis is substantial. The recovery of known regulatory elements (EctR1, Fur, IdeR) provides a validation anchor. The distinction of regulator lineage confinement is biologically meaningful. The open-source availability of the pipeline and web resource supports reproducibility and community use.
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** The pipeline "discovers motifs conserved in their upstream regions" and "recovered characterised operators"
  - **Evidence pointer** Abstract, Results section (location not provided)
  - **Concern** The abstract does not describe the motif discovery algorithm, the background model, the significance threshold, or the false discovery control. Without this information, it is impossible to assess whether the recovered motifs are statistically enriched or could arise by chance in upstream regions of orthologous gene clusters.
  - **Why it matters** Motif discovery in upstream regions is prone to false positives, especially when sequences are GC-rich or when orthologous groups are small. The core claim of the pipeline depends on the statistical rigour of the motif enrichment test.
  - **Resolution test** Provide details on the motif discovery method, including the background model, significance thresholds, multiple testing correction, and a benchmark against known motifs with positive and negative controls.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Technical soundness
  - **Claim pointer** "Profiling BGC-encoded proteins against curated TF families mapped pathway-specific regulators across 921 families"
  - **Evidence pointer** Abstract, Results section (location not provided)
  - **Concern** The abstract does not specify the criteria for assigning a BGC-encoded protein to a TF family, the curation status of the TF family database, or the thresholds used for family assignment. The claim that LysR appears in "every biosynthetic class" and LytTR is "RiPP-restricted" is presented without supporting statistics or error estimates.
  - **Why it matters** TF family assignment is a classification problem with inherent uncertainty. Overly permissive thresholds would inflate the apparent coverage across families, while overly strict thresholds would miss true assignments. The biological conclusions about class restriction depend on the reliability of these assignments.
  - **Resolution test** Describe the TF family profiling method, including the database version, assignment thresholds, and validation against a manually curated set of known BGC regulators. Provide confidence metrics for the family assignments.
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence quality
  - **Claim pointer** "Sequence similarity networks of 20 regulator families, combined with motif clustering, resolved TF subfamilies whose motifs match characterised binding sites"
  - **Evidence pointer** Abstract, Results section (location not provided)
  - **Concern** The abstract does not state how many of the 20 regulator families yielded subfamilies with matching characterised binding sites, how the matching was performed, or how many of the matches were previously unknown. The phrase "match characterised binding sites" is ambiguous without a definition of match (sequence identity, motif similarity score, manual curation).
  - **Why it matters** The central claim of the resource is that it prioritises candidate TF binding site pairs. Without a quantitative account of how many predictions match known biology and how many are novel, the utility of the resource cannot be evaluated.
  - **Resolution test** Provide a quantitative summary of the number of TF subfamilies resolved, the number with motif matches to characterised binding sites, the match criteria, and a breakdown of known versus novel predictions.
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Readability
  - **Affected element** Abstract, Results section
  - **Evidence pointer** Abstract (location not provided)
  - **Issue** The abstract uses the term "regulator lineage" without defining it. It is unclear whether this refers to phylogenetic lineage of the regulator, the BGC family lineage, or the taxonomic lineage of the host organism.
  - **Required correction** Define "regulator lineage" at first use or rephrase to avoid ambiguity.
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Reproducibility
  - **Affected element** Availability section
  - **Evidence pointer** Abstract, Availability and Implementation section
  - **Issue** The abstract states that the web resource is available without registration, but it does not specify the browser requirements, the expected query format, or whether the resource supports programmatic access via an API.
  - **Required correction** Add a sentence describing the web interface and any API access for programmatic queries.
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Completeness
  - **Affected element** Abstract, Results section
  - **Evidence pointer** Abstract (location not provided)
  - **Issue** The abstract mentions "994 families (>660,000 BGCs)" but does not state how many of these families yielded at least one conserved motif or at least one TF assignment. The denominator for the subsequent claims is unclear.
  - **Required correction** Report the number of families with successful motif discovery and TF assignment to clarify the effective coverage of the pipeline.
- **Technical failings that need to be addressed before the case is established** R1-M1 (motif discovery statistical rigour), R1-M2 (TF family assignment reliability), R1-M3 (quantitative validation of predicted binding site matches)
- **Assessment against Nature-style criteria** Originality: the combination of orthologous gene clustering with motif discovery across BGC families at this scale appears novel, though the abstract does not fully distinguish it from prior comparative genomics approaches. Scientific importance: the potential to prioritise TF binding site pairs for experimental testing is valuable for natural product discovery, but the importance depends on the reliability of the predictions. Interdisciplinary readership: the work bridges microbial genomics, regulatory biology, and bioinformatics, which could attract a broad audience. Technical soundness: not assessable from the abstract alone; the missing methodological details are critical. Readability for nonspecialists: the abstract is largely accessible, but terms such as "regulator lineage" and "RiPP-restricted" could be clarified for a general audience.
- **Recommendation posture** Currently not established from the provided evidence. The abstract describes a promising resource, but the technical details required to assess the validity of the core claims are not visible. A full review of the manuscript would be needed to determine whether the pipeline is statistically sound and whether the predictions are biologically meaningful.

## Risk / unsupported claims

- The claim that the pipeline "recovered characterised operators" is supported only by the abstract's assertion; the specific validation details are not visible.
- The claim that LysR appears in "every biosynthetic class" is presented without supporting statistics or error estimates.
- The claim that LytTR is "RiPP-restricted" is presented without evidence that the absence from other classes is not due to detection limits.
- The claim that the resource "prioritises candidate TF binding site pairs" is not quantitatively supported in the abstract.
- The overall performance of the pipeline (sensitivity, specificity, precision) is not reported and cannot be assessed.