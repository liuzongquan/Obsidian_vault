---
title: "Texture-Aware Strategies for Subregion Style Transfer Augmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33910"
tags: ["风格迁移增广", "纹理感知", "数据增强"]
---

# Texture-Aware Strategies for Subregion Style Transfer Augmentation

提出按纹理响应优先选择子区域做风格替换的增广框架，并加入随机辅助区域以提升分类精度与鲁棒性。

[阅读原文](https://arxiv.org/abs/2610.33910)

## 内容

arXiv:2610.33910v1 Announce Type: new
Abstract: A common strategy for data augmentation is to apply style transfer on training images to enrich appearance variations. Recent approaches have combined style augmentation with random erasing by selectively replacing image subregions with style-transferred patches. However, existing methods rely on uniformly random region selection or fixed geometric constraints, which may fail to cover informative texture patterns and limit augmentation diversity. To address these limitations, we propose a texture-aware subregion style augmentation framework that prioritizes regions with strong texture responses for style replacement. Furthermore, we extend this framework with a hybrid region strategy that combines a texture-driven region with an auxiliary random region, implicitly enabling more diverse style perturbations. Experiments demonstrate that our approach achieves higher classification accuracy and improves robustness compared with existing style-based augmentation methods.
