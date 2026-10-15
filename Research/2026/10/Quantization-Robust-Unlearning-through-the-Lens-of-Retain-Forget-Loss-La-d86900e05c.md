---
title: "Quantization-Robust Unlearning through the Lens of Retain-Forget Loss Landscapes Interaction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.27355"
tags: ["量化鲁棒遗忘", "损失landscape", "MUSE"]
---

# Quantization-Robust Unlearning through the Lens of Retain-Forget Loss Landscapes Interaction

提出量化鲁棒的LLM遗忘框架，通过损失landscape曲率定位敏感权重，在MUSE与TOFU上更抗量化。

[阅读原文](https://arxiv.org/abs/2609.27355)

## 内容

arXiv:2609.27355v2 Announce Type: replace-cross
Abstract: Unlearning ensures LLM compliance by removing the influence of private or copyrighted training data. However, since LLM models typically undergo post-training compression, like quantization, in practical deployment, it has been observed that the unlearning effect can be substantially weakened, with the forgetting behavior degrading more severely than that of model utility. This paper proposes a quantization-robust unlearning framework that makes forgetting robust to quantization while maintaining overall model utility. We analyze this gap through the lens of loss landscape. Specifically, our analysis reveals a curvature-based criteria that pinpoints sensitive weights in the unlearned model that leads to both non-robust forgetting and reduced utility. We therefore propose sensitivity-guided noisy regularization, which is applied on the sensitive parameters to steer the model convergence towards a smoother minima of uniformly low forget and retain losses. Balancing unlearning and utility, we further propose forget-critical optimization, which updates only forget-critical layers, preserving most of the network to retain useful knowledge. Extensive experiments on the MUSE and TOFU benchmarks across multiple LLM unlearning algorithms show that our approach achieves substantially more quantization-resilient forgetting while maintaining utility. Code is available at https://github.com/jialuw0830/QRUnlearn.
