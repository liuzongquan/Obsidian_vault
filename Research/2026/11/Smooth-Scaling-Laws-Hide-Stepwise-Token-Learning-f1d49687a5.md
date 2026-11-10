---
title: "Smooth Scaling Laws Hide Stepwise Token Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 86
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.29858"
tags: ["token学习", "缩放定律", "训练加速"]
---

# Smooth Scaling Laws Hide Stepwise Token Learning

提出token级框架分解缩放定律，在超百次最高6B参数/300B token预训练中重构损失曲线，并使验证损失下降快11%。

[阅读原文](https://arxiv.org/abs/2606.29858)

## 内容

arXiv:2606.29858v3 Announce Type: replace
Abstract: Language model loss follows remarkably regular scaling laws over model and data size, yet it remains unclear why the aggregate loss should exhibit a power-law form. Existing explanations often attribute this regularity to a heavy-tailed spectrum of pattern difficulty in natural language, but this view has not been directly validated at token-level granularity in large-scale real-data training. We present a token-level framework that decomposes scaling laws into localized learning events of individual contextualized tokens. By fitting token loss trajectories with sigmoids, we show that token learning is concentrated in localized transitions, giving rise to a learning-time spectrum that dominates the scaling-law shape. Across more than one hundred pre-training runs on large and diverse real-language corpora with modern LLM architectures, scaling up to 6B parameters and 300B training tokens, the measured learning-time spectrum quantitatively reconstructs the validation loss derivative along the training-step $T$, data-scale $D$, and model-scale $M$ axes. We further show that the same signal is actionable: by reshaping the training distribution according to when tokens become learnable, we alter the optimization trajectory and achieve 11\% faster validation-loss reduction. These results provide direct empirical evidence that scaling laws are governed primarily by the distribution of token-level learning times, and that this distribution can be used not only to explain scaling behavior but also to improve training performance.
