---
title: "Grounded in Imagination: Belief-Guided Embodied Task Planning in Uncertain, Dynamic Environments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37955"
tags: ["BeliefAct", "具身规划", "DUET-Bench"]
---

# Grounded in Imagination: Belief-Guided Embodied Task Planning in Uncertain, Dynamic Environments

提出BeliefAct，用概率化信念和测试动作做具身规划，DUET-Bench成功率86.7%。

[阅读原文](https://arxiv.org/abs/2611.37955)

## 内容

arXiv:2611.37955v1 Announce Type: new
Abstract: A robot in a household faces heterogeneous uncertainty: unknown object locations, unstated arrangement preferences, and a housemate who might move things by unclear habits. Such settings require planning that is grounded in imagination: driven not only by the observed state, but also by beliefs about task-relevant unknowns. This leads to two challenges: identifying and representing the task-relevant unknowns among the unbounded possibilities of an open world and revising them from new observations. To address these challenges, we propose BeliefAct, an LLM-based planning framework that identifies and represents task-relevant beliefs as free-form questions with probability-weighted answers, a representation that generalizes beyond a fixed set. To facilitate belief updates, it pairs each hypothesis with a test action that would settle it and the outcome expected if it holds, and updates hypothesis weights by comparing these predictions against subsequent observations. To systematically test planning under heterogeneous uncertainty, we introduce DUET-Bench, a benchmark built on BEHAVIOR-1K with eight household task families, where the initial configuration, the goal interpretation, or an external process is uncertain. On DUET-Bench, BeliefAct achieves the highest overall success rate of 86.7%, the fewest rounds at 61.4 versus 65.3-71.7 for baselines, and the lowest interaction cost of 169.7 m. Under a tighter 60-round budget, it completes 75.0% of episodes versus 65.0-67.5% for all four baselines. Qualitative analysis finds that on dynamic tasks, round savings emerge after the robot first observes an external change, highlighting the role of evidence-driven belief revision. It also transfers to two-agent Communicative Watch-and-Help, maintaining 100% completion with the fewest steps and shortest travel distance.
