---
title: "Self-Guided LLM Reasoning for Error Diagnosis in Vehicle Routing Problems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21393"
tags: ["车辆路径问题", "错误诊断", "自引导推理"]
---

# Self-Guided LLM Reasoning for Error Diagnosis in Vehicle Routing Problems

论文研究 LLM 检测并纠正 VRP 实例错误，提出自生成代码提供结构化线索的自引导框架，接近完美检出率。

[阅读原文](https://arxiv.org/abs/2610.21393)

## 内容

arXiv:2610.21393v1 Announce Type: new
Abstract: Vehicle Routing Problems (VRPs) are fundamental to many real-world applications. Recent advances in large language models (LLMs) have spurred progress in solving these NP-hard problems. However, most existing approaches assume that input instances are error-free, neglecting the presence of faults commonly encountered in real-world data. In this work, we systematically investigate the capability of LLMs to detect (and correct) errors in VRP instances, and identify key limitations, particularly in handling complex instances or errors that substantially increase the LLM's reasoning burden. To overcome these challenges, we propose a self-guided reasoning framework in which LLMs autonomously generate code that provides structured insights to aid in error diagnosis. Experiments across diverse problem settings and LLMs demonstrate that our framework significantly improves error detection performance, achieving near-perfect accuracy.
