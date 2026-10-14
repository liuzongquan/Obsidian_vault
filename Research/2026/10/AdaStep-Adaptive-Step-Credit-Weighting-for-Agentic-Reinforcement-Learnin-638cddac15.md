---
title: "AdaStep: Adaptive Step Credit Weighting for Agentic Reinforcement Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.03223"
tags: ["AdaStep", "步级信用分配", "Agent RL"]
---

# AdaStep: Adaptive Step Credit Weighting for Agentic Reinforcement Learning

提出AdaStep，推导最优逐状态收缩系数自适应加权步级信用，在ALFWorld、WebShop、ScienceWorld上稳定提升。

[阅读原文](https://arxiv.org/abs/2610.03223)

## 内容

arXiv:2610.03223v2 Announce Type: replace-cross
Abstract: Long-horizon LLM agents are typically trained with sparse outcome rewards, making trajectory-level objectives too coarse to distinguish the contribution of individual decisions. Step-level credit assignment provides finer-grained supervision, but its estimates can be unreliable because observed returns also depend on subsequent actions, environment transitions, and trajectory length. We propose AdaStep, an Adaptive Step-credit weighting method that controls how strongly each group-derived local advantage modifies the trajectory-level signal. We formulate this weighting as a mean-squared-error estimation problem for the latent step advantage and, under an explicit conditional sampling assumption, derive an optimal per-state shrinkage coefficient. The coefficient admits a signal-to-total-variance interpretation: it preserves local credit when return variation is attributable to the selected action and suppresses it when variation is dominated by downstream randomness. AdaStep requires only lightweight scalar computation, with no critic, additional rollouts, or extra model inference. Experiments with three model backbones on ALFWorld, WebShop, and ScienceWorld show consistent improvements over baselines at low computational cost.
