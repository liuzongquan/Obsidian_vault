---
title: "StructLens: A Structural Lens for Language Models via Maximum Spanning Trees"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.03328"
tags: ["StructLens", "最大生成树", "表示结构"]
---

# StructLens: A Structural Lens for Language Models via Maximum Spanning Trees

提出基于最大生成树的StructLens框架，发现中间层具有最强的局部跨度组织。

[阅读原文](https://arxiv.org/abs/2603.03328)

## 内容

arXiv:2603.03328v3 Announce Type: replace-cross
Abstract: Language exhibits inherent structures, a property that explains both language acquisition and language change. Given this characteristic, we expect language models to manifest their own internal structures as well. While interpretability research has investigated how models compute representations mechanistically through attention patterns and Sparse AutoEncoders, the organization of the resulting representations is overlooked. To address this gap, we introduce StructLens, a framework to analyze representations through a holistic structural view. StructLens constructs maximum spanning trees based on the semantic representations in residual streams, inspired by tree representation in dependency parsing, and provides summaries of token relationships in representation space. We analyze how contiguous tokens are also nearby in representation space and find that middle layers show the strongest local-span organization. Moreover, analysis of pre-training checkpoints reveals that smaller local units become detectable earlier in pre-training, and larger units later. Our findings demonstrate that StructLens provides insights into how models organize token representations across layers and training. Our code is available at https://github.com/naist-nlp/structlens.
