---
title: "AlterNet: Adaptive-Depth Mixture-of-Experts with Learned Halting for Elastic Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08741"
tags: ["AlterNet", "动态深度", "混合专家"]
---

# AlterNet: Adaptive-Depth Mixture-of-Experts with Learned Halting for Elastic Inference

论文提出结合浅层专家与学习式停机机制的动态深度 MoE 架构，使前向计算量可按任务自适应调整，并给出初步基准。

[阅读原文](https://arxiv.org/abs/2611.08741)

## 内容

arXiv:2611.08741v1 Announce Type: new
Abstract: Most LLM architectures have fixed compute demands determined at training time. We propose a novel architecture that combines the Mixture-of-Experts architecture with shallow experts and a novel dynamic-depth system to make the extent of a forward pass dynamically adjustable. Our approach lets the model automatically determine the compute needed for a given task, paired with a system to scale it down after training without retraining when the execution environment demands faster or cheaper inference. To achieve this, we introduce an iterative computation mechanism, sequence-level depth-based routing steered by a halting mechanism within the experts, a depth encoding that lets the model track its progress in the chain, and a regularization mechanism that incentivizes the model to use allocated compute efficiently. We present initial benchmarks and discuss future research directions.
