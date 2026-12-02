---
title: "Looking Back to Forget: Self-Anchored Unlearning Along the Generation Trajectory of Diffusion Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02055"
tags: ["扩散语言模型", "机器遗忘", "SATU"]
---

# Looking Back to Forget: Self-Anchored Unlearning Along the Generation Trajectory of Diffusion Language Models

提出SATU面向掩码扩散语言模型的自锚生成轨迹遗忘，在TOFU与MUSE上接近重训练效果。

[阅读原文](https://arxiv.org/abs/2612.02055)

## 内容

arXiv:2612.02055v1 Announce Type: cross
Abstract: Masked diffusion large language models (dLLMs) have advanced rapidly and now perform competitively with autoregressive (AR) models. However, machine unlearning for dLLMs remains underexplored. Most existing unlearning methods are designed for AR models and may not transfer directly. We show that naively adapting gradient ascent (GA) and negative preference optimization (NPO) by replacing the intractable likelihood with its evidence lower bound (ELBO) fails to achieve selective forgetting. The model often collapses into empty outputs and then relearns the forget set together with the retain set. For NPO, this substitution also biases the likelihood ratio by the difference between the Jensen gaps of the model being unlearned and its reference. We remove this bias with Ordered NPO (NPO-Ord), which computes the ratio along a single order that mimics the generation trajectory, and find that it forgets more selectively. Building on these findings, we propose SATU (Self-Anchored Generation-Trajectory Unlearning), which aligns unlearning updates with the model's generation trajectory and uses the predictions of a frozen copy of the model on earlier, more heavily masked states as self-anchored target distributions. These distributions provide plausible alternative predictions that suppress the forgotten answers without requiring any external model. Experiments on TOFU and MUSE News with LLaDA and Dream show that the models unlearned by SATU perform close to models retrained without the forget set on both the forget and retain data.
