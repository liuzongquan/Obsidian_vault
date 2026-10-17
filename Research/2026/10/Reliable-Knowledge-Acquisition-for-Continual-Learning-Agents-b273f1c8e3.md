---
title: "Reliable Knowledge Acquisition for Continual Learning Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21739"
tags: ["RIKA", "持续学习", "知识准入"]
---

# Reliable Knowledge Acquisition for Continual Learning Agents

提出RIKA分层抽取事实、概念、程序与元认知知识并以证据准入，在六条任务流四个骨干上总分最高。

[阅读原文](https://arxiv.org/abs/2610.21739)

## 内容

arXiv:2610.21739v1 Announce Type: cross
Abstract: As agents powered by foundation models move into open-ended environments, continual learning from experience becomes essential. For agents built on models with fixed parameters, this learning requires reusing prior task experience in context to improve performance and efficiency on future tasks. Existing memory and experience-learning systems typically focus on either retained facts or procedures, and lack a mechanism for establishing the reliability of claims extracted from the ongoing task stream. Indeed, we find that approximately 12--33\% of entries produced by representative systems harm future task performance when reused. To address these limitations, we propose \textbf{RIKA} (Reliable Knowledge Acquisition), which combines hierarchical extraction of factual, conceptual, procedural, and metacognitive knowledge with Evidence-based Knowledge Admission, which uses source evidence and subsequent experience to govern which claims enter the task agent's context, without additional validation tasks. Across six task streams from Continual Learning Bench and four model backbones, RIKA achieves the highest aggregate score on every backbone.
