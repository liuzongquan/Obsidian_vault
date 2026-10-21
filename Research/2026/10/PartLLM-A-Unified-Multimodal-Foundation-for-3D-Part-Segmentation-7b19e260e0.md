---
title: "PartLLM: A Unified Multimodal Foundation for 3D Part Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.25832"
tags: ["PartLLM", "3D部件分割", "多模态基础模型"]
---

# PartLLM: A Unified Multimodal Foundation for 3D Part Segmentation

提出统一多模态模型PartLLM，把3D部件分割建模为自回归语义分解，单模型支持文本引导、交互式与全形状分割。

[阅读原文](https://arxiv.org/abs/2609.25832)

## 内容

arXiv:2609.25832v2 Announce Type: replace
Abstract: Part segmentation is a fundamental problem in computer graphics and 3D vision. Recent works have expanded 3D part segmentation beyond fixed taxonomies, but existing approaches typically only address a specific setting, such as text-guided part segmentation or point-based interaction. In this work, we argue that these settings can be unified as an intent-conditioned generative problem, where different prompts specify the desired part decomposition. To this end, we introduce PartLLM, a unified multimodal model that formulates 3D part segmentation as autoregressive semantic decomposition. Conditioned on an input shape and a user prompt, PartLLM autoregressively generates semantic part hypotheses as queries for mask prediction and feeds them to a decomposition-aware decoder that jointly predicts coherent part masks. This unified design supports text-guided part segmentation, interactive segmentation, and full-shape semantic decomposition with controllable granularity within a single model. Extensive experiments across these task settings show that PartLLM consistently outperforms task-specific baselines, demonstrating the effectiveness of unifying 3D part segmentation under an intent-conditioned generative formulation.
