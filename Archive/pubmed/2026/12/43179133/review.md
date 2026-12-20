## Review setup
- **Input scope** Full manuscript text including abstract, introduction, methods, results, discussion, and supplementary figure/table references
- **Assessment boundary** Scientific claims, structural biology evidence, biochemical and cellular data interpretation, evolutionary analysis, and consistency with existing literature
- **Shared manuscript claim summary** The authors report three full-length human MUTYH crystal structures in complex with DNA containing transition state analogs (1N, 1NBn) or a product analog (THF), all retaining both the [4Fe-4S] cluster and Zn cofactor. They describe a Zn coordination environment that varies across catalytic states, with Cys332 ligand exchange observed in transition state complexes. A network involving His85, Arg247, and Arg307 is proposed to link the Zn site to the [4Fe-4S] cluster and active site. Disruption of this network impairs metal loading, active enzyme fraction, DNA binding, and cellular repair. AlphaFold3-Multimer modeling predicts an APE1 interface at the Zn linchpin.
- **Visible evidence base** Three crystal structures (PDB 11JI, 11JH, 11IP), ICP-MS metal analysis, EMSA and fluorescence polarization binding assays, glycosylase kinetics, cellular repair assays, circular dichroism, differential scanning fluorimetry, phylogenetic analysis, AlphaFold3-Multimer predictions
- **Missing materials affecting confidence** Electron density maps and validation metrics beyond summary statistics; individual data points for binding and kinetics; raw ICP-MS values with replicates; statistical analysis details; AlphaFold3 prediction confidence metrics (ipTM/pLDDT); supplementary figures referenced but not fully described; single-mutant versus double-mutant controls for Arg247/Arg307

## Reviewer

- **Overall assessment** This manuscript presents a substantial structural and functional characterization of human MUTYH, addressing a significant gap in the field by providing full-length structures that retain both metal cofactors. The observation of state-dependent Zn coordination is novel and potentially important. However, several claims extend beyond what the current evidence directly supports, particularly regarding the functional significance of Cys332 ligand exchange, the proposed allosteric network, and the APE1 interaction model. The cellular repair data are compelling but the mechanistic interpretation requires additional experimental support.
- **Who would be interested in the results, and why** Researchers studying base excision repair, DNA glycosylases, iron-sulfur cluster proteins, zinc metalloproteins, cancer genetics, and protein-DNA interactions. The structural data will be of particular interest to structural biologists studying multi-domain DNA repair enzymes and to cancer geneticists interpreting MUTYH variants of uncertain significance.
- **Major strengths** The manuscript provides the first full-length human MUTYH structures with both metal cofactors retained, resolving a previously uncharacterized Zn-binding motif. The use of multiple catalytic state mimics (early TS, late TS, product) is methodologically rigorous. The combination of structural, biochemical, biophysical, and cellular approaches provides complementary evidence. The phylogenetic analysis adds evolutionary context. The identification of a potential APE1 interaction surface generates testable hypotheses.
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Structural interpretation
  - **Claim pointer** The authors claim that the Zn coordination environment changes across catalytic states, with Cys332 ligand exchange distinguishing transition state and product complexes, and that this "ligand switching" is functionally relevant.
  - **Evidence pointer** Results section "Structural overview of MUTYH Zn holoproteins"; Figure 2; Supplementary Table S2
  - **Concern** The observation of Cys332 coordination in only one chain of the early TSAC, in neither chain of the late TSAC, and in both chains of the PAC is interpreted as evidence of state-dependent Zn coordination. However, the authors also note that the Cys332-X6-Cys339 loop retains elevated B-factors across all structures, indicating persistent local disorder. The possibility that the observed heterogeneity reflects crystal packing artifacts, radiation damage, or differential occupancy unrelated to catalytic state cannot be excluded. The authors describe this as a "correlation" rather than a demonstrated mechanism, which is appropriate, but the subsequent functional interpretation in the Discussion extends beyond this cautious framing.
  - **Why it matters** The central novel claim of the manuscript rests on the biological significance of this coordination heterogeneity. If the observed differences arise from non-biological factors, the proposed model of state-dependent Zn coordination and its functional implications would be substantially weakened.
  - **Resolution test** Provide evidence that the coordination differences correlate with catalytic state rather than crystal artifacts. This could include: multiple independent crystals per condition showing consistent coordination patterns; anomalous difference maps confirming Zn occupancy at each site; mutagenesis of Cys332 showing functional consequences specifically at the product stage; or solution-state studies (e.g., XAS, NMR) demonstrating state-dependent coordination.
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** No
  - **Axis** Functional significance
  - **Claim pointer** The authors claim that the Arg247/Arg307 bridge is essential for coordinating Zn site function with the active site and [4Fe-4S] cluster, and that disruption of this network impairs DNA repair.
  - **Evidence pointer** Results section "Zn linchpin or Arg247/Arg307 perturbation impairs MUTYH activity and cellular repair"; Figure 5; Figure 6; Table 2
  - **Concern** The R247G/R307G double mutant shows the most severe phenotype, but the individual contributions of each arginine are not assessed. The authors argue that the double mutant "maximally increase[s] local flexibility and disrupt[s] both backbone- and side-chain-mediated connectivity," but this design choice prevents attribution of the phenotype to specific interactions. Furthermore, the claim that the catalytic defect of R247G/R307G is due to loss of the Arg247 connection to H12 and the active-site network, rather than to global structural destabilization, is not directly tested. The manuscript would benefit from single mutants and from structural or biophysical characterization of the variant proteins to rule out misfolding or aggregation.
  - **Why it matters** The proposed allosteric network model depends on specific interactions between Arg247, Arg307, and their targets. Without single-mutant analysis, the model remains underdetermined, and alternative explanations (e.g., global destabilization) cannot be excluded.
  - **Resolution test** Generate and characterize R247G and R307G single mutants. If the double-mutant phenotype is additive, this supports independent contributions. Additionally, assess protein stability (e.g., by CD or DSF) and oligomeric state (e.g., by SEC-MALS) of all variants to rule out global misfolding.
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** No
  - **Axis** Computational modeling
  - **Claim pointer** The authors claim that AlphaFold3-Multimer modeling predicts that APE1 interfaces at the Zn linchpin, suggesting a role in coordinating AP site handoff.
  - **Evidence pointer** Results section "Zinc coordination may organize a protein–protein interaction surface on the IDC"; Figure 8; Supplementary Figure S10, S11
  - **Concern** The AlphaFold3-Multimer prediction is presented as supporting evidence for the APE1 interaction model, but the manuscript does not provide confidence metrics (e.g., ipTM, pLDDT) for the predicted complex. The authors acknowledge that AlphaFold does not model the [4Fe-4S] cluster, which is a significant limitation given the proposed role of the cluster in DNA binding. The filtering criteria for selecting the "best" model among the five generated are described qualitatively. Without quantitative confidence measures and without experimental validation of the MUTYH-APE1 interaction, this section remains speculative.
  - **Why it matters** The claim that the Zn linchpin coordinates AP site handoff to APE1 is a key part of the proposed model explaining why Zn disruption disproportionately affects cellular repair. If the computational prediction is unreliable, this aspect of the model lacks support.
  - **Resolution test** Provide ipTM and pLDDT scores for the predicted complex. Ideally, validate the MUTYH-APE1 interaction experimentally (e.g., by pull-down, ITC, or BLI) and test whether Zn coordination or Cys332 status affects this interaction. If experimental validation is not feasible, the computational prediction should be presented with appropriate caveats and not used as primary evidence.
  - **Concern ID** R1-M4
  - **Severity** Major
  - **Blocking** No
  - **Axis** Metal analysis interpretation
  - **Claim pointer** The authors claim that ICP-MS analysis revealed reduced Fe/protein ratio in MUTYH(Zn−) compared with MUTYH(Zn+), corresponding to an approximately 18% decrease in cluster loading, and interpret this as evidence that Zn loss destabilizes the [4Fe-4S] cluster.
  - **Evidence pointer** Results section "Zn linchpin or Arg247/Arg307 perturbation impairs MUTYH activity and cellular repair"; Table 2
  - **Concern** The ICP-MS data are presented as mean values without reported standard deviations, number of replicates, or statistical tests. The claim of an 18% decrease in Fe loading is based on a comparison of 3.3 versus 4.0 Fe per monomer, but the precision of these measurements is not established. Additionally, the manuscript does not specify whether the Fe measurements reflect holo-cluster content or total iron (including non-specifically bound or degraded cluster iron). The interpretation that Zn loss leads to cluster destabilization is plausible but requires more rigorous quantification.
  - **Why it matters** The proposed structural coupling between the Zn site and the [4Fe-4S] cluster is a central finding. If the Fe loading differences are not statistically robust, this aspect of the model is weakened.
  - **Resolution test** Report ICP-MS data with standard deviations and replicate numbers. Perform statistical comparison between conditions. Consider additional characterization of cluster integrity (e.g., UV-visible spectroscopy, EPR) to distinguish holo-cluster from degraded or apo forms.
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Statistical reporting
  - **Affected element** Kinetic and binding parameters
  - **Evidence pointer** Table 2; Results section "Zn linchpin or Arg247/Arg306 perturbation impairs MUTYH activity and cellular repair"
  - **Issue** Kinetic parameters (k2, k3) and binding affinities (Kd, K1/2) are reported as mean values without error estimates or replicate numbers. This limits assessment of the significance of differences between variants.
  - **Required correction** Provide standard deviations or confidence intervals for all reported parameters, along with the number of independent replicates. Indicate which differences are statistically significant and which statistical tests were used.
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Structural validation
  - **Affected element** Crystallographic data
  - **Evidence pointer** Supplementary Table S1
  - **Issue** The manuscript reports resolution and R-factors but does not discuss Ramachandran statistics, clash scores, or other validation metrics. Given the claim of a heterogeneous Zn coordination environment, validation of the metal site geometry is important.
  - **Required correction** Include standard validation metrics (Ramachandran outliers, rotamer outliers, clash score) and discuss the geometry and occupancy refinement of the Zn sites in each structure.
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Evolutionary analysis
  - **Affected element** Phylogenetic interpretation
  - **Evidence pointer** Results section "Arg247 and Arg307 are co-conserved with the Zn linchpin motif across eukaryotes"; Figure 7
  - **Issue** The phylogenetic analysis is descriptive and does not include statistical tests for correlated evolution. The authors acknowledge this limitation, but the claim of "co-conservation" would be strengthened by formal analysis.
  - **Required correction** Either perform a formal test of correlated evolution (e.g., phylogenetic independent contrasts) or soften the language to "apparent co-conservation" and note the absence of statistical testing in the main text.
  - **Concern ID** R1-m4
  - **Severity** Minor
  - **Axis** Experimental design
  - **Affected element** Cellular repair assays
  - **Evidence pointer** Results section "Zn linchpin or Arg247/Arg307 perturbation impairs MUTYH activity and cellular repair"; Figure 6
  - **Issue** The cellular repair assays use a GFP-based reporter. The manuscript does not specify whether the ΔHCCC and R247G/R307G variants are expressed at levels comparable to WT in cells. Differences in protein stability or expression could confound interpretation of the cellular repair data.
  - **Required correction** Include Western blot quantification of variant protein levels in the stable cell lines, or state that expression levels were verified and found comparable.
  - **Concern ID** R1-m5
  - **Severity** Minor
  - **Axis** Data availability
  - **Affected element** Supplementary materials
  - **Evidence pointer** Supplementary Figures S1-S11; Supplementary Tables S1-S3
  - **Issue** The manuscript references numerous supplementary figures and tables but does not provide their content in the submitted text. This limits the ability to fully evaluate the evidence.
  - **Required correction** Ensure all supplementary materials are included with the submission and are properly referenced in the main text.

## Risk / unsupported claims
- The claim that Zn coordination state changes as a function of catalytic progression is supported by structural observation but not causally demonstrated; the authors appropriately frame this as a correlation, but the Discussion extends this to functional significance without direct evidence.
- The claim that the Arg247/Arg307 bridge mediates allosteric communication between the Zn site and the active site is inferred from the double-mutant phenotype but not directly demonstrated; single-mutant analysis and structural characterization of variants are needed.
- The claim that the Zn linchpin coordinates AP site handoff to APE1 is based on AlphaFold3-Multimer prediction without experimental validation; this should be presented as a hypothesis, not a finding.
- The claim that Zn loss in cells is "substantially more detrimental" than in vitro effects suggest is based on comparison across different assays (cellular repair vs. purified enzyme kinetics) and may reflect differences in protein stability, folding, or other cellular factors rather than a specific role in handoff.
- The evolutionary claim of co-conservation between the Zn motif and Arg247/Arg307 is descriptive and lacks statistical support.
- The ICP-MS data are presented without error estimates, limiting confidence in the reported metal stoichiometries and the claim of reduced Fe loading in Zn-deficient protein.

## Assessment against Nature-style criteria
- **Originality** The manuscript reports the first full-length human MUTYH structures retaining both metal cofactors, which is a significant advance. The observation of variable Zn coordination across catalytic states is novel. However, the broader concept of metal-mediated allosteric communication in DNA repair enzymes has been previously described, and the APE1 interaction model, while interesting, is speculative.
- **Scientific importance** The work addresses a clinically relevant enzyme with many cancer-associated variants of uncertain significance. Understanding the structural and functional roles of the Zn motif could inform variant interpretation. The potential link between Zn coordination and downstream BER steps is important if substantiated.
- **Interdisciplinary readership** The manuscript will appeal to structural biologists, DNA repair researchers, cancer geneticists, and metalloprotein chemists. The cellular assays and phylogenetic analysis broaden the potential audience. However, the specialized nature of the structural analysis may limit accessibility to non-specialists.
- **Technical soundness** The crystallographic work appears technically sound based on the reported statistics, though validation metrics are not fully reported. The biochemical and biophysical assays are appropriate. The main technical concerns are the lack of statistical reporting for quantitative measurements and the reliance on a computational model for the APE1 interaction claim.
- **Readability for nonspecialists** The manuscript is generally well-written and the figures are described clearly. However, the structural descriptions assume familiarity with protein crystallography and metallocenter chemistry. The abstract effectively communicates the key findings. The Discussion is accessible but could benefit from a clearer separation of established findings from speculative interpretations.

## Recommendation posture
Supportive if technical concerns are resolved. The structural data represent a valuable contribution, and the functional experiments are thoughtfully designed. However, the manuscript currently overreaches in several interpretations, particularly regarding the functional significance of Cys332 ligand exchange and the APE1 interaction model. The authors should either provide additional experimental support for these claims or temper the language to clearly distinguish established findings from hypotheses. The lack of statistical reporting for quantitative data must be addressed. With these revisions, the manuscript would make a solid contribution to the field.