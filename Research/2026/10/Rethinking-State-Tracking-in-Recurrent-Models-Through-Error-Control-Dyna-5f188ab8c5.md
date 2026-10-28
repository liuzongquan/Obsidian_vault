---
title: "Rethinking State Tracking in Recurrent Models Through Error Control Dynamics"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.07755"
tags: ["状态跟踪", "误差控制", "仿射循环网络"]
---

# Rethinking State Tracking in Recurrent Models Through Error Control Dynamics

从误差控制动态分析循环模型状态跟踪，证明仿射循环网络无法纠正状态分离子空间误差。

[阅读原文](https://arxiv.org/abs/2605.07755)

## 内容

arXiv:2605.07755v2 Announce Type: replace-cross
Abstract: The theory of state tracking in recurrent architectures has predominantly focused on expressive capacity: whether a fixed architecture can theoretically realize a set of symbolic transition rules. We argue that equally important is error control, the dynamics governing hidden-state drift along the directions that distinguish symbolic states. We prove that affine recurrent networks, a class of models encompassing State-Space Models and Linear Attention, cannot correct errors along state-separating subspaces once they preserve state representations. Consequently, practical affine trackers do not learn robust state tracking; rather, they learn finite-horizon solutions governed by accumulated state-relevant error. We characterize the mechanics of this failure, showing that tracking remains readable only while the accumulating within-class spread remains small relative to the between-class separation. We demonstrate empirically on group state-tracking tasks that this breakdown is predictable: tracking collapses when the distinguishability ratio crosses the readability threshold. Across trained models, the point of this crossing predicts the horizon at which downstream accuracy fails. These results establish that robust state tracking is determined not only by an architecture's theoretical expressivity but crucially by its error control.
