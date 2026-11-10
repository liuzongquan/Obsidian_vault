---
title: "Tevatron-Elastic: A Unified Abstraction for Training Elastic Retrievers and Rerankers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.08809"
tags: ["弹性检索", "MLTC", "重排器"]
---

# Tevatron-Elastic: A Unified Abstraction for Training Elastic Retrievers and Rerankers

提出统一抽象Tevatron-Elastic训练弹性检索器与重排器，将Matryoshka嵌入、早退和LTC纳入同一框架并训练20个检查点。

[阅读原文](https://arxiv.org/abs/2608.08809)

## 内容

arXiv:2608.08809v2 Announce Type: replace
Abstract: A single model scale challenges the flexibility of a production retrieval system: some settings need it faster, others need a smaller index, and the right trade-off changes with the workload. In the context of information retrieval (IR), a transformer-based model can be made smaller in three ways --- using fewer layers, passing fewer tokens through the upper layers, or producing a shorter embedding --- and each way saves a different resource. These options have been studied in isolation, each as its own method with its own code and training setup, which makes them hard to combine or adapt to a new model. In this work, we present Tevatron-Elastic to bring all three under one unified abstraction: a single object names any size the model can run at, and a short schedule lists the sizes to train. Training then produces one checkpoint that serves all of those sizes, and at deployment the user has the liberty to pick any of them. The same abstraction covers both retrievers and rerankers and both encoder and decoder models, as it works through interfaces that Hugging Face transformers already expose; adding a new backbone can be a configuration change rather than a model rewrite. Prior methods --- Matryoshka embeddings, early exit, 2D Matryoshka (Starbucks), and layerwise token compression (LTC) --- become special cases of our unified abstraction. With Tevatron-Elastic, we also propose a new elastic algorithm Matryoshka~LTC (MLTC) to jointly train several token-compression ratios in one retriever checkpoint. To validate our framework, we train 20 checkpoints across three backbones and two tasks: the quality curves are smooth, full-point quality remains close to that of models trained for a single size, and a controlled study confirms the wall-clock speedups. We release the framework and all checkpoints to support elastic retrieval research.
