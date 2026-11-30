---
title: "Frechet Forcing: Training Long-Horizon Streaming World Models from Short Clips"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.25666"
tags: ["流式世界模型", "Frechet距离", "长时一致性"]
---

# Frechet Forcing: Training Long-Horizon Streaming World Models from Short Clips

提出Frechet Forcing后训练框架，仅用短片段训练即可在4000帧rollout保持一致性，晚期FVD大幅降低。

[阅读原文](https://arxiv.org/abs/2610.25666)

## 内容

arXiv:2610.25666v2 Announce Type: replace
Abstract: Streaming world models aim for open-ended autoregressive generation, yet are trained on finite-length videos. As rollouts extend beyond the training horizon, generated histories increasingly diverge from the training distribution, causing errors to accumulate and degrading scene consistency and instruction following. Existing approaches rely either on external generative teachers, whose own rollouts may exhibit similar drift, or on regression to temporally aligned ground-truth frames, unavailable beyond the observed video horizon. In this paper, we introduce Frechet Forcing, a post-training framework that mitigates this distribution shift using only finite training clips through teacher-free, distribution-level supervision. Rather than requiring temporally aligned future frames, it directly optimizes the deployed multi-step sampler by matching feature distributions with the Fr\'echet distance. Specifically, two complementary Fr\'echet objectives capture visual quality from different perspectives: context fidelity preserves consistency with the preceding scene, while reality matching aligns generated content with the feature distribution of real videos. Concurrently, an instruction-following objective further maintains action-conditioned controllability, even when conditioning on corrupted histories. Extensive experiments on LingBot-World 2.0 and MiniWorld demonstrate that Frechet Forcing enables models trained on just 381-frame clips to maintain high-fidelity generation and accurate instruction following over 4,000-frame rollouts. On DROID, it reduces late-horizon FVD from 2,013.3 to 72.5 while effectively preventing exposure collapse, demonstrating substantial improvements in long-horizon scene consistency and generation stability.
