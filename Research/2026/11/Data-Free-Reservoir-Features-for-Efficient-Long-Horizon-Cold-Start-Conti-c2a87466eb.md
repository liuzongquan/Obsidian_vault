---
title: "Data-Free Reservoir Features for Efficient Long-Horizon Cold-Start Continual Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.27095"
tags: ["CIRCLE", "冷启动持续学习", "储备池特征"]
---

# Data-Free Reservoir Features for Efficient Long-Horizon Cold-Start Continual Learning

提出不拟合图像数据的固定二维储备池特征加流式LDA头，冷启动类增量学习显著更强。

[阅读原文](https://arxiv.org/abs/2606.27095)

## 内容

arXiv:2606.27095v2 Announce Type: replace-cross
Abstract: Cold-start exemplar-free class-incremental learning requires learning a growing set of classes without replay, external pretraining, or a large initial task. Existing cold-start methods typically either train the backbone throughout the stream and compensate for semantic drift, or freeze a backbone after the first task, producing features biased toward the initial classes. These choices also create a computational tension: drift-compensation methods require repeated backbone training and increasingly expensive updates as the task horizon grows, while frozen-backbone methods are cheap but weak under cold start. We study a third option: a feature extractor that is never fit to image data at all. We propose CIRCLE, a class-incremental classifier built from fixed bidirectional two-dimensional reservoir features, adapted from BiRC2D for image classification, and streaming linear discriminant analysis heads. CIRCLE groups multiple random reservoir instantiations into feature ensembles and averages the softmax outputs of independent SLDA heads, yielding a tunable bias-variance tradeoff between richer random features and prediction-level ensembling. Because the feature extractor is fixed and the head admits streaming closed-form updates, CIRCLE performs sample-wise training without replay, task-boundary information, or backbone backpropagation. On CIFAR-100, TinyImageNet, ImageNet-Subset, and ImageNet-1k, CIRCLE is competitive at 10-20 task splits and substantially outperforms strong CS-EFCIL baselines at 50, 100, and 500 task splits, while training much faster than trained-backbone drift-compensation methods. Ablations show that our adapted BiRC2D extractor, SLDA head, and balanced ensembling each contribute to performance. Further experiments measure the effect of feature dimensionality.
