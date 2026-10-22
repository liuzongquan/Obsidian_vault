---
title: "Using Embedding Models to Improve Probabilistic Race Prediction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.22555"
tags: ["eBISG", "文本嵌入", "姓氏种族预测"]
---

# Using Embedding Models to Improve Probabilistic Race Prediction

用预训练文本嵌入表示姓名，为人口普查未收录姓氏估计种族概率，完整姓名嵌入带来最大提升。

[阅读原文](https://arxiv.org/abs/2604.22555)

## 内容

arXiv:2604.22555v3 Announce Type: replace
Abstract: Estimating racial disparity requires individual-level race data, which are often unavailable due to the sensitivity of collecting such information. To address this problem, many researchers utilize Bayesian Improved Surname Geocoding (BISG), which have critically relied on Census surname data. Unfortunately, these data capture race-surname relationships only for common surnames, omitting approximately 10% of the US population. We show that predictive performance degrades substantially for individuals with such omitted, uncommon surnames because standard BISG implementation relies on a uninformative generic prior in these cases. To address this limitation, we propose embedding-powered BISG (eBISG), which uses pre-trained text embeddings to represent names as dense vectors and trains neural networks on 2020 Census surname and first-name data to estimate race probabilities for names not covered in the Census. We compare five approaches: standard BISG using only surnames, BIFSG incorporating first name probabilities, surname embedding for unlisted names, surname and first name embedding combining both, and a full-name embedding trained on voter file data from Southern states that captures interactions between name components. We show that each successive eBISG approach improves race prediction, with the full-name embedding yielding the largest gains, particularly for Hispanic and Asian voters whose surnames are absent from the Census list.
