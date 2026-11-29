## Review setup

- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence presented in the abstract; no access to full text, figures, tables, or supplementary materials
- **Shared manuscript claim summary** The authors present TFRegDB v2.0, a curated database of experimentally supported human transcription factor effector domains resolved at isoform level, integrating literature curation with high-throughput screens, and providing structural, evolutionary, functional, and genetic annotations for each domain.
- **Visible evidence base** Abstract text only; no figures, tables, or supplementary data provided
- **Missing materials affecting confidence** Full manuscript, database content, validation statistics, curation protocols, comparison with prior version, and any figures or tables

## Reviewer

- **Overall assessment** The abstract describes a substantial and potentially valuable resource for the transcription factor community. The reported scale of expansion (8.7-fold) and the integration of multiple annotation layers are impressive. However, the abstract alone does not provide sufficient detail to evaluate the rigor of the curation process, the accuracy of the annotations, or the usability of the database. Several key claims are unverifiable from the supplied material, and the lack of methodological transparency limits the ability to assess technical soundness.

- **Who would be interested in the results, and why** Researchers studying transcriptional regulation, particularly those investigating activation and repression mechanisms, isoform-specific functions, and the impact of genetic variation on transcription factor activity. The database would also be of interest to computational biologists developing predictive models of effector domain function, and to clinicians or geneticists interpreting variants in transcription factor genes.

- **Major strengths** The reported integration of literature curation with high-throughput screens and the provision of multiple annotation layers (structural, evolutionary, functional, genetic) represent a comprehensive approach. The isoform-level resolution is a notable advance over many existing resources. The inclusion of community-submitted annotations suggests a sustainable model for future updates.

- **Major Concerns**  
  - R1-M1  
  - R1-M2  
  - R1-M3  
  - R1-M4  

- **Minor Comments**  
  - R1-m1  
  - R1-m2  
  - R1-m3  

- **Technical failings that need to be addressed before the case is established** R1-M1 (curation accuracy), R1-M2 (validation of computational predictions), R1-M3 (isoform resolution evidence)

- **Assessment against Nature-style criteria**  
  - **Originality** The concept of a comprehensive, isoform-resolved effector domain database is not entirely novel, given the existence of prior compendia, but the reported scale and integration of multiple data types may represent a meaningful advance. Originality is difficult to fully assess from the abstract alone.  
  - **Scientific importance** The resource addresses a clear gap in the field, as effector domain annotations are indeed scattered and often low-throughput. The potential to enable systematic studies of transcriptional regulation is high.  
  - **Interdisciplinary readership** The database would appeal to molecular biologists, computational biologists, and geneticists, suggesting broad interdisciplinary relevance.  
  - **Technical soundness** Cannot be adequately assessed from the abstract. The curation methodology, validation of high-throughput data, and quality control measures are not described in sufficient detail.  
  - **Readability for nonspecialists** The abstract is clearly written and accessible, with technical terms appropriately defined in context.

- **Recommendation posture** Currently not established from the provided evidence. The abstract presents a promising resource, but the lack of methodological detail and validation data prevents a definitive assessment. Supportive if technical concerns are resolved in the full manuscript.

### Major Concerns

- **Concern ID** R1-M1  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Technical soundness  
- **Claim pointer** "curated from 1072 publications" and "5277 experimentally supported domain reports"  
- **Evidence pointer** Abstract; location not provided  
- **Concern** The abstract claims that every record was manually verified, but no details are provided on the verification protocol, inter-annotator agreement, or how conflicts between literature reports and high-throughput screens were resolved. The scale of 5277 reports across 1072 publications suggests a substantial curation effort, but the reliability of these annotations is central to the database's value.  
- **Why it matters** If the curation process is not rigorously documented and validated, the database may propagate errors from the literature, undermining its utility as a reference resource.  
- **Resolution test** Provide a detailed description of the curation workflow, including inclusion and exclusion criteria, conflict resolution strategies, and a measure of curation accuracy (e.g., a validation set with known ground truth).

- **Concern ID** R1-M2  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Technical soundness  
- **Claim pointer** "precomputed AlphaFold structural models, per-residue conservation at amino acid and nucleotide resolution, computational predictions, short linear motifs, biophysical and disorder profiles, post-translational modifications, germline variants, and the exon-intron structure encoding the domain"  
- **Evidence pointer** Abstract; location not provided  
- **Concern** The abstract lists numerous computational annotation layers but does not specify the methods, parameters, or versions of tools used to generate them. For example, the "computational predictions" of effector domains are not described, and it is unclear whether these predictions are validated against the curated experimental data.  
- **Why it matters** Without methodological transparency, users cannot assess the reliability of these annotations or reproduce them. If the computational predictions are not benchmarked, they may mislead users who rely on them for hypothesis generation.  
- **Resolution test** Provide a supplementary methods section detailing all computational tools, versions, parameters, and any benchmarking or cross-validation performed against the curated experimental annotations.

- **Concern ID** R1-M3  
- **Severity** Major  
- **Blocking** Yes  
- **Axis** Scientific importance  
- **Claim pointer** "resolved at the level of individual protein isoforms"  
- **Evidence pointer** Abstract; location not provided  
- **Concern** The abstract emphasizes isoform-level resolution, but it is not clear how isoform-specific annotations were derived. Many effector domains are shared across isoforms, and the abstract does not explain how the database distinguishes between isoforms that include or exclude a given domain.  
- **Why it matters** If isoform resolution is not accurately implemented, the database could misrepresent the functional repertoire of transcription factors, particularly for genes with complex alternative splicing patterns.  
- **Resolution test** Provide a clear description of how isoform-level annotations are assigned, including how the exon-intron structure is used to map domains to specific isoforms, and how conflicts between isoforms are handled.

- **Concern ID** R1-M4  
- **Severity** Major  
- **Blocking** No  
- **Axis** Interdisciplinary readership  
- **Claim pointer** "allowing users to evaluate how alternative isoforms and genetic variation compromise effector-domain integrity"  
- **Evidence pointer** Abstract; location not provided  
- **Concern** The abstract claims that users can evaluate the impact of genetic variation on effector-domain integrity, but it is not clear what types of variants are included (e.g., germline only, somatic, population-level) or how the impact is assessed (e.g., via structural disruption, conservation scores, or functional predictions).  
- **Why it matters** This feature is likely to attract geneticists and clinical researchers, but without clarity on the variant types and impact assessment methods, the utility of this feature is uncertain.  
- **Resolution test** Specify the variant sources and the criteria used to determine whether a variant compromises effector-domain integrity, with examples of how this information is displayed in the database.

### Minor Comments

- **Concern ID** R1-m1  
- **Severity** Minor  
- **Axis** Readability for nonspecialists  
- **Affected element** Abstract  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The term "effector domains" is used without a brief definition, which may be unclear to readers outside the transcription factor field.  
- **Required correction** Add a brief parenthetical definition, such as "domains that recruit co-activators or co-repressors to modulate transcription."

- **Concern ID** R1-m2  
- **Severity** Minor  
- **Axis** Technical soundness  
- **Affected element** Database accessibility  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The abstract states the database is accessible via an interactive portal, a public REST API, and bulk downloads, but does not mention any usage statistics, uptime guarantees, or data licensing terms.  
- **Required correction** Provide information on data licensing, expected update frequency, and any usage metrics that demonstrate the database is actively maintained and used.

- **Concern ID** R1-m3  
- **Severity** Minor  
- **Axis** Scientific importance  
- **Affected element** Comparison with prior version  
- **Evidence pointer** Abstract; location not provided  
- **Issue** The abstract mentions an "8.7-fold expansion over our previous compendium" but does not describe what was included in the previous version or how the expansion was achieved (e.g., new literature, new high-throughput data, or both).  
- **Required correction** Briefly describe the previous version's scope and the primary sources of the expansion to contextualize the growth.

## Risk / unsupported claims

- The claim of "5277 experimentally supported domain reports" is unverifiable without access to the underlying data and curation protocol.
- The claim of "manual verification of every record" is unverifiable without details on the verification process and quality control measures.
- The claim that users can "evaluate how alternative isoforms and genetic variation compromise effector-domain integrity" is unverifiable without specification of the variant types and assessment methods.
- The claim of "8.7-fold expansion" is unverifiable without a description of the previous compendium's contents.
- The overall utility and accuracy of the database cannot be assessed from the abstract alone; the full manuscript and database content are required.