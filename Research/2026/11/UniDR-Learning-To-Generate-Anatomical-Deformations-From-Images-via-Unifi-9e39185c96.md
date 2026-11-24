---
title: "UniDR: Learning To Generate Anatomical Deformations From Images via Unified Diffusion Modeling and Registration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29712"
tags: ["UniDR", "解剖形变", "扩散配准"]
---

# UniDR: Learning To Generate Anatomical Deformations From Images via Unified Diffusion Modeling and Registration

UniDR将条件扩散与配准统一建模，从单张图像生成保持拓扑的解剖形变并提升下游任务。

[阅读原文](https://arxiv.org/abs/2611.29712)

## 内容

arXiv:2611.29712v1 Announce Type: new
Abstract: This paper presents a novel framework, Unified Diffusion modeling and Registration (UniDR), which learns to generate arbitrary anatomical deformations from images with preserved topology. Existing approaches often model the generative process separately from registration-based deformation estimation; hence making them prone to propagated errors from the registration stage. To address this limitation, we propose a unified paradigm based on a conditional diffusion model over deformation fields that are jointly optimized from the registration process. A principled registration-guided score-matching objective function is then introduced to align the diffusion process with the deformation distribution induced by registration. As a result, our UniDR establishes an explicit connection between generation and registration: the diffusion model enables exploration of the space of plausible anatomical deformations, whereas registration provides structured supervision for learning transformations consistent with observed images. Once trained, UniDR is able to sample diverse, anatomically plausible transformations conditioned on any single input image. We evaluate UniDR across multiple real-world applications and demonstrate its effectiveness in generating high-fidelity image samples compared to the state-of-the-art. Additionally, we demonstrate that these generated samples improve performance in downstream medical image analysis and vision tasks.
