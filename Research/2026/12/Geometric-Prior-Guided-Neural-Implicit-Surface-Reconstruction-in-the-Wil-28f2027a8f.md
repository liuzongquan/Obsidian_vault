---
title: "Geometric Prior-Guided Neural Implicit Surface Reconstruction in the Wild"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.07373"
tags: ["神经隐式表面", "几何先验", "SfM"]
---

# Geometric Prior-Guided Neural Implicit Surface Reconstruction in the Wild

提出多几何约束的神经隐式表面重建方法，利用SfM稀疏点和鲁棒法线先验，在非受控图像集合上实现更准确表面重建。

[阅读原文](https://arxiv.org/abs/2505.07373)

## 内容

arXiv:2505.07373v2 Announce Type: replace
Abstract: Neural implicit surface reconstruction using volume rendering techniques has recently achieved significant advancements in creating high-fidelity surfaces from multiple 2D images. However, current methods primarily target scenes with consistent illumination and struggle to accurately reconstruct 3D geometry in uncontrolled environments with transient occlusions or varying appearances. While some neural radiance field (NeRF)-based variants can better manage photometric variations and transient objects in complex scenes, they are designed for novel view synthesis and lack the surface constraints needed for precise surface reconstruction. To overcome this limitation, we introduce a novel approach that applies multiple geometric constraints to the implicit surface optimization process, enabling more accurate reconstructions from unconstrained image collections. First, we utilize sparse 3D points from structure-from-motion (SfM) to refine the signed distance function estimation for the reconstructed surface, with a displacement compensation to accommodate noise in the sparse points. Additionally, we employ robust normal priors derived from a normal predictor, filtered using edge detection and a reprojection consistency check, to improve alignment with the actual surface geometry. Experiments show that our method achieves the best average performance among the compared methods on the Heritage-Recon benchmark of internet photo collections and performs comparably to the strongest baselines on two standard multi-view datasets. Our approach enables high-quality 3D reconstruction of landmarks and objects, making it applicable to diverse scenarios such as digital preservation of cultural heritage sites and 3D object modeling.
