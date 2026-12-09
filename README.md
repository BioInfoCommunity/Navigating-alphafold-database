# Navigating the AlphaFold database

This repository contains the English course content adapted from [EMBL-EBI Training](https://www.ebi.ac.uk/training/online/courses/navigating-alphafold-database/).

The site uses the shared [BioInfoCommunity course-template](https://github.com/BioInfoCommunity/course-template) for its Jekyll layout, navigation, pull request linting, and GitHub Pages deployment workflow.

## Import review required

The WordPress importer brought across the 17 course pages. The source audit identified one H5P activity, one iframe embedding the AFDB website, and one Formidable feedback form that the importer does not migrate. The iframe page includes a link to the AFDB, but the embed itself is not preserved. Review the source pages and decide whether to omit these elements or provide replacements.

The course source page does not expose a standalone image URL in its visible HTML. `_data/en.yml` therefore has an empty `course.image` value; provide or approve an image before publishing.

## Source and licence

The original course page states that its materials are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), except where further licensing details are provided. Check individual media and third-party material for any additional terms.
