---
title: "Projecting Beauty: Transferring Image Aesthetic Analysis onto 3D Heritage and Urban Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29071"
tags: ["美学评估", "3D点云", "伪标签迁移"]
---

# Projecting Beauty: Transferring Image Aesthetic Analysis onto 3D Heritage and Urban Scenes

研究2D美学评估迁移到3D遗产与城市场景点云，发现文本查询路线比监督回归更一致，并给出伪标签迁移协议。

[阅读原文](https://arxiv.org/abs/2611.29071)

## 内容

arXiv:2611.29071v1 Announce Type: new
Abstract: Judgments about the beauty of buildings and streets inform architectural design, urban planning, and heritage conservation, yet increasingly rely on scanned 3D models over material fabric. Automatic aesthetic assessment remains largely confined to 2D photographs. We ask what survives when image aesthetic assessment crosses this dimensional gap to produce dense, per-point aesthetic descriptions of heritage and urban point clouds. We examine three routes that sidestep costly, and sometimes ethically dubious, human labeling at scale: (1) lifting scalar scores from image aesthetic models (NIMA, SAAN) onto geometry; (2) training Aesthetic Visual Analysis (AVA) regression heads on frozen vision backbones (DINOv3, TIPS, SigLIP2, PE, RADSeg) or, in a 3D-native variant, a generalist point encoder on feed-forward AVA reconstructions; and (3) querying lifted vision-language features with a natural-language aesthetic label, taking similarity as a score. The two supervised routes transfer poorly: heads fitting AVA in-domain produce architectural class profiles that neither reproduce one another nor track other signals, while the 3D-native probe stays near chance due to reconstruction geometry quality. Text querying is markedly more coherent. Projecting out the class-text direction from point features raises mean cross-model agreement on architectural part profiles from +0.035 to +0.352, and from +0.113 to +0.293 per point; the four backbones passing a semantic sanity check correlate at 0.31-0.73, while the failing one remains an outlier. Since model agreement is not agreement with human aesthetic perception, we detail a part-aware rating protocol to clarify where human and automatic ratings disagree. We provide a reproducible transfer protocol, an account of which pseudo-labeling routes carry signal, and dense aesthetic pseudo-labels meant as hypotheses rather than ground truth.
