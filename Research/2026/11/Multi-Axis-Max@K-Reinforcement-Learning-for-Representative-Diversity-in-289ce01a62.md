---
title: "Multi-Axis Max@K Reinforcement Learning for Representative Diversity in Text-to-Image Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.14962"
tags: ["MultiMaxPO", "多样性", "文生图公平"]
---

# Multi-Axis Max@K Reinforcement Learning for Representative Diversity in Text-to-Image Generation

提出多轴max@K强化学习后训练提升文生图模式覆盖，SD3.5 Medium公平性分数提升0.22-0.36。

[阅读原文](https://arxiv.org/abs/2607.14962)

## 内容

arXiv:2607.14962v3 Announce Type: replace-cross
Abstract: Text-to-image (T2I) models produce realistic, prompt-aligned images, but samples for the same prompt often cover only a few visually distinct modes. For person-centric prompts, this lack of diversity can reflect or amplify demographic skew. We formalize representative diversity as target-mode coverage: how well a set of samples covers predefined modes, such as colors or perceived-race categories. We then propose MultiMaxPO, a reinforcement learning post-training method that improves this coverage in diffusion T2I models by optimizing a multi-axis max@K objective. Given one score per mode for each sample, multi-axis max@K takes the maximum over samples for each mode and then sums these maxima. A sample therefore receives credit for a mode only when it raises that mode's maximum, so different samples are rewarded for different modes. We verify this credit assignment on a synthetic Gaussian mixture and on Stable Diffusion 3.5 Medium with pixel-based color rewards, and then apply it to perceived-appearance fairness. On held-out prompts and under three automatic evaluators, MultiMaxPO improves the Fairness Score over the base model by 0.22-0.36 on Stable Diffusion 3.5 Medium and by 0.07-0.19 on FLUX.1-dev, outperforms matched RL baselines, and maintains image quality and text alignment. Code is available at https://github.com/KuOnoda/multi-axis-maxk.
