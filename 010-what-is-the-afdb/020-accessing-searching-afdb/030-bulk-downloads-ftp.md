---
layout: default
title: 'Bulk downloads (FTP)'
---

# Bulk downloads (FTP)

The File Transfer Protocol (FTP) is a well-established protocol that is reliable for transferring large amounts of data. The [FTP server](https://ftp.ebi.ac.uk/pub/databases/alphafold/) is the best option for downloading large datasets, such as all the predicted structures for a particular organism. This method does not require coding experience and also allows you to access previous versions of the database. The FTP area hosts the proteomes of 48 organisms in TAR files, which contain compressed PDB and mmCIF files.

Note that the FTP site is the only way to access predictions for very large human proteins (over 2,700 amino acids). These are provided as 1,400aa overlapping fragments, these are named with an -F suffix (e.g., Q8WZ42-F1, Q8WZ42-F2).

PDB and mmCIF files from collaborator datasets are individually compressed using zstd and distributed across multiple uncompressed .tar archive chunks in the *collaborations* subdirectory, with MSAs available in corresponding chunks in the msas subdirectory.

![](https://www.ebi.ac.uk/training/online/courses/navigating-alphafold-database/wp-content/uploads/sites/303/2026/03/Screenshot-2026-03-05-at-09.42.05.png)

**The AlphaFold Database FTP server.** The directory provides access to bulk downloads of proteomes, metadata, and previous database versions.



To simplify navigating the FTP server, we have created a [Google Colab notebook](https://colab.research.google.com/github/RazanAb88/afdb-api-course/blob/main/3_afdb_bigquery.ipynb). This tool helps you browse the FTP directory and download only the specific PDB or mmCIF files you need without extracting entire proteome archives.