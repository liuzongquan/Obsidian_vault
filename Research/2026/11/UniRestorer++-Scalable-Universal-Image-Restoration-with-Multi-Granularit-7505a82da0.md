---
title: "UniRestorer++: Scalable Universal Image Restoration with Multi-Granularity Degradation Modeling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06042"
tags: ["UniRestorer++", "图像复原", "多粒度退化"]
---

# UniRestorer++: Scalable Universal Image Restoration with Multi-Granularity Degradation Modeling

提出UniRestorer++多粒度退化建模与专家路由，构建CDD-50基准提升图像复原扩展性。

[阅读原文](https://arxiv.org/abs/2611.06042)

## 内容

arXiv:2611.06042v1 Announce Type: new
Abstract: Universal image restoration aims to handle diverse degradations within a single model, but a reliable scaling strategy remains underexplored. Increasing backbone depth and width can lead to performance saturation, while degradation-aware specialization depends on accurate degradation estimation and is vulnerable to errors on out-of-distribution and real-world inputs. We propose UniRestorer++, a scalable framework based on multi-granularity degradation modeling. It progressively refines degradation groups and introduces group-specific experts, coupling capacity growth with specialization. Degradation-estimation-based routing selects a root-to-leaf path, while granularity-estimation-based routing chooses a level along that path to balance specialization and robustness. Spatially dense degradation representation maps further enable region-aware routing for spatially non-uniform corruptions. We develop CDD-50, a benchmark covering 50 degradation categories from single to penta-degradation. Experiments show approximately log-linear PSNR trends over the evaluated model-size range and stronger scaling gains on out-of-distribution and real-world data than vanilla MoE scaling. UniRestorer++ achieves state-of-the-art performance across benchmarks and demonstrates zero-shot generalization and few-shot transfer on real-world images. Code: https://github.com/mrluin/UniRestorer\_plusplus
