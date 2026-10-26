---
title: "DisasterRoute: Evidence-Guided Dual-System Routing for Visual Disaster Question Answering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29231"
tags: ["DisasterRoute", "双系统路由", "灾害问答"]
---

# DisasterRoute: Evidence-Guided Dual-System Routing for Visual Disaster Question Answering

提出Disaster-S1判别模型与基于置信度和灾害证据的双系统路由，选择性复核兼顾精度与延迟。

[阅读原文](https://arxiv.org/abs/2610.29231)

## 内容

arXiv:2610.29231v2 Announce Type: replace
Abstract: Visual question answering from low-altitude UAV imagery must deliver timely and accurate judgments to support disaster response under limited edge computing resources. Routine questions may be answered through direct decisions, whereas more challenging questions may benefit from step-by-step reasoning. However, existing research primarily focuses on improving models' visual understanding and generative reasoning capabilities, with limited exploration of efficient direct decision-making and its adaptive coordination with generative reasoning. We develop Disaster-S1 based on a vision-language model adapted to the disaster domain. Trained for option discrimination, it outputs a probability distribution over answer options in a single multimodal forward pass for fast decision-making. We further propose DisasterRoute, a dual-system routing framework that combines prediction confidence with disaster evidence to decide whether to accept the initial answer or invoke the disaster reasoning model DisasterVL for review. By allocating inference computation on demand, the framework retains the efficiency of direct decision-making and improves overall question-answering accuracy through selective review. Experiments on DisasterBench show that Disaster-S1 achieves superior accuracy with low latency, while DisasterRoute further improves accuracy through selective review at substantially lower latency than full reasoning.
