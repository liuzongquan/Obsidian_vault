---
title: "Diagnosis is not a policy: a state-transition audit of caoability-conditioned test-time inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25566"
tags: ["TERRA", "测试时推理", "审计协议"]
---

# Diagnosis is not a policy: a state-transition audit of caoability-conditioned test-time inference

提出TERRA审计协议，将测试时干预结果分解为适用性、状态实现、危害与代价。

[阅读原文](https://arxiv.org/abs/2611.25566)

## 内容

arXiv:2611.25566v1 Announce Type: new
Abstract: Test-time actions can satisfy retrieval, state-realization, program-consistency, or rendering objectives without correcting an answer. Test-time Error Response and Realizability Audit (TERRA) is an evaluation/auditing protocol, not a new inference algorithm. It uses a unified decomposition of intervention outcomes into applicability, target-state realization, endpoint translation, harm, and resource/inference cost. Paired comparisons fix the incoming state and evaluation conditions; cross-model analyses vary the receiving configuration. Executable financial reasoning experiments yield three findings: the same context expansion can harm one configuration and benefit another; sufficient evidence does not ensure correctness because configurations differ in evidence-to-answer translation; and diagnostic headroom---accuracy attainable with idealized diagnostic information over the measured baseline---plus local consistency does not ensure practical gains. Action value is $V(a\mid x,m)$, not diagnosis alone; diagnosis is not a deployable policy $\pi(a\mid x,m)$.
