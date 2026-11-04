---
title: "CANDO: Conservative Action-Noise Directional Optimization for Residual Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04543"
tags: ["CANDO", "残差强化学习", "机器人控制"]
---

# CANDO: Conservative Action-Noise Directional Optimization for Residual Reinforcement Learning

在冻结生成策略上结合噪声空间方向优化与动作残差，达到91.4%最终成功率。

[阅读原文](https://arxiv.org/abs/2611.04543)

## 内容

arXiv:2611.04543v1 Announce Type: cross
Abstract: Pretrained generative policies provide strong behavior priors for robot control, but adapting them efficiently with online reinforcement learning remains difficult. A central challenge is how to improve a frozen generative policy without destroying the structure learned from offline demonstrations. Noise-space residual methods address this by modifying the policy's input noise, but existing noise-space methods typically regulate adaptation through fixed latent feasible regions, which may exclude valuable noise edits. In contrast, action-space residual methods are more sample-efficient, but their efficiency can still be further improved. We propose Conservative Noise Directional Optimization (CNDO), a noise-space residual RL method that improves a frozen generative policy by learning state- and noise-conditioned directions around Gaussian latent samples. CNDO removes predefined latent feasible regions and instead regulates noise-space adaptation through the soft conservative constraint, which consists of conservative value estimation and gated execution. We further introduce Conservative Action-Noise Directional Optimization (CANDO), which adds an action-space residual, combining structured latent-space improvement with local action correction. Experiments show that, once CNDO narrows the gap between noise-space and action-space residual learning, CANDO further improves over single-space optimization, achieving 76.1 NAUC and a 91.4% final success rate, surpassing the best single-space results by 6.6 NAUC and 4.1% success rate. More demos and info are available on https://cando-rl.github.io/.
