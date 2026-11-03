---
title: "Agent4FreeFem: A Verification-Guided Framework for Autonomous Topology Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00803"
tags: ["Agent4FreeFem", "拓扑优化", "LLM代理"]
---

# Agent4FreeFem: A Verification-Guided Framework for Autonomous Topology Optimization

提出LLM驱动管道将自然语言问题转化为经运行时验证的拓扑优化结果，无需手动调试。

[阅读原文](https://arxiv.org/abs/2611.00803)

## 内容

arXiv:2611.00803v1 Announce Type: cross
Abstract: Topology optimization has become an indispensable design tool in the aerospace, automotive, and mechanical engineering industries. Yet bringing a new problem from its description to an optimized result remains slow, expert-dependent, and unreliable: the workflow spans many manually connected stages, each new problem requires solver code to be written and debugged manually, and such code often fails or yields incorrect results. We present Agent4FreeFem, a pipeline driven by a large language model that turns a natural-language problem description into a set of verified optimization results without manual solver-code development or debugging. The pipeline keeps the problem definition unmodified, localizes errors using independent sources of evidence, and completes constrained repairs automatically, thereby providing efficient end-to-end automation, autonomous execution, and verifiable results. We evaluated Agent4FreeFem on a suite of single-physics and coupled multiphysics problems. Every case passed runtime verification and finished within the repair budget of each stage.
