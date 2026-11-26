---
title: "DRAFT-ing Architectural Design Decisions using LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2504.08207"
tags: ["DRAFT", "架构决策记录", "检索增强"]
---

# DRAFT-ing Architectural Design Decisions using LLMs

提出DRAFT结合检索增强少样本与微调生成架构决策记录，人工评估未显示统一偏好。

[阅读原文](https://arxiv.org/abs/2504.08207)

## 内容

arXiv:2504.08207v2 Announce Type: replace-cross
Abstract: Architectural Knowledge Management (AKM) is crucial for software development and Architectural Decision Records (ADR), an important artifact of AKM, provide a structured approach to capture Architectural Design Decisions (ADD). However, their adoption is limited due to the manual effort involved and insufficient tool support. Prior work shows that LLMs can support ADD generation, though basic prompting yields suboptimal results. This paper explores how LLMs can support architects in two complementary tasks: generating ADDs from Decision Contexts, and generating complete ADRs from titles. We propose Domain-specific Retrieval Augmented Few-shot Tuning (DRAFT), a novel approach that integrates Retrieval Augmented Few-shot Generation with Fine-tuning to generate. DRAFT operates in two phases: an offline phase that fine-tunes a model using retrieval-augmented prompts derived from historical ADRs, and an online phase that generates decisions or complete ADRs by combining retrieved examples with the fine-tuned model.
Evaluated on 4344 ADRs across multiple LLMs using standard NLP metrics, DRAFT consistently produces outputs better aligned with real-world ADRs. A human evaluation with the authors and external architects, however, shows no uniformly preferred approach. DRAFT also maintains practical efficiency, reduces dependence- dence on proprietary models, and addresses organizational concerns around privacy, resource constraints, and inference costs.
