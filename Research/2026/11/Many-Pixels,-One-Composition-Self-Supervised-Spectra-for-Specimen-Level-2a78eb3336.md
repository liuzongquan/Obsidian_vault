---
title: "Many Pixels, One Composition: Self-Supervised Spectra for Specimen-Level Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06096"
tags: ["高光谱成像", "自监督编码器", "元素成分回归"]
---

# Many Pixels, One Composition: Self-Supervised Spectra for Specimen-Level Prediction

用自监督像素级编码器加轻量注意力回归头，从高光谱图像预测样本元素成分，优于光谱匹配与均值光谱基线。

[阅读原文](https://arxiv.org/abs/2611.06096)

## 内容

arXiv:2611.06096v1 Announce Type: new
Abstract: Can hyperspectral (HS) imaging be used to predict the elemental composition of physical specimens found on the Earth's surface? We approach this problem as a supervised regression task, using an open dataset of specimens, each comprising a HS cube and elemental characterization. In particular, we train an encoder in a self-supervised fashion that operates on pixel-level; then freeze the encoder and train a lightweight attention-based regression head in a supervised manner, by pairing many representations of a given specimen with its corresponding elemental label. In test specimens, our approach significantly outperforms traditional spectral matching and unmixing baselines. It also outperforms supervised learning models based on the mean spectrum (of similar model capacity), while full model fine-tuning achieves the strongest performance, at substantially higher model capacity.
