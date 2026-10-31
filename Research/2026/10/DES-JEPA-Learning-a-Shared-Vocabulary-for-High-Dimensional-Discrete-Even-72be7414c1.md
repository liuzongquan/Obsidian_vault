---
title: "DES-JEPA: Learning a Shared Vocabulary for High-Dimensional Discrete Event Sequences"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38445"
tags: ["DES-JEPA", "离散事件序列", "共享词表"]
---

# DES-JEPA: Learning a Shared Vocabulary for High-Dimensional Discrete Event Sequences

DES-JEPA从词汇不对齐的合成随机过程学习共享离散词表，DES-PFN复用该词表做零样本下一事件预测。

[阅读原文](https://arxiv.org/abs/2610.38445)

## 内容

arXiv:2610.38445v1 Announce Type: new
Abstract: Temporal foundation models such as Chronos and TimesFM generalize across domains through a shared numerical observation space. In contrast, discrete event sequences (DESs), including operational event logs or patient clinical-event trajectories, have domain-specific event vocabularies whose labels lack a consistent correspondence across domains. Beyond this lack of consistency, the number of distinct events in real-world settings is high enough to challenge both classical temporal point process modeling and current in-context foundation inference models such as FIM-PP. Critically, current foundation models for DESs are limited to a small, fixed number of event types, restricting their applicability to realistic, high-dimensional event streams. To address this, we propose two complementary modules: (i) DES-JEPA, a joint-embedding predictive architecture that learns a shared discrete vocabulary from synthetic stochastic processes with unaligned event vocabularies; and (ii) DES-PFN, a discrete event sequence prior-fitted network that reuses the learned vocabulary for in-context next-event prediction. Without task-specific fine-tuning, this framework achieves competitive zero-shot performance on eight unseen real-world datasets and scales up to 700 distinct event types.
