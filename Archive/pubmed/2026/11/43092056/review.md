## Review setup
- **Input scope** Full manuscript text (abstract, introduction, case studies, genomic/cellular context sections, conclusions, and future perspectives)
- **Assessment boundary** Scientific content, logical coherence, evidence quality, and alignment with stated aims; not copyediting or formatting
- **Shared manuscript claim summary** The manuscript argues that cis-regulatory evolution in plants arises through cis-trans interactions, regulatory grammar, and genomic context, and that understanding these mechanisms can inform predictive regulatory engineering for crop improvement. It presents case studies (ATL78, PRE1, BOP1/BOP2, IRT1, MdMYB44, DUO1, MsKCS2, C4 photosynthesis, HI1) and proposes a three-stage framework (SETUP, TACTICS, VALIDATION) integrating evolutionary discovery with functional validation and AI-assisted design.
- **Visible evidence base** Full text including abstract, introduction, sections 1-4, figure references (Figures 1-8), and table reference (Table 1); no figures, tables, or supplementary materials were provided
- **Missing materials affecting confidence** Figures 1-8 and Table 1 are referenced but not provided; no reference list was included; no experimental methods or primary data were available for verification

## Reviewer
- **Overall assessment** This is a broad, well-structured review that synthesizes diverse examples of cis-regulatory evolution in plants and connects them to crop improvement. The conceptual framework emphasizing cis-trans interactions and regulatory grammar is timely and relevant. However, the manuscript suffers from several significant weaknesses: (1) the case studies are presented with varying levels of mechanistic detail, and some claims appear to extend beyond the cited evidence; (2) the proposed SETUP-TACTICS-VALIDATION framework is described only at a high level without concrete examples of how it would be operationalized; (3) the discussion of AI applications is speculative and lacks specific, testable predictions; and (4) the final paragraph introduces human genetic studies that are not well integrated with the plant-focused narrative. The manuscript would benefit from a more critical evaluation of the limitations of current evidence and a clearer articulation of what is genuinely novel versus what synthesizes existing knowledge.
- **Who would be interested in the results, and why** Plant molecular biologists, evolutionary geneticists, and crop scientists interested in regulatory variation and its application to breeding. The review provides a useful synthesis of diverse case studies and connects evolutionary principles to practical crop improvement strategies, which would appeal to researchers working at the interface of evolutionary genomics and applied plant science. The discussion of pangenomics, single-cell approaches, and AI-based prediction would also interest computational biologists working on plant regulatory genomics.
- **Major strengths** (1) Comprehensive synthesis of diverse case studies spanning gene duplication, polyploidization, environmental adaptation, and domestication; (2) clear articulation of cis-trans interactions as a unifying conceptual framework; (3) effective use of specific examples (e.g., ATL78, PRE1, HI1) to illustrate mechanistic principles; (4) forward-looking perspective connecting evolutionary insights to synthetic biology and AI-assisted design; (5) well-organized structure that progresses logically from mechanisms to applications.
- **Major Concerns** 
- **Minor Comments** 
- **Technical failings that need to be addressed before the case is established** The manuscript's central thesis that cis-regulatory evolution can be harnessed for predictive crop improvement is plausible but not fully established from the evidence presented. Several case studies rely on correlative or indirect evidence, and the proposed framework lacks concrete validation examples. The review would be strengthened by a more rigorous assessment of which claims are well-supported by functional validation versus which remain hypothetical.
- **Assessment against Nature-style criteria** 
- **Recommendation posture** Supportive if major revisions address the concerns outlined below, particularly regarding evidence quality, framework operationalization, and integration of AI discussion.

### Major Concerns

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence quality
- **Claim pointer** The manuscript states that "ATL78 expression was enhanced by acquisition of a TATA-box-containing sequence in its core promoter, and ATL78-dependent regulatory changes were associated with drought adaptation in A. thaliana" (Section 2.1.1).
- **Evidence pointer** Section 2.1.1, Figure 4A (not provided)
- **Concern** The causal link between the TATA-box acquisition and drought adaptation is presented as established, but the text does not specify whether this was demonstrated through functional experiments (e.g., promoter-reporter assays, complementation, or genome editing) or inferred from correlative evolutionary analysis. The phrase "evolutionary reconstruction suggested" indicates inference, yet the subsequent claim of "ATL78-dependent regulatory changes were associated with drought adaptation" implies a causal relationship. This distinction is critical for the manuscript's central argument that regulatory changes contribute to adaptive phenotypes.
- **Why it matters** The manuscript's thesis depends on demonstrating causal relationships between cis-regulatory variation and adaptive phenotypes. If the ATL78 example relies primarily on correlative evidence, it weakens the overall argument and sets a precedent for other case studies that may have similar limitations.
- **Resolution test** Clarify the experimental evidence supporting the ATL78-drought link. If functional validation exists, specify the assays used. If not, explicitly state the inferential nature of the claim and discuss alternative explanations.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Framework operationalization
- **Claim pointer** The manuscript proposes a "three-stage framework: SETUP, TACTICS, and VALIDATION" (Section 4) that "connects the identification of naturally occurring regulatory diversity with mechanistic investigation and the rational design of regulatory systems."
- **Evidence pointer** Section 4, Figure 8 (not provided)
- **Concern** The framework is described only in abstract terms. The text does not provide a concrete example of how SETUP, TACTICS, and VALIDATION would be applied to a specific trait or crop. For instance, how would one move from identifying a candidate regulatory variant in a pangenome (SETUP) to designing a synthetic promoter (TACTICS) and validating it in the field (VALIDATION)? Without a worked example or at least a more detailed description of the methods, tools, and decision points at each stage, the framework reads as aspirational rather than actionable.
- **Why it matters** The framework is presented as a major contribution of the review. If it cannot be operationalized or if its steps are not clearly defined, its value to the community is limited, and the manuscript's practical contribution is diminished.
- **Resolution test** Provide a detailed example of how the framework would be applied to a specific trait (e.g., drought tolerance in maize or fiber quality in cotton), including the types of data, computational tools, and experimental validations required at each stage.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Integration of AI discussion
- **Claim pointer** The manuscript states that "AI can provide a complementary framework for learning regulatory relationships from the expanding datasets generated by pangenomics and functional genomics" and mentions "plant DNA language and deep-learning models" including "AgroNT, PlantCaduceus and PlantGFM" (Section 4.5).
- **Evidence pointer** Section 4.5
- **Concern** The AI discussion is largely speculative and does not critically evaluate the current capabilities and limitations of these models for plant regulatory genomics. For example, the text does not address whether existing models have been validated for predicting cis-regulatory effects in plants, what training data they require, or how their predictions would be tested experimentally. The mention of specific models (AgroNT, PlantCaduceus, PlantGFM) without describing their performance or applicability is superficial.
- **Why it matters** The manuscript positions AI as a key enabler of predictive regulatory design. If the discussion remains at this level of generality, it does not provide readers with a realistic assessment of what AI can currently contribute and what challenges remain, potentially overstating the readiness of these approaches.
- **Resolution test** Provide a more critical and specific discussion of AI applications, including examples of successful predictions validated experimentally, known limitations (e.g., training data biases, transferability across species), and concrete challenges that must be overcome for routine use in crop improvement.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Integration of human genetics discussion
- **Claim pointer** The final paragraph states that "Recent human genetic and single-cell multiomic studies highlight how regulatory variation influences chromatin accessibility and gene expression in a cell-type- and cell-state-dependent manner" and cites "Cuomo et al., 2026; Tanudisastro et al., 2026; Xue et al., 2026" (Section 4.5).
- **Evidence pointer** Section 4.5, final paragraph
- **Concern** This paragraph appears as an afterthought and is not well integrated with the plant-focused narrative. The relevance of human genetic studies to plant cis-regulatory evolution is not explicitly articulated. If the intent is to draw parallels or identify transferable methods, this should be stated clearly. If the intent is to suggest that similar approaches could be applied to plants, the specific opportunities and challenges should be discussed.
- **Why it matters** The inclusion of this material without clear integration creates a disjointed conclusion and may confuse readers about the manuscript's scope and focus. It also raises questions about whether the authors have fully considered the differences between human and plant regulatory genomics (e.g., population structure, experimental tractability, genome complexity).
- **Resolution test** Either remove this paragraph or integrate it more fully by explaining what plant researchers can learn from human studies and what unique challenges plants present.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** Evidence quality
- **Claim pointer** The manuscript states that "the transition from C3 to C4 photosynthesis provides a striking example of evolutionary innovation through regulatory rewiring" and that "DOF transcription-factor motifs [are] enriched in accessible chromatin of bundle-sheath cells in both species" (Section 2.3.3).
- **Evidence pointer** Section 2.3.3, Figure 6C (not provided)
- **Concern** The C4 photosynthesis example is presented as evidence for regulatory rewiring, but the text does not specify the strength of the evidence. For instance, were the DOF motif enrichments statistically significant? Were the functional assays (transactivation, transgenic rice) performed with appropriate controls? The text mentions "transactivation assays and mutation of DOF motifs in transgenic rice" but does not describe the results in sufficient detail to assess their robustness.
- **Why it matters** The C4 example is used to illustrate a general principle about regulatory evolution. If the underlying evidence is not clearly described, readers cannot evaluate whether the example supports the claim or whether alternative interpretations are possible.
- **Resolution test** Provide more detail on the experimental evidence, including statistical significance, effect sizes, and controls. If the evidence is primarily from a single study, acknowledge this and discuss its limitations.

### Minor Comments

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Section 1.1, definition of cis-regulatory elements
- **Evidence pointer** Section 1.1
- **Issue** The manuscript states that "Cis-regulatory elements (CREs) are non-coding DNA sequences that regulate gene transcription by modulating the activity of the transcriptional machinery by providing binding sites for broad regulatory proteins and for sequence-specific transcription factors (TFs)." This definition is somewhat circular and could be clearer.
- **Required correction** Rephrase to distinguish between the sequence features (CREs) and their function (binding sites for TFs and other regulatory proteins), and clarify the relationship between CREs and the broader regulatory landscape.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Terminology
- **Affected element** Section 1.1, distinction between TATA-box and CREs
- **Evidence pointer** Section 1.1
- **Issue** The manuscript states that "we treat TATA-box sequences and CREs as distinct categories in this review based on their primary regulatory roles." This distinction is somewhat arbitrary, as TATA-boxes are a type of core promoter element and are often considered a subtype of CRE.
- **Required correction** Clarify the rationale for this distinction and acknowledge that it is a pragmatic choice for the review's organization rather than a fundamental biological distinction.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Section 2.1.1, ATL78 example
- **Evidence pointer** Section 2.1.1
- **Issue** The text mentions "the analysis of 284 plant species revealed that duplicated genes are frequently accompanied by their cis-regulatory regions" but does not provide a citation or describe the methods of this analysis.
- **Required correction** Add a citation and briefly describe the scope and methods of this analysis to allow readers to assess its relevance.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Section 2.1.2, PRE1 example
- **Evidence pointer** Section 2.1.2
- **Issue** The text states that "Five of the six allotetraploid species examined carry an 11 bp deletion that removes the canonical TATA-box from the PRE1D promoter." It is unclear which species were examined and whether the deletion was the only difference between the A and D homoeologs.
- **Required correction** Specify the species examined and clarify whether other sequence differences were present that could contribute to the expression bias.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Consistency
- **Affected element** Section 3.1, HI1 example
- **Evidence pointer** Section 3.1
- **Issue** The text states that "maize HI increased by approximately 81% during domestication" but does not provide a confidence interval or specify the comparison (e.g., teosinte vs. modern maize).
- **Required correction** Provide the source of this estimate and clarify the comparison being made.

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Section 4.5, AI discussion
- **Evidence pointer** Section 4.5
- **Issue** The manuscript mentions "plant DNA language and deep-learning models" but does not provide a table or summary comparing their features, training data, or performance.
- **Required correction** Consider adding a table or box summarizing key models, their architectures, training data, and reported performance on relevant tasks.

- **Concern ID** R1-m7
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Section 4, SETUP-TACTICS-VALIDATION framework
- **Evidence pointer** Section 4, Figure 8 (not provided)
- **Issue** The framework is described in a single paragraph without clear definitions of what each stage entails or how they connect.
- **Required correction** Expand the description of each stage, including specific inputs, outputs, and methods, and consider adding a table summarizing the framework.

- **Concern ID** R1-m8
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Section 2.2.2, fruit acidity example
- **Evidence pointer** Section 2.2.2
- **Issue** The text mentions "recent studies have identified additional promoter variants affecting apple malate accumulation" but does not provide citations or describe these variants.
- **Required correction** Add citations and briefly describe the variants and their effects.

## Risk / unsupported claims
- The claim that "ATL78-dependent regulatory changes were associated with drought adaptation" (Section 2.1.1) is presented as established but may rely on correlative evidence; the text does not specify the experimental basis.
- The statement that "the transition from C3 to C4 photosynthesis provides a striking example of evolutionary innovation through regulatory rewiring" (Section 2.3.3) is supported by evidence that is not described in sufficient detail to assess its robustness.
- The claim that "the HI1-CONZ1-GCN5-BRR1 regulatory module provides a mechanistic example of how selection on a noncoding regulatory variant can reconfigure long-range chromatin interactions" (Section 3.1) is presented as established, but the text does not describe the experimental evidence in detail.
- The proposal that "AI can provide a complementary framework for learning regulatory relationships" (Section 4.5) is speculative and not supported by specific examples of validated predictions in plants.
- The relevance of human genetic studies (Section 4.5, final paragraph) to plant cis-regulatory evolution is not articulated, making the claims about their implications unsupported.
- The manuscript states that "duplicated genes are frequently accompanied by their cis-regulatory regions" based on "the analysis of 284 plant species" (Section 2.1.1), but no citation or methodological detail is provided, making this claim unverifiable from the supplied material.