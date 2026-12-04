---
title: "RNDP-MAE: Multi-scale Contrastive 3D Representation Learning from Point Clouds and RGB-D Images with Masked Autoencoders"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05486"
tags: ["RNDP-MAE", "点云", "RGB-D"]
---

# RNDP-MAE: Multi-scale Contrastive 3D Representation Learning from Point Clouds and RGB-D Images with Masked Autoencoders

提出RNDP-MAE自监督预训练框架，融合多尺度点云与RGB-D图像进行3D表征学习。

[阅读原文](https://arxiv.org/abs/2612.05486)

## 内容

arXiv:2612.05486v1 Announce Type: new
Abstract: Existing point cloud-based Masked Autoencoders (MAEs) often focus either on RGB images or depth data in isolation, failing to fully leverage the rich, complementary information present in corresponding rendered RGB-D (RGB and depth) images. These RGB-D images capture both colour and geometric features that are crucial for distinguishing semantically similar objects. To address this limitation, we propose RNDP-MAE, a self-supervised MAE pre-training framework that integrates multi-scale point clouds with RGB-D images to maximize mutual multi-scale 3D-2D feature correspondence. Our approach adopts two strategies: first, 2D semantic-guided masking with 2D-semantic reconstruction to distil learned 2D semantic knowledge from depth data into 3D point clouds. Second, multi-scale contrastive learning to enforce 3D-2D correspondence by maximizing agreement between visible token embeddings learned from point clouds and RGB images in a shared multi-scale feature space. This joint learning objective extracts geometric and colour features by combining the 3D-2D feature correspondence across modalities crucial for acquiring rich label-free learning supervisory signals from point clouds and images in a self-supervised fashion. Extensive experiments demonstrate that the proposed method surpasses the state-of-the-art approaches. Furthermore, ablation studies highlight the significance of using RGB-D images in conjunction and validate the potency of RNDP-MAE in capturing 3D-2D feature correspondences for transferable 3D representation learning.
