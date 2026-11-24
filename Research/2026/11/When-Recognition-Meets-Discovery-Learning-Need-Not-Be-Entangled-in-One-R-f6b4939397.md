---
title: "When Recognition Meets Discovery: Learning Need Not Be Entangled in One Representation Space"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28092"
tags: ["GCD", "谱路由", "表示子空间"]
---

# When Recognition Meets Discovery: Learning Need Not Be Entangled in One Representation Space

发现已知类判别与新颖类发现竞争表示容量，提出双空间谱路由分解表示。

[阅读原文](https://arxiv.org/abs/2611.28092)

## 内容

arXiv:2611.28092v1 Announce Type: new
Abstract: Generalized Category Discovery (GCD) aims to recognize known classes while discovering novel categories from unlabeled data containing both old and novel samples. Existing methods typically optimize recognition and discovery within a shared representation space, implicitly assuming that the same representation geometry can serve both objectives. Through controlled spectral analysis, we uncover a striking asymmetry: old-class discrimination is increasingly concentrated in the dominant singular directions, while novel-class structure is better preserved in the complementary residual space. More importantly, strengthening the former can even degrade the latter, revealing that recognition and discovery compete for representation capacity rather than merely for optimization weight. Motivated by this observation, we propose Dual-Space Spectral Routing, which dynamically decomposes the representation via online SVD and routes supervised recognition and unsupervised discovery to complementary discriminative and general subspaces. We further exploit their distinct responses to old and novel samples to construct a dual-space novelty signal, which guides Subspace Relation Aggregation (SRA) for organizing candidate novel categories. Extensive experiments across multiple GCD baselines, backbones, and benchmarks demonstrate a consistently improved recognition-discovery balance without introducing additional inference parameters. Code will be open source.
