---
title: "A Hierarchical Onboard Vision-Language-Navigation Framework for Aerial Robots in Complex Environments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23930"
tags: ["VLN-AR", "无人机导航", "视觉语言"]
---

# A Hierarchical Onboard Vision-Language-Navigation Framework for Aerial Robots in Complex Environments

提出面向空中机器人的分层视觉语言导航框架VLN-AR，结合3DGS数据生成与机载优化实现加速。

[阅读原文](https://arxiv.org/abs/2611.23930)

## 内容

arXiv:2611.23930v1 Announce Type: cross
Abstract: Unmanned Aerial Vehicles (UAVs) are expected to achieve semantic reasoning, intelligent decision-making, and long-horizon navigation under strict onboard constraints. While recent foundation-model-driven approaches have shown promising progress toward this goal, existing methods remain limited by challenges in 3D data availability, trajectory feasibility, long-horizon reasoning, and computational efficiency in complex environments. To bridge these gaps, we propose VLN-AR, a hierarchical vision-language-navigation (VLN) framework for aerial robots. VLN-AR decouples multimodal reasoning and low-level control, enabling structured prediction of 3D pose commands and navigation intentions that are translated into dynamically feasible actions. To mitigate data scarcity and domain gaps, we introduce a fully automated 3D Gaussian Splatting (3DGS)-based pipeline to generate scalable photorealistic UAV navigation data. A progressive three-stage training strategy further enhances grounding, scene reasoning, and complex navigation. In addition, a lightweight cognitive agent improves long-horizon reasoning via memory-aware task decomposition. Finally, we design onboard optimization techniques, including token sparsification and model lightweighting, achieving 7.1x-9.4x speedup while maintaining high navigation performance on resource-limited UAV platforms. Experiments show great improvements over existing methods in both simulation and real-world UAV navigation. Project website: https://wyz000.github.io/VLN-AR/
