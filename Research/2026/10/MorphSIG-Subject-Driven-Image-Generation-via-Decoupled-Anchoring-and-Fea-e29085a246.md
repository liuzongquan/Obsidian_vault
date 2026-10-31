---
title: "MorphSIG: Subject-Driven Image Generation via Decoupled Anchoring and Feature Transport"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39530"
tags: ["MorphSIG", "主体生成", "特征传输"]
---

# MorphSIG: Subject-Driven Image Generation via Decoupled Anchoring and Feature Transport

提出MorphSIG免训练主体驱动生成，用解耦锚定与伪流特征传输保持身份。

[阅读原文](https://arxiv.org/abs/2610.39530)

## 内容

arXiv:2610.39530v1 Announce Type: new
Abstract: We propose MorphSIG, a training-free framework that reformulates subject-driven image generation (SIG) as pseudo-video feature transport. MorphSIG contains two core modules: Progressive Decoupled Anchoring, which uses frequency-domain decoupling and structural scrambling during early denoising to break structural locking and enable a gradual transition from free composition to identity alignment; and Pseudo-flow Guided Feature Transport, which constructs a latent-space pseudo-flow field to mimic Image-to-Video temporal coherence and transport subject semantics precisely. To address stylistic homogeneity and the lack of ground truth in existing benchmarks, we further introduce a benchmark with diverse stylized subjects. Extensive experiments show that MorphSIG significantly improves pose diversity and subject fidelity over baselines without additional training. Overall, MorphSIG bridges static generation and dynamic propagation, providing a cost-effective paradigm for high-fidelity subject consistency.
