---
title: "Unaligned Image Guided Denoising via Cross-modal Conditional Flow Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06422"
tags: ["UGD-FM", "条件流匹配", "非对齐图像去噪"]
---

# Unaligned Image Guided Denoising via Cross-modal Conditional Flow Matching

提出UGD-FM用跨模态条件流匹配处理大范围非对齐引导去噪，一两步推理即达SOTA。

[阅读原文](https://arxiv.org/abs/2611.06422)

## 内容

arXiv:2611.06422v1 Announce Type: new
Abstract: This work presents UGD-FM, a novel unaligned image guided denoising framework based on cross-modal conditional flow matching. Unlike previous approaches that assume spatially aligned inputs or only handle small-baseline rectified pairs, we address a more challenging setting where severe target noise and large-range two-dimensional cross-modal misalignment coexist. Specifically, we formulate guided denoising as a progressive flow matching process, allowing image restoration and aligned guidance aggregation to mutually reinforce each other. To support efficient few-step inference, we introduce a stage-focused and inference-consistent training strategy that focuses on task-critical denoising stages, and mitigates the training-inference mismatch. We further propose adaptive sparse guidance propagation for efficient and reliable large-range matching, regularized by perceptual and geometric auxiliary losses. Experiments demonstrate that UGD-FM achieves state-of-the-art denoising performance with only one or two inference steps, and is compatible with modern single-image restoration backbones.
