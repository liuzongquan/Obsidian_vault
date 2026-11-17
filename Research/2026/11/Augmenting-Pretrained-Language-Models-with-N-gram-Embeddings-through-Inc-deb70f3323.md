---
title: "Augmenting Pretrained Language Models with N-gram Embeddings through Incremental Training"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20415"
tags: ["n-gram嵌入", "增量训练", "缩放技术"]
---

# Augmenting Pretrained Language Models with N-gram Embeddings through Incremental Training

论文研究将n-gram嵌入增量训练到现有LLM，发现最佳配置与预训练不同，知识主要写入嵌入且骨干能力保留。

[阅读原文](https://arxiv.org/abs/2611.20415)

## 内容

arXiv:2611.20415v1 Announce Type: new
Abstract: As a new scaling technique for large language models, the n-gram embedding improves the base ability of a model while adding almost no inference cost. Mainstream research realizes it through joint training of the n-gram embedding with the backbone, which severely restricts the settings in which an n-gram embedding can be used. We therefore propose training an n-gram embedding onto an existing model through incremental training, to extend where the technique can deliver value. Specifically, we explore several settings of the n-gram embedding under incremental training---the learning rate of the embedding, the vocabulary size, and the injection position---and train an n-gram embedding onto the existing model under the best configuration. Experiments show that the best configuration under incremental training does not fully coincide with that under pretraining; moreover, the incrementally trained knowledge is written predominantly into the n-gram embedding, while the general ability of the backbone is retained throughout this training process.
