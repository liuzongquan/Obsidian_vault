---
title: "Better Retrieval, Limited Clustering Gains: A Controlled Study of Multilingual Company Entity Resolution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.05573"
tags: ["实体消歧", "多语言检索", "GLEIF"]
---

# Better Retrieval, Limited Clustering Gains: A Controlled Study of Multilingual Company Entity Resolution

受控研究多语言企业名称检索与聚类，适配检索使pair召回从53.74%升至76.98%，但聚类召回仅从32.54%微升至33.33%。

[阅读原文](https://arxiv.org/abs/2610.05573)

## 内容

arXiv:2610.05573v2 Announce Type: replace
Abstract: Company name retrieval and final entity clustering can respond differently to encoder adaptation. We study this dependency through a controlled pipeline: train multilingual E5 encoders with matched positive examples and random or hard negatives, select checkpoints on development data, retrieve within equal country-specific edge budgets, and apply unchanged pair classifiers and guarded Union-Find clus- tering. Evaluation uses a subsequently collected GLEIF snapshot; a stratified, assisted human audit and a post-hoc temperature sweep examine label and parameter sensitivity. On 3,633 names with source-silver labels, adapted retrieval raises direct pair recall from 53.74% to 76.98%, whereas cluster recall moves from 32.54% to 33.33%. Most newly retrieved positives fail the existing classifier threshold. The study contributes a controlled comparison and pair-level diagnosis of this loss between retrieval and confirma-tion. It shows why evaluating a replacement retriever requires measuring the resulting entity partition, while leaving joint matcher retraining and independent gold-label evaluation for future work.
