---
title: "Multimodal Latent Reasoning via Hierarchical Visual Cues Injection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.05359"
tags: ["HIVE", "多模态潜在推理", "视觉线索注入"]
---

# Multimodal Latent Reasoning via Hierarchical Visual Cues Injection

论文提出HIVE框架，通过递归扩展Transformer块并在潜在空间注入分层视觉线索，实现多步多模态推理。

[阅读原文](https://arxiv.org/abs/2602.05359)

## 内容

arXiv:2602.05359v3 Announce Type: replace
Abstract: The advancement of multimodal large language models (MLLMs) has enabled impressive perception capabilities. However, their reasoning process often remains a "fast thinking" paradigm, reliant on end-to-end generation or explicit, language-centric chains of thought (CoT), which can be inefficient, verbose, and prone to hallucination. This work posits that robust reasoning should evolve within a latent space, integrating multimodal signals seamlessly. We propose multimodal latent reasoning via HIerarchical Visual cuEs injection (\emph{HIVE}), a novel framework that instills deliberate, "slow thinking" without depending on superficial textual rationales. Our method recursively extends transformer blocks, creating an internal loop for iterative reasoning refinement. Crucially, it injectively grounds this process with hierarchical visual cues from global scene context to fine-grained regional details directly into the model's latent representations. This enables the model to perform grounded, multi-step inference entirely in the aligned latent space. Extensive evaluations demonstrate that test-time scaling is effective when incorporating vision knowledge, and that integrating hierarchical information significantly enhances the model's understanding of complex scenes.
