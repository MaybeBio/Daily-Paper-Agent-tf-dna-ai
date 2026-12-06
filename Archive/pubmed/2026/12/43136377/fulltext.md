# Dissecting Glial Drivers Of Alzheimer’S Disease Through Single‐cell Multi‐omics And Deep Learning


## Background
  Alzheimer's disease (AD) pathology is complex and multifaceted, involving not just neuronal loss but significant contributions from non‐neuronal cells. Glial cells, particularly oligodendrocytes (Oli) and oligodendrocyte precursor cells (OPC), have recently emerged as key players in neurodegeneration, yet the precise molecular mechanisms driving their dysfunction remain elusive. While single‐cell transcriptomics has provided a census of cell states, integrating these changes with cellular abundance and gene regulatory networks (GRNs) to identify causal drivers is a major challenge. We developed a comprehensive computational framework to map the cellular and molecular landscape in AD, identifying cellular burden to mechanistic drivers.


## Methods
  Using snRNA‐seq and ATAC‐seq data from a large‐scale ROSMAP cohort encompassing diverse stages of AD pathology across multiple brain regions, our analytical pipeline consisted of: (1) differential abundance analysis with Milo to identify neighborhoods of cells showing significant depletion or enrichment in AD without relying on rigid clustering. (2) differential expression: pseudo‐bulk analysis to characterize transcriptional signatures associated with perturbed cellular states. (3) deep learning inference: with scDoRI, a novel deep learning‐based model designed to infer cell‐type‐specific GRNs and prioritize transcription factors acting as upstream drivers of the observed states.


## Results
  Milo analysis revealed that oligodendrocytes and OPCs exhibit the highest cellular burden among all cell types, with specific cell subtypes acting as indicators of disease progression. These populations displayed distinct transcriptional profiles, characterized by the dysregulation of key homeostatic and metabolic genes. By integrating these abundance and expression shifts with our scDoRI model, we successfully identified new regulatory networks governing these states. We identified specific transcription factors that are predicted to drive the transition from healthy to disease‐associated oligodendroglial states in AD


## Conclusion
  Our study pinpoints specific oligodendrocyte and OPC subtypes as vulnerable nodes in AD. By leveraging deep learning to bridge the gap between descriptive transcriptomics and regulatory biology, we provide new mechanistic insights and potential therapeutic targets aimed at restoring glial homeostasis in AD.