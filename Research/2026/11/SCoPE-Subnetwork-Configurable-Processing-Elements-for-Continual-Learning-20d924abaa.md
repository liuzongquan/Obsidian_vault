---
title: "SCoPE: Subnetwork-Configurable Processing Elements for Continual Learning on Edge FPGAs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35047"
tags: ["SCoPE", "持续学习", "FPGA"]
---

# SCoPE: Subnetwork-Configurable Processing Elements for Continual Learning on Edge FPGAs

提出SCoPE，用每权重1比特掩码在边缘FPGA上配置子网络，任务适配延迟降低7.61倍。

[阅读原文](https://arxiv.org/abs/2611.35047)

## 内容

arXiv:2611.35047v1 Announce Type: cross
Abstract: In continual learning, neural networks must adapt their inference architecture dynamically to accommodate new tasks. However, traditional approaches, such as memory replay or regularisation-based methods, adapt by updating network weights only, leaving both the neural architecture and the hardware data flow unchanged. In edge computing, where hardware resources are limited, this restricts both the total number of possible tasks and how quickly network parameters can be modified at an architectural level. We propose SCoPE (subnetwork-Configurable Processing Elements), an array of processing elements (PEs) that execute a unique sub-network for each task. Each PE can be configured at runtime using a 1-bit mask for each weight. This enables task-specific network connectivity while keeping the underlying 8-bit weights fixed. To minimize per-task mask storage, we restrict sub-network selection to the classification layers of a pretrained CNN. Experiments on Split- CIFAR-100 using an ImageNet-pretrained ResNet-18 achieve 89.8% accuracy, matching full-precision end-to-end masking baselines while reducing weight size by a factor of 4 and mask storage overhead by a factor of 137. Implementing the proposed hardware architecture using High-Level Synthesis (HLS) on a PYNQ-ZU SoC FPGA achieves a 5.62x speedup in inference time compared to an optimised SIMD C implementation. Additionally, onboard integration with the Zynq System-on-Chip enables direct comparison with conventional full-weight updates. In this case, our 1-bit-per-weight mask reduces task adaptation latency by 7.61x compared to an 8-bit weight update.
