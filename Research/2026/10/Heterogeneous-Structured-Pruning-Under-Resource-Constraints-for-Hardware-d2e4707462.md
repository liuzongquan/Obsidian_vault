---
title: "Heterogeneous Structured Pruning Under Resource Constraints for Hardware-Efficient Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15781"
tags: ["HSP", "结构化剪枝", "边缘设备"]
---

# Heterogeneous Structured Pruning Under Resource Constraints for Hardware-Efficient Large Language Models

提出硬件感知的异构结构化剪枝HSP，在Jetson Orin Nano上改善质量-资源前沿。

[阅读原文](https://arxiv.org/abs/2610.15781)

## 内容

arXiv:2610.15781v1 Announce Type: cross
Abstract: Training-free pruning removes weights from pretrained large language models to reduce their deployment cost. However, existing approaches typically consider only the total number of retained weights. Consequently, their pruning decisions do not account for how target hardware stores and processes those weights. These methods select a sparsity structure in advance and apply it uniformly to all projections, rather than accounting for how each structure trades pruning error against latency and memory across sublayers. We propose Heterogeneous Structured Pruning (HSP), a hardware-aware pruning framework that combines two components: (i) a heterogeneous search space of dense, unstructured, 2:4, block-sparse, and head / channel (H/C) pruning options and (ii) structure-regularising constraints based on latency and memory models. Our contribution generalises existing importance-based methods: a global solver selects one option per sublayer to minimise proxy pruning loss under a resource budget, thereby assigning each projection a structure and density. We evaluate HSP on OPT and LLaMA models for an NVIDIA Jetson Orin Nano Super edge device, where it improves the quality-resource frontiers over training-free baselines.
A project page and updated links for the related code is maintained at: cameronbarker.me/publications/hsp.
