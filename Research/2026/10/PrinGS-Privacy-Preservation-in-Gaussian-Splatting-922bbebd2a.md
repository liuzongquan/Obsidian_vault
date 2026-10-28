---
title: "PrinGS: Privacy Preservation in Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36168"
tags: ["PrinGS", "高斯泼溅", "隐私保护"]
---

# PrinGS: Privacy Preservation in Gaussian Splatting

提出PrinGS在3D高斯泼溅表示层匿名化敏感区域，面部相似度降至9.79%。

[阅读原文](https://arxiv.org/abs/2610.36168)

## 内容

arXiv:2610.36168v1 Announce Type: new
Abstract: 3D Gaussian Splatting (3DGS) has rapidly become the preferred representation for high-fidelity novel view synthesis and 3D scene reconstruction. However, the learned representation encodes sensitive visual information including human faces, license plates, documents, and computer screens, raising significant privacy concerns when trained splats are shared or deployed. In this work, we address the underexplored problem of privacy preservation in Gaussian Splatting by proposing a representation-level anonymization framework that directly anonymizes a trained splat. Given a trained splat and a user-provided reference view identifying sensitive content, our method localizes the corresponding regions in the underlying 3D representation and directly anonymizes them, ensuring that the sensitive information is absent from all subsequently rendered novel views while preserving the overall scene geometry and visual fidelity. We achieve this post-training anonymization in less than 1 second. Furthermore, we extend our framework with a privacy-by-design training strategy that prevents sensitive content from being embedded into the representation during optimization, enabling the generation of privacy-preserving splats directly from training images. Our method achieves a remarkably low Face Similarity Measure (FSM) of 9.79% at a retained Face Detection Rate (FDR) of 39.47% and makes sensitive text completely unreadable with an OCR Character Error Rate of 1.00. Our work aims to serve as the primary stepping stone towards privacy-aware 3D representations and motivates further research along these directions.
