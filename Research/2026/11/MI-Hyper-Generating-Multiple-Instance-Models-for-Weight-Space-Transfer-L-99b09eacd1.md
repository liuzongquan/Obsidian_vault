---
title: "MI-Hyper: Generating Multiple Instance Models for Weight Space Transfer Learning in Histopathology via Mixed Tasks Pretrained HyperNetwork"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22968"
tags: ["MI-Hyper", "超网络", "病理WSI"]
---

# MI-Hyper: Generating Multiple Instance Models for Weight Space Transfer Learning in Histopathology via Mixed Tasks Pretrained HyperNetwork

论文提出MI-Hyper，用混合任务预训练超网络生成MIL模型权重，在52个病理数据集308项任务上平均AUC提升1.85点。

[阅读原文](https://arxiv.org/abs/2611.22968)

## 内容

arXiv:2611.22968v1 Announce Type: new
Abstract: Zero-shot whole-slide image (WSI) prediction aims to generalize to new pathology tasks without parameter updates at deployment. MI-Zero makes these predictions by pooling patch-text similarities. Conditional weight generation, combined with supervision from diverse pathology tasks, offers an alternative: learning to construct predictive rules from task descriptions. We introduce MI-Hyper, a hypernetwork pretrained across mixed tasks to generate the aggregation and classification weights of multiple instance learning (MIL) models. We first train the generator and a shared MIL basis jointly using source labels. We then freeze the basis and refine the generator. The generated task weights are reused across cases. Across 308 tasks from 52 pathology datasets, MI-Hyper improves mean AUC, balanced accuracy and macro-F1 over MI-Zero by 1.85, 1.17 and 0.57 percentage points, respectively. On some molecular prediction tasks, both AUC and balanced accuracy improve by more than 20 points. These results support task-conditioned weight generation as a promising approach to weight-space transfer for long-sequence modeling.
