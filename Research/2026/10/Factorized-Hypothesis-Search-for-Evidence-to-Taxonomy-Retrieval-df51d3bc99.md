---
title: "Factorized Hypothesis Search for Evidence-to-Taxonomy Retrieval"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.06614"
tags: ["FHS", "分类检索", "证据到分类"]
---

# Factorized Hypothesis Search for Evidence-to-Taxonomy Retrieval

提出因子化假设搜索FHS，用语义维度上的多个部分解释支持多假设检索与验证，在金融与临床编码任务上最优。

[阅读原文](https://arxiv.org/abs/2608.06614)

## 内容

arXiv:2608.06614v2 Announce Type: replace-cross
Abstract: Large-taxonomy retrieval often assumes that the input already expresses the target concept. In many settings, however, the input is indirect evidence, such as a table cell whose meaning depends on its row, column, datatype, and context. We call this mismatch the retrieval readiness gap. Our analysis shows that the current index retrieves the target reliably when its semantics are explicit, while raw evidence often leaves it deep in the ranking. We propose Factorized Hypothesis Search (FHS), which maintains multiple partial interpretations over named semantic dimensions. These hypotheses support structured query rendering, multi-hypothesis retrieval, and dimension-level candidate verification. On both financial taxonomy tagging and CodiEsp clinical coding tasks, FHS achieves the best Recall@1, MRR, and final accuracy among the non-oracle methods. Replacing the factorized hypothesis path with a free-text ensemble causes the largest drop in head-ranking performance, while sequential refinement provides no additional gain over FHS's strong parallel first round.
