## FunDLM: A Foundation DNA Language Model for Fungi


## Abstract

Background: Fungi are important pathogens and biotechnology resources, but lack a broadly applicable fungal DNA language model. Models trained on diverse fungal genomes can support functional interpretation of genomic variants and a broad range of genomic tasks. Results: We introduce FunDLM, a family of four DNA language models pre-trained on 426 fungal reference assemblies spanning 217 genera and 14.3 Gb of sequence. Without task-specific training, FunDLM-Medium-1024bp distinguished phenotype-associated missense variants of Saccharomyces cerevisiae from synonymous controls with an area under the receiver operating characteristic curve (AUROC) of 0.875. It performed comparably to Evo 2, a generalist model with about 15 times more parameters, and better than Nucleotide Transformer v3. The model also recognized mutations that disrupt start codons or introduce premature stop codons in S. cerevisiae and the blast fungus Pyricularia oryzae. Its scores for missense variants, computed from DNA alone, correlated with those of protein language models in S. cerevisiae and two Fusarium species (Pearson correlation 0.57-0.75). After fine-tuning, FunDLM-Small-1024bp identified supernumerary chromosome sequences in four Pyricularia isolates not used for training (average precision 0.884), and FunDLM-Medium-1024bp recognized centromeres on a chromosome withheld from training (AUROC 0.908). Fine-tuned models also predicted three histone modifications in an isolate and on chromosomes not used for training (AUROC 0.910-0.996). Conclusions: FunDLM provides reusable sequence representations for assessing functional impacts of fungal variants as well as annotation of genomic and epigenomic features. The released models, data, code, and benchmarks support applications across fungal species.


## Competing Interest Statement

The authors have declared no competing interest.


## Funder Information Declared

Supplementary Material

Thank you for your interest in spreading the word about bioRxiv.

NOTE: Your email address is requested solely to identify you as the sender of this article.


## Citation Manager Formats


## Subject Area