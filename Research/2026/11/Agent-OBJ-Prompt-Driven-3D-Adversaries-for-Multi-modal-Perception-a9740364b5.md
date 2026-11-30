---
title: "Agent-OBJ: Prompt-Driven 3D Adversaries for Multi-modal Perception"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37251"
tags: ["Agent-OBJ", "3D对抗样本", "多模态攻击"]
---

# Agent-OBJ: Prompt-Driven 3D Adversaries for Multi-modal Perception

提出Agent-OBJ提示驱动生成框架，合成物理合理3D对抗行人，同时攻击单目与融合检测器。

[阅读原文](https://arxiv.org/abs/2611.37251)

## 内容

arXiv:2611.37251v1 Announce Type: new
Abstract: Modern autonomous driving systems increasingly rely on tightly coupled Camera-LiDAR fusion pipelines to achieve robust scene understanding. While this multi-modal redundancy is designed to counter independent single-sensor failures, it implicitly assumes that physical objects cannot simultaneously deceive both modalities. In this paper, we expose the vulnerability of this assumption by proposing Agent-OBJ, a generative framework that synthesizes physically plausible 3D adversaries via a prompt-driven agent. Unlike prior works that mainly focus on sensor-specific perturbations, our pipeline instantiates a physically plausible 3D adversary by generating a canonical pedestrian geometry from a base prompt and then modulating its shape via an additional semantic prompt, while controlling appearance with a pretrained multi-view personalization model conditioned on multi-view images and a style prompt to produce view-consistent appearance. To simultaneously compromise both 2D monocular and 3D fusion detectors, the agent dynamically optimizes the generated adversary using confidence-score feedback from both detectors. Meanwhile, to ensure stealthiness, we regularize the generated 3D point cloud by enforcing similarity to a pedestrian feature bank, aligning it with the distribution of natural objects and making it visually and geometrically indistinguishable from benign instances. Furthermore, we incorporate a multi-view consistency constraint during optimization to promote cross-view robustness, ensuring the adversary remains effective under diverse viewpoints in real-world driving scenes. Extensive experiments on nuScenes demonstrate high attack success rates against both monocular and fusion detectors while preserving strong perceptual plausibility.
