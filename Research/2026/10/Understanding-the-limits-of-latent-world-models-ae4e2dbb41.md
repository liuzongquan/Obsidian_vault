---
title: "Understanding the limits of latent world models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37588"
tags: ["潜世界模型", "LRC指标", "等变性"]
---

# Understanding the limits of latent world models

提出潜rollout一致性指标，发现所研究的先进潜世界模型均未真正忠实建模环境动力学。

[阅读原文](https://arxiv.org/abs/2610.37588)

## 内容

arXiv:2610.37588v1 Announce Type: cross
Abstract: World models are widely proposed as core components for enabling agents to reason over long temporal and spatial horizons. Yet current evaluations often emphasize task performance while providing limited insight into whether learned world models acquire predictive latent dynamics that reflect the underlying structure of the environment. Here we introduce the concept of faithful latent world models as an equivariance condition between the environment's transition map and the learned latent dynamics. We propose latent rollout consistency (LRC) as a metric to evaluate action-conditioned latent prediction. Strikingly, we find that across the studied state of the art latent world models, none solves the task by actually faithfully modeling the dynamics of the environment.
