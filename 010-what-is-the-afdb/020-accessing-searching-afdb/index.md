---
layout: default
title: 'Accessing and searching the database'
---

# Accessing and searching the database

The AlphaFold Database offers several ways to access the data, from a user-friendly website to programmatic methods for large-scale analysis. The method you choose will depend on your specific needs and the scale of your project.

![](https://ftp.ebi.ac.uk/pub/training/2024/On-demand/four_ways_to_access.gif)


Four ways to access predicted protein structures in the AFDB. Clockwise from top left: website, API, BigQuery, FTP download.

## **Which method to use to access the data?**

* **Access via the website:** If you only need to access AFDB occasionally, using the website may be the best option. The site is easy to use and does not require any coding experience.
* **Programmatic access (API):** If you need to customise the way you access the AFDB by using the [API](https://alphafold.ebi.ac.uk/api-docs).
* **BigQuery:** This is similar to the programmatic access and allows for complex and customised SQL queries of the data. As of March 2026, this contains the version 4 of the AlphaFold Database and does not contain the Collaborators datasets.
* **Bulk downloads (FTP):** If you need to download big datasets, such as proteomes, [FTP](https://ftp.ebi.ac.uk/pub/databases/alphafold/) is likely to be your best option.

⚠️

Important

The FTP site is currently the only way to access structure predictions for
human proteins longer than **2,700 amino acids**.

These are provided as **1,400 aa overlapping fragments**
(for example, `Q8WZ42-F1` and `Q8WZ42-F2`) and
**cannot be viewed on the website**.