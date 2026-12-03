---
title: "PhysTan: Physical Reference Geometry for Training-Free Few-Shot Multimodal 3D Anomaly Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04157"
tags: ["PhysTan", "3D异常检测", "少样本"]
---

# PhysTan: Physical Reference Geometry for Training-Free Few-Shot Multimodal 3D Anomaly Detection

PhysTan用物理法向传输与局部参考重建做少样本多模态3D异常检测，10-shot MVTec 3D-AD图像AUROC达95.96%。

[阅读原文](https://arxiv.org/abs/2612.04157)

## 内容

arXiv:2612.04157v1 Announce Type: new
Abstract: A few normal RGB-3D scans provide sparse observations of a much richer set of admissible appearances and shapes. We study how this reference geometry determines anomaly scoring in frozen feature spaces. Two complementary operations emerge: expanding the support along physically valid orientation orbits, and constructing local normal representations within each modality. We characterize the normal-field transport error, the spectral selectivity of local ridge reconstruction, and the exact cost of sharing coefficients across paired modalities. These analyses motivate PhysTan, which transports normal vectors together with the image grid offline and independently reconstructs appearance and geometry from their own local reference neighborhoods online. At equal bank capacity, physical transport improves image AUROC by 0.56 points and low-FPR region overlap by 1.26 points over spatial-only rotation. On MVTec 3D-AD, the gain of local reconstruction over nearest-neighbor matching rises from -0.34 points at one shot to +1.19 at ten shots. With no target-category gradient training or test-time augmentation, PhysTan achieves 95.96% image AUROC and 99.14% AU-PRO at 30% FPR on 10-shot MVTec 3D-AD, and 93.36% and 94.48%, respectively, on 4-shot Eyecandies (ViT-L/14, three seeds). These results identify reference construction and local representation as complementary levers for few-shot multimodal inspection.
