---
title: "A Mutual Information Perspective on Combining Sample-Wise and Feature-Wise Contrastive Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37018"
tags: ["对比学习", "互信息", "特征标准化"]
---

# A Mutual Information Perspective on Combining Sample-Wise and Feature-Wise Contrastive Learning

用统一互信息视角分析样本级与特征级对比学习，证明两轴互补并主张匹配前做特征标准化，图像与跨模态检索实验优于单一目标。

[阅读原文](https://arxiv.org/abs/2611.37018)

## 内容

arXiv:2611.37018v1 Announce Type: new
Abstract: Contrastive representation learning typically contrasts corresponding samples across two views, as in InfoNCE. However, the mutual information bound of sample-wise InfoNCE is limited by the number of negative samples and does not explicitly discourage redundancy across features. To address these issues, we study sample-wise and feature-wise contrastive learning through a common mutual information formulation to understand how to combine them. Our analysis of the feature axis reveals an additional penalty arising from the dependence and non-exchangeability of feature channels and motivates feature standardization before contrastive matching. The two objectives are complementary: the sample-wise objective distinguishes inputs, while the feature-wise objective promotes informative, non-redundant features. We prove that the mutual information captured along either axis lower-bounds the mutual information between the full embedding matrices, providing a principled basis for combining the two objectives. Our extensive experiments across image representation learning and cross-modal retrieval demonstrate that the combined objective improves over either objective alone and outperforms existing self-supervised learning methods in frozen-representation evaluations.
