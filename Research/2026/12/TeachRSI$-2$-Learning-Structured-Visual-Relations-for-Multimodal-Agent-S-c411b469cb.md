---
title: "TeachRSI$^2$: Learning Structured Visual Relations for Multimodal Agent Self-Improvement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38690"
tags: ["TeachRSI²", "多模态Agent", "递归自改进"]
---

# TeachRSI$^2$: Learning Structured Visual Relations for Multimodal Agent Self-Improvement

提出TeachRSI²，结合Harness演化与课程式模型学习，将多模态Agent视觉交互经验内化，三个基准稳定提升。

[阅读原文](https://arxiv.org/abs/2611.38690)

## 内容

arXiv:2611.38690v1 Announce Type: cross
Abstract: Recursive self-improvement (RSI) of multimodal agents requires turning visual interaction experience into reusable capabilities. Existing RSI methods reuse interaction experience by refining external instructions, programs, and triggering rules while keeping model parameters fixed. Two challenges in this process motivate our approach: 1) Continued accumulation of external guidance can increase execution overhead and dependence on specialized rules, motivating the internalization of reusable capabilities into model parameters. 2) Small targets, cluttered backgrounds, and unclear evidence can make raw visual experience difficult to learn from directly, motivating more learnable training examples. We propose Teacher-guided dual-loop Recursive Self-Improvement (TeachRSI$^2$), which couples harness evolution with curriculum-based model learning. Harness-RSI uses teacher feedback to refine execution strategies and identify model weaknesses. Model-RSI constructs multiple views of the same task through image augmentation while preserving necessary evidence, and organizes the resulting examples into an easy-to-hard curriculum, progressing from clearer views to more challenging visual conditions. Alongside verified answer and action supervision, a visual relation loss encourages consistent predictions under answer-preserving transformations and correct answer mappings under reference-frame changes. Harness and model updates alternate, with the refined harness supplying training experience and the updated model enabling further harness refinement and the removal of redundant guidance when performance is preserved. Experiments on TIR-Bench, MME-RealWorld-Lite, and BLINK demonstrate consistent improvements over harness, model, and joint optimization baselines across student backbones, supporting the effectiveness of learning from structured visual experience.
