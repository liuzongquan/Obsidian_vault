---
title: "Wizmos: Parameterized Word Gizmos for Multimodal Image Attribute Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35512"
tags: ["wizmos", "属性控制", "文生图"]
---

# Wizmos: Parameterized Word Gizmos for Multimodal Image Attribute Control

提出wizmos，为提示词附加参数化属性控件，连续控制文生图几何、外观与语义属性。

[阅读原文](https://arxiv.org/abs/2611.35512)

## 内容

arXiv:2611.35512v1 Announce Type: cross
Abstract: Input prompts to text-to-image models leave many visual choices unspecified, with few ways to explore them. We introduce wizmos (word gizmos): reusable, parameterized controls attached to prompt words, mapping meaningful attribute parameters to corresponding visual changes. Each wizmo exposes a continuous attribute-specific domain, such as a colour wheel or a two-dimensional spatial region, through which users can explore different values of the attribute. Once constructed, wizmos transfer across generations and compose on and across objects, forming a reusable toolbox for exploring the generator's unspecified choices. Our general framework learns mappings from attribute parameters to contextualized text-state offsets in a frozen multimodal diffusion transformer. We fit these mappings to produce continuous visual changes along attribute scales defined through geometric measurements, reference comparisons, or scores from predictors and VLMs. We demonstrate wizmos spanning geometry, appearance, and semantic and perceptual attributes, including specifications and parameterizations unsupported by prior art. We evaluate their accuracy, progression, preservation, transfer and composition, and show applications in interactive editing and exploration. Project page: https://www.cs.toronto.edu/~zhaoqi/wizmos/
