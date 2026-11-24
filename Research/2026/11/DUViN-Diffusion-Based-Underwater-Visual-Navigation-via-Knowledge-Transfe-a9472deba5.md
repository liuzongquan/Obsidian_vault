---
title: "DUViN: Diffusion-Based Underwater Visual Navigation via Knowledge-Transferred Depth Features"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.02983"
tags: ["DUViN", "水下导航", "扩散策略"]
---

# DUViN: Diffusion-Based Underwater Visual Navigation via Knowledge-Transferred Depth Features

提出扩散策略水下视觉导航DUViN，借助深度特征模型迁移实现仿真到真实水箱的端到端控制。

[阅读原文](https://arxiv.org/abs/2509.02983)

## 内容

arXiv:2509.02983v2 Announce Type: replace-cross
Abstract: Autonomous underwater navigation remains a challenging problem due to limited sensing capabilities and the difficulty of constructing accurate maps in underwater environments. In this paper, we propose a Diffusion-based Underwater Visual Navigation policy via knowledge-transferred depth features, named DUViN, which enables vision-based end-to-end 4-DoF motion control for underwater vehicles in unknown environments. DUViN guides the vehicle to avoid obstacles and maintain a safe and perception-aware altitude relative to the terrain without relying on pre-built maps. To address the difficulty of collecting large-scale underwater navigation datasets, we propose a method that enables transfer under domain shifts from simulation with clear images to underwater environments by leveraging depth features and introducing a novel model transfer strategy. Specifically, our training framework consists of two phases: we first train the diffusion-based visual navigation policy on a clear image dataset collected in simulation using a pre-trained depth feature extractor. Secondly, we retrain the extractor on an underwater depth estimation task and integrate the adapted extractor into the trained navigation policy from the first phase. Experiments conducted in simulation and in an indoor water tank provide proof-of-concept validation of the effectiveness and sim-to-real transferability of our approach.
