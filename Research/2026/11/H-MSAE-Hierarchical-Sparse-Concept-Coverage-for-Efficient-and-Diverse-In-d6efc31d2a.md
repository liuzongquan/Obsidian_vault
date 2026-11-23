---
title: "H-MSAE: Hierarchical Sparse Concept Coverage for Efficient and Diverse Instruction Data Selection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27329"
tags: ["H-MSAE", "指令数据选择", "稀疏自编码器"]
---

# H-MSAE: Hierarchical Sparse Concept Coverage for Efficient and Diverse Instruction Data Selection

论文提出分层稀疏指令选择框架H-MSAE，用Matryoshka稀疏自编码器组织多分辨率概念，在Tulu 3数据池上取得最高最终均值并约快5倍。

[阅读原文](https://arxiv.org/abs/2611.27329)

## 内容

arXiv:2611.27329v1 Announce Type: new
Abstract: Large instruction-tuning corpora contain substantial semantic redundancy, motivating the selection of compact subsets that preserve useful supervision while reducing training cost. Existing diversity-aware selectors often rely on generated semantic tags and explicit graph structures, introducing considerable annotation and preprocessing overhead. We introduce H-MSAE, a hierarchical sparse instruction selection framework that organizes multi-resolution concepts learned by a Matryoshka sparse autoencoder into a coarse-to-fine hierarchy. Quality-weighted, diminishing-return coverage with ancestor propagation promotes high-quality and non-redundant semantic coverage, while pool-relative length constraints regulate subset composition. We motivate this design through a local quality-diversity analysis of subset SFT utility and examine it using example-quality and representation-space diversity diagnostics. On Tulu 3 data pool, H-MSAE achieves the highest Final Avg among the evaluated 50K selectors across scales and initialization. The selected subset also exhibits the highest mean quality and effective rank among the evaluated methods. By avoiding full-pool generative tagging and supporting efficient sparse selection, H-MSAE reduces measured end-to-end runtime by approximately $5\times$ relative to MIG.
