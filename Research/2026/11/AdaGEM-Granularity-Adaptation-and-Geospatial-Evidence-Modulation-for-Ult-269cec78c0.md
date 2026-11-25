---
title: "AdaGEM: Granularity Adaptation and Geospatial Evidence Modulation for Ultra-High-Resolution Remote Sensing Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.15075"
tags: ["AdaGEM", "超高分遥感", "token选择"]
---

# AdaGEM: Granularity Adaptation and Geospatial Evidence Modulation for Ultra-High-Resolution Remote Sensing Understanding

提出AdaGEM按任务自适应视觉粒度并调制token选择，在多个遥感基准上提升性能并降低推理成本。

[阅读原文](https://arxiv.org/abs/2608.15075)

## 内容

arXiv:2608.15075v2 Announce Type: replace
Abstract: Ultra-high-resolution (UHR) remote sensing imagery provides rich spatial details and extensive geographic coverage for Earth observation understanding. However, such imagery generates quadratically growing visual token sequences, where sparse task-critical evidence is easily overwhelmed by redundant and task-irrelevant tokens, leading to excessive computation and ineffective evidence preservation. Existing methods seek to balance computational efficiency and task effectiveness through selective multi-scale inspection or direct token pruning, yet often overlook task-dependent granularity requirements and struggle to distinguish sparse critical evidence from overwhelming visual redundancy. To address these challenges, we propose AdaGEM, a unified framework that jointly adapts visual granularity to task demands and modulates token selection to preserve essential geospatial evidence. Specifically, a Granularity Router predicts detail requirements and evidence scope from the query, then selects input resolution and token budget via a rule-based mapping. At the adapted granularity, a Geospatial Evidence Modulator selects complementary visual tokens to preserve critical evidence and spatial context while suppressing redundancy in homogeneous regions. Extensive experiments across diverse remote sensing benchmarks and multiple MLLM backbones demonstrate that AdaGEM consistently improves task performance over strong baselines and existing UHR methods while substantially reducing inference costs.
