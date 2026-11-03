---
title: "Beyond MACs: Deployment-Constrained Design Space Exploration for Tensorized Neural Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.17971"
tags: ["张量化网络", "设计空间探索", "FPGA"]
---

# Beyond MACs: Deployment-Constrained Design Space Exploration for Tensorized Neural Networks

提出延迟引导的部署约束设计空间探索，FPGA上TT+INT8较稠密实现推理快3.28-4.00倍、训练快3.42-3.85倍。

[阅读原文](https://arxiv.org/abs/2511.17971)

## 内容

arXiv:2511.17971v3 Announce Type: replace-cross
Abstract: Tensor-train (TT) compression reduces neural-network parameters, but the latency of a tensorized layer is set by its contraction order and its mapping onto hardware: a contraction path with fewer multiply-accumulate operations (MACs) is not necessarily faster on a systolic array. We present a deployment-constrained, latency-guided design space exploration (DSE) framework for fixed-rank tensorized neural networks (TNNs) under a fixed processing-element (PE) budget. Using MAC-guided path pruning, it evaluates feasible combinations of contraction paths, three PE-array partitions, and input-, output-, and weight-stationary dataflows. By minimizing the sum of inference and training latency estimates, it selects a single physical PE partition shared across layers and both modes, while allowing layer- and mode-specific paths and dataflows. On ResNet-18 and ViT-Ti/4, 25%-50% of the layers select a path other than the minimum-MAC one, the best dataflow varies across layers and models, and on a representative ViT layer the latency-selected candidate reduces simulated latency by 23.5% relative to the minimum-MAC candidate. Deployed on a Xilinx VU9P FPGA accelerator that supports both inference and training, the complete TT+INT8 system achieves 3.28x-4.00x inference and 3.42x-3.85x training speedups over dense implementations with the same PE budget.
