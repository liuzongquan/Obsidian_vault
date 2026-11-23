---
title: "Non-Expanding Gated Continued Fraction Architecture for Feedforward Layers in Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26835"
tags: ["连分式架构", "非扩张门控", "前馈层替换"]
---

# Non-Expanding Gated Continued Fraction Architecture for Feedforward Layers in Language Models

提出可替换前馈层的非扩张门控连分式组件，并用对数指数重实现除法，在GPT-2、Llama-3、Mamba-2上吞吐更高。

[阅读原文](https://arxiv.org/abs/2611.26835)

## 内容

arXiv:2611.26835v1 Announce Type: cross
Abstract: Recent work has shown that continued fraction inspired neural architectures (CoFrGeNets) can be highly parameter efficient yet performant for language modeling. In this work, we revisit continued fraction-based channel mixing with the goal of improving its performance and simplifying integration into standard pre-training protocols for language models. We achieve this by two simple yet critical contributions: i) we propose a novel non-expanding gated continued fraction inspired architectural component to replace feedforward layers in established language model architectures that may use vanilla multilayer perceptrons or gated linear units or (vanilla/gated) experts in mixture-of-experts (MoE) type architectures. ii) We propose a way to re-implement divisions -- the non-linearity in these architectures -- in terms of logarithms and exponentials. By experimenting on different language modeling architectures such as GPT-2, Llama-3, Mamba-2 and (nano) Llama-MoE we find that our proposed architecture performs similarly or significantly better than the continued fraction architecture proposed in prior work along with having higher throughput. In addition, our re-implementation of divisions makes training of deeper CoFrGeNets stable without the need for incremental training which was proposed in prior work as a means to stabilize training, but added notable complexity to existing large language model training implementations. Code is available at http://github.com/IBM/CoFrNets
