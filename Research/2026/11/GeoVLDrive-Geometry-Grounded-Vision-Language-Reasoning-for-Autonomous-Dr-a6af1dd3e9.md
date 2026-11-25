---
title: "GeoVLDrive: Geometry-Grounded Vision-Language Reasoning for Autonomous Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32510"
tags: ["GeoVLDrive", "自动驾驶", "NAVSIM"]
---

# GeoVLDrive: Geometry-Grounded Vision-Language Reasoning for Autonomous Driving

GeoVLDrive用3D基础模型特征锚定视觉语言推理，NAVSIM v1达91.8 PDMS并构建3DQA评测。

[阅读原文](https://arxiv.org/abs/2611.32510)

## 内容

arXiv:2611.32510v1 Announce Type: new
Abstract: Vision-language-action (VLA) planners inherit semantic knowledge from pretrained vision-language models, but their reasoning is rarely grounded in 3D scene structure and its evolution over time. We introduce GeoVLDrive, a geometry-grounded VLA framework for 3D spatiotemporal reasoning and planning. Multi-layer features from a 3D foundation model augment the vision-language backbone through gated cross-attention. A structured latent chain of thought (CoT) organizes future scene geometry, key-agent motion, and meta-actions into ordered, separately supervised latent states. An action expert generates trajectory proposals from these states and multi-layer scene features, and ranks them using scene-grounded, interacting score tokens. We also introduce NAVSIM 3DQA to train and evaluate metric 3D spatial and motion understanding. GeoVLDrive achieves 91.8 PDMS on NAVSIM v1 and 90.9 EPDMS on NAVSIM v2. On NAVSIM 3DQA, the geometry-grounded backbone scores 89.2% overall, 4.6 percentage points above the fine-tuned Qwen3-VL-2B baseline. On LingoQA, the backbone achieves 68.6% Lingo-Judge accuracy.
