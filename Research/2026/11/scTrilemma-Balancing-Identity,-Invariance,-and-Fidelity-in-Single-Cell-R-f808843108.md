---
title: "scTrilemma: Balancing Identity, Invariance, and Fidelity in Single-Cell Representation Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.38840"
tags: ["scTrilemma", "单细胞表征", "潜瓶颈VAE"]
---

# scTrilemma: Balancing Identity, Invariance, and Fidelity in Single-Cell Representation Learning

提出路由表达变异的潜瓶颈VAE，零样本评测中同时兼顾细胞身份、上下文不变性与表达保真。

[阅读原文](https://arxiv.org/abs/2609.38840)

## 内容

arXiv:2609.38840v3 Announce Type: replace-cross
Abstract: Single-cell RNA-seq representation learning is fundamentally label-free: cell identities, states, and contexts are not fixed training targets, so what constitutes signal or nuisance is analysis-dependent. A single representation must therefore preserve biological identity and state, remain robust to nuisance context, and retain the gene-level variation needed for expression analysis, three demands we call the representation trilemma. To tackle this problem, we introduce scTrilemma, a latent-bottleneck VAE that routes expression-derived variation to the embedding, the decoder, or the prior rather than forcing all of it through one embedding. It gates gene tokens by expression, routes the cell representation through the decoder, and conditions the prior on unlabeled pseudo-bulk context, under a single reconstruction objective and without target annotations or auxiliary representation losses. In release-based zero-shot evaluation on successive CZ CELLxGENE Census releases, scTrilemma leads all three demands at once and preserves biological-state, differential-expression, and pathway structure across multiple disease settings. Latent interventions further show that context can be removed at almost no cost to the other demands, leaving identity against fidelity as the remaining tension. Code is publicly available at https://github.com/yunhak0/scTrilemma.
