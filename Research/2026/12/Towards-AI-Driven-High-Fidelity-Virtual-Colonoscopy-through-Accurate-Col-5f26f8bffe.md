---
title: "Towards AI-Driven High-Fidelity Virtual Colonoscopy through Accurate Colon Lumen Segmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00746"
tags: ["虚拟结肠镜", "管腔分割", "CTC"]
---

# Towards AI-Driven High-Fidelity Virtual Colonoscopy through Accurate Colon Lumen Segmentation

提出混合框架分割结肠管腔，Dice达99.2%，服务虚拟结肠镜XR。

[阅读原文](https://arxiv.org/abs/2612.00746)

## 内容

arXiv:2612.00746v1 Announce Type: cross
Abstract: High-fidelity virtual colonoscopy requires anatomically accurate three-dimensional reconstruction of the colonic lumen from Computed Tomography Colonography (CTC). General-purpose segmentation models, and the public resources on which they are trained, have predominantly provided coarse organ-level delineations that, despite high volumetric overlap, omit the fine surface detail, such as haustral folds, required for immersive endoluminal inspection, rendering them of limited use for extended reality (XR) applications. To our knowledge, this is among the first works to characterize and quantify this gap between organ-level and lumen-level segmentation specifically for medical XR. We present a hybrid framework, automated at inference, that combines intensity-based extraction of air-filled regions with deep learning-based segmentation of residual fluid, followed by anatomically informed post-processing that fuses the two into a coherent lumen reconstruction. Reference lumen masks were produced for 60 CTC scans from the public TCIA archive and validated by a radiologist and an anatomist. On a held-out test set of 10 scans from patients unseen during training, the method achieves a Dice score of 99.2\%, an HD95 of 1.1 mm, and an ASSD of 0.2 mm, substantially outperforming TotalSegmentator and MONAI Auto3DSeg run with their default pretrained models, while preserving the fine structures essential for immersive navigation. These results suggest a foundation for immersive XR applications in colorectal screening, education, and computer-assisted diagnosis, whose navigational and diagnostic benefits remain to be evaluated in user studies.
