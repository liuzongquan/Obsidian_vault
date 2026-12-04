---
title: "HyFi-Flow: Dependency-Preserving Latent Generation for Hybrid Financial Data Synthesis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05829"
tags: ["HyFi-Flow", "合成数据", "金融时序"]
---

# HyFi-Flow: Dependency-Preserving Latent Generation for Hybrid Financial Data Synthesis

提出HyFi-Flow模型，用门控依赖感知注意力与潜空间流匹配生成混合金融数据，保留画像与时序记录的结构依赖。

[阅读原文](https://arxiv.org/abs/2612.05829)

## 内容

arXiv:2612.05829v1 Announce Type: new
Abstract: Modeling personal financial risk often relies on both customer profile and temporal financial records, which together constitute hybrid financial data. Though highly valuable, access to such data is often restricted by privacy regulations and institutional data silos, creating a paramount need for high-fidelity synthetic financial data generation. A key challenge of such data generation lies in preserving the structural dependencies between customer profile attributes and temporal financial records, which most existing generative paradigms do not explicitly model. To address this challenge, we propose HyFi-Flow, an end-to-end model for dependency-preserving latent generation of hybrid financial data. HyFi-Flow leverages a gated dependency-aware attention mechanism and latent flow matching to learn dependency-aware latent representations and generate synthetic samples while preserving structural dependencies between customer profile attributes and temporal financial records. This work provides a new perspective on hybrid financial data synthesis by explicitly treating dependency preservation as a central objective rather than an implicit consequence of generation. Extensive experiments on two large-scale public datasets (Home Credit and Fannie Mae) and a real-world proprietary financial dataset show that HyFi-Flow delivers the strongest overall performance among competitive baselines, attaining the most top-two rankings across distributional fidelity, temporal consistency, structural dependency preservation, and downstream predictive utility. Ablation studies further demonstrate the effectiveness of the proposed design and the contribution of individual components.
