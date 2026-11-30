---
title: "CryoDINO: A generalizable 3D foundation model for cryo-electron tomography"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35228"
tags: ["CryoDINO", "冷冻电镜", "基础模型"]
---

# CryoDINO: A generalizable 3D foundation model for cryo-electron tomography

提出CryoDINO，在1658个冷冻电镜断层上自监督预训练，支持分割与颗粒检测。

[阅读原文](https://arxiv.org/abs/2611.35228)

## 内容

arXiv:2611.35228v1 Announce Type: cross
Abstract: Nanometre-resolution images acquired with cryogenic electron tomography (cryo-ET) provide unprecedented insights into sub-cellular architecture and the 3D spatial organization of macromolecules in their native environment. Yet, there remains an unmet need for computational pipelines that generalize across experimental conditions and downstream tasks while remaining robust to extremely low signal-to-noise ratios and reconstruction artifacts. We present CryoDINO, a general-purpose foundation model for cryo-ET, pretrained through self-supervised teacher-student distillation on an exceptionally large and diverse corpus of 1,658 tomograms and 425,852 3D patches spanning 37 species and diverse experimental conditions. CryoDINO learns transferable representations that capture biologically meaningful structural information across molecular and cellular scales. Coupling a shared pretrained backbone with task-specific decoders enables both semantic segmentation and particle detection. Across multiple downstream benchmarks, CryoDINO achieved the strongest overall performance among the evaluated methods and demonstrated high label efficiency, outperforming supervised baselines trained with substantially more annotations. CryoDINO establishes a scalable and transferable representation backbone for generalizable computational pipelines in structural biology.
