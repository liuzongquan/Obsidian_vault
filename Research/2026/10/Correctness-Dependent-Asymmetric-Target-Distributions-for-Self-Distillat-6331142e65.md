---
title: "Correctness-Dependent Asymmetric Target Distributions for Self-Distillation Policy Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25973"
tags: ["APSD", "自蒸馏", "策略优化"]
---

# Correctness-Dependent Asymmetric Target Distributions for Self-Distillation Policy Optimization

提出APSD，按正确性混合学生与自教师分布构造非对称目标，平均用2.6倍更少训练步数追平SDPO。

[阅读原文](https://arxiv.org/abs/2610.25973)

## 内容

arXiv:2610.25973v1 Announce Type: cross
Abstract: Self-distillation policy optimization provides dense token-level supervision for LLM post-training through feedback-conditioned self-teachers. However, directly matching the self-teacher can disrupt successful behaviors on correct rollouts while providing insufficient correction on incorrect ones. We propose Asymmetric Policy Optimization via Self-Distillation (APSD), which constructs correctness-dependent targets by mixing student and self-teacher distributions: interpolation preserves successful behaviors on correct rollouts, while extrapolation beyond the self-teacher strengthens correction on incorrect ones. We analyze APSD through divergence decomposition, reverse-KL barycentric geometry, and gradient analysis, highlighting the importance of gradient flow through student-dependent targets. Experiments under reinforcement learning with verifiable rewards and rich feedback show that APSD achieves strong overall performance against reinforcement-learning and self-distillation baselines and matches SDPO performance with 2.6x fewer training steps on average across Qwen3 model scales.
