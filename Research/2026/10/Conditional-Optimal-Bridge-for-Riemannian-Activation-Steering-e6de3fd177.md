---
title: "Conditional Optimal Bridge for Riemannian Activation Steering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.10517"
tags: ["COBRAS", "激活引导", "薛定谔桥"]
---

# Conditional Optimal Bridge for Riemannian Activation Steering

将激活引导建模为残差流超球面上的薛定谔桥，在有用性、真实性与去毒任务上优于既有方法。

[阅读原文](https://arxiv.org/abs/2607.10517)

## 内容

arXiv:2607.10517v2 Announce Type: replace-cross
Abstract: Activation steering offers a lightweight alternative to fine-tuning for controlling large language models at inference time. Many existing steering methods implicitly optimize a log-density-ratio objective between desired and undesired activation distributions without a principled derivation. Methods with fixed steering directions can also degrade out-of-distribution (OOD) performance. We introduce Conditional Optimal Bridge for Riemannian Activation Steering (\textsc{Cobras}), which casts steering as a Schr\"{o}dinger Bridge on the residual-stream hypersphere. This formulation yields a principled derivation of the log-density-ratio steering objective from a well-posed optimization problem. We construct a query-adaptive steering field that recovers log-density-ratio steering as a limiting case. The fitted transport also provides a support score for controlling OOD interventions. Across four models, \textsc{Cobras} outperforms prior steering methods in nearly all model--task settings spanning helpfulness, truthfulness, and detoxification, while largely preserving OOD performance. The code is available \href{https://github.com/arshandalili/cobras}{here}.
