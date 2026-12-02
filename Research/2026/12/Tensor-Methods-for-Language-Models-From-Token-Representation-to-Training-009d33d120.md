---
title: "Tensor Methods for Language Models: From Token Representation to Training, Adaptation, Inference, Compression, and Interpretability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.30505"
tags: ["张量分解", "LLM综述", "压缩实现差距"]
---

# Tensor Methods for Language Models: From Token Representation to Training, Adaptation, Inference, Compression, and Interpretability

综述LLM中的张量方法与张量网络，按七阶段生命周期与组件两视角组织，并提出衡量理论压缩与实测加速差距的指标ρ_gap。

[阅读原文](https://arxiv.org/abs/2608.30505)

## 内容

arXiv:2608.30505v2 Announce Type: replace-cross
Abstract: Large language models (LLMs) are built from structured high-dimensional objects such as token representations, weights, adaptation updates, caches, and activations, whose multilinear structure is underexploited by the conventional matrix-centric view. Tensor decompositions and tensor networks provide a principled algebraic language for this structure, yet the literature often treats them as isolated compression mechanisms. This survey organizes tensor methods for LLMs through two complementary views: a seven-stage lifecycle taxonomy covering tokenization, embeddings, pre-training, adaptation, compression, inference, and interpretability, and a component view covering embeddings, attention, and feed-forward networks. We provide unified notation and theoretical foundations, analyze tensorization strategies for individual Transformer components, and compare methods at each lifecycle stage while making differences in evaluation protocols and model scales explicit. We further connect tensor methods to neighboring efficiency techniques and probabilistic tensor networks. Finally, we synthesize open challenges and introduce $\rho\_{\rm gap}$, a metric for the compression-realization gap between theoretical memory reduction and measured system-level speedup. By treating tensorization as a common structural principle, the survey provides a structured entry point to tensorized language models and clarifies when parameter savings can plausibly translate into memory efficiency, computational efficiency, or interpretability. The GitHub page dedicated to this paper is accessible at https://github.com/ma-tt-a/awesome-tensor-methods-for-llms.
