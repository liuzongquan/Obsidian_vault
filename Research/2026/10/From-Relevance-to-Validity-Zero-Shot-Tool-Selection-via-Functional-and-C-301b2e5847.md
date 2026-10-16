---
title: "From Relevance to Validity: Zero-Shot Tool Selection via Functional and Contextual Validation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20388"
tags: ["零样本工具选择", "功能验证", "上下文验证"]
---

# From Relevance to Validity: Zero-Shot Tool Selection via Functional and Contextual Validation

提出渐进验证框架，用功能兼容与上下文证据补足零样本工具选择的语义匹配。

[阅读原文](https://arxiv.org/abs/2610.20388)

## 内容

arXiv:2610.20388v1 Announce Type: new
Abstract: Large language model (LLM) agents increasingly face tasks from unseen domains and execution contexts, making zero-shot tool selection essential for identifying tools that can satisfy task requirements. Existing dominant methods mainly rely on relevance ranking, but semantic matching alone cannot ensure that a tool is functionally compatible or remains applicable in a new context. We preliminarily identify a \emph{transfer-validity gap}, where semantically relevant tools may still fail to satisfy functional or contextual requirements after transfer. To address this gap, we propose \methodname{}, a progressive validation framework that complements semantic relevance with endpoint-grounded functional compatibility and task-conditioned contextual evidence. Across cross-domain and cross-dataset transfer, \methodname{} consistently improves capability ranking, with larger gains under functional or contextual ambiguity. Ablation results further confirm the complementary contributions of functional and contextual validation.
