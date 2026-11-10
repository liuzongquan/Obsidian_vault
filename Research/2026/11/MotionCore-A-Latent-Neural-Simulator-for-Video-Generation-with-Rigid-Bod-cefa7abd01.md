---
title: "MotionCore: A Latent Neural Simulator for Video Generation with Rigid-Body Dynamics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08904"
tags: ["MotionCore", "刚体动力学", "视频生成"]
---

# MotionCore: A Latent Neural Simulator for Video Generation with Rigid-Body Dynamics

论文提出MotionCore，用潜空间神经模拟器学习刚体动力学并作为视频扩散模型的控制信号，提升物理一致性。

[阅读原文](https://arxiv.org/abs/2611.08904)

## 内容

arXiv:2611.08904v2 Announce Type: replace
Abstract: Video generation models can produce highly realistic videos while generating physically inconsistent object motion. This limitation suggests that visual modeling alone may not provide a transferable representation of physical dynamics. We introduce MotionCore, a framework for learning physical dynamics via a learnable partial differential equation solver and focuses on rigid-body motion. We introduce a latent neural simulator learning to predict the evolution of object-level physical states from observed motion. Its predictions are then converted into spatially aligned latent controls for a controllable video diffusion model. The generator serves as a visual interface: it provides appearance and scene detail, while the learned dynamics model specifies the physical trajectory. To preserve this trajectory through the interface, MotionCore combines a diffusion-matching objective with a low-capacity decodability constraint on object identity and position. We evaluate MotionCore on public physical-consistency benchmarks and on paired data with known trajectories. Results indicate that MotionCore improves physical consistency and trajectory obedience in the evaluated rigid-body settings, while maintaining comparable visual quality. A controlled ablation protocol compares learned dynamics with an analytic prior and studies the choice of latent evolution processor.
