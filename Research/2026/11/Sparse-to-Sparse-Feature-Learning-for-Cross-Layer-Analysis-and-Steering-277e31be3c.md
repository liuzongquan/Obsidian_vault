---
title: "Sparse-to-Sparse Feature Learning for Cross-Layer Analysis and Steering"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33640"
tags: ["S2S", "稀疏自编码器", "跨层特征"]
---

# Sparse-to-Sparse Feature Learning for Cross-Layer Analysis and Steering

提出稀疏到稀疏特征学习S2S，让每层稀疏特征预测下一层稀疏码，八个模型相邻层对应更强。

[阅读原文](https://arxiv.org/abs/2611.33640)

## 内容

arXiv:2611.33640v1 Announce Type: new
Abstract: Understanding how models internally represent information is a central challenge in interpretation and control. Sparse autoencoders (SAEs) decompose dense hidden representations into sparse features, and cross-layer methods capture structure spanning multiple layers. However, existing objectives do not explicitly train the sparse code at one layer to predict the sparse code at the next layer. We propose sparse-to-sparse feature learning (S2S), where sparse features at each intermediate layer are trained to predict those of the immediately following layer, with the final layer anchored by an output-distribution loss and optimization proceeding sequentially from output to input. Experiments across eight language models show stronger adjacent-layer correspondence than matched sparse-feature baselines. We evaluate feature-based interventions at matched output-distribution shift, separating steering-induced effects from sparse-pathway reconstruction effects. Causal ablation provides complementary evidence beyond correspondence metrics.
