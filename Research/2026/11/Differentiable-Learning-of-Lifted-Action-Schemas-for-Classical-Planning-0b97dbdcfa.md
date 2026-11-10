---
title: "Differentiable Learning of Lifted Action Schemas for Classical Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.13282"
tags: ["动作模式", "神经符号", "PDDL"]
---

# Differentiable Learning of Lifted Action Schemas for Classical Planning

提出从状态全观测但动作参数缺失的轨迹中学习提升动作模式的网络结构，在多个规划域恢复真值结构并测试噪声鲁棒性。

[阅读原文](https://arxiv.org/abs/2605.13282)

## 内容

arXiv:2605.13282v3 Announce Type: replace
Abstract: Classical planners can effectively solve very large deterministic MDPs represented in STRIPS or PDDL where states are sets of atoms over objects and relations, and lifted action schemas add or delete these atoms. This compact representation yields strong search heuristics and provides an ideal setting for structural generalization, since lifted relations and action schemas give rise to infinitely many domain instances. A central challenge is to learn these relations and action schemas from data, and recent approaches have addressed this problem using different types of observations. In this work, we develop a novel neural network architecture for learning action schemas from traces where states are fully observed but action arguments are unobserved. The problem is a simplification but an important step towards learning planning domains from sequences of images and action labels, and we aim to solve this simplification in a nearly perfect manner. The challenge lies in learning the action schemas while simultaneously identifying the action arguments from observed state changes. Our approach yields a robust differentiable component that can then be integrated into larger neuro-symbolic models. We evaluate the architecture on various planning domains, where the learned lifted action schemas must recover the ground-truth structure. Additionally, we report experiments on robustness to observation noise, on component ablations, and on a variation related to slot-based dynamics models.
