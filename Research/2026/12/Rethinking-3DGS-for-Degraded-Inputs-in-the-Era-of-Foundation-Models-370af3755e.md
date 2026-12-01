---
title: "Rethinking 3DGS for Degraded Inputs in the Era of Foundation Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38785"
tags: ["3DGS", "退化输入", "基础模型"]
---

# Rethinking 3DGS for Degraded Inputs in the Era of Foundation Models

用视觉基础模型先修复稀疏视角、未知位姿等退化输入，发现任务专用方法的精度优势在86%对比中缩小。

[阅读原文](https://arxiv.org/abs/2611.38785)

## 内容

arXiv:2611.38785v1 Announce Type: new
Abstract: 3D Gaussian Splatting (3DGS) enables high-quality 3D reconstruction, but often struggles with degraded inputs, such as sparse views, unknown camera poses, or corrupted images. To handle these problems, many methods add depth guidance, camera refinement, or mechanisms for handling unreliable image regions during 3DGS training. However, recent vision foundation models can now recover much of the missing or unreliable information before 3DGS training, raising the question of whether these additional components are still needed. To investigate this question, we use pretrained vision models to improve the inputs, then compare standard 3DGS with task-specific methods on both the original and improved inputs. The PSNR gain of task-specific methods over standard 3DGS shrinks in 338 of 394 matched comparisons (86%). On improved inputs, this gain turns negative on average for unknown camera poses and poor exposure. Why do some components still help while others hurt? Controlled experiments show that, as the inputs improve, errors that arise during 3DGS training can limit further gains. Early rendering errors can drive pose or exposure updates that disturb already accurate cameras or restored images. Some gains that persist after input recovery can be traced to common 3DGS fitting problems, including floating Gaussians and inconsistent colors across views. These findings motivate training methods that preserve accurate inputs and address the remaining errors in Gaussian fitting.
