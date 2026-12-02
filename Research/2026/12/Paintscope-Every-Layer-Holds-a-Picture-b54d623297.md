---
title: "Paintscope: Every Layer Holds a Picture"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01558"
tags: ["Paintscope", "视觉语言模型", "可解释性"]
---

# Paintscope: Every Layer Holds a Picture

提出免训练框架Paintscope，用共享权重的生成器绘出VLM各层已提取的视觉内容，发现中层同时出现绘图与命名。

[阅读原文](https://arxiv.org/abs/2612.01558)

## 内容

arXiv:2612.01558v1 Announce Type: cross
Abstract: Existing interpretability tools inspect vision-language models (VLMs) only through pre-selected labels or text projections, leaving sub-verbal visual representations unseen. Leveraging image generators that share weights with VLM backbones, we introduce Paintscope, a training-free framework that restricts source attention to the first $l$ layers while running remaining layers normally on the final-layer manifold. Without receiving input pixels, the generator paints what the model has extracted by depth $l$ alongside the language head's verbal description, exposing the generator's default prior at $l{=}0$. Drawing and naming emerge together at middle depths: 86% of painted source objects are named in complete descriptions, while Paintscope also recovers unmentioned ground-truth objects and spatial layouts missed by caption-to-image baselines. Across eight VLMs, reading follows a coarse-to-fine trend from scene gist and objects to colour and text, qualified by resolution and connector limits, while smooth state trajectories produce abrupt subject flips once visual evidence overtakes the default prior. Finally, applying the same mask to individual regions or words localises their causal role in both description and picture.
