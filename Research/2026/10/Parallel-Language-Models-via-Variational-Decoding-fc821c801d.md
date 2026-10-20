---
title: "Parallel Language Models via Variational Decoding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26693"
tags: ["并行语言模型", "变分解码", "推理加速"]
---

# Parallel Language Models via Variational Decoding

提出PLM经变分界单次前向生成多token，1.3B模型质量持平自回归且推理加速2.3至5.7倍。

[阅读原文](https://arxiv.org/abs/2610.26693)

## 内容

arXiv:2610.26693v1 Announce Type: cross
Abstract: Autoregressive language models emit one token per forward pass. This causes high inference latency, in particular as models are scaled up for quality. In this paper, we introduce Parallel Language Models (PLMs), which generate mutually consistent tokens in one forward pass by routing dependencies through latent auxiliary variables. PLMs are trained using a variational bound that reduces to an autoregressive loss plus a parallel decoding loss. Empirically, PLMs are on a faster and better Pareto frontier than autoregressive and discrete diffusion baselines. Pretrained PLMs achieve near-autoregressive pretraining loss on model scales of 80M to 3B parameters, and speedup follows a power law in model size. When post-trained, our 1.3B model matches or exceeds an identically trained autoregressive model on math, coding, and instruction-following benchmarks, speeding up inference $2.3\text{-}5.7\times$. Together, we show that parallel generation can be trained from a single training objective at autoregressive quality. We will make our code available at https://github.com/mandt-lab/plm.
