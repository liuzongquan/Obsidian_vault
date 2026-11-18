---
title: "StyleComposer: Training-Free Multi-Reference Style Composition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.05213"
tags: ["StyleComposer", "多参考风格", "免训练"]
---

# StyleComposer: Training-Free Multi-Reference Style Composition

提出免训练StyleComposer，将颜色、纹理、结构分别路由至潜变量坐标、注意力KV与Query实现风格组合。

[阅读原文](https://arxiv.org/abs/2608.05213)

## 内容

arXiv:2608.05213v2 Announce Type: replace
Abstract: The color, texture, and structure of an image can come from different references, but reference-guided generators transfer each reference as a single style signal. We find that in a diffusion transformer, every pathway that brings in a reference transfers multiple attributes, yet each attribute has one representation in which it is most directly controllable. Guided by this finding, we design StyleComposer to route color through the chromatic coordinates of the latent, texture through the attention keys and values, and structure through the queries, and to limit what else each route admits from its reference. Without training or inversion, StyleComposer follows the references and the prompt together more closely than stylization methods and multi-image generators, and it sets the strength of each attribute separately.
