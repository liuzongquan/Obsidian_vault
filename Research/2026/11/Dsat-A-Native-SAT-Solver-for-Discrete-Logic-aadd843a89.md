---
title: "Dsat: A Native SAT Solver for Discrete Logic"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.09347"
tags: ["Dsat", "SAT求解器", "离散逻辑"]
---

# Dsat: A Native SAT Solver for Discrete Logic

提出原生支持离散变量的SAT求解器，具备单位归结与子句学习等机制，并与CSP及布尔化方案做对比。

[阅读原文](https://arxiv.org/abs/2605.09347)

## 内容

arXiv:2605.09347v2 Announce Type: replace
Abstract: Discrete variables are common in many applications, such as probabilistic reasoning, planning and explainable AI. When symbolic reasoning techniques are brought in to bear on these applications, a standard technique for handling discrete variables is to binarize them into Boolean variables to allow the use of Boolean computational machinery such as SAT solvers. This technique can face both computational and semantical challenges though. In this work, we develop a native SAT solver for discrete logic, which is a direct extension of Boolean logic in which variables can take arbitrary values. Our proposed solver has a similar design to Boolean SAT solvers, with ingredients such as unit resolution and clause learning but ones that operate natively on discrete variables. We illustrate the merits of the developed SAT solver by comparing it empirically to CSP solvers applied to discrete CNFs, to Boolean SAT solver applied to binarized CNFs, and to some hybrid solvers.
