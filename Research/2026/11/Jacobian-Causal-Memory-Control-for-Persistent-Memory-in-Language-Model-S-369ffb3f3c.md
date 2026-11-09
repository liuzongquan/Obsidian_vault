---
title: "Jacobian-Causal Memory Control for Persistent Memory in Language Model Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08779"
tags: ["JCMC", "记忆控制", "雅可比"]
---

# Jacobian-Causal Memory Control for Persistent Memory in Language Model Systems

论文提出雅可比因果记忆控制框架，给出局部近似与选择遗憾的理论界，但论文未报告基准测量结果。

[阅读原文](https://arxiv.org/abs/2611.08779)

## 内容

arXiv:2611.08779v1 Announce Type: new
Abstract: Persistent-memory systems choose not only which records are retrieved but which prior information can alter current inference. We propose Jacobian-causal memory control (JCMC), which represents each authorized memory intervention by a predicted influence signature in a shared behavioral measurement space, selects interventions against a target effect and side-effect budget, and compares predicted with observed effects before retaining or rolling back the intervention. Under explicit smoothness and bounded-estimation assumptions, we prove a quadratic local-approximation bound, characterize the target effects reachable by a set of signatures, bound selection regret under signature error, and bound non-additive interactions between simultaneous memories. The paper reports no benchmark measurements; it defines a paired counterfactual estimator and an evaluation protocol comparing JCMC with relevance, graph, and policy-filtered retrieval baselines. The central claim is narrowed or falsified if those simpler baselines match effect targeting, side-effect control, and rollback utility under equal model, memory, policy, and cost budgets.
