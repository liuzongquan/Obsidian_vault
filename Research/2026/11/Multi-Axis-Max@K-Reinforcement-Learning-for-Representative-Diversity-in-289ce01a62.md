---
title: "Multi-Axis Max@K Reinforcement Learning for Representative Diversity in Text-to-Image Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.14962"
tags: ["MultiMaxPO", "T2I多样性", "公平性"]
---

# Multi-Axis Max@K Reinforcement Learning for Representative Diversity in Text-to-Image Generation

提出多轴max@K强化学习后训练MultiMaxPO，提升文本生图模式覆盖与感知公平性。

[阅读原文](https://arxiv.org/abs/2607.14962)

## 内容

arXiv:2607.14962v4 Announce Type: replace-cross
Abstract: Text-to-image (T2I) models produce realistic, prompt-aligned images, but samples for the same prompt often cover only a few visually distinct modes. For person-centric prompts, this lack of diversity can reflect or amplify demographic skew. We formalize representative diversity as target-mode coverage: how well a set of samples covers predefined modes, such as colors or perceived-race categories. We then propose MultiMaxPO, a reinforcement learning post-training method that improves this coverage in diffusion T2I models by optimizing a multi-axis max@K objective. Given one score per mode for each sample, multi-axis max@K takes the maximum over samples for each mode and then sums these maxima. Because only the best sample counts for each mode, another high score on a mode that is already covered adds little, whereas covering a missing mode adds much more. The objective therefore favors sets whose samples cover different modes. We verify this effect on a synthetic Gaussian mixture and on Stable Diffusion 3.5 Medium with pixel-based color rewards, and then apply it to perceived-appearance fairness. On held-out prompts and under three automatic evaluators, MultiMaxPO improves the Fairness Score over the base model by 0.22-0.36 on Stable Diffusion 3.5 Medium and by 0.07-0.19 on FLUX.1-dev, outperforms matched RL baselines, and maintains image quality and text alignment. Code is available at https://github.com/KuOnoda/multi-axis-maxk.
