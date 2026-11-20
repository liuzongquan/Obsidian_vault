---
title: "Contactless Estimation of Respiratory Frequency Using 3D-CNN on Thermal Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26367"
tags: ["呼吸频率", "3D-CNN", "热成像"]
---

# Contactless Estimation of Respiratory Frequency Using 3D-CNN on Thermal Images

用3D卷积网络直接从原始热成像视频估计呼吸频率，免ROI跟踪，验证集R²约0.61。

[阅读原文](https://arxiv.org/abs/2611.26367)

## 内容

arXiv:2611.26367v1 Announce Type: new
Abstract: Monitoring physiological parameters such as respiratory rate ($f\_R$) is essential for diagnosing and managing various pathological conditions. Thermal imaging offers a promising contactless alternative to traditional methods, which often rely on partially invasive sensors or obtrusive wearable systems. However, existing approaches for $f\_R$ estimation from thermal signals typically require extensive pre-processing and manual or semi-automatic region-of-interest (ROI) tracking, limiting their practical applicability. This study proposes a deep learning-based method for estimating $f\_R$ directly from thermal videos, eliminating the need for complex pre-processing and ROI tracking. A 3D Convolutional Neural Network (3D-CNN) is developed to operate on raw thermal video data. To address challenges related to small datasets, the model is trained using data augmentation and transfer learning from synthetic datasets. Experimental results demonstrate that the proposed approach achieves a validation $R^2$ score of approximately 0.61 on both pre-processed and raw thermal videos. By simplifying the workflow, this method holds promise for enhancing the feasibility of thermal imaging in real-world applications, such as remote healthcare and driver monitoring in automotive applications.
