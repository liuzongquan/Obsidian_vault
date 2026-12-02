---
title: "VLMat: VLM-Guided Multi-View Material Estimation for Complex Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00713"
tags: ["VLMat", "材质估计", "VLM引导"]
---

# VLMat: VLM-Guided Multi-View Material Estimation for Complex Scenes

VLMat用视觉语言模型给出物体粗糙度与金属度类别，再由网络细化并结合冻结几何模型保证多视角一致。

[阅读原文](https://arxiv.org/abs/2612.00713)

## 内容

arXiv:2612.00713v1 Announce Type: new
Abstract: Material estimation from images is ambiguous: roughness and metallicity are hard to judge where reflections are weak. Inspired by how humans recognize what a surface is made of and move their heads to see its reflections shift, we combine both cues in a feed-forward network for sparse multi-view material estimation. A vision-language model (VLM) assigns each object roughness and metallicity classes, which the network refines into continuous per-pixel estimates through area-weighted cross-attention. Then, a frozen geometry model supplies cross-view correspondence to a trainable material branch, keeping predictions consistent across views. As scene datasets lack roughness and metallicity labels, we re-render them with object-level materials under varied lighting. On synthetic benchmarks, we more than halve roughness and metallicity error against the best prior method and reduce it by a third against methods retrained on our data, with better cross-view consistency.
