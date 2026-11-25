---
title: "Cross-Version Compatibility of TESSERA Embeddings Through Lightweight Translation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32329"
tags: ["TESSERA", "嵌入兼容", "轻量转换"]
---

# Cross-Version Compatibility of TESSERA Embeddings Through Lightweight Translation

测试TESSERA不同版本嵌入间的轻量转换器，转换后分类精度从0.061回到0.917，但跨站点迁移较弱。

[阅读原文](https://arxiv.org/abs/2611.32329)

## 内容

arXiv:2611.32329v1 Announce Type: new
Abstract: Downstream models often outlive the embedding release on which they were trained. We test whether lightweight converters let a classifier trained on one Tessera release use embeddings from another. We fit converters between v1, v1.1, and v2 on 6,280 co-located triplets from 25 sites in 2024, with disjoint training, validation, and test sites. On a four-class land-cover test, a classifier trained on true v2 reaches 0.937 accuracy and 0.844 macro-F1. The same classifier scores 0.061 and 0.050 on raw v1.1, but 0.917 and 0.795 on converted v1.1. Direct v1-to-v2 translation has lower error than composition through v1.1. Geographic transfer is less reliable. On a separate cohort of 20 sites, a converter trained on the original sites reaches 0.597 accuracy despite 0.902 cosine similarity to v2, whereas a converter trained within the new cohort reaches 0.784. Tests with 2021 WorldCover labels and at 24 sampled sites without valid native v2 values extend the evaluation. Conversion recovers much of the frozen classifier's performance on the tested sites, but the new-site result shows that embedding similarity cannot stand in for downstream evaluation.
