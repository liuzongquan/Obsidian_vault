---
title: "A latent control model for realistic rodent motion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 67
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27279"
tags: ["SCAMPER", "虚拟大鼠", "运动先验"]
---

# A latent control model for realistic rodent motion

SCAMPER用双先验变分架构训练具身虚拟大鼠，兼顾目标导向行为与随机探索的自然运动。

[阅读原文](https://arxiv.org/abs/2610.27279)

## 内容

arXiv:2610.27279v1 Announce Type: new
Abstract: The development of embodied models of animal behavior is a major goal of the neuro-AI community. Embodied models will enhance our ability to make direct comparisons between biological and artificial agents. To make such comparisons effective, though, we need embodied models that actually move like animals. Previous work has developed virtual animal bodies and techniques for training realistic motion through imitation. However, to date, there is no system for embodied animal modeling that produces natural movements both during trained goal-directed behavior, and during exploration driven by random generation. Here, we introduce Simulated Control via Augmented Motor Priors for Embodied Reinforcement learning (SCAMPER), a system for training an embodied virtual rat model, enabling natural movements during both goal-directed behavior and random exploration. SCAMPER uses a variational architecture with two distinct priors, a motion prior for control and a behavior prior for exploration. We show that combining both of these priors allows SCAMPER to generate realistic behavior during exploration and exploit the task structure effectively. SCAMPER can also learn from sparse rewards as a result of the diverse movements induced by the behavior prior, allowing the system to model realistic sparse-reward tasks from experimental neuroscience. Altogether, SCAMPER provides the neuro-AI community with an effective new system for training embodied models of rodents on realistic tasks.
