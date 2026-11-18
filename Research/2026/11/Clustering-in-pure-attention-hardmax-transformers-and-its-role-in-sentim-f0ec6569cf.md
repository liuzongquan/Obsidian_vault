---
title: "Clustering in pure-attention hardmax transformers and its role in sentiment analysis"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2407.01602"
tags: ["hardmax注意力", "聚类收敛", "情感分析"]
---

# Clustering in pure-attention hardmax transformers and its role in sentiment analysis

证明hardmax自注意力Transformer随层数增加收敛到由leader决定的聚类均衡，并用于可解释情感分析。

[阅读原文](https://arxiv.org/abs/2407.01602)

## 内容

arXiv:2407.01602v3 Announce Type: replace
Abstract: Transformers are extremely successful machine learning models whose mathematical properties remain poorly understood. Here, we rigorously characterize the behavior of transformers with hardmax self-attention and normalization sublayers as the number of layers tends to infinity. By viewing such transformers as discrete-time dynamical systems describing the evolution of points in a Euclidean space, and thanks to a geometric interpretation of the self-attention mechanism based on hyperplane separation, we show that the transformer inputs asymptotically converge to a clustered equilibrium determined by special points called \textit{leaders}. We then leverage this theoretical understanding to solve sentiment analysis problems from language processing using a fully interpretable transformer model, which effectively captures `context' by clustering meaningless words around leader words carrying the most meaning. Finally, we outline remaining challenges to bridge the gap between the mathematical analysis of transformers and their real-life implementation.
