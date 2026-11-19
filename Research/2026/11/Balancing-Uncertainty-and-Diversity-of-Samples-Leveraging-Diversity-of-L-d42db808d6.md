---
title: "Balancing Uncertainty and Diversity of Samples: Leveraging Diversity of Least, High Confidence Samples for Effective Active Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.22169"
tags: ["主动学习", "混合采样", "数据标注"]
---

# Balancing Uncertainty and Diversity of Samples: Leveraging Diversity of Least, High Confidence Samples for Effective Active Learning

提出兼顾不确定性与多样性的混合采样主动学习方法LCD。

[阅读原文](https://arxiv.org/abs/2605.22169)

## 内容

arXiv:2605.22169v2 Announce Type: replace
Abstract: Deep learning models, including Convolutional Neural Networks (CNNs) and Vision Transformers (ViTs), have achieved state-of-the-art performance on various computer vision tasks such as object classification, detection, segmentation, generation, and more. However, these models are data-hungry as they require more training data to learn millions or billions of parameters. Especially for supervised learning tasks, curating a large number of labeled samples for model training is an expensive and time-consuming task. Active Learning (AL) has been used to address this problem for many years. Existing active learning methods aim to choose the samples for annotation from a pool of unlabeled samples that are either diverse or uncertain. Choosing such samples may hinder the model's performance as we pool based on one dimension, i.e., either diverse or uncertain. In this paper, we propose four novel hybrid sampling methods for pooling both easy and hard samples, which are also diverse. To verify the efficacy of the proposed methods, extensive experiments are conducted using high- and low-confidence samples separately. We observe from our experiments that the proposed hybrid sampling method, Least Confident and Diverse (LCD), consistently performs better than state-of-the-art methods. It is observed that selecting uncertain and diverse instances helps the model learn more distinct features. The code related to this study will be available at https://github.com/vipularya135/LCD.
