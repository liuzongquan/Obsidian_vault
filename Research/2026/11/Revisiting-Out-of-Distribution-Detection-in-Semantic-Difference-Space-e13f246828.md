---
title: "Revisiting Out-of-Distribution Detection in Semantic Difference Space"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2411.11254"
tags: ["OOD检测", "语义差异空间", "基准评估"]
---

# Revisiting Out-of-Distribution Detection in Semantic Difference Space

形式化定义语义差异空间，解释OOD样本选择争议，并提出OSP探针评估现有OOD基准合理性。

[阅读原文](https://arxiv.org/abs/2411.11254)

## 内容

arXiv:2411.11254v2 Announce Type: replace
Abstract: The primary goal of most existing out-of-distribution (OOD) detection works is to identify inputs with "Semantic Shifts". However, the existing definition of "Semantic Shift" in previous studies remains vague, resulting in controversial choices of OOD samples in many benchmarks. Consequently, some benchmarks are too trivial for evaluating OOD detection, whereas others include OOD instances that are practically undetectable. In this paper, we propose a formal definition of "Semantic Difference Space", which reflects the scope of a model's OOD detection capability after training convergence. The definition is grounded in an analysis of how the loss-based optimization shapes the model's perceptual toward OOD inputs, offering theoretical explanations for the controversies regarding the selection of OOD samples across existing benchmarks. To validate the correctness of our analysis, we construct multiple datasets, primarily in the context of image classification, and we find that compared to different OOD detection methods, different OOD settings play a more decisive role in the detection results. Finally, we propose a simple yet effective OOD Separability Probe (OSP) method to evaluate whether the existing OOD detection benchmarks are reasonable, identifying issues in some benchmarks and highlighting a few that are worth further exploration.
