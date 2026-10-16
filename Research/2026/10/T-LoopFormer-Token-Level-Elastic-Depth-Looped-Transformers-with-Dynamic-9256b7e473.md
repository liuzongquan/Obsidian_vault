---
title: "T-LoopFormer: Token-Level Elastic-Depth Looped Transformers with Dynamic Routing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.15160"
tags: ["T-LoopFormer", "循环Transformer", "动态路由"]
---

# T-LoopFormer: Token-Level Elastic-Depth Looped Transformers with Dynamic Routing

提出T-LoopFormer实现令牌级弹性深度循环，配合递归式KV缓存，在语言建模与零样本推理任务上取得最低解码延迟。

[阅读原文](https://arxiv.org/abs/2609.15160)

## 内容

arXiv:2609.15160v3 Announce Type: replace
Abstract: Looped Transformers have recently demonstrated strong performance in both reasoning and language tasks by reusing a shared set of parameters across multiple iterations, achieving parameter efficiency without sacrificing representational power. Besides, looped Transformers perform inference directly in the latent space (latent reasoning) to reduce the number of tokens consumed during inference, thereby achieving improved sample efficiency. However, these models typically apply a fixed recursion depth uniformly to every token, leading to suboptimal compute allocation and leaving significant efficiency gains on the table. In this work, we propose \textbf{t}oken-level elastic-depth \textbf{looped transformers}: T-LoopFormer. T-LoopFormer uses \textbf{dynamic token-choice routing}, which enables each token to adaptively determine its own number of loop iterations based on its hidden state, which could improve the token generation accuracy. Moreover, we further introduce recursion-wise KV cache, which maintains an independent key-value cache for each recursion loop of active tokens; this design ensures that tokens at different depths only attend to their corresponding cached states, effectively enabling faster autoregressive decoding. Extensive experiments show that T-LoopFormer achieves robust performance on a wide range of language modeling and zero-shot reasoning tasks, and our model could reach the lowest decoding latency, which validates the effectiveness of token-choice router and recursion-wise KV cache. Code is available at https://github.com/YuMingQian1234/T-LoopFormer
