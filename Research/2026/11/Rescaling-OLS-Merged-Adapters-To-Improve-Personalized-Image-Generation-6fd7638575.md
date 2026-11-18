---
title: "Rescaling OLS-Merged Adapters To Improve Personalized Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22969"
tags: ["OLS合并", "Adapter", "个性化生成"]
---

# Rescaling OLS-Merged Adapters To Improve Personalized Image Generation

论文指出OLS合并适配器会系统性削弱任务信号，并提出重缩放合并更新，在多主体个性化等任务上提升保真度。

[阅读原文](https://arxiv.org/abs/2611.22969)

## 内容

arXiv:2611.22969v1 Announce Type: new
Abstract: Merging multiple adapters into a single image generation model reduces deployment costs while preserving diverse task capabilities or personalization modes. State-of-the-art methods such as RegMean, Mix-of-Show, and Subspace Routing fit the outputs of the merged model to those of the individual adapters using ordinary least squares (OLS). We show that this reconstruction objective systematically shrinks task-specific signals whenever the activation distributions of different tasks overlap, producing a merged adapter that is too weak for downstream use. We derive a decomposition that quantifies this shrinkage and propose rescaling the merged update to restore signal strength. On multi-subject personalization with up to 30 merged adapters, rescaling substantially improves subject fidelity over unscaled baselines. Our approach also improves results on style transfer, concept erasure, image classification, and LLM-based text classification.
