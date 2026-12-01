---
title: "Static Land-Cover and Fire-Related Information in Low-Dimensional Tessera Embeddings"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39007"
tags: ["Tessera嵌入", "土地覆盖", "火烧迹地"]
---

# Static Land-Cover and Fire-Related Information in Low-Dimensional Tessera Embeddings

比较Tessera嵌入的低维投影用于土地覆盖分类和火烧迹地识别，16维下稳定投影分类F1为0.6693。

[阅读原文](https://arxiv.org/abs/2611.39007)

## 内容

arXiv:2611.39007v1 Announce Type: new
Abstract: We compare two low-dimensional projections of annual Tessera embeddings for land-cover classification and for distinguishing burned locations from matched controls. Using Tessera v1.1 embeddings from 2018 to 2021, we fit a stable principal component basis to four-year location means and a dynamic basis to annual residuals. In the land-cover experiment, both bases use the same training locations. At 16 dimensions, mean macro-F1 across five spatial splits is 0.6693 for the stable projection and 0.5713 for the dynamic projection. The fire experiment uses 4,351 matched fire-control pairs from Monitoring Trends in Burn Severity (MTBS), and here too both bases are fitted to the same training fire and control locations. At 16 dimensions, the dynamic projection leads by 0.0215 in area under the receiver operating characteristic curve (AUROC) for change magnitude and by 0.0180 in macro-F1 for signed differences. Both metrics give equal weight to each held-out component. These gaps narrow at 32 dimensions and are below 0.001 on both measures at 64.
