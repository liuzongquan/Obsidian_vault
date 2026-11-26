---
title: "Self-Distilling Future Video Representations for World Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.30320"
tags: ["FRED", "世界动作模型", "自蒸馏"]
---

# Self-Distilling Future Video Representations for World Action Models

用自蒸馏让世界动作模型从噪声单步预测未来视频表征，并以历史观测提供时序上下文，人类视频到机器人技能迁移成功率达50%。

[阅读原文](https://arxiv.org/abs/2610.30320)

## 内容

arXiv:2610.30320v3 Announce Type: replace-cross
Abstract: World Action Models (WAMs) have emerged as a promising approach to learning generalist robot policies using rich spatiotemporal priors from pre-trained video diffusion models. A recent line of WAMs improves inference efficiency by conditioning a separate action decoder on intermediate future video representations extracted from a single denoising step, avoiding costly iterative denoising required for video generation. This design makes action prediction depend directly on the quality of these future representations. In this paper, we introduce Future REpresentation learning via self-Distillation with temporal context (FRED), a framework that trains WAMs to improve the quality of future video representations from noise in a single denoising step. Specifically, FRED uses self-distillation to predict future representations from noise, using representations extracted from ground-truth future observations as targets. We further condition the video model on historical observations, providing temporal context for predicting future representations better. Across diverse real-world manipulation scenarios, FRED consistently outperforms competing WAMs. It achieves particularly large gains on long-horizon and out-of-domain tasks under zero-shot environment generalization, and substantially improves human-to-robot skill transfer, reaching 50.0% task success on tasks absent from robot training data and demonstrated only in human videos, compared with 10.7% for the best competing WAM.
