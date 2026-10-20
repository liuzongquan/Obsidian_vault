---
title: "Tactix: Towards a Programmable Strategy Interface for Flexible SAT Solving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24369"
tags: ["Tactix", "SAT求解", "可编程策略"]
---

# Tactix: Towards a Programmable Strategy Interface for Flexible SAT Solving

提出证明可产出的顺序CDCL求解器Tactix，分离证明规则与策略接口，默认策略在2024-2026 SAT竞赛基准超过现有求解器。

[阅读原文](https://arxiv.org/abs/2610.24369)

## 内容

arXiv:2610.24369v1 Announce Type: cross
Abstract: Modern SAT solvers combine a rich repertoire of proof rules with sophisticated strategies that determine when and how to apply them. Often, the internal implementations are tightly coupled to particular strategies, making it inconvenient to define new strategies without changing solver internals. We present Tactix, a proof-producing sequential CDCL solver that incorporates a wide range of techniques in state-of-the-art solvers with a clean separation of proof rules from solving strategies. This separation enables a public interface through which users can invoke particular techniques, observe their effects, and program a wide range of solving strategies. The default strategy of Tactix is programmable over this interface and outperforms state-of-the-art solvers on benchmarks from the 2024--2026 SAT Competitions. We also use the interface to develop novel strategies tailored to challenging benchmarks from two application domains, which led to performance gains over strong baselines. We intend Tactix to serve as an infrastructure for designing and evaluating novel solving strategies. Finally, we also present a self-study of the AI-assisted development process behind Tactix.
