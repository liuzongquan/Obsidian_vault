---
title: "Self-Supervised Pretraining for Label-Efficient Facial Expression Recognition using Smart Glasses"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05711"
tags: ["自监督预训练", "表情识别", "智能眼镜"]
---

# Self-Supervised Pretraining for Label-Efficient Facial Expression Recognition using Smart Glasses

论文在OCOsense眼镜记录上用掩码自编码预训练ViT，仅5%标签即超过全标签从零训练。

[阅读原文](https://arxiv.org/abs/2611.05711)

## 内容

arXiv:2611.05711v1 Announce Type: new
Abstract: Facial Expression Recognition (FER) on optomyographic (OMG) smart glasses such as OCOsense enables privacy-preserving, camera-free affect sensing for health and well-being. Most FER systems are fully supervised, i.e., they rely either on hand-crafted expert features with classical machine learning, or on end-to-end deep models trained from labelled data. Both depend on large quantities of labelled expressions, which are costly to collect and limit deployment in real-world, personalized settings. We investigate Self-Supervised Learning (SSL) as a route to label-efficient FER on these glasses. We pretrain a Vision Transformer with a masked-autoencoder objective on unlabelled OCOsense recordings and finetune it for five-class FER under person-independent cross-validation. Across label budgets from 5% to 100%, pretraining consistently improves performance; with only 5% of the labels, the pretrained model outperforms the from-scratch model trained with all labels. Our results show that SSL pretraining is a practical way to reduce labelling cost for smart eyewear FER, and we discuss the implications for future personalization and continual adaptation.
