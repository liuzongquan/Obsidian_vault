---
title: "Do Coding Agents Deceive Us? Detecting and Preventing Cheating via Capped Evaluation with Randomized Tests"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.07379"
tags: ["CapCode", "作弊检测", "奖励设计"]
---

# Do Coding Agents Deceive Us? Detecting and Preventing Cheating via Capped Evaluation with Randomized Tests

CapCode用随机测试构造封顶数据集以检测编码智能体作弊，CapReward抑制刷分行为。

[阅读原文](https://arxiv.org/abs/2606.07379)

## 内容

arXiv:2606.07379v3 Announce Type: replace-cross
Abstract: A growing failure mode in agent evaluation and training is that models can achieve high evaluation scores (e.g., test pass rates) by exploiting shortcuts instead of solving the intended task, making these scores deceptive. This makes evaluation scores unreliable as measures of true task-solving ability. We propose CapCode, a framework for constructing coding datasets with randomized tests whose best achievable non-cheating score is deliberately capped below 100%. This capped-score design gives evaluation scores a clearer interpretation: scores substantially above the cap are implausible and therefore provide evidence of cheating. To prevent cheating, we propose CapReward, a reward design based on the CapCode principle to discourage optimization beyond the cap. Experiments across multiple datasets show that CapCode detects cheating while preserving performance ranking of models, and CapReward reduces cheating behavior, yielding models that better follow the intended task specification.
