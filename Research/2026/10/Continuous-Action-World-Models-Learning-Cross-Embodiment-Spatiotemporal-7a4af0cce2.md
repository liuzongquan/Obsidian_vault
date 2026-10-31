---
title: "Continuous-Action World Models: Learning Cross-Embodiment Spatiotemporal Dynamics Priors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40401"
tags: ["CoAWM", "跨具身", "世界模型"]
---

# Continuous-Action World Models: Learning Cross-Embodiment Spatiotemporal Dynamics Priors

提出CoAWM学习跨具身时空动力学先验，以共享潜函数空间支持不同频率的机器人动作生成。

[阅读原文](https://arxiv.org/abs/2610.40401)

## 内容

arXiv:2610.40401v1 Announce Type: cross
Abstract: We introduce Continuous-Action World Models (CoAWM), a framework for learning cross-embodiment spatiotemporal dynamics priors that support robot action generation across embodiments and execution frequencies. At its core is a shared latent function space that captures the spatial and temporal structure of robot actions. We learn this space through two stages. First, function pretraining brings trajectories from different embodiments and sampling frequencies into a common representation, learning shared dynamics priors through action reconstruction and consistency across temporal sampling views. By accommodating heterogeneous robot trajectories, this stage broadens the range of data sources available for pretraining and facilitates scaling to larger and more diverse datasets. Second, we connect the pretrained function space to a world-model backbone, enabling observations, language instructions, and the current robot state to condition the prediction of a latent action function. A single decoder takes any query time and returns the corresponding end-effector action. By separating shared dynamics priors from task-conditioned action selection and temporal sampling, our approach provides a unified foundation for transferring robot experience across embodiments and control frequencies.
