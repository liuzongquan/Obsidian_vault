---
title: "SteerSlider: Continuous Appearance Editing of 3D Assets"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01602"
tags: ["SteerSlider", "3D资产编辑", "语义滑块"]
---

# SteerSlider: Continuous Appearance Editing of 3D Assets

提出首个3D资产语义滑块SteerSlider，仅用2D编辑器监督训练文本条件编码器，过渡平滑度提升2.2倍。

[阅读原文](https://arxiv.org/abs/2612.01602)

## 内容

arXiv:2612.01602v1 Announce Type: cross
Abstract: Generative models now produce high-quality 3D assets in seconds, but refining them requires fine control over appearance: making a car slightly more rusted, or turning a statue partway to gold. Semantic sliders provide this control: a text prompt names the attribute, and a single scalar sets how far the result moves from its original appearance toward it. Existing methods provide only part of this: 2D sliders lose 3D consistency when lifted to 3D one strength at a time, 3D editing methods return a single result with no strength control, and 3D morphing requires a target asset instead of a text prompt. Steerable visual representations have shown that a text prompt can select what a frozen vision encoder represents among the content already in an image. We show that text can also transform that content: given an image and an attribute prompt, we train a text-conditioned encoder to output the features of that image as if the attribute had been applied, supervised only by a 2D image editor and without any paired 3D data. Because image-to-3D generators are conditioned on exactly these features, a path between the original and the transformed features becomes a slider inside the generator. The result is SteerSlider, to the best of our knowledge the first semantic slider for 3D assets. It outperforms 2D sliders lifted to 3D on all slider and edit metrics, with 2.2x smoother transitions.
