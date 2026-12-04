---
title: "Online Planning for Continuous Robust POMDPs with Formal Guarantees"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05173"
tags: ["鲁棒POMDP", "在线规划", "理论保证"]
---

# Online Planning for Continuous Robust POMDPs with Formal Guarantees

论文提出首个具形式化保证的连续空间鲁棒POMDP在线规划器，并给出各阶段次优性界。

[阅读原文](https://arxiv.org/abs/2612.05173)

## 内容

arXiv:2612.05173v1 Announce Type: new
Abstract: Partially Observable Markov Decision Processes (POMDPs) traditionally assume perfectly known transition and observation models, an assumption frequently violated in real-world applications. While Robust POMDPs mitigate this by optimizing against worst-case models, current solvers are strictly limited to offline, finite, and discrete domains. In this work, we present the first practical online planner for continuous-space Robust POMDPs with theoretical guarantees. Our framework systematically reduces the intractable continuous Robust POMDP into a computationally solvable problem through three bounded transitions. First, we formalize the Robust Belief MDP to establish equivalence with the original Robust POMDP. Second, we replace intractable belief transition uncertainties with a dual-optimizable, ball-based uncertainty set. Third, we introduce the Robust Particle-Belief MDP, utilizing a nominal particle belief transition model to bypass the theoretical Bayesian update. We provide rigorous suboptimality bounds at every stage of this reduction. By combining these theoretical bounds with an online Robust MDP algorithm we develop, we deliver the first online Robust POMDP planner for continuous state and observation spaces with formal guarantees.
