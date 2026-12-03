---
title: "Beyond Correspondence: Cross-View Robot State Geometric Similarity from VGGT-${\\Omega}$"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03699"
tags: ["LPEGS", "VGGT-Ω", "几何一致性"]
---

# Beyond Correspondence: Cross-View Robot State Geometric Similarity from VGGT-${\Omega}$

基于冻结VGGT-Ω特征训练轻量比较器LPEGS，度量跨视角机器人几何状态相似度并实现零样本迁移。

[阅读原文](https://arxiv.org/abs/2612.03699)

## 内容

arXiv:2612.03699v1 Announce Type: new
Abstract: In robotic manipulation, task success often hinges on fine-grained geometric detail, which motivates a consistency measure that is invariant to viewpoint and imaging conditions yet sensitive to changes in scene configuration, object pose, and contact state. A straightforward strategy is to compute consistency from learned depth or dense correspondence maps. However, because these are aggregated over the whole image without isolating an object of interest, fine foreground detail is diluted and static backgrounds inflate the score.
We observe that pretrained VGGT-${\Omega}$ features contain strong evidence of geometric consistency or the lack thereof, particularly for dynamic objects such as robots, allowing us to learn geometric-state similarity with only lightweight supervision. Thus we propose learned perceptual geometric-state similarity (LPEGS), a compact comparator that extracts salient information from frozen VGGT-${\Omega}$ features. Controlled experiments on synthetic data characterize the sensitivity of LPEGS to physical changes with controlled viewpoint and lighting variation. LPEGS transfers zero-shot across robot recordings, camera viewpoints, and scene appearances, and generalizes beyond rigid object manipulation. These results show that pretrained geometric transformers encode features suited to geometric consistency, and that our lightweight, learned feature selector can successfully isolate them.
