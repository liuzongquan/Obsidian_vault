---
title: "ResBM: Residual Bottleneck Models for Low-Bandwidth Pipeline Parallelism"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.11947"
tags: ["ResBM", "流水线并行", "激活压缩"]
---

# ResBM: Residual Bottleneck Models for Low-Bandwidth Pipeline Parallelism

提出ResBM在流水线边界使用残差瓶颈，实现100-128倍激活压缩并降低低带宽训练损失。

[阅读原文](https://arxiv.org/abs/2604.11947)

## 内容

arXiv:2604.11947v2 Announce Type: replace-cross
Abstract: Unlocking large-scale, low-bandwidth decentralized training could utilize otherwise untapped compute resources. In centralized settings, large-scale multi-node training is primarily enabled by data and pipeline parallelism, two techniques that typically rely on high-bandwidth communication. While efficient methods now exist for decentralized data parallelism, pipeline parallelism remains a major challenge. Recent efforts, such as Subspace Models (SM), report up to 100x activation compression but must constrain the embedding and every transformer block before the last pipeline boundary to a shared low-rank subspace. Bottleneck layers, as in SWARM parallelism, compress only at pipeline boundaries but interrupt the residual identity path, degrading training at aggressive compression rates or with many boundaries. We propose the Residual Bottleneck Model (ResBM), which combines the strengths of both: a residual encoder-decoder bottleneck applied only at pipeline boundaries, trained end-to-end with standard optimizers, that preserves an explicit low-rank identity path across them. In experiments with models of up to 8B parameters and training runs of up to 11B tokens on large-scale web datasets, we show that ResBM achieves the lowest loss among evaluated methods at extreme compression rates of 100x and 128x. Although the authors of SM have reported little or no degradation from activation compression, our longer-horizon, optimizer-matched evaluations reveal a measurable loss gap for every compression method evaluated, including ResBM. However, ResBM consistently exhibits the smallest such gap relative to uncompressed baselines. Its loss gap remains approximately constant during later training, whereas SM's appears to grow over the evaluated horizon. We therefore position ResBM as a new state of the art for extreme activation compression in low-bandwidth pipeline-parallel training.
