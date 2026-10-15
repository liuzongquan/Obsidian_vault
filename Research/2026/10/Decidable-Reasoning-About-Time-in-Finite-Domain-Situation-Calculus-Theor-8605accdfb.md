---
title: "Decidable Reasoning About Time in Finite-Domain Situation Calculus Theories"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2402.03164"
tags: ["情景演算", "时间可达性", "可判定性"]
---

# Decidable Reasoning About Time in Finite-Domain Situation Calculus Theories

证明常用实数时间函数情景演算在有限域下可达性不可判定，提出基于时钟fluent的替代方案使有限域基本动作理论可达性可判定。

[阅读原文](https://arxiv.org/abs/2402.03164)

## 内容

arXiv:2402.03164v3 Announce Type: replace
Abstract: Representing time is crucial for cyber-physical systems and has been studied extensively in the situation calculus. The most commonly used approach represents time by adding a real-valued function $\mathit{time}(a)$ that attaches a time point to each action and consequently to each situation. We show that in this approach, checking whether there is a reachable situation that satisfies a given formula is undecidable, even when the domain contains only finitely many objects. We present an alternative approach based on well-established results from timed automata theory by introducing clocks as real-valued fluents with restricted successor state axioms and comparison operators. With this restriction, we can show that the reachability problem for finite-domain basic action theories is decidable. Finally, we apply our results to Golog program realization by presenting a decidable procedure for determining an action sequence that is a successful execution of a given program.
