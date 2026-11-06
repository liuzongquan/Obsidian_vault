---
title: "{\\alpha}Depth: Learning Scene-Level Soft Boundary Decomposition for Stereo Conversion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.00386"
tags: ["αDepth", "立体转换"]
---

# {\alpha}Depth: Learning Scene-Level Soft Boundary Decomposition for Stereo Conversion

提出αDepth分层表示与圆形Alpha表示，在场景级软边界分解上提升立体转换质量，抑制背景溢出。

[阅读原文](https://arxiv.org/abs/2606.00386)

## 内容

arXiv:2606.00386v3 Announce Type: replace
Abstract: Accurately modeling soft boundaries, e.g., hair and defocus blur, is a fundamental challenge in stereo conversion due to the ambiguous blending of foreground and background. Existing depth models primarily predict single-layer depth, leading to ambiguity in depth correspondence at soft boundaries. While matting techniques can capture opacity for layered modeling, they often struggle in complex scenes with multiple targets and usually require user intervention. This paper introduces {\alpha}Depth, a layered representation that decomposes soft boundaries for high-fidelity stereo conversion. Specifically, we first resolve mixed color and depth ambiguity by estimating layered color and depth values at soft boundaries. Considering complex multi-target scenes, we design a Circular Alpha Representation (CAR) that shifts the paradigm from global target extraction to local boundary decomposition. Unlike prior matting methods restricted to a single foreground/background, CAR enables efficient scene-level inference without manual guidance. Extensive evaluations demonstrate that {\alpha}Depth achieves state-of-the-art performance in stereo conversion, eliminating background bleeding and structural distortions at soft boundaries.
