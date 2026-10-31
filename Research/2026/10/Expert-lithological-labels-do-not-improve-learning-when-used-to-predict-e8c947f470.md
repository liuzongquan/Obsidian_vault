---
title: "Expert lithological labels do not improve learning when used to predict marine sediment properties"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36410"
tags: ["自监督嵌入", "岩性标签", "海洋钻探"]
---

# Expert lithological labels do not improve learning when used to predict marine sediment properties

在LILY钻探库训练自监督嵌入，发现加入专家岩性标签无提升，嵌入仍能预测未参与训练的属性。

[阅读原文](https://arxiv.org/abs/2610.36410)

## 内容

arXiv:2610.36410v2 Announce Type: replace-cross
Abstract: Scientific drilling has produced large archives of physical, chemical and magnetic measurements linked to descriptions of the rock recovered. These archives are mostly incomplete: instruments sample at different intervals, recovery is partial, and destructive analyses preclude later measurement of the same material. We train an self-supervised embedding model on the LILY ocean drilling database using six routinely logged properties (bulk density, magnetic susceptibility, natural gamma radiation, and red, green and blue reflectance) across 236,963 observations from 296 boreholes, with a masked variational autoencoder that has a heteroscedastic Gaussian decoder and learnable mask tokens. The embeddings separate geologist-assigned lithologies as well as a variant trained with those labels, and increasing the weight on the labels degrades reconstruction while leaving classification unchanged. The labels are recoverable from the measurements geologists use to assign them, so training on them adds nothing. Lithological categories compress continuous measurements into classes, and compressing them discards what the measurements record about the processes that produced the rock. The embeddings also predict physical properties that were absent from training, on boreholes the model has never seen. While depth should account for this since sediments compact with burial, it does not. On held-out boreholes depth alone reaches a median $R^2$ of -0.02, against 0.20 for the embedding.
