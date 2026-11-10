---
title: "Next Forcing: World Action Modeling with Multi-Chunk Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.11187"
tags: ["Next Forcing", "世界动作模型", "多块预测"]
---

# Next Forcing: World Action Modeling with Multi-Chunk Prediction

提出Next Forcing多块预测框架，加速世界动作模型训练与推理并提升精度。

[阅读原文](https://arxiv.org/abs/2606.11187)

## 内容

arXiv:2606.11187v2 Announce Type: replace
Abstract: Autoregressive video generation has emerged as a powerful paradigm for World Action Models (WAMs). However, existing approaches suffer from slow training convergence and limited converged accuracy, particularly at high frame rates, as the training supervision is confined to the current chunk without explicit signals about future dynamics; they also suffer from slow inference due to iterative video denoising. In this paper, we present Next Forcing, a multi-chunk prediction (MCP) framework for world action modeling that enables faster training, higher accuracy, and accelerated inference. Inspired by multi-token prediction in large language models, Next Forcing introduces an MCP training objective that augments the main model with lightweight auxiliary MCP modules to simultaneously denoise video chunks at multiple future temporal horizons (next$^1$, next$^2$, next$^3$ chunks). These MCP modules form a causal chain across prediction depths, where intermediate features fused from multiple layers of the main model are leveraged to predict future dynamics, allowing near-future predictions to inform farther-future ones and providing dense multi-scale temporal supervision back to the main model. During training, the MCP modules significantly accelerate convergence and improve converged accuracy, especially at high frame rates: at 50 fps, Next Forcing achieves a 93.1% relative improvement over LingBot-VA at 5k training steps and 2.3$\times$ faster convergence, and establishes new state-of-the-art results on the RoboTwin benchmark (94.1/93.5% on Clean/Random). At inference, the MCP modules can be retained to predict the next video chunk in parallel with the current one, achieving 2$\times$ inference acceleration. Beyond World Action Models, Next Forcing also improves physical-law adherence on PhyWorld and reduces FVD by over 50\% in action-free general video pretraining.
