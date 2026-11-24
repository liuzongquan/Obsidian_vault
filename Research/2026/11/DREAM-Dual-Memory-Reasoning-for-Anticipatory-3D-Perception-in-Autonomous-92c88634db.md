---
title: "DREAM: Dual-Memory Reasoning for Anticipatory 3D Perception in Autonomous Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29753"
tags: ["DREAM", "LiDAR分割", "双记忆"]
---

# DREAM: Dual-Memory Reasoning for Anticipatory 3D Perception in Autonomous Driving

DREAM用潜在记忆与错误记忆进行在线LiDAR语义分割，在动态和小目标上持续提升。

[阅读原文](https://arxiv.org/abs/2611.29753)

## 内容

arXiv:2611.29753v1 Announce Type: new
Abstract: Autonomous driving systems must not only interpret the current scene but also anticipate perceptual challenges such as occlusions, sparse observations, and recurring failure patterns. However, most existing LiDAR semantic segmentation methods operate in a frame-centric manner, processing each scan independently and discarding past contextual experience, which limits robustness under dynamic scene changes. We propose DREAM, a Dual-memory REAsoning framework for continual LiDAR seMantic segmentation that reframes perception as an experience-driven and anticipatory process. DREAM maintains two complementary memory banks in a strictly online setting: a latent memory that stores compact semantic abstractions of previously observed scenes, and an error memory that records representations associated with uncertain predictions. At each timestep, relevant memory entries are retrieved via cosine similarity and integrated into the feature space through a lightweight modulation mechanism, enabling the model to reinforce consistent semantic patterns while suppressing recurring failure modes. The backbone remains frozen and no past scans are replayed, ensuring computational efficiency and bounded memory growth. Extensive experiments on multiple large-scale LiDAR benchmarks demonstrate that DREAM achieves state-of-the-art performance, with consistent improvements on dynamic and small-scale objects, highlighting the effectiveness of persistent and error-aware memory for robust long-horizon perception.
