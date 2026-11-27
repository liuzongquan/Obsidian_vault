---
title: "Neur2BiLO: Neural Bilevel Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2402.02552"
tags: ["Neur2BiLO", "双层优化", "神经网络近似"]
---

# Neur2BiLO: Neural Bilevel Optimization

提出将神经网络近似领导者或跟随者价值函数嵌入混合整数规划的框架，可快速求解四类整数双层优化应用。

[阅读原文](https://arxiv.org/abs/2402.02552)

## 内容

arXiv:2402.02552v3 Announce Type: replace-cross
Abstract: Bilevel optimization deals with nested problems in which a leader takes the first decision to minimize their objective function while accounting for a follower's best-response reaction. Constrained bilevel problems with integer variables are particularly notorious for their hardness. While exact solvers have been proposed for mixed-integer linear bilevel optimization, they tend to scale poorly with problem size and are hard to generalize to the non-linear case. On the other hand, problem-specific algorithms (exact and heuristic) are limited in scope. Under a data-driven setting in which similar instances of a bilevel problem are solved routinely, our proposed framework, Neur2BiLO, embeds a neural network approximation of the leader's or follower's value function, trained via supervised regression, into an easy-to-solve mixed-integer program. Neur2BiLO serves as a heuristic that produces high-quality solutions extremely fast for four applications with linear and non-linear objectives and pure and mixed-integer variables.
