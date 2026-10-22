---
title: "Clarify or Answer: Reinforcement Learning for Agentic VQA with Context Under-specification"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.16400"
tags: ["CoA", "VQA", "澄清提问"]
---

# Clarify or Answer: Reinforcement Learning for Agentic VQA with Context Under-specification

提出Clarify-or-Answer智能体，在图像信息不足时主动生成澄清问题，并发布CONTEXTCLARIFY数据集与GRPO-CR强化学习方法。

[阅读原文](https://arxiv.org/abs/2601.16400)

## 内容

arXiv:2601.16400v2 Announce Type: replace
Abstract: Real-world visual question answering (VQA) may be context-dependent: an image-question pair could be under-specified, such that the correct answer depends on external information that is not observable in the image. In such cases, directly answering can lead to confident but incorrect predictions. We propose Clarify-or-Answer (CoA), an ask-or-answer agent that separately models the decision to ask or answer, and what to ask if needed. CoA first determines whether clarification is necessary; if so, it generates one or more clarification questions to iteratively enrich the context until ambiguity is resolved. To validate this framework, we introduce CONTEXTCLARIFY, a dataset of ambiguous VQA questions along with a contrast set of non-ambiguous questions. We further introduce GRPO-CR(Clarification Reasoning), a reinforcement learning approach that optimizes clarification question generation with multiple reward signals encouraging well-formed, focused, non-trivial questions that resolve ambiguity. Across three VLMs and three datasets, CoA achieves consistent improvements at both the module and system levels, with a single clarification turn providing substantial gains and recursive multi-turn execution offering modest additional improvements in select settings.
