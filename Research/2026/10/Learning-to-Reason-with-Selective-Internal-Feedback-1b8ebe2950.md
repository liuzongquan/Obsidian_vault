---
title: "Learning to Reason with Selective Internal Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21392"
tags: ["SIF", "内部反馈", "强化学习"]
---

# Learning to Reason with Selective Internal Feedback

提出选择性内部反馈RL方法SIF，通过比较式奖励构造与筛选更新，在12个推理基准上平均准确率优于Intuitor最佳检查点4.71个百分点。

[阅读原文](https://arxiv.org/abs/2610.21392)

## 内容

arXiv:2610.21392v1 Announce Type: new
Abstract: Reinforcement learning from internal feedback can improve language models without ground-truth answers or external verifiers. However, confidence and correctness can diverge during training, and continued optimization of average self-certainty can increase confidence while degrading reasoning accuracy. We introduce SIF, a reinforcement learning method that combines comparative reward construction with selective policy updates. SIF compares ranked token-level self-certainty profiles across multiple windows and peers, assigning positive rewards only when both levels of voting provide sufficient support. Sample and group level filtering determines which responses contribute to policy optimization. Experiments on three backbones across 12 mathematical and scientific reasoning benchmarks show that SIF's final checkpoints achieve higher average accuracy than the best-validation checkpoints of Intuitor and Vigor, with a gain of 4.71 percentage points over Intuitor on Qwen2.5-Math-1.5B. Further analyses show better retention of accuracy during continued optimization, while test-time training experiments demonstrate sustained improvements with as few as four rollouts per prompt.
