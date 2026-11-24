---
title: "ReplaySAM: Zero-Shot 3D Particle-Pack Segmentation with SAM 2"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30016"
tags: ["ReplaySAM", "SAM 2", "颗粒分割"]
---

# ReplaySAM: Zero-Shot 3D Particle-Pack Segmentation with SAM 2

ReplaySAM免训练适配SAM2，通过几何点提示和正交切片融合分割3D颗粒堆实例。

[阅读原文](https://arxiv.org/abs/2611.30016)

## 内容

arXiv:2611.30016v1 Announce Type: new
Abstract: X-ray computed tomography (XCT) provides non-destructive three-dimensional (3D) images of particle packs, making their internal structure accessible for quantitative analysis. Extracting particle-level measurements from these volumes first requires identifying and separating individual particles, a task that remains challenging in dense, irregular packs. Existing workflows often require manual correction or task-specific training, while promptable models need a strategy for automatically locating individual particles and recovering their instance masks. We present ReplaySAM, which adapts the pretrained Segment Anything Model 2 (SAM2) to three-dimensional particle-pack segmentation without additional training. It generates point prompts from foreground geometry and fuses SAM2 predictions across orthogonal slice sequences to recover particle instances. On XCT volumes of real quartz and iron-ore particle packs, ReplaySAM achieves higher mean instance Dice scores than expert-assisted watershed and nnInteractive under the evaluated protocols. ReplaySAM thus provides a training-free framework for 3D particle-pack instance segmentation, with geometry-based prompting that eliminates manual prompt placement.
