---
title: "Factorized MLLM Embeddings for Composed Image Retrieval"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05193"
tags: ["FactEmbed", "组合图像检索"]
---

# Factorized MLLM Embeddings for Composed Image Retrieval

提出FactEmbed将组合查询理解与判别嵌入解耦，用因子化隐变量模拟目标修改，在CIR基准上优于先前方法。

[阅读原文](https://arxiv.org/abs/2611.05193)

## 内容

arXiv:2611.05193v2 Announce Type: replace
Abstract: Composed Image Retrieval (CIR) aims to retrieve a target image given a reference image and a modification text. Although recent approaches leveraging Multimodal Large Language Models (MLLMs) have shown significant progress, we argue that the MLLM's compositional understanding remains underutilized. This stems from directly mapping composed queries into a retrieval embedding via contrastive supervision alone, without explicitly resolving the intended visual modifications. In this work, we introduce Factorized MLLM Embeddings (FactEmbed), which decouples compositional query comprehension from building discriminative embeddings. Rather than directly projecting the composed query into a single embedding without internal reasoning, FactEmbed employs a set of factorized latents that simulate the intended visual modifications via an intermediate target imagination objective. This process encourages the latents to ground into target semantics before forming discriminative representations for retrieval. Subsequently, to propagate these factorized representations throughout the model for retrieval, we optimize a factor-level contrastive loss while distilling the decomposed representations into a deeper attention layer of the MLLM. Finally, for efficient inference, we retain the [EOS] token to establish a global-level embedding on top of these factorized latents, while we exploit the mean-pooled factorized latents to rerank a short candidate list at negligible cost, as both are produced by the same forward pass. Extensive evaluations demonstrate that FactEmbed outperforms prior works across CIR benchmarks.
