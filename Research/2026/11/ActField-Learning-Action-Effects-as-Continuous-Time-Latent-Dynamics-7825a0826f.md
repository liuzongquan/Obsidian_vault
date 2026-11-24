---
title: "ActField: Learning Action Effects as Continuous-Time Latent Dynamics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30659"
tags: ["ActField", "JEPA", "连续时间"]
---

# ActField: Learning Action Effects as Continuous-Time Latent Dynamics

提出连续时间JEPA世界模型，用动作条件向量场建模潜在状态演化，在LIBERO、DROID和BEHAVIOR上提升。

[阅读原文](https://arxiv.org/abs/2611.30659)

## 内容

arXiv:2611.30659v1 Announce Type: new
Abstract: Learning how actions change visual states is essential for prediction and decision-making in embodied tasks. Existing action-conditioned JEPA world models typically predict future representations at discrete observation intervals, leaving the temporal evolution of action effects implicit. We introduce ActField, a continuous-time JEPA world model that explicitly models latent state evolution through an action-conditioned vector field integrated over physical time. ActField separates action-independent evolution from action-induced changes, with the latter modulated by the latent context. A reference-conditioned representation and multi-step dynamics loss further support accurate long-horizon prediction. Together, these components provide a structured and temporally continuous formulation for predicting action-conditioned visual dynamics. Experiments across LIBERO, DROID, and BEHAVIOR demonstrate improved visual prediction fidelity and more accurate action-induced motion prediction over existing world models. Further evaluations on simulated and real-world manipulation tasks demonstrate the utility of ActField in improving downstream policy planning through VLM-guided action selection.
