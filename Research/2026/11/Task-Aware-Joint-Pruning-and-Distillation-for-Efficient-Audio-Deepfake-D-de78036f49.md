---
title: "Task-Aware Joint Pruning and Distillation for Efficient Audio Deepfake Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.05264"
tags: ["音频深伪", "结构化剪枝", "知识蒸馏"]
---

# Task-Aware Joint Pruning and Distillation for Efficient Audio Deepfake Detection

提出任务感知的联合剪枝与蒸馏框架，把音频深伪检测模型压到31.9M参数、FLOPs降6.3倍，性能仅降1.3%。

[阅读原文](https://arxiv.org/abs/2610.05264)

## 内容

arXiv:2610.05264v2 Announce Type: replace-cross
Abstract: Advances in speech synthesis have made deepfake speeches increasingly convincing, posing growing threats to security. While self-supervised learning (SSL) based detectors achieve state-of-the-art performance, their computational demands (typically 300M+ parameters) prevent deployment on resource-constrained devices. Existing compression methods, designed mainly for content-centric tasks, struggle to maintain competitive performance when directly adapted to deepfake detection. We propose a Task-Aware Joint Pruning and Distillation framework that combines cross-domain knowledge distillation with movement-guided structured pruning to transfer forgery-discriminative knowledge and preserve critical structures under aggressive compression. Our framework reduces the model to 31.9M parameters with 6.3$\times$ FLOPs reduction, with an average performance drop of only 1.30\% across multiple datasets compared to the uncompressed baseline, demonstrating strong potential for on-device deployment.
