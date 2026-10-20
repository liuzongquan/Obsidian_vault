---
title: "Early Semantic Grounding in Image Editing Models for Zero-Shot Referring Image Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.13122"
tags: ["零样本分割", "图像编辑模型", "RefCOCO"]
---

# Early Semantic Grounding in Image Editing Models for Zero-Shot Referring Image Segmentation

发现指令式图像编辑模型在最早去噪步已具备前景-背景可分性，据此提出免训练框架实现零样本指代图像分割，在RefCOCO系列优于现有零样本基线。

[阅读原文](https://arxiv.org/abs/2605.13122)

## 内容

arXiv:2605.13122v2 Announce Type: replace
Abstract: Instruction-based image editing (IIE) models have recently demonstrated strong capability in modifying specific image regions according to natural language instructions, which implicitly requires identifying where an edit should be applied. This indicates that such models inherently perform language-conditioned visual semantic grounding. In this work, we investigate whether this implicit grounding can be leveraged for zero-shot referring image segmentation (RIS), a task that requires pixel-level localization of objects described by natural language expressions. Through systematic analysis, we reveal that strong foreground-background separability is already present in the internal representations of these models at the earliest denoising timestep, well before any visible image transformation occurs. Building on this insight, we propose a training-free framework that repurposes pretrained image editing models for RIS by exploiting their intermediate representations. Our approach decomposes localization into two complementary components: attention-based spatial priors that estimate where to focus, and feature-based semantic discrimination that determines what to segment. By leveraging feature-space separability, the framework produces accurate segmentation masks using only a single denoising step, without requiring full image synthesis. Extensive experiments on RefCOCO, RefCOCO+, and RefCOCOg demonstrate that our method achieves superior performance over existing zero-shot baselines. Project page: \url{https://jessie459.github.io/EarlySemanticGrounding/}.
