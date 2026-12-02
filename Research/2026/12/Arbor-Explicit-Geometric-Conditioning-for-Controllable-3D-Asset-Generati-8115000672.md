---
title: "Arbor: Explicit Geometric Conditioning for Controllable 3D Asset Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.23514"
tags: ["Arbor", "3D生成", "几何约束"]
---

# Arbor: Explicit Geometric Conditioning for Controllable 3D Asset Generation

把指定占位与避让的约束网格转为token注入冻结3D生成器，并用路由器按粗3D位置分配约束，比现有几何控制更贴合。

[阅读原文](https://arxiv.org/abs/2606.23514)

## 内容

arXiv:2606.23514v2 Announce Type: replace
Abstract: 3D generators now turn a short prompt into a convincing asset, but they give the artist little control over the space an asset should occupy or avoid. Yet this spatial intent is often known before generation starts. An asset may have to fit a given place in a scene and leave room for what moves around it. A prompt has no words for such a requirement, and an image fixes far more of the object than the artist wants to decide. We present Arbor, a trained attachment that conditions a frozen 3D generator on authored constraint meshes. Hull regions mark space the object has to occupy, and avoidance regions mark space it has to leave empty. Arbor keeps these regions as geometry by converting the constraint meshes into tokens that the frozen generator reads. To bound memory, a router hands each coarse 3D location only the part of the constraint that matters there. The router plugs into the generator twice, first where the coarse structure of the object forms and then in the decoder that adds fine detail. On automatic and hand authored benchmarks, Arbor follows the constraints far more closely than existing geometric control methods and preserves the quality of the generated meshes.
