---
title: "Advanced Synthetic Image Detection Using Hybrid Feature Extraction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32538"
tags: ["合成图像检测", "CBAM", "DCT打分"]
---

# Advanced Synthetic Image Detection Using Hybrid Feature Extraction

结合CBAM与ResNet50及DCT选择性块分析检测AI生成图像，声称取得较高分类准确率。

[阅读原文](https://arxiv.org/abs/2611.32538)

## 内容

arXiv:2611.32538v1 Announce Type: new
Abstract: In the realm of generative AI, models such as GANs, MidJourney, DALL-E, and others have been continuously evolving to generate increasingly lifelike images. This rapid advancement has created an urgent need for robust methods to distinguish between real and AI-generated images. This paper proposes a novel approach for the detection of synthetic images by employing deep learning techniques for feature analysis. The proposed architecture classifies images by identifying variations that generative models struggle to replicate, particularly fine-grained textures and complex object features. Deformations in complexes are examined with the help of the CBAM architecture along with ResNet50. We have performed a selective patch-based analysis using Discrete Cosine Transform (DCT) scoring, extracting the regions with the most and least complexity for further processing with an SRM Module and ResNet50 module. Experimental results show that our approach achieves high accuracy in classifying real-world images from synthetic ones, contributing to the development of more reliable detection frameworks.
