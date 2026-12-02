---
title: "ScaffoldNav: Geometric Scaffolding for Efficient Vision-Language Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.02697"
tags: ["ScaffoldNav", "视觉语言导航", "几何记忆"]
---

# ScaffoldNav: Geometric Scaffolding for Efficient Vision-Language Navigation

提出ScaffoldNav以几何监督查询状态作记忆，提升连续视觉语言导航性能。

[阅读原文](https://arxiv.org/abs/2610.02697)

## 内容

arXiv:2610.02697v2 Announce Type: replace-cross
Abstract: Vision-and-language navigation (VLN) requires an embodied agent to follow natural-language instructions and use visual observations to reach a target location. This task demands spatial reasoning, yet Video-LLM navigation policies inherit weak 3D geometric priors from 2D pretraining, and existing geometry-aware extensions incur persistent costs from depth sensors, 3D encoders, or per-step perception tools. We propose ScaffoldNav, a framework that retains eight geometry-supervised query states per frame as geometric memory spanning the full navigation history for action decoding. Three complementary current-view targets supervise these states: depth for distance and layout, traversability for potentially walkable surfaces, and passage connectivity for structures associated with route continuation. ScaffoldNav first learns a compact depth tokenizer offline, then supervises dedicated query states to reconstruct these targets. After training, the tokenizer, target generators, and reconstruction heads are discarded. The geometric memory mechanism is retained at inference, enabling subsequent actions to access earlier spatial cues beyond the current visual window. Extensive experiments show that ScaffoldNav consistently outperforms leading vision-only navigators on continuous VLN benchmarks, with gains across backbones and in real-world deployment.
