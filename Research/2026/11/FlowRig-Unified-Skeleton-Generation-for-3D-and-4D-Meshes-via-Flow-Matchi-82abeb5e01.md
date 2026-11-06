---
title: "FlowRig: Unified Skeleton Generation for 3D and 4D Meshes via Flow Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03775"
tags: ["FlowRig", "骨骼生成"]
---

# FlowRig: Unified Skeleton Generation for 3D and 4D Meshes via Flow Matching

提出FlowRig用流匹配统一生成3D与4D网格骨架，单次前向得到时序对齐骨骼并支持骨骼数控制。

[阅读原文](https://arxiv.org/abs/2611.03775)

## 内容

arXiv:2611.03775v2 Announce Type: replace
Abstract: Automatic rigging is a fundamental task for both static 3D and dynamic 4D mesh animation, yet existing methods do not provide a unified feedforward solution for these two settings. While static 3D riggers achieve strong quality, they often provide limited control over bone count and become temporally unstable when applied frame by frame to dynamic meshes. Existing 4D methods, in contrast, typically rely on expensive per-sequence optimization. We propose FlowRig, a template-free, data-efficient framework for unified 3D and 4D skeleton generation. Built on flow matching, FlowRig generates temporally aligned skeletons for an entire sequence in a single feedforward pass, while naturally handling single-mesh 3D rigging. The model further supports explicit skeleton-count control, uncertainty estimation for candidate selection, and masking-based interpolation, forecasting, and backcasting. To address limited paired 4D rigging data, we adopt a curriculum that initializes from large-scale 3D rigging data and adapts to mid-scale 4D mesh-skeleton data. Experiments show that FlowRig achieves strong static 3D rigging performance with controllable bone complexity, as well as high-quality and temporally consistent 4D reconstruction and prediction results.
