---
title: "InterScenes: A Multimodal Interaction-Evolution Dataset for VLA Evaluation and Safety Validation in Automated Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38619"
tags: ["InterScenes", "VLA", "交互演化数据集"]
---

# InterScenes: A Multimodal Interaction-Evolution Dataset for VLA Evaluation and Safety Validation in Automated Driving

发布含1,190段交互过程的多模态数据集，提供同步多视角与交互演化描述，用于VLA评测与安全验证。

[阅读原文](https://arxiv.org/abs/2611.38619)

## 内容

arXiv:2611.38619v1 Announce Type: new
Abstract: Understanding and responding to dynamic interactions is fundamental to automated driving systems (ADSs), particularly end-to-end and vision-language-action (VLA) models. However, many existing interaction-oriented datasets primarily support short-horizon motion forecasting and rarely characterize the temporal evolution of traffic interactions, including conflict formation, risk escalation, and eventual resolution. Moreover, these datasets are often trajectory-centric and lack synchronized onboard multimodal observations and physically grounded descriptions of interaction evolution, limiting their utility for VLA evaluation and safety validation. We introduce InterScenes, a real-world multimodal interaction-evolution dataset for VLA evaluation and safety validation. InterScenes represents traffic interactions as temporal processes and provides synchronized multi-view images, LiDAR point clouds, ego and surrounding-agent trajectories, and physically grounded interaction-evolution descriptions. We develop a trajectory-enhanced vision-language model annotation pipeline integrating visual observations with trajectory-derived physical cues to automatically generate these descriptions. The dataset contains 1,190 interaction episodes spanning diverse road environments, traffic participants, and interaction types, including interactive takeovers, with 24.2% of episodes exhibiting a minimum time-to-conflict-point difference below 3 s. Cross-dataset evaluation shows that InterScenes poses greater challenges to VLA-based trajectory planning, while physically grounded interaction-evolution descriptions improve the physical fidelity of semantic-guided scenario generation in simulation and support proving-ground deployment for ADS safety validation. Project page: https://autonomous-dataset.github.io/InterScenes-project-page/.
