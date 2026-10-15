---
title: "Jevolution: A Framework for Studying Communication and Collective Dynamics in AI Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14449"
tags: ["Jevolution", "多智能体通信", "捕食者猎物"]
---

# Jevolution: A Framework for Studying Communication and Collective Dynamics in AI Agents

提出Jevolution可插桩空间捕食者-猎物框架，明确区分世界演化、异步请求调度与控制器适配，6个栖息地种子对中信号开关对兔子丰度的均值差为-0.0095且置信区间跨零。

[阅读原文](https://arxiv.org/abs/2610.14449)

## 内容

arXiv:2610.14449v1 Announce Type: cross
Abstract: Experiments with remote decision-making agents depend on more than the policy: the world may change during inference, the simulator determines which actions are available, and births and immigration alter who can act. We present Jevolution, an instrumented spatial predator-prey framework that makes these dependencies explicit. Its reference implementation separates the evolving world, asynchronous request scheduling, controller adapters, and experiment records. The model combines local observations, energy and resource constraints, predefined signals, and inherited scalar traits. We describe these mechanisms using the ODD protocol and distinguish implemented controls from research questions requiring additional interventions. Free synthetic fixtures exercise scheduling, signaling, and inheritance against the pinned implementation; they validate specified software behavior rather than model intelligence or ecological realism. A completed communication case study illustrates the end-to-end workflow using Jev to control both species. Across 6 complete habitat-seed pairs, the mean signals-on minus signals-off difference in normalized rabbit abundance was -0.0095 (nominal 95% pair-bootstrap interval [-0.0772, 0.0602]). This small study does not resolve the direction of the signal-system effect. The contribution is an inspectable experimental system and its evidence boundaries, not a new policy-learning algorithm or a demonstration of emergent language, adaptive selection, or biological predictive validity.
