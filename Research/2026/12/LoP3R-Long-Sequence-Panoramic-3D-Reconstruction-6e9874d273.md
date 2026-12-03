---
title: "LoP3R: Long Sequence Panoramic 3D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04356"
tags: ["LoP3R", "全景重建", "位姿图优化"]
---

# LoP3R: Long Sequence Panoramic 3D Reconstruction

LoP3R把全景结构写入位姿图，各视角位姿由固定旋转导出并联合优化，长序列全景重建精度最优。

[阅读原文](https://arxiv.org/abs/2612.04356)

## 内容

arXiv:2612.04356v1 Announce Type: new
Abstract: Panoramic cameras capture the full $360^\circ$ surroundings in a single shot, allowing large environments to be scanned efficiently as long panoramic sequences. Existing methods reconstruct such sequences by projecting each panorama into perspective views and processing them in short chunks with feed-forward geometry transformers. However, they either ignore the fact that views from the same panorama share an optical center and have fixed relative rotations, or exploit it only before optimization, leaving the poses within each chunk unrefined. We propose LoP3R, which incorporates this panoramic structure into global optimization. Its panoramic pose graph represents each panorama as a single node from which the perspective view poses are derived through fixed rotations, so that the structure holds by construction, while the per-view motion estimates serve as edges that jointly refine camera motion. Experiments on multiple benchmarks show that LoP3R achieves state-of-the-art accuracy with high computational efficiency and consistent gains across reconstruction backbones.
