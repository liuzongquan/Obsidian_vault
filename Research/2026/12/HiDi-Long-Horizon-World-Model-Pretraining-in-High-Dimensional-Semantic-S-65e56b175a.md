---
title: "HiDi: Long-Horizon World Model Pretraining in High-Dimensional Semantic Space"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04834"
tags: ["HiDi", "世界模型", "DINOv2特征"]
---

# HiDi: Long-Horizon World Model Pretraining in High-Dimensional Semantic Space

HiDi在冻结DINOv2-B的768维特征空间自回归生成驾驶视频，性能与Orbis 2相当且参数少2.4倍。

[阅读原文](https://arxiv.org/abs/2612.04834)

## 内容

arXiv:2612.04834v1 Announce Type: new
Abstract: Driving world models typically operate in highly compressed latent spaces learned with a reconstruction objective, trading away semantic structure for compactness. The high-dimensional features of frozen foundation encoders carry strong semantics, and representation autoencoders have shown that they can be generated directly for images. However, they are widely believed to be unsuited to long-horizon autoregressive generation, as rollouts degrade rapidly. In this work, we challenge this belief. We introduce HiDi, the first world model to generate long-horizon driving video autoregressively in the uncompressed 768-dimensional feature space of a frozen DINOv2-B encoder, with a single flow matching transformer and no feature compression. High dimensionality does not preclude long-horizon generation: short-chunk rollouts deteriorate in both 768- and 16-dimensional spaces. Predicting chunks of frames jointly lowers FVD at 16 s about eightfold over single-frame targets, and self-rollout fine-tuning reduces the remaining exposure bias. On four driving evaluation sets, HiDi is on par with the strongest prior model, Orbis 2, and surpasses it after self-rollout fine-tuning with a single predictor, 2.4x fewer parameters, about 40% less training data, and 2.1x faster generation. Its internal features retain the semantics of the encoder, reaching 61.6 mIoU on Cityscapes and 3.67 RMSE on KITTI depth, outperforming Orbis 2. Code and model weights will be released.
