---
title: "PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06124"
tags: ["PlanSimArt", "铰接资产", "MLLM规划"]
---

# PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation

提出PlanSimArt，用多模态大模型先规划铰接结构再解码几何，输出可直接导出URDF/MJCF的仿真资产，训练算力约为最强基线1/5。

[阅读原文](https://arxiv.org/abs/2612.06124)

## 内容

arXiv:2612.06124v1 Announce Type: new
Abstract: Simulation-ready articulated assets require more than visible surfaces: part decomposition, kinematic structure, and physical properties must all be inferred from a single partial view. We observe that an object's structure can be specified far more coarsely than its geometry, and propose PlanSimArt, which first plans an articulated object and then decodes its geometry under that plan. A multimodal large language model produces an explicit structural plan, comprising part semantics, 3D part layouts, image-space part grounding, joint parameters, and physical attributes. A query-based decoder aggregates contextual representations from the full multimodal conversation with dense image features, enabling parallel prediction of whole-object geometry codes. Since an accurate plan can become a shortcut that allows the geometry decoder to bypass visual evidence, we introduce structural-context corruption during training and supervise decoded shapes with input silhouettes, keeping geometry grounded in visual evidence. The planned layout and decoded shape then condition part synthesis and kinematic assembly, yielding assets directly exportable to URDF and MJCF. On 1,310 objects from PhysXNet and PhysX-Mobility, PlanSimArt achieves the best geometric fidelity and 3D part-layout accuracy among existing methods while remaining competitive in physical-attribute prediction, with roughly $5\times$ less training compute and a $20\times$ faster structured-prediction stage than the strongest prior approach. Its image-space grounding further enables a fully automatic pipeline with negligible loss in quality, and the generated assets support robotic manipulation in reconstructed scenes.
