---
title: "C-PHAST: Compositional Port-Hamiltonian World Models for Structured Dynamics Transfer"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03677"
tags: ["C-PHAST", "世界模型", "动力学迁移"]
---

# C-PHAST: Compositional Port-Hamiltonian World Models for Structured Dynamics Transfer

提出C-PHAST组合端口哈密顿世界模型，支持结构变化后的零样本动力学迁移。

[阅读原文](https://arxiv.org/abs/2612.03677)

## 内容

arXiv:2612.03677v1 Announce Type: cross
Abstract: Predicting how a physical system behaves after a structural change, such as wiring a new generator into a power grid or reusing a leg model on another robot, is hard because the proposed configuration has no training data and testing it directly risks failure. We introduce C-PHAST, a compositional port-Hamiltonian world model that separates how components store and dissipate energy from how they interact. Repeated components share one learned local law, while power-preserving interconnections assemble them into new configurations without retraining and infer hidden starting states from partial measurement histories. For known linear systems, we establish when one component's damping drains energy from another and when an existing sensor improves estimation of a hidden state elsewhere. We also derive error margins under which predictions certify which of two proposed configurations scores better. Across microgrid reconfiguration, partial-sensing forecasting, and zero-shot quadruped transfer, C-PHAST outperforms compositional and black-box baselines. On real Boston Dynamics Spot recordings, a compact composed model matches far larger unconstrained world models on battery-cost movement selection. Probing those exact trained models without refitting exposes what trajectory replay conceals. Unconstrained baselines fit gait correlations and break under direct torque, coasting, or payload changes, whereas C-PHAST learns causal mechanics that stay passive, equivariant, and physically editable without retraining.
