---
title: "Compositional Concepts Erasing: Disentangling Object-Style via Domain Manifold Unlearning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14514"
tags: ["DMU", "概念擦除", "扩散模型"]
---

# Compositional Concepts Erasing: Disentangling Object-Style via Domain Manifold Unlearning

提出域流形遗忘DMU，用EMA特征代理解耦物体-风格组合概念擦除，缓解批量与顺序遗忘。

[阅读原文](https://arxiv.org/abs/2610.14514)

## 内容

arXiv:2610.14514v1 Announce Type: cross
Abstract: Diffusion models pose significant risks regarding the generation of illicit content and copyright violations. This has catalyzed the development of machine unlearning to erase harmful concepts or copyrighted styles from a model's generative repertoire without compromising its general performance. However, previous unlearning approaches on diffusion models have largely focused on either object-level or style-level removal and failed to address the challenge of object-style combination unlearning. At the same time, multiple unlearning requests often lead to catastrophic forgetting. To address these challenges, we propose Domain Manifold Unlearning (DMU), which uses an EMA-updated feature proxy extracted from intermediate diffusion features to represent the retained target-object direction. As a lightweight estimating representation of an object, DMU enables selective unlearning of domain-specific components in a specific object while preserving other semantic representations, thereby significantly enhancing robustness in multiple combination unlearning scenarios. Extensive experiments show that DMU significantly mitigates catastrophic forgetting, outperforming state-of-the-art methods of batch unlearning and sequential unlearning.
