---
title: "Mixture-of-Experts for Time Series Analysis: Taxonomy, Progress, and Prospects"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40384"
tags: ["混合专家", "时间序列", "路由策略"]
---

# Mixture-of-Experts for Time Series Analysis: Taxonomy, Progress, and Prospects

综述混合专家在时间序列分析中的路由策略与专家设计，提出统一分类法。

[阅读原文](https://arxiv.org/abs/2611.40384)

## 内容

arXiv:2611.40384v1 Announce Type: new
Abstract: Mixture-of-Experts (MoE) has recently demonstrated remarkable success across diverse applications. Its ability to decompose data into sub-patterns and assign them to specialized experts not only improves modeling efficiency but also enables computational scalability, making it well-suited for large-scale, heterogeneous, and non-stationary time-series data. However, unlike in computer vision and natural language processing, where MoE architectures often rely on static or spatial assumptions, time-series data introduces fundamentally different challenges. It requires routing mechanisms that respond to temporal evolution and experts capable of modeling complex, multi-scale, and cross-variable dependencies. Without a systematic overview, the field risks repeatedly adopting designs that fail to generalize under dynamic temporal conditions. To address this gap, we review existing MoE approaches for time-series analysis, propose a unified taxonomy based on routing strategy and expert design, and analyze their methodological innovations, strengths, and limitations. The taxonomy not only organizes current methods but also exposes recurring design patterns, uncovers underexplored combinations, and clarifies how routing and expert choices jointly shape model behavior in temporal settings. We then summarize key insights emerging from the literature and outline future directions across three key perspectives: structural design, adaptive intelligence, and trustworthy deployment. This survey not only organizes recent advances but also provides a clearer foundation for developing efficient, adaptive, and reliable time-series MoE systems. The project page is available at: https://github.com/syrGitHub/Awesome-MoE4TS.
