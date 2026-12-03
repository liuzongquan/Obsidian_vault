---
title: "Variational Deep Unfolding with Mamba-Based Nonlocal Modeling for Underwater Image Enhancement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.14781"
tags: ["变分展开", "Mamba", "水下增强"]
---

# Variational Deep Unfolding with Mamba-Based Nonlocal Modeling for Underwater Image Enhancement

提出基于变分模型展开的水下图像增强网络，结合残差介质扰动项与非局部梯度约束，并引入Mamba层捕获自相似性，提升视觉质量与定量性能。

[阅读原文](https://arxiv.org/abs/2606.14781)

## 内容

arXiv:2606.14781v2 Announce Type: replace
Abstract: Underwater imaging plays a crucial role in ocean engineering, although captured data often suffer from poor visibility and color distortion. To address these challenges, we propose a model-based deep unfolding network for underwater image enhancement that integrates variational modeling into a learnable architecture. The framework is guided by a variational formulation based on a dehazing decomposition, incorporating a residual component that models perturbations of the scene radiance attenuated by the medium, and a nonlocal gradient-type constraint to preserve structural details and enhance edge sharpness. We provide a theoretical analysis establishing the existence of solution for the associated minimization problem, and we show that the residual component can be eliminated in closed form, which yields a data fidelity weighted by the transmission. The proposed unfolding method incorporates Mamba layers to efficiently capture self-similarities in the scene. In addition, we introduce a physics-consistent proximal trajectory loss, whose intermediate targets are derived in closed form from the image formation model and converge exactly to the reference image. Experimental results demonstrate that the proposed unfolding approach achieves improved visual quality and competitive quantitative performance compared with recent state-of-the-art methods. The source code will be available at https://github.com/MIA-UIB/Variational-Unfolding-Mamba-Underwater-Enhancement .
