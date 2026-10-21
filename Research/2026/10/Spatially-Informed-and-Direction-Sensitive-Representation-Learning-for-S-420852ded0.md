---
title: "Spatially Informed and Direction Sensitive Representation Learning for Spatial Transcriptomics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28579"
tags: ["Tessera", "空间转录组", "表征学习"]
---

# Spatially Informed and Direction Sensitive Representation Learning for Spatial Transcriptomics

提出空间表征学习框架Tessera，结合空间信息基因选择与保留方向的相对几何偏置，在留出组织与技术上的表征质量优于现有空间基础模型，并零样本泛化到16倍更大上下文。

[阅读原文](https://arxiv.org/abs/2610.28579)

## 内容

arXiv:2610.28579v1 Announce Type: cross
Abstract: Cellular states are shaped by both intrinsic gene expression programs and the spatial microenvironment in which cells reside. Spatial transcriptomics makes this context measurable, but effective representation learning requires capturing both spatially informative molecular signals and intercellular organization. Existing approaches address these challenges only partially: conventional gene selection can overlook spatially structured signals, while methods for encoding cell-cell relationships often either reduce a cell's microenvironment to proximity alone, discarding direction, or rely on absolute coordinates tied to an arbitrary tissue frame. Consequently, cells with similar neighbor distances but distinct spatial organization may receive overly similar representations, despite experiencing different biological contexts that shape their cellular states. We introduce Tessera, a spatial representation learning framework that addresses both molecular selection and cellular context. Tessera combines spatially informed gene selection with a geometric inductive bias that contextualizes each cell within its local tissue environment. By modeling relative cell-cell relationships, Tessera is translation-invariant while preserving direction, allowing neighboring cells to contribute differently according to their spatial context and cellular state. Across held-out tissues and technologies, Tessera outperforms existing spatial foundation models in representation quality and generalizes zero-shot to contexts up to $16\times$ larger than those seen during training.
