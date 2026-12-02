---
title: "Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41909"
tags: ["流式视频生成", "语义强制", "交互生成"]
---

# Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation

提出Semantic Forcing将语义演化建模引入因果视频生成，并构建EventVid事件数据集。

[阅读原文](https://arxiv.org/abs/2611.41909)

## 内容

arXiv:2611.41909v2 Announce Type: replace
Abstract: Streaming interactive video generation enables users to dynamically guide evolving video narratives through successive text instructions. However, existing causal video diffusion models often struggle with implausible cross-event transitions and repetitive within-event behaviors, lacking explicit semantic reasoning and long-horizon planning. We introduce Semantic Forcing, a streaming framework that integrates high-level semantic evolution modeling into causal video synthesis. An autoregressive language model planner continuously predicts spatiotemporally aligned visual semantic tokens, with context-aware chain-of-thought reasoning to bridge incoming instructions with evolving visual context. In parallel, a causal diffusion transformer renderer synthesizes video chunks from streaming semantics, leveraging semantic-guided memory retrieval for long-range consistency. To support training, we construct EventVid, an event-centric dataset comprising 2.5M single-event and 245K multi-event videos with fine-grained annotations. Experiments demonstrate superior semantic coherence, instruction following, and visual quality over existing streaming approaches.
