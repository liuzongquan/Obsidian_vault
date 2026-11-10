---
title: "ADC-RANet: Improving Resolution Adaptive Neural Networks with Attention, Distillation and Calibration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11076"
tags: ["ADC-RANet", "分辨率自适应", "知识蒸馏"]
---

# ADC-RANet: Improving Resolution Adaptive Neural Networks with Attention, Distillation and Calibration

提出ADC-RANet结合通道注意力、级联蒸馏与MixUp校准，提升RANet各计算预算下分类性能。

[阅读原文](https://arxiv.org/abs/2611.11076)

## 内容

arXiv:2611.11076v1 Announce Type: new
Abstract: Dynamic neural networks are a class of adaptive models in which the computation assigned to each input sample is determined dynamically, potentially reducing computational cost while maintaining similar performance. For image classification, the Resolution Adaptive Network (RANet) is a strong approach that progressively allocates computational resources across input scales based on sample difficulty. In this work, we introduce RANet with Attention, Distillation and Calibration (ADC-RANet), an enhanced version of RANet that improves performance across all computational budgets. Our approach combines three tightly connected components: bottom-up channel attention, top-down cascaded knowledge distillation, and overconfidence correction using MixUp, in a synergistic design that coordinates both pathways. Experiments on CIFAR-100 and ImageNet datasets show consistent gains while preserving the efficiency of RANet. Our code is available: https://github.com/jefersonseverino/ADC-RANet
