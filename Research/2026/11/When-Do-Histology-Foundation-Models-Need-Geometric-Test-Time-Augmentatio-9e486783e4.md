---
title: "When Do Histology Foundation Models Need Geometric Test-Time Augmentation?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21565"
tags: ["D4 TTA", "病理基础模型", "熵路由"]
---

# When Do Histology Foundation Models Need Geometric Test-Time Augmentation?

基准9个病理基础模型与6个通用模型，发现D4测试时增强收益从+1.98点降至+0.50点，熵路由仅增强约13%样本即可回收大部分增益。

[阅读原文](https://arxiv.org/abs/2611.21565)

## 内容

arXiv:2611.21565v1 Announce Type: new
Abstract: Test-time augmentation (TTA) aggregates model predictions across multiple transformed views of an input during inference. Because histology images lack a canonical orientation, $D\_4$ TTA---pooling across the 8 rotations and reflections of a square---is a standard default in computational pathology. However, the rise of self-supervised histology foundation models (FMs) with inherent rotational invariance calls its continued utility into question. We benchmark 9 histology FMs and 6 general-purpose models across four patch-level and two whole-slide image (WSI) datasets. We find that $D\_4$ TTA remains a reliable post hoc improvement, but benefits diminish from $+1.98$ percentage points (pp) for general-purpose backbones to $+0.50$ pp for histology FMs on TCGA-UT, and shrink further for the largest models. To eliminate computational overhead, our experiments demonstrate that entropy routing---applying TTA selectively to uncertain predictions---recovers most of the gain while augmenting only ${\sim}13\%$ of samples. Finally, we show that patch-level TTA improvements do not transfer to slide-level multiple instance learning (MIL). Code: https://github.com/lars-chen/histology-tta
