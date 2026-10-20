---
title: "Do Vision CIL Methods Transfer to Protein? A Diagnostic Benchmark of Frozen Protein Encoders"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18879"
tags: ["蛋白质", "类增量学习", "冻结编码器"]
---

# Do Vision CIL Methods Transfer to Protein? A Diagnostic Benchmark of Frozen Protein Encoders

在五种冻结蛋白质编码器上系统评测九种类增量学习方法的可迁移性，发现无一方法稳定迁移。

[阅读原文](https://arxiv.org/abs/2610.18879)

## 内容

arXiv:2610.18879v2 Announce Type: replace-cross
Abstract: Protein function annotation operates over an expanding label space, making class-incremental learning (CIL) a natural framework for incorporating newly discovered functions without full retraining. Yet existing CIL methods have been developed largely in vision and have not been systematically evaluated over frozen protein representations. We conduct a controlled benchmark of nine representative CIL methods across five sequence-, structure-, and sequence--structure-based protein encoders and two enzyme function datasets at different scales, while keeping the encoders frozen and evaluation settings consistent across representations. We find that no method transfers reliably across encoders, and that these failures persist across alternative phase constructions. Diagnostic analyses reveal that this instability arises from weak gradient-based stability signals, substantial heterogeneity in embedding geometry, and covariance assumptions whose appropriate capacity changes with both dataset scale and encoder. These findings suggest that the representation itself should be treated as a central component of continual-learning design rather than a passive feature extractor. More generally, reliable protein CIL will require encoder-aware methods that adapt their statistical assumptions and capacity to the geometry of the representation on which they operate. Code is available at https://github.com/zygao930/ProteinCIL.
