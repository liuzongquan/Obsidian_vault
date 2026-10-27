---
title: "VaViT: Vanilla ViT for Automotive Point Cloud Semantic Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.31177"
tags: ["VaViT", "点云分割", "车载激光雷达"]
---

# VaViT: Vanilla ViT for Automotive Point Cloud Semantic Segmentation

用普通非层次ViT完成大规模车载激光雷达点云分割，在nuScenes等数据集媲美SOTA。

[阅读原文](https://arxiv.org/abs/2605.31177)

## 内容

arXiv:2605.31177v2 Announce Type: replace
Abstract: Plain Transformers have become the de-facto architecture for processing text, audio, image, and video, offering a unified backbone for multimodal learning. However, state-of-the-art architectures for point cloud semantic segmentation remain dominated by U-Nets architectures where convolutions are interleaved with local or windowed attentions. In this work, we show how to effectively leverage vanilla, non-hierarchical ViTs for the segmentation of large-scale automotive lidar scenes. We bridge the performance gap thanks to a carefully designed tokenizer, a lightweight decoder segmentation head, and tailored data augmentations. Our approach, VaViT, for Vanilla ViT, matches or exceeds the performance of state-of-the-art methods while maintaining the simplicity of ViT architecture. We provide extensive evaluations on nuScenes, SemanticKITTI, and Waymo Open Dataset to validate the efficiency of our method. Code and pre-trained models are available at https://github.com/valeoai/VaViT.
