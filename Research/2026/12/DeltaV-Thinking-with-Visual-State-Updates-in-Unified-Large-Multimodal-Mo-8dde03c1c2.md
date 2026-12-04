---
title: "DeltaV: Thinking with Visual State Updates in Unified Large Multimodal Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.08434"
tags: ["DeltaV", "视觉状态更新", "统一多模态模型"]
---

# DeltaV: Thinking with Visual State Updates in Unified Large Multimodal Models

提出DeltaV将统一多模态模型的中间视觉状态改为增量更新建模，配合VU-Tok与VU-Router及Struct-CoT数据集，六个推理基准平均准确率提升3.9点、视觉token减51.4%。

[阅读原文](https://arxiv.org/abs/2607.08434)

## 内容

arXiv:2607.08434v2 Announce Type: replace
Abstract: Unified Large Multimodal Models (ULMMs) enable interleaved multimodal reasoning through intermediate visual states, but existing methods typically generate each state as a full image, repeatedly regenerating unchanged content and limiting improvements in reasoning performance. To address this limitation, we introduce DeltaV, which shifts visual generation from reconstructing complete states to modeling their incremental changes. Specifically, a history-conditioned Visual Update Tokenizer (VU-Tok) captures visual transitions through compact update tokens, while a Visual Update Router (VU-Router) allocates more tokens to larger changes and fewer to smaller ones. To train such models, we further construct Struct-CoT, a large-scale interleaved multimodal reasoning dataset containing 1.05M samples across 44 task domains. Compared with full-image generation, DeltaV improves average reasoning accuracy by 3.9 percentage points across six reasoning benchmarks, while reducing generated visual tokens by 51.4% and end-to-end inference latency by 32.0% on the Struct-CoT test set. Code, models, and StructCoT will be released at [https://github.com/Pengjie-W/DeltaV](https://github.com/Pengjie-W/DeltaV?utm\_source=chatgpt.com).
