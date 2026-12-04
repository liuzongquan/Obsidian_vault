---
title: "Generate, Track, Match (GTM): Zero-Shot 3D Shape Correspondence via Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05610"
tags: ["GTM", "3D形状对应", "视频生成"]
---

# Generate, Track, Match (GTM): Zero-Shot 3D Shape Correspondence via Video Generation

提出零样本GTM框架，利用视频生成的时间一致性实现非刚性3D形状稠密对应。

[阅读原文](https://arxiv.org/abs/2612.05610)

## 内容

arXiv:2612.05610v1 Announce Type: new
Abstract: Dense correspondence between non-rigid 3D shapes remains challenging under large changes in pose and geometry, irregular sampling, and topological noise. In this work, we show that the spatiotemporal prior of a pretrained video model can be repurposed for this task. Our key insight is that a plausible visual transition must preserve the identity of parts as one shape morphs into the other, allowing correspondence to be treated as a by-product of temporal coherence. We introduce Generate, Track, Match (GTM), a zero-shot framework that generates transitions between multiview renderings of coarsely aligned shapes, tracks projected source points through the videos, and unprojects their final pixel locations onto the target geometry. Dense correspondence is then obtained by aggregating the results across views and generation seeds. GTM requires no correspondence-specific training or category-specific template, supports meshes and point clouds, and avoids intermediate 3D reconstruction or deformation fitting. Across standard benchmarks, GTM matches or surpasses the state of the art on TOPKIDS, DT4D intra, and SMAL, and outperforms the comparable point-cloud baseline on FAUST and SCAPE. We further introduce Objaverse-Animatch, a benchmark of complex animated assets, where GTM substantially outperforms all evaluated baselines.
