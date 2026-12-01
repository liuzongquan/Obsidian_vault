---
title: "ViBES: Learning Budgeted Multimodal Evidence Selection for Agentic Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39967"
tags: ["ViBES", "多模态RAG", "证据选择"]
---

# ViBES: Learning Budgeted Multimodal Evidence Selection for Agentic Reasoning

开源多模态证据选择智能体ViBES，8B规模准确率提升13.6点并在植物病害基准超过32B智能体。

[阅读原文](https://arxiv.org/abs/2611.39967)

## 内容

arXiv:2611.39967v1 Announce Type: cross
Abstract: Recent advances in agentic retrieval-augmented generation (RAG) enable models to iteratively search and reason over external evidence, while multimodal agents further extend these capabilities through visual inspection. However, selecting relevant image-text records and fine-grained visual evidence under limited tool budgets remains challenging, and how these decisions affect the predictability of answer correctness is not well understood. We introduce ViBES, an open-weight multimodal agent for evidence-grounded reasoning over indexed image-text collections that integrates iterative retrieval, record inspection, and targeted visual cropping. We train the agent through supervised fine-tuning and reinforcement learning using a reward that combines answer correctness with recall of annotated supporting records. We further develop ViBES-Lens, a reasoning-conditioned visual region selector that combines the agent's reasoning state with image-patch features to identify informative regions without bounding-box annotations. We evaluate ViBES on two general-purpose benchmarks, MC-Search and WebQA, and SAGE, a specialized plant-disease benchmark that allows us to examine the value of fine-tuning smaller models for domain-specific reasoning. At the 8B scale, ViBES improves average answer accuracy by 13.6 percentage points and gold-evidence recall by 20.2 points over matched one-shot RAG, with gains largely retained across two external agent harnesses without retraining. Notably, on SAGE, our fine-tuned 8B agent outperforms all evaluated external agents, including a 32B model. ViBES-Lens's single-box variant improves trajectory-level correctness-discrimination AUROC by 0.061 on average across six dataset-model configurations while maintaining comparable accuracy.
