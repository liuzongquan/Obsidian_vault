---
title: "Policy-Adaptive Credit Assignment for Spatial Reasoning with Verifiable Rewards"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26410"
tags: ["CALIPER", "空间推理", "过程奖励"]
---

# Policy-Adaptive Credit Assignment for Spatial Reasoning with Verifiable Rewards

论文提出CALIPER自适应过程奖励框架与SpatialTrace数据，用组内岭回归估计各阶段效用并动态调整奖励权重。

[阅读原文](https://arxiv.org/abs/2610.26410)

## 内容

arXiv:2610.26410v1 Announce Type: new
Abstract: Image-based spatial reasoning requires perception, decomposition, and inference, but the stage that limits accuracy can change during training. Answer-level rewards neither localize failures to individual stages nor provide discriminative group-relative feedback when all rollouts receive the same reward. Process supervision provides intermediate feedback, but fixed weights cannot adapt reward allocation to these changing bottlenecks. To address this gap, we propose CALIPER, an adaptive process-reward framework supported by SpatialTrace, a corpus of stage-decomposed spatial reasoning traces. CALIPER jointly estimates the associations between stage-wise reference coverage and answer correctness through within-group ridge regression, using these associations as utility proxies to gradually update reward weights. The resulting process reward supervises all rollout groups, including uniformly failing ones. Because utility estimates can become unreliable when answer-discriminative groups are scarce, a closed-loop harness monitors estimator reliability and validation performance to guide checkpoint rollback, rollout diversification, and early stopping. Extensive experiments across eight benchmarks and three backbones show that CALIPER achieves the highest mean under both one-shot and harness training, with consistent gains over fixed allocation across RL optimizers. Further analyses confirm the benefits of adaptive reward allocation and harness control, with favorable scaling in model/data size.
