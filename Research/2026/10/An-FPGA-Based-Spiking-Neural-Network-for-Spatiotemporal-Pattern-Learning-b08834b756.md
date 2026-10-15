---
title: "An FPGA-Based Spiking Neural Network for Spatiotemporal Pattern Learning and Classification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17463"
tags: ["脉冲神经网络", "FPGA", "片上训练"]
---

# An FPGA-Based Spiking Neural Network for Spatiotemporal Pattern Learning and Classification

提出FPGA实现的多层脉冲神经网络，支持片上推理与训练，相比CPU/GPU吞吐提升2.5-6倍且每样本能耗低一个数量级。

[阅读原文](https://arxiv.org/abs/2610.17463)

## 内容

arXiv:2610.17463v1 Announce Type: new
Abstract: Spiking Neural Networks (SNNs) are promising for energy-efficient spatiotemporal pattern recognition at the edge, but efficient deployment and on-device adaptation require specialized hardware. In this work, we present an FPGA implementation of multilayer SNNs for spatiotemporal pattern classification, in which both inference and training take place on the same hardware. Our design adopts a temporal-forward-only training algorithm that avoids the memory and latency overhead associated with traditional Backpropagation Through Time (BPTT). A mixed-precision scheme balances training stability with resource efficiency, and architectural optimization maximizes hardware and memory utilization. We further identify and resolve hazards that arise when inference and learning share the same memory, including port conflicts between the forward and backward access patterns and read-after-write dependencies in floating-point potential accumulation. Experimental evaluations on MNIST and five multivariate time-series classification datasets demonstrate that, with fully on-chip training, our SNN model achieves accuracy comparable to SNN or LSTM trained with BPTT. Compared to CPU and GPU based implementations, our FPGA design delivers 2.5 to 6 times higher throughput while consuming an order of magnitude less energy per sample.
