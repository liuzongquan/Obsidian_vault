---
title: "Emerging Region Retrieval from Next-Token-Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.27829"
tags: ["GARRET", "区域检索", "ViDoRe"]
---

# Emerging Region Retrieval from Next-Token-Prediction

提出无需区域标注、仅用页-问-答三元组监督的视觉文档区域检索方法GARRET，并发布ViDoRe-V3-Region。

[阅读原文](https://arxiv.org/abs/2610.27829)

## 内容

arXiv:2610.27829v2 Announce Type: replace
Abstract: Visual document retrievers typically return whole pages, even when the evidence for a question occupies only a small region. Learning to retrieve such evidence often requires query-to-region relevance annotations. We introduce GARRET, which learns region retrieval from page--question--answer triplets without these annotations. GARRET uses page-contextualized region representations for retrieval and independently encoded region crops for generative supervision. During training, an auxiliary vision-language model uses retriever-derived routing weights to combine crop-specific attention outputs and predict the paired question and answer. Its next-token prediction loss supervises the retriever through these routing weights, alongside a page-level contrastive objective. The auxiliary model is discarded after training. At inference, a single forward pass over each page produces both region- and page-level embeddings, allowing a shared index to support both retrieval granularities. We also introduce ViDoRe-V3-Region, extending ViDoRe V3 with a fixed pool of 200,682 layout candidates across eight domains. GARRET improves region nDCG@10 on ViDoRe-V3-Region by 2.83 points and Layout Recall@1 on MMDocIR by 3.95 points over the strongest evaluated baselines. It also maintains competitive page retrieval on ViDoRe V1--V3 while indexing 47.8\% fewer vectors per page than ColQwen2.5.
