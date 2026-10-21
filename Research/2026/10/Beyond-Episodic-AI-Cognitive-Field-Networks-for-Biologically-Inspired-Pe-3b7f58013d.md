---
title: "Beyond Episodic AI: Cognitive Field Networks for Biologically Inspired Persistent Cognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.16752"
tags: ["CFN", "持续认知", "循环Transformer"]
---

# Beyond Episodic AI: Cognitive Field Networks for Biologically Inspired Persistent Cognition

提出认知场网络CFN，让隐藏场跨计算周期再进入，研究持续内容相关内部状态。

[阅读原文](https://arxiv.org/abs/2609.16752)

## 内容

arXiv:2609.16752v3 Announce Type: replace
Abstract: Cognitive Field Theory describes cognition as memory-dressed collective dynamics, in which slow relaxation modes support a persistent cognitive field. By connecting non-Markovian memory dynamics to discrete recurrent state evolution through an extended state, we develop a Cognitive Field Network (CFN), a recurrent Transformer architecture with hidden-field re-entry, \( \Phi\_{n+1} = F\_\theta(X\_{n+1},\Phi\_n) \). Rather than prescribing an explicit memory operation, the CFN allows the full token-resolved hidden field to re-enter the next computational cycle. We find that learning organizes this pathway into a functional channel for persistent, content-dependent internal states, with temporal persistence systematically controlled by the recurrent training horizon. The learned dynamics generalize beyond this horizon: semantic continuation sustains the recurrent state without explicit answer replay, whereas unsupported states exhibit finite passive relaxation. Periodic re-exposure to relevant input renews the surviving field, producing an approximately stationary nonzero regime over extended recurrent trajectories. Unrelated-input and recurrence-off controls fail to reproduce this behavior, while near-paraphrased input produces weaker renewal, revealing the dependence of persistence on both field re-entry and input relevance. These findings connect memory-dressed field formation, input-driven reorganization, and recurrent state continuity within a unified dynamical framework. The CFN thus provides an experimentally controllable platform for studying persistent, history-dependent cognition without a separately prescribed memory system.
