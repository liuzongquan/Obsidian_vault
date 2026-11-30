---
title: "Do Segmentation Encoders Learn Diagnostic Representations? A Skin-Lesion Classification Study"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36242"
tags: ["SAM2编码器", "皮肤病变分类", "表征评估"]
---

# Do Segmentation Encoders Learn Diagnostic Representations? A Skin-Lesion Classification Study

研究评估SAM2与MedSAM2冻结编码器的皮肤病变分类表征，发现DINOv2平均宏F1最强。

[阅读原文](https://arxiv.org/abs/2611.36242)

## 内容

arXiv:2611.36242v1 Announce Type: new
Abstract: Promptable segmentation foundation models transfer well across segmentation tasks, but their usefulness as image-level diagnostic representations remains unclear. We evaluate whether SAM2/Hiera-based encoders can serve as frozen embeddings for skin-lesion classification. The original SAM2 encoder and a medically fine-tuned MedSAM2 encoder are compared with DINOv2 across multiple dermatology datasets using a common frozen-feature protocol and lightweight downstream classifiers. SAM2-derived embeddings transfer partially to diagnosis, and the medically fine-tuned MedSAM2 improves over the original SAM2 encoder on average. However, DINOv2 achieves the strongest average macro-F1 and obtains the highest point estimate on all evaluated datasets. These results suggest that medical segmentation fine-tuning can improve representation transfer, but segmentation-oriented pretraining does not necessarily yield the most discriminative embeddings for skin-lesion classification.
