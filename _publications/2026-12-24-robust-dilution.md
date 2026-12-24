---
title: "Robust interpretation of dye-dilution assays for assessing cell proliferation."
collection: publications
category: preprints
permalink: /publication/2026-12-24-robust-dilution
excerpt: 'We use mixture modeling and the delta method to infer cell division parameters from CFSE and CTV datasets.'
date: 2026-12-24
venue: 'BioRxiv'
paperurl: 'https://doi.org/10.64898/2026.12.22.773668'
citation: 'van Dorp, CH et al (2026). &quot;Robust interpretation of dye-dilution assays for assessing cell proliferation.&quot; <i>BioRxiv</i>.'
---

CTV or CFSE Dye-dilution experiments provide insight in cell division patterns which has many applications in immunology. A typical question is how many times specific lymphocytes divide upon stimulation and how this depends on the specific cell type and state. One issue with dye-dilution experiments is that low dye concentrations (corresponding to many divisions) cannot be distinguished from background fluorescence by flow cytometry. In this paper we take a stab at properly incorporating this background fluorescence effect in Gaussian mixture models that have been typically used for such data. In addition, we use a hierarchical variational inference approach to jointly model data from multiple patients, cohort and cell types. Finally, we combine CTV mixture modeling with a second (this time heritable) division marker in bivariate mixture models that can be used to inform analysis of more complex division-reporter mouse model experiments.