---
title: "UniLatent: Cross-Embodiment Transfer via Latent Observation Alignment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10061"
tags: ["UniLatent", "跨具身迁移", "机器人"]
---

# UniLatent: Cross-Embodiment Transfer via Latent Observation Alignment

提出UniLatent，在共享潜空间对齐跨具身观测，仿真零样本成功率最高93%，真机10次演示迁移。

[阅读原文](https://arxiv.org/abs/2611.10061)

## 内容

arXiv:2611.10061v1 Announce Type: cross
Abstract: Robot datasets are costly to collect and are usually tied to a specific embodiment, making it difficult to reuse demonstrations across robots with different geometry, appearance, and kinematics. We introduce UniLatent, a cross-embodiment transfer framework that reduces the embodiment-induced observation gap in a shared latent space. UniLatent renders paired source-target robot observations in simulation and aligns a source visual encoder to a frozen target encoder. A policy trained on encoded source demonstrations can then run directly on target observations, with no pixel-level image translation. Across three simulation tasks and two target robot arms, UniLatent reaches up to 93% zero-shot success, exceeding the strongest pixel-translation baseline by over 30 points on average. In real-world xArm-to-Franka transfer, fine-tuning with only 10 target demonstrations per task yields 27/30 successful rollouts. Code, videos and data are available at https://selina2023.github.io/unilatent/.
