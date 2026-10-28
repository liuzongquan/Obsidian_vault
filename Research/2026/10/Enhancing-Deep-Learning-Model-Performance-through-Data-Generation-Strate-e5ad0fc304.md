---
title: "Enhancing Deep Learning Model Performance through Data Generation Strategies: Classification of Olive Tree Diseases"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35984"
tags: ["DCGAN", "橄榄树病害", "数据增强"]
---

# Enhancing Deep Learning Model Performance through Data Generation Strategies: Classification of Olive Tree Diseases

论文用DCGAN与CutMix等方法生成数据并比较三种分布策略，提升橄榄树病害分类准确率。

[阅读原文](https://arxiv.org/abs/2610.35984)

## 内容

arXiv:2610.35984v1 Announce Type: new
Abstract: Deep learning models are highly effective in a wide range of domains, particu larly in plant disease diagnosis. However, their performance is often limited by challenges such as insufficient data and class imbalance. In our work, we propose a comprehensive data generation strategy to overcome these limitations. First, we apply various data generation techniques, including traditional augmentation methods, CutMix, MixUp, and synthetic image generation using Deep Convolu tional Generative Adversarial Networks (DCGANs), to create new data samples. Second, we exploit this generated data in three scenarios: (S1) balancing class distribution in the original dataset, (S2) increasing the number of samples per class, and (S3) expanding the dataset while maintaining balanced classes. Third, we evaluate the impact of these data distributions (S1, S2, S3) on model perfor mance using the EfficientNetV2B0 architecture with pre-trained and fine-tuned weights. The experimental results show a substantial improvement in classifica tion accuracy, emphasizing the critical role of data diversity and class balance. These findings highlight the effectiveness and adaptability of the proposed strat egy of data generation and distribution for enhancing dataset quality, offering promising applications in plant disease detection and precision agriculture.
