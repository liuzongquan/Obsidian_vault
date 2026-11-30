---
title: "Hybrid ConvNeXt-Swin Model for AI Image Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36298"
tags: ["ConvNeXt", "Swin", "AI图像检测"]
---

# Hybrid ConvNeXt-Swin Model for AI Image Detection

提出并联ConvNeXt-Tiny与Swin-Tiny并融合注意力的AI生成图像检测框架，加入灰度第四通道。

[阅读原文](https://arxiv.org/abs/2611.36298)

## 内容

arXiv:2611.36298v1 Announce Type: new
Abstract: The rapid advancement of generative artificial intelligence has made it possible to produce highly realistic images that can be difficult to distinguish from authentic ones. This study presents a deep learning framework for detecting AI-generated images by combining complementary visual representations. To improve the robustness of the model, data augmentation is applied during training, while a four-channel input representation is introduced by combining the original RGB channels with an additional grayscale channel. This allows the model to capture both color information and luminance-based structural patterns that may help reveal subtle image artifacts. The proposed framework employs two pretrained backbones, ConvNeXt-Tiny and Swin-Tiny, in parallel to learn complementary features, with ConvNeXt-Tiny focusing on local spatial patterns and Swin-Tiny capturing broader contextual relationships. An attention-based feature fusion module is then used to adaptively combine the features learned by the two networks before classification. The fused representation is finally passed to a fully connected classifier to distinguish between AI-generated and human-created images. Experimental results show that the proposed approach can identify subtle visual artifacts and structural inconsistencies while achieving better generalization than the individual backbone models. Overall, the findings demonstrate the potential of combining multi-channel image representations with complementary CNN and Transformer-based features for more reliable AI-generated image detection.
