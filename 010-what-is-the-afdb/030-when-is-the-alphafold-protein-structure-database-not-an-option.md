---
layout: default
title: 'When is the AlphaFold Protein Structure Database not an option?'
---

# When is the AlphaFold Protein Structure Database not an option?

Despite the scale of the AlphaFold Database, there are some cases where it may be necessary to use the AlphaFold algorithm yourself to predict a protein’s structure. These situations include when:

* You are studying protein complexes or oligomers (the database contains only monomers).
* The protein sequence has been added or modified by UniProt in a more recent release.
* The protein is known to have multiple conformations, as the database only provides one predicted structure per protein.
* The protein is from a virus (except the BFVD or Viro3D dataset) or contains non-standard amino acids (e.g., X).
* You need control over the prediction parameters, such as the multiple sequence alignment (MSA).
* The protein sequence exceeds 2,700 amino acids (aa): The database web interface does not currently support entry pages for proteins of this length. Instead, these are predicted as 1,400aa long, overlapping fragments.

If you are facing these issues, you may need to generate your own predictions using the [**ColabFold**](https://colab.research.google.com/github/sokrypton/ColabFold/blob/main/AlphaFold2.ipynb) notebook, [AlphaFold Server](https://www.ebi.ac.uk/training/online/courses/alphafold/alphafold-3-and-alphafold-server/) or [open-source code.](https://github.com/google-deepmind/alphafold/tree/main)

* The protein sequence exceeds 2,700 amino acids (aa): The database web interface does not currently support entry pages for proteins of this length. Instead, these are predicted as 1,400aa long, overlapping fragments.
  + Example: Titin (34,350 aa) is fragmented into segments such as Q8WZ42-F1 (residues 1–1400) and Q8WZ42-F2 (residues 201–1600).
  + Note: These fragments are currently only available for the human proteome and must be retrieved from the [AlphaFold DB FTP site](https://ftp.ebi.ac.uk/pub/databases/alphafold/).