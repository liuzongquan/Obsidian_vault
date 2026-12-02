---
title: "Code World Models: Architectures, Capabilities, and Evaluation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01249"
tags: ["代码世界模型", "综述", "世界模型"]
---

# Code World Models: Architectures, Capabilities, and Evaluation

综述代码世界模型，将代码职责归为规则状态、物理仿真、场景代理、验证门控、持久记忆与世界创作六类，并梳理评测基准。

[阅读原文](https://arxiv.org/abs/2612.01249)

## 内容

arXiv:2612.01249v1 Announce Type: new
Abstract: Code world models couple executable representations with generative video: programs determine selected world transitions, while learned generators depict their consequences. Their central design choice is which responsibilities to assign to code. This review organizes that choice into six roles: rules and discrete state, physical and kinematic simulation, scene and layout proxies, verification and gating, persistence and memory, and world authoring. We compare how existing systems implement these roles and distinguish them from interface design and operating horizon. Relative to learned-transition world models, explicit execution supports inspectable rules, targeted interventions, and persistent state, but introduces authoring costs, modeling assumptions, and an execution-rendering fidelity gap. We further examine when tasks benefit from physical simulation, when lightweight rules or geometry suffice, and when direct generation can preserve useful visual freedom. Task-dependent evidence from Coda-DaVinci and an illustrative PairedStateBench case study ground this analysis without implying a universal ranking. Finally, we organize benchmarks by the responsibilities they test and connect failure attribution to program correctness, interface sufficiency, observation fidelity, and sustained interaction.
