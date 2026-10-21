---
title: "ReRef-3D: A Benchmark for Spatial Referring Expression-Guided 3D Object Placement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.16011"
tags: ["ReRef-3D", "3D物体放置", "指代基准"]
---

# ReRef-3D: A Benchmark for Spatial Referring Expression-Guided 3D Object Placement

构建ReRef-3D基准含33826条指令与998个桌面场景，评测多种3D多模态模型，区域监督PlaceIt3D放置准确率约80%。

[阅读原文](https://arxiv.org/abs/2608.16011)

## 内容

arXiv:2608.16011v2 Announce Type: replace-cross
Abstract: We introduce ReRef-3D, a benchmark for language-guided single-object placement in controlled 3D tabletop scenes. It contains 33,826 instructions across 998 CLEVR-derived scenes, spanning 16 placement types and direct, one-hop, and two-hop references. Given that an instruction defines a region of acceptable placements rather than one coordinate, predictions are evaluated by relation satisfaction and physical validity. Each instruction also includes a verified natural rephrasing. We evaluate LLaVA-3D, 3D-LLM, 3D-LLaVA, LL3DA, and PlaceIt3D, with PlaceIt3D evaluated under both point-based and region-based supervision. Region-supervised PlaceIt3D achieves the highest placement accuracy at about 80% and LLaVA-3D reaches about 70%. Performance varies by relation type, but nearest and aligned remain the most difficult. Rephrasing has little effect on performance overall.
