---
title: "TensorDex: A Compact, Tensor-Centric Storage System for Modern AI Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.17104"
tags: ["TensorDex", "增量压缩", "模型存储"]
---

# TensorDex: A Compact, Tensor-Centric Storage System for Modern AI Models

提出张量粒度无损增量压缩存储系统，在2890个Hugging Face模型上减少70.5%存储占用，压缩吞吐22.9GB/s。

[阅读原文](https://arxiv.org/abs/2604.17104)

## 内容

arXiv:2604.17104v3 Announce Type: replace-cross
Abstract: Modern model hubs store hundreds of petabytes of large language models (LLMs), with fine-tuned variants dominating the storage footprint. These variants contain substantial cross-model redundancy that delta compression can exploit by storing only the difference between a target and a reference model. However, compression effectiveness depends critically on choosing a similar reference. At model-hub scale, this is challenging because model lineage metadata is often missing or unreliable, and different tensors within the same model may be most similar to tensors from different models. Consequently, model-level pairing leaves substantial redundancy unexploited.
We present TensorDex, a lossless, tensor-centric storage system that performs delta compression at tensor granularity. TensorDex decomposes models into tensors, uses compact bit-level fingerprints to predict tensor-pair compressibility, and incrementally organizes tensors into multi-center clusters to select effective bases as new models arrive. Evaluated on 2,890 randomly sampled Hugging Face models, TensorDex reduces storage footprint by 70.5%, 37% lower than the state-of-the-art design. It achieves 22.9 GB/s compression and 28.4 GB/s decompression throughput, 3.86x and 1.49x faster than the next-best system, respectively.
