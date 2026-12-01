---
title: "SE-MoLoRA: Shared-Expert LoRA Adapters for Domain-Specific Photographic Assessment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.17514"
tags: ["SE-MoLoRA", "LoRA", "摄影评估"]
---

# SE-MoLoRA: Shared-Expert LoRA Adapters for Domain-Specific Photographic Assessment

提出共享专家LoRA框架SE-MoLoRA，用共享适配器加构图、光照、技术专家适配器提升摄影评估的领域特定批评质量。

[阅读原文](https://arxiv.org/abs/2608.17514)

## 内容

arXiv:2608.17514v3 Announce Type: replace
Abstract: Vision-language models can describe images fluently but often struggle to provide actionable photographic critique because semantic understanding and aesthetic judgment remain entangled. We propose SE-MoLoRA, a modular, parameter-efficient framework for adapting a vision-language model to domain-specific photographic assessment. SE-MoLoRA combines an always-active shared LoRA adapter, which captures cross-domain photographic knowledge, with specialist adapters that model residual expertise in composition, lighting, and technical quality. The specialists are trained over the shared representation using orthogonal regularization, and a multimodal router selects a specialist based on the input image and user query. We evaluate SE-MoLoRA on domain-specific critique data distilled from the Reddit Photo Critique Dataset. Across the shared adapter and three specialists, SE-MoLoRA yields relative improvements over monolithic LoRA of 15-82% in BERTScore F1, 3-27% in SBERT cosine similarity, and 16-87% in ROUGE-L F1. It is preferred over the zero-shot base model in 55-73% of LLM-judged pairwise comparisons, and the shared adapter is preferred over monolithic LoRA in 84.6% of comparisons. Finally, SVD-based analysis shows that the mean cosine similarity among specialist adapters decreases from 0.64 to 0.53 when the shared adapter is introduced and to 0.43 with orthogonal regularization, indicating more distinct and complementary specialization. The source code, prompts, and evaluation suite for SE-MoLoRA are publicly available at https://github.com/bikhanal/semolora.
