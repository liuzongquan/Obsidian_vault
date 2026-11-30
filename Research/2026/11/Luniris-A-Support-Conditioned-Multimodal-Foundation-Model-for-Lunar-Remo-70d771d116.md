---
title: "Luniris: A Support-Conditioned Multimodal Foundation Model for Lunar Remote Sensing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35644"
tags: ["Luniris", "月球遥感", "基础模型"]
---

# Luniris: A Support-Conditioned Multimodal Foundation Model for Lunar Remote Sensing

提出Luniris，用支持条件跨模态掩码预训练做月球遥感基础模型，多任务表现领先。

[阅读原文](https://arxiv.org/abs/2611.35644)

## 内容

arXiv:2611.35644v1 Announce Type: cross
Abstract: Multimodal lunar observations provide complementary information about surface morphology, composition, and physical properties, yet their coverage and effective spatial resolutions remain heterogeneous after spatial alignment. We propose Luniris, a lunar remote sensing foundation model that addresses both challenges through cross-modal masked pretraining. Evidence handles incomplete coverage by explicitly modeling hierarchical observation support to distinguish valid measurements from missing data and condition encoding, attention, and reconstruction target selection. Resolution-Supported Reconstruction (RSR) addresses resolution mismatch by adapting auxiliary supervision to the effective resolutions of targets and colocated valid visible observations, introducing coarser reconstruction constraints when the visible observations are coarser than the target. Evaluation on the Moonstone Benchmark and SomBench spans ten tasks covering classification, regression, segmentation, and detection. Luniris achieves the best performance among the evaluated models on multiple tasks and remains competitive across both benchmarks. Matched-data comparisons and component ablations further support the benefits of its pretraining design.
