---
title: "The Locality Trade-off in Masked Patch Self-Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33223"
tags: ["掩码自蒸馏", "DINOv2", "局部性代价"]
---

# The Locality Trade-off in Masked Patch Self-Distillation

用两项无标注诊断发现掩码patch自蒸馏的语义收益伴随随规模变化的局部性代价：小模型patch对应性下降，大模型深层像素与纹理证据线性可及性变弱。

[阅读原文](https://arxiv.org/abs/2610.33223)

## 内容

arXiv:2610.33223v1 Announce Type: new
Abstract: Masked patch self-distillation is a key component of modern vision foundation models, including DINOv2 and DINOv3, yet its implications for local visual information remain unclear. We show that its semantic benefits can coexist with a scale-dependent locality cost. Using two annotation-free diagnostics, we distinguish recoverable local appearance from spatial correspondence. In smaller models, adding iBOT substantially weakens patch correspondence while largely preserving appearance decodability. In larger models, correspondence improves, but pixel and texture evidence becomes less linearly accessible in deep features. Thus, scaling changes the form of the locality cost rather than uniformly eliminating it. Our analysis of Gram anchoring further shows that preserving patch relations does not guarantee simultaneous improvements in both properties. These findings motivate evaluating and designing visual representations around the complementary demands of semantic abstraction, appearance preservation, and spatial correspondence. Our code is available at https://github.com/winci-ai/jea.
