---
title: "SCALE: Small-Model-First Concept Abstraction with LLM-Guided Experience Internalization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12120"
tags: ["SCALE", "概念抽象", "小模型"]
---

# SCALE: Small-Model-First Concept Abstraction with LLM-Guided Experience Internalization

SCALE让小模型主导预测，仅在错误累积时触发LLM反思生成概念假设，留出准确率从87.11%升至98.28%。

[阅读原文](https://arxiv.org/abs/2611.12120)

## 内容

arXiv:2611.12120v1 Announce Type: new
Abstract: Autonomous agents must continually acquire reusable knowledge from experience without relying on costly large language model (LLM) reasoning for every decision. However, existing experience-based approaches often struggle to transform accumulated observations and reasoning into compact knowledge that lightweight models can independently apply. This paper proposes SCALE, a small-model-first framework that integrates selective LLM reasoning, experience-driven concept abstraction, and knowledge internalization. A lightweight model handles routine predictions, while prediction errors and accumulated cross-episode evidence selectively trigger LLM reflection. The LLM analyzes relevant historical experiences, generates positive and negative counterfactual examples, and proposes reusable concept hypotheses. Independently validated concepts are progressively incorporated into hierarchical neural representations, enabling lightweight models to exploit increasingly abstract knowledge. Meanwhile, mastered experiences are excluded from active memory while their original records remain available in a complete archive. Experiments across ten random seeds show that historical recall improves held-out accuracy from 87.11% to 98.28%, hierarchical concept knowledge increases difficult-case accuracy from 55.33% to 66.47%, and abstract archiving reduces active experience records from 6,000 to 1,528.
