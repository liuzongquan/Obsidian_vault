---
title: "Unlearning at the Starting Line: Adversarial Noise Unlearning for One-Step Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41004"
tags: ["概念遗忘", "扩散模型", "初始噪声"]
---

# Unlearning at the Starting Line: Adversarial Noise Unlearning for One-Step Diffusion Models

提出奖励引导的初始噪声优化，对五种遗忘方法平均提升32.66%遗忘效果。

[阅读原文](https://arxiv.org/abs/2611.41004)

## 内容

arXiv:2611.41004v2 Announce Type: replace
Abstract: Concept unlearning in text-to-image (T2I) diffusion models aims to suppress undesirable concepts while preserving the generation of unrelated content. However, recent studies have revealed that the effectiveness of existing unlearning methods can depend on the initial Gaussian noise, allowing supposedly forgotten concepts to re-emerge under different initializations. Motivated by this vulnerability and inspired by adversarial training, we propose a reward-guided initial-noise optimization approach to adversarially unlearn target concepts. Our method identifies optimized initializations for target-concept prompts and incorporates them into the forgetting process, guiding model updates toward more effective concept erasure. We evaluate our approach across five unlearning methods on SD-Turbo and SDXL-Turbo, covering explicit content, artistic styles, and objects. Experimental results demonstrate an average relative improvement of 32.66% in forgetting effectiveness across these three settings, while maintaining comparable generation capabilities on unrelated content.
