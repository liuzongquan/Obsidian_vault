---
title: "Few-Shot Visual Species Recognition with Synthesized Species Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03816"
tags: ["少样本识别", "物种识别", "合成数据"]
---

# Few-Shot Visual Species Recognition with Synthesized Species Images

用现成多模态大模型合成物种图像并以双层优化学习样本权重，六个少样本物种识别基准提升约5%。

[阅读原文](https://arxiv.org/abs/2612.03816)

## 内容

arXiv:2612.03816v1 Announce Type: new
Abstract: Few-shot visual species recognition (VSR) suffers from a scarcity of training data, driven by the niche expertise required for annotation and the lack of imagery for underrepresented species. To address this data scarcity issue, we explore synthetic data augmentation (SDA) that uses off-the-shelf Large Multimodal Models (LMMs) to synthesize training images. Contrasting to existing SDA methods, which develop sophisticated models for species image generation, LMMs readily produce abundant high-quality images via either text-to-image or image-to-image generation. However, synthesized images often exhibit morphological artifacts that degrade model training. To automatically differentiate beneficial from detrimental synthetic samples during training, we propose Bi-level Optimization with Image Synthesis and Reweighting (BOISR) that jointly optimizes model parameters and learns per-instance weights. The weights are applied to individual training examples and learned based on their contributed performance gains on the few-shot labeled images. That said, BOISR uses the few-shot images for both training and validation, resolving the data-exhaustion dilemma known in few-shot learning. Extensive experiments show that BOISR significantly outperforms prior works, e.g., +5\% accuracy gains over the most recent SDA method across six challenging VSR benchmarks.
