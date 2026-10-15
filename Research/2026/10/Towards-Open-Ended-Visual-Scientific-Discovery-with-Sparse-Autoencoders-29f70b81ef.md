---
title: "Towards Open-Ended Visual Scientific Discovery with Sparse Autoencoders"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2511.17735"
tags: ["稀疏自编码器", "视觉科学发现", "特征排序"]
---

# Towards Open-Ended Visual Scientific Discovery with Sparse Autoencoders

论文用稀疏自编码器和启发式排序从视觉基础模型中发现候选视觉特征，在ADE20K等任务验证概念再发现。

[阅读原文](https://arxiv.org/abs/2511.17735)

## 内容

arXiv:2511.17735v3 Announce Type: replace
Abstract: Foundation models in several scientific domains, including visual domains, learn representations that capture complex semantics from their respective fields. Despite this, most existing applications focus on pre-specified concepts or targets, excelling at confirmation but not open-ended discovery of unknown patterns. We study whether sparse autoencoders (SAEs) with heuristic feature ranking can provide a practical methodology for surfacing candidate visual features from vision foundation models for scientific discovery without concept-specific supervision. We evaluate this approach in three stages: (1) general-purpose concept rediscovery, (2) domain-specific concept rediscovery, and (3) question-driven feature ranking. On ADE20K, SAEs outperform baseline methods ($k$-means, PCA, SemiNMF) across most downstream metrics for concept rediscovery. On FishVista, the same approach recovers fine-grained fish anatomical features without concept supervision. Finally, on Heliconius butterflies, a heuristic based on the Mann-Whitney $U$ statistic consistently surfaces features corresponding to real diagnostic keys between mimic subspecies. Together, these results show that SAEs with heuristic ranking can efficiently learn and surface semantic structure in vision foundation model representations. We view this as a methodological prerequisite for open-ended visual scientific discovery: the present experiments validate feature surfacing and ranking through rediscovery, while prospective discovery of previously unknown scientific phenomena remains future work.
