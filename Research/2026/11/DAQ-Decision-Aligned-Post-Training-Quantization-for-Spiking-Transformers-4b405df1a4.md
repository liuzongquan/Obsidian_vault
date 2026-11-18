---
title: "DAQ: Decision-Aligned Post-Training Quantization for Spiking Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22611"
tags: ["DAQ", "脉冲Transformer", "4比特量化"]
---

# DAQ: Decision-Aligned Post-Training Quantization for Spiking Transformers

提出面向脉冲Transformer的决策对齐训练后量化，4比特下FE108达58.8% AUC并降低66.2%能耗。

[阅读原文](https://arxiv.org/abs/2611.22611)

## 内容

arXiv:2611.22611v1 Announce Type: new
Abstract: Spiking transformers combine attention-based representation learning with sparse spike communication, yet their weights and membrane variables still incur substantial storage and computation overhead. Post-training quantization (PTQ) offers a practical way to reduce these overheads, but preserving neuronal firing under weight and membrane quantization remains challenging. In this paper, we propose Decision-Aligned Post-Training Quantization (DAQ), a method that calibrates the quantizers to align neuronal firing decisions with those of a floating-point reference. We analyze how errors from these quantizers affect firing at decision boundaries and how they propagate over time steps in recurrent neurons. Based on this analysis, we formulate an objective that encourages quantized membrane variables to remain within the reference firing regions along the quantized model's own state trajectory. Experiments across multiple spiking transformer architectures on image classification, semantic segmentation, and event-based tracking demonstrate the effectiveness of DAQ with 4-bit weights and membrane variables. On FE108, DAQ achieves 58.8\% AUC and 90.9\% PR with SDTrack, while reducing energy by 66.2\%.
