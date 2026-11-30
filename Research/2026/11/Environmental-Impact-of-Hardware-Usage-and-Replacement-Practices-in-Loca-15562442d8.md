---
title: "Environmental Impact of Hardware Usage and Replacement Practices in Local AI Training"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36719"
tags: ["AI训练能耗", "硬件升级", "环境影响"]
---

# Environmental Impact of Hardware Usage and Replacement Practices in Local AI Training

基于直接功耗测量评估五代NVIDIA GPU与优化实践的能耗及碳、水、资源影响，指出升级收益高度依赖使用模式。

[阅读原文](https://arxiv.org/abs/2611.36719)

## 内容

arXiv:2611.36719v1 Announce Type: cross
Abstract: Improving the energy efficiency of AI workloads through next-generation hardware can reduce their environmental footprint, but producing this hardware also has significant impacts, and efficiency improvements can lead to rebound effects. Understanding the impacts of hardware upgrades and adopting good practices is particularly important for small-scale local AI infrastructure, such as that used by research laboratories and small companies. In this work, we investigate how hardware upgrades and usage patterns affect the environmental footprint of AI training at a local scale. Using direct power measurements, we evaluate the energy efficiency of a representative computer vision workload, training a Vision Transformer across PyTorch versions, performance optimization techniques, and hardware setups spanning five NVIDIA GPU generations and multiple server configurations. We then assess and discuss the operational and embodied impacts of concrete upgrade and workload evolution scenarios over a six-year period, considering three locations and environmental impact categories: climate change, water use, and abiotic depletion. Our study shows that the environmental benefits of hardware upgrades depend strongly on usage and workload evolution patterns, and the location and environmental category considered. We also find that the impact of good practices can be significant compared to hardware upgrades: software updates alone can reduce impacts or enable workload growth; turning off idle servers can lead to considerable impact reduction; and upgrading components other than GPUs can exacerbate impacts for compute-bound workloads. Importantly, our study also points out the potentially dramatic impact of increasing workloads to match hardware capacity. We hope that our analysis, based on the technical evolution of the last six years, will provide insights to guide future decisions and policy design.
