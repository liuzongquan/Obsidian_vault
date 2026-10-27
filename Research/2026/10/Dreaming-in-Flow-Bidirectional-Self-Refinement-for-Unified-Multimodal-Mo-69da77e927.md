---
title: "Dreaming in Flow: Bidirectional Self-Refinement for Unified Multimodal Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.08282"
tags: ["BiSe", "统一多模态模型", "自精炼"]
---

# Dreaming in Flow: Bidirectional Self-Refinement for Unified Multimodal Models

提出双向自精炼后训练方法BiSe，用自生成视觉片段反馈同时提升图像生成与理解。

[阅读原文](https://arxiv.org/abs/2609.08282)

## 内容

arXiv:2609.08282v2 Announce Type: replace
Abstract: Unified multimodal models can generate images and interpret them, but their two capabilities are usually optimized with separate supervision. We introduce Bidirectional Self-Refinement via Flow-Direction Feedback and Semantic Replay (BiSe), a post-training method that uses self-generated visual episodes to construct feedback for both pathways. Understanding-guided generation aligns the prompt-conditioned flow direction with an image-conditioned prediction and with the model's response to a repair instruction. Generation-guided understanding replays the source intent through captioning and image generation, and learns a stable semantic evidence profile across the replayed images while separating an independent episode. Flow-matching and source-prompt objectives remain active, and frozen initial-model predictions limit drift. BiSe requires no paired image--text data during post-training. It improves text-to-image compositionality across three unified backbones and visual understanding on the two backbones evaluated for that task.
