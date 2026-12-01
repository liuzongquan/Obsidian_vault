---
title: "Reconciling Conflicting Signals in LLM Post-Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37385"
tags: ["MOPA", "多信号融合", "后训练"]
---

# Reconciling Conflicting Signals in LLM Post-Training

[阅读原文](https://arxiv.org/abs/2611.37385)

## 内容

arXiv:2611.37385v2 Announce Type: replace-cross
Abstract: Training a language model on its own responses can exploit three complementary signals: a response-level verifier outcome, a token-level teacher-student discrepancy, and a teacher-adaptation signal induced by post-training. However, these signals differ in scale and can prescribe conflicting update directions, making their joint integration challenging. We introduce MOPA (Multi-Signal Optimization with Probabilistic Advantage), the first three-signal fusion framework. MOPA maps each raw signal to a comparable probability of the true advantage being positive. Joint Bayesian inference from all observed signals then yields a posterior mean direction that serves as the surrogate advantage. The resulting fusion behavior interpolates between majority voting and weighted linear aggregation. This flexibility mitigates scale dominance while preserving signal strength for conflict resolution. Experiments on mathematical and code reasoning show that MOPA improves teacher-normalized aggregate performance over strong on-policy distillation baselines across same-size, size-mismatched, and multi-teacher settings.
