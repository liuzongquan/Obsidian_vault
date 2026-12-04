---
title: "The True Teacher Is Data: Matching Diffusion Rollouts to Data Distributions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05783"
tags: ["DaRo", "扩散后训练", "分布匹配"]
---

# The True Teacher Is Data: Matching Diffusion Rollouts to Data Distributions

提出DaRo仅用目标图像构造rollout分布走廊，匹配扩散采样状态分布，提升图像质量与多样性。

[阅读原文](https://arxiv.org/abs/2612.05783)

## 内容

arXiv:2612.05783v1 Announce Type: new
Abstract: Diffusion post-training typically relies on teacher scores or intermediate predictions, which are inaccessible for black-box generators and constrain the student to the teacher's distribution. Direct fine-tuning supervises forward-noised data, leaving the model's sampling states unsupervised. We propose Data-aligned Rollout Distribution Matching (DaRo), with supervision signals derived solely from target images. DaRo constructs a distribution corridor by matching rollout-state distributions at each step to those of target images noised to the same level. It measures energy distance between token feature distributions from a frozen visual encoder to encourage mode coverage. Each loss updates only the step that produced the corresponding state, avoiding backpropagation through the full rollout. Across Qwen-Image, Z-Image and HunyuanImage-3.0, DaRo consistently improves image quality over teacher-based and reward-based post-training baselines, shifts the output distribution toward the target data, and preserves substantially more sample diversity than existing few-step models. The code and project page are available at: https://baojudezeze.github.io/DaRo/
