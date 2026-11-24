---
title: "ReDiffDet: Rotation-equivariant Diffusion Model for Oriented Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30531"
tags: ["ReDiffDet", "旋转等变", "扩散检测"]
---

# ReDiffDet: Rotation-equivariant Diffusion Model for Oriented Object Detection

提出ReDiffDet将旋转目标检测建模为旋转等变扩散去噪，并用条件框与对齐解码器改进定位。

[阅读原文](https://arxiv.org/abs/2611.30531)

## 内容

arXiv:2611.30531v1 Announce Type: new
Abstract: The diffusion model has been successfully applied to various detection tasks. However, it still faces several challenges when used for oriented object detection: objects that are arbitrarily rotated require the diffusion model to encode their orientation information; uncontrollable random boxes inaccurately locate objects with dense arrangements and extreme aspect ratios; oriented boxes result in the misalignment between them and image features. To overcome these limitations, we propose ReDiffDet, a framework that formulates oriented object detection as a rotation-equivariant denoising diffusion process. First, we represent an oriented box as a 2D Gaussian distribution, forming the basis of the denoising paradigm. The reverse process can be proven to be rotation-equivariant within this representation and model framework. Second, we design a conditional encoder with conditional boxes to prevent boxes from being randomly placed across the entire image. Third, we propose an aligned decoder for alignment between oriented boxes and image features. The extensive experiments demonstrate ReDiffDet achieves promising performance and significantly outperforms the diffusion model baseline.
