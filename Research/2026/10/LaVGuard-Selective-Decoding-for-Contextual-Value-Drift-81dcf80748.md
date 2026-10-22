---
title: "LaVGuard: Selective Decoding for Contextual Value Drift"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29135"
tags: ["LaVGuard", "价值漂移", "选择性解码"]
---

# LaVGuard: Selective Decoding for Contextual Value Drift

提出LaVGuard选择性解码方法，按授权价值画像约束生成以缓解上下文价值漂移。

[阅读原文](https://arxiv.org/abs/2610.29135)

## 内容

arXiv:2610.29135v1 Announce Type: new
Abstract: A content-safe response can still promote priorities that conflict with its task: an assistant may demand compliance when asked to preserve autonomy. We study contextual value drift as a task-relative decoding problem with an explicit allowance for change. LaVGuard separates an authorized ten-dimensional profile from a frozen estimate of the values expressed in the visible prefix. A profile-relative density gate selects when to evaluate candidate continuations; their signed progress determines a logit tilt constrained by both changed-position and cumulative-KL budgets. We establish local surrogate improvement, pathwise budget feasibility, and a bound on response-distribution change. Profile conditioning raises boundary TPR at 5% FPR from .58 to .72. At the same .12 mean intervention ratio, the selection study reports risk-safety scores of .88 for LaVGuard and .72 for position-matched edits. The resulting interface makes task priorities actionable while keeping the extent of intervention explicit and bounded.
