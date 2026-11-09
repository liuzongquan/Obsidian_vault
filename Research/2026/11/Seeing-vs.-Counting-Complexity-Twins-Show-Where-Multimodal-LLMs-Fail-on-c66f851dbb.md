---
title: "Seeing vs. Counting: Complexity Twins Show Where Multimodal LLMs Fail on Diagrams"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08998"
tags: ["复杂度孪生", "多模态LLM", "图表计数"]
---

# Seeing vs. Counting: Complexity Twins Show Where Multimodal LLMs Fail on Diagrams

用复杂度孪生设计分离多模态LLM图表计数中的读取与计算，发现思维链下模型多能读对但计数失败随答案规模增大。

[阅读原文](https://arxiv.org/abs/2611.08998)

## 内容

arXiv:2611.08998v1 Announce Type: cross
Abstract: When a multimodal LLM miscounts in a diagram, does it fail at seeing or at counting? Existing visual graph and puzzle benchmarks vary visual density and algorithmic hardness together, confounding the two. We pair counting questions about the same drawing that sit in different counting-complexity classes, such as its spanning trees (a determinant) and its simple paths (#P-complete), and use a transcription probe and a text-only control to separate reading from computing. We test Gemini, Gemma and Qwen3-VL models; for the Gemini models, the answer depends on how the model computes. In chain of thought, most of them read small drawings correctly and then fail at counting, at a rate set far more by the size of the answer than by its complexity class (for the primary model, the odds of an exact answer fall 2.38-fold per decade of the answer). Given code and an exact transcription, the primary model counts correctly even on 10x10 grids, and reading becomes the bottleneck: a single view misses horizontal edges, and a second reading of a rotated copy with crop checks reads 86/96 large grids exactly, against 57/96 when the upright reading is simply repeated.
