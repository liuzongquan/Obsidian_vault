---
title: "LEAP: Lean as Policy for Verifiable Robot Control"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36564"
tags: ["LEAP", "Lean 4", "可验证控制"]
---

# LEAP: Lean as Policy for Verifiable Robot Control

提出LEAP，让语言模型用Lean 4写出任务可行动作集并在执行前用区间算术与内核校验。

[阅读原文](https://arxiv.org/abs/2611.36564)

## 内容

arXiv:2611.36564v1 Announce Type: cross
Abstract: A manipulation task such as picking up a mug admits many valid actions: the mug can be grasped by its handle or its rim and lifted along countless paths. Yet vision-language-action models, Code-as-Policies and human teleoperation each generate a single action whose validity is found only by running it on the robot. We argue for the opposite order: first define all valid actions, then choose one. We introduce LEAP (Lean-as-Policy), in which a language-model agent writes the feasible set of a task as a Lean 4 action family over a shared library of physical laws, separating goal, physics and embodiment constraints from user preferences. An objective selects one member of the set, which is checked against the same specification before the robot moves, using exact interval arithmetic and, optionally, the Lean kernel; the check covers only what the family states. Lean thus serves as a unified representation of actions. We instantiate it in LEAP-Harness, which writes feasible actions in Lean from observations and an instruction, then samples verified joint commands. We validate its effectiveness on RoboDojo, RoboCasa365, and LIBERO-Pro.
