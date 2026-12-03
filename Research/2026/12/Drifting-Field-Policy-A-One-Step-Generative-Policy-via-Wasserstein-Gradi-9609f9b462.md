---
title: "Drifting Field Policy: A One-Step Generative Policy via Wasserstein Gradient Flow"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.07727"
tags: ["DFP", "Wasserstein梯度流", "一步策略"]
---

# Drifting Field Policy: A One-Step Generative Policy via Wasserstein Gradient Flow

提出漂移场策略，以Wasserstein梯度流实现一步动作生成，在多个操作任务上超过ODE类策略。

[阅读原文](https://arxiv.org/abs/2605.07727)

## 内容

arXiv:2605.07727v2 Announce Type: replace-cross
Abstract: We propose Drifting Field Policy (DFP), a non-ODE one-step generative policy built on the drifting model paradigm. We frame the policy update as a reverse-KL Wasserstein-2 gradient flow toward a soft target policy, so that each DFP update corresponds to a gradient step in probability space. By construction, this gradient is decomposed into an ascent toward higher action-value regions and a score matching with the anchor policy as a trust region. We further derive a simple, tractable surrogate of the otherwise intractable update loss, akin to behavior cloning on top-K critic-selected actions. We find empirically that this mechanism uniquely benefits the drifting backbone owing to its non-ODE parameterization. With one-step action generation, DFP achieves state-of-the art performance on several manipulation tasks across Robomimic and OGBench, outperforming ODE-based policies.
