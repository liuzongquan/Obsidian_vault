---
title: "ShiftBench: A Robustness Benchmark for Industrial Visual Anomaly Detection under Distribution Shift"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00491"
tags: ["ShiftBench", "异常检测", "分布漂移"]
---

# ShiftBench: A Robustness Benchmark for Industrial Visual Anomaly Detection under Distribution Shift

发布ShiftBench基准，含16种分布偏移与5档严重度共2.5万张工业图像，显示异常检测定位性能普遍下降。

[阅读原文](https://arxiv.org/abs/2612.00491)

## 内容

arXiv:2612.00491v1 Announce Type: new
Abstract: Industrial visual anomaly detectors are commonly trained on defect-free images acquired under controlled conditions, yet deployment can introduce changes in illumination, optics, image processing, background context, and product appearance. Such nuisance variation can resemble a defect or conceal one, whereas clean-test performance does not measure this vulnerability. This is particularly important in human-supervised inspection, where shift-induced false alarms and missed defects directly affect operator trust and downstream decisions. We introduce ShiftBench, a large-scale benchmark for evaluating the robustness of industrial visual anomaly detection under deployment-relevant distribution shifts. ShiftBench comprises 25,158 images covering 16 distribution shifts, five severity levels, and 15 industrial categories, with category-specific shift applicability and human quality control. We comprehensively evaluate representative anomaly detection methods across multiple dimensions of detection and localization performance. Experiments reveal consistent performance degradation under distribution shifts, with pixel-level localization generally more fragile than image-level detection and robustness varying considerably across shift types and object categories. Comparison with two physically captured benchmarks shows that the robustness ordering of the methods on ShiftBench agrees with their ordering under real illumination, background and shadow changes. These findings expose critical blind spots in current methods and establish ShiftBench as a principled benchmark for developing and evaluating reliable industrial inspection systems. ShiftBench is available at https://github.com/v-Farhad/ShiftBench.
