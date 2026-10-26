---
title: "SGF+: Decoupling Gradient Flows for Autoregressive Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.10429"
tags: ["SGF+", "自回归视频生成", "梯度解耦"]
---

# SGF+: Decoupling Gradient Flows for Autoregressive Video Generation

SGF+为上下文写入与去噪分配独立参数，仅用5秒片段训练即可连续生成最长24小时视频。

[阅读原文](https://arxiv.org/abs/2610.10429)

## 内容

arXiv:2610.10429v3 Announce Type: replace
Abstract: Autoregressive video generation requires denoising the current frames while writing their key-value representations as context for future predictions. However, these two roles typically share parameters, and we find that their gradients exhibit distinct patterns and systematic negative alignment, hindering the joint optimization of visual quality and temporal consistency. We introduce Self Gradient Forcing Plus (SGF+), which assigns separate parameters to context writing and denoising while preserving their interaction through causal attention. Both roles are jointly optimized using the original generation objective without auxiliary losses, with context writing supervised through its contribution to future predictions. This simple change improves visual quality and long-horizon consistency over the evaluated baselines in both framewise and chunkwise generation, without additional video training data or a longer training horizon. Trained on only 5s rollouts, SGF+ supports continuous generation for up to 24 hours without long-video fine-tuning. These results highlight role-specific parameterization as an effective design principle for high-quality autoregressive video generation and native long-horizon extrapolation.
