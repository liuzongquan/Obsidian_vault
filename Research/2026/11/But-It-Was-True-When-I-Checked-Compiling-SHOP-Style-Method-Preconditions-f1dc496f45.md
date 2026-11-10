---
title: "But It Was True When I Checked: Compiling SHOP-Style Method Preconditions into Partially-Ordered HTN Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11055"
tags: ["HTN规划", "方法前置条件", "部分序编译"]
---

# But It Was True When I Checked: Compiling SHOP-Style Method Preconditions into Partially-Ordered HTN Planning

给出将SHOP式方法前置条件语义编译为部分序HTN规划的方案，仅需两个额外事实，解决长期开放问题。

[阅读原文](https://arxiv.org/abs/2611.11055)

## 内容

arXiv:2611.11055v1 Announce Type: new
Abstract: Method preconditions specify when a method may be applied in hierarchical task network (HTN) planning, but their meaning differs under two established semantics. The SHOP planners, like the classical HTN formalism of Erol, Hendler and Nau, require the precondition to hold immediately before the method's first action. HDDL, the input language of the International Planning Competition's HTN track, instead introduces an auxiliary action to check it; under partial order, unrelated actions may invalidate the precondition before the method starts. HDDL's designers adopted this weaker semantics because the first-action reading could not easily be compiled. Subsequent work has repeatedly identified its compilation under partial order as an open question, with existing transformations limited to total order. We give a compilation of the first-action semantics into standard partially ordered HTN planning without method preconditions using only two additional facts, thereby resolving a longstanding question in the HTN planning community.
