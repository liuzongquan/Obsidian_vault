---
title: "DiCALM: Converting Autoregressive Convolution-Attention Language Models into Discrete Diffusion Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33919"
tags: ["DiCALM", "扩散语言模型", "LFM2"]
---

# DiCALM: Converting Autoregressive Convolution-Attention Language Models into Discrete Diffusion Language Models

提出DiCALM将LFM2卷积-注意力自回归模型转为掩码扩散生成，350M和1.2B规模平均加速超1.4倍、最高1.79倍。

[阅读原文](https://arxiv.org/abs/2611.33919)

## 内容

arXiv:2611.33919v1 Announce Type: cross
Abstract: Existing methods for adapting autoregressive (AR) language models to diffusion generation focus mainly on full-attention architectures. More efficient hybrid architectures remain underexplored. We introduce DiCALM, a recipe for converting the hybrid convolution-attention models of the LFM2 family (LFM2 and LFM2.5) from AR to masked-diffusion generation. DiCALM progressively extends LFM2's causal gated convolution so that it captures local context in both directions. It combines this extension with a masking warm-up and joint AR--diffusion training. In controlled experiments, DiCALM performs comparably to the corresponding fine-tuned LFM2.5-based AR models and delivers consistent speedups over them at both the 350M and 1.2B scales: over 1.4x on average and up to 1.79x.
