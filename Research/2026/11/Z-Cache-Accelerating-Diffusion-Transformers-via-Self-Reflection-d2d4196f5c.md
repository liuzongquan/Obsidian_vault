---
title: "Z-Cache: Accelerating Diffusion Transformers via Self-Reflection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01846"
tags: ["Z-Cache", "特征缓存", "扩散Transformer加速"]
---

# Z-Cache: Accelerating Diffusion Transformers via Self-Reflection

论文提出特征缓存方法Z-Cache，通过预测-全计算-重预测的自我反思机制，FLUX-dev文生图上实现6.22倍加速。

[阅读原文](https://arxiv.org/abs/2611.01846)

## 内容

arXiv:2611.01846v1 Announce Type: new
Abstract: Diffusion transformers have become the most powerful models for visual generation, but still suffer from massive computation costs. To solve this problem, feature caching has been proposed to cache the features of diffusion models in the previous computation steps and then reuse them in the following caching steps, which brings significant acceleration but also degradation in generation quality. To address this problem, this paper proposes Z-cache as a feature caching method that can maintain high-quality generation through self-reflection. Concretely, we observe that the error from feature caching tends to be sharply reduced after each full computation. Based on this observation, Z-Cache is designed to first predict the features in the future caching steps and then perform a full computation. After that, Z-Cache returns to the caching steps and re-predicts them based on the previous and the current computation steps, which brings correction in features. Experiments demonstrate that with Z-Cache, diffusion transformers achieve comparable generation quality to the original model but with faster inference speed, for instance, 6.22X acceleration on FLUX-dev for text-to-image generation. Our code is released on GitHub.
