---
title: "IGLOSS: Image Generation for Lidar Open-vocabulary Semantic Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.01361"
tags: ["IGLOSS", "激光雷达", "开放词表分割"]
---

# IGLOSS: Image Generation for Lidar Open-vocabulary Semantic Segmentation

IGLOSS用文本生成图像作原型匹配3D点特征，在nuScenes与SemanticKITTI取得SOTA零样本分割。

[阅读原文](https://arxiv.org/abs/2604.01361)

## 内容

arXiv:2604.01361v2 Announce Type: replace
Abstract: This paper presents a new method for the zero-shot open-vocabulary semantic segmentation (OVSS) of 3D automotive lidar data. To circumvent the recognized image-text modality gap that is intrinsic to approaches based on Vision Language Models (VLMs) such as CLIP, our method relies instead on image generation from text, to create prototype images. Given a 3D network distilled from a 2D Vision Foundation Model (VFM), we then label a point cloud by matching 3D point features with 2D image features of these prototypes. Our method is state-of-the-art for OVSS on nuScenes and SemanticKITTI. Code, pre-trained models and generated images are available at https://github.com/valeoai/IGLOSS.
