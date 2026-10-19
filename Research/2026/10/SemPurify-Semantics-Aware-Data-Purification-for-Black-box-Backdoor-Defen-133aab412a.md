---
title: "SemPurify: Semantics-Aware Data Purification for Black-box Backdoor Defense"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23589"
tags: ["SemPurify", "后门防御", "数据净化"]
---

# SemPurify: Semantics-Aware Data Purification for Black-box Backdoor Defense

提出语义感知数据净化框架SemPurify，用多级语义引导T2I模型修复样本，在分类、CLIP与生成模型场景去除后门。

[阅读原文](https://arxiv.org/abs/2610.23589)

## 内容

arXiv:2610.23589v1 Announce Type: new
Abstract: Backdoor attacks have emerged as a critical security threat in machine learning, where adversaries embed triggers within poisoned training samples to manipulate a model's predictions on targeted inputs while leaving its general behavior unaffected. This stealthy nature makes backdoor attacks difficult to detect, as the model functions normally until activated by a specific malicious trigger. Current purification-based defenses use image transformations (e.g., blurring) to disrupt trigger patterns but often degrade image quality. Even with advanced restoration techniques like diffusion models, these approaches can still alter visual or semantic information, reducing utility for downstream tasks. To address this, we propose the first semantics-aware data purification framework for black-box backdoor defense, SemPurify, which explicitly incorporates multi-level semantics (i.e., low-level semantic embeddings and high-level image tags) within a text-to-image (T2I) framework to guide image restoration during purification. Using this semantic information, the T2I model subsequently refines the transformed samples, helping preserve visual details and semantic information during restoration. Extensive experiments spanning multiple backdoor scenarios, i.e., classification models, CLIP-style encoders, and generative models, demonstrate that SemPurify reliably removes backdoors while effectively preserving semantic information for downstream tasks.
