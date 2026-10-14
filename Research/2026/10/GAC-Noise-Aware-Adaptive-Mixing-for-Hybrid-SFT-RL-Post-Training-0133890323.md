---
title: "GAC: Noise-Aware Adaptive Mixing for Hybrid SFT-RL Post-Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.26184"
tags: ["GAC", "SFT-RL混合", "噪声感知"]
---

# GAC: Noise-Aware Adaptive Mixing for Hybrid SFT-RL Post-Training

提出GAC噪声感知自适应混合控制器，用闭式权重平衡梯度噪声与SFT-RL分歧，在数学代码科学逻辑基准比HPT提升3.8分并减少KL漂移。

[阅读原文](https://arxiv.org/abs/2605.26184)

## 内容

arXiv:2605.26184v2 Announce Type: replace-cross
Abstract: Hybrid post-training combining supervised fine-tuning (SFT) and reinforcement learning (RL) is the standard paradigm for aligning large language models, yet fixed mixing schedules cannot adapt when the relative noise of the two signals evolves. We derive a noise-aware mixing weight mu\* by minimizing an MSE upper bound on the mixed stochastic gradient, yielding a closed-form that balances gradient noise variance and SFT-RL disagreement. Building on the token-wise reweighting of CHORD, the practical Guided Adaptive Controller (GAC) adds EMA smoothing, a schedule prior, and capped updates around this estimator, with all statistics estimated online from existing training tensors. The noise-aware controller alone outperforms the best rule-based controller by +3.0 percentage points on AMC; the full system reaches +3.8 points over HPT across math, code, science, and logic benchmarks, while reducing KL-drift area by 28% and large absolute mixing-weight changes by more than 70%, at less than 1% overhead. Gains grow with model size from 1.5B to 14B. Resources: Qwen3.5-4B compact-backbone release: https://huggingface.co/YueLinHu/GAC-Qwen3.5-4B; reference implementation: https://github.com/deepnovacore/GAC; GAC project page: https://deepnovacore.github.io/GAC/
