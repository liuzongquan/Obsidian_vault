---
title: "CalliCanvas: Geometry-Constrained Full-Page Chinese Calligraphy Generation from Visual References"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02117"
tags: ["CalliCanvas", "书法生成", "版面规划"]
---

# CalliCanvas: Geometry-Constrained Full-Page Chinese Calligraphy Generation from Visual References

提出Planner-Writer框架CalliCanvas，从参考列生成整页中文书法，推理较稠密采样快6.9倍。

[阅读原文](https://arxiv.org/abs/2612.02117)

## 内容

arXiv:2612.02117v1 Announce Type: new
Abstract: Generating Chinese calligraphy with harmonious passage-level layouts and natural stroke connections across characters remains challenging. Existing glyph-level methods sever these connections, while layout-conditioned page methods require externally specified spatial guidance. We present CalliCanvas, a Planner-Writer framework for high-fidelity passage-level calligraphy generation from reference columns. The Planner predicts geometrically valid layouts from reference columns and target text, ensuring non-overlapping columns and monotonic reading order. Conditioned on the reference and a visual guide compiled from this layout, the Writer jointly synthesizes the full page via conditional flow matching to preserve glyph fidelity while producing natural inter-character connections. Furthermore, the predicted layout guides spatio-temporal token caching, combining periodic token refreshes with condition-background KV/hidden-state reuse to achieve a 6.90x speedup over dense 28-step inference. To address data scarcity, we train CalliCanvas with SFT on authentic reassembled columns followed by preference alignment, and release the training dataset alongside the 347-case CalliCanvasBench. Evaluations confirm superior layout and style fidelity over GPT-Image-2.6 and Seedream-5.
