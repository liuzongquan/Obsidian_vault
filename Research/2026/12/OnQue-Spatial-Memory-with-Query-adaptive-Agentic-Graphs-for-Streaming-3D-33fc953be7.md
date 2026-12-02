---
title: "OnQue: Spatial Memory with Query-adaptive Agentic Graphs for Streaming 3D Visual Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01380"
tags: ["OnQue", "3D视觉定位", "智能体记忆"]
---

# OnQue: Spatial Memory with Query-adaptive Agentic Graphs for Streaming 3D Visual Grounding

提出智能体记忆框架OnQue，将持久空间记忆与查询自适应图分离，在流式3D视觉定位中提升精度并降低存储与处理开销。

[阅读原文](https://arxiv.org/abs/2612.01380)

## 内容

arXiv:2612.01380v1 Announce Type: new
Abstract: Open-vocabulary 3D visual grounding from streaming observations requires embodied agents to preserve visual and geometric evidence for queries about previously observed objects. Existing methods based on 3D Gaussian Splatting (3DGS) often precompute and store detailed semantic representations, increasing processing and storage costs as observations accumulate and risking a mismatch with the object granularity and spatial relations required by later queries. We propose OnQue, a novel agentic memory framework for efficient grounding using 3DGS. OnQue separates Persistent Spatial Memory (PSM) from Transient Semantic Structure (TSS), preserving scene geometry and appearance in an incrementally updated Gaussian map. For each query, we render relevant views to construct a Query-adaptive Agentic Graph (Q-Graph) containing only the required objects, parts, and spatial relations, without retaining original RGB observations in PSM. Within Q-Graph, the Node Agent associates candidate objects and parts with Gaussian regions, while the Edge Agent evaluates spatial relations using visual and geometric evidence to select targets from these candidates. The Review Agent checks the results against the original query and guides targeted revisions. After grounding, Q-Release discards Q-Graph while retaining PSM, improving storage efficiency by preventing query-specific semantic structures from accumulating. Using the same Gaussian map across methods, OnQue achieves higher grounding accuracy than streaming and offline 3DGS baselines, despite their precomputed or incrementally maintained semantic representations, while also requiring less processing time, persistent storage, and peak GPU memory usage.
