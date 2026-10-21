---
title: "Meta Expert: Cross-Layer Expert Sharing for Storage- and Retrieval-Efficient MoE"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27598"
tags: ["Meta Expert", "MoE", "跨层专家共享"]
---

# Meta Expert: Cross-Layer Expert Sharing for Storage- and Retrieval-Efficient MoE

论文提出跨层共享Meta Expert，仅用70-80%专家数即可匹配Vanilla MoE性能。

[阅读原文](https://arxiv.org/abs/2610.27598)

## 内容

arXiv:2610.27598v1 Announce Type: new
Abstract: As model parameters scale up, sparsely activated Mixture-of-Experts (MoE) approaches have become essential for model scaling. However, mainstream models currently adopt hierarchical architectures, where experts in different layers, although topologically independent, exhibit substantial similarity and redundancy in their stored content. Compared to the hierarchically arranged \textbf{Local Expert} in existing mainstream models, we hypothesize that inter-layer shared \textbf{Meta Expert} hold greater potential. To this end, we conduct a multi-dimensional empirical comparison between Local and Meta Experts, and find that models incorporating Meta Experts exhibit lower parameter redundancy, together with lower cross-entropy loss and higher downstream task accuracy. With the activated quantity and the expert granularity held fixed, \textbf{our model matches the performance of Vanilla MoE using only 70--80\% of the experts}, substantially improving the model's scaling potential. Beyond removing inter-layer redundancy among experts and improving information storage efficiency, our theoretical analysis further shows that, compared with Local Experts, Meta Experts provide hidden states with more flexible residual pathways, thereby improving information retrieval efficiency.
