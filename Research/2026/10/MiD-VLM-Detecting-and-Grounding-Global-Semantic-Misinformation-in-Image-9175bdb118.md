---
title: "MiD-VLM: Detecting and Grounding Global Semantic Misinformation in Image-Caption Pairs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32967"
tags: ["MiD-VLM", "图文失实", "Qwen2-VL"]
---

# MiD-VLM: Detecting and Grounding Global Semantic Misinformation in Image-Caption Pairs

融合SigLIP与DINOv2特征并LoRA微调Qwen2-VL，检测图文全局语义失实，DGM4+二分类F1达0.9679。

[阅读原文](https://arxiv.org/abs/2610.32967)

## 内容

arXiv:2610.32967v1 Announce Type: new
Abstract: Semantic misinformation can arise when an authentic image is paired with a caption that changes or distorts its narrative. Because the image itself may contain no visible signs of manipulation, methods designed to detect pixel-level artifacts can miss these misleading image-caption pairs. We study this problem using DGM4+, a dataset designed to evaluate the detection of global scene and semantic inconsistencies. We propose a multimodal model that combines image-text representations from SigLIP with visual scene features from DINOv2 through a projection MLP, and adapts Qwen2-VL-7B using LoRA. The model jointly predicts whether an image-caption pair is authentic, identifies the manipulation type, and grounds the misleading caption tokens. On the DGM4+ validation split, the model achieves an F1 score of $0.9679$ for binary authenticity classification. These results suggest that parameter-efficient adaptation of vision-language models is promising for detecting semantic inconsistencies, while also motivating further work on precise token-level grounding.
