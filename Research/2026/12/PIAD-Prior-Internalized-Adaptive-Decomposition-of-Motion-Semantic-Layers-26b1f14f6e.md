---
title: "PIAD: Prior-Internalized Adaptive Decomposition of Motion-Semantic Layers in X-ray Coronary Angiography Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04932"
tags: ["PIAD", "冠脉造影", "刚柔流分解"]
---

# PIAD: Prior-Internalized Adaptive Decomposition of Motion-Semantic Layers in X-ray Coronary Angiography Videos

提出PIAD将X光冠脉造影动力学分解为刚性、软组织和流体三部分，并用空间先验内化与可微微分容量自适应，多数据集上下游血管分割更优且推理无需掩码。

[阅读原文](https://arxiv.org/abs/2612.04932)

## 内容

arXiv:2612.04932v1 Announce Type: cross
Abstract: In X-ray coronary angiography (XCA) videos, rigid anatomical structures, deformable soft tissue, and contrast-agent flow are densely superimposed across space and time, making it difficult to isolate vascular information from complex background dynamics. To separate these overlapping components, we propose Prior-Internalized Adaptive Decomposition (PIAD), which first factorizes XCA dynamics into rigid, soft, and fluid components through Rigid-Soft-Fluid decomposition (RSF), aligning the decomposition with the underlying physical processes. To address mask dependence and redundant network capacity, PIAD further introduces Spatial Prior Internalization (SPI) and Differentiable Capacity Adaptation (DCA). SPI internalizes vascular priors through branch-specific reconstruction objectives and controlled gradient isolation, removing the need for explicit masks at inference. This converts a static external dependency into dynamic internal guidance that is jointly refined with the decomposition process. DCA parameterizes sub-network widths as continuous learnable variables and jointly optimizes reconstruction fidelity and enabled capacity, thereby reducing redundant representations and cross-layer interference. Across multiple datasets and segmentation backbones, PIAD improves downstream vessel segmentation and produces cleaner, more robust, and more transferable vascular representations, even under weak contrast filling, complex anatomical motion, and unfavorable acquisition angles.
