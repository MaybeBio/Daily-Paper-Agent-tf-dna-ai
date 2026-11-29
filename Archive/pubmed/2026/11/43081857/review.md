## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and evidence as presented in the abstract; no access to full methods, figures, tables, or supplementary data
- **Shared manuscript claim summary** The authors report the first homozygous variant in ZSWIM6 (c.3119G>A, p.Arg1040His) in two siblings from a consanguineous family, presenting with severe syndromic short stature, biochemical features of GH deficiency, microcephaly, and developmental delay. They propose that ZSWIM6 is a transcriptional regulator of HECW2 and ZIC2 promoters, and that three distinct ZSWIM6 variants (including the novel homozygous one) exert allele-specific effects on transcriptional activity, correlating with clinical heterogeneity.
- **Visible evidence base** Abstract text only; no figures, tables, methods details, or supplementary information provided
- **Missing materials affecting confidence** Full clinical data (growth parameters, GH stimulation test results, IGF-1/IGFBP-3 levels, brain imaging, karyotype/microarray), variant filtering and segregation details, functional assay raw data and statistical analysis, AlphaFold modelling parameters and validation, and any comparison with population databases (e.g., gnomAD) are not available

## Reviewer
- **Overall assessment** The abstract presents a potentially novel finding of a homozygous ZSWIM6 variant associated with a distinct syndromic phenotype. The clinical description is concise but plausible, and the functional data, as summarized, suggest allele-specific effects that could explain phenotypic variability. However, the evidence base is too limited to establish the core claims. Key clinical and functional details are missing, and the link between the proposed transcriptional dysregulation and the observed phenotype remains speculative. The manuscript may be of interest to the rare disease genetics and pediatric endocrinology communities, but the current abstract does not provide sufficient evidence to support the conclusions.
- **Who would be interested in the results, and why** Clinicians and researchers in pediatric endocrinology, clinical genetics, and developmental biology would be interested. The report of a novel recessive ZSWIM6 phenotype expands the allelic spectrum and may inform diagnostic testing in consanguineous families with short stature and developmental delay. Functional characterization of ZSWIM6 as a transcriptional regulator could also interest those studying gene regulatory networks in craniofacial and neurodevelopmental disorders.
- **Major strengths** The identification of a first homozygous variant in a gene previously associated only with dominant disorders is clinically significant. The inclusion of functional assays comparing three variants is a strong approach to explore genotype-phenotype correlations. The use of AlphaFold modelling to predict structural consequences adds a complementary layer of analysis.
- **Major Concerns** The abstract lacks critical clinical and experimental details needed to evaluate the claims. The functional assays are described only superficially, and the statistical and biological significance of the reported differences is not stated. The causal link between the variant, transcriptional changes, and the specific phenotype (including GH deficiency) is not established. The novelty of the phenotype is asserted but not fully characterized against known ZSWIM6-related conditions.
- **Minor Comments** The abstract would benefit from specifying the number of functional replicates, the effect sizes, and the statistical tests used. The clinical features should be quantified (e.g., height SDS, head circumference SDS, GH peak levels). The authors should clarify whether the siblings were homozygous for the same variant and whether segregation was confirmed in parents. The term "putative transcription factor" is vague; the functional data should clarify this role.
- **Technical failings that need to be addressed before the case is established** The functional assay results are presented without quantitative data or statistical validation. The AlphaFold predictions are not validated experimentally or compared with known structural data. The clinical phenotype is not fully delineated, and the biochemical evidence for GH deficiency is not provided. The absence of these data prevents assessment of whether the variant is truly pathogenic and whether the proposed mechanism is supported.
- **Assessment against Nature-style criteria** Originality: The finding of a homozygous ZSWIM6 variant is novel and potentially original. Scientific importance: The work could be important for understanding ZSWIM6-related disorders and transcriptional regulation, but the current evidence is insufficient to establish broad significance. Interdisciplinary readership: The topic may attract readers from genetics, endocrinology, and developmental biology, but the abstract does not provide enough depth to engage a wide audience. Technical soundness: The described methods are appropriate in principle, but the lack of data and statistical analysis undermines confidence. Readability for nonspecialists: The abstract is generally clear, but the functional and structural results are presented too briefly for a nonspecialist to assess their validity.
- **Recommendation posture** Currently not established from the provided evidence. The abstract presents a promising hypothesis, but the lack of clinical and functional details prevents a definitive assessment. The authors should provide full data to support the claims.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Clinical validity
- **Claim pointer** The siblings present with severe short stature and biochemical features of GH deficiency, microcephaly, and developmental delay, attributed to the homozygous ZSWIM6 variant.
- **Evidence pointer** Abstract, Introduction and Conclusion; location not provided
- **Concern** The abstract does not provide quantitative clinical data, such as height and head circumference standard deviation scores, GH stimulation test results, IGF-1 and IGFBP-3 levels, or details of the developmental assessment. The term "biochemical features of GH deficiency" is vague and could encompass various diagnostic criteria. Without these data, the phenotype cannot be accurately characterized or compared with known ZSWIM6-related conditions.
- **Why it matters** The core claim of a novel phenotype relies on the precise clinical description. If the GH deficiency is not rigorously documented, the association with ZSWIM6 may be coincidental or confounded by other factors. The novelty of the phenotype is a key selling point, and it must be supported by objective measurements.
- **Resolution test** Provide a detailed clinical table with anthropometric data, endocrine workup results, and neurodevelopmental assessments for both siblings. Specify the diagnostic criteria used for GH deficiency and developmental delay.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Functional evidence
- **Claim pointer** The p.Arg1040His variant reduces ZIC2 activation (loss of function), p.Arg1163Trp enhances ZIC2 activation (gain of function), and p.Arg913Ter specifically increases HECW2 activation (derepression).
- **Evidence pointer** Abstract, Methods and Results; location not provided
- **Concern** The functional assay results are described qualitatively without any quantitative data, such as fold-change in luciferase activity, number of replicates, or statistical significance. It is unclear whether the observed differences are robust or within experimental noise. The choice of HECW2 and ZIC2 promoters as reporters is not justified, and the biological relevance of these targets to the phenotype is not explained.
- **Why it matters** The claim of allele-specific effects is central to the proposed genotype-phenotype correlation. Without statistical validation and appropriate controls, the functional differences may not be reproducible or meaningful. The link between transcriptional dysregulation and the clinical phenotype is not established.
- **Resolution test** Include raw luciferase activity data, fold-changes, error bars, and p-values for each variant compared to wild-type. Justify the choice of promoter reporters and demonstrate that the effects are specific to ZSWIM6 function.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Structural modelling
- **Claim pointer** AlphaFold modelling predicts that p.Arg1040His and p.Arg1163Trp alter local surface charge without disrupting the overall fold, while p.Arg913Ter truncates ZSWIM6, potentially affecting DNA binding interactions.
- **Evidence pointer** Abstract, Methods and Results; location not provided
- **Concern** The AlphaFold predictions are presented as definitive without any validation. The abstract does not specify the confidence scores of the models, the region of the protein modelled, or whether the predictions are consistent with known structural or functional data. The claim that p.Arg913Ter affects DNA binding is speculative and not supported by experimental evidence.
- **Why it matters** Structural predictions are only as reliable as their validation. If the models are not robust, the conclusions about the impact of the variants on protein function are weakened. The potential effect on DNA binding is a specific mechanistic claim that requires experimental support.
- **Resolution test** Provide AlphaFold confidence metrics (e.g., pLDDT scores) and compare the predicted structures with any available experimental data. Perform DNA binding assays or other functional experiments to test the predicted impact of p.Arg913Ter.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Genetic evidence
- **Claim pointer** The homozygous variant c.3119G>A (p.Arg1040His) in ZSWIM6 is the cause of the phenotype in the two siblings.
- **Evidence pointer** Abstract, Introduction; location not provided
- **Concern** The abstract does not provide details on variant filtering, population frequency, segregation analysis, or in silico pathogenicity predictions. It is not stated whether the variant is absent from or rare in control populations, or whether it segregates with the phenotype in the family. The possibility of other contributing variants is not addressed.
- **Why it matters** Establishing causality for a novel variant requires robust genetic evidence. Without segregation data and population frequency information, the variant could be a benign rare polymorphism. The lack of this information undermines the central claim of the manuscript.
- **Resolution test** Provide details on variant filtering, including allele frequency in gnomAD, segregation in all available family members, and in silico predictions (e.g., CADD, PolyPhen). Consider whether any other candidate variants were identified and excluded.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract, Introduction
- **Evidence pointer** Location not provided
- **Issue** The term "putative transcription factor" is imprecise. The functional assays suggest a role in transcriptional regulation, but the abstract does not clarify whether this is a direct or indirect effect.
- **Required correction** Specify the evidence supporting ZSWIM6 as a transcription factor, or use a more neutral term such as "transcriptional regulator" based on the functional data.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Abstract, Methods
- **Evidence pointer** Location not provided
- **Issue** The abstract does not state the number of experimental replicates or the statistical methods used for the luciferase assays.
- **Required correction** Include a brief statement on replicates and statistical analysis in the Methods or Results section.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Clinical detail
- **Affected element** Abstract, Introduction
- **Evidence pointer** Location not provided
- **Issue** The clinical features are listed but not quantified, making it difficult to assess the severity of the phenotype.
- **Required correction** Provide specific measurements (e.g., height SDS, head circumference SDS) and developmental milestones in the full manuscript.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Comparison
- **Affected element** Abstract, Discussion
- **Evidence pointer** Location not provided
- **Issue** The abstract states that the siblings show "partial overlap" with prior ZSWIM6-associated phenotypes, but the specific similarities and differences are not described.
- **Required correction** Briefly outline the overlapping and distinct features to support the claim of a novel phenotype.

## Risk / unsupported claims
- The claim that the homozygous variant causes the phenotype is unsupported without segregation and population frequency data.
- The claim of allele-specific effects on transcriptional regulation is unsupported without quantitative and statistical data.
- The claim that p.Arg913Ter affects DNA binding is speculative and not experimentally validated.
- The claim of a "novel phenotype" is not fully supported without detailed clinical characterization.
- The functional relevance of HECW2 and ZIC2 as ZSWIM6 targets is not established.