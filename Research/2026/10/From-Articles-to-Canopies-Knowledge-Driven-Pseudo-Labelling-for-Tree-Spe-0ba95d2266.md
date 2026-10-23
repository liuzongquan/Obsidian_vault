---
title: "From Articles to Canopies: Knowledge-Driven Pseudo-Labelling for Tree Species Classification using LLM Experts"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.16115"
tags: ["LLM专家先验", "树种分类", "伪标签"]
---

# From Articles to Canopies: Knowledge-Driven Pseudo-Labelling for Tree Species Classification using LLM Experts

用LLM辅助构建生态先验并编码为共现矩阵，结合高光谱与激光雷达做半监督树种分类，宏F1提升4.85–6.01点。

[阅读原文](https://arxiv.org/abs/2604.16115)

## 内容

arXiv:2604.16115v2 Announce Type: replace
Abstract: Hyperspectral tree species classification is challenging due to limited and imbalanced class labels, spectral mixing (overlapping light signatures from multiple species), and ecological heterogeneity (variability among ecological systems). Addressing these challenges requires methods that integrate biological and structural characteristics of vegetation, such as canopy architecture and interspecific interactions, rather than relying solely on spectral signatures. This paper presents a biologically informed, semi-supervised deep learning method that integrates multi-sensor Earth observation data, specifically hyperspectral imaging (HSI) and airborne laser scanning (ALS), with expert, ecological knowledge. The approach relies on biologically inspired pseudo-labelling over a precomputed canopy graph, yielding improved classification with a lightweight classifier. In addition, ecological priors are constructed using an LLM-assisted, citation-constrained workflow and encoded as a cohabitation matrix with likelihoods of species occurring together. These priors are incorporated into the pseudo-labelling strategy, effectively introducing expert knowledge into the model. Experiments on two real-world forest datasets showed macro-F1 improvements of 6.01 and 4.85 percentage points over the strongest classical HSI--ALS reference pipelines.
