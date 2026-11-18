---
title: "PhysScope: Agentic Multimodal Physics Reasoning with Grounded Visual Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23010"
tags: ["PhysScope", "物理推理", "视觉记忆"]
---

# PhysScope: Agentic Multimodal Physics Reasoning with Grounded Visual Memory

提出推理期视觉约束框架处理物理前提越界，Gemini-3.8-flash上比Canvas-CoT高9.34个百分点。

[阅读原文](https://arxiv.org/abs/2611.23010)

## 内容

arXiv:2611.23010v1 Announce Type: new
Abstract: Vision-language models (VLMs) can correctly interpret physics diagrams yet apply constraints outside the states or conditions in which they hold, causing premise errors to propagate through subsequent calculations. We introduce PhysScope, an inference-time visual harness that supports self-correction of these scope mismatches without updating model weights. PhysScope enables the model to link physical scopes directly to its visual observations and explicitly constructs derived views to support reasoning. The harness imposes explicit constraints on state distinctions, conditions, and physical scopes during model reasoning, and checks agent-proposed revisions against sources and scopes. Accepted revisions invalidate registered dependents, thereby maintaining scope-aware working memory. On PhysAlign, PhysScope achieves higher solving scores than direct solving across all six evaluated VLMs. With Gemini-3.8-flash, it outperforms Canvas-CoT by 9.34 percentage points and substantially improves solving accuracy on the out-of-distribution (OOD) PhysUniBench benchmark. Ablation studies support explicit scope management and dependency maintenance as design principles for multimodal physics reasoning agents.
