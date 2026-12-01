---
title: "Improved FedProx-TinyViT Model for Low-Voltage Distribution Area Topology Identification Under Smart Meter Voltage-Related Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 64
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38884"
tags: ["TinyViT", "配电网拓扑", "联邦学习"]
---

# Improved FedProx-TinyViT Model for Low-Voltage Distribution Area Topology Identification Under Smart Meter Voltage-Related Data

提出改进FedProx-TinyViT，用智能电表电压数据在隐私约束下识别低压台区拓扑，准确率94.6%。

[阅读原文](https://arxiv.org/abs/2611.38884)

## 内容

arXiv:2611.38884v1 Announce Type: new
Abstract: This work presents an improved FedProx TinyViT model for low voltage distribution-area topology identification using smart-meter voltage related data under asynchronous sampling, missing meter packets, partial feeder records, and privacy constraints. The simulated dataset includes 126 transformer regions, 18,400 smart meters, 12 months of voltage, current, power factor, outage, and event records, and 42 controlled topology-change scenarios. Voltage correlation matrices, fluctuation response patches, missingness masks, and feeder event descriptors are constructed as topology-sensitive inputs. A TinyViT branch learns compact local relation patterns, while FedProx aggregation limits client drift across none independent transformer areas without centralizing raw customer curves. Compared with centralized graph learning, local only TinyViT, FedAvg TinyViT, and voltage correlation baselines, the proposed model reaches 94.6% topology identification accuracy, a branch user F1 of 0.927, a 1.4 day topology change detection delay, and a 28.5% reduction in cross-area false association. The findings suggest that proximal federated optimization and lightweight voltage relation patches can support privacy-preserving topology governance, while final topology-file updates still require operator review and field evidence.
