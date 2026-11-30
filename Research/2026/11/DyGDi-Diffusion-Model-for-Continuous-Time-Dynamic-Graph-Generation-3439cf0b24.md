---
title: "DyGDi: Diffusion Model for Continuous-Time Dynamic Graph Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36253"
tags: ["DyGDi", "动态图生成", "扩散模型"]
---

# DyGDi: Diffusion Model for Continuous-Time Dynamic Graph Generation

论文提出动态图扩散模型DyGDi，一次生成整窗事件及其特征，并用新事件词元化解决并行生成中的节点身份问题。

[阅读原文](https://arxiv.org/abs/2611.36253)

## 内容

arXiv:2611.36253v1 Announce Type: new
Abstract: Dynamic graph generation has emerged as a powerful paradigm for modeling evolving structural phenomena. By synthesizing a stream of events, it can capture real-world network evolution over time. However, generation remains limited and slow as dynamic graphs grow in both size and feature dimensionality, limiting practical use. We introduce Dynamic Graph Diffusion (DyGDi), a new dynamic graph generation model that leverages diffusion to jointly model a window of events and their features. DyGDi generates the entire window in a single pass. This yields faster generation and lets events and features attend to one another, allowing the model to learn more coherent dynamics. To address a node-identity issue arising from this parallel generation, we introduce a new event tokenization that injects more information about event appearance, anchoring newly generated nodes to their identities. Altogether, we show that DyGDi trains and generates more efficiently than previous models and scales better. It produces graphs with high-quality node-feature and topological properties.
