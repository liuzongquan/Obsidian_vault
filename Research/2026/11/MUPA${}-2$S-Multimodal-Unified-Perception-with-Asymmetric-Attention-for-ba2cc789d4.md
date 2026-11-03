---
title: "MUPA${}^2$S: Multimodal Unified Perception with Asymmetric Attention for Stress Assessment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01974"
tags: ["压力评估", "多模态", "非对称注意力"]
---

# MUPA${}^2$S: Multimodal Unified Perception with Asymmetric Attention for Stress Assessment

提出MUPA^2S多模态压力评估框架，统一处理面部视频与ECG，在58人数据集上验证融合效果。

[阅读原文](https://arxiv.org/abs/2611.01974)

## 内容

arXiv:2611.01974v1 Announce Type: cross
Abstract: Stress is a leading contributor to long-term physical and mental health decline. The automatic assessment of stress is a promising approach for continuous monitoring and mitigating human biases. However, the development of automated systems remains challenging due to the heterogeneity of physiological and behavioral signals. This paper presents MUPA${}^2$S, a multimodal framework for automatic stress assessment that combines facial video and ECG signals within a unified perception architecture. Both modalities are mapped into a shared token representation without modality-specific components, and processed through asymmetric attention comprising segment-local cross-attention and global self-attention across segment states. Experiments on a newly collected 58-subject stress dataset, evaluated under a stratified subject-level protocol, show that facial video achieves 69.44% test accuracy, while ECG-only performance remains close to chance under the proposed representation. Unified Video-ECG fusion achieves a test accuracy of 69.58% at approximately half the number of parameters of feature-level fusion, with negligible additional computational cost. Feature-level fusion does not exceed the video-only baseline, while unified input-level integration provides a parameter-efficient mechanism for jointly processing the two modalities.
