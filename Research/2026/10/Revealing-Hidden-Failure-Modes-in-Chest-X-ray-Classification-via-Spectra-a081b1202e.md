---
title: "Revealing Hidden Failure Modes in Chest X-ray Classification via Spectral Domain Analysis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29830"
tags: ["频谱分析", "胸片分类", "失效模式"]
---

# Revealing Hidden Failure Modes in Chest X-ray Classification via Spectral Domain Analysis

提出频域数据-centric框架，通过频谱聚类定位胸片分类模型的盲区与性能退化数据切片。

[阅读原文](https://arxiv.org/abs/2610.29830)

## 内容

arXiv:2610.29830v1 Announce Type: new
Abstract: Deep learning models for chest X-ray anomaly detection remain vulnerable to subtle distributional shifts (e.g., acquisition technique, patient-related factors, and preprocessing). Traditional error analysis often relies on semantic metadata or model embeddings, which can mask low-level signal variations that degrade performance. In this work, we propose a data-centric framework for automated failure mode discovery using spectral analysis. We project images into the frequency domain and extract a compact profile summarizing the distribution of signal energy across frequency bands. By performing unsupervised clustering on these spectral profiles, we demonstrate that model failures are not randomly distributed, but are strongly concentrated within specific spectral clusters. This method effectively isolates "blind spots", enabling the prediction of model reliability and the discovery of performance-degrading data slices without requiring ground-truth failure annotations.
