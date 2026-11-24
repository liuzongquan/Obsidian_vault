---
title: "Age and Gender Estimation from Face and Ocular Smartphone Images via Identity Transfer and Ordinal Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30850"
tags: ["年龄估计", "眼部图像", "序数学习"]
---

# Age and Gender Estimation from Face and Ocular Smartphone Images via Identity Transfer and Ordinal Learning

研究人脸与眼部手机图像年龄性别估计，引入序数损失，眼部年龄1-off准确率达93.1%。

[阅读原文](https://arxiv.org/abs/2611.30850)

## 内容

arXiv:2611.30850v1 Announce Type: new
Abstract: We investigate the transferability of identity-recognition representations to gender and age estimation from face and ocular images. Three CNNs of varying complexity, pre-trained for face or ocular identity recognition, are evaluated using fixed features with SVMs and end-to-end adaptation. Experiments use 11,299 frontal smartphone images from Adience, following its predefined five-fold protocol and subject-disjoint validation. Results show that domain-matched identity pre-training outperforms direct ImageNet and scratch initialisation in end-to-end training, while combining both ocular regions narrows the gap with full-face estimation, especially for age. We additionally introduce an ordinal loss that exploits the ordering of age groups and consistently improves 1-off accuracy across architectures and input regions. Across the evaluated configurations, best gender accuracies reach 88.1% for the face and 82.9% for combined ocular regions, while age estimation reaches 59.0% exact and 93.1% 1-off accuracy for ocular images, versus 57.6% and 95.2% for the full face. To our knowledge, these are the highest ocular age accuracies reported on Adience.
