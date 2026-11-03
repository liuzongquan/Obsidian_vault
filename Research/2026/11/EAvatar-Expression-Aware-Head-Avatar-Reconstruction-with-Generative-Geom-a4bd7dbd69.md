---
title: "EAvatar: Expression-Aware Head Avatar Reconstruction with Generative Geometry Priors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2508.13537"
tags: ["EAvatar", "3DGS", "头部重建"]
---

# EAvatar: Expression-Aware Head Avatar Reconstruction with Generative Geometry Priors

提出表情与形变感知的3DGS头部重建框架EAvatar，用稀疏表情控制与生成几何先验改善局部细节与收敛。

[阅读原文](https://arxiv.org/abs/2508.13537)

## 内容

arXiv:2508.13537v2 Announce Type: replace-cross
Abstract: High-fidelity head avatar reconstruction plays a crucial role in AR/VR, gaming, and multimedia content creation. Recent advances in 3D Gaussian Splatting (3DGS) have demonstrated effectiveness in modeling complex geometry with real-time rendering capability and are now widely used in high-fidelity head avatar reconstruction tasks. However, existing 3DGS-based methods still face significant challenges in capturing fine-grained facial expressions and preserving local texture continuity, especially in highly deformable regions. To mitigate these limitations, we propose a novel 3DGS-based framework termed EAvatar for head reconstruction that is both expression-aware and deformation-aware. Our method introduces a sparse expression control mechanism, where a small number of key Gaussians are used to influence the deformation of their neighboring Gaussians, enabling accurate modeling of local deformations and fine-scale texture transitions. Furthermore, we leverage high-quality 3D priors from pretrained generative models to provide a more reliable facial geometry, offering structural guidance that improves convergence stability and shape accuracy during training. Experimental results demonstrate that our method produces more accurate and visually coherent head reconstructions with improved expression controllability and detail fidelity.
