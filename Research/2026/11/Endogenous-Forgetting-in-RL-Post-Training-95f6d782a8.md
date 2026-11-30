---
title: "Endogenous Forgetting in RL Post-Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35529"
tags: ["内生遗忘", "RL后训练", "轨迹回放"]
---

# Endogenous Forgetting in RL Post-Training

研究RL后训练中的内生遗忘，发现成功轨迹回放可降低遗忘并提升解覆盖。

[阅读原文](https://arxiv.org/abs/2611.35529)

## 内容

arXiv:2611.35529v1 Announce Type: cross
Abstract: A central challenge in scaling reinforcement learning (RL) for LLM post-training is how models continue to learn new behaviors while preserving previously acquired ones. We study endogenous forgetting---where a model loses previously accessible behaviors due to non-stationarity that arises because the evolving model determines the effective data distribution---as a potential barrier to scaling on-policy RL. We first isolate endogenous forgetting via a controlled experiment: we collect successful traces from an RL run and show that supervised learning on these traces in temporal order leads to substantially more forgetting and lower solution coverage than training with a shuffled order. We then investigate successful-trajectory replay as a way to mitigate endogenous forgetting. Across multiple reasoning tasks and model families, replay reduces forgetting and prompt-level performance oscillations, achieves comparable or higher final pass@1, and substantially improves solution coverage relative to standard RL.
