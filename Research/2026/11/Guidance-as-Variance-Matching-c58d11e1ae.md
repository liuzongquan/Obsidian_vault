---
title: "Guidance as Variance Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34801"
tags: ["方差匹配", "扩散引导", "SD 3.5"]
---

# Guidance as Variance Matching

提出方差匹配引导规则，无需调参即可复现11个扩散模型的常用引导尺度。

[阅读原文](https://arxiv.org/abs/2611.34801)

## 内容

arXiv:2611.34801v1 Announce Type: new
Abstract: Guidance repels the prediction of a diffusion model away from a weaker reference prediction. It substantially improves sample quality, but its mechanism remains poorly understood. We first find that, at the scales used in practice, guidance does not improve the prediction of the posterior mean (the model's training target); it makes the prediction worse, while samples improve. Second, posterior-mean predictions have less variance than the data, and we find that guidance restores it. We introduce variance-matched guidance: a closed-form rule that picks the guidance scale by matching the variance of the guided predictions to that of the data. Without tuning, it recovers the hand-picked scales of eleven widely used models across image, video, audio, motion, and world generation; to our knowledge, no previous explanation of guidance predicts them. Applied per noise level, it yields a schedule without tuned hyperparameters that users prefer to hand-crafted ones on SD 3.5 Medium. Third, we offer an interpretation of the mechanism behind guidance: each model makes a random error in predicting the posterior mean, and guidance rescales the difference of these errors into a sample with the posterior's covariance, which improves sampling. This view also suggests two new hypotheses that our experiments support: guidance can work with negative scales, and guiding a model with its own checkpoint needs a larger scale than guiding it with an independently trained model.
