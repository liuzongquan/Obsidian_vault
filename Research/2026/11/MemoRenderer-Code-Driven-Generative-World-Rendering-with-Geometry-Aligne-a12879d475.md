---
title: "MemoRenderer: Code-Driven Generative World Rendering with Geometry-Aligned Memory"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37359"
tags: ["MemoRenderer", "世界渲染", "几何对齐记忆"]
---

# MemoRenderer: Code-Driven Generative World Rendering with Geometry-Aligned Memory

提出MemoRenderer代码驱动生成式世界渲染器，用几何对齐视觉记忆提升外观一致性。

[阅读原文](https://arxiv.org/abs/2611.37359)

## 内容

arXiv:2611.37359v1 Announce Type: new
Abstract: Code-driven world models use coding agents and engines to control world evolution, while video models synthesize appearance. However, persistent world state alone does not ensure consistent appearance beyond a streaming renderer's recent context. We present MemoRenderer, a generative world renderer with geometry-aligned visual memory. Engine-provided normal and instance maps constrain scene structure, while world coordinate maps (WCMs) and instance-level canonical coordinate maps (CCMs) establish surface correspondences across viewpoints and object motion. Code-driven retrieval uses these correspondences to select historical patches as memory context, achieving better appearance consistency than learnable memory baselines under the same conditioning. To avoid searching an ever-growing history, a persistent, instance-based memory bank deduplicates historical observations and stores key-value entries from completed chunks. Subsequent chunks search only this bank, reducing retrieval overhead during inference. We introduce CodeMemBench to evaluate visual memory in static scenes and dynamic code-driven worlds. Experiments show improved contextual appearance consistency over recent generative renderers.
