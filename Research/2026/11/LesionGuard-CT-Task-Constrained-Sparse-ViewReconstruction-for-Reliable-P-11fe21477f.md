---
title: "LesionGuard-CT: Task-Constrained Sparse-ViewReconstruction for Reliable Pulmonary Nodule Measurement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36508"
tags: ["LesionGuard-CT", "稀疏视图CT", "肺结节"]
---

# LesionGuard-CT: Task-Constrained Sparse-ViewReconstruction for Reliable Pulmonary Nodule Measurement

论文提出LesionGuard-CT在稀疏视图CT重建中加入病灶感知约束，60视图下直径MAE 1.04mm优于最强对照1.23mm，并保持结节Dice 0.790。

[阅读原文](https://arxiv.org/abs/2611.36508)

## 内容

arXiv:2611.36508v1 Announce Type: new
Abstract: Image-quality improvements after sparse-view computed tomography (CT) reconstruction do not necessarily preserve clinically relevant pulmonary nodule measurements.We assessed LesionGuard-CT, which combines projection consistency with lesion-aware reconstruction constraints. Results include a 60-view sparse-angle comparison, measurements across 30-120 views, and component ablations. LIDC-IDRI and its LUNA16 subset define the nodule context; LoDoPaB-CT is considered separately as a projection benchmark.At 60 views, LesionGuard-CT achieved 36.4 dB PSNR, 0.951 SSIM, 1.04 mm diameter MAE, and 0.790 nodule Dice. The strongest listed comparator, FLIC, achieved 36.0 dB, 0.948, 1.23 mm, and 0.750, respectively. Diameter MAE improved over the best comparator at 30, 60, 90, and 120 views. Removing the lesion term increased diameter MAE to 1.25 mm and missed-lesion count from 8 to 14. Interpretation: The results support the value of measuring lesion fidelity alongside image reconstruction quality under the studied simulation protocol. They do not establish a reduction in delivered radiation dose or clinical deployment readiness.
