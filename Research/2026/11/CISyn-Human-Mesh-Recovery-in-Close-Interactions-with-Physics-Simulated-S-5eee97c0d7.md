---
title: "CISyn: Human Mesh Recovery in Close Interactions with Physics-Simulated Synthetic Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18894"
tags: ["CISyn", "人体网格恢复", "物理仿真数据"]
---

# CISyn: Human Mesh Recovery in Close Interactions with Physics-Simulated Synthetic Data

发布物理仿真生成的近距离交互人体网格数据集CISyn，含2.5万序列，并配套不确定性感知损失。

[阅读原文](https://arxiv.org/abs/2611.18894)

## 内容

arXiv:2611.18894v1 Announce Type: new
Abstract: 3D human mesh recovery (HMR) in close-interaction scenarios is hindered by the lack of large-scale, accurately annotated training data: real capture is expensive, and existing synthetic datasets rarely include physical contact. We introduce CISyn, a large-scale synthetic dataset purpose-built for close human-human interactions, generated via physics simulation and Blender-based rendering. By simulating collision dynamics between SMPL-X-rigged humanoids, CISyn naturally produces the contact, mutual occlusion, and pose entanglement that characterize close-interaction scenes, with no manual annotation effort. The released set provides 25,000 sequences with accurate 3D annotations. We further propose an uncertainty-aware loss that allows models to learn more effectively from the heavily occluded examples in our data. Augmenting state-of-the-art HMR training with CISyn and replacing the regression loss with our uncertainty-aware variant yields consistent improvements on close-interaction benchmarks, validating CISyn as a scalable complement to real-world data. The dataset, generation pipeline, and code are available at https://github.com/yfde/CISyn.
