---
title: "A 3D Reconstruction Benchmark for Asset Inspection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.17358"
tags: ["3D重建", "资产巡检", "基准数据集"]
---

# A 3D Reconstruction Benchmark for Asset Inspection

发布含36.4万张图像和深度、位姿、网格真值的资产巡检3D重建数据集，并评测现有方法在细结构上的不足。

[阅读原文](https://arxiv.org/abs/2603.17358)

## 内容

arXiv:2603.17358v2 Announce Type: replace
Abstract: Asset management requires accurate 3D models to inform the maintenance, repair, and assessment of buildings, maritime vessels, and other key structures as they age. These downstream applications rely on high-fidelity models produced from aerial surveys in close proximity to the asset, enabling operators to locate and characterise deterioration or damage and plan repairs. Captured images typically have high overlap between adjacent camera poses, sufficient detail at millimetre scale, and challenging visual appearances such as reflections and transparency. However, existing 3D reconstruction datasets lack examples of these conditions, making it difficult to benchmark methods for this task. We present a new dataset of 364k images with ground truth depth maps, camera poses, and mesh models of seven synthetic scenes with simulated inspection trajectories and varying surface conditions and reflectivities on non-Lambertian scene content. We perform an extensive evaluation of state-of-the-art reconstruction methods on this dataset. Our results show that current approaches struggle with thin structures such as lattices and cables. Additionally, the evaluation reveals a trade-off between detail and 3D reconstruction accuracy, as camera trajectories closer to the asset yield worse 3D reconstruction performance on average. Project page: https://roboticimaging.org/Projects/asset-inspection-dataset
