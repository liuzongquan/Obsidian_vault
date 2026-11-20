---
title: "Sage-Evolve-Preview:Adaptive Observation for Post-Training Self-Improvement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26132"
tags: ["AdaObs", "后训练", "自适应观测"]
---

# Sage-Evolve-Preview:Adaptive Observation for Post-Training Self-Improvement

提出自适应观测机制AdaObs，在固定锚点目标下动态调整诊断粒度与难度，将平均分从66.4提升至73.7。

[阅读原文](https://arxiv.org/abs/2611.26132)

## 内容

arXiv:2611.26132v1 Announce Type: new
Abstract: Post-training recursive self-improvement (RSI) iteratively improves a target capability, operationalized by a fixed anchor benchmark, through repeated intervention, training, and evaluation. Yet most loops use the anchor's aggregate score as their sole observation, so early gains give way to stalled progress and repetitive exploration. When this anchor-only feedback ceases to reveal actionable gaps, a plateau may reflect an exhausted observation rather than an exhausted capability. We introduce adaptive observation (AdaObs), an observation-side mechanism of harness evolution that keeps the anchor objective fixed while adapting the active observation. At a plateau, a controller refines diagnostic granularity, escalates difficulty, and adds related tasks; validated increments are fused back into training, while every checkpoint remains evaluated against the anchor. Across eight independently optimized anchors in long-context reading comprehension and instruction following, AdaObs raises the mean score from $66.4$ to $73.7$ under a matched data budget, outperforming FixedObs, the anchor-only baseline. The evolved harness further improves the seven-task average on the independent PostTrainBench across two agent backends. These results identify observation adaptation as a missing mechanism of harness evolution for sustaining post-training RSI.
