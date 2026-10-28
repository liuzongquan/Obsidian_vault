---
title: "Scaling Reasoning Efficiently via Relaxed On-Policy Distillation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.11137"
tags: ["REOPOLD", "在线蒸馏", "采样效率"]
---

# Scaling Reasoning Efficiently via Relaxed On-Policy Distillation

提出REOPOLD放松式在线策略蒸馏，按token重分配教师反馈，采样效率最高提升12倍。

[阅读原文](https://arxiv.org/abs/2603.11137)

## 内容

arXiv:2603.11137v2 Announce Type: replace-cross
Abstract: On-policy distillation (OPD) is a promising approach for transferring reasoning capabilities to capacity-constrained models, yet sampled-token OPD often suffers from entropy collapse and negative transfer. We identify uniform credit allocation as a key bottleneck: existing objectives obtain dense teacher feedback on student-generated trajectories, but apply it uniformly across sampled tokens despite highly heterogeneous token-level signals. Most tokens carry redundant near-zero credit, while rare heavy-tailed negative credits can dominate updates and prematurely suppress plausible reasoning trajectories. We introduce REOPOLD (Relaxed On-Policy Distillation), a framework that relaxes this uniform assignment by controlling where teacher feedback is applied, how strongly it affects the update, and when the allocation rule changes during training. Across diverse reasoning tasks, REOPOLD improves sampled-token OPD over recent post-training baselines with up to 12x higher sample efficiency, and extends to cross-vocabulary distillation, self-distillation, and test-time scaling.
