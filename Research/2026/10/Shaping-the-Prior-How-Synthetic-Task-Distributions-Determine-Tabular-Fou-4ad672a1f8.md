---
title: "Shaping the Prior: How Synthetic Task Distributions Determine Tabular Foundation Model Quality"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.18971"
tags: ["O'Prior", "表格基础模型", "合成先验"]
---

# Shaping the Prior: How Synthetic Task Distributions Determine Tabular Foundation Model Quality

提出O'Prior组合真实感合成先验，在固定架构与算力下仅改变任务分布，持续提升表格基础模型准确率与鲁棒性。

[阅读原文](https://arxiv.org/abs/2605.18971)

## 内容

arXiv:2605.18971v2 Announce Type: replace-cross
Abstract: What determines the quality of a tabular foundation model? Unlike language or vision, tabular foundation models acquire their inductive biases almost entirely from synthetic pretraining distributions, yet the design of these distributions remains poorly understood. Standard synthetic priors are too well-behaved: they omit the irregularities and failure modes that determine deployment robustness. We introduce O'Prior, a compositional realism prior built around four coupled components: a hierarchical SCM meta-generator spanning diverse functional families; a modular realism engine covering heterogeneous marginals, missingness, and target transforms; an explicit stress module injecting confounding and support-query mismatch; and a curriculum-governed, leakage-safe generation protocol. To isolate prior design as the scientific variable, we hold architecture, optimizer, and compute budget fixed and vary only the synthetic task distribution. O'Prior yields consistent and substantial improvements in downstream accuracy and robustness across real tabular benchmarks, with gains concentrated in regimes characterized by distributional irregularities. Ablations confirm that mechanism diversity, realism composition, and shift-aware stress each contribute independently, their effects are not interchangeable. These results establish synthetic prior construction as a first-order and largely overlooked determinant of tabular foundation model quality.
