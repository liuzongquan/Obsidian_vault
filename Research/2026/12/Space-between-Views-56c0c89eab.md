---
title: "Space between Views"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04761"
tags: ["视图间距", "新视角合成", "稀疏采集"]
---

# Space between Views

构建真实相机网格与稠密轨迹数据库，研究稀疏采集下视图数量与排布对重建质量的影响。

[阅读原文](https://arxiv.org/abs/2612.04761)

## 内容

arXiv:2612.04761v1 Announce Type: new
Abstract: Reliable virtual walkthroughs require consistent reconstruction between captured viewpoints, yet practical requirements for sparse capture remain difficult to establish. We introduce a real-world database that combines measured, forward-facing camera grids with independently captured dense trajectories and off-grid test views. These captures enable controlled studies of camera spacing, view count, and spatial arrangement across lines, planes, and volumes. Our evaluation shows that view count alone does not characterize sparsity, and that aggregate scores obscure localized failures between training views. Analyzing recurring artifacts motivates RoMa-based geometric initialization, which improves reconstruction particularly between training views. A fixed-budget placement study further shows that distributing cameras according to scene content can improve quality along a test trajectory. These studies demonstrate how controlled benchmarking can inform practical capture and algorithm development. Our database provides an experimental foundation for evaluating future view synthesis methods throughout the space of a virtual walkthrough. Project page: https://gurutvapatle.github.io/space-between-views/
