---
title: "RVPO: Risk-Sensitive Alignment via Variance Regularization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.05750"
tags: ["RVPO", "方差正则", "多目标RLHF"]
---

# RVPO: Risk-Sensitive Alignment via Variance Regularization

提出RVPO在优势聚合时惩罚奖励间方差，HealthBench上14B模型得分0.254，高于GDPO的0.207。

[阅读原文](https://arxiv.org/abs/2605.05750)

## 内容

arXiv:2605.05750v2 Announce Type: replace-cross
Abstract: Current critic-less RLHF methods aggregate multi-objective rewards via an arithmetic mean, leaving them vulnerable to constraint neglect: strong performance in one objective (e.g., correctness) can offset critical failures in others (e.g., safety or formatting). This can mask low-performing "bottleneck" rewards that are necessary for reliable multi-objective alignment. We propose Reward-Variance Policy Optimization (RVPO), a risk-sensitive framework that penalizes variance across rewards during advantage aggregation, and shifts the objective from "maximize sum" to "maximize consistency." Its SoftMin objective can be locally approximated by the mean reward minus an inter-objective variance penalty. We evaluate RVPO on rubric-based medical and scientific reasoning with up to 17 reward signals (Qwen2.5-3B/7B/14B) and on tool-calling with rule-based constraints (Qwen2.5-1.5B/3B). RVPO improves overall scores on HealthBench (0.254 vs. 0.207 for GDPO at 14B, averaged across five training seeds). RVPO also maintains competitive accuracy on GPQA-Diamond while reducing late-stage degradation observed in other multi-reward methods.
