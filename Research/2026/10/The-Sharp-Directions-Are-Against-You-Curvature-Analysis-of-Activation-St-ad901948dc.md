---
title: "The Sharp Directions Are Against You: Curvature Analysis of Activation Steering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16084"
tags: ["激活引导", "曲率分析", "Sharp移除"]
---

# The Sharp Directions Are Against You: Curvature Analysis of Activation Steering

提出Steering Hessian分析激活引导脆弱性，移除sharp方向显著降低曲率并优于标准CAA。

[阅读原文](https://arxiv.org/abs/2610.16084)

## 内容

arXiv:2610.16084v1 Announce Type: new
Abstract: Activation steering adds a vector to a language model's internal representations at inference time. It is a lightweight alternative to fine-tuning for behavioral control. The standard construction, contrastive activation addition (CAA), is fragile, as on many inputs it shifts behavior in the wrong direction. To explain this fragility, we first study the geometry of the steering vector. We introduce steering Hessian, the matrix of second order derivative of the model's behavioral loss with respect to the steering vector. It captures the output behavior response sensitivity of the model under small perturbations of the steering vector along each direction. Its top eigenvectors are sharp directions: tiny perturbations along them can cause large, erratic, input-dependent behavioral swings. Bottom eigenvectors are flat directions: behavior is robust along them. Removing the sharp component of a steering vector approximately preserves its direction and magnitude (cosine > 0.974, norm reduction < 3% for typical settings) while reducing the vector's directional curvature by up to 12x (median 4x across 36 conditions). We evaluate on three model families (Qwen2.5-7B, Llama-3.1-8B, Mistral-7B), with four behavioral tasks, and 36 token-level conditions. Steering along sharp directions reverses the intended behavior in every condition tested, with anti-steer rates of 53-100%. Sharp directions account for only 1-5% of the CAA vector's squared norm. However, they drive a disproportionate share of the gap between the steered and unsteered next-token distributions during autoregressive generation. We term this one-line correction as sharp removal; it outperforms standard CAA in open-ended generation across all 25 conditions tested. A jailbreaking experiment further shows that sharp directions act as noise rather than signal: they disrupt coherent behavioral control regardless of steering polarity.
