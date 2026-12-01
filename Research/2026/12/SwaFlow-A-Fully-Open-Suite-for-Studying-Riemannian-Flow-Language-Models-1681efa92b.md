---
title: "SwaFlow: A Fully Open Suite for Studying Riemannian Flow Language Models Across Training and Scale"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38244"
tags: ["SwaFlow", "黎曼流模型", "开源套件"]
---

# SwaFlow: A Fully Open Suite for Studying Riemannian Flow Language Models Across Training and Scale

开源150M到3B超球流语言模型套件与386个训练检查点，发现干净前缀阶段可低成本补足上下文条件能力。

[阅读原文](https://arxiv.org/abs/2611.38244)

## 内容

arXiv:2611.38244v1 Announce Type: cross
Abstract: Riemannian flow language models corrupt text continuously on a curved manifold, but the models of this family released so far are final checkpoints near 0.1B parameters, which do not show how these models change with scale and over training. We release SwaFlow, a fully open suite of hyperspherical flow language models from 150M to 3B parameters trained on 2T tokens of Dolma 3 Mix, with autoregressive twins on the same data. All runs share one data order, which the released code can regenerate down to the documents behind any checkpoint. We release 386 full training states, one every 40B tokens up to 2T for each run. The suite ends in a final 3B model, mid-trained with clean prefixes and weight-averaged from its saved states. With scale, held-out loss and unconditional generation improve, and models recover tokens from noise increasingly far beyond what their embedding table guarantees. Under the standard schedule, conditioning on clean context does not improve with scale, and multiple-choice accuracy stays at chance. A short clean-prefix stage at the end of pretraining supplies this conditioning cheaply at all sizes, and the gains grow with size and budget and transfer to finetuning.
