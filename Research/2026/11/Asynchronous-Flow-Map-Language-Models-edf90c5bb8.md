---
title: "Asynchronous Flow Map Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.42018"
tags: ["aFMLM", "流映射", "一步生成"]
---

# Asynchronous Flow Map Language Models

提出异步流映射语言模型aFMLM，用token级时间调度编码预测顺序，单次前向生成全部token，在数独与GSM8K代码生成上达一步SOTA。

[阅读原文](https://arxiv.org/abs/2610.42018)

## 内容

arXiv:2610.42018v1 Announce Type: new
Abstract: The order in which tokens are predicted in language modeling has a profound impact on the quality of generated sequences. Autoregressive and masked diffusion models iteratively fill in tokens and can exploit such orderings across generation steps, but how to leverage an ordering for one-step parallel language modeling is unclear. We introduce asynchronous flow map language models (aFMLMs), which incorporate prediction order into one-step modeling by learning the flow maps of asynchronous flows. These flows specify an ordering through a tokenwise time schedule that controls the relative denoising progress of tokens. We formulate a general class of asynchronous flows that admit both prescribed and learned, state-adaptive schedules, show that they define valid flow maps, and develop new methods for their flow map distillation. The resulting models can generate all tokens in a single forward pass by internalizing the ordering encoded in the flow into their hidden computations. On Sudoku solving and code generation for GSM8K math word problems, aFMLM establishes new state-of-the-art one-step performance.
