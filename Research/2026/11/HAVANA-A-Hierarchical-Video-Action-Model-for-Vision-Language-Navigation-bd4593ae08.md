---
title: "HAVANA: A Hierarchical Video-Action Model for Vision-Language Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.24122"
tags: ["HAVANA", "视觉语言导航", "双系统"]
---

# HAVANA: A Hierarchical Video-Action Model for Vision-Language Navigation

HAVANA用慢系统生成语言条件潜在计划、快系统输出局部轨迹，OmniNavBench达SOTA。

[阅读原文](https://arxiv.org/abs/2610.24122)

## 内容

arXiv:2610.24122v3 Announce Type: replace
Abstract: Vision-Language Navigation (VLN) requires long-horizon instruction-consistent planning and short-horizon path planning grounded in the currently observed geometry. Anticipating how future observations evolve along the instructed route provides predictive guidance beyond the current field of view, motivating video-action models (VAMs) that learn representations of future visual states. However, many existing VAMs couple future visual prediction with action generation during inference, despite their distinct temporal requirements: instruction-conditioned route guidance can be reused across multiple control steps, whereas local trajectories must continuously adapt to fresh observations. To bridge this gap, we introduce HAVANA, a dual-system VAM that decouples predictive reasoning from reactive local planning. A slow system produces a compact language-conditioned latent plan from observation history, while a fast system combines the latest plan with the current observation to generate local trajectories. Their asynchronous execution enables rapid adaptation without repeated future prediction, and no future video is generated during inference. Experiments on OmniNavBench demonstrate state-of-the-art navigation performance over prior baselines, while zero-shot real-world deployments further show robust generalization to unseen environments.
