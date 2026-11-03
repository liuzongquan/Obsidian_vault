---
title: "Understanding, Predicting, and Steering LLM Behavior via Representational Effective Theory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.09294"
tags: ["RET", "宏观状态", "对齐伪装"]
---

# Understanding, Predicting, and Steering LLM Behavior via Representational Effective Theory

从隐状态轨迹学习低维宏观状态，可提前预测谄媚与对齐伪装，并可引导模型推理方向。

[阅读原文](https://arxiv.org/abs/2605.09294)

## 内容

arXiv:2605.09294v3 Announce Type: replace-cross
Abstract: Large language models (LLMs) assist with writing, teaching, programming and decision-making, yet the computations underlying their behaviour remain largely opaque. Full access to every weight and activation does not by itself yield understanding: a microscopic description need not reveal how computation is organized at the level that governs behaviour. Complex systems are often understood instead through a few macroscopic variables whose dynamics capture the behaviour of interest, as temperature and pressure do for molecular motion in thermodynamics. Here we show that such an effective description of LLM computation can be learned directly from data. We introduce Representational Effective Theory (RET), a framework that learns low-dimensional macrostates and their dynamics from a model's hidden-state trajectories. These macrostates exhibit approximately closed dynamics and trace interpretable trajectories through reasoning. They also predict sycophancy and alignment faking early in generation, while steering the model towards selected macrostates produces corresponding changes in its reasoning. Together, these results show that LLM computation admits useful macroscopic descriptions that support interpretation, prediction and control.
