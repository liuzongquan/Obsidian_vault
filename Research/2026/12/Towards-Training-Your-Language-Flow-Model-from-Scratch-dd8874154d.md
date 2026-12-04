---
title: "Towards Training Your Language Flow Model from Scratch"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06003"
tags: ["FLUNG 8B", "语言流模型", "并行解码"]
---

# Towards Training Your Language Flow Model from Scratch

给出语言流模型从零训练的可扩展配方，用约1T token训练FLUNG 8B，并行解码质量优于离散扩散。

[阅读原文](https://arxiv.org/abs/2612.06003)

## 内容

arXiv:2612.06003v1 Announce Type: new
Abstract: We give a scalable recipe for training language flow models from scratch, geared toward the discrete nature of language and guided by an analysis of the noise level at which a token becomes decodable from its noisy embedding. With this recipe, we train FLUNG 8B with variational flow matching on roughly 1T text tokens and on open-source data only. In a controlled comparison at 1B scale, with identical data, tokenizer and training budget, the flow model keeps its quality under parallel decoding far better than discrete diffusion. Our 8B model is competitive with open-source discrete diffusion baselines in mathematical reasoning, code generation and instruction following, while preserving its quality under aggressive parallel decoding. Furthermore, it can be distilled to reach speed-ups of up to 13x compared to the full model. The aim of this work is to take language flow beyond the proof-of-concept stage and demonstrate that it is a viable option for general-purpose language modeling.
