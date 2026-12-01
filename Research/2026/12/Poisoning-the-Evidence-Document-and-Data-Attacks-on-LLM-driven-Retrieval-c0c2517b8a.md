---
title: "Poisoning the Evidence: Document and Data Attacks on LLM-driven Retrieval-Assisted Analytical Process-Property Model Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40001"
tags: ["数据投毒", "检索增强", "双通道攻击"]
---

# Poisoning the Evidence: Document and Data Attacks on LLM-driven Retrieval-Assisted Analytical Process-Property Model Generation

提出文档与数据集协同双通道投毒攻击，可使被污染模型仍通过内部一致性检查。

[阅读原文](https://arxiv.org/abs/2611.40001)

## 内容

arXiv:2611.40001v1 Announce Type: cross
Abstract: Large Language Model (LLM)-driven, retrieval-assisted workflows generate closed-form process-property analytical models by integrating technical literature with small experimental datasets. However, internal agreement between the two sources, literature and dataset, can create a false sense of model validity if both inputs are compromised. We propose a new coordinated dual-channel poisoning approach that constructs a poisoned document and bounded alterations to a numerical dataset from the same model coefficient alteration, such that the altered analytical model achieves the same level of statistical agreement with the poisoned dataset as the baseline model performed with the unpoisoned dataset. We evaluate attack propagation through retrieval, generation, fitting, and selection, accessing prediction accuracy against original clean benchmark data kept outside the attacker's access. Evaluated on a flow assisted laser-induced plasma micro-machining process benchmark, the attack successfully forces poisoned literature claims into retrieved summaries and shifts final process predictions at chosen operating conditions, significantly degrading clean-test accuracy. Furthermore, because coefficient refitting preserves baseline residuals, standard internal diagnostic checks fail to alert users to the compromise. These findings demonstrate that internal consistency between documentation and empirical data cannot substitute for independent model verification against protected ground truth.
