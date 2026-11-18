---
title: "HEART: Hyperspherical Embedding Alignment via Kent-Representation Traversal in Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.07973"
tags: ["HEART", "超球面嵌入", "Kent分布"]
---

# HEART: Hyperspherical Embedding Alignment via Kent-Representation Traversal in Diffusion Models

论文发现文本嵌入位于超球面，提出HEART用Kent分布感知的测地变换做免训练图像编辑，支持主体替换与属性控制。

[阅读原文](https://arxiv.org/abs/2605.07973)

## 内容

arXiv:2605.07973v2 Announce Type: replace
Abstract: Text-to-image diffusion models can generate visually stunning images, yet, controlling what appears and how it appears, remains surprisingly difficult, especially when operating solely within the constraints of the text-conditioning space. For example, changing a subject or adjusting an attribute often leads to unintended side effects, such as altered backgrounds or distorted details. This is because most existing text-based control methods treat the embedding space as Euclidean and apply simple linear transformations, which do not reflect how semantic concepts are actually organized. In this work, we take a step back and ask: what is the true geometry of these embeddings? We find that text encoder representations lie on a hypersphere, where concepts are not linear directions but structured, anisotropic distributions better captured by Kent distributions. Building on this insight, we propose HEART, a training-free framework that performs Kent-aware geodesic transformations directly on the hypersphere. By respecting the underlying geometry, HEART enables intuitive and precise edits, such as consistent subject replacement and fine-grained attribute control, while preserving the original scene. Importantly, HEART requires no finetuning, inversion, or optimization, and generalizes across diffusion model architectures. Our results show that a simple shift in perspective, from linear to spherical, can unlock fast, and controllable image generation.
