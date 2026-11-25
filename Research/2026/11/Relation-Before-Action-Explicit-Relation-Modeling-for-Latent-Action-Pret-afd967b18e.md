---
title: "Relation Before Action: Explicit Relation Modeling for Latent Action Pretraining"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32226"
tags: ["RELACT", "隐动作预训练", "关系建模"]
---

# Relation Before Action: Explicit Relation Modeling for Latent Action Pretraining

RELACT先显式建模视觉转移关系再抽象为隐动作，导航与操作任务规划控制均有提升。

[阅读原文](https://arxiv.org/abs/2611.32226)

## 内容

arXiv:2611.32226v1 Announce Type: new
Abstract: Learning latent actions from unlabeled video sequences offers a promising way to acquire reusable action representations without relying on embodiment-specific control annotations. However, existing latent-action pretraining approaches commonly couple the modeling of visual transitions with action inference, directly mapping paired observations or derived transition cues into latent action codes. This formulation leaves two distinct tasks entangled: characterizing the relational structure of an observed transition and abstracting it into a compact action representation. We propose RELACT, a relation-first framework that explicitly separates transition relation modeling from predictive action abstraction. RELACT first constructs a structured relation representation $R$ that captures how visual elements and their interactions evolve across observations. It then infers a compact, state-conditioned stochastic latent action $U$, whose predictive effects are learned through action-conditioned latent dynamics. The resulting action representation can be grounded in native control spaces for model-based planning or used to supervise downstream embodied policies. Extensive experiments across in-domain and out-of-domain image-goal navigation, goal-conditioned manipulation, and downstream policy adaptation demonstrate improved predictive action representations and consistent gains in planning and control, supporting the effectiveness and generality of relation-first latent action pretraining.
