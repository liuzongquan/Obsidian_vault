---
title: "Pruning as a Lens: Understanding the Functional Roles of Attention Heads in Vision Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.00264"
tags: ["SAPER", "注意力头剪枝", "DINOv2"]
---

# Pruning as a Lens: Understanding the Functional Roles of Attention Heads in Vision Transformers

提出Laplace图谱分析与SAPER可微剪枝框架，区分ViT注意力头功能角色并去除冗余头降低FLOPs。

[阅读原文](https://arxiv.org/abs/2608.00264)

## 内容

arXiv:2608.00264v2 Announce Type: replace-cross
Abstract: Vision foundation models, such as DINOv2, learn highly expressive representations but rely on massive, opaque architectures that demand substantial computational and memory resources. To provide an interpretability-guided and efficient solution to this issue, we first propose Laplace maps, a novel spectral analysis and visualization technique for individual attention heads based on the Laplacian eigenvectors of attention activations. This allows us to categorize the functional specializations of individual heads, uncovering local convolutional processing, topological routers, and complex semantic parsing. Building upon recent observations regarding contiguous representational phases in vision transformers, we extend this discovery to the head level, assess their similarity, and identify functional redundancies. Leveraging these insights, we introduce Soft Attention PrunER (SAPER), an end-to-end differentiable pruning framework powered by the LapSum Soft top-k operator. By clearing redundant heads, SAPER significantly reduces FLOPs while preserving core model performance, allowing us to quantitatively assess the architectural importance of router heads under constrained capacity.
