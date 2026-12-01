---
title: "DexWM-Bench: Evaluating Fine-Grained Control and Interaction Fidelity for Dexterous World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38699"
tags: ["DexWM-Bench", "灵巧操作", "世界模型"]
---

# DexWM-Bench: Evaluating Fine-Grained Control and Interaction Fidelity for Dexterous World Models

提出灵巧操作世界模型基准，从细粒度控制精度、交互保真与下游执行三维度评测多个现有模型。

[阅读原文](https://arxiv.org/abs/2611.38699)

## 内容

arXiv:2611.38699v1 Announce Type: new
Abstract: World models for dexterous manipulation promise to support planning and policy learning by predicting the consequences of robot actions. Their utility depends on faithfully capturing fine-grained finger motions and hand-object interactions, where small control differences can change manipulation outcomes. However, existing evaluation methods provide limited systematic coverage of these dynamics. To address this gap, we introduce DexWM-Bench, a dedicated benchmark that evaluates dexterous world models along three complementary dimensions, namely fine-grained control accuracy, interaction fidelity, and downstream execution utility. It combines full-task sequences, critical interaction clips covering both successful and failed outcomes, and controlled action comparisons that isolate the motion of a targeted arm or finger. These evaluations examine whether commanded motions are realized, whether object responses and interaction outcomes match the reference, and whether generated videos support task execution when decoded into robot actions. We further evaluate generalization across appearance changes, object replacements, and novel tasks. We evaluate multiple widely-used world models spanning general-purpose video generators, action-conditioned world models, and world action models under the same protocol. Our results motivate action-conditioning mechanisms tailored to dexterous hands and persistent modeling of object states through occlusion.
