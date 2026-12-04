---
title: "Partial FC: Training 10 Million Identities on a Single Machine"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2010.05222"
tags: ["Partial FC", "大规模分类头", "人脸识别"]
---

# Partial FC: Training 10 Million Identities on a Single Machine

提出Partial FC大规模softmax近似，保留全部正类中心并每批随机采样负类，单台8卡机器扩展至6400万类，IJB-C在FAR=1e-4下达97.2% TAR。

[阅读原文](https://arxiv.org/abs/2010.05222)

## 内容

arXiv:2010.05222v5 Announce Type: replace
Abstract: Training face recognition models with millions of identities is bottlenecked by the classification head: classifier storage, logit memory, and computation grow linearly with class count, making full softmax impractical even when the backbone fits in memory. We present Partial FC (PFC), an approximation to large-class softmax that keeps every positive class center while activating only a random subset of negatives per mini-batch. PFC partitions the classifier across GPUs and samples within each owned shard: sampling shrinks local GEMMs and logits, while permanent ownership removes classifier-gradient synchronization without feature retrieval. Our system scales to 64M classes on one eight-GPU machine. Moderate sampling rates match full-softmax accuracy, reaching 97.2\% TAR on IJB-C (FAR $=10^{-4}$) and 94.0\% on ICCV21-MFR (FAR $=10^{-6}$). Under 40\% label flips, PFC with conflict filtering lifts MFR TAR from 43.9\% to 80.2\%, and on long-tailed data PFC raises TAR from 87.4\% to 92.0\% overall.
