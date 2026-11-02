---
title: "LegoSR: A Unified Framework for Self-improving Agent-Guided Scientific Discovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.33465"
tags: ["LegoSR", "符号回归", "方程发现"]
---

# LegoSR: A Unified Framework for Self-improving Agent-Guided Scientific Discovery

LegoSR统一七种方程发现求解器接口与评估，LegoSR Agent按求解器知识和历史经验调度，噪声PDE基准上比通用智能体高29个百分点。

[阅读原文](https://arxiv.org/abs/2610.33465)

## 内容

arXiv:2610.33465v2 Announce Type: replace
Abstract: Equation discovery solvers often use different data interfaces, equation representations and evaluation criteria, making their results hard to compare. We present LegoSR, a unified framework for algebraic symbolic regression and differential equation discovery. LegoSR integrates seven solvers through a common equation representation and evaluation process, and supports searches constrained by partially known equations. Researchers can run solvers directly or use LegoSR Agent, which selects solvers and adapts searches using solver knowledge, intermediate results and lessons from past tasks. On noisy ordinary and partial differential equation benchmarks, LegoSR Agent recovers nearly as many equations as the union of seven expert-tuned solvers and outperforms a generic agent with the same model, tools and budget by up to 29 percentage points. Three examples of increasing difficulty show the agent's role growing from running a solver to choosing one and then to building a partially known equation from failed searches.
