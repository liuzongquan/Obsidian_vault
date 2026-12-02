---
title: "Guiding Diffusion Language Models with Denoising Entropy"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.21336"
tags: ["去噪熵", "扩散语言模型", "解码顺序"]
---

# Guiding Diffusion Language Models with Denoising Entropy

提出去噪熵度量扩散语言模型生成路径不确定性，并用后验选择与实时引导提升推理和代码表现。

[阅读原文](https://arxiv.org/abs/2512.21336)

## 内容

arXiv:2512.21336v2 Announce Type: replace-cross
Abstract: Diffusion Language Models (DLMs) offer flexible, non-autoregressive generation, but this freedom introduces a challenge: final output quality is highly sensitive to the decoding order. We are the first to formalize this issue, attributing the variability in output quality to the cumulative predictive uncertainty along a generative path. To quantify this uncertainty, we introduce Denoising Entropy, a computable metric that serves as an internal signal for evaluating generative process. Leveraging this metric, we propose two algorithms designed to optimize the decoding path: a post-hoc selection method and a real-time guidance strategy. Experiments demonstrate that our entropy-guided methods significantly improve generation quality, consistently boosting accuracy on challenging reasoning, planning, and code benchmarks. Our work establishes Denoising Entropy as a principled tool for understanding and controlling generation, effectively turning the uncertainty in DLMs from a liability into a key advantage for discovering high-quality solutions.
