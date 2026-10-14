---
title: "Surface-volume self-supervised representation learning of brain MRI for genetic discovery"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.02114"
tags: ["MEVA", "脑MRI", "自监督"]
---

# Surface-volume self-supervised representation learning of brain MRI for genetic discovery

MEVA联合体素强度与皮层网格几何自监督编码，提升GWAS显著位点数量。

[阅读原文](https://arxiv.org/abs/2610.02114)

## 内容

arXiv:2610.02114v2 Announce Type: replace
Abstract: Existing genome-wide association studies (GWAS) of brain imaging provide predefined or deep-learning-derived imaging phenotypes, yet these phenotypes come from either volumetric scans or cortical surface meshes, so each captures only part of the heritable variation in brain anatomy. Here we introduce MEVA (Mesh-Enhanced Volumetric Autoencoder), a self-supervised framework that encodes voxel-level image intensity together with cortical mesh geometry, including curvature and cortical thickness at each surface vertex, into one shared set of imaging features. Combining the mesh and volumetric inputs in MEVA yields modest performance gains in age and sex prediction over models that use either input alone. When these features serve as phenotypes for GWAS in the UK Biobank, they reveal more genome-wide significant loci than features learned from volumes alone or from meshes alone. These results suggest that adding cortical surface geometry to volumetric self-supervised learning captures additional heritable variation and so increases the number of loci detected.
