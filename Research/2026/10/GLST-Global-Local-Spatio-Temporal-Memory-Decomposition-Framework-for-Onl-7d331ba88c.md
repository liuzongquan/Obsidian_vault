---
title: "GLST: Global-Local Spatio-Temporal Memory Decomposition Framework for Online Chained-Goal Navigation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17927"
tags: ["GLST", "链式目标导航", "记忆分解"]
---

# GLST: Global-Local Spatio-Temporal Memory Decomposition Framework for Online Chained-Goal Navigation

提出GLST全局-局部时空记忆分解框架，提升在线链式目标导航并在Spot上验证。

[阅读原文](https://arxiv.org/abs/2610.17927)

## 内容

arXiv:2610.17927v1 Announce Type: cross
Abstract: Autonomous navigation in real-world environments often requires long-horizon operation under partial observability and evolving goals. Existing mapless navigation approaches predominantly assume fixed goals throughout an episode, limiting applicability to practical scenarios where goals change online during execution. We study online chained-goal navigation, where goals evolve through existing-goal redirection or new-goal emergence without explicit transition signals. Under this setting, we find navigation may require either continued exploration or strategic revisitation, creating conflicting memory requirements. We propose Global-Local Spatio-Temporal Belief Learning (GLST), a memory-decomposition framework that separates latent beliefs into global-local spatial and long-short temporal representations for long-horizon reasoning. We further introduce goal-conditioned rewards to balance exploration and exploitation under evolving goals. Extensive experiments in simulation across diverse terrains demonstrate improved chained-goal navigation performance over baselines. Real-robot experiments using the Spot quadruped further validate our memory decomposition framework.
