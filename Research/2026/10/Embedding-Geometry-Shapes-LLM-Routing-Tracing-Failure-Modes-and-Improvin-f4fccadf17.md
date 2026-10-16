---
title: "Embedding Geometry Shapes LLM Routing: Tracing Failure Modes and Improving Generalization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19198"
tags: ["LLM路由", "嵌入几何", "隐藏状态"]
---

# Embedding Geometry Shapes LLM Routing: Tracing Failure Modes and Improving Generalization

用 Qwen2.5-7B 深层隐藏状态替代语义嵌入做路由，在 RouterBench 上超过语义嵌入基线。

[阅读原文](https://arxiv.org/abs/2610.19198)

## 内容

arXiv:2610.19198v1 Announce Type: new
Abstract: With the growing number of LLMs available, selecting which one to use for a prompt has become a key question. A large part of the routing literature relies on semantically embedding prompts into a vector space and then applying a lightweight classifier to the embedded representations. These methods perform robustly in-distribution but they struggle to generalize to unseen tasks. By studying the geometry of semantic embeddings, we trace a clear failure mode: features that determine the neighbors of unseen prompts are an unreliable proxy for LLM selection. We therefore replace the semantic embedding with the following map: we run a partial forward pass of Qwen2.5-7B-Instruct on the prompt and use the hidden state of its last token at a deep layer as the representation. When applying kNN and other simple classifiers to this new representation, we obtain a clear result in generalization: on average across cost penalties, their performance improves. Moreover, kNN and another simple classifier that we propose outperform every evaluated semantic-embedding baseline. Our two simple methods also beat a recent SoTA hidden-states based router on RouterBench.
