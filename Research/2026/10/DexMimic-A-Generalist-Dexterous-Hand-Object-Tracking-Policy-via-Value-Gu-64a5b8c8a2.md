---
title: "DexMimic: A Generalist Dexterous Hand-Object Tracking Policy via Value-Guided Reset Allocation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19089"
tags: ["DexMimic", "灵巧操作", "重置分配"]
---

# DexMimic: A Generalist Dexterous Hand-Object Tracking Policy via Value-Guided Reset Allocation

提出DexMimic通用灵巧手物跟踪策略，用价值引导重置分配提升训练效率并验证于真机。

[阅读原文](https://arxiv.org/abs/2610.19089)

## 内容

arXiv:2610.19089v2 Announce Type: replace-cross
Abstract: Achieving human-like dexterous manipulation remains a central challenge in robotics. Learning from human hand-object interaction (HOI) datasets offers a promising pathway to diverse dexterous skills, yet existing physics-based approaches train specialist policies for individual trajectories, thereby limiting skill reuse at scale. We introduce DexMimic, a generalist dexterous hand-object tracking policy jointly trained across diverse HOI trajectories. Efficient joint training requires allocating each rollout to both an undertrained phase and a starting state that supports continued tracking. DexMimic realizes this insight through Value-Guided Reset Allocation, which adapts the initialization distribution online to prioritize difficult phases and select reset states with higher expected tracking returns. We further introduce a benchmark spanning training, fine-tuning, and generalization. Experiments show improved tracking success and training efficiency, faster fine-tuning, and the potential for zero-shot generalization to unseen trajectories and objects; larger training sets further improve efficiency and generalization. Finally, we validate DexMimic on a real-world dexterous manipulation platform.
