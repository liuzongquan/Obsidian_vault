---
title: "$\\alpha$Transfer: Coefficient Transfer for Efficient Model Merging"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.07819"
tags: ["模型合并", "系数迁移", "αTransfer"]
---

# $\alpha$Transfer: Coefficient Transfer for Efficient Model Merging

发现同族模型合并系数性能分布一致，提出αTransfer用小模型搜系数迁移至大模型，提速6至20倍。

[阅读原文](https://arxiv.org/abs/2610.07819)

## 内容

arXiv:2610.07819v2 Announce Type: replace-cross
Abstract: Model merging offers a promising solution for combining multiple fine-tuned checkpoints into a single model through parameter arithmetic. However, finding optimal merging coefficients requires an extensive search that becomes prohibitively expensive as models scale in both size and number, due to high memory requirements and combinatorial growth in the search space. We show that, within the same model family, models exhibit highly congruent performance distributions over merging coefficients across different model sizes. This distributional similarity enables a practical paradigm we call \textit{$\alpha$Transfer}: searching for optimal coefficients on a small proxy model, then directly transfer them to larger target models. We verify $\alpha$Transfer across multiple merging methods, model families, and tasks. Experimental results demonstrate a 6$\times$ speedup and 70\% memory reduction on vision transformers, and a 20$\times$ speedup and 85\% memory reduction on large language models, while maintaining comparable performance. Our findings establish $\alpha$Transfer as an efficient and generalizable approach to scaling model merging.
