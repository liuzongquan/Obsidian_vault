---
title: "TwoPass: Draft-Guided Few-Step Video Prediction for Robotic Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25553"
tags: ["TwoPass", "视频预测", "机器人操作"]
---

# TwoPass: Draft-Guided Few-Step Video Prediction for Robotic Manipulation

提出TwoPass自条件视频预测框架，草图复用迭代精化，仅4次函数评估即达SOTA。

[阅读原文](https://arxiv.org/abs/2611.25553)

## 内容

arXiv:2611.25553v1 Announce Type: new
Abstract: Action-conditioned video prediction lets robots anticipate the visual consequences of their actions for planning and policy evaluation. Existing predictors denoise each future from noise without using their own estimate of it, which limits the quality of the predicted future, in particular of the manipulated objects, and requires many network calls. We present TwoPass, a self-conditioned training-and-inference framework that keeps the standard flow-matching objective. Self-Generated Draft Training supplies a detached clean-video estimate from the shared network as conditioning at the same noisy state. A Refinement-Only Late Adapter applies a dedicated residual transformation when a draft is present. At inference, Draft-Reuse Iterative Refinement obtains both a solver update and the next draft from each velocity prediction, requiring as few as 4 function evaluations (NFE) per video chunk. Training samples discrete solver-query noise levels and updates the pretrained backbone. Extensive experiments on Bridge and Language Table show that TwoPass achieves state-of-the-art results with 4 NFE, far fewer than the 50-59 calls of existing predictors. Code: https://github.com/PlantPotatoOnMoon/TwoPass.
