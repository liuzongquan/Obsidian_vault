---
title: "CNS-Edit++: Category-Agnostic 3D Editing with Coupled Neural Shape Representation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.16577"
tags: ["CNS-Edit++", "3D编辑", "神经形状"]
---

# CNS-Edit++: Category-Agnostic 3D Editing with Coupled Neural Shape Representation

提出CNS-Edit++，基于耦合神经形状表示与神经特征体优化，将类别特定编辑推广到类别无关3D编辑，支持复制、缩放、删除、混合和拖拽等操作。

[阅读原文](https://arxiv.org/abs/2607.16577)

## 内容

arXiv:2607.16577v3 Announce Type: replace
Abstract: This paper presents a latent-space 3D shape editing framework built upon a coupled neural shape (CNS) representation and a neural feature volume optimization. This work extends CNS-Edit, built on Coupled Neural Shape optimization, to CNS-Edit++, by generalizing the category-specific coupled representation to category-agnostic 3D shape editing with foundation models. The Coupled Neural Shape (CNS) representation couples a global latent code that captures high-level shape semantics with a 3D neural feature volume that provides spatial context for local shape manipulation. Then we formulate a coupled neural shape optimization procedure that co-optimizes these two components subject to a given editing operation. Our framework can be instantiated on both the category-specific 3D inversion model and category-agnostic 3D foundation models. We provide various shape editing operators, including copy, resize, delete, mix, point-wise drag, and region-wise drag, each of which is formulated as an objective to guide the CNS optimization. To preserve regions outside the editing area, we further introduce two complementary region-wise control mechanisms, i.e., KV-cache replacement and latent feature regularization. Extensive quantitative and qualitative evaluations across different 3D generative models demonstrate the strong capabilities of our approach over state-of-the-art solutions.
