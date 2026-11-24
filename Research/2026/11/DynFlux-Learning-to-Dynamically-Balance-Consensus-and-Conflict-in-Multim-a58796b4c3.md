---
title: "DynFlux: Learning to Dynamically Balance Consensus and Conflict in Multimodal Emotion Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28716"
tags: ["DynFlux", "多模态情感识别", "时序异构图"]
---

# DynFlux: Learning to Dynamically Balance Consensus and Conflict in Multimodal Emotion Recognition

提出DynFlux，用时序异构图显式建模跨模态一致与冲突，并在特征提取、聚合和融合三阶段动态调制。

[阅读原文](https://arxiv.org/abs/2611.28716)

## 内容

arXiv:2611.28716v1 Announce Type: new
Abstract: Multimodal emotion recognition remains challenging due to the intrinsic heterogeneity of different modalities. Effectively leveraging both cross-modal consensus (consistency) and conflict (inconsistency) is essential, as they jointly provide complementary cues that enhance emotion understanding from diverse perspectives. Traditional multimodal methods often suffer from semantic ambiguity and rarely explicitly model the interplay between cross-modal consensus and conflict. Moreover, existing approaches struggle to capture and exploit the dynamic interactions between these two complementary factors. To overcome these limitations, we propose DynFlux, a model guided by a temporal heterogeneous graph that encodes both consensus and conflict relationships across modalities. DynFlux introduces a dedicated graph branch that explicitly captures cross-modal dependencies through sparse temporal graphs, and modulates the conventional multimodal emotion recognition pipeline at three hierarchical stages: adaptive feature modulation during feature extraction, guided aggregation modulation during feature integration, and fusion strategy modulation at the multimodal fusion stage. Through this design, DynFlux dynamically balances cross-modal consensus and conflict, enabling richer and more robust emotion understanding. Extensive experiments on benchmark datasets confirm that DynFlux consistently outperforms state-of-the-art methods, and its generality is further validated on multimodal intent recognition and multimodal sarcasm detection tasks.
