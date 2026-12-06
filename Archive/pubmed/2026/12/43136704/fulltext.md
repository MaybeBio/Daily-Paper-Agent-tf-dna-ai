# Identification Of Transcriptional Regulators Of Specific Microglial States In Alzheimer’S Disease Using Single‐nucleus Multi‐omic Data


## Background
  Microglia undergo pronounced state transitions in Alzheimer’s disease (AD), shifting from homeostatic programs toward disease‐associated phenotypes that contribute to neuroinflammation, lipid dysregulation, and neuronal injury. Pivotal work by Sun et al. (Cell 2023) defined transcriptionally and epigenetically distinct human microglial states associated with AD pathology. However, how transcription factors coordinate these state transitions across regulatory layers remains incompletely understood. Integrative multi‐omic analyses are therefore needed to systematically link regulatory programs to disease‐relevant microglial dysfunction in AD.


## Methods
  We analyzed two independent human postmortem brain datasets, GSE174367 (referred to as old) and GSE214979 (referred to as new), the latter containing paired snRNA‐seq and snATAC‐seq profiles. Microglial states were annotated by label transfer from the Sun et al. atlas using Seurat’s FindTransferAnchors. Pseudobulk differential expression was performed within donors to reduce single‐cell noise, followed by regulon‐based transcription factor activity inference using msVIPER and DoRothEA. Chromatin accessibility analyses were conducted on snATAC‐seq data and cross‐validated with transcriptional signatures from snRNA‐seq.


## Results
  The MG0–12 labels were transferred from the reference snRNA atlas onto our two snRNA datasets with a stacked barplot showing microglial state composition by donor (Figure 1). TF activity heatmaps showed pronounced context dependence, with rows representing enriched TFs in at least one contrast and columns representing eight microglial state and disease contrasts; activation patterns varied by state, AD status, and dataset (Figure 2). Using cross‐contrast and cross‐dataset reproducibility, TFs were consolidated into three panels capturing consistent state‐associated, dataset‐reproducible, and convergent RNA‐chromatin regulatory programs (Figure 3). We found both TFs proven to be involved in AD by previous work such as NFAT, FOXP1, and MEF2 as well as TFs that may be novel in the AD context, including E2F6, ZNF217, BATF, KLF3, and ZBTB7A.


## Conclusion
  This study defines reproducible, multi‐omic transcriptional regulatory programs underlying microglial state transitions in Alzheimer’s disease. By integrating TF activity inference with chromatin accessibility, we identify context‐specific regulators that are consistent across disease, state, and regulatory layers. These TF panels may be useful for extensions to proteomic and blood‐based measurements and for developing blood‐based, AD diagnosis machine learning models, paving the way for clinically actionable applications.


## Main Text