---
title: "Segmenting Geometric Textures of 3D Meshes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08897"
tags: ["几何纹理分割", "SAM3微调", "3D网格"]
---

# Segmenting Geometric Textures of 3D Meshes

提出3D网格中层级几何纹理分割方法，构建新基准并微调SAM3，配合DINO聚类升维到3D。

[阅读原文](https://arxiv.org/abs/2611.08897)

## 内容

arXiv:2611.08897v1 Announce Type: cross
Abstract: Recognizing geometric texture patterns on 3D models is critical for applications such as heritage protection, model editing, and 3D printing. Existing 3D model segmentation methods predominantly focus on identifying high-level semantic parts, thereby failing to capture middle-level textures. While recent Vision-Language Models can perform image segmentation with appropriate text prompts, they still struggle to recognize 3D geometric textures. In this work, we present a method that segments 3D mesh models based on middle-level geometric textures. We further introduce a new geometric texture segmentation benchmark and fine-tune SAM3 accordingly. The segmented texture regions are then clustered based on DINO feature similarity and lifted from 2D to 3D. Additionally, we develop an interactive tool to enable both 3D model editing based on our segmentation results and model retrieval from the dataset based on geometric and texture similarity. Experiments demonstrate that our method significantly outperforms existing methods in segmenting geometric textures and can facilitate various applications.
