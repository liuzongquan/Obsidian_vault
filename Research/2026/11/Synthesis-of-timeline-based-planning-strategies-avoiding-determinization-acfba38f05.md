---
title: "Synthesis of timeline-based planning strategies avoiding determinization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2507.17988"
tags: ["时间线规划", "自动机", "策略合成"]
---

# Synthesis of timeline-based planning strategies avoiding determinization

识别可绕过确定化、直接映射到确定性自动机的时间线规划片段，以合成规划策略。

[阅读原文](https://arxiv.org/abs/2507.17988)

## 内容

arXiv:2507.17988v3 Announce Type: replace
Abstract: Qualitative timeline-based planning models domains as sets of independent, but
interacting, components whose behaviors over time, the timelines, are governed
by sets of qualitative temporal constraints (ordering relations), called
synchronization rules.
Its plan-existence problem has been shown to be PSPACE-complete; in
particular, PSPACE-membership has been proved via reduction to the
nonemptiness problem for nondeterministic finite automata.
However, nondeterministic automata cannot be directly used to synthesize
planning strategies as a costly determinization step is needed.
In this paper, we identify a fragment of qualitative timeline-based planning
whose plan-existence problem can be directly mapped into the nonemptiness
problem of deterministic finite automata, which can then
synthesize strategies.
In addition, we identify a maximal subset of Allen's relations that fits into
such a deterministic fragment.
