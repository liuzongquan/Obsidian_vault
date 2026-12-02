---
title: "Investigating the Benefit of Transfer Learning from the Locus Coeruleus for Substantia Nigra Pars Compacta Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21229"
tags: ["迁移学习", "SNpc分割", "蓝斑"]
---

# Investigating the Benefit of Transfer Learning from the Locus Coeruleus for Substantia Nigra Pars Compacta Segmentation

评估从蓝斑迁移学习对黑质致密部分割的作用，发现无显著收益，Dice最高0.77。

[阅读原文](https://arxiv.org/abs/2611.21229)

## 内容

arXiv:2611.21229v2 Announce Type: replace-cross
Abstract: The substantia nigra pars compacta (SNpc) is a small midbrain nucleus that degenerates early in Parkinson's disease (PD). T1-weighted FLASH MRI enables its visualization and may support early detection of neurodegeneration. However, manual segmentation is difficult and time-consuming, and deep learning models often suffer from the limited availability of labeled data. Transfer learning (TL) may help by adapting pre-trained models to small datasets. We investigate whether TL from a model trained on the locus coeruleus (LC), a nucleus with a similar appearance in this sequence, improves SNpc segmentation. Several TL strategies were evaluated using a 3D U-Net. With as few as 5-14 labeled subjects, TL and training from scratch achieved similar performance, reaching a Dice similarity coefficient of up to 0.77, close to reported inter-rater agreement. No TL strategy differed significantly from training from scratch, suggesting that initialization from the LC offers no significant benefit for SNpc segmentation.
