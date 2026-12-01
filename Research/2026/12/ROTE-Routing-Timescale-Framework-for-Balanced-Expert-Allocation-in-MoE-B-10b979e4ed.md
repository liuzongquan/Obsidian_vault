---
title: "ROTE: Routing-Timescale Framework for Balanced Expert Allocation in MoE-Based Continual Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39687"
tags: ["ROTE", "MoE", "持续分割"]
---

# ROTE: Routing-Timescale Framework for Balanced Expert Allocation in MoE-Based Continual Segmentation

提出ROTE路由时间尺度框架，用局部正则软路由和分层时间学习缓解MoE持续分割的专家分配失衡与遗忘。

[阅读原文](https://arxiv.org/abs/2611.39687)

## 内容

arXiv:2611.39687v1 Announce Type: new
Abstract: Continual segmentation is essential in dynamic clinical environments, where models must adapt to evolving imaging protocols and anatomical targets without forgetting previously learned knowledge. In continual settings, embedding Mixture-of-Experts (MoE) modules into the Segment Anything Model (SAM) decoder enables scalable capacity expansion without fine-tuning the backbone. However, existing MoE gating mechanisms are often challenged by expert allocation imbalance, where routing weights rapidly collapse onto a small subset of experts. This results in under-utilized capacity, degraded expert reusability, and aggravated catastrophic forgetting over long task sequences. To address challenges of expert allocation imbalance and catastrophic forgetting, we propose ROTE, a ROuting-TimEscale framework for continual segmentation with MoE-augmented SAM. ROTE integrates: (1) Locally-Regularized Soft Routing with KAN enforces balanced routing to prevent early expert monopolization; and (2) Hierarchical Temporal Learning inspired by nested learning decouples updates across time scales between SAM backbone, routing and expert to maintain long-term continual learning. Extensive experiments show ROTE consistently improves segmentation performance and mitigates catastrophic forgetting. The implementation code is publicly available at: https://github.com/PerceptionComputingLab/ROTE.
