---
title: "X-Box: Hierarchical Cross-Embodiment Boxing for Humanoid Robots"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40488"
tags: ["X-Box", "人形机器人", "拳击"]
---

# X-Box: Hierarchical Cross-Embodiment Boxing for Humanoid Robots

分层跨具身人形机器人拳击框架，四具身下对SOTA胜率97.6%，真机部署零摔倒。

[阅读原文](https://arxiv.org/abs/2611.40488)

## 内容

arXiv:2611.40488v1 Announce Type: cross
Abstract: High-dynamic robot-to-robot interaction, exemplified by boxing, remains a major challenge for fully autonomous humanoid operation. Existing adversarial policies are typically learned via self-play on a single humanoid embodiment. Although this paradigm has made significant progress, extending such capabilities to cross-embodiment scenarios remains an open challenge due to the diverse morphologies and dynamic constraints of different humanoid embodiments. To bridge this gap, we present X-Box, a hierarchical framework that decouples cross-embodiment motion tracking from adversarial strategy learning while sharing a single parameter set across all participating embodiments. The framework features a low-level morphology-aware whole-body tracker that injects skeletal topology via a graph neural network to generalize dynamic skills across diverse humanoid embodiments, and leverages a high-level policy-space response oracle (PSRO) module to learn distinct, transferable counter-strategies. Extensive experiments across four humanoid embodiments show that our method substantially improves cross-embodiment skill transfer and achieves a 97.6\% win rate against the state-of-the-art method. Furthermore, real-world deployments on physical A3 and G1 robots confirm the framework's robustness, achieving stable, zero-fall autonomous combat despite real-world sensing occlusions. Project page: https://sites.google.com/view/x-box-humanoid.
