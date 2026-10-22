---
title: "Beyond the Vote: When Do LLMs Add Value to Retrieval-Based Tabular Classification?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29520"
tags: ["表格分类", "检索式ICL", "Distance-KNN"]
---

# Beyond the Vote: When Do LLMs Add Value to Retrieval-Based Tabular Classification?

在19个表格分类数据集上比较四种LLM与距离加权KNN投票，发现KNN平均准确率最高，LLM价值集中在标注一致性低的邻域。

[阅读原文](https://arxiv.org/abs/2610.29520)

## 内容

arXiv:2610.29520v1 Announce Type: cross
Abstract: Retrieval-based in-context learning (ICL) enables large language models (LLMs) to predict tabular labels from similar examples, but it remains unclear whether LLM inference improves on direct voting over those same examples. We address this question by comparing four general-purpose LLMs with distance-weighted nearest-neighbor voting (Distance-KNN) using identical retrieved neighbors across 19 tabular classification datasets. With the number of demonstrations fixed, enlarging the retrieval candidate pool improves accuracy for all predictors, yet Distance-KNN achieves the highest mean accuracy at every pool size. More detailed analyses reveal that LLM gains are concentrated where retrieved neighbors exhibit low label consensus and vary across models. These gains further depend on the average feature-space distance to the test query: under low label consensus, some LLMs outperform Distance-KNN in close and intermediate neighborhoods, but all fall behind on average in the most distant group. Complementary experiments on the number of demonstrations, prompt formulation, retrieval representation, and label-balanced demonstration selection largely preserve the overall findings. These results characterize when LLM inference adds predictive value beyond distance-weighted voting in retrieval-based tabular ICL.
