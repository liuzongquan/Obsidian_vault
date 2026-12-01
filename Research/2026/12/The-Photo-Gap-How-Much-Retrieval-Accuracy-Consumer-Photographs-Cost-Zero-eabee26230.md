---
title: "The Photo Gap: How Much Retrieval Accuracy Consumer Photographs Cost Zero-Shot Fashion Encoders"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41388"
tags: ["Photo Gap", "服装检索", "零样本编码器"]
---

# The Photo Gap: How Much Retrieval Accuracy Consumer Photographs Cost Zero-Shot Fashion Encoders

系统评估7个公开编码器在消费者照片到商品图检索的落差，提出照片鸿沟指标。

[阅读原文](https://arxiv.org/abs/2611.41388)

## 内容

arXiv:2611.41388v1 Announce Type: new
Abstract: Matching a garment to its catalog entry from a photograph is a routine component of visual search, styling and resale products, and in practice it is built on an image encoder used as released, without task-specific training. Such systems are tuned and demonstrated on catalog imagery, yet the photographs they receive from users are taken on phones, in homes, by people. We measure what that difference costs. Seven publicly released encoders (CLIP ViT-B/32, CLIP ViT-L/14, SigLIP ViT-B/16, FashionCLIP, Marqo-FashionCLIP, Marqo-FashionSigLIP and DINOv2) are evaluated zero-shot on the DeepFashion Consumer-to-Shop benchmark: 47,434 consumer photographs queried against 22,669 catalog images of 16,941 items. Recall@10 ranges from 7.9% to 46.6%. To separate the difficulty of the photograph from the difficulty of the item, we add a control in which catalog images of the same 4,152 garments serve as queries against the same gallery. On identical items the best encoder reaches 75.7% Recall@10 from a catalog query and 50.5% from a consumer query; we call the 25-point difference the photo gap. For the other vision-language encoders the gap is 29 to 40 points, and for DINOv2 it is 45. Three further observations order the options available to a practitioner: the pretraining recipe of the base model is worth as much as fashion fine-tuning (a general SigLIP ViT-B/16 matches the fashion-tuned Marqo-FashionCLIP); model scale buys little (CLIP ViT-L/14 improves on ViT-B/32 by 1.7 points of Recall@1); cropping to the garment recovers about a quarter of the gap; and lower-body garments are retrieved at half the rate of tops and dresses by every model. Code reproducing every figure is released.
