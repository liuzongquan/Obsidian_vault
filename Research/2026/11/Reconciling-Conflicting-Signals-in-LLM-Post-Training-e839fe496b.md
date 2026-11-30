---
title: "Reconciling Conflicting Signals in LLM Post-Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37385"
tags: ["MOPA", "后训练", "多信号融合"]
---

# Reconciling Conflicting Signals in LLM Post-Training

MOPA将验证器结果、token级偏差与教师适配信号映射为统一概率做贝叶斯融合，改善数学与代码推理后训练效果。

[阅读原文](https://arxiv.org/abs/2611.37385)

## 内容

arXiv:2611.37385v1 Announce Type: cross
Abstract: Training a language model on its own responses can exploit three complementary signals: a response-level verifier outcome, a token-level teacher-student discrepancy, and a teacher-adaptation signal induced by post-training. However, these signals differ in scale and can prescribe conflicting update directions, making their joint integration challenging. We introduce MOPA (Multi-Signal Optimization with Probabilistic Advantage), the first three-signal fusion framework. MOPA maps each raw signal to a comparable probability of the true advantage being positive. Joint Bayesian inference from all observed signals then yields a posterior mean direction that serves as the surrogate advantage. The resulting fusion behavior interpolates between majority voting and weighted linear aggregation. This flexibility mitigates scale dominance while preserving signal strength for conflict resolution. Experiments on mathematical and code reasoning show that MOPA improves teacher-normalized aggregate performance over strong on-policy distillation baselines across same-size, size-mismatched, and multi-teacher settings.
