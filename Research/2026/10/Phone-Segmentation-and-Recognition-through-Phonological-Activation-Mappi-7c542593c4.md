---
title: "Phone Segmentation and Recognition through Phonological Activation Mapping"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.09020"
tags: ["音素分割", "语音自监督", "特征映射"]
---

# Phone Segmentation and Recognition through Phonological Activation Mapping

提出基于语音自监督模型的音素激活映射SPAM，配轻量无梯度预测头，少量标注即可分割与识别音素。

[阅读原文](https://arxiv.org/abs/2607.09020)

## 内容

arXiv:2607.09020v2 Announce Type: replace-cross
Abstract: Phone segmentation and recognition are inherently related tasks, yet modern approaches typically model them separately. We argue that phonetic structure is already latent in the representations of self-supervised speech models (S3Ms), so one only needs to steer them to solve both tasks. We leverage S3M-based Phonological Activation Mapping (SPAM), which maps each S3M representation frame to a vector of phonological feature activations, such as voicing and nasality. On top of SPAM, we introduce two simple but effective lightweight, gradient-descent-free prediction heads: a recognition head and a segmentation head. Our method requires less than a minute of phonetic transcriptions, and the recognition head generalizes to phones unseen during training. Across a diverse range of datasets, our approach attains strong segmentation performance.
