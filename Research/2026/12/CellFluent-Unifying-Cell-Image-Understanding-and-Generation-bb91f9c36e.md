---
title: "CellFluent: Unifying Cell Image Understanding and Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05394"
tags: ["CellFluent", "细胞图像", "扰动生成"]
---

# CellFluent: Unifying Cell Image Understanding and Generation

提出统一细胞图像理解与生成模型CellFluent，经文本表型路由提升扰动生成，FID降62%/30%。

[阅读原文](https://arxiv.org/abs/2612.05394)

## 内容

arXiv:2612.05394v1 Announce Type: new
Abstract: Understanding observed cellular phenotypes and generating morphological responses to perturbations are intrinsically linked tasks in microscopy, yet existing models that generate cell images under perturbation map the perturbation identity directly to pixels. This leaves morphological changes entangled in model weights and limits generalization to unseen perturbations. We introduce CellFluent, a unified mixture-of-transformers model that integrates microscopy visual question answering (VQA), localization, and perturbation-conditioned generation, enabling understanding to guide generation both implicitly and explicitly. Implicitly, a two-stage adaptation strategy that learns VQA and localization before generation empirically improves generation quality. Explicitly, we route generation through a text phenotype---an interpretable description of expected morphological changes. This decouples unseen perturbation prediction into reasoning and rendering: simply retrieving descriptions from similar seen compounds improves unseen generation without retraining. Across benchmarks, CellFluent rivals a dedicated understanding specialist (+11.3 GRIT in localization) while setting a new state of the art in generation, cutting FID by 62% (seen) and 30% (unseen) and raising unseen mechanism-of-action (MoA) macro-F1 by 8.7 points over prior methods.
