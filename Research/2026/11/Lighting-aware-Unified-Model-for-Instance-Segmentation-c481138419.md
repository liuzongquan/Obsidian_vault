---
title: "Lighting-aware Unified Model for Instance Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.20436"
tags: ["LCA适配器", "实例分割", "光照鲁棒"]
---

# Lighting-aware Unified Model for Instance Segmentation

提出LCA双分支适配器，融合RGB与对比图增强分割光照鲁棒性，无需微调主干，并发布Unity合成数据集。

[阅读原文](https://arxiv.org/abs/2605.20436)

## 内容

arXiv:2605.20436v3 Announce Type: replace
Abstract: Foundation models like the Segment Anything Model (SAM) demonstrate impressive zero-shot generalization but frequently degrade under diverse real-world illumination, particularly for instance segmentation. In this work, we address this limitation by developing Lighting Convolutional-Attention (LCA), an adapter module that enhances segmentation robustness without fine-tuning the heavy backbone. LCA employs a dual-branch architecture to process RGB features alongside contrast maps, enabling physically motivated sensitivity to structural changes rather than illumination artifacts. We optimize LCA through a pairwise training strategy, introducing a targeted loss term that explicitly penalizes discrepancies between clean images and their corresponding illumination variants. To evaluate and support this architecture, we conduct a comprehensive empirical study across multiple existing benchmarks and present a novel Unity-based synthetic dataset specifically designed to accurately replicate complex real-world lighting conditions. Extensive experimental results demonstrate that our approach successfully bridges the domain gap, delivering superior lighting-robust segmentation.
