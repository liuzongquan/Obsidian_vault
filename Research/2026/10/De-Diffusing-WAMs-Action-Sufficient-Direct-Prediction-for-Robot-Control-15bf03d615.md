---
title: "De-Diffusing WAMs: Action-Sufficient Direct Prediction for Robot Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28122"
tags: ["DirectWAM", "机器人控制", "单步预测"]
---

# De-Diffusing WAMs: Action-Sufficient Direct Prediction for Robot Control

提出DirectWAM，通过动作充分蒸馏将视频与动作专家转为单步预测器，保留未来到动作级联，LIBERO四套件平均成功率97.1%，RoboTwin 2.0达85.4%，推理延迟降低28倍。

[阅读原文](https://arxiv.org/abs/2610.28122)

## 内容

arXiv:2610.28122v1 Announce Type: cross
Abstract: Cascade world-action models (WAMs) use predicted visual futures to condition robot actions, but inherit costly iterative inference from diffusion-pretrained experts. We ask what a single-step predicted future must preserve to support accurate single-step action prediction. In the evaluated WAM, resampling video noise has little effect on downstream actions, yet naively truncating both streams to one step substantially reduces task success. Video-space supervision only partially closes this gap, and a local sensitivity analysis shows that vision prediction errors have highly unequal consequences for action accuracy. These findings motivate DirectWAM, which converts pretrained video and action experts into single-step predictors without stochastic sampling through action-sufficient distillation, while retaining the explicit future-to-action cascade. After learning a one-step action model, we train the future predictor by decoding actions from its own predicted futures and backpropagating demonstration action error through the expert, with an optional future-latent reconstruction loss. The resulting objective evaluates the student-generated future through its downstream control consequences rather than relying on representation matching alone. DirectWAM achieves 97.1% average success across four LIBERO suites and 85.4% on RoboTwin 2.0, outperforming Flash-WAM at the same one-evaluation-per-stream budget. This advantage has also extended to three real-world tasks that we designed. Compared with the full iterative teacher, it reduces inference latency by $28.0\times$.
