---
title: "FlashMap: Flow Map Speculative Decoding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24365"
tags: ["FlashMap", "投机解码", "流匹配"]
---

# FlashMap: Flow Map Speculative Decoding

论文提出 FlashMap 流映射草稿器，以目标模型隐状态为条件一次前向生成整块 token 并建模块内依赖，在 Qwen3-8B 上最高 6.1 倍无损加速。

[阅读原文](https://arxiv.org/abs/2610.24365)

## 内容

arXiv:2610.24365v1 Announce Type: new
Abstract: Speculative decoding accelerates large language model (LLM) inference by using a lightweight drafter to propose a block of tokens that the target model verifies in one parallel pass. Autoregressive drafters generate this block one token at a time, whereas block diffusion drafters such as DFlash generate it in one pass, making drafting faster. However, these diffusion drafters predict each token independently, ignoring dependencies between tokens in the block. We introduce FlashMap, a continuous flow drafter that conditions a flow map language model on the target model's hidden states and generates the whole block in one forward pass while capturing inter-token dependencies. On Qwen3-8B, FlashMap is faster than a matched DFlash baseline on every benchmark, with 7% higher average speedup and up to 6.1x lossless acceleration.
