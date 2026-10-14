---
title: "AttenIR: Aligning Dense Visual Attention with Mesh Warping for Unsupervised Image Retargeting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17743"
tags: ["AttenIR", "图像重定向", "网格变形"]
---

# AttenIR: Aligning Dense Visual Attention with Mesh Warping for Unsupervised Image Retargeting

提出AttenIR无监督图像重定向框架，结合密集视觉注意力与稀疏网格约束进行内容感知变形。

[阅读原文](https://arxiv.org/abs/2610.17743)

## 内容

arXiv:2610.17743v1 Announce Type: new
Abstract: Image retargeting aims to resize images while preserving salient content free from distortion and stretching. Recent learning-based solutions reduce reliance on traditional hand-crafted features and optimization procedures, leading to more efficient and generalizable performance. Nevertheless, existing approaches still struggle to preserve global structure and content fidelity. To address these limitations, we propose AttenIR, an unsupervised image retargeting framework requiring no manual labels, based on content-aware mesh warping, which ef- fectively couples dense visual attention with sparse mesh constraints. We for- mulate the mesh deformation as a vertex displacement regression task. Guided by saliency priors, our method jointly optimizes scale, structure, and geometry preservation losses. By combining dense visual attention with semantic features, it achieves robust, unsupervised retargeting without manual annotations. Our primary contributions include (1) a lightweight unsupervised method for image retargeting that ensures content fidelity and preserves global structure, and (2) a coarse-to-fine projection strategy to align dense visual attention priors with sparse mesh constraints, enabling content-aware deformation at the pixel level. Experiments demonstrate that our method achieves competitive and superior performance compared with both traditional and state-of-the-art learning-based methods.
