---
title: "LonGaussian: Tracking Foundation Priors for Long-Context Feedforward Gaussian Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23250"
tags: ["LonGaussian", "长序列重建", "流式高斯"]
---

# LonGaussian: Tracking Foundation Priors for Long-Context Feedforward Gaussian Reconstruction

提出流式前馈框架LonGaussian，用多帧点轨迹合并重复高斯预测，在DL3DV和RealEstate10K提升渲染质量并减少高斯数量。

[阅读原文](https://arxiv.org/abs/2610.23250)

## 内容

arXiv:2610.23250v1 Announce Type: new
Abstract: Reconstructing high-quality, renderable 3D scenes from long videos is essential for robotic perception and embodied intelligence. Many feed-forward Gaussian reconstruction methods rapidly predict 3D scenes from a small set of images, but extending them to longer sequences presents two bottlenecks: jointly processing all views increases GPU memory requirements, while accumulating pixel-aligned predictions redundantly represents the same surfaces and increases storage and rendering costs. We present LonGaussian, a streaming feed-forward framework that reconstructs compact, globally renderable Gaussian scenes from long image sequences with known intrinsics and unknown camera poses. Built on a pretrained streaming 3D reconstruction backbone, LonGaussian decodes long-context geometric features into dense Gaussians. Within each chunk, multi-frame point tracks link repeated observations of the same surface and guide a learned merger to consolidate the corresponding Gaussian predictions. Rendered-depth consistency filtering further suppresses Gaussians from other chunks that incorrectly occlude locally reconstructed surfaces. On DL3DV and RealEstate10K benchmarks, LonGaussian improves novel-view rendering quality while using substantially fewer Gaussians than the evaluated feed-forward baselines.
