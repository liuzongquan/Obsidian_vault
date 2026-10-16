---
title: "Teaching DINOv3 About Partial 3D Geometry: A Self-Supervised Geometry-Aware Approach"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21802"
tags: ["DINOv3", "部分形状匹配", "LoRA自监督"]
---

# Teaching DINOv3 About Partial 3D Geometry: A Self-Supervised Geometry-Aware Approach

论文用LoRA自监督微调DINOv3特征，使其适应部分3D形状匹配，并达到SOTA。

[阅读原文](https://arxiv.org/abs/2610.21802)

## 内容

arXiv:2610.21802v1 Announce Type: new
Abstract: Partial shape matching is a crucial yet underexplored problem in 3D vision, with significant relevance to real-world scenarios where shapes are often only partially observed. Existing feature descriptors face difficulties in this setting, as traditional representations either struggle with the boundaries of partial shapes or heavily depend on the shape's spatial position. While existing approaches have employed DINO features for partial shape matching, these features are not inherently suited for handling partial observations. In this work, we propose a method to refine DINO features using LoRA-based self-supervised learning, enabling the generation of feature descriptors that are robust to partiality. Our features substantially improve performance on partial shape matching compared to traditional or vision foundation features. Additionally, when integrated into existing partial shape matching pipelines, we achieve state-of-the-art results on partial shape matching and left-right prediction benchmarks.
