---
title: "What Stays in the Picture? From Redundant Instructions to Dependency-Aware Image Editing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27388"
tags: ["CRIE-Agent", "冗余指令编辑", "CRIE-S"]
---

# What Stays in the Picture? From Redundant Instructions to Dependency-Aware Image Editing

提出CRIE-Agent与含1万条指令的CRIE-S基准，将复杂冗余编辑需求归并为最终意图，完整编辑成功率由0%升至27.5-50%。

[阅读原文](https://arxiv.org/abs/2611.27388)

## 内容

arXiv:2611.27388v1 Announce Type: new
Abstract: We introduce complex redundant-instruction image editing, where a single request specifies multiple objects, their attributes, and spatial relations while revising or canceling earlier editing requirements. Direct editing can fail to recover this intent, while splitting the request into successive steps can preserve obsolete edits and visual errors. Our key insight is to resolve the revision history into a final editing target that jointly guides planning and verification, so that obsolete requests do not become visual edits. Based on this insight, CRIE-Agent learns to consolidate revisions into object-level final intent and executes the retained objects in reference-first blocks, establishing referenced objects before their dependents. Verification then guides complete re-execution from the source image, with conditional layout hints, preventing visual errors from failed attempts from being carried into subsequent ones. We also construct CRIE-S, a benchmark containing 10,000 complex and redundant editing instructions with exact final intent annotations. Across five image-editing backends on CRIE-S, CRIE-Agent raises complete editing success from 0% under direct editing to 27.5--50.0%.
