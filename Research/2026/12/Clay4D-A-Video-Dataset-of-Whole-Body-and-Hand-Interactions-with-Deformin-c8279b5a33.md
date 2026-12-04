---
title: "Clay4D: A Video Dataset of Whole-Body and Hand Interactions with Deforming Clay"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06274"
tags: ["Clay4D", "手物交互数据集", "陶艺重建"]
---

# Clay4D: A Video Dataset of Whole-Body and Hand Interactions with Deforming Clay

发布Clay4D多视角内外视角陶艺数据集，含8个成型session、165段序列2.2小时与SMPL-X及随时间变化黏土表面标注，并给出无标记标注流程。

[阅读原文](https://arxiv.org/abs/2612.06274)

## 内容

arXiv:2612.06274v1 Announce Type: new
Abstract: Reconstructing pottery making requires tracking the potter's whole-body and hand movements alongside the changing shape of the clay. This is challenging because the hands occlude the very regions of clay being deformed, while the clay's continuous deformation makes it difficult to attach markers that remain fixed relative to the material without interfering with the shaping process. Developing and evaluating reconstruction methods therefore requires data that jointly capture body motion, detailed hand movements, and evolving clay geometry, which no existing dataset provides. To address this gap, we introduce Clay4D, a multi-view ego-exo dataset of wheel-thrown pottery, together with a markerless annotation pipeline that reconstructs the body, both hands, and clay in a shared metric frame. Clay4D contains 8 complete shaping sessions (165 sequences, 2.2 hours), recorded by 17 synchronized, calibrated exo cameras and Aria glasses, with SMPL-X body and hand annotations and time-varying clay surfaces. Our pipeline first fits SMPL-X across views and refines hand geometry through multi-view triangulation. We then leverage the reconstructed hands to guide clay reconstruction through multi-view volumetric fusion, which recovers clay occupancy across views while excluding hand-occupied regions. Finally, we aggregate occupancy across time and exploit the rotational symmetry of wheel-thrown clay to fit parametric surfaces of revolution, yielding complete and temporally consistent clay geometry. We benchmark existing monocular hand, object, and hand-object reconstruction methods on Clay4D, highlighting their limitations in reconstructing hand motion and clay deformation during shaping.
