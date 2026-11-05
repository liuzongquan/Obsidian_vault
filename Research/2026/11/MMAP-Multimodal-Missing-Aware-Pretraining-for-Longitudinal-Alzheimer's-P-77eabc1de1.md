---
title: "MMAP: Multimodal Missing-Aware Pretraining for Longitudinal Alzheimer's Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.26617"
tags: ["MMAP", "缺失模态", "阿尔茨海默"]
---

# MMAP: Multimodal Missing-Aware Pretraining for Longitudinal Alzheimer's Prediction

提出MMAP缺失感知多模态对齐预训练，在阿尔茨海默分期与淀粉样蛋白预测上优于基线。

[阅读原文](https://arxiv.org/abs/2609.26617)

## 内容

arXiv:2609.26617v2 Announce Type: replace
Abstract: Clinical decision making heavily relies on predicting the disease progression trajectory by seeking to understand patient's health status which is characterised by multimodal medical data. AI holds great potential for learning useful representations from multimodal medical data to predict disease progression and aid clinical decision making. However, development of predictive AI models is constrained by missing modalities and incomplete tabular data frequently occurring in medical datasets. In addition, disease labels alone may only provide limited supervisory signals for learning representations from high-dimensional multimodal data. Here, we present MMAP, a novel Multimodal Missing-aware Alignment Pretraining method for learning image-tabular representations from incomplete data. An image encoder is pretrained with efficient sigmoid contrastive learning combined with generative reconstruction. A tabular encoder is built upon a tabular foundation model. A missing token generator enables the two encoders to take incomplete data as input, enabling the model to be robust against missing modalities, either with missing images or missing tabular data. We evaluate the clinical usefulness of the learnt multimodal representations on two challenging longitudinal clinical tasks for Alzheimer's disease: predicting disease stage conversion and predicting amyloid status. The proposed method outperforms strong multimodal and unimodal baselines.
