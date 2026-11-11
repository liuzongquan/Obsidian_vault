---
title: "Graph Energy Matching: Transport-Aligned Energy-Based Modeling for Graph Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.23398"
tags: ["GEM", "图生成", "能量模型"]
---

# Graph Energy Matching: Transport-Aligned Energy-Based Modeling for Graph Generation

提出图能量匹配GEM，学习置换不变势能引导离散传输，在分子图生成上匹配或超过扩散基线。

[阅读原文](https://arxiv.org/abs/2603.23398)

## 内容

arXiv:2603.23398v4 Announce Type: replace-cross
Abstract: Generative modeling of discrete data, such as graphs, underpins many scientific and industrial applications, including molecular discovery and materials design. In these domains, probabilistic inference is particularly valuable, as it enables composable generation and principled incorporation of desired constraints, such as structural or functional properties. Energy-based models naturally support this goal by capturing relative likelihoods and enabling composable inference by directly enforcing constraints during inference. However, discrete energy-based models typically struggle with efficient and high-quality sampling, as off-support regions often contain spurious local minima, trapping samplers and causing training instabilities, resulting in a fidelity gap compared to discrete diffusion models. To address this gap, we introduce Graph Energy Matching (GEM), a discrete generative framework inspired by the Jordan-Kinderlehrer-Otto (JKO) transport-map optimization perspective. GEM learns a permutation-invariant potential energy that simultaneously guides discrete transport from noise toward high-likelihood graph regions and refines samples within these regions. We further introduce a sampling protocol leveraging an energy-based switching strategy, seamlessly bridging rapid, gradient-guided transport and a local mixing regime for effective exploration. On molecular graph benchmarks, GEM matches or surpasses strong discrete diffusion baselines on most reported metrics. Beyond improving generation quality, GEM's relative likelihood modeling enables targeted exploration, facilitating compositional generation, property-constrained sampling, and interpolation between graphs. Project page: https://michalbalcerak.ai/graph-energy-matching/.
