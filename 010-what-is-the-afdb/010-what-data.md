---
layout: default
title: 'What data are included?'
---

# What data are included?

The AFDB contains several distinct collections of protein structure predictions. The core UniProt dataset, also referred to as the Google DeepMind (**GDM) dataset**, includes predictions for protein structures from over 1 million organisms, including model organisms and pathogens of interest from the World Health Organization (WHO).

## Collaborator datasets

In addition to this core dataset, the AFDB integrates several specialised datasets from collaborating research groups. These include:

### **AllTheBacteria**

This dataset contains over 17.7 million AlphaFold predictions for hypothetical proteins from more than 2.4 million high-quality bacterial and archaeal genomes.

These proteins represent 11,824 distinct species; therefore, some entries might be unnamed. Predictions were generated using ColabFold v1.5.5 and cover proteins up to 3,000 amino acids long, with larger proteins fragmented into overlapping segments. Because these proteins were predicted directly from genome assemblies, most entries do not have a corresponding UniProt accession.

For a comprehensive description of the dataset, please refer to the pre-print: [AllTheBacteria – all bacterial genomes assembled, available and searchable.](https://www.biorxiv.org/content/10.1101/2024.03.08.584059v7)

### **Kinetoplastid Dataset**

This collection provides 16,887 predicted models specifically for kinetoplastid organisms, such as Trypanosoma and Leishmania.

Predictions were generated using ColabFold v1.0-alpha and cover proteins up to 2,000 amino acids long. While most predictions have a corresponding UniProt accession, some may be missing one if the sequence is not present in or differs from the UniProt database.

For a comprehensive description of the dataset, refer to the paper: [A resource for improved predictions of Trypanosoma and Leishmania protein three-dimensional structure. PLoS One (2021).](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0259871)

### **Big Fantastic Virus Database (BFVD)**

This dataset contains protein structure predictions for 351,242 viral sequences, addressing a gap in the main AlphaFold Database, which previously did not cover viral proteins. The data was generated using ColabFold v1.5.2 from a UniRef30 snapshot, so not all entries have a corresponding UniProt accession.

For more details, refer to the paper: [BFVD – a large repository of predicted viral protein structures. Nucleic Acids Research (2025).](https://academic.oup.com/nar/article/53/D1/D340/7906834)

### **Viro3D**

The Viro3D dataset contains over 85,000 protein structure predictions from 4,407 human and animal viruses. This collection complements BFVD by focusing specifically on viral proteomes of biomedical relevance. Predictions were generated using LocalColabFold v1.5.2, producing five models per target using three recycles and no structural templates. Multiple Sequence Alignments (MSAs) were assembled using MMseqs2, based on curated sequence databases available at the time of prediction.

For more details, refer to the paper: [Viro3D: a comprehensive database of virus protein structure predictions. Molecular Systems Biology (2025).](https://link.springer.com/article/10.1038/s44320-025-00147-9)

### NVIDIA dataset

The NVIDIA dataset provides predicted homodimer structures for proteins derived from UniProt *Swiss-Prot*, the World Health Organization (WHO) global health proteomes, and model reference proteomes from the UniProt 2025\_04 release.

Predictions were generated using a customised version of ColabFold (v1.5.5) with official AlphaFold2 and AlphaFold-Multimer weights and parameters. For each target, a single model (model1) was produced, with recycling limited to a maximum of four iterations, and the final prediction was taken as the reported structure.

Multiple sequence alignments (MSAs) were generated using MMseqs2 (GPU Release 18) with pairing and filtering enabled, using the parameters `--use-env 0 --pairing_strategy 1 --pair-mode paired --filter 2 --db-load-mode 2`. Searches were performed against the ColabFold GPU-optimised database *uniref30\_2302*.

Only models meeting quality thresholds (ipSAE ≥ 0.6, pLDDT ≥ 70, and ≤10 backbone clashes) are displayed on entry pages, resulting in 1,754,199 homodimer structures. Lower-quality predictions, along with a complete list of accessions and associated scores, are available via the FTP area. MSAs for all generated models can also be downloaded from the FTP.

For more details, refer to the preprint: [AlphaFold Database expands to proteome-scale quaternary structures.](http://chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/https://research.nvidia.com/labs/dbr/assets/data/manuscripts/afdb.pdf)

### Additional considerations

Some collaborator datasets differ from the core UniProt-based predictions in important ways:

* **UniProt accessions may be absent**, particularly for genome-derived or UniRef-based sequences.
* **Multiple Sequence Alignments (MSAs)** are available for several datasets and can be downloaded in bulk from the FTP area.
* Many datasets were generated using **ColabFold-based pipelines**, which reproduce AlphaFold2 or AlphaFold-Multimer predictions using optimised alignment and database workflows.

Together, these collections significantly expand the structural coverage of AFDB beyond canonical reference proteomes, while introducing variation in provenance, sequence annotation, and metadata that users should consider when interpreting predictions.