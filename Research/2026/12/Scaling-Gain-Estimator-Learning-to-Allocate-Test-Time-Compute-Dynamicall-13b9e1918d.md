---
title: "Scaling Gain Estimator: Learning to Allocate Test-Time Compute Dynamically for Vision-Language-Action Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02941"
tags: ["测试时扩展", "VLA", "增益估计"]
---

# Scaling Gain Estimator: Learning to Allocate Test-Time Compute Dynamically for Vision-Language-Action Models

提出Scaling Gain Estimator，用轻量线性模型判断哪些动作步值得启用测试时扩展。

[阅读原文](https://arxiv.org/abs/2612.02941)

## 内容

arXiv:2612.02941v1 Announce Type: cross
Abstract: Test-time scaling (TTS) improves the performance of vision-language-action (VLA) models by sampling multiple candidate actions and selecting the best one at each action step. However, applying TTS at every step introduces substantial computational overhead from both candidate generation and selection, significantly increasing task completion time. We observe that the effectiveness of TTS varies substantially between action steps, and applying TTS at certain steps can even reduce task success rates. Motivated by this observation, we propose the Scaling Gain Estimator (SGE), which learns "when to scale" by predicting the expected improvement in task success from applying TTS at the current step. SGE is a lightweight linear model built on the frozen VLA policy's representations. It is trained using only binary success/failure feedback from TTS rollouts, requiring neither expert demonstrations nor state resets. By selectively allocating additional computation only to steps where TTS is predicted to be beneficial, SGE improves both task success rates and execution efficiency over full-time TTS. We evaluate SGE in both simulation and real-world environments over multiple VLA policies and TTS strategies. Code and demo videos are available on our project page: https://yangchenchen-jin.github.io/SGE-page/
