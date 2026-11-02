---
title: "Retrieval-Augmented Initialization with Dual-Guided Inversion for Flow-Based Inverse Problem Solvers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41695"
tags: ["RA-DGI", "流模型", "逆问题"]
---

# Retrieval-Augmented Initialization with Dual-Guided Inversion for Flow-Based Inverse Problem Solvers

提出RA-DGI用检索代理图像和双引导反演构造初始噪声，提升流模型逆问题重建质量且开销更低。

[阅读原文](https://arxiv.org/abs/2610.41695)

## 内容

arXiv:2610.41695v1 Announce Type: new
Abstract: Flow models have recently emerged as powerful generative priors for solving inverse problems. Despite their success, most existing flow-based inverse problem solvers initialize the reconstruction process with random Gaussian noise. However, recent studies in image generation have shown that the choice of initial noise can significantly influence generation outcomes. The role of initialization as a distinct design choice in flow-based inverse problem solving remains comparatively underexplored. In this work, we systematically evaluate noise initialization strategies while holding the downstream flow-based inverse solver fixed. We propose Retrieval-Augmented Initialization with Dual-Guided Inversion (RA-DGI), a method that constructs improved initial noise by leveraging retrieved proxy clean images and dual-guided inversion. Extensive experiments across multiple inverse problems demonstrate that the quality of the initial noise substantially affects reconstruction fidelity and perceptual performance. RA-DGI outperforms standard random initialization and achieves superior results compared to inference-time scaling strategies, while requiring less computational overhead. These findings highlight initialization as a critical yet previously overlooked factor in flow-based inverse problem solvers.
