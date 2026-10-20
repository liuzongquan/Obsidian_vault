---
title: "RADD: Retrieval-Anchored Discrete Diffusion for Multi-Modal Knowledge Graph Completion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.25693"
tags: ["多模态KG补全", "离散扩散", "检索锚定"]
---

# RADD: Retrieval-Anchored Discrete Diffusion for Multi-Modal Knowledge Graph Completion

提出RADD，把检索分布作为离散扩散的锚点做多模态知识图谱补全，三个基准优于强基线。

[阅读原文](https://arxiv.org/abs/2604.25693)

## 内容

arXiv:2604.25693v3 Announce Type: replace
Abstract: Multi-modal knowledge graph completion aims to infer missing links by integrating structural, visual, and textual information. However, global retrieval can leave fine-grained entity ambiguity unresolved, while shortlist-only prediction excludes answers missed by candidate selection. We propose Retrieval-Anchored Discrete Diffusion (RADD), a unified framework that turns retrieval uncertainty into a probabilistic reference for multimodal refinement. By anchoring discrete diffusion to the query-specific retrieval distribution, RADD learns how complementary multimodal evidence should revise entity preferences, coupling global retrieval with fine-grained disambiguation. Bidirectional learning unifies head and tail refinement, while coverage-aware inference adapts ranking corrections to candidate coverage without restricting predictions to the retrieved set. Experiments on three MMKGC benchmarks demonstrate RADD's effectiveness and consistent improvements over strong baselines and its matched retriever.
