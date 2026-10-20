---
title: "VLA-Pro: Cross-Task Procedural Memory Transfer for Vision-Language-Action Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.29562"
tags: ["VLA-Pro", "程序记忆", "跨任务泛化"]
---

# VLA-Pro: Cross-Task Procedural Memory Transfer for Vision-Language-Action Models

提出VLA-Pro，将任务相关LoRA适配器作为程序记忆检索融合，仿真相对提升最高207%。

[阅读原文](https://arxiv.org/abs/2605.29562)

## 内容

arXiv:2605.29562v2 Announce Type: replace-cross
Abstract: Vision-Language-Action (VLA) models have shown strong potential for general-purpose robotic manipulation, yet they still struggle to generalize to unseen tasks that necessitate transferring relevant experience across objects, scenes, and action patterns. This paper proposes VLA-Pro, a plug-and-play framework designed to enhance cross-task generalization by storing task-relevant procedural memories at training time and transferring these memories during inference. Specifically, VLA-Pro stores task-specific LoRA adapters as parameterized procedural memories during training. At inference time, VLA-Pro retrieves relevant procedural memories based on the current multi-modal context and dynamically fuses these memories for generating the current action chunk. Experiments on RoboTwin, RLBench, and real-world manipulation tasks show that VLA-Pro consistently improves cross-task generalization across multiple backbones, achieving up to a 207% relative improvement in simulation and increasing real-world success rate from 5.8% to 65.0%. These results suggest that procedural memory retrieval and adaptation provide an effective mechanism for transferring manipulation experience to novel tasks while preserving modularity and execution stability.
