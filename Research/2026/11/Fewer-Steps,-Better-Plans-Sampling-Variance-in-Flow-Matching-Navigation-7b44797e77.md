---
title: "Fewer Steps, Better Plans: Sampling Variance in Flow-Matching Navigation World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36153"
tags: ["MatNWM", "流匹配", "导航世界模型"]
---

# Fewer Steps, Better Plans: Sampling Variance in Flow-Matching Navigation World Models

论文比较导航世界模型生成与规划的不对称需求，发现少步欧拉积分单独即可让49-NFE规划快11.6倍且精度无损。

[阅读原文](https://arxiv.org/abs/2611.36153)

## 内容

arXiv:2611.36153v1 Announce Type: new
Abstract: Navigation world models use one backbone and one dense multi-step sampler both to generate future frames and to rank candidate plans. We ask whether planning needs the capacity and integration accuracy that generation does. To answer this within one training run, we train MatNWM, whose feed-forward layers nest four granularities, alongside an identically trained monolithic baseline. Using MatNWM as a controlled probe, we find that the two tasks have asymmetric demands. Visual realism requires full granularity and many neural function evaluations (NFEs). In contrast, planning ranks candidates by expected outcome, meaning low-variance cost estimates are required rather than sharp samples. We trace this difference to the optimizer's curse: selecting the best of many noisy single-rollout scores rewards favorable noise. While a single NFE collapses to the conditional mean and distorts sharp turns, we show that averaging two 2-NFE rollouts balances both effects, and coarse Euler integration provides stable cost estimates without retraining. To this end, few-step Euler alone makes 49-NFE planning $11.6\times$ faster with no loss in accuracy. Utilizing MatNWM's smallest granularity further raises this speedup to $15.4\times$, while realistic future predictions can still be generated with MatNWM at full granularity. We plan to release the model weights and source code.
