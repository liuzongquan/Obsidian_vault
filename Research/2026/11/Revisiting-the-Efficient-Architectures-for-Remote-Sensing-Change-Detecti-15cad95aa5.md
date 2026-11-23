---
title: "Revisiting the Efficient Architectures for Remote Sensing Change Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.05882"
tags: ["变化检测", "早期融合", "遥感"]
---

# Revisiting the Efficient Architectures for Remote Sensing Change Detection

提出早期融合时序数据并用无参数多尺度特征融合替代解码器的变化检测方法，在四个数据集上兼顾精度与预测速度。

[阅读原文](https://arxiv.org/abs/2602.05882)

## 内容

arXiv:2602.05882v2 Announce Type: replace
Abstract: Being a cornerstone of temporal analysis, change detection has been playing a pivotal role in modern earth observation. Existing change detection methods rely on the Siamese encoder to individually extract temporal features followed by temporal fusion. Subsequently, these methods design sophisticated decoders to improve the change detection performance without taking into consideration the complexity of the model. These aforementioned issues intensify the overall computational cost as well as the network's complexity which is undesirable. Alternatively, few methods utilize the early fusion scheme to combine the temporal images. These methods prevent the extra overhead of Siamese encoder, however, they also rely on sophisticated decoders for better performance. In addition, these methods demonstrate inferior performance as compared to late fusion based methods. To bridge these gaps, we introduce a simple and effective method for the change detection task. The proposed method performs the early fusion of the temporal data and replaces the decoder with a parameter-free multiscale feature fusion module thereby significantly reducing the overall complexity of the model. Our method demonstrates the optimal balance between change detection performance and the prediction speed across a variety of encoder architectures. Extensive experimentation on four challenging change detection datasets reveals the effectiveness of the proposed method.
