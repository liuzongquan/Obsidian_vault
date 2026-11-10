---
title: "on\\'ona: Twin Embeddings with Tied Unembeddings"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10556"
tags: ["on'ona", "权重共享", "双嵌入"]
---

# on\'ona: Twin Embeddings with Tied Unembeddings

提出on'ona双嵌入表绑定输出头，在12组比较中11组降低验证损失并提升下游平均准确率。

[阅读原文](https://arxiv.org/abs/2611.10556)

## 内容

arXiv:2611.10556v1 Announce Type: new
Abstract: Weight tying reduces the parameter cost of language models, but the usual tied output head is limited to a single softmax. We introduce on\'ona, a two-table parameterization that increases output expressiveness while preserving input-output weight sharing. The Transformer takes the average of two embedding tables as input, and the output head combines the softmax distributions defined by those same tables. A gate conditioned only on the current input token determines the mixture weight. Its values can be precomputed for inference, and the Transformer body remains unchanged. We evaluate on\'ona across Dense, Gated DeltaNet hybrid, mixture-of-experts, and Attention Residual architectures at 142M, 330M, and 1B scales. Under matched token budgets, on\'ona lowers final validation loss and external perplexity in 11 of 12 comparisons and raises the average accuracy over eight downstream tasks in 10 of 12. The one exception on loss is the 1B MoE model. The cost is one extra embedding table and one extra vocabulary projection.
