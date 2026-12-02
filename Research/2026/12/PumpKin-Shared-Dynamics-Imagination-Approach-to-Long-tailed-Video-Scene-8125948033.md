---
title: "PumpKin: Shared-Dynamics Imagination Approach to Long-tailed Video Scene Graph Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00182"
tags: ["PumpKin", "视频场景图", "长尾关系"]
---

# PumpKin: Shared-Dynamics Imagination Approach to Long-tailed Video Scene Graph Generation

PumpKin利用谓词间共享的演化规律为长尾关系补充想象状态，在PVSG等视频场景图数据集上提升尾部关系预测。

[阅读原文](https://arxiv.org/abs/2612.00182)

## 内容

arXiv:2612.00182v1 Announce Type: new
Abstract: Video scene graph generation learns evolving relationships from annotations with highly unequal predicate frequencies. Class balancing adjusts the influence of tail relations, but their few observations may still cover only a narrow range of interaction states. We investigate whether dynamical kinship, shared patterns of interaction-state evolution across predicates, can help supply some of this missing variation. A balanced-risk analysis separates class-prior correction from the estimation of within-relation losses. It also characterizes the mismatch introduced by imagined states and identifies when screening reduces contamination without excessively suppressing valid variation. This perspective motivates PumpKin, which uses dynamical kinship across predicates to supplement the few observed examples of a tail relation with plausible variations in how that relation unfolds. Predictive supplementation via imagined proposals (Pump) generates additional interaction states and screens them for compatibility before training. Kinship-guided inference nudging (Kin) draws on predictive kinship to refine relation predictions through bounded score corrections. Experiments on PVSG and SVG2-V under a supplied-track protocol show significantly improved temporal relation localization and frame-level prediction, with larger gains for tail relations.
